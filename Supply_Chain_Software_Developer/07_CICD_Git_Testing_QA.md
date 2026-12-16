# CI/CD, Git & Testing – Software Developer (Supply Chain Analytics) Interview Q&A

Simple, interview-ready answers on CI/CD pipelines, Git workflows, pytest, mocking, testing API integrations, code quality and safe deployments – with a tested example project.

> Already answered in the older notes – **linked, not repeated**: [CI/CD with GitHub Actions + blue-green on EC2](../IIDE_Lead_Interview_Prep.md#q7--how-did-cicd-and-blue-green-deployment-work-on-ec2), [Blue-green vs canary vs A/B](../IIDE_Lead_Interview_Prep.md#q3-blue-green-vs-canary-vs-ab-testing), [Database migrations](../IIDE_Lead_Interview_Prep.md#q8-database-migrations), [Secrets and configuration](../Python_Interview_QA.md#q5-secrets-and-configuration).
> The API code being tested here (retries, rate limiter, pagination) is in [04_REST_API_Integration_QA.md](04_REST_API_Integration_QA.md). Production monitoring is in [06_Production_Debugging_Monitoring_QA.md](06_Production_Debugging_Monitoring_QA.md).

## Table of Contents

1. [CI/CD](#1-cicd)
2. [Git and Pull Requests](#2-git-and-pull-requests)
3. [Testing with pytest](#3-testing-with-pytest)
4. [Code Quality and Environments](#4-code-quality-and-environments)
5. [Scenario Questions](#5-scenario-questions)
6. [Quick Revision – Cheat Sheet](#6-quick-revision--cheat-sheet)

**Example project used in this file** (all tests below were run with pytest – 14 passed, 1 integration test deselected):

```
inventory-service/
├── .github/workflows/ci-cd.yml
├── .pre-commit-config.yaml
├── pyproject.toml
├── src/
│   ├── stock.py            # reorder point + calls the warehouse API
│   ├── vendor_client.py    # httpx client for a vendor API
│   ├── transform.py        # summarises a stock CSV
│   └── settings.py         # environment-specific config
└── tests/
    ├── conftest.py         # shared fixtures
    ├── data/               # sample input + expected (golden) output
    ├── test_stock.py
    ├── test_vendor_client.py
    ├── test_regression.py
    └── test_settings.py
```

---

# 1. CI/CD

## Q1. What is CI/CD?

**CI/CD** automates the path from a code change to production.

| Part | Meaning | What runs |
| --- | --- | --- |
| **CI – Continuous Integration** | Every push / PR is automatically **built and tested**, and merged to main often (daily) | Lint, type check, unit tests, build |
| **CD – Continuous Delivery** | Every change that passes CI is **ready to release**; production deploy is **one click / one approval** | Build artefact, deploy to staging, smoke tests |
| **CD – Continuous Deployment** | Every change that passes all checks goes to production **automatically**, no human step | Same, plus automatic prod deploy |

**Why:** bugs are caught minutes after they are written, releases are small and frequent (less risky), every deploy is repeatable (no "it worked on my machine"), and rollback is easy.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, CI/CD automates the journey from a code change to production.

Continuous integration means every push or pull request is automatically linted, tested and built, and developers merge to the main branch often, so problems show up within minutes instead of at release time. Continuous delivery means every change that passes CI is packaged and deployed to staging, so it is always ready to go to production with one approval. Continuous deployment goes one step further and releases to production automatically.

In my work I have used GitHub Actions for this, with tests on every pull request and blue-green deployments, which gave us small, frequent, low-risk releases and an easy rollback.

</details>

---

## Q2. What are the stages of a CI/CD pipeline? (GitHub Actions example)

**Typical stages for a Python service:**

```
PR opened / push ─► checkout ─► setup Python ─► install deps ─► lint + format check ─► type check
                 ─► unit tests + coverage ─► (merge to main) ─► build Docker image (tag = commit SHA)
                 ─► push to ECR ─► deploy to staging ─► smoke tests ─► manual approval ─► deploy to prod
```

```yaml
name: ci-cd

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

permissions:
  contents: read
  id-token: write              # lets the job assume an AWS role via OIDC – no stored access keys

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: pip

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt -r requirements-dev.txt

      - name: Lint and format check
        run: |
          ruff check .
          ruff format --check .

      - name: Type check
        run: mypy src

      - name: Tests with coverage
        run: pytest -q --cov=src --cov-report=term-missing --cov-fail-under=80

  build:
    needs: test
    if: github.event_name == 'push'          # only after the PR is merged to main
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_DEPLOY_ROLE_ARN }}
          aws-region: ap-south-1

      - id: ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Build and push Docker image (tagged with the commit SHA)
        run: |
          IMAGE="${{ steps.ecr.outputs.registry }}/inventory-api:${{ github.sha }}"
          docker build -t "$IMAGE" .
          docker push "$IMAGE"

  deploy-staging:
    needs: build
    runs-on: ubuntu-latest
    environment: staging
    steps:
      - uses: actions/checkout@v4
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_DEPLOY_ROLE_ARN }}
          aws-region: ap-south-1
      - run: ./scripts/deploy.sh staging ${{ github.sha }}
      - run: ./scripts/smoke_test.sh https://staging.example.com/health

  deploy-prod:
    needs: deploy-staging
    runs-on: ubuntu-latest
    environment: production                  # "required reviewers" on this environment = manual approval
    steps:
      - uses: actions/checkout@v4
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_PROD_DEPLOY_ROLE_ARN }}
          aws-region: ap-south-1
      - run: ./scripts/deploy.sh prod ${{ github.sha }}     # same image that passed staging
      - run: ./scripts/smoke_test.sh https://api.example.com/health
```

**How to read it:**

| Piece | Meaning |
| --- | --- |
| `on: pull_request` / `push` | PRs run only the `test` job; a merge to `main` runs everything |
| `needs:` | Order of jobs – a failed job stops everything after it |
| `if: github.event_name == 'push'` | Don't build or deploy for unmerged PRs |
| `--cov-fail-under=80` | Fail the build if coverage drops below 80% (needs `pytest-cov`) |
| Image tag = `github.sha` | Every build is traceable to a commit; rollback = redeploy an older tag |
| `environment: production` | In repo settings, add **required reviewers** → the job pauses for **manual approval** |
| OIDC (`id-token: write` + `role-to-assume`) | GitHub gets short-lived AWS credentials – no AWS keys stored in GitHub |
| `deploy.sh` | Your deploy step: ECS service update, Lambda version + alias, or a blue-green switch |

> For Lambda, the build step would instead zip the code (or build a container image), publish a new **version**, and move the `live` **alias** – see [Q18](#q18-how-do-you-roll-back-a-failed-production-deployment).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a CI/CD pipeline is a series of automatic gates, and a change only moves forward if it passes the previous one.

For a Python service, on every pull request GitHub Actions checks out the code, sets up Python, installs dependencies, runs the linter and format check with ruff, a type check with mypy, and the pytest suite with a coverage threshold. If anything fails, the PR cannot be merged.

After a merge to main, the pipeline builds a Docker image tagged with the commit SHA and pushes it to ECR. It deploys that image to staging and runs smoke tests. Production uses a GitHub environment with required reviewers, so the job waits for a manual approval and then deploys the exact same image that passed staging. AWS access uses OIDC, so no long-lived keys are stored in GitHub.

</details>

---

## Q3. Continuous integration vs continuous delivery vs continuous deployment

| | Continuous Integration | Continuous Delivery | Continuous Deployment |
| --- | --- | --- | --- |
| Goal | Keep main always working | Always **ready** to release | Release **every** good change |
| Automatic | Build + tests on every push / PR | + deploy to staging, release package ready | + deploy to **production** |
| Human step | Code review | **Approval** before prod | None |
| Needs | Good tests | + staging, repeatable deploys | + very strong tests, monitoring, feature flags, auto-rollback |
| Typical for | Everyone | Most business / data teams | Mature product teams |

> **One line:** Integration = test every change · Delivery = every change *can* go to prod with a click · Deployment = every change *does* go to prod automatically.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the three build on each other.

Continuous integration means every push and pull request is built and tested automatically, and the team merges small changes often, so the main branch always works. Continuous delivery adds automatic packaging and deployment to staging, so every change that passes is ready for production, but a person approves the production release. Continuous deployment removes that last manual step, and every change that passes all checks goes straight to production.

Most data and business teams use continuous delivery, because a release may need coordination with users or a data migration. Continuous deployment needs very strong automated tests, monitoring and automatic rollback before it is safe.

</details>

---

# 2. Git and Pull Requests

## Q4. What is Git?

**Git** is a **distributed version control system**: it records every change to the code as **commits**, so you can see who changed what and why, go back to any version, and work in parallel on **branches**. Every developer has the full history locally; GitHub / GitLab host the shared copy (`origin`) and add pull requests, reviews and CI.

| Command | Use |
| --- | --- |
| `git clone <url>` | Copy a repository |
| `git switch -c feature/x` | Create and move to a new branch |
| `git status` / `git diff` | See what changed |
| `git add <file>` → `git commit -m "msg"` | Stage and save a change |
| `git pull` / `git push` | Get / send changes from / to the remote |
| `git fetch` | Download remote changes without merging them |
| `git log --oneline --graph` | History |
| `git stash` | Park unfinished work temporarily |
| `git revert <sha>` | New commit that undoes an old one (safe on shared branches) |
| `git reset --hard <sha>` | Move the branch back and **discard** changes (dangerous; local only) |

---

## Q5. Merge vs rebase

Both bring changes from one branch into another; they differ in **history**.

| | `git merge` | `git rebase` |
| --- | --- | --- |
| What it does | Adds a **merge commit** joining the two histories | **Replays** your commits on top of the other branch |
| History | True, but with a "diamond" shape | **Linear**, clean |
| Commit hashes | Unchanged | **Rewritten** (new commits) |
| Conflicts | Resolved once, in the merge commit | May be resolved per commit being replayed |
| Safe on shared branches? | **Yes** | **No** – others' copies no longer match |
| Push after | Normal `git push` | `git push --force-with-lease` (own branch only) |

```
Merge:                               Rebase:
main     A───B───C───────M            main     A───B───C
              \         /                                \
feature        D───E───┘              feature             D'───E'
```

**Golden rule: never rebase a branch other people are using** (like `main` or a shared feature branch). Rebasing **your own** feature branch onto the latest `main` before opening a PR is fine and keeps history clean. Many teams use **squash merge** on PRs: the whole feature becomes one clean commit on main.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, merge and rebase both bring changes from one branch into another, but they treat history differently.

A merge keeps both histories exactly as they happened and adds a merge commit that joins them. It is safe and never rewrites anything. A rebase takes my commits and replays them on top of the latest main, so the history becomes a straight line, but the commits get new hashes.

The golden rule is to never rebase a shared branch like main, because everyone else's copy would no longer match. I do rebase my own feature branch on the latest main before raising a pull request to keep it clean, and then I push with `--force-with-lease`. Many teams also squash merge pull requests, so each feature lands as one commit.

</details>

---

## Q6. What is a pull request?

A **pull request (PR)** is a request to merge a branch into `main`. It is where **code review and automated checks** happen before code reaches the shared branch.

**A good PR:**

- **Small and focused** – one change, ideally < 400 lines, so it can be reviewed properly.
- **Clear description** – what and why, linked ticket, how it was tested, risks / rollback, screenshots for dashboard changes.
- **Tests included** – new code has tests; bug fixes include a test that reproduces the bug.
- **CI green** – lint, types, tests, coverage all pass.
- **Approved** by at least one reviewer (two for critical pipelines), comments resolved.
- **Merged** with squash or merge commit, branch deleted.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a pull request is a request to merge my branch into main, and it is the main quality gate before code reaches the shared branch.

When I raise one, I keep it small and focused on one change, and I write a clear description of what changed and why, the linked ticket, how I tested it, and any risk or rollback step. New code comes with tests, and a bug fix comes with a test that reproduces the bug.

The CI pipeline runs automatically on the PR, so lint, type checks and tests must be green, and at least one teammate reviews and approves it. Only then is it merged, usually as a squash merge, and the branch is deleted.

</details>

---

## Q7. How do you resolve a merge conflict?

A conflict happens when **two branches change the same lines** (or one edits a file the other deleted) and Git can't decide which version to keep.

**Steps:**

```bash
git switch feature/batch-size
git fetch origin
git merge origin/main              # CONFLICT (content): Merge conflict in config.py
git status                         # config.py listed under "both modified"
```

Git marks the conflicting part in the file:

```
<<<<<<< HEAD
BATCH_SIZE = 1000
=======
BATCH_SIZE = 750
>>>>>>> origin/main
```

`HEAD` = my branch, below `=======` = the incoming change. Then:

```bash
# 1. Edit the file: decide the correct final code (mine, theirs, or a mix) and delete the markers
# 2. Mark it resolved and finish the merge
git add config.py
git commit                         # completes the merge commit
# 3. Run the tests before pushing
pytest -q
git push
```

**If rebasing instead:** fix the file → `git add config.py` → `git rebase --continue` (repeat per commit). To give up: `git merge --abort` / `git rebase --abort`.

**Tips:** if unsure, **talk to the other developer** – the right answer is often a mix. Pull `main` often and keep PRs small, so conflicts stay tiny. A VS Code / PyCharm merge editor makes this easier.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a merge conflict happens when two branches change the same lines, and Git cannot decide which version is right, so it asks me.

First, I fetch the latest main and merge it into my branch. Git stops and `git status` shows which files are in conflict. Then I open each file, where Git has marked my version and the incoming version between conflict markers. I decide the correct final code, which may be mine, theirs or a mix, and remove the markers. If I'm not sure about the other change, I talk to the developer who made it.

Next, I `git add` the file and commit to complete the merge, or run `git rebase --continue` if I was rebasing. Finally, I run the tests before pushing, because code that merges cleanly can still be wrong. Merging main often keeps conflicts small.

</details>

---

# 3. Testing with pytest

## Q8. What are unit tests?

A **unit test** checks **one small piece of code** (a function or class) **in isolation** – no network, no real database, no files outside the test – so it is **fast** (milliseconds) and **deterministic**.

Good unit tests:

- Test **behaviour**, not implementation details.
- Cover the normal case, **edge cases** (0, empty, negative, None) and **error cases**.
- Follow **Arrange – Act – Assert**.
- Replace external things (APIs, DB, time) with **fakes / mocks** ([Q11](#q11-what-is-mocking-patch-magicmock-monkeypatch)).
- Run on every commit in CI.

The module tested in this file:

```python
import math

import requests

API_URL = "https://api.vendor.example.com"


def reorder_point(daily_demand: float, lead_time_days: int, safety_stock: int) -> int:
    """Stock level at which we must reorder = demand during lead time + safety stock."""
    if daily_demand < 0 or lead_time_days < 0 or safety_stock < 0:
        raise ValueError("inputs must be non-negative")
    return math.ceil(daily_demand * lead_time_days + safety_stock)


def fetch_on_hand(sku: str) -> int:
    """Ask the warehouse API how many units are in stock."""
    response = requests.get(f"{API_URL}/stock/{sku}", timeout=10)
    response.raise_for_status()
    return response.json()["on_hand"]


def skus_to_reorder(plan: dict[str, dict]) -> list[str]:
    """plan = {sku: {"daily_demand": ..., "lead_time_days": ..., "safety_stock": ...}}"""
    return [sku for sku, p in plan.items() if fetch_on_hand(sku) <= reorder_point(**p)]
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a unit test checks one small piece of code, like a single function, in isolation. It doesn't touch the network, a real database or external files, so it runs in milliseconds and gives the same result every time.

For example, for a reorder point function I would test the normal case, edge cases like zero demand, and the error case where a negative input should raise a `ValueError`. If the function calls an API, I replace that call with a mock so the test only checks my logic.

I follow arrange, act, assert, test behaviour rather than internal details, and run the unit tests on every commit in CI, because they are the fastest feedback we have.

</details>

---

## Q9. What are integration tests? (and end-to-end tests, test pyramid)

| Type | What it checks | Speed | Example |
| --- | --- | --- | --- |
| **Unit** | One function in isolation | ms | `reorder_point(10, 5, 20) == 70` |
| **Integration** | Several parts **working together** with real dependencies | seconds | Pipeline writes to a real PostgreSQL in Docker; client calls the vendor **sandbox** API |
| **End-to-end (E2E)** | The whole system like a user | minutes | Upload a file → pipeline runs → dashboard API shows the new numbers |

**Test pyramid** – many fast unit tests at the bottom, fewer integration tests, very few E2E tests at the top:

```
          /\
         /E2E\         few   – slow, brittle, high confidence
        /------\
       /Integr- \      some  – real DB / sandbox API, run on merge / in staging
      /  ation   \
     /------------\
    /    Unit      \   many  – fast, isolated, run on every commit
   /________________\
```

**Why this shape:** unit tests find most bugs cheaply; integration tests catch the bugs **between** parts (wrong SQL, changed API schema, permissions); E2E tests prove the main business flow works but are slow and flaky if overused.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, unit tests check one piece in isolation, while integration tests check that several parts work together with real dependencies, for example that my pipeline really writes the right rows into a PostgreSQL container, or that my client works against the vendor's sandbox API. End-to-end tests go further and run a full business flow, like uploading a file and checking the dashboard API shows the new numbers.

I follow the test pyramid: many fast unit tests, fewer integration tests, and only a few end-to-end tests. Unit tests catch most bugs cheaply on every commit. Integration tests catch problems between components, like wrong SQL or a changed API schema, and run on merge or in staging. End-to-end tests are slow and brittle, so I keep them for the most important flows.

</details>

---

## Q10. How do you use pytest? (fixtures, parametrize, assert, conftest)

| Feature | What it does |
| --- | --- |
| Plain `assert` | `assert result == 70` – pytest shows both values on failure |
| `pytest.raises` | Checks that an exception is raised |
| **Fixture** | Reusable setup (test data, a client, a temp DB) injected by **argument name**; `yield` for clean-up |
| **`conftest.py`** | Fixtures shared by every test file in the folder – no import needed |
| **`@pytest.mark.parametrize`** | Run one test with many inputs |
| Markers | Label tests (`@pytest.mark.integration`) and select them with `-m` |
| Built-in fixtures | `tmp_path` (temp folder), `monkeypatch`, `caplog` (captured logs) |

`tests/conftest.py`:

```python
import sys
from pathlib import Path

import pytest

sys.path.insert(0, str(Path(__file__).resolve().parents[1] / "src"))   # in a real repo: pip install -e .


@pytest.fixture
def plan():
    """Shared test data – available to every test file in this folder."""
    return {
        "SKU-1": {"daily_demand": 10, "lead_time_days": 5, "safety_stock": 20},   # ROP = 70
        "SKU-2": {"daily_demand": 2, "lead_time_days": 3, "safety_stock": 4},     # ROP = 10
    }
```

`tests/test_stock.py` (first part):

```python
from unittest.mock import MagicMock, patch

import pytest
import requests

import stock


@pytest.mark.parametrize(
    "demand, lead_time, safety, expected",
    [
        (10, 5, 20, 70),
        (2.5, 3, 0, 8),      # 7.5 rounds UP – never under-order
        (0, 7, 15, 15),
    ],
)
def test_reorder_point(demand, lead_time, safety, expected):
    assert stock.reorder_point(demand, lead_time, safety) == expected


def test_reorder_point_rejects_negative():
    with pytest.raises(ValueError):
        stock.reorder_point(-1, 5, 0)
```

**Useful commands:** `pytest -q` (quiet) · `pytest -v` (each test) · `pytest -k reorder` (name filter) · `pytest -x` (stop at first failure) · `pytest --lf` (rerun last failures) · `pytest --cov=src` (coverage, with `pytest-cov`).

**Real run of this project:**

```
tests/test_regression.py::test_output_matches_golden_file PASSED
tests/test_settings.py::test_settings_from_env PASSED
...
tests/test_stock.py::test_reorder_point[10-5-20-70] PASSED
tests/test_stock.py::test_reorder_point[2.5-3-0-8] PASSED
tests/test_stock.py::test_reorder_point[0-7-15-15] PASSED
...
====================== 14 passed, 1 deselected in 0.50s =======================
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, pytest is the standard Python test framework, and it is popular because tests are just functions with plain `assert` statements, and on failure it shows both values clearly.

The features I use most are fixtures, parametrize and `conftest.py`. A fixture is reusable setup, like sample inventory data or a test client, which pytest passes into any test that names it as an argument, and it can clean up after a `yield`. Putting fixtures in `conftest.py` shares them across all test files. Parametrize runs one test with many input and expected-output pairs, which is perfect for business rules like a reorder point.

I also use `pytest.raises` for error cases, built-in fixtures like `tmp_path` and `monkeypatch`, and markers to keep slow integration tests separate.

</details>

---

## Q11. What is mocking? (`patch`, `MagicMock`, `monkeypatch`)

**Mocking** replaces a real dependency (API, database, S3, clock) with a **fake object you control**, so the test is fast, works offline, and can simulate errors (500, timeout) that are hard to trigger for real.

| Tool | Use |
| --- | --- |
| `unittest.mock.MagicMock` | A fake object: any attribute / method exists; set `return_value` or `side_effect` (raise an error or return a sequence) |
| `unittest.mock.patch("module.name")` | Temporarily replace something **where it is used** (decorator or `with` block); restored automatically |
| `pytest`'s `monkeypatch` fixture | Replace attributes, env vars (`setenv`) or dict items for one test; undone automatically |
| `mock.assert_called_once_with(...)` | Check **how** the dependency was called |

`tests/test_stock.py` (second part):

```python
@patch("stock.requests.get")                      # patch where it is USED, not where defined
def test_fetch_on_hand(mock_get):
    mock_get.return_value = MagicMock(status_code=200)
    mock_get.return_value.json.return_value = {"on_hand": 42}

    assert stock.fetch_on_hand("SKU-1") == 42
    mock_get.assert_called_once_with("https://api.vendor.example.com/stock/SKU-1", timeout=10)


def test_fetch_on_hand_raises_on_server_error():
    response = MagicMock()
    response.raise_for_status.side_effect = requests.HTTPError("500 Server Error")
    with patch("stock.requests.get", return_value=response):
        with pytest.raises(requests.HTTPError):
            stock.fetch_on_hand("SKU-1")


def test_skus_to_reorder(plan, monkeypatch):     # uses the fixture from conftest.py
    stock_levels = {"SKU-1": 65, "SKU-2": 50}
    monkeypatch.setattr(stock, "fetch_on_hand", lambda sku: stock_levels[sku])

    assert stock.skus_to_reorder(plan) == ["SKU-1"]   # 65 <= 70, but 50 > 10
```

**Common mistakes:** patching the wrong path (`requests.get` instead of `stock.requests.get` when the module did `from requests import get`), mocking so much that the test only tests the mock, and never having *any* integration test against the real thing.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, mocking means replacing a real dependency, like an API, database or S3, with a fake object that I control, so my test is fast, works offline, and can simulate situations like a 500 error or a timeout.

In Python I use `unittest.mock`. `MagicMock` creates a fake object where I set a `return_value`, or a `side_effect` to raise an exception. `patch` temporarily replaces something during one test, and the key point is to patch it where it is used, for example `stock.requests.get`. Then I can assert the dependency was called with the right URL and timeout. In pytest, the `monkeypatch` fixture does similar replacements, including environment variables, and undoes them automatically.

I'm careful not to over-mock, so I still keep a few integration tests against real systems.

</details>

---

## Q12. How do you test external API integrations?

Use **different layers of tests**, each with a clear job:

| Layer | How | When it runs |
| --- | --- | --- |
| **Unit tests – mock the HTTP layer** | `unittest.mock` on the session, or **`httpx.MockTransport`** (built into httpx), `responses` / `respx` libraries | Every commit |
| **Failure-path tests** | Fake 429 + `Retry-After`, 500, timeout, malformed JSON, empty page, missing fields → check retries, DLQ, error messages | Every commit |
| **Record / replay** | Save real (anonymised) vendor responses as JSON fixtures, or use VCR.py, and replay them in tests | Every commit |
| **Contract tests** | Check the vendor's response still matches the schema we depend on (Pydantic model / JSON Schema); for internal APIs, consumer-driven contracts (Pact) | CI + a scheduled daily check against the sandbox |
| **Integration tests – sandbox** | Call the vendor's **sandbox / test environment** with test credentials | Staging pipeline, marked `integration` |
| **Monitoring in prod** | Synthetic checks + alerts (the final "test") | Always |

**Mocking the HTTP layer with `httpx.MockTransport` (tested).** Code under test, `src/vendor_client.py`:

```python
import httpx


def get_stock(client: httpx.Client, sku: str) -> int:
    response = client.get(f"/stock/{sku}")
    response.raise_for_status()
    return response.json()["on_hand"]
```

Tests – the client is a fixture, so the same function can be pointed at a fake or at the sandbox:

```python
import os

import httpx
import pytest

from vendor_client import get_stock


def fake_vendor(request: httpx.Request) -> httpx.Response:
    """Plays the vendor API in memory – no network."""
    if request.url.path == "/stock/SKU-1":
        return httpx.Response(200, json={"sku": "SKU-1", "on_hand": 42})
    return httpx.Response(404, json={"error": "unknown sku"})


@pytest.fixture
def client():
    with httpx.Client(base_url="https://vendor.test", transport=httpx.MockTransport(fake_vendor)) as c:
        yield c


def test_get_stock_ok(client):
    assert get_stock(client, "SKU-1") == 42


def test_get_stock_unknown_sku(client):
    with pytest.raises(httpx.HTTPStatusError):
        get_stock(client, "NOPE")


@pytest.mark.integration
@pytest.mark.skipif(not os.getenv("VENDOR_SANDBOX_KEY"), reason="sandbox key not set")
def test_sandbox_contract():
    with httpx.Client(base_url="https://sandbox.vendor.example.com",
                      headers={"Authorization": f"Bearer {os.environ['VENDOR_SANDBOX_KEY']}"}) as c:
        assert isinstance(get_stock(c, "TEST-SKU"), int)
```

Keep sandbox tests out of the normal run (`pyproject.toml`), and run them with `pytest -m integration` in the staging pipeline:

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
markers = ["integration: calls a real sandbox API (run in the staging pipeline)"]
addopts = "-m 'not integration'"
```

Retry, rate limiter and pagination tests with fake responses: [04_REST_API_Integration_QA.md](04_REST_API_Integration_QA.md).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, testing API integrations needs layers, because unit tests alone can't tell me if the vendor changed their API, and real calls alone are slow and flaky.

First, in unit tests I mock the HTTP layer, with `unittest.mock` or `httpx.MockTransport`, and test both the happy path and the failure paths: 429 with `Retry-After`, 500, timeouts, empty pages and missing fields. I often use real, anonymised vendor responses saved as fixtures, so the tests look like reality.

Then I add contract tests that validate the vendor's response against the schema we depend on, for example a Pydantic model, so a breaking change is caught early. Finally, integration tests call the vendor's sandbox with test credentials. They are marked `integration`, excluded from the normal run, and executed in the staging pipeline.

</details>

---

# 4. Code Quality and Environments

## Q13. How do you maintain code quality?

| Tool / practice | What it does |
| --- | --- |
| **Formatter** – `ruff format` or **black** | One automatic code style – no style debates in reviews |
| **Linter** – **ruff** (replaces flake8, isort, pyupgrade…) | Unused imports, undefined names, bug patterns |
| **Type hints + mypy** | Catches wrong types before runtime (`str` passed where `int` expected) |
| **pre-commit** | Runs formatter, linter, secret scanner **before each commit** on the developer's machine |
| **Tests + coverage** | Coverage shows untested code; a threshold (e.g. 80%) in CI stops it dropping |
| **CI gate** | Same checks again in CI – nothing merges red |
| **Code review** | A human checks logic, design, naming and risk ([Q14](#q14-what-do-you-check-in-a-code-review)) |
| **Docs** | Docstrings, README, runbooks for on-call |

`pyproject.toml` (tool settings):

```toml
[tool.ruff]
line-length = 100
target-version = "py312"

[tool.ruff.lint]
select = ["E", "F", "I", "B", "UP"]   # pycodestyle, pyflakes, isort, bugbear, pyupgrade

[tool.mypy]
python_version = "3.12"
strict = true
```

`.pre-commit-config.yaml` (install once with `pre-commit install`):

```yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.8.4
    hooks:
      - id: ruff            # lint (and auto-fix simple issues)
        args: [--fix]
      - id: ruff-format     # format (Black-compatible)
  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: v1.13.0
    hooks:
      - id: mypy
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.21.2
    hooks:
      - id: gitleaks        # block commits that contain secrets
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v5.0.0
    hooks:
      - id: check-yaml
      - id: end-of-file-fixer
      - id: check-added-large-files
```

> The `rev:` values are example versions – run `pre-commit autoupdate` to pin the latest.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, code quality should be enforced by tools first and people second, so reviews can focus on logic rather than style.

First, I use an automatic formatter, `ruff format` or black, and the ruff linter, which catches unused imports, undefined names and common bug patterns. I add type hints and run mypy, which catches wrong types before runtime. These run in pre-commit hooks on every commit, together with a secret scanner, and again in CI, so nothing that fails can be merged.

Then tests with a coverage threshold make sure new code is tested. Finally, code review checks the things tools can't: correctness, design, naming, error handling and risk. Good docstrings, a README and runbooks complete the picture.

</details>

---

## Q14. What do you check in a code review?

| Area | Questions I ask |
| --- | --- |
| **Correctness** | Does it do what the ticket says? Edge cases – empty input, nulls, duplicates, time zones, partial failures? |
| **Data safety** | Is the load idempotent? Could it delete or double-count data? Are row counts reconciled? |
| **Error handling** | Timeouts on every external call? Retries only for temporary errors? Errors logged with context, not swallowed? |
| **Tests** | Are there tests for the new logic and the bug being fixed? Do they test behaviour? |
| **Security** | No secrets in code / logs, parameterised SQL (no SQL injection), least-privilege IAM, input validation |
| **Performance** | N+1 queries / API calls in a loop, loading everything into memory, missing indexes, pagination |
| **Readability** | Clear names, small functions, no dead code, comments explain *why* |
| **Design** | Fits existing patterns? Duplicated code that should be shared? Config instead of hard-coded values? |
| **Operations** | Logging / metrics added? Backward-compatible DB migration? Rollback plan? Docs / runbook updated? |

**How I review:** be kind and specific, explain *why*, separate "must fix" from "nit / suggestion", and approve when it is good enough – not perfect.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a code review is about catching what automated checks cannot, and sharing knowledge in the team.

First, I check correctness: does it do what the ticket asks, and what happens with empty input, nulls, duplicates or time zones. For data code I check data safety: is the load idempotent, could it double-count or delete data. Then I look at error handling, like timeouts on external calls, retries only for temporary errors, and no silently swallowed exceptions.

Next, I check that there are meaningful tests, that there are no secrets or SQL injection risks, and obvious performance problems like API calls in a loop. Finally, readability and operations: clear names, logging and a rollback plan.

I keep comments kind and specific, explain why, and mark small things as suggestions, not blockers.

</details>

---

## Q15. Dev, staging and production environments

| | Dev | Staging (pre-prod / UAT) | Production |
| --- | --- | --- | --- |
| Purpose | Build and try things | Final check in a prod-like setup | Real users and real data |
| Data | Small sample / synthetic | Prod-like volume, masked or copied | Real |
| Vendor APIs | Mocks / sandbox | Vendor **sandbox** | Real endpoints |
| Credentials | Dev secrets | Staging secrets | Prod secrets – very limited access |
| Deploys | Any time | Automatically after merge | After approval |
| AWS | Ideally a **separate account** per environment | Separate account | Separate account |

**Key rules:**

- **Same code, different config** – the environment is chosen by **env vars / SSM paths**, never by `if env == "prod"` scattered through the code ([Q19](#q19-how-do-you-manage-environment-specific-configuration)).
- **Build once, promote the same artefact** – the Docker image / Lambda package tested in staging is exactly what goes to prod (same tag).
- **Separate data and credentials** – dev code can't reach the prod database; each environment has its own secrets and IAM roles.
- **Infrastructure as code** (Terraform / CloudFormation / CDK) – environments are created the same way, so staging really matches prod.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, separate environments let us test changes safely before real users and real data are affected.

Dev is where we build and experiment with sample data and mocked or sandbox APIs. Staging is a production-like copy, with similar data volumes and the vendor's sandbox, where every merged change is deployed automatically and tested. Production has real data, and deploys there need an approval.

The important rules are: the same code runs everywhere, and only configuration changes, through environment variables or SSM parameter paths. We build the artefact once and promote the same image from staging to production. And each environment has its own data, credentials and IAM roles, ideally in separate AWS accounts, so a dev job can never touch production data. Infrastructure as code keeps the environments identical.

</details>

---

# 5. Scenario Questions

## Q16. A developer pushes code that breaks an existing pipeline – how do you prevent this?

**Answer:** Fix today's problem, then add **layers of protection** so it can't happen again.

**Right now:** roll back or revert ([Q18](#q18-how-do-you-roll-back-a-failed-production-deployment)), rerun the failed runs (idempotent loads make this safe), and tell the users.

**Prevention:**

1. **Branch protection on `main`** – no direct pushes, PR required, at least 1 approval (2 for critical pipelines), **required status checks** must pass, branch must be up to date, no force pushes.
2. **Required CI checks** – lint, type check, unit tests, coverage threshold ([Q2](#q2-what-are-the-stages-of-a-cicd-pipeline-github-actions-example)).
3. **Regression tests on sample data** – run the pipeline's transforms on a fixed sample input and compare with a reviewed **golden output**. Any unexpected change in the numbers fails the build.
4. **Schema / contract tests** – check that output columns, types and keys still match what downstream dashboards expect.
5. **Code review** with a checklist ([Q14](#q14-what-do-you-check-in-a-code-review)).
6. **Staging run** – deploy to staging and run the pipeline on prod-like data, with row-count and data-quality checks, before prod.
7. **Safe release** – blue-green / canary, data quality checks after the run, alerts, quick rollback.
8. **Blameless post-mortem** – add a test that would have caught this exact bug.

**Regression test with a golden file (tested):**

```python
import json
from pathlib import Path

from transform import summarise_stock

DATA = Path(__file__).parent / "data"


def test_output_matches_golden_file():
    """Regression test: a fixed sample input must always give the same, reviewed output."""
    result = summarise_stock(DATA / "sample_stock.csv")
    expected = json.loads((DATA / "expected_summary.json").read_text())
    assert result == expected
```

`tests/data/sample_stock.csv` includes the tricky cases on purpose (lower-case SKU with a space, a non-numeric quantity, zero stock), and `expected_summary.json` is `{"A-1": 50, "B-2": 5, "C-3": 0}`.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, this is a process problem, not a person problem, so the answer is layers of automatic protection.

First, I would fix the immediate issue by reverting or rolling back, and rerunning the failed loads, which is safe because they are idempotent. Then I would turn on branch protection for main: no direct pushes, a pull request with at least one approval, and required CI checks that must pass.

Next, I would strengthen the tests. Besides unit tests, I would add regression tests that run the transforms on fixed sample data and compare with a reviewed golden output, plus schema tests for what dashboards depend on. Changes also run in staging on production-like data before release.

Finally, we do a blameless post-mortem and add a test that would have caught this exact bug.

</details>

---

## Q17. How do you automate Python testing before deployment?

**Answer:** Make tests a **gate** in the pipeline – deployment jobs only run if the test job passes.

1. **Tests live with the code** – `tests/` folder, `pytest` configured in `pyproject.toml`, dev dependencies pinned in `requirements-dev.txt`.
2. **Locally** – pre-commit runs ruff + mypy on each commit; developers run `pytest` before pushing.
3. **On every PR** – GitHub Actions runs lint → type check → unit tests with coverage threshold ([Q2](#q2-what-are-the-stages-of-a-cicd-pipeline-github-actions-example)). Branch protection makes these **required**.
4. **On merge** – build the artefact only if tests passed (`needs: test`).
5. **In staging** – integration tests (`pytest -m integration`) against the sandbox API and a real database, data-quality checks on a sample run.
6. **After deploy** – smoke tests hit `/health` and one key endpoint; failure → automatic rollback or stop.
7. **Fast feedback** – unit tests in seconds, cache pip, run slow tests in parallel or nightly, fail fast (`pytest -x` locally).
8. **Matrix** (if needed) – test several Python versions with `strategy.matrix.python-version`.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, automating tests means making them a gate, so code physically cannot reach deployment without passing them.

First, the tests live in the repository with pytest configured in `pyproject.toml`, and developers get fast feedback from pre-commit hooks and running pytest locally. Then, on every pull request, GitHub Actions runs linting, a type check and the unit tests with a coverage threshold, and branch protection makes these checks required before merging.

After merging, the build job depends on the test job, so nothing is built if tests fail. In staging I run the integration tests against the vendor sandbox and a real database, and after each deployment, smoke tests check the health endpoint and a key API. If they fail, the release stops or rolls back.

</details>

---

## Q18. How do you roll back a failed production deployment?

**Answer:** **Restore service first, investigate second.** The method depends on how we deploy:

| Deployment type | Rollback |
| --- | --- |
| **Blue-green** | Switch the load balancer back to **blue** (the old version is still running) – seconds |
| **Container (ECS / Kubernetes)** | Redeploy the **previous image tag** (images are tagged with the commit SHA and never overwritten) |
| **AWS Lambda** | Point the **`live` alias back to the previous version** (each deploy publishes an immutable version). With CodeDeploy canary, alarms roll back automatically |
| **Glue / batch job** | Redeploy the previous script version from the Git tag / S3 version, rerun failed runs |
| **Code via Git** | `git revert <sha>` on `main` → the normal pipeline deploys the fix ("roll forward") |

```bash
# Lambda: move the alias back to the last good version
aws lambda update-alias --function-name inventory-api --name live --function-version 41

# ECS: redeploy the previous task definition (previous image tag)
aws ecs update-service --cluster prod --service inventory-api --task-definition inventory-api:41
```

**Database migrations need care** – code rolls back in seconds, **data and schema don't**:

- Make migrations **backward-compatible** (expand → migrate → contract), so the **old code still works with the new schema** and a code rollback is safe.
- Only run a "down" migration if it loses no data; otherwise roll forward with a fix.
- Take a backup / use point-in-time recovery before risky migrations.
- Details: [IIDE notes → Database migrations](../IIDE_Lead_Interview_Prep.md#q8-database-migrations).

**After rollback:** check health and dashboards, find and fix bad data written during the incident (rerun affected runs by `run_id` – idempotent loads make this safe), tell stakeholders, hold a blameless post-mortem, add a test.

Strategies explained: [blue-green vs canary](../IIDE_Lead_Interview_Prep.md#q3-blue-green-vs-canary-vs-ab-testing) · [our GitHub Actions + blue-green setup](../IIDE_Lead_Interview_Prep.md#q7--how-did-cicd-and-blue-green-deployment-work-on-ec2).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the first priority is to restore service quickly, and only then investigate. That only works if rollback is planned before the release.

First, I would confirm the problem from the alerts or smoke tests and decide to roll back rather than debug in production. With blue-green, I switch the load balancer back to the old environment, which is still running. For containers, I redeploy the previous image tag, since every image is tagged with its commit. For Lambda, I point the live alias back to the previous version.

Then I check the database. Code rolls back easily, but schema and data don't, so I keep migrations backward-compatible so the old code still works. Finally, I fix any bad data by rerunning the affected idempotent runs, inform users, and hold a blameless post-mortem that adds a test.

</details>

---

## Q19. How do you manage environment-specific configuration?

**Answer:** Follow the **12-factor** rule – **config lives in the environment, not in the code**. The same artefact runs everywhere; only env vars / parameters change.

| Kind | Where |
| --- | --- |
| Non-secret settings (batch size, log level, API base URL) | Env vars, or SSM Parameter Store under `/supply-chain/<env>/…` |
| Secrets (DB password, vendor API keys) | Secrets Manager / SSM `SecureString`, per environment |
| Local development | A `.env` file (git-ignored) + a committed `.env.example` with dummy values |
| CI/CD | GitHub **environments** (staging / production) with their own variables and secrets |

**Typed, validated settings with `pydantic-settings` (tested):**

```python
from functools import lru_cache
from typing import Literal

from pydantic import SecretStr
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_prefix="APP_", env_file=".env", extra="ignore")

    env: Literal["dev", "staging", "prod"] = "dev"
    db_url: str                                   # required – app fails at start-up if missing
    vendor_api_base_url: str = "https://sandbox.vendor.example.com"
    vendor_api_key: SecretStr                     # hidden in logs and repr
    batch_size: int = 500
    log_level: str = "INFO"


@lru_cache
def get_settings() -> Settings:
    return Settings()                             # read once, reused everywhere


def load_ssm_params(env: str, ssm) -> dict[str, str]:
    """Read every parameter under /supply-chain/<env>/ (e.g. via boto3.client("ssm"))."""
    prefix = f"/supply-chain/{env}/"
    pages = ssm.get_paginator("get_parameters_by_path").paginate(
        Path=prefix, Recursive=True, WithDecryption=True)
    return {p["Name"].removeprefix(prefix): p["Value"]
            for page in pages for p in page["Parameters"]}
```

**Tested:** env vars `APP_ENV=staging`, `APP_BATCH_SIZE=1000` are read and type-converted; the API key does not appear in `repr(settings)`; a missing `APP_DB_URL` or `APP_ENV=production` (not an allowed value) fails at start-up with a clear error; `load_ssm_params` reads all pages of a mocked SSM client.

**Why:** typos and missing values fail **at start-up**, not at 2 a.m. halfway through a run; no `if env == "prod"` branches; secrets never printed.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the rule is the twelve-factor idea: configuration lives in the environment, not in the code, so the same build runs in dev, staging and production.

First, I put non-secret settings, like the API base URL, batch size and log level, in environment variables or SSM parameters under a path per environment, like `/supply-chain/prod/`. Secrets go in Secrets Manager or SecureString parameters, also per environment. Locally, developers use a git-ignored `.env` file with a committed example file.

Then I load everything through one `pydantic-settings` class. It reads the env vars, converts types, keeps secrets as `SecretStr` so they are never printed, and fails at start-up if a required value is missing or the environment name is wrong. That way, configuration mistakes appear immediately, not halfway through a production run.

</details>

---

## Q20. How would you set coding standards for a team of five?

**Answer:** Agree on a **small set of rules**, **automate** as much as possible, and make the rest part of the **daily workflow**.

| Area | Standard |
| --- | --- |
| **Style** | PEP 8 + a short team guide (naming, logging, error handling, SQL style); enforced by `ruff format` + `ruff check` – no style comments in reviews |
| **Automation** | Shared `pyproject.toml` + pre-commit + the same checks in CI ([Q13](#q13-how-do-you-maintain-code-quality)) |
| **Project template** | Same folder layout, config loading, logging setup and test setup in every repo (cookiecutter template) |
| **Branching** | GitHub flow / trunk-based: short-lived `feature/<ticket>-<name>` branches, PR into protected `main`, squash merge |
| **Commits** | Clear messages, e.g. `fix(api): retry vendor 503 with backoff` |
| **PR template + review checklist** | What / why / how tested / risk / rollback; reviewers use the checklist in [Q14](#q14-what-do-you-check-in-a-code-review) |
| **Definition of done** | Code reviewed, tests added and green, docs / runbook updated, logging and alerts added, deployed to staging and checked |
| **Docs** | README per repo, short ADRs (architecture decision records) for big choices, runbooks for on-call |
| **Knowledge sharing** | Rotate reviewers, pair on tricky work, short demos; review the standards in retros and change them if they slow us down |

**PR template** (`.github/pull_request_template.md`):

```markdown
## What and why
<!-- one or two lines + ticket link -->

## How was it tested?
<!-- unit tests added / updated? run on sample data or in staging? -->

## Data impact
<!-- new columns, changed numbers on dashboards, reruns or backfills needed? -->

## Risk and rollback
<!-- what could break, how to roll back, any DB migration? -->
```

Lead-level view on quality standards: [IIDE notes → Maintain quality standards](../IIDE_Lead_Interview_Prep.md#scenario-8--how-do-you-maintain-quality-standards-across-the-teams-work).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, standards for a small team should be few, agreed together, and automated wherever possible, so they help rather than slow us down.

First, I would agree a short style guide based on PEP 8 and enforce it with ruff formatting and linting in pre-commit and CI, so nobody argues about style in reviews. Then I would set up a shared project template and a simple branching strategy: short-lived feature branches, pull requests into a protected main, and squash merges.

Next, I would add a PR template and a review checklist, and a clear definition of done: reviewed, tested, documented, monitored and checked in staging. Finally, I would build knowledge sharing through rotating reviewers, pairing on tricky work and READMEs and runbooks, and review the standards in retrospectives.

</details>

---

# 6. Quick Revision – Cheat Sheet

| Question | One-line answer |
| --- | --- |
| CI | Every push / PR is linted, tested and built automatically |
| Continuous delivery vs deployment | Always ready, prod needs approval vs every good change goes to prod automatically |
| Pipeline stages | checkout → setup Python → install → lint → type check → tests + coverage → build image → staging → approval → prod |
| Build once | Same image (tagged with commit SHA) promoted from staging to prod |
| Merge vs rebase | Merge keeps history + merge commit; rebase rewrites into a straight line – never rebase shared branches |
| Merge conflict | Fetch + merge → edit file, remove markers → `git add` → commit → run tests → push |
| Pull request | Small, described, tested, CI green, reviewed, then squash merged |
| Unit vs integration vs E2E | One function isolated vs parts together with real deps vs whole flow; pyramid = many unit, few E2E |
| pytest essentials | `assert`, fixtures (+ `conftest.py`), `parametrize`, `pytest.raises`, markers, `tmp_path`, `monkeypatch` |
| Mocking | Replace real dependency with a fake; `patch` where it is **used**; `MagicMock` `return_value` / `side_effect` |
| Testing API integrations | Mock HTTP in unit tests + failure paths + recorded fixtures + contract tests + sandbox integration tests |
| Code quality | ruff / black + mypy + pre-commit + coverage gate + code review |
| Environments | Dev / staging / prod: same code, different config, separate data, credentials and accounts |
| Prevent breaking pipelines | Branch protection + required CI + regression tests on golden data + review + staging run |
| Rollback | Blue-green switch back · previous image tag · Lambda alias to previous version · `git revert`; careful with DB migrations |
| Env-specific config | 12-factor: env vars / SSM paths per env, `pydantic-settings`, secrets in Secrets Manager |
| Team standards | Automated style, template, branching, PR template + checklist, definition of done, docs, pairing |
