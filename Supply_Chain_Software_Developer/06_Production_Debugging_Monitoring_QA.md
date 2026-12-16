# Production Debugging & Monitoring – Software Developer (Supply Chain Analytics) Interview Q&A

Simple, interview-ready answers on debugging failed pipelines and APIs, logging, monitoring, alerts, retries and real production scenarios, with tested Python and SQL.

> Topics already explained elsewhere are **linked, not repeated**: pipeline design and restarts in [03_ETL_Data_Pipelines_QA.md](03_ETL_Data_Pipelines_QA.md), API retries and rate limits in [04_REST_API_Integration_QA.md](04_REST_API_Integration_QA.md), FastAPI in [05_FastAPI_Backend_QA.md](05_FastAPI_Backend_QA.md), tests and rollback in [07_CICD_Git_Testing_QA.md](07_CICD_Git_Testing_QA.md), and Spark memory/performance in [PySpark_Interview_QA.md](../PySpark_Interview_QA.md).

## Table of Contents

1. [Debugging Production Issues](#1-debugging-production-issues)
2. [Logging and Monitoring](#2-logging-and-monitoring)
3. [Reliability and Recovery](#3-reliability-and-recovery)
4. [Real-World Scenarios](#4-real-world-scenarios)
5. [Quick Revision – Cheat Sheet](#5-quick-revision--cheat-sheet)

---

# 1. Debugging Production Issues

## Q1. How do you debug a failed production pipeline? (step by step)

**Answer:**

| Step | What I do |
| ---- | --------- |
| 1. **Stabilise** | Check the impact: which tables/dashboards are stale? Tell the users ("inventory report delayed, ETA 11 am"). Stop the next scheduled run if it would make things worse. |
| 2. **Find the failed step** | Orchestrator view (Airflow / Step Functions / Glue run history) → which task failed, when, which `run_id`. |
| 3. **Read the error** | CloudWatch / job logs: the **first** error and the full stack trace, not the last line only. |
| 4. **Ask "what changed?"** | Code deploy, config, dependency version, source data/schema, data volume, credentials, infrastructure. |
| 5. **Reproduce** | Re-run the failing step locally or in dev with the **same input file/partition** and the same Docker image. |
| 6. **Fix** | Hotfix the code/config/data; quarantine the bad records if that is the cause. |
| 7. **Recover safely** | Rerun from the failed step – safe because loads are idempotent and the watermark did not move ([restart without duplicates](03_ETL_Data_Pipelines_QA.md)). |
| 8. **Verify** | Reconcile counts/totals, check the dashboard, confirm with users. |
| 9. **Prevent** | Add a test, validation rule or alert for this cause; write a short postmortem ([Q15](#q15-how-do-you-prevent-recurring-production-issues)). |

**Common root causes:** source schema/format change, bad data, out of memory, timeouts, expired credentials, DB connection limits, API rate limits, disk full, dependency upgrade.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, debugging a production failure has two goals: restore the data quickly and safely, and make sure the same failure does not happen again.

First, I check the impact, which reports or APIs are stale, and I inform the users with an expected time. Then I open the orchestrator or Glue run history to find exactly which step failed, and I read the logs for that run ID, focusing on the first error and the full stack trace.

Next, I ask what changed, for example a code deploy, a dependency upgrade, a source schema change, more data or expired credentials. I reproduce the problem in dev with the same input and the same Docker image, then fix it.

Then I rerun from the failed step, which is safe because my loads are idempotent, and reconcile counts. Finally, I add a test or an alert for that cause, so it doesn't come back.

</details>

---

## Q2. How do you handle data type mismatch errors?

**Typical errors:**

| Where | Error example | Usual cause |
| ----- | ------------- | ----------- |
| PostgreSQL | `invalid input syntax for type integer: "N/A"` | Text placeholder in a numeric column |
| PySpark / Glue | `Parquet column cannot be converted ... Expected: bigint, Found: INT32` | Different files written with different types |
| pandas | `ValueError: invalid literal for int()` | Mixed values in one column |
| Silent | SKU `00123` became `123` | ID read as a number instead of text |

**Answer:**

1. **Find the column and the bad values** – don't just cast blindly.
2. **Define types explicitly** on read (`dtype=` in pandas, `StructType` in Spark) – never rely on inference in production. IDs, SKUs, pin codes and phone numbers are **text**.
3. **Land raw as text in staging**, then cast with coercion; rows that fail go to quarantine with a reason.
4. **Fix at the source** if the source changed its type, and add a contract check.

```python
import io
import pandas as pd

raw = io.StringIO("sku,qty\n00123,10\n00456,5 pcs\n00789,7\n")

df = pd.read_csv(raw, dtype={"sku": "string", "qty": "string"})   # read as text: keeps leading zeros
qty = pd.to_numeric(df["qty"], errors="coerce")
bad = df[qty.isna() & df["qty"].notna()]                          # -> quarantine with a reason
print(bad.to_string(index=False))
#   sku   qty
# 00456 5 pcs
df = df.assign(qty=qty.astype("Int64"))[qty.notna()]
print(df.to_string(index=False))
#   sku  qty
# 00123   10
# 00789    7
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a data type mismatch usually means the data changed or the schema was being guessed, so I fix the root cause instead of just adding a cast.

First, I find the exact column and the bad values from the error, for example "N/A" in a numeric quantity column. Then I make the types explicit, using `dtype` in pandas or a `StructType` in Spark, because type inference in production can change from file to file. I always keep IDs and SKUs as text, otherwise leading zeros disappear silently.

My usual pattern is to land raw data as text in staging, then convert with coercion, so values that fail go to quarantine with a reason instead of crashing the job. Finally, if the source changed its type, I agree the fix with the source team and add a contract check.

</details>

---

## Q3. How do you handle a schema mismatch?

**Answer:** A schema mismatch means the incoming structure is different from what the pipeline or target table expects – a **missing, renamed, extra or re-typed column**.

| Change | Action |
| ------ | ------ |
| **Extra column** | Don't fail – log a warning, alert, ignore until the business needs it |
| **Missing / renamed required column** | Fail fast with a clear message, alert, contact the source |
| **Type changed** | Fail or quarantine; agree the new type, migrate the target carefully |
| **Renamed column, both versions in use** | Map old → new in a versioned mapping (`full_name` → `customer_name`) |

```python
import pandas as pd

EXPECTED = {"sku": "string", "warehouse_id": "string", "qty": "Int64"}

def compare_schema(df: pd.DataFrame, expected: dict) -> dict:
    actual = {c: str(t) for c, t in df.dtypes.items()}
    return {
        "missing": sorted(set(expected) - set(actual)),
        "extra": sorted(set(actual) - set(expected)),
        "type_changed": {c: (expected[c], actual[c]) for c in expected
                         if c in actual and expected[c] != actual[c]},
    }

incoming = pd.DataFrame({"sku": ["A1"], "warehouse": ["WH1"], "qty": [1.5]}).astype({"sku": "string"})
diff = compare_schema(incoming, EXPECTED)
print(diff)
# {'missing': ['warehouse_id'], 'extra': ['warehouse'], 'type_changed': {'qty': ('Int64', 'float64')}}
if diff["missing"] or diff["type_changed"]:
    print("FAIL FAST + alert")          # an extra column alone would only be a warning
```

Prevention and evolution: [Schema validation](03_ETL_Data_Pipelines_QA.md), [A source system changes its schema](../Data_Architecture_Modelling_Interview_QA.md#scenario-7-a-source-system-changes-its-schema). In PySpark, `mergeSchema` / Delta schema evolution can add new columns safely.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a schema mismatch means the incoming data no longer has the structure the pipeline expects, so a column is missing, renamed, added or has a different type.

First, I compare the incoming schema with the expected one at the start of the pipeline, so the job fails in seconds with a clear message instead of deep inside a transformation. I treat changes differently. An extra column is only a warning and an alert. A missing or renamed required column, or a changed type, fails fast, because continuing would load wrong data.

Then I talk to the source team to understand whether the change is permanent. If it is, I add a versioned mapping, for example the new column name to the old one, update the target table as a nullable column if needed, and test downstream reports. Keeping that schema check on every run is what prevents silent breaks.

</details>

---

## Q4. How do you identify missing records?

**Answer:** Work out **where** they disappeared by counting at every step, then find **which** ones with a key-level comparison.

1. **Count per step** for the same batch: source → raw → staging → rejected → target. The step where the number drops is where the records went.
2. **Count per day / per partition** to narrow it down (often one day or one file is missing).
3. **Key-level diff** – anti-join on the business key.
4. **Check the usual causes:**

| Cause | Example |
| ----- | ------- |
| Pagination not finished | API returned 10 pages, we read 7 |
| Rejected by validation | Rows sit in quarantine |
| Watermark skipped late rows | `updated_at` older than the watermark, no lookback |
| `INNER JOIN` dropped rows | SKU not yet in product master |
| Over-aggressive dedup | Wrong dedup key merged different records |
| Time zone boundary | Rows at 23:30 IST fall into the previous UTC day |
| Partial load | Job died mid-way without transaction |

```sql
-- 1. Which days are short?
SELECT s.order_date,
       s.cnt              AS source_rows,
       COALESCE(t.cnt, 0) AS target_rows
FROM (SELECT order_date, COUNT(*) AS cnt FROM source_orders GROUP BY order_date) s
LEFT JOIN (SELECT order_date, COUNT(*) AS cnt FROM target_orders GROUP BY order_date) t
       ON t.order_date = s.order_date
WHERE s.cnt <> COALESCE(t.cnt, 0)
ORDER BY s.order_date;

-- 2. Exactly which records are missing on that day?
SELECT s.order_id
FROM source_orders s
LEFT JOIN target_orders t ON t.order_id = s.order_id
WHERE t.order_id IS NULL
  AND s.order_date = DATE '2026-12-15';
```

More: [Find exactly which rows are missing in the target](../Data_Engineering_ETL_Pipelines_Interview_QA.md#q7--added--find-exactly-which-rows-are-missing-in-the-target), [Source has 1 million rows, target has 990,000](../PySpark_Interview_QA.md#scenario-4-source-has-1-million-rows-target-has-990000), [The API returns 1,000 records but only 700 get loaded](../Data_Engineering_ETL_Pipelines_Interview_QA.md#scenario-4-the-api-returns-1000-records-but-only-700-get-loaded).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, finding missing records is about first finding where they disappeared, and then exactly which ones.

First, I compare counts at every step for the same batch: source, raw, staging, rejected and target. The step where the number drops tells me where to look. Then I compare counts per day or per partition, because usually only one day or one file is short.

Next, I do a key-level comparison with a left join on the business key to list the exact missing records. Then I check the usual causes: pagination not finished, rows rejected by validation, a watermark that skipped late data, an inner join dropping rows with no master data, a wrong dedup key, or a time zone boundary.

Finally, I fix the cause, reload those records idempotently, and add an automatic reconciliation check so it is caught next time.

</details>

---

## Q5. A job suddenly takes much longer than usual – what do you check?

**Answer:** Compare **this run with a normal run** (run log: duration, rows in, per-step timing) and find which step got slower.

| Possible cause | How to check | Fix |
| -------------- | ------------ | --- |
| **Data volume** grew | Rows in vs normal; input size in S3 | Incremental load, more workers, partitioning |
| **Data skew** | One Spark task runs far longer than the others (Spark UI) | Salting, AQE skew join, broadcast small table |
| **Locks / blocking** | `pg_stat_activity`, `pg_locks` – our query waiting on another | Reschedule, shorter transactions, kill the blocker |
| **Resource contention** | CPU/memory/IO metrics; other heavy jobs at the same time | Move schedule, scale up, limit concurrency |
| **External API slower** | Per-call latency in logs, many 429 / retries | Timeouts, concurrency limits, caching |
| **Query plan changed / stale statistics** | `EXPLAIN ANALYZE` now shows a seq scan / bad join | `ANALYZE` the table, add/restore an index |
| **Small files** | Thousands of tiny files in the input prefix | Compact files, `coalesce` on write |
| **Memory pressure / spill** | Spill to disk in Spark UI, GC time, swap | Bigger workers, fewer columns, filter early |
| **Code change** | Diff since the last fast run | Roll back or fix |

Deep dives: [The job is slow – how do you debug it?](../PySpark_Interview_QA.md#scenario-3-the-job-is-slow--how-do-you-debug-it), [Data skew](../PySpark_Interview_QA.md#q3-what-is-data-skew-and-how-do-you-fix-it), [Small files](../PySpark_Interview_QA.md#q6-the-small-files-problem), [A PySpark job takes 3 hours](../Data_Engineering_ETL_Pipelines_Interview_QA.md#scenario-7-a-pyspark-job-takes-3-hours-for-100-gb--how-do-you-speed-it-up).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, when a job suddenly slows down, something changed, so I compare the slow run with a normal run instead of guessing.

First, I check the run log for rows in and per-step timing, to see whether the data volume grew and which step got slower. If it's a Spark job, I open the Spark UI and look for one task running much longer than the others, which means data skew, or for spills and lots of small files.

If it's a database step, I check for locks and blocking sessions, and I run `EXPLAIN ANALYZE` to see whether the query plan changed, often because of stale statistics or a dropped index. I also check resource contention with other jobs, and latency or retries on external APIs.

Once I find the cause, I fix it, and I add a duration alert, for example twice the normal time, so we see it early next time.

</details>

---

# 2. Logging and Monitoring

## Q6. What is centralised logging and why do you need it?

**Answer:** Centralised logging means **all services and jobs send their logs to one searchable place**, instead of logs sitting on individual servers or containers that may disappear.

| Option | Typical use |
| ------ | ----------- |
| **AWS CloudWatch Logs** + Logs Insights | Lambda, Glue, ECS – logs go there automatically |
| **ELK / OpenSearch** (Elasticsearch, Logstash/Fluent Bit, Kibana) | Self-managed, powerful search and dashboards |
| **Grafana Loki** | Cheap log storage, works with Grafana dashboards |
| Datadog / Splunk | Managed, logs + metrics + traces together |

**Key practices:**

- **Correlation ID / `run_id`** – generate once per request or pipeline run, pass it to every service and log line (also as an HTTP header like `X-Request-ID`), so one search shows the whole story.
- **Structured (JSON) logs** – searchable by field ([Q7](#q7-what-is-structured-logging-show-an-example)).
- **Retention** policy (e.g. 30–90 days) and **no secrets or personal data** in logs.
- Consistent levels: `DEBUG` (dev only), `INFO` (milestones), `WARNING` (handled problem), `ERROR` (failed operation).

Example CloudWatch Logs Insights query:

```
fields @timestamp, level, message, run_id
| filter level = "ERROR" and logger = "inventory_etl"
| sort @timestamp desc
| limit 50
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, centralised logging means all services and jobs send their logs to one searchable place, instead of logs sitting on separate servers or containers that may be gone by the time we debug.

On AWS, Lambda and Glue send logs to CloudWatch Logs automatically, and I can search them with Logs Insights. Other common options are the ELK or OpenSearch stack and Grafana Loki.

The most important practice for me is a correlation ID. I generate a run ID or request ID once and pass it through every service and every log line, so one search shows the whole journey of a request or a pipeline run. I also log in JSON, keep consistent log levels, set a retention period, and never log secrets or personal data.

</details>

---

## Q7. What is structured logging? Show an example.

**Answer:** Structured logging means writing logs as **key–value data (usually one JSON object per line)** instead of free text. Tools can then filter and aggregate by field: `run_id`, `pipeline`, `rows_rejected`, `duration_s`.

| Plain text | Structured |
| ---------- | ---------- |
| `Loaded 1000 rows for inventory in 12s` | `{"level": "INFO", "message": "load finished", "pipeline": "inventory", "rows_in": 1000, "duration_s": 12.4}` |
| Hard to search, needs regex | Filter `rows_rejected > 0`, group by `pipeline` |

```python
import json
import logging
import sys
import uuid
from datetime import datetime, timezone

class JsonFormatter(logging.Formatter):
    def format(self, record: logging.LogRecord) -> str:
        entry = {
            "ts": datetime.fromtimestamp(record.created, tz=timezone.utc).isoformat(),
            "level": record.levelname,
            "logger": record.name,
            "message": record.getMessage(),
        }
        entry.update(getattr(record, "ctx", {}))          # extra structured fields
        if record.exc_info:
            entry["exception"] = self.formatException(record.exc_info)
        return json.dumps(entry)

handler = logging.StreamHandler(sys.stdout)
handler.setFormatter(JsonFormatter())
logger = logging.getLogger("inventory_etl")
logger.addHandler(handler)
logger.setLevel(logging.INFO)
logger.propagate = False

run_id = uuid.uuid4().hex[:8]                              # correlation id for this run
logger.info("load finished", extra={"ctx": {"run_id": run_id, "rows_in": 1000,
                                             "rows_rejected": 3, "duration_s": 12.4}})
try:
    int("N/A")
except ValueError:
    logger.exception("transform failed", extra={"ctx": {"run_id": run_id, "step": "transform"}})

# {"ts": "2026-12-16T05:30:00.123456+00:00", "level": "INFO", "logger": "inventory_etl",
#  "message": "load finished", "run_id": "3f9c1a2b", "rows_in": 1000, "rows_rejected": 3, "duration_s": 12.4}
# {"ts": "...", "level": "ERROR", "logger": "inventory_etl", "message": "transform failed",
#  "run_id": "3f9c1a2b", "step": "transform", "exception": "Traceback ... ValueError: invalid literal ..."}
```

Libraries like `structlog` or `python-json-logger` do the same with less code. Logging basics: [Logging instead of print](../Python_Interview_QA.md#q4-logging-instead-of-print).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, structured logging means writing each log entry as key–value data, usually one JSON object per line, instead of a free-text sentence.

The benefit is that tools like CloudWatch Logs Insights or Kibana can filter and aggregate by field. For example, I can search all errors for one run ID, or sum rejected rows per pipeline, without writing regular expressions.

In Python I do it with the standard `logging` module and a custom JSON formatter, or with a library like `structlog`. Every log line has a timestamp in UTC, the level, the logger name, the message, the run ID, and context fields like rows in, rows rejected and duration. For errors I use `logger.exception`, so the stack trace is included in the same JSON entry.

This makes debugging much faster, and the same fields can feed metrics and dashboards.

</details>

---

## Q8. How do you monitor application health?

**Answer:**

**1. Health endpoints**

| Endpoint | Question it answers | Checks | Used by |
| -------- | ------------------- | ------ | ------- |
| `/health` (liveness) | Is the process alive? | Nothing heavy – just return 200 | Restart the container if it fails |
| `/ready` (readiness) | Can it serve traffic now? | DB `SELECT 1`, cache, required config | Load balancer / ECS / Kubernetes stop sending traffic if 503 |

```python
from fastapi import FastAPI, Response
from fastapi.testclient import TestClient
from sqlalchemy import create_engine, text

app = FastAPI()
engine = create_engine("sqlite://")          # real app: PostgreSQL URL from an env var

@app.get("/health")                           # liveness: process is up
def health():
    return {"status": "ok"}

@app.get("/ready")                            # readiness: dependencies are reachable
def ready(response: Response):
    try:
        with engine.connect() as conn:
            conn.execute(text("SELECT 1"))
        return {"status": "ready", "database": "ok"}
    except Exception:
        response.status_code = 503
        return {"status": "not ready", "database": "unreachable"}

client = TestClient(app)
print(client.get("/health").status_code, client.get("/health").json())   # 200 {'status': 'ok'}
print(client.get("/ready").status_code, client.get("/ready").json())     # 200 {'status': 'ready', 'database': 'ok'}
```

**2. Metrics (the "four golden signals")**

| Signal | Example metric | Example alert |
| ------ | -------------- | ------------- |
| **Latency** | p95 / p99 response time of `/inventory` | p95 > 1 s for 10 min |
| **Errors** | % of 5xx responses | 5xx rate > 2% |
| **Traffic / throughput** | Requests per second, rows processed per run | Sudden drop to 0 |
| **Saturation** | CPU, memory, DB connections used, queue depth | Memory > 85%, DB pool exhausted |

**3. Tools:** CloudWatch metrics + dashboards (ECS, RDS, ALB, Lambda), Prometheus + Grafana, Datadog. Add **synthetic checks** (a script calling `/ready` every minute from outside) and business metrics (orders loaded today, data freshness). FastAPI details: [05_FastAPI_Backend_QA.md](05_FastAPI_Backend_QA.md).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, monitoring application health means knowing the app is up and also that it is working well for users.

First, I expose two endpoints. A `/health` liveness endpoint just returns 200 to show the process is alive, so the platform can restart it if it stops responding. A `/ready` readiness endpoint checks dependencies like the database with a quick `SELECT 1`, and returns 503 if they are down, so the load balancer stops sending traffic.

Then I track the four golden signals: latency like p95 response time, error rate like the percentage of 5xx responses, traffic or throughput, and saturation like CPU, memory, database connections and queue depth. On AWS I use CloudWatch metrics and dashboards, or Prometheus with Grafana.

Finally, I add alerts on these metrics plus business checks like data freshness, because an app can be up but serving stale data.

</details>

---

## Q9. Logging vs monitoring (vs tracing)

**Answer:**

| | **Logging** | **Monitoring (metrics)** | **Tracing** |
| - | ----------- | ------------------------ | ----------- |
| What | Detailed record of individual events | Numbers over time | The path of one request across services |
| Answers | *Why* did it fail? What exactly happened? | *Is* something wrong? How much, since when? | *Where* is the time spent / where did it fail? |
| Example | `ERROR run_id=42 invalid qty "N/A" in row 1003` | Error rate 4%, p95 latency 2.3 s, 3 failed runs today | API 50 ms → DB query 1.8 s → vendor API 400 ms |
| Tools | CloudWatch Logs, ELK, Loki | CloudWatch metrics, Prometheus, Grafana | AWS X-Ray, OpenTelemetry, Jaeger |
| Used for | Debugging after an alert | Dashboards and alerts | Finding slow/failing hops in microservices |

**One-line summary:** monitoring tells you **that** something is wrong, logs tell you **why**, traces tell you **where**. Together they are called **observability**.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, logging, monitoring and tracing answer different questions, and together they give observability.

Logging is a detailed record of individual events, like an error message with the run ID and the bad value. It tells me why something failed. Monitoring is numbers over time, like error rate, latency, failed runs or rows loaded. It tells me that something is wrong and drives dashboards and alerts.

Tracing follows one request across services, for example the API call, then the database query, then a vendor API call, with the time spent in each. It tells me where the time or the failure is.

In practice, an alert from monitoring tells me there is a problem, then I use the trace to find the slow or failing service, and the logs to see exactly why.

</details>

---

## Q10. How do you set up alerts for pipeline failures?

**Answer:**

**How (AWS example):**

```
Glue / Lambda / Airflow task fails
  → EventBridge rule (Glue job state = FAILED) or CloudWatch Alarm (custom metric FailedRuns >= 1)
  → SNS topic
  → Email / Slack (AWS Chatbot or a small Lambda) / PagerDuty for critical
```

Also emit **custom metrics** from the pipeline (rows loaded, rows rejected, duration) with `cloudwatch.put_metric_data` and alarm on them. In Airflow, use `on_failure_callback` and SLA misses.

**What to alert on:**

| Alert | Why |
| ----- | --- |
| Run **failed** | Obvious |
| **No successful run** in the expected window (freshness) | Catches jobs that never started, hung or were not scheduled |
| Duration > 2× normal | Early warning before the SLA is missed |
| **Rows loaded = 0** or far below normal | "Succeeded" but loaded nothing |
| Reject rate > threshold | Data quality problem at source |
| DLQ / quarantine not empty | Messages need attention |

**Avoid alert noise (alert fatigue):**

- Alert on **symptoms that matter to users** (late/wrong data), not every warning.
- **Severity levels:** critical → page/phone; warning → Slack channel; info → dashboard only.
- Use **thresholds over a period** (e.g. 3 failures in 15 min), not single blips; retries first, alert after the last retry fails.
- **Group/deduplicate** alerts; one alert per incident, not per row.
- Every alert has an **owner and a runbook link** (what to check, how to rerun).
- Review alerts monthly – delete ones nobody acts on.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, good alerting means the right person hears about a real problem quickly, without being flooded by noise.

On AWS, I would use an EventBridge rule that fires when a Glue job state is failed, or a CloudWatch alarm on a custom metric like failed runs. Both send to an SNS topic, which then goes to email, Slack or PagerDuty depending on severity. In Airflow I would use failure callbacks and SLA checks.

I don't only alert on failures. I also alert when there has been no successful run within the expected time, when a run takes twice as long as normal, when zero rows were loaded, or when the reject rate is too high, because those are silent failures.

To avoid noise, I alert only after retries are exhausted, use severity levels, group duplicate alerts, and attach a runbook link to every alert, so whoever gets it knows what to do.

</details>

---

# 3. Reliability and Recovery

## Q11. How do you handle memory-related issues?

**Answer:**

| Problem | Fix |
| ------- | --- |
| Loading a huge file at once | Read in **chunks** (`chunksize`), process and write each chunk |
| Building big lists in memory | Use **generators** / streaming (yield one record or page at a time) |
| Wasteful dtypes | `category` for repeated strings, `int32`/`float32`, read only needed columns (`usecols`) |
| Wrong engine for the size | Push work to the database (SQL aggregation) or use DuckDB / PySpark |
| **Memory leak** in a long-running service | Growing cache/global list, unclosed connections/files – watch memory over time, use `tracemalloc`, bounded caches (`lru_cache(maxsize=...)`) |
| Spark **driver** OOM | `collect()` / `toPandas()` on big data, huge broadcast – keep results distributed, write to S3 |
| Spark **executor** OOM | Skew, too-large partitions – more partitions, fix skew, bigger workers |

```python
import io
import pandas as pd

rows = "\n".join(f"SKU{i % 500},WH{i % 5},{i % 100}" for i in range(200_000))
make_csv = lambda: io.StringIO("sku,warehouse_id,qty\n" + rows)

# 1. dtypes: same data, much less memory
full = pd.read_csv(make_csv())
small = pd.read_csv(make_csv(), dtype={"sku": "category", "warehouse_id": "category", "qty": "int16"})
mb = lambda d: round(d.memory_usage(deep=True).sum() / 1e6, 1)
print(mb(full), "MB ->", mb(small), "MB")      # 23.0 MB -> 1.0 MB

# 2. chunks: never hold the whole file, keep only running totals
totals = None
for chunk in pd.read_csv(make_csv(), chunksize=50_000, dtype={"warehouse_id": "category"}):
    part = chunk.groupby("warehouse_id", observed=True)["qty"].sum()
    totals = part if totals is None else totals.add(part, fill_value=0)
print(totals.to_dict())   # {'WH0': 1900000, 'WH1': 1940000, 'WH2': 1980000, 'WH3': 2020000, 'WH4': 2060000}
```

More: [Driver OOM vs Executor OOM](../PySpark_Interview_QA.md#q1-driver-oom-vs-executor-oom), [Container killed – exceeding memory limits](../PySpark_Interview_QA.md#scenario-7-job-fails-with-container-killed--exceeding-memory-limits), [Process a large CSV file (chunking)](../Data_Engineering_ETL_Pipelines_Interview_QA.md#q2-process-a-large-csv-file-chunking), [Generators](../Python_Interview_QA.md#q2-what-is-a-generator-why-use-it).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, most memory problems come from loading more data than needed at one time, so the fix is to stream the data and store it efficiently.

First, I avoid loading big files in one go. I read them in chunks with `chunksize` and keep only running totals, or I use generators to process one record or one API page at a time. Second, I reduce memory per row, by reading only the needed columns and using smaller types like `category` for repeated strings and `int32` for numbers. That alone can cut memory many times.

If the data is really large, I push the work to the database or use PySpark. In Spark, a driver out-of-memory usually means a `collect` or `toPandas` on big data, while an executor out-of-memory usually means skew or very large partitions. For long-running APIs, I watch memory over time to catch leaks like unbounded caches.

</details>

---

## Q12. What is a dead-letter queue (DLQ)?

**Answer:** A DLQ is a **separate queue (or table) where messages that keep failing are moved**, so one bad message does not block or endlessly retry in the main flow, and **nothing is lost**.

```
Main queue ──► Consumer ──► success ──► target
                   │
                   └─ fails N times (e.g. maxReceiveCount = 3) ──► DLQ ──► alert ──► inspect, fix, redrive
```

| Where | How |
| ----- | --- |
| **AWS SQS** | Redrive policy on the queue: `maxReceiveCount = 3` → DLQ; later "redrive" messages back |
| **Lambda (async / event source)** | On-failure destination or DLQ (SQS/SNS) |
| **Kafka** | A separate `orders.dlq` topic written by the consumer |
| **Batch ETL** | The **quarantine table** for invalid rows is the same idea |

**Good practice:** store the **error reason, attempt count and original payload**; **alert when DLQ depth > 0**; only send *permanent* failures there after retries ([Q13](#q13-how-do-you-implement-automatic-retries)); make the consumer **idempotent** so redriven messages do not duplicate data.

```python
TRANSIENT = (ConnectionError, TimeoutError)

def process_with_dlq(messages, handler, max_attempts=3):
    done, dlq = [], []
    for msg in messages:
        for attempt in range(1, max_attempts + 1):
            try:
                done.append(handler(msg))
                break
            except Exception as exc:
                # permanent error -> DLQ at once; transient error -> retry until max_attempts
                if not isinstance(exc, TRANSIENT) or attempt == max_attempts:
                    dlq.append({"payload": msg, "error": repr(exc), "attempts": attempt})
                    break
    return done, dlq

def handler(msg):
    return {"sku": msg["sku"], "qty": int(msg["qty"])}

done, dlq = process_with_dlq([{"sku": "A1", "qty": "5"}, {"sku": "A2", "qty": "five"}], handler)
print(done)   # [{'sku': 'A1', 'qty': 5}]
print(dlq)    # [{'payload': {'sku': 'A2', 'qty': 'five'}, 'error': 'ValueError("invalid literal for int() with base 10: \'five\'")', 'attempts': 1}]
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a dead-letter queue is a separate queue or table where messages that keep failing are moved, so one bad message doesn't block the main flow or retry forever, and nothing is lost.

For example, with AWS SQS I set a redrive policy with a max receive count of three. If a consumer fails to process a message three times, SQS moves it to the DLQ automatically. Lambda and Kafka have similar options, and in batch ETL my quarantine table plays the same role for bad rows.

I store the original payload, the error and the attempt count with each message, and I alert when the DLQ is not empty. Then someone investigates, fixes the bug or the data, and redrives the messages back to the main queue. Because the consumer is idempotent, reprocessing them never creates duplicates.

</details>

---

## Q13. How do you implement automatic retries?

**Answer:**

| Rule | Why |
| ---- | --- |
| **Retry only transient errors** – timeouts, connection resets, HTTP 429 / 502 / 503 / 504, deadlocks | Retrying a 400, 401 or a validation error will never succeed |
| **Exponential backoff** – 1 s, 2 s, 4 s, 8 s ... with a max delay | Gives the system time to recover |
| **Jitter** – random part of the delay | Stops many clients retrying at the same moment ("thundering herd") |
| **Max attempts** (e.g. 3–5), then fail and alert / send to DLQ | No infinite loops |
| **Respect `Retry-After`** header on 429 | The server tells you when to come back |
| **Idempotent operations** | A retried write must not create duplicates (upsert, idempotency key) |
| **Log every retry** with attempt number | Many retries = early warning |

```python
import functools
import logging
import random
import time

logging.basicConfig(level=logging.WARNING, format="%(levelname)s %(message)s")
log = logging.getLogger("retry")

TRANSIENT = (ConnectionError, TimeoutError)

def retry(max_attempts=4, base_delay=1.0, max_delay=30.0, retry_on=TRANSIENT):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(1, max_attempts + 1):
                try:
                    return func(*args, **kwargs)
                except retry_on as exc:
                    if attempt == max_attempts:
                        raise                                    # give up -> alert / DLQ
                    delay = random.uniform(0, min(max_delay, base_delay * 2 ** (attempt - 1)))
                    log.warning("attempt %d failed (%r), retrying in %.2fs", attempt, exc, delay)
                    time.sleep(delay)                            # exponential backoff + full jitter
        return wrapper
    return decorator

calls = {"n": 0}

@retry(base_delay=0.01)
def fetch_inventory():
    calls["n"] += 1
    if calls["n"] < 3:
        raise TimeoutError("vendor API timed out")
    return {"sku": "A1", "qty": 40}

print(fetch_inventory(), "after", calls["n"], "calls")   # {'sku': 'A1', 'qty': 40} after 3 calls

@retry(base_delay=0.01)
def bad_request():
    raise ValueError("400 Bad Request")                  # permanent error: NOT retried

try:
    bad_request()
except ValueError as e:
    print("failed immediately:", e)                      # failed immediately: 400 Bad Request
```

In real projects the **`tenacity`** library does this (`@retry(stop=stop_after_attempt(4), wait=wait_random_exponential(max=30))`); `boto3` and `urllib3` also have built-in retry settings. API-specific retries (429, `Retry-After`): [04_REST_API_Integration_QA.md](04_REST_API_Integration_QA.md).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, retries are useful only for transient errors, and they must be controlled, otherwise they make an outage worse.

First, I decide what is retryable: timeouts, connection errors, HTTP 429 and 5xx errors like 502, 503 and 504. I never retry a 400, a 401 or a validation error, because it will fail every time.

Then I use exponential backoff, so the wait doubles each time, with random jitter, so many clients don't retry at the same moment. I set a maximum number of attempts, usually three to five, and respect the `Retry-After` header for rate limits. After the last attempt, the job fails and alerts, or the message goes to a dead-letter queue.

The operation being retried must be idempotent, so a retried write doesn't create duplicates. In Python I use the `tenacity` library or a small decorator, and I log every retry, because a rising retry count is an early warning sign.

</details>

---

## Q14. How do you handle database connection failures?

**Answer:** Read the exact error first – it usually tells you which layer is broken.

| Error looks like | Likely cause | Check / fix |
| ---------------- | ------------ | ----------- |
| `timeout expired` / `could not connect` | **Network**: security group, NACL, VPC/subnet, DB not publicly accessible, wrong port | `Test-NetConnection host -Port 5432` / `nc -zv host 5432`; SG inbound rule from the app's SG; Lambda/Glue in the right VPC/subnet |
| `could not translate host name` | **DNS** / wrong endpoint | Correct RDS endpoint in config; VPC DNS settings |
| `password authentication failed` | **Credentials** wrong or **secret rotated** | Secrets Manager value vs what the app cached – re-read the secret on auth failure |
| `too many clients already` / `remaining connection slots are reserved` | **Max connections** reached | `pg_stat_activity` – who holds connections? Use a connection pool, close connections, RDS Proxy for Lambda |
| `server closed the connection unexpectedly` | Idle connection dropped (DB restart, failover, firewall idle timeout) | `pool_pre_ping=True`, `pool_recycle` |
| `SSL connection required` | SSL settings | `sslmode=require`, correct CA bundle |
| DB up but queries hang | Locks, long-running queries, DB CPU at 100% | `pg_stat_activity`, RDS Performance Insights, statement timeout |

**Code side – pool settings, timeouts, retries:**

```python
import os
from sqlalchemy import URL, create_engine

url = URL.create(
    "postgresql+psycopg2",
    username=os.environ.get("DB_USER", "app_user"),
    password=os.environ.get("DB_PASSWORD"),            # from Secrets Manager / env, never in code
    host=os.environ.get("DB_HOST", "localhost"),
    port=5432,
    database="supply_chain",
)
engine = create_engine(
    url,
    pool_size=5,            # steady connections per process
    max_overflow=10,        # extra connections at peak
    pool_timeout=30,        # wait max 30 s for a free connection, then error
    pool_recycle=1800,      # replace connections older than 30 min
    pool_pre_ping=True,     # test each connection before use – fixes "server closed the connection"
    connect_args={"connect_timeout": 10,                       # fail fast if DB unreachable
                  "options": "-c statement_timeout=60000"},    # kill queries running > 60 s
)
print(engine.pool.size(), engine.pool.timeout())   # 5 30  (no connection is opened until first use)
```

Then wrap the **connect / query** in the retry decorator from [Q13](#q13-how-do-you-implement-automatic-retries) for `OperationalError` only (not for SQL syntax or constraint errors). Remember: **total connections = processes × (pool_size + max_overflow)** must stay below the DB's `max_connections`. Basics: [Connect to a database](../Python_Interview_QA.md#q3-connect-to-a-database).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the exact error message usually tells me which layer is broken, so I start there.

If it's a timeout or "could not connect", it's usually the network, so I check the security group, the VPC and subnet of the Lambda or Glue job, and test the port. If the host name can't be resolved, it's DNS or a wrong endpoint. If authentication fails, I check whether the secret was rotated in Secrets Manager and the app is using an old cached password. If it says too many clients, I check `pg_stat_activity` to see who is holding connections.

On the code side, I use a connection pool with sensible limits, `pool_pre_ping` so dead connections are replaced, `pool_recycle`, a connect timeout and a statement timeout. I retry only connection errors with backoff, never SQL errors. For Lambda, I use RDS Proxy so many invocations don't exhaust the connections.

</details>

---

## Q15. How do you prevent recurring production issues?

**Answer:** Fix the **root cause**, not just the symptom, and make the fix **permanent and automatic**.

1. **Root-cause analysis** – ask "why?" until you reach a cause you can fix (**5 Whys**):
   *Dashboard empty* → load failed → vendor file had a new date format → we parse with guessing → **no per-source format and no validation**.
2. **Blameless postmortem** (short doc): timeline, impact, root cause, what went well, action items with owners and dates.
3. **Turn every incident into a guard:**

| Guard | Example |
| ----- | ------- |
| **Test** | Unit test with the exact bad input that broke production |
| **Validation / contract check** | Explicit date format per source; schema check |
| **Alert** | Freshness alert so a missed load is seen at 6:30, not 10:00 |
| **Runbook** | Steps to check and rerun, linked from the alert |
| **Automation** | Automatic retry for the transient part; idempotent rerun button |
| **Design change** | Pin dependency versions, add connection pooling, increase memory with headroom |

4. **Track incidents** – if the same type keeps coming back, it gets priority in the next sprint.
5. **Share** the learning with the team (and update coding standards / PR checklist).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, preventing recurring issues means fixing the root cause, not just rerunning the job, and turning every incident into a permanent guard.

First, I do a root-cause analysis using the five whys. For example, the dashboard was empty because the load failed, which happened because a vendor changed the date format, and the real root cause was that we had no explicit format per source and no validation.

Then I write a short blameless postmortem with the timeline, impact, root cause and action items with owners. Each action item adds a guard: a unit test with the exact input that broke production, a validation or contract check, an alert like data freshness, a runbook linked from the alert, or a design change like pinning dependency versions.

Finally, I track incidents over time, so if the same type keeps coming back it gets priority, and I share the learning with the team.

</details>

---

# 4. Real-World Scenarios

## Scenario 1: A pipeline ran fine for 6 months and suddenly fails – what do you check?

**Answer:** Code that worked for 6 months failing means **something changed** – in the code, the environment or the data. I go through the list from the error message outwards:

| Area | What may have changed |
| ---- | --------------------- |
| **Code / deploy** | Recent release, config change, feature flag – check git history and deploy log |
| **Dependencies** | Unpinned library upgraded (pandas, boto3), new Glue/Python runtime version, base Docker image updated |
| **Source data** | Schema change, new column/format, new unexpected values (nulls, special characters, emoji), new vendor file name |
| **Data volume** | Growth over 6 months → out of memory, Lambda 15-min timeout, Glue job timeout |
| **Credentials & certificates** | Password/secret rotated, API key or token expired, SSL certificate expired, IAM role/policy changed |
| **Infrastructure** | Disk/storage full, DB `max_connections` reached, S3 bucket policy, VPC/security group change, service quotas |
| **External APIs** | Vendor changed the API version, new rate limits, endpoint deprecated |
| **Calendar edge cases** | Month-end, year-end, leap day (29 Feb), daylight-saving change, first run of a new year partition |

**Steps:** read the first error and stack trace → compare the failing run with the last successful run (input size, file, schema, versions) → reproduce with that input in dev → fix → rerun idempotently → reconcile → add a guard (pin versions, schema check, volume/expiry alerts).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, if a pipeline worked for six months and suddenly fails, something has changed, and my job is to find what.

First, I read the first error and stack trace, and I compare the failing run with the last successful one: input size, file names, schema and library versions. Then I go through the usual suspects. Was there a recent deploy or config change? Did an unpinned dependency or the Glue runtime get upgraded? Did the source change its schema, format or values? Has the data grown enough to hit memory or timeout limits? Did a password, token or certificate expire? Is the disk full, or are database connections maxed out? It could even be a calendar edge case like a leap day.

Then I reproduce it in dev with the same input, fix it, rerun idempotently and reconcile. Finally, I add a guard, like pinned versions, a schema check or an expiry alert.

</details>

---

## Scenario 2: The database has 10 million records but the report shows 8 million

**Answer:** The 2 million are usually not "lost" – the report is **counting something different**. I trace the numbers from table to report.

| Check | What to look for |
| ----- | ---------------- |
| **Report filters** | Date range, status (`status <> 'CANCELLED'`), region, default filters in the BI tool |
| **Joins** | `INNER JOIN` to a dimension drops rows with no match (new SKUs not in `dim_product`) |
| **Which table / when** | Report reads a summary table, an old extract, a cached dataset or a replica with lag |
| **Refresh** | Incremental refresh failed; report still shows last week's data |
| **Deduplication / grain** | Report counts distinct orders, DB counts order lines |
| **Time zone** | Report day boundaries in IST vs data in UTC |
| **Security** | Row-level security – the user only sees their regions |
| **Tool limits** | Row limit or sampling in the BI tool |

```sql
-- How many fact rows would an INNER JOIN to the product dimension drop?
SELECT COUNT(*)                                      AS total_rows,
       COUNT(p.sku)                                  AS rows_with_product,
       COUNT(*) - COUNT(p.sku)                       AS rows_dropped_by_inner_join
FROM fact_inventory f
LEFT JOIN dim_product p ON p.sku = f.sku;

-- Count step by step, adding one report filter at a time
SELECT COUNT(*) FROM fact_inventory;                                    -- 10,000,000
SELECT COUNT(*) FROM fact_inventory WHERE status <> 'CANCELLED';        -- ?
SELECT COUNT(*) FROM fact_inventory
WHERE status <> 'CANCELLED' AND snapshot_date >= DATE '2026-01-01';    -- ? -> where does it become 8M?
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, when the database shows 10 million and the report shows 8 million, the records are usually not lost. The report is counting something different, so I trace the numbers from the table to the report.

First, I take the report's actual query and apply its filters to the table one at a time, like date range, status and region, and see where the count drops to 8 million. Very often it's an inner join to a dimension, for example new SKUs that are not yet in the product master, so those rows silently disappear. I check that with a left join and count the unmatched rows.

Then I check whether the report reads an old extract or a cache, whether the last refresh failed, whether it counts orders instead of lines, and time zone or row-level security differences.

Once I find it, I fix the data or the definition, and add a reconciliation check.

</details>

---

## Scenario 3: The pipeline succeeds but the dashboard shows wrong values

**Answer:** "Succeeded" only means **no exception** – not that the numbers are right. I compare the dashboard number with the **source** number for the same filter and then walk through each layer.

| Likely cause | Example |
| ------------ | ------- |
| **Join fan-out** | Joining orders to shipments (one-to-many) doubles the order amount |
| **Duplicate load** | Same batch loaded twice because the load was not idempotent |
| **Stale data** | Dashboard cache or extract not refreshed; upstream job loaded 0 rows but "succeeded" |
| **Wrong metric definition** | Gross vs net, including cancelled/returned orders, different "inventory" definitions |
| **Units / currency** | Cases vs pieces, USD vs INR, cost not converted |
| **Time zone / date** | Orders after 18:30 IST counted on the next UTC day |
| **Silent bad data** | Nulls treated as 0, defaults hiding missing values |
| **Partial source data** | Source extract ran before the source finished its day |

```sql
-- Join fan-out: one order (amount 100) with two shipments looks like 200
SELECT SUM(o.amount)                AS wrong_total      -- 200
FROM orders o
JOIN shipments s ON s.order_id = o.order_id;

SELECT SUM(amount)                  AS correct_total    -- 100
FROM orders
WHERE order_id IN (SELECT order_id FROM shipments);
```

**Prevention:** data-quality tests on outputs (no duplicate keys, totals match the source, value ranges, freshness), a single documented metric definition (semantic layer), and alerts on "0 rows loaded".

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a successful run only means there was no exception, not that the numbers are correct, so I treat this as a data correctness problem.

First, I pick one specific number on the dashboard, for example yesterday's total for one warehouse, and calculate it directly from the source. Then I walk through each layer, staging, warehouse table and dashboard query, to see where the numbers start to differ.

The common causes I check are a one-to-many join that duplicates amounts, the same batch loaded twice, a stale cache or a job that loaded zero rows, a different metric definition like gross versus net, units or currency not converted, and time zone boundaries.

After fixing it and correcting the data, I add automated data-quality checks on the output, like no duplicate keys, totals matching the source, and freshness, plus one documented definition for each metric, so this is caught before users see it.

</details>

---

## Scenario 4: A vendor changes its API response structure without telling you

**Example:** `{"sku": "A1", "qty": 40}` becomes `{"item": {"sku": "A1"}, "quantity": {"available": 40}}`.

**Answer:**

1. **Contract validation on every response** – validate against a schema (Pydantic / JSON Schema) **before** processing.
2. **Fail fast and alert** if required fields are missing – do not load nulls or zeros as if they were real stock.
3. **Quarantine the raw responses** (keep them in S3) so nothing is lost and you can reprocess later.
4. **Version mapping / adapter** – support the old and new structures side by side, mapping both to one internal model.
5. **Talk to the vendor** – confirm the change, ask for the API version, changelog and notice period; pin a versioned endpoint (`/v1/`) if available.
6. **Contract tests** in CI with sample responses, and a scheduled check against the vendor's sandbox.

```python
from pydantic import BaseModel, ValidationError

class StockV1(BaseModel):            # old format: {"sku": "A1", "qty": 40}
    sku: str
    qty: int

class StockV2(BaseModel):            # new format: {"item": {"sku": ...}, "quantity": {"available": ...}}
    class Item(BaseModel):
        sku: str
    class Quantity(BaseModel):
        available: int
    item: Item
    quantity: Quantity

def to_internal(payload: dict) -> dict:
    """Try each known contract version; map to ONE internal model."""
    for model, mapper in (
        (StockV1, lambda m: {"sku": m.sku, "qty": m.qty}),
        (StockV2, lambda m: {"sku": m.item.sku, "qty": m.quantity.available}),
    ):
        try:
            return mapper(model.model_validate(payload))
        except ValidationError:
            continue
    raise ValueError(f"Unknown vendor contract: keys={sorted(payload)}")   # fail fast + alert + quarantine

print(to_internal({"sku": "A1", "qty": 40}))                                      # {'sku': 'A1', 'qty': 40}
print(to_internal({"item": {"sku": "A1"}, "quantity": {"available": 40}}))       # {'sku': 'A1', 'qty': 40}
try:
    to_internal({"product": "A1", "stock": 40})
except ValueError as e:
    print(e)                                        # Unknown vendor contract: keys=['product', 'stock']
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the biggest risk here is not the failure itself but silently loading wrong data, like missing quantities becoming zero stock, so I design for the change to be caught immediately.

First, I validate every vendor response against a contract, using a Pydantic model or JSON Schema, before processing it. If required fields are missing, the job fails fast and alerts, and I keep the raw responses in S3, so nothing is lost and I can reprocess them.

Then I contact the vendor to confirm the change and ask for the new version and a changelog. In the code, I add an adapter so both the old and new structures map to the same internal model, and the rest of the pipeline does not change. Then I reprocess the quarantined responses.

To prevent surprises, I keep contract tests with sample responses in CI, pin a versioned endpoint if offered, and agree a notice period for changes.

</details>

---

## Scenario 5: It works locally but fails after deployment

**Answer:** Something is **different between my machine and the server**. I compare them one by one:

| Difference | Example |
| ---------- | ------- |
| **Environment variables / config** | `DATABASE_URL` not set, wrong stage config, `.env` file only exists locally |
| **Secrets** | Secret name wrong, no permission to read it from Secrets Manager |
| **Dependency versions** | Not pinned → server installs a newer pandas/numpy; missing system library |
| **Python version** | 3.12 locally, 3.9 on the server (new syntax fails) |
| **File paths** | Windows `C:\data\...` or relative paths; case-sensitive filenames on Linux |
| **Permissions / IAM** | Local uses my admin AWS profile; the deployed role lacks `s3:GetObject` |
| **Network** | Server cannot reach the DB or vendor API (VPC, security group, proxy, firewall) |
| **Time zone / locale** | Local IST, server UTC – date logic shifts by a day |
| **Resources** | Container memory 512 MB vs 16 GB laptop; Lambda timeout |
| **Data** | Production data is bigger or messier than the local sample |

**Steps:** read the deployed logs → check config/env and IAM first (most common) → **reproduce with the same Docker image and same env vars** locally (`docker run --env-file ...`) → fix → add the missing check.

**Prevention:** Docker image built once and promoted dev → staging → prod; pinned dependencies (lock file); config validated at startup; a staging environment like production; a smoke test after every deployment.

```python
import os

REQUIRED_SETTINGS = ["DATABASE_URL", "VENDOR_API_BASE_URL", "AWS_REGION"]

def check_config(env=os.environ):
    """Run at startup: fail immediately with a clear message instead of failing later."""
    missing = [name for name in REQUIRED_SETTINGS if not env.get(name)]
    if missing:
        raise RuntimeError(f"Missing required settings: {missing}")
    return "config OK"

print(check_config({"DATABASE_URL": "postgresql://...", "VENDOR_API_BASE_URL": "https://...",
                    "AWS_REGION": "ap-south-1"}))                    # config OK
try:
    check_config({"AWS_REGION": "ap-south-1"})
except RuntimeError as e:
    print(e)              # Missing required settings: ['DATABASE_URL', 'VENDOR_API_BASE_URL']
```

Deployment pipelines, environments and rollback: [07_CICD_Git_Testing_QA.md](07_CICD_Git_Testing_QA.md). Settings with Pydantic: [05_FastAPI_Backend_QA.md](05_FastAPI_Backend_QA.md).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, if it works locally but fails after deployment, something is different between my machine and the server, so I compare them systematically.

First, I read the logs from the deployed environment. Then I check the most common causes: missing environment variables or config, secrets the app cannot read, and IAM permissions, because locally I often use my own AWS profile with more access than the deployed role. After that I check dependency and Python versions, file paths and case-sensitive file names on Linux, network access to the database or vendor API, time zone differences, and memory or timeout limits.

To confirm, I reproduce it locally using the same Docker image and the same environment variables. Then I fix it.

To prevent it, I build one Docker image and promote it through dev, staging and production, pin dependencies, validate config at startup, and run a smoke test after every deployment.

</details>

---

# 5. Quick Revision – Cheat Sheet

| Topic | Remember this |
| ----- | ------------- |
| Debug a failed pipeline | Impact → failed step → first error → what changed → reproduce → fix → idempotent rerun → reconcile → prevent |
| Type mismatch | Explicit types, IDs as text, land raw as text, coerce + quarantine, fix at source |
| Schema mismatch | Compare expected vs actual at start; extra column = warn, missing/renamed/type change = fail fast |
| Missing records | Count at every step and per day → anti-join on key → pagination, rejects, watermark, inner join, dedup, time zone |
| Job slower | Compare with a normal run: volume, skew, locks, contention, API latency, plan/stats, small files, spill |
| Centralised logging | CloudWatch Logs / ELK / Loki, correlation id (`run_id`, `X-Request-ID`), retention, no secrets |
| Structured logging | One JSON object per line with fields; `logging` + JSON formatter or `structlog` |
| App health | `/health` (alive) vs `/ready` (dependencies, 503); latency, errors, traffic, saturation |
| Logs vs metrics vs traces | Metrics say *that*, logs say *why*, traces say *where* |
| Alerts | Failure, freshness, duration, 0 rows, reject rate, DLQ; severity, after retries, runbook, no noise |
| Memory | Chunks, generators, dtypes (`category`, `int32`), `usecols`, push down to DB/Spark; driver vs executor OOM |
| DLQ | Failing messages moved aside after N tries; payload + error stored; alert on depth; fix and redrive |
| Retries | Transient only, exponential backoff + jitter, max attempts, `Retry-After`, idempotent, log retries |
| DB connection failures | Read the error: network/SG, DNS, credentials/rotation, max connections; pool + `pool_pre_ping` + timeouts |
| Recurring issues | 5 Whys, blameless postmortem, test + validation + alert + runbook per incident |
| Worked 6 months then failed | Something changed: deploy, dependencies, source data, volume, expired credentials, infra, calendar edge case |
| 10M vs 8M in report | Filters, inner joins, different/stale table, grain, time zone, row-level security |
| Success but wrong values | Join fan-out, double load, stale cache, metric definition, units/currency, time zone |
| Vendor API changed | Contract validation, fail fast + alert, quarantine raw, versioned adapter, talk to vendor, contract tests |
| Works locally, not deployed | Env vars, secrets, IAM, versions, paths, network, time zone, memory; same Docker image to reproduce |
