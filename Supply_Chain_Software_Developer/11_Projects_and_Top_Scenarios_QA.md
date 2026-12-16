# Projects & Top Scenarios – Software Developer (Supply Chain Analytics) Interview Prep

Your introduction, the Auxilo and Fedfina project deep-dives, ownership questions, and the 15 scenarios most likely to come up – with where each one is answered.

> **Say only what you actually built.** The design points below (how a split, a retry or a check *can* be done) are there to help you explain – if your implementation was different, describe yours, and say "I didn't do that part, but I would do it like this" for anything you didn't build.

## Table of Contents

1. [Tell Me About Yourself](#1-tell-me-about-yourself)
2. [Project: Auxilo API Modernisation](#2-project-auxilo-api-modernisation)
3. [Project: Fedbank / Fedfina Data Lake](#3-project-fedbank--fedfina-data-lake)
4. [Ownership & Experience Questions](#4-ownership--experience-questions)
5. [Top 15 Must-Prepare Scenarios](#5-top-15-must-prepare-scenarios)
6. [Gaps to Close Before the Interview](#6-gaps-to-close-before-the-interview)

---

# 1. Tell Me About Yourself

Keep it to 60–90 seconds, then let the interviewer choose what to dig into.

"Hi, I'm Vishal. I have around 3.8 years of experience as a Python developer and data engineer, building backend APIs, data pipelines and cloud integrations, and more recently AI applications on top of business data.

Currently I'm at AI-TECH-TURE Labs, working on a platform called Samuel. I optimised a demand-planning process from about 40 minutes to 6 minutes using Pandas vectorisation and parallel batch processing. I built a sales forecasting platform with Python, FastAPI and MongoDB that handles more than 50,000 transactions a day, and a natural-language-to-SQL agent with LangGraph and Groq.

Before that, at Applied Cloud Computing, I was a backend developer on Auxilo's API modernisation: FastAPI on AWS Lambda, more than 200 APIs, two PAN verification vendors with an 80/20 traffic split, and about 40% faster responses. As a data engineer, I migrated Fedfina's on-premises SQL Server data to an AWS data lake with DMS, Glue and PySpark, cutting ETL time by about 30%, and automated daily ingestion of over 2 million records for Federal Bank.

This role brings together what I enjoy most – Python backends, pipelines, API integrations, keeping things running in production, and AI on top of analytics – and my demand-planning work gives me a good start in supply chain."

**If asked "Why this role?"** – "It's the same mix I've been working in – backend, data and AI – but applied to supply chain decisions like stock levels and replenishment, where good data has a direct business impact."

---

# 2. Project: Auxilo API Modernisation

*Applied Cloud Computing – Backend Developer.* Related basics: [Auxilo in the IIDE notes](../IIDE_Lead_Interview_Prep.md#8-project-6-auxilo--api-modernisation) (API Gateway, Lambda, blue-green vs canary vs A/B, Cognito, cold starts).

**Interviewer: "Tell me about the Auxilo project."**

"At Applied Cloud Computing I worked as a backend developer on Auxilo's API modernisation. The goal was to make the APIs faster, more scalable, more secure and easier to maintain.

We rebuilt the APIs with FastAPI running on AWS Lambda behind API Gateway, with DocumentDB for storage, and Amazon Cognito with OAuth 2.0 for authentication. I managed more than 200 APIs.

An important part was PAN verification. We integrated two external vendors, Karza and Signzy, and split traffic 80/20 between them, so we weren't dependent on one vendor and could compare them. API configuration was stored in DynamoDB, and we used Lambda versions and aliases to release changes safely and split traffic for A/B testing.

For operations we had centralised logging, CloudWatch monitoring and SNS notifications. Overall, API response time improved by about 40%."

**Architecture:**

```text
 Client applications
        │  HTTPS + OAuth 2.0 access token
        ▼
 Amazon API Gateway ──── Amazon Cognito (issues tokens; authorizer validates them)
        │
        ▼
 Lambda alias (e.g. "live") ──► Lambda versions (v1, v2 …) running FastAPI
                                   │
                                   ├──► DynamoDB   – API configuration (vendor settings, weights, timeouts, flags)
                                   ├──► DocumentDB – application data
                                   ├──► External PAN APIs: Karza (80%) / Signzy (20%)
                                   └──► SNS        – notifications
        │
        ▼
 CloudWatch Logs + Metrics + Alarms  (centralised logging and monitoring)
```

## Q1. Explain the architecture.

1. Client calls **API Gateway** with an OAuth 2.0 access token from **Cognito**.
2. API Gateway validates the token (Cognito authorizer), applies throttling, and routes to the **Lambda alias**.
3. The alias points to a **Lambda version** running the FastAPI app.
4. FastAPI validates the request (Pydantic), reads **config from DynamoDB** (cached), reads/writes **DocumentDB**, and calls external vendors where needed.
5. **SNS** sends notifications; all logs and metrics go to **CloudWatch**.

<details>
<summary>🎤 How to answer in the interview</summary>

In the Auxilo project, API Gateway was the single entry point. Clients sent an OAuth 2.0 access token issued by Amazon Cognito, and API Gateway validated it before anything reached our code, and also handled throttling.

Requests were routed to a Lambda alias, which pointed to a specific Lambda version running our FastAPI application. FastAPI validated the request with Pydantic models, read the API configuration from DynamoDB, stored and read data in DocumentDB, and called external vendors like Karza and Signzy for PAN verification.

SNS handled notifications, and all logs and metrics went to CloudWatch, so we had one place to monitor and troubleshoot. This serverless setup scaled automatically and helped us improve response time by about 40%.

</details>

---

## Q2. Why FastAPI and why Lambda?

| FastAPI | AWS Lambda |
| ------- | ---------- |
| Fast, async-capable Python framework | No servers to manage or patch |
| Request/response validation with Pydantic | Scales automatically with traffic |
| Automatic OpenAPI / Swagger docs – useful with 200+ APIs | Pay only when requests run |
| Type hints → clearer, safer code | Versions + aliases → safe releases and traffic splitting |
| Runs on Lambda through an ASGI adapter (e.g. Mangum) | Native integration with API Gateway, Cognito, CloudWatch |

**Trade-offs to mention:** cold starts (keep packages small, initialise clients outside the handler), the API Gateway integration timeout (long work goes to async/background processing), and connection reuse to databases. See [Lambda cold start](../IIDE_Lead_Interview_Prep.md#q6--what-is-a-lambda-cold-start-and-how-do-you-reduce-it).

<details>
<summary>🎤 How to answer in the interview</summary>

In the Auxilo project, we chose FastAPI because it is fast, it validates requests and responses with Pydantic, and it generates OpenAPI documentation automatically, which really helps when you manage more than 200 APIs. Type hints also make the code clearer for the whole team.

We chose Lambda because we didn't have to manage servers, it scales automatically with traffic, and we pay only for actual usage. Lambda versions and aliases also gave us safe releases and traffic splitting.

There are trade-offs. Cold starts add latency, so we kept packages small and created clients outside the handler. Long-running work doesn't suit a synchronous API call, so that should go to background processing. For an API workload like Auxilo's, the benefits clearly outweighed these limits.

</details>

---

## Q3. How did you manage 200+ APIs?

| Practice | Why it matters at 200+ APIs |
| -------- | --------------------------- |
| **Consistent project structure** (routers, schemas, services, clients) | Anyone can find code in any service |
| **Shared libraries** – auth, logging, error handling, HTTP client with retries, PII masking | Fix once, use everywhere |
| **Config-driven behaviour** (DynamoDB) – vendor URLs, weights, timeouts, flags | Change behaviour without redeploying |
| **Versioning** – Lambda versions/aliases; API versions (`/v1`, `/v2`) for breaking changes | Old clients keep working; quick rollback |
| **CI/CD** – lint, tests, build, deploy the same way for every API | No manual, one-off deployments |
| **Central logging + monitoring** – same log format, request id, CloudWatch dashboards/alarms | One place to troubleshoot |
| **Documentation** – OpenAPI generated by FastAPI | Consumers always see the current contract |

<details>
<summary>🎤 How to answer in the interview</summary>

In the Auxilo project, managing more than 200 APIs was mainly about consistency, because you can't handle that many APIs one by one.

Every API followed the same structure, and common things like authentication, logging, error handling, the HTTP client with retries and PII masking were in shared code, so a fix in one place helped every API. Settings such as vendor URLs, weights and timeouts were stored as configuration in DynamoDB, so many changes didn't need a deployment.

Releases went through the same CI/CD process, and we used Lambda versions and aliases so we could roll back quickly. All APIs logged in the same format to CloudWatch with a request id, and FastAPI generated the OpenAPI documentation, so the contract was always up to date.

</details>

---

## Q4. How did you integrate the external PAN verification APIs?

| Concern | Approach |
| ------- | -------- |
| Different vendor formats | **Adapter per vendor** (Karza adapter, Signzy adapter) behind one interface: `verify_pan(pan) -> PanResult` |
| One response for our apps | **Normalised response** – same fields and status values whichever vendor answered |
| Slow / failing vendor | **Timeouts** on every call, limited **retries with backoff** for timeouts and 5xx only |
| Vendor error codes | **Error mapping** – vendor codes → our codes (invalid PAN, vendor down, rate limited) |
| Credentials | API keys in a secrets store / encrypted config, never in code |
| Personal data | **Mask PAN in logs** (e.g. `XXXXXXX34F`), never log full responses with personal details |
| Testing | Vendor sandbox + mocked adapters in unit tests |

<details>
<summary>🎤 How to answer in the interview</summary>

In the Auxilo project, we integrated two PAN verification vendors, Karza and Signzy, and the main idea was that the rest of the system should not care which vendor answered.

Each vendor had its own adapter that handled its request format, authentication and error codes, and converted the reply into one normalised response with the same fields and statuses. Vendor error codes were mapped to our own, like invalid PAN, vendor unavailable or rate limited.

Every call had a timeout, and we retried only on timeouts and server errors, with backoff. Credentials were kept outside the code. Because PAN is personal data, it was masked in logs, and we never logged full vendor responses. This made the integration reliable and easy to switch between vendors.

</details>

---

## Q5. Why an 80/20 traffic split between Karza and Signzy?

**Why:**

- **Resilience** – no single-vendor dependency; if one is down or slow, traffic can move to the other.
- **Compare** both on real traffic – accuracy / match rate, latency, error rate, cost.
- **Gradual shift** – change the split based on results (for example 80/20 → 50/50) instead of a risky big switch.
- **Failover** – the second vendor is already integrated, tested and live.

**How it can be done** (explain the way you actually implemented it):

| Option | How |
| ------ | --- |
| Weighted Lambda alias | Alias sends 80% to one version and 20% to another – fits when the two paths are deployed as different versions |
| Weight stored in config | DynamoDB holds `{"karza": 80, "signzy": 20}`; code picks a vendor per request by weight; change the weight without redeploying |

```python
import json
import logging
import random
import re
import uuid

logging.basicConfig(level=logging.INFO, format="%(message)s")
log = logging.getLogger("pan")

# Loaded from DynamoDB once per Lambda container and cached (here: a dict)
CONFIG = {"weights": {"karza": 80, "signzy": 20}, "timeout_s": 5}


class VendorError(Exception):
    pass


def mask_pan(pan: str) -> str:
    return re.sub(r"^[A-Z]{5}\d{2}", "XXXXXXX", pan)        # ABCDE1234F -> XXXXXXX34F


def verify_pan(pan: str, adapters: dict, request_id: str) -> dict:
    vendors = list(CONFIG["weights"])
    primary = random.choices(vendors, weights=CONFIG["weights"].values())[0]   # 80/20 pick
    order = [primary] + [v for v in vendors if v != primary]                    # other one = failover
    for vendor in order:
        try:
            result = adapters[vendor](pan, timeout=CONFIG["timeout_s"])     # adapter returns OUR format
            log.info(json.dumps({"request_id": request_id, "vendor": vendor,
                                 "pan": mask_pan(pan), "status": result["status"]}))
            return result
        except VendorError as exc:
            log.warning(json.dumps({"request_id": request_id, "vendor": vendor,
                                    "pan": mask_pan(pan), "error": str(exc)}))
    raise VendorError("All PAN vendors failed")


def karza_adapter(pan, timeout):
    raise VendorError("timeout after 5s")                       # simulate an outage


def signzy_adapter(pan, timeout):
    return {"status": "VALID", "name_match": True, "vendor": "signzy"}


print(verify_pan("ABCDE1234F", {"karza": karza_adapter, "signzy": signzy_adapter}, str(uuid.uuid4())))
random.seed(1)
picks = [random.choices(["karza", "signzy"], weights=[80, 20])[0] for _ in range(10_000)]
print("karza share:", picks.count("karza") / len(picks))     # about 0.8
```

Karza is simulated as down, so every request is answered by Signzy. When Karza is picked first, the log shows its timeout and then Signzy's answer – both with the same `request_id` and a masked PAN.

<details>
<summary>🎤 How to answer in the interview</summary>

In the Auxilo project, we split PAN verification traffic 80/20 between Karza and Signzy mainly for resilience. PAN verification was on a critical path, so depending on one vendor meant their outage became our outage. With both live, traffic could move to the other vendor if one was slow or down.

The split also let us compare the vendors on real traffic, on match rate, latency, errors and cost, and shift the percentages gradually instead of making a risky big switch.

Technically, a split like this can be done with a weighted Lambda alias, or with weights stored in configuration that the code uses to pick a vendor for each request. Here I explain the way we actually implemented it, and the benefit is that changing the split didn't need a code change.

</details>

---

## Q6. How did you manage Lambda versions and aliases?

| Concept | Meaning |
| ------- | ------- |
| **Version** | An **immutable** snapshot of the code + configuration (`v12`). Can't be changed after publishing |
| **Alias** | A named pointer to a version (`live → v12`). API Gateway calls the alias, not a version |
| **Weighted alias** | `live → 90% v12, 10% v13` – canary / A/B testing on real traffic |
| **Release** | Publish new version → shift a small weight → watch errors and latency → move to 100% |
| **Rollback** | Point the alias back to the previous version – instant, no rebuild |

<details>
<summary>🎤 How to answer in the interview</summary>

In the Auxilo project, every deployment published a new Lambda version, which is an immutable snapshot of the code and configuration, so we always knew exactly what was running.

API Gateway never called a version directly. It called an alias, like "live", which pointed to a version. To release, we could give the new version a small share of the traffic through weighted alias routing, watch the error rate and latency in CloudWatch, and then move it to 100%.

If something went wrong, rollback was just pointing the alias back to the previous version, which takes seconds and needs no rebuild. The same weighted routing let us do A/B testing on real traffic.

</details>

---

## Q7. Why store API configuration in DynamoDB?

**What was stored (typical):** vendor URLs, traffic weights, timeouts, retry counts, feature flags, per-API settings.

| Benefit | How |
| ------- | --- |
| Change behaviour **without redeploying** | Update an item in DynamoDB – e.g. move PAN traffic weights |
| Fast reads | Key-value lookups in milliseconds |
| **Cached in Lambda** | Read once per container (outside the handler) with a short TTL, e.g. a few minutes – not on every request |
| Safe changes | Validate config before saving; keep a history of changes; limit who can edit (IAM) |
| No secrets here | API keys stay in a secrets store, not in the config table |

<details>
<summary>🎤 How to answer in the interview</summary>

In the Auxilo project, we stored API configuration in DynamoDB, such as vendor URLs, traffic weights, timeouts and feature flags, so we could change behaviour without a code deployment. For example, moving PAN traffic between vendors was a configuration change, not a release.

DynamoDB suits this because it's a fast key-value lookup. Even so, reading it on every request adds latency and cost, so the Lambda loaded the configuration once per container and cached it for a short time.

I'd also keep config changes controlled: validate the values, restrict who can edit with IAM, and keep a history, because a wrong timeout or weight can affect production immediately. Secrets like API keys don't belong in that table.

</details>

---

## Q8. How did centralised logging work?

- **Structured JSON logs** from every API to **CloudWatch Logs** – same fields everywhere: `timestamp`, `level`, `request_id`, `api`, `vendor`, `status_code`, `latency_ms`, `error`.
- A **correlation / request id** created at the entry point (or taken from API Gateway) and passed to every log line and downstream call.
- **CloudWatch Logs Insights** queries to search across all APIs, e.g.:

```text
fields @timestamp, api, vendor, status_code, latency_ms
| filter request_id = "5bb9a14b-..."
| sort @timestamp asc
```

- **PII masking** in the shared logger (PAN, phone, email) – see `mask_pan` above.
- Log retention set per log group; no full request/response bodies with personal data.

More: [06_Production_Debugging_Monitoring_QA.md](06_Production_Debugging_Monitoring_QA.md).

<details>
<summary>🎤 How to answer in the interview</summary>

In the Auxilo project, all APIs logged in the same structured JSON format to CloudWatch Logs, using a shared logger. Every line had the same fields, like timestamp, level, request id, API name, vendor, status code and latency.

The request id was created at the entry point and passed through every log line and downstream call, so one request could be followed end to end across services and vendor calls. With CloudWatch Logs Insights, we could filter by request id, API or vendor across all APIs in one query.

Because this was financial data, the shared logger masked personal data like PAN numbers, and we didn't log full request or response bodies. That kept logs useful for debugging without exposing customer data.

</details>

---

## Q9. How do you troubleshoot a failed API request?

```text
Request id from the client / error response
   → CloudWatch Logs Insights: all lines for that request id
   → Which step failed? auth (401/403) · validation (422) · our code (500) · DB · vendor (timeout / 5xx)
   → If vendor: check that vendor's error rate and latency now – one request or everyone?
   → Fix: retry / move traffic to the other vendor via config / roll back the alias / fix the code
   → Confirm on metrics, then add an alarm or test so it's caught earlier
```

<details>
<summary>🎤 How to answer in the interview</summary>

In the Auxilo project, I'd start with the request id, which the client gets in the error response. In CloudWatch Logs Insights I pull every log line for that id and see exactly which step failed, whether it was authentication, request validation, our own code, the database, or a vendor call.

Then I check the scope. If it's a vendor timeout, I look at that vendor's error rate and latency on the dashboard to see if it's one request or everyone. If it's widespread, we can move traffic to the other vendor through configuration. If it started right after a release, we roll back the Lambda alias.

After it's fixed, I confirm on the metrics, inform the people affected, and add an alarm or a test so the same problem is caught earlier next time.

</details>

---

## Q10. How did you monitor with CloudWatch?

| What | Examples |
| ---- | -------- |
| **Metrics** | API Gateway: request count, 4xx, 5xx, latency. Lambda: errors, duration, throttles, concurrent executions. Custom: vendor latency / error rate |
| **Alarms** | 5xx rate above a threshold, p95 latency too high, Lambda throttles, a vendor's error rate rising |
| **Dashboards** | One view per area: traffic, errors, latency, per-vendor health |
| **Alerts** | Alarm → **SNS** → email / team channel |
| **Logs** | Metric filters on error patterns in CloudWatch Logs |

<details>
<summary>🎤 How to answer in the interview</summary>

In the Auxilo project, we monitored the APIs with CloudWatch at three levels. API Gateway metrics gave request counts, 4xx and 5xx errors and latency. Lambda metrics gave errors, duration, throttles and concurrency. And for vendor calls, the important thing was to track each vendor's latency and error rate.

We set alarms on things that affect users, like a rising 5xx rate, high latency, Lambda throttles or a vendor failing more than usual, and the alarms notified the team through SNS. Dashboards showed traffic, errors and vendor health in one place.

The aim was to find out about a problem from an alarm, not from a customer complaint, and to see quickly where to start looking.

</details>

---

# 3. Project: Fedbank / Fedfina Data Lake

*Applied Cloud Computing – Data Engineer.* Short version already in [Explaining your own project](../Data_Engineering_ETL_Pipelines_Interview_QA.md#7-explaining-your-own-project); Federal Bank ingestion details in [Project 4: Federal Bank](../IIDE_Lead_Interview_Prep.md#6-project-4-federal-bank--banking-data-ingestion).

**Interviewer: "Explain your data lake project."**

"At Applied Cloud Computing I worked as a data engineer on the Fedfina data lake. The requirement was to move data from on-premises SQL Server to AWS and build a central data lake for analytics.

We used AWS DMS to migrate the data from SQL Server into Amazon S3. Then AWS Glue jobs written in PySpark cleaned, transformed and validated the data. S3 was the central storage, and Amazon RDS was used where relational storage was needed.

I also right-sized the Glue jobs, reducing workers from 10 to 2 for that workload, which cut cost. Security was based on IAM access, MFA, CloudTrail and S3 access logging, and the pipelines were monitored. Overall, ETL processing time came down by about 30%.

For Federal Bank, I also automated Glue and PySpark ingestion of more than 2 million banking records a day, with Glue Crawler workflows for schema evolution and notifications through Lambda, EventBridge, SNS and SES."

**Architecture:**

```text
 On-premises SQL Server
        │  AWS DMS (full load; ongoing changes with CDC if enabled)
        ▼
 Amazon S3 – landing data (as extracted)
        │  AWS Glue jobs (PySpark): clean → transform → validate
        ▼
 Amazon S3 – cleaned, analytics-ready data (central storage)
        │                         └──► Amazon RDS (where relational storage was needed)
        ▼
 Analytics / reporting

 Security:   IAM roles & policies · MFA · CloudTrail · S3 access logging
 Monitoring: Glue job status & logs in CloudWatch · alerts on failure
 Federal Bank: Glue Crawlers (schema evolution) · EventBridge + Lambda (triggers) · SNS / SES (notifications)
```

## Q1. Walk me through the pipeline end to end.

Source SQL Server → **DMS** extracts to **S3** → **Glue (PySpark)** reads, cleans, standardises, deduplicates, validates → writes clean data to **S3** (and **RDS** where needed) → validation and reconciliation → consumers (analytics, reporting) → monitoring and alerts throughout.

<details>
<summary>🎤 How to answer in the interview</summary>

In the Fedfina project, the pipeline started at the on-premises SQL Server. AWS DMS extracted the data and landed it in Amazon S3.

Then AWS Glue jobs in PySpark read that data, cleaned it, fixed data types and formats, removed duplicates and validated it. Records that failed validation were kept apart instead of silently loaded. The clean, analytics-ready data was written back to S3, which was the central storage, and to Amazon RDS where a relational store was needed.

After loading, we checked that source and target matched. Access was controlled with IAM, and actions were audited with CloudTrail and S3 access logs. The jobs were monitored, so failures were visible quickly. The result was a central data lake, and ETL processing time came down by about 30%.

</details>

---

## Q2. How did you migrate on-premises data to S3?

1. **Plan** – list tables, sizes, keys, sensitive columns; decide full vs incremental per table.
2. **Connectivity** – secure network path from AWS to the on-prem SQL Server (VPN / Direct Connect), a read-only source user.
3. **DMS** – replication instance, source endpoint (SQL Server), target endpoint (S3), tasks with table mappings.
4. **Load** – full load first, then ongoing changes if needed.
5. **Validate** – counts, sums, checksums per table (see [Q10](#q10-how-did-you-validate-source-vs-destination)).
6. **Cut over** – once validated, downstream jobs read from S3.

<details>
<summary>🎤 How to answer in the interview</summary>

In the Fedfina project, the migration started with planning: which tables, how big they were, their keys, and which columns were sensitive, so we knew what needed a full load and what needed ongoing changes.

Then AWS DMS did the movement. DMS connects to the on-premises SQL Server through a source endpoint over a secure network connection, and writes to Amazon S3 through a target endpoint. Tasks define which tables to move.

We did the full load first, and after loading we validated each table against the source with row counts and totals before any downstream job relied on it. Only after validation did the Glue jobs and reports start using the S3 data. Doing it table by table with checks reduced the risk of missing or wrong data.

</details>

---

## Q3. What is the role of AWS DMS?

**AWS Database Migration Service** moves data between databases and targets like S3, with a managed replication instance.

| Mode | What it does |
| ---- | ------------ |
| **Full load** | Copies all existing rows of the selected tables |
| **CDC (change data capture)** | Reads the source's transaction log and replicates inserts, updates and deletes continuously |
| **Full load + CDC** | Initial copy, then keeps the target in sync until cut-over |

On S3, CDC files include an operation column (`I`/`U`/`D`), so the Glue job must apply changes in order (latest per key). More: [What is CDC?](../Data_Engineering_ETL_Pipelines_Interview_QA.md#q7-what-is-cdc-change-data-capture)

<details>
<summary>🎤 How to answer in the interview</summary>

In the Fedfina project, AWS DMS was the extraction layer. It's a managed service that reads from a source database, here SQL Server on premises, and writes to a target, here Amazon S3, so we didn't need to write custom extraction code.

DMS has two main modes. A full load copies all existing rows of the selected tables. Change data capture reads the database's transaction log and replicates inserts, updates and deletes as they happen. They are often combined: full load first, then CDC to keep S3 in sync until cut-over.

When CDC data lands in S3, each record has an operation flag, so the downstream Glue job has to apply the changes correctly, keeping the latest version for each key.

</details>

---

## Q4. Why AWS Glue?

- **Serverless Spark** – no cluster to manage; pay per DPU-hour while the job runs.
- **PySpark** – handles large volumes in parallel.
- **AWS-native** – reads/writes S3, RDS (JDBC), uses IAM roles, logs to CloudWatch.
- **Data Catalog + Crawlers** – schema discovery and schema evolution (used for Federal Bank).
- **Job bookmarks** – built-in incremental processing ([Glue job bookmarks](../PySpark_Interview_QA.md#q3-glue-job-bookmarks)).
- **Right-sizing** – choose worker type and count per job.

**When not:** small, quick transformations → Lambda; see [Glue vs Lambda](../IIDE_Lead_Interview_Prep.md#q3-aws-glue-vs-lambda).

<details>
<summary>🎤 How to answer in the interview</summary>

In the Fedfina project, we chose AWS Glue because it gives serverless Spark. We could write the transformations in PySpark and process large tables in parallel without managing a cluster, and we paid only while jobs were running.

It also fits naturally into AWS. It reads and writes S3 and RDS, uses IAM roles for access, and sends logs and metrics to CloudWatch. The Glue Data Catalog and Crawlers help with schema discovery, which I used for schema evolution at Federal Bank, and job bookmarks help with incremental processing.

Another advantage is that each job can be sized separately, which is how we reduced workers from 10 to 2 for one workload. For very small transformations, Lambda can be cheaper and simpler.

</details>

---

## Q5. What PySpark transformations did you do?

Typical steps in a Glue job (say the ones you used):

| Step | Example |
| ---- | ------- |
| Read with a defined schema | Avoid wrong types from inference |
| Standardise | Trim strings, upper-case codes, fix date formats, cast amounts to decimal |
| Handle nulls | Defaults for optional fields; reject rows missing mandatory fields |
| Deduplicate | Latest record per key with a window function (`row_number`) |
| Derive columns | Load date, year/month for partitioning, flags |
| Join / enrich | Lookup tables with broadcast joins |
| Validate | Rules → good rows to target, bad rows to a reject path with the reason |
| Write | Parquet, partitioned by date |

See [PySpark DataFrame operations](../PySpark_Interview_QA.md#6-common-dataframe-operations), [Window functions](../PySpark_Interview_QA.md#9-window-functions).

<details>
<summary>🎤 How to answer in the interview</summary>

In the Fedfina project, the Glue jobs followed a standard pattern. We read the landed data with a defined schema, so types were not guessed, and then standardised it: trimming strings, fixing date formats, casting amounts to decimals and standardising codes.

Next we handled nulls, with defaults for optional fields and rejection for rows missing mandatory fields. Duplicates were removed with a window function that keeps the latest record per key. We added derived columns like the load date and partition columns, and enriched data with small lookup tables using broadcast joins.

Finally, validation rules split the data into good rows, which were written to S3 as partitioned Parquet, and rejected rows, which were stored with the reason so they could be investigated.

</details>

---

## Q6. How did you handle schema changes?

| Step | How |
| ---- | --- |
| Detect | Glue Crawlers update the Data Catalog (Federal Bank: crawler workflows for schema evolution); or compare incoming columns with the expected schema |
| Classify | **Safe** – new nullable column → add it. **Breaking** – renamed/removed column, type change → stop and review |
| Alert | Notify the team (SNS / SES at Federal Bank) |
| Apply | Update target schema and job mappings, test, then reprocess if needed |
| Protect downstream | Explicit column selection, not `SELECT *`; defaults for new columns |

Full answers: [What happens if the source schema changes?](../IIDE_Lead_Interview_Prep.md#q3-what-happens-if-the-source-schema-changes) · [03_ETL_Data_Pipelines_QA.md](03_ETL_Data_Pipelines_QA.md).

<details>
<summary>🎤 How to answer in the interview</summary>

At Federal Bank, schema changes were handled with Glue Crawler workflows. The crawler detected changes in the source structure and kept the Glue Data Catalog up to date, and the team was notified through SNS and SES, so a change never went unnoticed.

But detecting is only half of it. I don't automatically accept every change. A new nullable column is usually safe, so we add it to the target and the job mappings. A renamed or removed column, or a type change, can silently break business logic, so the job should stop for that table, alert, and wait for review.

Downstream, jobs select explicit columns rather than everything, so an unexpected extra column doesn't break reports.

</details>

---

## Q7. How did you handle duplicates?

- **Define the key** – primary key or business key (e.g. account id + transaction id).
- **Within a batch** – window function: `row_number()` over the key ordered by update time / CDC sequence, keep row 1.
- **Across runs** – upsert/MERGE into the target by key, or overwrite only the affected partitions, so **re-running a job doesn't duplicate data** (idempotent).
- **Check** – count of rows vs count of distinct keys after every load.

See [Deduplication and validation in ETL](../Data_Engineering_ETL_Pipelines_Interview_QA.md#q8-deduplication-and-validation-in-etl), [Idempotency](../Data_Engineering_ETL_Pipelines_Interview_QA.md#q10-idempotency-in-etl).

<details>
<summary>🎤 How to answer in the interview</summary>

In the Fedfina project, the first step was agreeing what makes a record unique, either the primary key or a business key like account id plus transaction id.

Within a batch, especially with change data, the same key can appear several times, so we used a window function partitioned by the key and ordered by the update time, and kept only the latest row. Across runs, the load must be idempotent, which means re-running a job must not duplicate data. That's done by merging into the target by key, or overwriting only the partitions being reprocessed.

After every load we compared the row count with the count of distinct keys, so if duplicates ever got through, we would know immediately.

</details>

---

## Q8. How do you optimise Glue job performance?

| Area | What to do |
| ---- | ---------- |
| Read less | Partition pruning, push filters down, select only needed columns, incremental loads (bookmarks) |
| File format | Parquet (columnar, compressed) instead of CSV |
| Shuffles | Filter early, broadcast small lookup tables, avoid unnecessary wide operations |
| Skew & partitions | Repartition on a good key, handle skewed keys |
| Small files | Compact output; `coalesce` before write |
| UDFs | Prefer built-in Spark functions over Python UDFs |
| Sizing | Right worker type and count; Glue auto scaling; check utilisation in job metrics / Spark UI |

Details: [PySpark performance tuning](../PySpark_Interview_QA.md#13-performance-tuning), [PySpark job takes 3 hours](../Data_Engineering_ETL_Pipelines_Interview_QA.md#scenario-7-a-pyspark-job-takes-3-hours-for-100-gb--how-do-you-speed-it-up).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, Glue performance is mostly about reading less data and moving less data between workers.

First, read less: filter early, prune partitions, select only needed columns, and process only new data with bookmarks. Parquet helps a lot because it's columnar and compressed. Second, reduce shuffles: broadcast small lookup tables, avoid unnecessary wide operations and handle skewed keys. I also prefer built-in Spark functions over Python UDFs and compact small output files.

Finally, sizing. More workers don't always mean faster. I check the job metrics and Spark UI to see whether workers are actually busy, and size the job to match the workload.

</details>

---

## Q9. Why did you reduce Glue workers from 10 to 2?

| Point | Explanation |
| ----- | ----------- |
| The workload was small for 10 workers | Data volume for that job didn't need 10 workers' memory and cores |
| Workers were idle | Job metrics showed low executor utilisation – most workers waited |
| Mostly I/O-bound | Time went into reading/writing, not heavy computation, so more workers didn't help much |
| Cost | Glue bills by DPU-hours: cost ≈ workers × DPUs per worker × runtime. Fewer idle workers = much lower cost per run |
| Measured | Ran with fewer workers and compared runtime – it stayed acceptable for the schedule |
| Ongoing | Right-size per job; **Glue auto scaling** can add/remove workers automatically within a maximum |

<details>
<summary>🎤 How to answer in the interview</summary>

In the Fedfina project, one workload was running with 10 Glue workers, but the data volume for that job was small. When we looked at the job metrics, most of the workers were idle, and the job was mostly reading and writing data rather than doing heavy computation, so the extra workers weren't making it faster.

Glue charges by DPU-hours, so cost grows with the number of workers multiplied by runtime. We tested the job with fewer workers and compared the runtime, and with 2 workers it still finished well within what the schedule needed, at a much lower cost per run.

The lesson I took is to size each job based on measurement, not on defaults, and Glue auto scaling can also help by adding workers only when needed.

</details>

---

## Q10. How did you validate source vs destination?

| Check | Catches |
| ----- | ------- |
| **Row counts** per table / per day | Missing or extra rows |
| **Distinct key count** | Duplicates |
| **Sums** of amount columns | Wrong values even when counts match |
| **Checksums / hashes** of rows | Any changed value |
| **Min / max** of dates and ids | Partial loads |
| **Sample comparison** | Exactly which rows differ |

```python
import duckdb

con = duckdb.connect()
# Demo: source = extract from SQL Server, target = data loaded into S3 / RDS
con.execute("""CREATE TABLE source_loans AS SELECT * FROM (VALUES
    (1, 'C001', 50000.00, DATE '2026-12-01'), (2, 'C002', 75000.50, DATE '2026-12-01'),
    (3, 'C003', 12000.00, DATE '2026-12-02')) AS t(loan_id, customer_id, amount, loan_date)""")
con.execute("""CREATE TABLE target_loans AS SELECT * FROM (VALUES
    (1, 'C001', 50000.00, DATE '2026-12-01'), (2, 'C002', 75000.00, DATE '2026-12-01'),
    (3, 'C003', 12000.00, DATE '2026-12-02')) AS t(loan_id, customer_id, amount, loan_date)""")

CHECK_SQL = """
    SELECT COUNT(*) AS row_count,
           COUNT(DISTINCT loan_id) AS unique_ids,
           SUM(amount) AS total_amount,
           BIT_XOR(hash(loan_id, customer_id, amount, loan_date)) AS checksum
    FROM {table} WHERE loan_date = ?
"""


def reconcile(day: str) -> dict:
    src = con.execute(CHECK_SQL.format(table="source_loans"), [day]).fetchone()
    tgt = con.execute(CHECK_SQL.format(table="target_loans"), [day]).fetchone()
    names = ["row_count", "unique_ids", "total_amount", "checksum"]
    return {n: ("OK" if s == t else f"MISMATCH source={s} target={t}") for n, s, t in zip(names, src, tgt)}


print(reconcile("2026-12-01"))
# {'row_count': 'OK', 'unique_ids': 'OK', 'total_amount': 'MISMATCH source=125000.50 target=125000.00', 'checksum': 'MISMATCH ...'}
# Sample comparison: exactly which rows differ
print(con.execute("""SELECT * FROM source_loans EXCEPT SELECT * FROM target_loans""").fetchall())
# [(2, 'C002', Decimal('75000.50'), datetime.date(2026, 12, 1))]
```

Counts match but the amounts don't – which is exactly why counts alone are not enough. In a real migration the source numbers come from a query on SQL Server and the target numbers from Athena / Spark / RDS. More: [Make sure source and target match](../Data_Engineering_ETL_Pipelines_Interview_QA.md#scenario-8-how-do-you-make-sure-source-and-target-data-match), [Data reconciliation](../Data_Management_Interview_QA.md#4-what-is-data-reconciliation).

<details>
<summary>🎤 How to answer in the interview</summary>

In the Fedfina project, validation compared the source SQL Server data with what landed in AWS, table by table and day by day.

The first check is row counts, but counts alone aren't enough, because they can match while values are wrong. So we also compared the count of distinct keys to catch duplicates, the sums of amount columns, and the minimum and maximum dates and ids to catch partial loads. A hash-based checksum over the rows catches any changed value.

When something didn't match, a sample comparison showed exactly which rows differed, so we could find the cause instead of just rerunning. For financial data I think the amount totals are the most important check, because that's what the business and the auditors look at.

</details>

---

## Q11. How did you manage security and access?

| Control | Use |
| ------- | --- |
| **IAM** | Roles for Glue / DMS / Lambda with least-privilege policies; users get access by role |
| **MFA** | Required for console users |
| **CloudTrail** | Audit log of who did what in the AWS account (API calls) |
| **S3 access logging** | Record of requests to the data buckets |
| Encryption | At rest (S3/RDS encryption, KMS) and in transit (TLS) |
| Network | Private subnets / VPC endpoints; secure link to on-prem |
| Data | Separate buckets/prefixes per zone; mask or restrict sensitive columns |

<details>
<summary>🎤 How to answer in the interview</summary>

In the Fedfina project, because it was banking data, security was built in from the start. Access was based on IAM. Glue, DMS and Lambda each ran with their own role and only the permissions they needed, and people got access through roles rather than one shared account. MFA was required for console users.

For auditing, CloudTrail recorded who did what in the AWS account, and S3 access logging recorded requests to the data buckets, so any access to sensitive data could be traced.

On top of that, the standard controls for this kind of data are encryption at rest and in transit, private networking, and restricting sensitive columns to the people who need them.

</details>

---

## Q12. How did you monitor failures?

```text
Glue job state change (FAILED / TIMEOUT) ─► EventBridge rule ─► SNS ─► team email
Job logs and metrics ─► CloudWatch (find the failing step and the error)
Daily summary ─► SES email (Federal Bank: record counts, status)
Data checks fail ─► rejected rows + alert, load not marked complete
```

Recovery: find the cause in CloudWatch logs → fix → re-run safely (idempotent load, bookmark not advanced). See [A Glue job failed – what do you do?](../IIDE_Lead_Interview_Prep.md#q5-a-glue-job-failed--what-do-you-do), [EventBridge, Lambda, SNS and SES](../IIDE_Lead_Interview_Prep.md#q6--what-did-eventbridge-lambda-sns-and-ses-each-do), [06_Production_Debugging_Monitoring_QA.md](06_Production_Debugging_Monitoring_QA.md).

<details>
<summary>🎤 How to answer in the interview</summary>

In the Fedfina project, pipelines were monitored so that a failure was noticed straight away, not when someone found missing data in a report. At Federal Bank, this was automated with EventBridge: when a Glue job changed state to failed, a rule triggered a notification through SNS, and SES sent formatted emails, for example a summary with record counts.

When a job failed, I went to the CloudWatch logs to find the failing step and the error. If it was temporary, like a network issue, a rerun was enough. If it was a data problem, the bad records were isolated.

Reruns were safe because the loads were idempotent, so nothing got duplicated. After fixing, I'd add a check or alert so the same issue is caught earlier.

</details>

---

# 4. Ownership & Experience Questions

## Q1. What was your most challenging project?

Pick **Auxilo** (many APIs, external vendors, production traffic) or **Fedfina** (migration with no data loss). Structure: context → what made it hard → what you did → result → what you learned.

<details>
<summary>🎤 How to answer in the interview</summary>

The most challenging one was the Auxilo API modernisation. We were moving more than 200 live APIs to FastAPI on AWS Lambda, while the existing services kept running, and some of them depended on external vendors, like the PAN verification APIs from Karza and Signzy.

The hard part was doing this without breaking anything for users. We handled it with a consistent structure and shared code, configuration in DynamoDB, Lambda versions and aliases so we could release gradually and roll back quickly, and centralised logging and CloudWatch alarms so we saw problems early.

The result was about 40% faster responses and a backend that was much easier to maintain. What I learned is that at this scale, consistency and safe releases matter as much as the code itself.

</details>

---

## Q2. Tell me about a production issue you resolved (STAR)

**Example – a PAN vendor slow or failing** *(adapt to what actually happened):*

| STAR | What to say |
| ---- | ----------- |
| **Situation** | PAN verification requests started failing / timing out; users couldn't complete the step |
| **Task** | Restore the service quickly and find the cause |
| **Action** | Alarm on error rate → request ids in CloudWatch Logs → failures were timeouts on one vendor → shifted traffic to the other vendor through the split configuration → informed the vendor with request ids and timestamps → monitored until stable → restored the normal split after the vendor fixed it |
| **Result** | Verification kept working through the other vendor; no code deployment needed |
| **Learning** | Added/tuned per-vendor latency and error alarms; kept failover tested |

**Alternative – a schema change at Federal Bank:** a source structure changed → crawler workflow detected it and SNS/SES notified the team → reviewed whether it was safe → updated mappings → re-ran the affected loads.

<details>
<summary>🎤 How to answer in the interview</summary>

In the Auxilo project, one situation was PAN verification requests starting to fail. An alarm on the error rate fired, and users were unable to complete the verification step, so the task was to restore it quickly and then find the cause.

I took a few failing request ids and checked them in CloudWatch Logs. They all showed timeouts from one vendor, while the other vendor was healthy. Because both vendors were already integrated with a traffic split, we moved the traffic to the healthy vendor through configuration, without a deployment, and shared request ids and timestamps with the affected vendor.

Verification kept working throughout. After the vendor fixed the issue, we restored the normal split, and we made sure per-vendor latency and error alarms were in place.

</details>

---

## Q3. How do you estimate effort?

1. Clarify the requirement and the definition of done.
2. Break it into small tasks (API, data model, ETL, tests, deployment, monitoring, docs).
3. Find unknowns – vendor API access, data quality, approvals – and do a short **spike** if needed.
4. Compare with similar past work.
5. Add time for testing, review, deployment and buffer.
6. Give a **range**, state assumptions, and re-estimate when things change.

<details>
<summary>🎤 How to answer in the interview</summary>

In my experience, a good estimate starts with a clear requirement and a clear definition of done. Then I break the work into small tasks, like the API, the data model, the pipeline, tests, deployment and monitoring, because small tasks are much easier to estimate.

Next I look for unknowns. For example, when integrating an external vendor like the PAN verification APIs, sandbox access and documentation quality can easily add days. If something is very uncertain, I do a short spike first.

I compare with similar work I've done, add time for testing, review and deployment, and give a range with my assumptions rather than one number. If the scope changes, I update the estimate early instead of surprising people at the end.

</details>

---

## Q4. How do you handle changing requirements?

- Understand **why** it changed and what the actual need is.
- **Impact analysis** – effort, timeline, risk, what else is affected.
- Agree priority with the stakeholder – what moves out if this moves in.
- Design for change: **config-driven** behaviour (like DynamoDB config at Auxilo), small releases, tests.
- Write the decision down.

<details>
<summary>🎤 How to answer in the interview</summary>

In my experience, requirements change often, so I try to understand why it changed first. Sometimes the real need is smaller than the request.

Then I do a quick impact analysis: how much effort, what it does to the timeline, and what else it affects. I share that with the stakeholder and agree on the priority, including what moves out if this comes in, and I write the decision down.

I also design for change. At Auxilo, for example, vendor settings and traffic weights were in DynamoDB configuration, so many changes didn't need any code. Small, frequent releases with tests also make changes cheaper and safer.

</details>

---

## Q5. How do you coordinate with external vendors?

| Topic | What to agree / ask |
| ----- | ------------------- |
| Access | Sandbox and production credentials, IP allow-listing |
| Contract | API docs, request/response format, **error codes**, versioning |
| Limits | Rate limits, timeouts, SLA, maintenance windows |
| Support | Escalation contacts, how to report issues |
| Evidence | Share **request ids, timestamps, error codes** (never full PII) when reporting an issue |
| Testing | Test cases with expected results in the sandbox before go-live |

<details>
<summary>🎤 How to answer in the interview</summary>

In the Auxilo project, we worked with two PAN verification vendors, Karza and Signzy, so coordination was a real part of the work.

Before building, I'd get sandbox access and clarity on the contract: the request and response format, error codes, rate limits, timeouts and the SLA. I also agree on escalation contacts early, because you need them most during an incident.

When there's an issue, I give the vendor precise evidence: request ids, timestamps and error codes, but never full personal data. I don't depend only on their reply either. Our own monitoring per vendor, and the ability to move traffic to the other vendor, meant users weren't blocked while the vendor investigated.

</details>

---

## Q6. How do you write maintainable code?

Consistent structure · small functions with clear names · type hints and Pydantic models · no hard-coded config or secrets · shared libraries instead of copy-paste · unit tests with mocked external calls · linting and formatting (e.g. ruff, black) in CI · code reviews · structured logging · documentation (OpenAPI, README). Details: [07_CICD_Git_Testing_QA.md](07_CICD_Git_Testing_QA.md), [01_Python_Developer_QA.md](01_Python_Developer_QA.md).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, maintainable code is code another developer can change safely without asking me.

I follow a consistent project structure, keep functions small with clear names, and use type hints and Pydantic models, so the data shapes are clear. Configuration and secrets never go in the code, and common logic goes into shared libraries instead of being copied, which mattered a lot with more than 200 APIs at Auxilo.

I write unit tests with external calls mocked, run linting and tests in CI, and every change goes through code review. Structured logging and generated API documentation help the next person understand and support the code in production.

</details>

---

## Q7. How have you improved an existing application?

| Example | What changed | Result |
| ------- | ------------ | ------ |
| **Samuel – demand planning** | Profiled to find bottlenecks; replaced row-by-row processing with **Pandas vectorisation**; ran batches **in parallel** | **40 → 6 minutes** (~85% faster) |
| **Auxilo – APIs** | Modernised to FastAPI on Lambda behind API Gateway, with config, versions/aliases, central logging | **~40% faster** API response time |
| **Fedfina – ETL** | Optimised the Glue/PySpark pipeline; right-sized workers 10 → 2 | **~30% faster** ETL; lower cost |

Details of the 40 → 6 minute work: [Samuel Q1](../IIDE_Lead_Interview_Prep.md#q1-how-did-you-reduce-processing-time-from-40-minutes-to-6-minutes).

<details>
<summary>🎤 How to answer in the interview</summary>

In the Samuel project, our demand-planning process took about 40 minutes, which slowed down the planners. I didn't start by guessing. I profiled the code to find where the time actually went, and the main problem was row-by-row processing in Python.

I rewrote those parts with Pandas vectorisation, so operations ran on whole columns at once, and split the work into batches that ran in parallel. The process came down to about 6 minutes, around 85% faster, and I checked that the output matched the old version.

I've done similar work elsewhere. At Auxilo, the API modernisation improved response times by about 40%, and at Fedfina the ETL became about 30% faster. My approach is always the same: measure, fix the biggest bottleneck, verify the results, and measure again.

</details>

---

## Q8. How do you balance new development and production support?

- **Severity first** – a production issue affecting users or data beats new features; low-severity issues go to the backlog.
- **Time-box** investigations and escalate early.
- **Reduce support load** – fix root causes, add alerts, runbooks and automated checks.
- **Be visible** – tell the team/manager when support work affects delivery dates.
- **Rotation** – in a team, an on-call/support rotation protects everyone's focus.

<details>
<summary>🎤 How to answer in the interview</summary>

In my experience, production comes first when users or data are affected, because a broken pipeline or API costs the business more than a delayed feature. But not every issue is urgent, so I judge severity first. Low-impact issues go into the backlog with a priority.

I time-box investigations and escalate early if I'm stuck. More importantly, I try to reduce future support work by fixing the root cause and adding alerts, checks and runbooks, so the same issue doesn't come back.

I also keep my manager and the team informed when support work affects delivery dates. And in a team, a support rotation works well, because it protects everyone else's focus on new development.

</details>

---

# 5. Top 15 Must-Prepare Scenarios

| # | Scenario | Where answered | Key idea in one line |
| - | -------- | -------------- | -------------------- |
| 1 | Python ETL for 10M records | [01_Python_Developer_QA.md](01_Python_Developer_QA.md), [03_ETL_Data_Pipelines_QA.md](03_ETL_Data_Pipelines_QA.md) | Stream in chunks, vectorise, bulk-load, incremental, idempotent |
| 2 | Integrate 10 third-party APIs | [04_REST_API_Integration_QA.md](04_REST_API_Integration_QA.md) | Adapter per vendor behind one interface, config-driven, normalised output |
| 3 | API rate limits & failures | [04_REST_API_Integration_QA.md](04_REST_API_Integration_QA.md) | Backoff + jitter, respect `Retry-After`, limit concurrency, circuit breaker, DLQ |
| 4 | Optimise a slow Python application | [01_Python_Developer_QA.md](01_Python_Developer_QA.md) | Profile first, fix the hot spot – vectorise, batch I/O, cache, parallelise (40 → 6 min) |
| 5 | Troubleshoot a failed production pipeline | [06_Production_Debugging_Monitoring_QA.md](06_Production_Debugging_Monitoring_QA.md) | Impact → logs → root cause → safe re-run → prevent repeat |
| 6 | Schema changes in source data | [03_ETL_Data_Pipelines_QA.md](03_ETL_Data_Pipelines_QA.md) | Detect, classify safe vs breaking, alert, never silently accept |
| 7 | Prevent duplicates in incremental loading | [03_ETL_Data_Pipelines_QA.md](03_ETL_Data_Pipelines_QA.md) | Business key + MERGE/upsert, watermark moves only after success |
| 8 | Scalable FastAPI application | [05_FastAPI_Backend_QA.md](05_FastAPI_Backend_QA.md) | Layered structure, async I/O, pooling, caching, background jobs, stateless + horizontal scale |
| 9 | Optimise SQL on millions of rows | [02_SQL_Analytical_Databases_QA.md](02_SQL_Analytical_Databases_QA.md) | Read the plan, filter early, partition/sort keys, pre-aggregate, columnar DB |
| 10 | Dashboard using backend APIs | [08_Dashboards_Visualization_QA.md](08_Dashboards_Visualization_QA.md) | Aggregate in the backend, small JSON, filters as query params, cache, Chart.js |
| 11 | CI/CD for Python applications | [07_CICD_Git_Testing_QA.md](07_CICD_Git_Testing_QA.md) | Lint → test → build → deploy to staging → approve → prod, with rollback |
| 12 | Automated data validation | [03_ETL_Data_Pipelines_QA.md](03_ETL_Data_Pipelines_QA.md) | Schema, nulls, ranges, duplicates, reconciliation; quarantine bad rows; alert |
| 13 | AI-powered analytics assistant | [09_AI_LLM_QA.md](09_AI_LLM_QA.md) | Tested metric functions as tools, validated read-only SQL, numbers from the DB |
| 14 | Coding standards for a growing team | [07_CICD_Git_Testing_QA.md](07_CICD_Git_Testing_QA.md) | Shared structure, linters in CI, tests, PR reviews, templates, docs |
| 15 | Inventory optimisation analytics pipeline | Below + [10_Supply_Chain_Domain_QA.md](10_Supply_Chain_Domain_QA.md) | Ingest → validate → warehouse → safety stock / ROP / days of cover → flags → API → dashboard |

---

## Scenario 15: Design an inventory optimisation analytics pipeline

**Goal:** tell planners, every day, which SKUs in which warehouses are heading for a **shortage** (reorder now) and which are **excess** (stop buying, move or discount).

```text
 SOURCES                          INGEST & VALIDATE                 WAREHOUSE (analytical DB)
 ERP / WMS inventory  ──┐                                          dim_sku, dim_warehouse, dim_supplier, dim_date
 Sales / POS          ──┼──► Python / Glue ETL ──► checks ──►      fact_inventory_snapshot (daily, per SKU × warehouse)
 Purchase orders      ──┤    (incremental,      (schema, nulls,   fact_sales (daily units per SKU × warehouse)
  & lead times          │     idempotent)        negatives,       fact_purchase_order (ordered, received, dates)
 Vendor APIs (ASN,    ──┘                        reconciliation)
  supplier stock)                                    │
                                                     ▼ bad rows → quarantine + alert
 METRICS (scheduled SQL / Python)
   avg & std-dev of daily demand · actual lead time per supplier
   safety stock · reorder point · days of cover · excess units / value
        │
        ▼
 FLAGS: shortage (on hand + on order ≤ reorder point) · excess (days of cover > target)
        │
        ▼
 FastAPI ──► dashboard (Chart.js) · alerts (email / Slack) · CSV export
        │
        ▼
 Optional: ML demand forecast replaces the simple average · AI assistant answers questions via tested metric functions
```

**Key formulas** (details in [10_Supply_Chain_Domain_QA.md](10_Supply_Chain_Domain_QA.md)):

| Metric | Formula |
| ------ | ------- |
| Average daily demand | Units sold in the last N days ÷ N |
| Safety stock | z × σ(daily demand) × √(lead time in days) – z from the service level (95% ≈ 1.65) |
| Reorder point | Average daily demand × lead time + safety stock |
| Days of cover | On-hand units ÷ average daily demand |
| Excess | Days of cover above target (or stock above max level) |

**Design points:**

| Concern | Decision |
| ------- | -------- |
| Grain | One row per SKU × warehouse × day in the snapshot fact |
| Incremental | Load only new days; re-runs overwrite the same day (idempotent) |
| Quality | Negative stock, missing SKUs, sales without products, count/sum reconciliation with the ERP |
| Performance | Columnar warehouse (ClickHouse / BigQuery / Redshift), partition by date, pre-aggregated tables for the dashboard |
| Definitions | One place for metric SQL; agreed with planners (service level, target days, lookback window) |
| Ops | Scheduled orchestration, alerts on failure and on data freshness, dashboards show "data as of" |

Related: [02_SQL_Analytical_Databases_QA.md](02_SQL_Analytical_Databases_QA.md) (sales & inventory design), [03_ETL_Data_Pipelines_QA.md](03_ETL_Data_Pipelines_QA.md), [08_Dashboards_Visualization_QA.md](08_Dashboards_Visualization_QA.md), [09_AI_LLM_QA.md](09_AI_LLM_QA.md).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the goal is to tell planners every day which SKUs in which warehouses are heading for a shortage and which are excess.

I'd ingest inventory from the ERP or WMS, sales from POS, purchase orders with lead times, and vendor API data, incrementally and idempotently, with validation for negative stock, missing SKUs and reconciliation against the ERP. Clean data goes into an analytical warehouse with a daily inventory snapshot fact, a sales fact, purchase orders, and SKU, warehouse and supplier dimensions.

Scheduled SQL then computes demand statistics, actual lead times, safety stock, reorder point and days of cover, and flags shortages and excess using definitions agreed with the planners. FastAPI serves these to a dashboard and alerts. Later, an ML forecast can replace the simple average, and an AI assistant can answer questions through the same tested metrics.

</details>

---

# 6. Gaps to Close Before the Interview

| Gap | Why it matters for this role | Revise | Be able to say |
| --- | ---------------------------- | ------ | -------------- |
| **ClickHouse** | Named analytical database for the role | [02_SQL_Analytical_Databases_QA.md](02_SQL_Analytical_Databases_QA.md) | Columnar, MergeTree, `ORDER BY` key, partitions, why it's fast for aggregations |
| **BigQuery / Redshift** | Likely alternatives in their stack | [02_SQL_Analytical_Databases_QA.md](02_SQL_Analytical_Databases_QA.md) | Serverless pay-per-scan vs cluster; partitioning/clustering vs dist/sort keys |
| **Chart.js / D3.js** | Dashboards on top of your APIs | [08_Dashboards_Visualization_QA.md](08_Dashboards_Visualization_QA.md) | Chart.js for standard charts fast; D3 for custom visuals; fetch JSON from FastAPI |
| **Supply chain basics** | The business you'd be building for | [10_Supply_Chain_Domain_QA.md](10_Supply_Chain_Domain_QA.md) | Safety stock, reorder point, days of cover, excess, lead time, forecast accuracy |
| **Testing & mocking** | Production-quality code | [07_CICD_Git_Testing_QA.md](07_CICD_Git_Testing_QA.md) | pytest fixtures, mocking API/DB calls, what you test in a pipeline |
| **Product ownership examples** | "Own requirements and technical decisions" | [Section 4 of this file](#4-ownership--experience-questions) | Two or three real stories: a decision you made, a trade-off, a production issue |
