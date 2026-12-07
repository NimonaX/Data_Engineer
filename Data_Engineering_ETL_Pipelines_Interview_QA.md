# Data Engineering & ETL/ELT Pipelines – Data Engineer Interview Q&A

Simple, interview-ready answers on building, fixing and speeding up data pipelines, with AWS examples (S3, Glue, PySpark, DMS, Redshift).

> Topics already explained in the other files are **linked, not repeated**:
> [Data_Management_Interview_QA.md](Data_Management_Interview_QA.md) (Incremental Loading, Idempotency, Deduplication, Validation, SCD, Reconciliation) and
> [Data_Architecture_Modelling_Interview_QA.md](Data_Architecture_Modelling_Interview_QA.md) (ETL vs ELT, Batch vs Streaming, Data Lake vs Warehouse).
> Sections marked **➕ Added** are answers that were missing from the original notes.

## Table of Contents

1. [Theory Questions](#1-theory-questions)
2. [Scenario-Based Questions](#2-scenario-based-questions)
3. [Practical SQL Questions](#3-practical-sql-questions)
4. [Practical Python Questions](#4-practical-python-questions)
5. [AWS ETL Architecture](#5-aws-etl-architecture)
6. [Advanced Terms – Explained Simply](#6-advanced-terms--explained-simply)
7. [Explaining Your Own Project](#7-explaining-your-own-project)
8. [Key Differences – Cheat Sheet](#8-key-differences--cheat-sheet)
9. [Practice Questions – With Answers](#9-practice-questions--with-answers)

---

# 1. Theory Questions

## Q1. What is ETL?

**Answer:**

ETL stands for **Extract, Transform, Load**. We extract data from source systems, transform it into the required format, and load it into a target such as a data warehouse.

**Example:** Student data comes from CRM, website and LMS. I extract it with Python or SQL, clean it and remove duplicates with PySpark, and load the final data into Amazon Redshift.

```
CRM / Website / LMS  →  Extract (Python, SQL)  →  Transform (PySpark: clean, dedupe)  →  Load (Redshift)
```

---

## Q2. What is ELT, and how is it different from ETL?

**Answer:**

ELT is **Extract, Load, Transform** – we load raw data first, then transform it *inside* the target platform (for example with SQL in Redshift or Snowflake).

- **ETL:** MySQL → clean with Python/PySpark → load into Redshift.
- **ELT:** MySQL → load raw into S3 / Redshift → transform with SQL there.

**Which one would you choose?** ELT for large cloud warehouses (cheap, scalable compute, raw data kept). ETL when data must be cleaned or **masked before** it reaches the target (sensitive data).

Full comparison table: [Data_Architecture_Modelling_Interview_QA.md → ETL vs ELT](Data_Architecture_Modelling_Interview_QA.md#q5--added--etl-vs-elt).

---

## Q3. What is Data Ingestion?

**Answer:**

Data ingestion means **collecting data from different sources and moving it into central storage** (like S3) so it can be processed.

| Method      | How it works                                      | Example                                  |
| ----------- | ------------------------------------------------- | ---------------------------------------- |
| Batch       | Collect data on a schedule                        | Nightly export of the sales table        |
| Real-time   | Collect data continuously as events happen        | Payment events through Kafka / Kinesis   |
| API-based   | Call a REST API to pull data                      | Python script pulling CRM leads          |
| CDC         | Capture inserts, updates, deletes from a database | AWS DMS reading MySQL changes            |

**Example:** I use Python to pull CRM data from its API and AWS DMS / Glue to bring database tables into Amazon S3.

---

## Q4. Batch vs Stream Processing

**Answer:** Batch processes data **in scheduled chunks** (higher latency, e.g. daily sales ETL). Streaming processes **each event as it arrives** (low latency, e.g. live payment monitoring).

**When would you use streaming?** When the business needs answers in seconds – fraud detection, live transaction monitoring, app event processing.

More detail: [Data_Architecture_Modelling_Interview_QA.md → Batch vs Streaming](Data_Architecture_Modelling_Interview_QA.md#q6--added--batch-vs-streaming).

---

## Q5. Full Load vs Incremental Load

**Full load** – extract and load the **entire** dataset every time. If the source has 100,000 rows, all 100,000 are processed.
Good for: small tables, the first (initial) migration, or when a complete refresh is required.

**Incremental load** – process **only new or changed** rows (using `updated_at`, an ID, or CDC).
Good for: large tables where only a small part changes daily.

> **Simple line:** "Full load = reload everything. Incremental = load only what changed since the last run."

Full explanation with SQL: [Data_Management_Interview_QA.md → Incremental Loading](Data_Management_Interview_QA.md#9-what-is-incremental-loading).

**In production** I never hardcode the date in the query – I use a **watermark** (next question).

---

## Q6. What is a Watermark?

**Answer:**

A watermark is a **saved marker of how far the pipeline has successfully processed** the source data – usually the last `updated_at` value.

**Example:**

```
Last successful watermark:  2026-12-06 23:59:59
Next run extracts:          WHERE updated_at > '2026-12-06 23:59:59'
```

- I store the watermark in a **control table** (or pipeline metadata).
- I update it **only after the load succeeds** – if the job fails, the next run starts from the old watermark, so no data is skipped.
- To catch late updates, I can use a small **lookback window** (e.g. re-read the last 1 hour) and rely on MERGE so re-reading doesn't create duplicates.

---

## Q7. What is CDC (Change Data Capture)?

**Answer:**

CDC **captures only the changes** (INSERT, UPDATE, DELETE) happening in a source database and sends them to the target, instead of re-reading the whole table.

**Example:** A student changes their phone number → CDC captures that one UPDATE → the target table is updated.

| CDC type        | How it works                                  | Note                                    |
| --------------- | --------------------------------------------- | --------------------------------------- |
| Timestamp-based | Query rows where `updated_at > watermark`     | Simple, but **misses hard deletes**     |
| Log-based       | Reads the database transaction log (binlog)   | Best – catches deletes, low source load |
| Trigger-based   | DB triggers write changes to an audit table   | Adds load on the source database        |

**Tools:** AWS DMS, Debezium, database-native CDC.

---

## Q8. Deduplication and Validation in ETL

These are explained fully in the first file:

- **Deduplication** – [Data_Management_Interview_QA.md → Data Deduplication](Data_Management_Interview_QA.md#4-what-is-data-deduplication). Keep-latest-row SQL with `ROW_NUMBER()`: [Data_Architecture_Modelling_Interview_QA.md → SQL Q1](Data_Architecture_Modelling_Interview_QA.md#q1--added--remove-duplicates-and-keep-the-latest-record).
- **Validation** – [Data_Management_Interview_QA.md → Data Validation](Data_Management_Interview_QA.md#10-what-is-data-validation).

**ETL-specific point to add:** invalid rows (NULL student ID, negative payment amount, bad email, wrong date format) go to a **quarantine / error table** – never silently dropped – so they can be investigated and reprocessed.

---

## Q9. How do you handle errors in an ETL pipeline?

**Answer:**

1. **Catch errors** – `try / except` in Python, with clear log messages.
2. **Log details** – error message, failed step, failed record IDs.
3. **Retry temporary failures** – e.g. an API returns 503 → retry with **exponential backoff** (wait 1s, 2s, 4s, 8s…).
4. **Park permanent failures** – bad records go to a **dead-letter / quarantine** location.
5. **Alert** – send a notification through SNS or email.
6. **Track status** – write run status (started / success / failed) to a control table.
7. **Safe restart** – make the load idempotent so a rerun doesn't create duplicates.

> **Simple line:** "Temporary errors → retry. Bad data → quarantine. Every failure → log + alert. Rerun → no duplicates."

---

## Q10. Idempotency in ETL

Explained in [Data_Management_Interview_QA.md → Idempotency](Data_Management_Interview_QA.md#8-what-is-idempotency).

**ETL example to say:** A pipeline loads 1,000 payments, then fails before updating its status. On rerun it must not insert those 1,000 payments again. I prevent this with **unique keys, MERGE/UPSERT, transactions, and updating the watermark only after success**.

---

## Q11. INSERT vs UPDATE vs UPSERT vs MERGE

| Operation | What it does                                                                 |
| --------- | ---------------------------------------------------------------------------- |
| INSERT    | Adds new rows                                                                |
| UPDATE    | Changes existing rows                                                        |
| UPSERT    | Inserts if the row is new, updates if it already exists                      |
| MERGE     | Compares source with target and does insert / update / delete based on conditions |

```sql
MERGE INTO target_students t
USING staging_students s
ON t.student_id = s.student_id

WHEN MATCHED THEN
    UPDATE SET student_name = s.student_name

WHEN NOT MATCHED THEN
    INSERT (student_id, student_name)
    VALUES (s.student_id, s.student_name);
```

**Explain it:** match on `student_id` – if the student exists, update the name; if not, insert a new row. This is the standard way to do incremental loads. (Exact syntax varies by database.)

---

## Q12. What is Pipeline Orchestration?

**Answer:**

Orchestration means **scheduling, ordering and monitoring the steps of a pipeline** so each step runs only after the previous one succeeds.

**Example flow:**

1. Extract data from MySQL.
2. Upload raw data to S3.
3. Run the AWS Glue transformation.
4. Load into Redshift.
5. Run data quality checks.
6. Send a success / failure notification.

**Tools:** Apache Airflow, AWS Step Functions (scheduled by EventBridge).

> **Simple line:** "Transformation *processes* the data; orchestration *coordinates* the steps."

---

## Q13. How do you monitor an ETL pipeline?

**Answer:** With logs, metrics, alerts and data quality checks.

**Metrics I track:**

- Run time of each job.
- Records extracted, processed, loaded and failed.
- Data freshness (when was the table last updated?).
- API response time.
- CPU / memory usage of workers.

**In AWS:** CloudWatch for logs, metrics, dashboards and alarms; SNS for notifications.

---

# 2. Scenario-Based Questions

## Scenario 1: Design an ETL pipeline for CRM, Website, LMS and Payment data

**Answer:**

1. **Ingestion** – CRM and LMS through REST APIs; website through its application database; payments through API or transaction exports.
2. **Raw storage (S3)** – one folder per source, data kept exactly as received:

   ```
   s3://company-data/
       raw/
           crm/
           website/
           lms/
           payments/
   ```

3. **Transformation (AWS Glue + PySpark)** – standardise column names and formats, handle missing values, remove duplicates, validate, and match students across systems.
4. **Load** – into Amazon Redshift (or RDS for relational needs).
5. **Data quality** – check record counts, primary keys, NULLs and payment totals.
6. **Orchestration & monitoring** – Step Functions or Airflow to run the steps, CloudWatch to monitor, SNS to alert on failure.

**Closing line:** "This gives an automated, scalable pipeline that brings all four systems into one consistent, reliable place for reporting."

---

## Scenario 2: 10 million rows in the source, only 10,000 change daily – how do you load?

**Answer:** Incremental loading with a watermark, not a full load.

**Control table:**

| Pipeline         | Last_Watermark      |
| ---------------- | ------------------- |
| student_pipeline | 2026-12-06 23:59:59 |

```sql
SELECT *
FROM students
WHERE updated_at > :last_watermark;
```

Then:

1. Load the changed rows into a **staging table**.
2. **Validate** them.
3. **Deduplicate** by student ID (keep the latest).
4. **MERGE** into the target.
5. **Reconcile** source vs target counts.
6. **Update the watermark** – only after everything succeeded.

**Follow-up: What if a record is updated late or has an older timestamp?**
Use a **lookback window** (re-read a little before the watermark) or switch to **log-based CDC**. Because the load uses MERGE, re-reading the same rows is safe.

---

## Scenario 3: The ETL pipeline fails halfway – what do you do?

**Answer:**

1. **Find the failed step** from logs:

   ```
   Extract       SUCCESS
   Raw Load      SUCCESS
   Transform     SUCCESS
   Target Load   FAILED
   ```

2. **Find the cause** – DB connection failure, schema mismatch, out of memory, invalid records, network timeout.
3. **Fix it and restart from the failed step** (checkpoint), not from the beginning.
4. **Make sure the rerun is safe** – the load is idempotent and the watermark did **not** move forward.

**Follow-up: Some rows were already loaded before the failure?**
Load inside a **transaction** (all or nothing), or load into **staging** and then do one controlled MERGE. I also tag every run with a **batch ID**, so I can see exactly which rows belong to the failed run and clean or re-merge them.

---

## Scenario 4: The API returns 1,000 records but only 700 get loaded

**Answer:** First check **pagination** – most APIs return only part of the data per call, so maybe not all pages were read. Then check:

1. API response status codes.
2. Pagination / continuation tokens.
3. Rate limits (some calls may have been rejected with 429).
4. Filters in the transformation.
5. Rejected / invalid records.
6. Target constraints (e.g. duplicate key errors).
7. Record counts in the logs at each step.

I keep a count at every stage, so the gap is easy to find:

```
Records received     = 1000
Records transformed  = 950
Records rejected     = 50
Records loaded       = 950
```

---

## Scenario 5: How do you handle API rate limits?

**Answer:** First read the API's rate-limit policy (e.g. 100 requests/minute). Then:

- Keep the request rate under the limit.
- Use pagination.
- On **HTTP 429** (too many requests) or 5xx errors, retry with **exponential backoff**.
- Respect the `Retry-After` header if the API sends it.
- **Checkpoint** progress so a failure doesn't restart from page 1.

```python
import time
import requests

url = "https://api.example.com/students"

for attempt in range(5):
    response = requests.get(url, timeout=30)

    if response.status_code == 200:
        data = response.json()
        break
    elif response.status_code in [429, 500, 502, 503, 504]:
        time.sleep(2 ** attempt)   # wait 1, 2, 4, 8, 16 seconds
    else:
        response.raise_for_status()
else:
    raise Exception("API request failed after retries")
```

**Explain it:** success → stop; temporary error → wait longer each time and retry; any other error → fail immediately; still failing after 5 tries → raise an error.

---

## Scenario 6: Source records get updated – how do you keep history?

**Answer:** First ask whether the business needs **only the latest value** (SCD Type 1 – overwrite) or **full history** (SCD Type 2 – expire the old row, insert a new one with start/end dates).

Example: student moves Mumbai → Pune. With SCD Type 2 both rows are kept, so we can report where the student lived at any point in time.

Full example: [Data_Management_Interview_QA.md → Historical Data / SCD](Data_Management_Interview_QA.md#5-how-do-you-manage-historical-data).

---

## Scenario 7: A PySpark job takes 3 hours for 100 GB – how do you speed it up?

**Answer:** First check the **Spark UI and execution plan** to find the slow stage. Then:

| Fix                                  | Why it helps (simple)                                      |
| ------------------------------------ | ---------------------------------------------------------- |
| Filter early, select only needed columns | Less data flows through the job                        |
| Partition pruning / predicate pushdown | Spark skips files and partitions it doesn't need         |
| Use Parquet (columnar)               | Reads only the needed columns, compressed                  |
| Broadcast join for small tables      | Sends the small table to every worker – no big shuffle     |
| Avoid unnecessary shuffles           | Shuffles move data across the network – the slowest part   |
| Right-size partitions                | Not too many tiny tasks, not a few huge ones               |
| Fix data skew (e.g. salting)         | One huge partition makes every other worker wait           |
| Avoid `collect()`                    | It pulls all data to the driver and can crash it           |
| Cache only reused DataFrames         | Avoids recomputing, but caching everything wastes memory   |
| Right-size Glue workers              | Too many workers wastes money, too few is slow             |

Then I **benchmark** before/after – run time and cost.

---

## Scenario 8: How do you make sure source and target data match?

**Answer:** Source-to-target **reconciliation** for the same batch or business date. I compare:

- Total record count.
- Total amount (e.g. sum of payments).
- Number of failed / rejected records.
- Duplicate transaction IDs.

```sql
SELECT COUNT(*)    AS total_transactions,
       SUM(amount) AS total_amount
FROM payments
WHERE business_date = '2026-12-06';
```

Run it on both source and target; if anything differs, check rejected records and the transformation logic. More: [Data_Management_Interview_QA.md → Data Reconciliation](Data_Management_Interview_QA.md#4-what-is-data-reconciliation).

---

# 3. Practical SQL Questions

## Q1. Load only new records from source to target

```sql
INSERT INTO target_students (student_id, student_name, email)
SELECT s.student_id,
       s.student_name,
       s.email
FROM staging_students s
LEFT JOIN target_students t
    ON s.student_id = t.student_id
WHERE t.student_id IS NULL;
```

**Explain it:** the LEFT JOIN finds staging rows with no match in the target (`t.student_id IS NULL`) – those are new, so only they get inserted.

## Q2. Find duplicate records

```sql
SELECT student_id,
       COUNT(*) AS total
FROM staging_students
GROUP BY student_id
HAVING COUNT(*) > 1;
```

## Q3. Keep the latest record per student

```sql
WITH ranked_students AS (
    SELECT *,
           ROW_NUMBER() OVER (
               PARTITION BY student_id
               ORDER BY updated_at DESC
           ) AS rn
    FROM staging_students
)
SELECT *
FROM ranked_students
WHERE rn = 1;
```

## Q4. Update existing records and insert new ones

Use `MERGE` – see [Q11 above](#q11-insert-vs-update-vs-upsert-vs-merge).

## Q5. Find records that failed validation

```sql
SELECT *
FROM staging_students
WHERE student_id IS NULL
   OR email IS NULL
   OR email NOT LIKE '%@%';
```

## Q6. Compare source and target record counts

```sql
SELECT 'SOURCE' AS table_name, COUNT(*) AS total FROM source_students
UNION ALL
SELECT 'TARGET' AS table_name, COUNT(*) AS total FROM target_students;
```

> Equal counts alone don't prove the data is the same – also compare keys, amounts and important columns.

## Q7. ➕ Added – Find exactly which rows are missing in the target

```sql
SELECT s.student_id
FROM source_students s
LEFT JOIN target_students t
    ON s.student_id = t.student_id
WHERE t.student_id IS NULL;
```

**Explain it:** counts tell you *how many* are missing; this tells you *which* ones, so you can reprocess just those.

---

# 4. Practical Python Questions

## Q1. Read a CSV and clean it with Pandas

```python
import pandas as pd

df = pd.read_csv("students.csv")

# Remove duplicate records
df = df.drop_duplicates(subset=["student_id"])

# Handle missing values
df["student_name"] = df["student_name"].fillna("Unknown")

# Standardise email
df["email"] = df["email"].str.lower().str.strip()

# Save clean data
df.to_csv("clean_students.csv", index=False)
```

## Q2. Process a large CSV file (chunking)

Don't load the whole file into memory – read it in chunks.

```python
import pandas as pd

first_chunk = True

for chunk in pd.read_csv("students.csv", chunksize=100_000):
    chunk = chunk.drop_duplicates(subset=["student_id"])
    chunk["email"] = chunk["email"].str.lower().str.strip()

    chunk.to_csv(
        "clean_students.csv",
        mode="w" if first_chunk else "a",   # create file once, then append
        header=first_chunk,                  # write header only once
        index=False,
    )
    first_chunk = False
```

**Explain it:** each chunk of 100,000 rows is cleaned and appended, so memory stays low. Limitation: `drop_duplicates` only works *within* a chunk – for duplicates across chunks, dedupe again at the end or use PySpark.

## Q3. Handle API pagination

```python
import requests

url = "https://api.example.com/students"
all_records = []
page = 1

while True:
    response = requests.get(url, params={"page": page}, timeout=30)
    response.raise_for_status()

    records = response.json().get("results", [])
    if not records:          # empty page = no more data
        break

    all_records.extend(records)
    page += 1

print(len(all_records))
```

**Explain it:** keep asking for the next page until a page comes back empty. Real APIs may use `next` URLs, offsets or continuation tokens instead of page numbers.

## Q4. Handle exceptions with logging

```python
import logging

logging.basicConfig(level=logging.INFO)

try:
    logging.info("Pipeline started")
    # extract()
    # transform()
    # load()
    logging.info("Pipeline completed")
except Exception:
    logging.exception("Pipeline failed")   # logs the full traceback
    raise                                  # re-raise so the scheduler marks the run as failed
```

---

# 5. AWS ETL Architecture

| AWS service           | Role in the pipeline                           |
| --------------------- | ---------------------------------------------- |
| Amazon S3             | Raw, staging and processed storage (data lake) |
| AWS Glue              | ETL processing with PySpark                    |
| Glue Data Catalog     | Table definitions / metadata                   |
| AWS DMS               | Database migration – full load + CDC           |
| AWS Lambda            | Small event-driven tasks                       |
| Amazon EventBridge    | Scheduling and event triggers                  |
| AWS Step Functions    | Orchestration of the steps                     |
| Amazon Redshift       | Data warehouse                                 |
| Amazon CloudWatch     | Logs, metrics, alarms                          |
| Amazon SNS            | Success / failure notifications                |
| AWS Secrets Manager   | Stores DB passwords and API keys securely      |

**Interviewer: How would you design an AWS ETL pipeline?**

**Answer:**

"S3 is the central data lake. AWS DMS brings database tables in with a full load and then CDC; APIs are pulled with Python or Lambda. AWS Glue with PySpark transforms the data, the Glue Data Catalog holds the table metadata, and Redshift stores the final analytical tables. Step Functions or Airflow runs the steps in order, EventBridge schedules them, CloudWatch monitors, SNS alerts on failure, and Secrets Manager keeps credentials out of the code."

```
 MySQL / SQL Server ──(DMS: full load + CDC)──┐
 REST APIs ──────────(Python / Lambda)────────┤
                                              ▼
                                   S3 raw  →  Glue (PySpark)  →  S3 processed  →  Redshift  →  Power BI
                                              │
                Step Functions / Airflow (orchestration) · EventBridge (schedule)
                CloudWatch (monitor) · SNS (alerts) · Secrets Manager (credentials)
```

---

# 6. Advanced Terms – Explained Simply

| Term                      | Simple meaning                                           | Example                                                         |
| ------------------------- | -------------------------------------------------------- | --------------------------------------------------------------- |
| Dead-letter queue (DLQ)   | A place for records that keep failing                     | A malformed payment JSON moved to `s3://…/dlq/` after 3 retries |
| Backfilling               | Re-running the pipeline for a past period                 | A bug fixed today → reprocess the last 30 days                  |
| Late-arriving data        | Data that shows up after its processing window            | Yesterday's offline sales uploaded today                        |
| Checkpoint                | Saved progress so a job can resume where it stopped       | Spark streaming saves offsets; restart continues from there     |
| Control table             | A table holding pipeline status and watermarks            | `pipeline_name, last_watermark, status, run_time`               |
| Data skew                 | Data unevenly spread – one partition is huge              | 80% of orders from one city → one Spark task runs for hours (fix: salting, broadcast join) |
| Predicate pushdown        | Filtering at the source / file level, before loading      | `WHERE year = 2026` applied while reading Parquet               |
| Partition pruning         | Skipping folders / partitions that don't match the filter | Reading only `date=2026-12-06/` instead of all dates            |
| Broadcast join            | Copying a small table to every worker to avoid a shuffle  | Joining 100 GB of orders to a 5 MB country table                |
| Schema drift              | Incoming data structure changes unexpectedly              | Source adds a column or renames `name` → `full_name`            |
| Replay                    | Re-processing events that were already received           | Re-reading the last 2 days of Kafka events after a bug fix      |
| Exactly-once processing   | Each event affects the result once – no loss, no doubles  | Achieved with idempotent writes + deduplication by event ID     |

---

# 7. Explaining Your Own Project

**Interviewer: "Tell me about an ETL pipeline you have worked on."**

Answer in this order – **requirement → extract → transform → store → optimise → secure → result**. Example (Fedfina Data Lake):

1. **Requirement** – Migrate data from on-premises SQL Server to AWS and build a central data lake for analytics.
2. **Extract** – AWS DMS moved data from the on-prem database into Amazon S3.
3. **Transform** – AWS Glue with PySpark for cleaning, transformation and validation.
4. **Store** – Amazon S3 as central storage, Amazon RDS where relational storage was needed.
5. **Optimise** – Right-sized Glue jobs, reducing workers from 10 to 2 for that workload, cutting infrastructure cost.
6. **Secure & monitor** – IAM-based access, MFA, CloudTrail and S3 access logging, plus pipeline monitoring.
7. **Result** – ETL processing time reduced by about 30%.

> Say only the parts you personally did, and be ready for "how exactly did you do that?" on every point.

---

# 8. Key Differences – Cheat Sheet

| Concepts                        | Main difference                                               |
| ------------------------------- | ------------------------------------------------------------- |
| ETL vs ELT                      | Transform before loading vs after loading                     |
| Full vs Incremental Load        | Whole dataset vs only changed rows                            |
| Batch vs Streaming              | Scheduled chunks vs continuous events                         |
| CDC vs Timestamp                | Read DB change log (catches deletes) vs filter on `updated_at` |
| Retry vs Replay                 | Re-try one failed operation vs re-process old events / data   |
| Checkpoint vs Watermark         | Where the job stopped vs up to which data was processed       |
| Deduplication vs Validation     | Remove repeated rows vs check rows are correct                |
| SCD 1 vs SCD 2                  | Overwrite vs keep history                                     |
| Orchestration vs Transformation | Coordinate the steps vs process the data                      |
| Data Lake vs Data Warehouse     | Raw data in any format vs clean data organised for analytics  |

---

# 9. Practice Questions – With Answers

Try answering out loud first, then open the answer.

**1. Design an ETL pipeline from scratch for CRM, LMS, website and payment data.**

<details><summary>Show answer</summary>

➕ Added. Ingest each source (APIs for CRM/LMS/payments, DB connection or DMS for the website) into **S3 raw**, one folder per source. Use **Glue + PySpark** to standardise, validate, deduplicate and match students to one central ID. Load into **Redshift** with **MERGE**. Run data quality checks and reconciliation. Orchestrate with **Step Functions / Airflow**, monitor with **CloudWatch**, alert with **SNS**. (Full answer: [Scenario 1](#scenario-1-design-an-etl-pipeline-for-crm-website-lms-and-payment-data).)

</details>

**2. You have 50 million rows in MySQL. How do you extract only new and updated rows every day?**

<details><summary>Show answer</summary>

➕ Added. Use **incremental loading**. Either a **watermark** on `updated_at` stored in a control table (`WHERE updated_at > last_watermark`), or **log-based CDC with AWS DMS**, which also catches deletes. Make sure `updated_at` is **indexed** so the query is fast. Load changes into staging → validate → dedupe → **MERGE** into the target → update the watermark only after success. Add a small lookback window for late updates.

</details>

**3. Your Glue job fails after processing 70% of the data. How do you recover without duplicates?**

<details><summary>Show answer</summary>

➕ Added. Check CloudWatch logs to find the cause and fix it. Because the **watermark wasn't updated** (it only moves after success), the rerun starts from the same point. The final load uses **MERGE on a unique key** (or writes to staging first, then one atomic swap / merge), so the 70% already processed is updated, not inserted again. Tag rows with a **batch ID** so a partial load can be identified and cleaned. Glue **job bookmarks** can also track what was already processed.

</details>

**4. The source has 100,000 rows but the target has only 98,000. How do you find the missing 2,000?**

<details><summary>Show answer</summary>

➕ Added. Do a **LEFT JOIN on the primary key** from source to target where the target key is NULL ([SQL Q7](#q7--added--find-exactly-which-rows-are-missing-in-the-target)). Then check *why* they're missing: rejected by validation (check the quarantine table), removed as duplicates, filtered by transformation logic, missed by the incremental window, or failed on load (constraint errors). Fix the cause, reprocess only those rows, and reconcile again – counts **and** amounts.

</details>

**5. Your PySpark ETL job takes 4 hours. How do you reduce time and AWS cost?**

<details><summary>Show answer</summary>

➕ Added. Look at the **Spark UI** to find the slow stage. Then: filter early and select only needed columns; store data as **partitioned Parquet** so Spark can prune; **broadcast** small lookup tables; fix **data skew**; avoid `collect()` and unnecessary caching; process only changed data (**incremental**) instead of everything. For cost, **right-size Glue workers** (more isn't always faster) and use auto scaling. Benchmark before and after. (See [Scenario 7](#scenario-7-a-pyspark-job-takes-3-hours-for-100-gb--how-do-you-speed-it-up).)

</details>
