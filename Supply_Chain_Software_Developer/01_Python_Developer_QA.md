# Python Developer – Software Developer (Supply Chain Analytics) Interview Q&A

Simple, interview-ready answers for the Python part of the role: core concepts (quick answers with links), coding questions, and real scenarios like huge files, slow scripts, API pulls and random crashes – with inventory, SKU and warehouse examples.

> Core Python is already covered in detail in [Python_Interview_QA.md](../Python_Interview_QA.md) and [Pandas_Interview_QA.md](../Pandas_Interview_QA.md) – this file links there instead of repeating it. Related files: [04_REST_API_Integration_QA.md](04_REST_API_Integration_QA.md), [05_FastAPI_Backend_QA.md](05_FastAPI_Backend_QA.md), [06_Production_Debugging_Monitoring_QA.md](06_Production_Debugging_Monitoring_QA.md).

## Table of Contents

1. [Python Basics – Quick Answers](#1-python-basics--quick-answers)
2. [Coding Questions](#2-coding-questions)
3. [Scenario Questions](#3-scenario-questions)
4. [Quick Revision – Cheat Sheet](#4-quick-revision--cheat-sheet)

---

# 1. Python Basics – Quick Answers

These are all answered in full (with 🎤 spoken answers) in the existing notes. Revise the one-liner here, then open the link if you need more.

| #   | Question                          | Quick answer                                                                                              | Full answer |
| --- | --------------------------------- | --------------------------------------------------------------------------------------------------------- | ----------- |
| 1   | List vs tuple vs set vs dict      | List = ordered, changeable; tuple = ordered, fixed; set = unique items, fast `in`; dict = key → value, fast lookup | [Full answer](../Python_Interview_QA.md#q1-list-vs-tuple-vs-set-vs-dict) |
| 2   | Mutable vs immutable              | Mutable (list, dict, set) can change in place; immutable (int, str, tuple) can't – a "change" makes a new object | [Full answer](../Python_Interview_QA.md#q4-mutable-vs-immutable) |
| 3   | Comprehensions                    | One-line way to build a list/dict/set from a loop + optional filter                                        | [Full answer](../Python_Interview_QA.md#q6-comprehensions) |
| 4   | `*args` / `**kwargs`              | Extra positional args as a tuple / extra keyword args as a dict                                            | [Full answer](../Python_Interview_QA.md#q1-args-and-kwargs) |
| 5   | Shallow vs deep copy              | Shallow copies the outer object but shares nested ones; deep copies everything                            | [Full answer](../Python_Interview_QA.md#q1-shallow-copy-vs-deep-copy) |
| 6   | Decorators                        | A function that wraps another to add behaviour (retry, timing, logging) without changing it               | [Full answer](../Python_Interview_QA.md#q1-what-is-a-decorator) |
| 7   | Generators & iterators            | Iterator = object with `__next__`; generator = easy iterator made with `yield`, produces values lazily     | [Iterators](../Python_Interview_QA.md#q1-iterable-vs-iterator), [Generators](../Python_Interview_QA.md#q2-what-is-a-generator-why-use-it) |
| 8   | `yield` vs `return`               | `return` ends the function with one value; `yield` pauses it and resumes on the next call                 | [Full answer](../Python_Interview_QA.md#q3-return-vs-yield) |
| 9   | Exception handling                | `try / except / else / finally`; catch specific errors, log them, re-raise or use custom exceptions        | [Full answer](../Python_Interview_QA.md#q1-try--except--else--finally), [Custom](../Python_Interview_QA.md#q2-custom-exceptions) |
| 10  | `is` vs `==`                      | `is` = same object in memory; `==` = same value. Use `is` only for `None`                                  | [Full answer](../Python_Interview_QA.md#q6-is-vs-) |
| 11  | `lambda`, `map`, `filter`, `reduce` | Small anonymous function; apply to all / keep matching / fold into one value                            | [Lambda](../Python_Interview_QA.md#q3-lambda-functions), [map/filter/reduce](../Python_Interview_QA.md#q4-map-filter-reduce) |
| 12  | Multithreading vs multiprocessing | Threads for I/O-bound work (APIs, DB, S3); processes for CPU-bound work                                    | [Full answer](../Python_Interview_QA.md#11-threading-vs-multiprocessing-vs-asyncio) |
| 13  | GIL                               | Lock in CPython – only one thread runs Python bytecode at a time; released while waiting on I/O           | [Full answer](../Python_Interview_QA.md#q3-what-is-the-gil) |
| 14  | Optimise Python for large datasets | Profile first, vectorise, read less (`usecols`, Parquet), chunk, right dtypes, then DuckDB/Polars/Spark   | [Pandas speed](../Pandas_Interview_QA.md#q1-how-do-you-make-pandas-faster), [Q26](#q26-a-script-takes-30-minutes--how-do-you-optimise-it), [Q27](#q27-how-do-you-process-a-5-gb-csv-file) |
| 15  | Memory management                 | Private heap + reference counting + garbage collector for reference cycles                                | [Full answer](../Python_Interview_QA.md#q2-how-does-python-manage-memory) |

**Supply-chain one-liners you can quote:**

```python
unique_skus = {"SKU-1", "SKU-2", "SKU-1"}            # set -> {'SKU-1', 'SKU-2'}
stock = {("SKU-1", "PUNE"): 120, ("SKU-1", "DELHI"): 40}   # tuple as a dict key
low_stock = [sku for (sku, wh), qty in stock.items() if qty < 50]   # ['SKU-1']
```

---

# 2. Coding Questions

## Q16. Process a CSV with 10 million records

**Idea:** never load all 10 million rows into a list. Stream the file and keep only what you need (a running total, a batch).

**Plain Python – one row in memory at a time:**

```python
import csv
from collections import defaultdict

def stock_by_warehouse(path):
    totals = defaultdict(int)
    with open(path, newline="", encoding="utf-8") as f:
        for row in csv.DictReader(f):              # streams row by row
            totals[row["warehouse"]] += int(row["qty"])
    return dict(totals)
```

**Pandas – chunks of 1 million rows, only the needed columns:**

```python
import pandas as pd

parts = []
for chunk in pd.read_csv("inventory.csv", usecols=["warehouse", "qty"],
                         dtype={"qty": "int32"}, chunksize=1_000_000):
    parts.append(chunk.groupby("warehouse")["qty"].sum())   # small result per chunk

totals = pd.concat(parts).groupby(level=0).sum()             # combine the partial sums
```

| Option                  | When                                                    |
| ----------------------- | ------------------------------------------------------- |
| `csv` module streaming  | Simple row logic, minimal memory                        |
| Pandas `chunksize`      | You want DataFrame operations per chunk                 |
| DuckDB / Polars         | Group-bys and joins on the whole file – much faster ([Q27](#q27-how-do-you-process-a-5-gb-csv-file)) |
| PySpark / AWS Glue      | Many such files, or data keeps growing                  |

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the key with 10 million rows is not to load everything into memory at once. I stream the file instead.

If the logic is simple, like summing stock per warehouse, I use `csv.DictReader` and loop row by row, keeping only a running total in a dictionary, so memory stays almost constant. If I need DataFrame operations, I use Pandas with `chunksize`, read only the columns I need with `usecols`, set small data types, and combine the partial results at the end.

For heavy group-bys or joins on the full file, I would use DuckDB or Polars, which are much faster on one machine, and if this becomes a regular large workload, I would move it to PySpark or AWS Glue.

</details>

---

## Q17. Find duplicates in a list

```python
from collections import Counter

skus = ["A1", "B2", "A1", "C3", "B2"]
[s for s, c in Counter(skus).items() if c > 1]     # ['A1', 'B2']
```

O(n) with `Counter`; a nested loop would be O(n²). [Full answer](../Python_Interview_QA.md#q4-find-duplicates-in-a-list)

---

## Q18. First non-repeating character

```python
from collections import Counter

def first_unique(items):
    counts = Counter(items)              # pass 1: count everything
    for x in items:                      # pass 2: first one with count 1
        if counts[x] == 1:
            return x
    return None

first_unique("swiss")                          # 'w'
first_unique(["A1", "B2", "A1", "C3", "B2"])   # 'C3' – same code works for SKUs
```

- **Time:** O(n) – two passes. **Space:** O(k) for the unique items.
- Order is kept because the second loop goes over the original sequence, not over the `Counter`.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the simplest efficient solution is two passes. In the first pass I count every character with `Counter`. In the second pass I loop over the original string again and return the first character whose count is one. If nothing qualifies, I return `None`.

This is O(n) time, because each pass is linear, and the extra space is only for the unique characters. A nested loop that checks every character against every other one would be O(n²).

The same function works on any sequence, so for example I could use it to find the first SKU that appears only once in a scan log.

</details>

---

## Q19. Word frequency

```python
import re
from collections import Counter

text = "Late delivery. Delivery delayed; late again!"
words = re.findall(r"[a-z']+", text.lower())   # lower-case + strip punctuation
Counter(words).most_common(2)                  # [('late', 2), ('delivery', 2)]
```

Lower-case and remove punctuation first, otherwise "Delivery" and "delivery." count as different words. [Full answer](../Python_Interview_QA.md#q3-count-frequency-of-words--characters)

---

## Q20. Merge two dicts

```python
defaults = {"uom": "EA", "reorder_level": 10, "warehouse": "PUNE"}
overrides = {"reorder_level": 25}

merged = defaults | overrides        # Python 3.9+ -> right side wins on common keys
merged = {**defaults, **overrides}   # same result, works on older versions
defaults.update(overrides)           # changes `defaults` in place
```

| Way                 | New dict? | Common keys              |
| ------------------- | --------- | ------------------------ |
| `a \| b`            | Yes       | Value from `b` wins      |
| `{**a, **b}`        | Yes       | Value from `b` wins      |
| `a.update(b)` / `a \|= b` | No (in place) | Value from `b` wins |
| `Counter(a) + Counter(b)` | Yes | Values are **added** – [Full answer](../Python_Interview_QA.md#q13-merge-two-dicts--sum-values-for-common-keys) |

All of these are **shallow** – nested dicts are not merged, the right-hand nested dict replaces the left one.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the modern way is the pipe operator, `a | b`, from Python 3.9, which returns a new dictionary where the right side wins on common keys. Before 3.9, I would use `{**a, **b}`, and if I want to change the first dictionary in place, I use `update`.

A typical use is merging default settings with overrides, for example a default reorder level that one warehouse overrides.

If the interviewer wants values added for common keys instead of replaced, I would use `Counter` addition or a loop with `get`. And I would mention these merges are shallow, so nested dictionaries are replaced, not merged.

</details>

---

## Q21. Remove duplicate dicts from a list (keep order)

Dicts are not hashable, so `set(rows)` fails. Turn each dict into a hashable **key**, remember the keys you've seen, and keep the first occurrence.

```python
def dedupe(rows, keys=None):
    """Keep the first row for each key. keys=None -> compare the whole dict."""
    seen, out = set(), []
    for row in rows:
        k = tuple(row[c] for c in keys) if keys else tuple(sorted(row.items()))
        if k not in seen:
            seen.add(k)
            out.append(row)
    return out

rows = [
    {"sku": "A1", "warehouse": "PUNE", "qty": 10},
    {"sku": "B2", "warehouse": "PUNE", "qty": 5},
    {"sku": "A1", "warehouse": "PUNE", "qty": 10},   # exact duplicate
    {"sku": "A1", "warehouse": "PUNE", "qty": 7},    # same business key, new qty
]
dedupe(rows)                           # 3 rows – only the exact duplicate removed
dedupe(rows, keys=["sku", "warehouse"])  # 2 rows – one per (sku, warehouse)
```

- `sorted(row.items())` makes `{"a":1,"b":2}` and `{"b":2,"a":1}` the same key.
- If values are nested (lists/dicts), use `json.dumps(row, sort_keys=True)` as the key instead.
- Want the **latest** row per key, not the first? See [keep the latest record per ID](../Python_Interview_QA.md#q15-keep-the-latest-record-per-id-deduplication).
- In Pandas: `df.drop_duplicates(subset=["sku", "warehouse"], keep="first")`.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the problem is that dictionaries are not hashable, so I can't just put them in a set. So I convert each dictionary into a hashable key, keep a set of keys I have already seen, and append a row to the output only the first time I see its key. That keeps the original order and runs in O(n).

For an exact duplicate check, the key is a tuple of the sorted items, so key order inside the dict doesn't matter. In real data, I usually dedupe on a business key instead, like SKU plus warehouse.

If values are nested, I use `json.dumps` with `sort_keys` as the key. And with a DataFrame, I would simply use `drop_duplicates` with a subset.

</details>

---

## Q22. Process large files without loading everything

Loop over the file object (one line at a time) and **batch** with a generator. [Full answer](../Python_Interview_QA.md#q2-read-a-large-file-without-loading-it-all)

```python
import csv
from itertools import batched          # Python 3.12+ (older: use islice in a loop)

def read_rows(path):
    with open(path, newline="", encoding="utf-8") as f:
        yield from csv.DictReader(f)   # generator – nothing is loaded up front

for batch in batched(read_rows("shipments.csv"), 5_000):
    load_to_db(batch)                  # e.g. executemany / COPY – memory stays flat
```

Same pattern for `gzip.open(...)` files, S3 objects (`get_object()["Body"].iter_lines()`), and Pandas `chunksize` ([link](../Pandas_Interview_QA.md#q2-read-a-file-too-big-for-memory)).

---

## Q23. Logging

Basics (levels, `basicConfig`, format) → [Full answer](../Python_Interview_QA.md#q4-logging-instead-of-print). What matters in production:

```python
import logging

log = logging.getLogger(__name__)      # one logger per module

def load_batch(batch_id, rows):
    log.info("Loading batch %s with %d rows", batch_id, len(rows))  # lazy % formatting
    try:
        save(rows)
    except Exception:
        log.exception("Load failed for batch %s", batch_id)   # ERROR + full traceback
        raise
```

- Configure logging **once** at the entry point (`main`, Lambda handler, FastAPI startup), not in every module.
- Log **context**: job id, file name, SKU/warehouse, row counts – so one log line answers "what failed and where".
- In containers / Lambda, log to **stdout** → CloudWatch. Consider **JSON logs** so you can search by field.
- Use `log.exception` inside `except` to keep the traceback. Never log passwords, tokens or personal data.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, logging is what makes production support possible, so I use the `logging` module, never `print`.

I create one logger per module with `getLogger(__name__)` and configure the format and level once at the entry point. I log the important events with context, like the job id, file name and row counts, so when something fails I can see exactly which batch or SKU caused it. Inside an `except` block I use `log.exception`, which records the full traceback, and then re-raise if the job should fail.

In AWS the logs go to stdout and then CloudWatch, and I prefer structured JSON logs so I can filter by fields. I also make sure no secrets or personal data are logged.

</details>

---

## Q24. How do you create reusable modules and packages?

**Module** = one `.py` file. **Package** = a folder of modules ([basics](../Python_Interview_QA.md#q1-module-vs-package-vs-library)). To reuse code across pipelines, make it an installable package:

```text
inventory-tools/
├── pyproject.toml            # name, version, dependencies, build settings
├── README.md
├── src/
│   └── inventory_tools/
│       ├── __init__.py       # marks the package + defines the public API
│       ├── io.py             # read/write CSV, Parquet, S3
│       ├── transforms.py     # cleaning functions (standardise SKU, units)
│       └── validation.py     # data quality rules
└── tests/
    └── test_transforms.py
```

**`__init__.py` – what users import:**

```python
from .transforms import standardise_sku
from .validation import validate_rows

__all__ = ["standardise_sku", "validate_rows"]
__version__ = "0.1.0"
```

**`pyproject.toml` – the modern single config file:**

```toml
[build-system]
requires = ["setuptools>=68"]
build-backend = "setuptools.build_meta"

[project]
name = "inventory-tools"
version = "0.1.0"
requires-python = ">=3.10"
dependencies = ["pandas>=2.0", "pydantic>=2"]

[project.optional-dependencies]
dev = ["pytest", "ruff"]
```

**Use it:**

```bash
pip install -e ".[dev]"     # editable install – code changes apply without reinstalling
python -m build             # builds a wheel to share (private index, CodeArtifact, or git tag)
```

```python
from inventory_tools import standardise_sku   # works from any project / notebook
```

**What makes code reusable:** small functions with one job, inputs passed in (no hard-coded paths or credentials), no side effects on import, type hints and docstrings, unit tests, and version numbers so pipelines can pin a version.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a module is a single Python file and a package is a folder of modules with an `__init__.py`. To make code reusable across pipelines, I turn it into an installable package.

I use a `src` layout, with modules split by responsibility, like I/O, transformations and validation, plus a `tests` folder. The `__init__.py` exposes the public functions, so users import from the package name and not from internal files. All metadata and dependencies go in `pyproject.toml`.

During development I install it with `pip install -e`, the editable mode, so changes apply immediately. To share it, I build a wheel and publish it to a private index or install it from a git tag.

I also keep functions small and pure, pass config in instead of hard-coding it, and add unit tests and version numbers.

</details>

---

## Q25. Make multiple API requests concurrently

API calls are **I/O-bound** – the program mostly waits for the network – so threads or asyncio give a big speed-up ([concurrency basics](../Python_Interview_QA.md#11-threading-vs-multiprocessing-vs-asyncio)).

**Option 1 – `ThreadPoolExecutor` (simple, works with `requests`):**

```python
from concurrent.futures import ThreadPoolExecutor, as_completed
import requests

def fetch_stock(sku):
    r = requests.get(f"https://api.example.com/stock/{sku}", timeout=10)
    r.raise_for_status()
    return r.json()

def fetch_all(skus, workers=10):
    results, errors = {}, {}
    with ThreadPoolExecutor(max_workers=workers) as pool:      # max 10 calls at once
        futures = {pool.submit(fetch_stock, s): s for s in skus}
        for fut in as_completed(futures):
            sku = futures[fut]
            try:
                results[sku] = fut.result()
            except Exception as e:                              # one failure doesn't stop the rest
                errors[sku] = str(e)
    return results, errors
```

**Option 2 – `asyncio` + `httpx` with a `Semaphore` (best for hundreds/thousands of calls):**

```python
import asyncio
import httpx

async def fetch_stock(client, sem, sku):
    async with sem:                                # caps how many requests are in flight
        r = await client.get(f"/stock/{sku}")
        r.raise_for_status()
        return r.json()

async def fetch_all(skus, limit=20):
    sem = asyncio.Semaphore(limit)
    async with httpx.AsyncClient(base_url="https://api.example.com", timeout=10) as client:
        tasks = [fetch_stock(client, sem, s) for s in skus]
        return await asyncio.gather(*tasks, return_exceptions=True)   # errors come back as values

results = asyncio.run(fetch_all(["SKU-1", "SKU-2", "SKU-3"]))
```

| | `ThreadPoolExecutor` | `asyncio` + `httpx` |
| --- | --- | --- |
| Library | `requests` (sync) | `httpx.AsyncClient` / `aiohttp` |
| Scale | Tens of calls | Hundreds to thousands |
| Limit concurrency | `max_workers` | `asyncio.Semaphore(n)` |
| Code style | Normal functions | `async` / `await` everywhere |

Always add: **timeouts**, a **concurrency cap** (respect the API's rate limit), **retries with backoff** for 429/5xx, and collect errors per item. More on API integration in [04_REST_API_Integration_QA.md](04_REST_API_Integration_QA.md).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, API calls are I/O-bound, so most of the time is spent waiting on the network. That means threads or asyncio work well here, even with the GIL.

For tens of calls, I use `ThreadPoolExecutor` with `requests`, setting `max_workers` to limit concurrency. I submit one task per SKU and collect results with `as_completed`, catching errors per item so one failure doesn't stop the batch.

For hundreds or thousands of calls, I use asyncio with `httpx.AsyncClient`. I share one client for connection reuse, wrap each request in an `asyncio.Semaphore` to cap how many are in flight, and run them with `asyncio.gather`.

In both cases I always set timeouts, respect the API's rate limit, and retry 429 or 5xx errors with backoff.

</details>

---

# 3. Scenario Questions

## Q26. A script takes 30 minutes – how do you optimise it?

**Rule: measure first, then fix the biggest hotspot, then measure again.** Guessing usually optimises the wrong thing.

**Step 1 – Profile:**

```bash
python -m cProfile -s cumtime run_job.py | head -30      # which functions take the time
```

```python
import cProfile
import pstats

with cProfile.Profile() as prof:
    run_job()
pstats.Stats(prof).sort_stats("cumulative").print_stats(10)   # top 10 slowest call paths
```

For line-by-line detail inside one slow function, use `line_profiler` (`@profile` + `kernprof -l -v run_job.py`). Often you'll find most time is in one place: a loop, a DB call per row, or an API call per row.

**Step 2 – Fix the common causes:**

| Cause found                         | Fix                                                                  |
| ----------------------------------- | -------------------------------------------------------------------- |
| `x in big_list` inside a loop       | Use a **set / dict** – O(1) lookup instead of O(n)                   |
| Row-by-row Pandas (`iterrows`, `apply(axis=1)`) | **Vectorise** column operations                          |
| One DB insert / query per row       | **Batch**: `executemany`, `COPY`, bulk insert, one query with `IN` / join |
| One API call per row, one at a time | **Concurrency** (threads/async – [Q25](#q25-make-multiple-api-requests-concurrently)) + batch endpoints |
| Same lookup / API call repeated     | **Cache** – `functools.lru_cache` or a dict                          |
| Reading a huge CSV every run        | Read only needed columns, convert to **Parquet**, filter early       |
| Heavy CPU work                      | **Multiprocessing** (`ProcessPoolExecutor`)                          |
| Data simply too big                 | **DuckDB / Polars** on one machine, or **PySpark / Glue**            |

**Two typical before/after fixes:**

```python
# Before: O(n*m) – `in` scans the whole list for every row
active = [r for r in rows if r["sku"] in active_sku_list]
# After: O(n) – set lookup is constant time
active_skus = set(active_sku_list)
active = [r for r in rows if r["sku"] in active_skus]
```

```python
# Before: Python loop over rows
for i, row in df.iterrows():
    df.at[i, "stock_value"] = row["qty"] * row["unit_cost"]
# After: one vectorised operation (runs in C)
df["stock_value"] = df["qty"] * df["unit_cost"]
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the first step is always to measure, not guess. I run the script with `cProfile` and sort by cumulative time to see which functions take the most time, and if needed I use `line_profiler` on the slowest function.

Usually the cause is one of a few things. Membership checks on a big list, which I change to a set or dictionary. Row-by-row Pandas code, which I vectorise. A database insert or API call per row, which I batch or run concurrently. Or repeated lookups, which I cache.

Then I look at I/O: reading only the needed columns, using Parquet instead of CSV, and filtering early. For CPU-heavy work I use multiprocessing, and if the data is just too big, DuckDB, Polars or Spark.

After each change I measure again, so I can show the real improvement.

</details>

---

## Q27. How do you process a 5 GB CSV file?

On a laptop or small server, 5 GB of CSV can easily become 15–30 GB in a Pandas DataFrame – so **don't `pd.read_csv()` it in one go**.

| Option                          | How                                                    | Best when                              |
| ------------------------------- | ------------------------------------------------------ | -------------------------------------- |
| **Pandas chunks**               | `read_csv(chunksize=...)`, `usecols`, `dtype` ([Q16](#q16-process-a-csv-with-10-million-records)) | Existing Pandas logic, row-wise cleaning |
| **DuckDB**                      | Run SQL directly on the CSV file – streams, multi-core | Aggregations / joins, analysts know SQL |
| **Polars lazy (`scan_csv`)**    | Builds a query plan, reads only needed columns, streams | Fast DataFrame-style code              |
| **Convert to Parquet once**     | Columnar + compressed – often 5–10× smaller, much faster to read | The file is read again and again |
| **PySpark / AWS Glue**          | Distributed processing                                 | Many big files / daily volume          |

**DuckDB – SQL straight on the file, then convert to Parquet:**

```python
import duckdb

totals = duckdb.sql("""
    SELECT warehouse, SUM(qty) AS total_qty
    FROM read_csv('inventory_5gb.csv')
    GROUP BY warehouse
""").df()

duckdb.sql("""
    COPY (SELECT * FROM read_csv('inventory_5gb.csv'))
    TO 'inventory.parquet' (FORMAT parquet)
""")
```

**Polars – lazy scan + streaming engine:**

```python
import polars as pl

totals = (
    pl.scan_csv("inventory_5gb.csv")              # nothing is read yet
      .filter(pl.col("qty") > 0)
      .group_by("warehouse")
      .agg(pl.col("qty").sum().alias("total_qty"))
      .collect(engine="streaming")                # processes the file in batches
)

pl.scan_csv("inventory_5gb.csv").sink_parquet("inventory.parquet")   # CSV -> Parquet
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the main risk with a 5 GB CSV is memory, because in Pandas it can expand to several times its file size. So I would not load it in one go.

If I'm reusing existing Pandas logic, I read it in chunks with `chunksize`, only the needed columns, and proper data types, and combine partial results.

For aggregations, my preferred option is DuckDB, because it can run SQL directly on the CSV file, streams the data and uses all CPU cores. Polars with `scan_csv` is similar, a lazy query that only reads what it needs.

If the file will be read again and again, I convert it once to Parquet, which is much smaller and faster. And if this is a daily, growing volume, I'd move it to PySpark or AWS Glue.

</details>

---

## Q28. An API returns 100,000 records but memory is limited

**Idea:** never build one big list. Fetch **page by page** with a generator, and **write each page out** before fetching the next.

```python
import json
import requests

def fetch_pages(url, page_size=1000):
    """Yield one page of records at a time."""
    page = 1
    with requests.Session() as s:                         # reuses the connection
        while True:
            r = s.get(url, params={"page": page, "page_size": page_size}, timeout=30)
            r.raise_for_status()
            items = r.json()["items"]
            if not items:
                break
            yield items                                   # only one page in memory
            page += 1

with open("shipments.jsonl", "w", encoding="utf-8") as out:
    for items in fetch_pages("https://api.example.com/shipments"):
        for item in items:
            out.write(json.dumps(item) + "\n")            # written immediately, then freed
```

- **Write target:** JSON Lines file, or one Parquet part file per N pages to S3 (`part-0001.parquet` …), or bulk insert into a staging table.
- **Cursor pagination** (`next_cursor`) is safer than page numbers if data changes during the pull.
- **Checkpoint** the last page/cursor so a failure at page 80 resumes from 80, not 1.
- **Retries with backoff** for 429/5xx; respect rate limits.
- If the API sends everything in **one huge response**, stream it: `requests.get(url, stream=True)` + an incremental JSON parser (e.g. `ijson`).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the trick is to never hold all 100,000 records in memory. I use the API's pagination and write a generator that yields one page at a time.

The caller loops over the generator and writes each page out immediately, for example as JSON Lines, Parquet part files in S3, or a bulk insert into a staging table. Once a page is written, it's freed, so memory stays at the size of one page, no matter how many records there are.

I prefer cursor-based pagination if the API supports it, because offsets can skip or repeat rows when data changes. I also save a checkpoint of the last page, so the job can resume after a failure, and add retries with backoff for rate limits and server errors.

</details>

---

## Q29. The application crashes randomly in production – how do you investigate?

"Random" usually means "depends on something we're not looking at yet" – input data, memory, time of day, load, or a dependency. Work step by step:

| Step | What to do |
| ---- | ---------- |
| 1. **Collect facts** | When does it crash? How often? Which job / input / endpoint? Read the logs around the crash time (CloudWatch, app logs). |
| 2. **Check the exit reason** | Exit code **137** = killed (often the **OOM killer**, or ECS/Kubernetes memory limit); **139** = segfault (native library); Lambda "Task timed out" or "Runtime exited". Check `dmesg`, ECS stopped reason, pod events. |
| 3. **Make sure crashes are logged** | Log uncaught exceptions with traceback, enable `faulthandler`, add context (job id, file, request id). |
| 4. **Check resources** | Memory growing over time (leak), CPU, disk full, too many open files / DB connections, connection pool exhausted. |
| 5. **Find the pattern** | Only for big files? Only at peak hours? Only when two jobs run together (race condition)? After a deploy? When an upstream API is slow? |
| 6. **Reproduce** | Same input file, same data volume, same version and config – locally or in staging. Add a test for it. |
| 7. **Fix + prevent** | Fix the root cause, then add alerts (memory, error rate, restarts) and a runbook entry. |

**Make sure every crash leaves a trace:**

```python
import faulthandler
import logging
import sys

logging.basicConfig(level=logging.INFO,
                    format="%(asctime)s %(levelname)s %(name)s %(message)s")
log = logging.getLogger("inventory_job")

faulthandler.enable()            # prints a traceback even on a hard crash (segfault)

def log_uncaught(exc_type, exc, tb):
    log.critical("Uncaught exception", exc_info=(exc_type, exc, tb))

sys.excepthook = log_uncaught    # anything not caught still ends up in the logs
```

**Find a memory leak with `tracemalloc`:**

```python
import tracemalloc

tracemalloc.start()
before = tracemalloc.take_snapshot()
run_batch()                                    # the suspicious code
after = tracemalloc.take_snapshot()
for stat in after.compare_to(before, "lineno")[:5]:
    print(stat)                                # top 5 lines where memory grew
```

Common real causes: a file bigger than usual (OOM), a cache or global list that keeps growing, an unhandled bad record (e.g. `None` in a numeric column), timeouts to a slow dependency, or DB connections not being closed. More in [06_Production_Debugging_Monitoring_QA.md](06_Production_Debugging_Monitoring_QA.md).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a random crash usually isn't random. It depends on something like input size, memory, load or a dependency, so my job is to find that pattern.

First I collect facts: when it happens, how often, and what the logs show just before the crash. I check the exit reason, because exit code 137 usually means the process was killed for using too much memory, while a timeout or a segfault points somewhere else.

If the logs don't show the error, I first make sure crashes are recorded, by logging uncaught exceptions and enabling `faulthandler`. Then I check memory and connections over time, and use `tracemalloc` if memory keeps growing.

Once I see a pattern, I reproduce it with the same input and config in staging, fix the root cause, add a test, and set up alerts so we catch it earlier next time.

</details>

---

## Q30. Design a reusable data validation and transformation framework

**Design – keep each part small and pluggable:**

| Layer | Job | Example |
| ----- | --- | ------- |
| **Schema** | Types, required fields, ranges, basic cleaning | Pydantic model `InventoryRow` |
| **Business rules** | Named checks that can be switched on per dataset | `known_warehouse`, `not_future_date` |
| **Config** | Which rules / transforms run for which dataset | YAML or JSON per feed |
| **Pipeline** | Run steps in order, split **valid** vs **invalid with reasons** | `validate(rows, rules)` |
| **Output** | Valid rows → load; invalid rows → quarantine table/file; summary counts → logs/alerts | `invalid: [{row, data, reasons}]` |
| **Tests** | Unit test every rule and transform | `pytest` |

```python
from dataclasses import dataclass, field
from datetime import date
from typing import Callable
from pydantic import BaseModel, Field, ValidationError, field_validator

class InventoryRow(BaseModel):                 # schema layer
    sku: str = Field(min_length=3)
    warehouse: str
    qty: int = Field(ge=0)
    snapshot_date: date

    @field_validator("sku", "warehouse")
    @classmethod
    def standardise(cls, v: str) -> str:       # transformation: trim + upper-case
        return v.strip().upper()

RULES: dict[str, Callable[[InventoryRow], bool]] = {      # business rules registry
    "known_warehouse": lambda r: r.warehouse in {"PUNE", "DELHI", "CHENNAI"},
    "not_future_date": lambda r: r.snapshot_date <= date.today(),
}

@dataclass
class Result:
    valid: list = field(default_factory=list)
    invalid: list = field(default_factory=list)

def validate(rows, rule_names):
    result = Result()
    for i, raw in enumerate(rows):
        try:
            row = InventoryRow(**raw)
        except ValidationError as e:
            reasons = [f"{'.'.join(map(str, err['loc']))}: {err['msg']}" for err in e.errors()]
            result.invalid.append({"row": i, "data": raw, "reasons": reasons})
            continue
        failed = [name for name in rule_names if not RULES[name](row)]
        if failed:
            result.invalid.append({"row": i, "data": raw, "reasons": failed})
        else:
            result.valid.append(row.model_dump())
    return result

config = {"inventory_feed": ["known_warehouse", "not_future_date"]}   # usually from YAML
raw_rows = [
    {"sku": " a100 ", "warehouse": "pune", "qty": "12", "snapshot_date": "2026-01-05"},
    {"sku": "B200", "warehouse": "PUNE", "qty": -3, "snapshot_date": "2026-01-05"},
    {"sku": "C300", "warehouse": "MUMBAI", "qty": 4, "snapshot_date": "2026-01-05"},
]
res = validate(raw_rows, config["inventory_feed"])
# res.valid   -> [{'sku': 'A100', 'warehouse': 'PUNE', 'qty': 12, 'snapshot_date': date(2026, 1, 5)}]
# res.invalid -> row 1: ['qty: Input should be greater than or equal to 0']
#                row 2: ['known_warehouse']
```

- **Adding a new feed** = new model + a config entry; no change to the framework code.
- **At scale**, apply the same idea with vectorised checks (Pandas masks, Pandera, Great Expectations, or Spark expressions) instead of row-by-row objects – see [Pandas: validate and split](../Pandas_Interview_QA.md#scenario-2-validate-and-split-into-good-and-bad-rows).
- **Thresholds:** fail the whole load if, say, more than 5% of rows are invalid, instead of silently loading a broken file.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a good validation framework separates what to check from how it runs, so new datasets can be added through config instead of new code.

I would have a schema layer, for example a Pydantic model per dataset, which checks types, required fields and ranges, and does basic cleaning like trimming and upper-casing SKUs. On top of that, a registry of named business rules, like "warehouse must be known" or "date can't be in the future", and a config file that says which rules apply to which feed.

The pipeline runs every row through the schema and rules and splits the output into valid rows and invalid rows with clear reasons. Valid rows get loaded, invalid ones go to a quarantine table, and the counts are logged and alerted if they cross a threshold.

Every rule has unit tests, and for large volumes I'd apply the same design with vectorised checks in Pandas or Spark.

</details>

---

# 4. Quick Revision – Cheat Sheet

| Question                              | One-line answer                                                                          |
| ------------------------------------- | ---------------------------------------------------------------------------------------- |
| List / tuple / set / dict             | Ordered changeable / ordered fixed / unique / key → value                                |
| GIL                                   | One thread runs Python bytecode at a time – threads for I/O, processes for CPU           |
| Generator                             | `yield` – lazy values, constant memory                                                   |
| 10 million row CSV                    | Stream with `csv.DictReader` or Pandas `chunksize` + `usecols`; DuckDB for aggregations  |
| Find duplicates                       | `Counter` → keep count > 1, O(n)                                                         |
| First non-repeating character         | `Counter` pass, then loop original sequence for first count == 1                         |
| Word frequency                        | Lower-case, `re.findall`, `Counter.most_common`                                          |
| Merge dicts                           | `a \| b` or `{**a, **b}` (right wins); `Counter` to add values                           |
| Remove duplicate dicts                | Hashable key (`tuple(sorted(d.items()))` or business key) + `seen` set                   |
| Large file                            | Loop over the file + generator + `itertools.batched`                                     |
| Logging                               | `getLogger(__name__)`, configure once, context in every line, `log.exception`            |
| Reusable package                      | `src/` layout, `__init__.py` public API, `pyproject.toml`, `pip install -e .`            |
| Concurrent API calls                  | `ThreadPoolExecutor` (tens) or `asyncio` + `httpx` + `Semaphore` (thousands)             |
| Slow script                           | Profile (`cProfile`) → set/dict, vectorise, batch DB/API, cache, parallelise             |
| 5 GB CSV                              | Chunks, DuckDB SQL on file, Polars `scan_csv`, convert to Parquet                        |
| 100k API records, low memory          | Paginate with a generator, write each page out, checkpoint                               |
| Random production crash               | Logs + exit code (137 = OOM), log uncaught errors, `tracemalloc`, reproduce, alert       |
| Validation framework                  | Pydantic schema + rule registry + config + valid/invalid with reasons + tests            |
