# ETL & Data Pipelines – Software Developer (Supply Chain Analytics) Interview Q&A

Simple, interview-ready answers on building reliable ETL pipelines for supply chain data (vendor feeds, inventory, shipments, orders), with tested Python and SQL.

> Fundamentals that are already explained in the main notes are **linked, not repeated**:
> [Data_Engineering_ETL_Pipelines_Interview_QA.md](../Data_Engineering_ETL_Pipelines_Interview_QA.md),
> [Data_Management_Interview_QA.md](../Data_Management_Interview_QA.md) and
> [Data_Architecture_Modelling_Interview_QA.md](../Data_Architecture_Modelling_Interview_QA.md).
> Related files here: [02_SQL_Analytical_Databases_QA.md](02_SQL_Analytical_Databases_QA.md), [04_REST_API_Integration_QA.md](04_REST_API_Integration_QA.md) and [06_Production_Debugging_Monitoring_QA.md](06_Production_Debugging_Monitoring_QA.md).

## Table of Contents

1. [ETL Basics](#1-etl-basics)
2. [Core Concepts – Quick Answers](#2-core-concepts--quick-answers)
3. [Scenario-Based Questions](#3-scenario-based-questions)
4. [Quick Revision – Cheat Sheet](#4-quick-revision--cheat-sheet)

---

# 1. ETL Basics

## Q1. What is ETL? Give a real-world example.

**Answer:** ETL means **Extract, Transform, Load** – take data from source systems, make it clean and consistent, and load it into a target (warehouse, analytical DB) where reports and APIs can use it.

**Supply chain example – vendor inventory feeds → warehouse:**

```
Vendor A (SFTP CSV) ─┐
Vendor B (REST API)  ├─► Extract ─► Raw zone (S3, as received)
Vendor C (Excel)     ─┘                 │
                                        ▼
                    Transform: validate, clean, standardise SKU/date/units,
                    enrich (product category, warehouse region, currency)
                                        │
                                        ▼
                    Load: MERGE into inventory_snapshot (PostgreSQL / Redshift / ClickHouse)
                                        │
                                        ▼
                    Dashboards, stock-out alerts, reorder APIs
```

| Step | What happens in this example |
| ---- | ---------------------------- |
| Extract | Download the vendor files / call the vendor APIs, save a raw copy unchanged |
| Transform | Check columns and types, map vendor SKU → our SKU, convert units (cases → pieces), dates to ISO, add category and region |
| Load | Upsert into `inventory_snapshot` by `(sku, warehouse_id, snapshot_date)` so reruns do not duplicate |

Full theory: [What is ETL?](../Data_Engineering_ETL_Pipelines_Interview_QA.md#q1-what-is-etl)

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, ETL means Extract, Transform and Load. We take data from source systems, make it clean and consistent, and load it into a target like a warehouse, so reports and APIs can use it.

A supply chain example is vendor inventory feeds. One vendor sends a CSV over SFTP, another exposes a REST API, and a third sends Excel. In the extract step I pull all of them and keep a raw copy as received in S3.

In the transform step I validate the columns and types, map the vendor SKU to our SKU, convert units like cases into pieces, standardise dates, and enrich the data with product category and warehouse region.

Finally, I load it with an upsert on SKU, warehouse and date, so a rerun never creates duplicates. The business then gets one trusted inventory view for dashboards and reorder decisions.

</details>

---

## Q2. What are the stages of a data pipeline?

**Answer:**

| # | Stage | What it does | Supply chain example |
| - | ----- | ------------ | -------------------- |
| 1 | **Ingest** | Pull or receive data, store raw copy | Vendor files land in `s3://raw/vendor_a/2026-12-16/` |
| 2 | **Validate** | Check schema, types, required fields, business rules | `on_hand_qty` must be an integer ≥ 0 |
| 3 | **Clean** | Fix format problems, trim, standardise, dedupe | `" wh-01 "` → `WH01`, remove repeated rows |
| 4 | **Transform** | Apply business logic, aggregations, joins | Daily stock per SKU per warehouse |
| 5 | **Enrich** | Add context from lookup / master data | Category, warehouse region, cost in INR |
| 6 | **Load** | Write to the target idempotently | `MERGE` into `inventory_snapshot` |
| 7 | **Reconcile** | Prove source and target match | Row counts and total quantity match the file |
| 8 | **Monitor** | Track runs, alert on failure, freshness and quality | Slack/email alert if the 6 am load fails or is late |

Invalid rows go to a **quarantine** table with a reason at the validate stage – they do not stop the whole run (see [Q18](#q18-10-million-records-arrive-and-5000-are-invalid--what-do-you-do)).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a production pipeline has more stages than just extract, transform and load.

First, I ingest the data and keep a raw copy, so I can always reprocess. Then I validate it, which means checking the schema, types, required fields and business rules, and I send bad rows to a quarantine table with a reason. After that I clean the data, for example trimming spaces and standardising codes, and then I apply the transformations and enrich it with master data such as product category and warehouse region.

Then I load it into the target in an idempotent way, usually with a merge or upsert. Finally, I reconcile the counts and totals with the source and monitor every run with alerts.

The last two steps are what make a pipeline trustworthy, not just working.

</details>

---

## Q3. What is data validation?

**Answer:** Data validation means **checking data against rules before we trust it** – so bad data is caught at the door, not in the CFO's report.

| Type of check | Example |
| ------------- | ------- |
| Schema | All expected columns exist, correct types |
| Completeness | `sku`, `warehouse_id` not null |
| Validity / range | `qty >= 0`, `unit_cost > 0`, date not in the future |
| Allowed values | `status IN ('CREATED','SHIPPED','DELIVERED')` |
| Uniqueness | One row per `(sku, warehouse_id, snapshot_date)` |
| Referential | `sku` exists in the product master |
| Volume | Today's row count within ±30% of the usual count |

Failed rows → quarantine table with a `reject_reason`; too many failures → fail the run and alert. More: [What is Data Validation?](../Data_Management_Interview_QA.md#10-what-is-data-validation)

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, data validation means checking data against rules before we trust it, so bad data is stopped at the start of the pipeline instead of reaching reports.

I usually check a few levels. First the schema, so all expected columns exist with the right types. Then completeness, like `sku` and `warehouse_id` not being null, and validity, like quantity never being negative. I also check allowed values, uniqueness of the business key, that the SKU exists in the product master, and that the row count looks normal compared with previous days.

Rows that fail go to a quarantine table with a clear reason, and if the failure rate crosses a threshold, I fail the run and send an alert. This keeps the data trustworthy without stopping everything for a few bad rows.

</details>

---

## Q4. What is data cleansing?

**Answer:** Data cleansing means **fixing or standardising data that is usable but messy**. Validation *finds* problems; cleansing *fixes* the ones that are safe to fix.

| Problem | Cleansing action |
| ------- | ---------------- |
| Extra spaces, mixed case | `" wh-01 "` → `WH01` |
| Different formats | Dates → ISO `YYYY-MM-DD`, units → pieces, currency codes upper case |
| Duplicates | Keep the latest row per business key (`ROW_NUMBER()`) |
| Inconsistent codes | `"Delivered"`, `"DLVD"`, `"delivered"` → `DELIVERED` via a mapping table |
| Missing optional values | Fill with a documented default or leave `NULL` – never invent quantities |

**Rule:** only fix what is clearly safe and documented. If you would have to *guess* (for example a quantity or a date), reject the row instead.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, data cleansing means fixing or standardising data that is usable but messy. Validation finds the problems, and cleansing fixes the ones that are safe to fix.

Typical examples are trimming spaces and upper-casing codes, converting dates to one ISO format, converting units like cases into pieces, mapping different status spellings to one standard value, and removing duplicates by keeping the latest row per business key.

My rule is to only fix what is clearly safe and documented. If I would have to guess a value, like a quantity or a date, I don't fix it. I reject the row with a reason instead, because a wrong number in an inventory report is worse than a missing one.

</details>

---

## Q5. What is data enrichment?

**Answer:** Data enrichment means **adding useful information that the source does not have**, usually by joining lookup or master data.

| Raw field | Lookup | Added field |
| --------- | ------ | ----------- |
| `sku` | Product master | `category`, `brand`, `unit_of_measure` |
| `warehouse_id` | Warehouse master | `region`, `city`, `capacity` |
| `cost` + `currency` + date | Daily FX rate table | `cost_inr` |
| `ship_date`, `delivered_date` | Calculation | `transit_days`, `is_late` |

```sql
SELECT s.*,
       p.category,
       w.region,
       s.unit_cost * fx.rate_to_inr AS unit_cost_inr
FROM stg_inventory s
LEFT JOIN dim_product   p  ON p.sku = s.sku
LEFT JOIN dim_warehouse w  ON w.warehouse_id = s.warehouse_id
LEFT JOIN fx_rates      fx ON fx.currency = s.currency AND fx.rate_date = s.snapshot_date;
```

**Points to mention:** use a **LEFT JOIN** so rows are not silently dropped, then **count rows where the lookup failed** (`category IS NULL`) and alert – that usually means the master data is out of date. Use the FX rate **for the transaction date**, not today's rate.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, data enrichment means adding useful information that the source does not have, usually by joining lookup or master data.

For example, a vendor inventory feed only has SKU, warehouse and quantity. I would join the product master to add the category and brand, join the warehouse master to add the region, and join a daily exchange-rate table to convert the cost into INR using the rate for the transaction date.

I always use a left join, so a missing lookup does not silently drop rows. Then I count the rows where the lookup failed, for example where the category is null, and raise an alert, because that usually means a new SKU was added and the master data is not updated yet.

</details>

---

## Q6. What is schema validation? How do you do it?

**Answer:** Schema validation means **checking the structure of the data before processing it**: expected columns exist, types are correct, required fields are present. If the file-level schema is wrong, reject the whole file early; if only some rows are wrong, quarantine those rows.

**Tools:** Pydantic (Python objects / API payloads), pandera (pandas DataFrames), JSON Schema (JSON contracts), an explicit `StructType` in PySpark.

```python
from datetime import date
from pydantic import BaseModel, Field, ValidationError

class InventoryRow(BaseModel):
    sku: str = Field(min_length=1)
    warehouse_id: str
    on_hand_qty: int = Field(ge=0)
    snapshot_date: date

REQUIRED_COLUMNS = set(InventoryRow.model_fields)

def validate_file(header: list[str], rows: list[dict]):
    missing = REQUIRED_COLUMNS - set(header)
    if missing:                                   # file-level problem: reject the file
        raise ValueError(f"File rejected, missing columns: {sorted(missing)}")
    valid, rejected = [], []
    for i, row in enumerate(rows):                # row-level problem: quarantine the row
        try:
            valid.append(InventoryRow(**row))
        except ValidationError as e:
            rejected.append({"row": i, "errors": [err["msg"] for err in e.errors()]})
    return valid, rejected

header = ["sku", "warehouse_id", "on_hand_qty", "snapshot_date"]
rows = [
    {"sku": "A100", "warehouse_id": "WH1", "on_hand_qty": "25", "snapshot_date": "2026-12-01"},
    {"sku": "A101", "warehouse_id": "WH1", "on_hand_qty": -5, "snapshot_date": "2026-12-01"},
    {"sku": "A102", "warehouse_id": "WH2", "on_hand_qty": "ten", "snapshot_date": "2026-12-01"},
]
valid, rejected = validate_file(header, rows)
print(len(valid), "valid")          # 1 valid  ("25" is safely converted to 25)
for r in rejected:
    print(r)
# {'row': 1, 'errors': ['Input should be greater than or equal to 0']}
# {'row': 2, 'errors': ['Input should be a valid integer, unable to parse string as an integer']}

try:
    validate_file(["sku", "qty"], rows)
except ValueError as e:
    print(e)    # File rejected, missing columns: ['on_hand_qty', 'snapshot_date', 'warehouse_id']
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, schema validation means checking the structure of the data before processing it, so the expected columns exist, the types are correct and required fields are present.

I do it at two levels. At file level, if required columns are missing, the whole file is wrong, so I reject it early and alert. At row level, if a few rows have a bad type or value, I quarantine only those rows with the error message and continue with the rest.

In Python I define the expected schema once, usually as a Pydantic model, and use it for every row. For pandas I can use pandera, and in PySpark I always pass an explicit schema instead of `inferSchema`. Doing this at the start means a bad file fails in seconds with a clear message, instead of failing deep inside the transform.

</details>

---

# 2. Core Concepts – Quick Answers

These are explained in full in the main notes – revise the one-liner, open the link if you need more.

| # | Question | Quick answer | Full answer |
| - | -------- | ------------ | ----------- |
| Q7 | ETL vs ELT | ETL transforms before loading (Python/PySpark); ELT loads raw first and transforms inside the warehouse with SQL (Redshift, BigQuery, ClickHouse). Modern analytics is mostly ELT. | [ETL vs ELT](../Data_Engineering_ETL_Pipelines_Interview_QA.md#q2-what-is-elt-and-how-is-it-different-from-etl) |
| Q8 | Schema evolution | Handling structure changes over time without breaking jobs – new columns nullable, never drop/rename suddenly, version the schema, test downstream. | [Schema evolution](../Data_Architecture_Modelling_Interview_QA.md#q14-what-is-schema-evolution) |
| Q9 | Incremental loading | Load only new/changed rows since the last successful run, using a watermark (`updated_at`) or CDC. | [Incremental loading](../Data_Management_Interview_QA.md#9-what-is-incremental-loading) |
| Q10 | Full loading | Reload the whole dataset every run (truncate + load or swap). Simple and self-healing; fine for small master tables, too slow for big ones. | [Full vs incremental](../Data_Engineering_ETL_Pipelines_Interview_QA.md#q5-full-load-vs-incremental-load) |
| Q11 | CDC | Capture inserts, updates and deletes from the database log (AWS DMS, Debezium) instead of querying tables – catches deletes and puts no load on the source. | [CDC](../Data_Engineering_ETL_Pipelines_Interview_QA.md#q7-what-is-cdc-change-data-capture) |
| Q12 | Data reconciliation | Compare source and target for the same batch: row counts, sums (qty, amount), rejected rows, duplicate keys. | [Reconciliation](../Data_Management_Interview_QA.md#4-what-is-data-reconciliation) |
| Q13 | Data lineage | Where data came from, what transformed it and where it goes – used for impact analysis and debugging wrong numbers. | [Lineage](../Data_Management_Interview_QA.md#3-what-is-data-lineage) |
| Q14 | Idempotency | Running the same load twice gives the same result – achieved with MERGE/upsert on a business key or delete-and-insert of a partition. | [Idempotency](../Data_Engineering_ETL_Pipelines_Interview_QA.md#q10-idempotency-in-etl) |
| Q15 | Batch vs streaming | Batch processes data on a schedule (hourly/daily); streaming processes each event within seconds (Kinesis, Kafka). Use streaming only when the business needs it in seconds. | [Batch vs stream](../Data_Engineering_ETL_Pipelines_Interview_QA.md#q4-batch-vs-stream-processing) |

**Which load type when?**

| Situation | Choose |
| --------- | ------ |
| Small master table (warehouses, 500 rows) | Full load |
| Large table with reliable `updated_at` | Incremental with watermark |
| Need deletes too / cannot add load to source DB | CDC (DMS / Debezium) |
| Vendor sends a complete daily snapshot file | Replace that day's partition (delete + insert) |

---

# 3. Scenario-Based Questions

## Q16. Five external systems feed one centralised pipeline – how do you design it?

**Example:** ERP (purchase orders), WMS (stock), TMS (shipments), two vendor APIs (inventory feeds).

**Answer:**

```
ERP (DB)  ─► DMS / CDC ─────────┐
WMS (DB)  ─► DMS / CDC ─────────┤
TMS (SFTP files) ─► Lambda ─────┼─► S3 raw (per source / per date) ─► Validate + quarantine
Vendor API 1 ─► Python extractor ┤                                         │
Vendor API 2 ─► Python extractor ┘                                         ▼
                                       Standardise to ONE common model (staging)
                                                                           │
                                                                           ▼
                                  MERGE into warehouse (facts + dims) ─► APIs / dashboards
                Orchestrator (Airflow / Step Functions) + run log + alerts around everything
```

| Design point | What I do |
| ------------ | --------- |
| One connector per source, one shared framework | Each source has its own extractor, but validation, logging, retries and loading are shared code ([Q25](#q25-how-do-you-build-a-reusable-etl-framework-in-python)) |
| Config, not code, per source | Source name, format, schedule, date format, key columns, mapping in a YAML/JSON config |
| Raw zone first | Keep every file/response as received – lets us reprocess and debug |
| Common data model | Map every source to the same staging schema (`sku`, `warehouse_id`, `qty`, `event_ts` in UTC) plus `source_system` and `batch_id` |
| Master data mapping | Vendor SKU → internal SKU through a mapping table |
| Independent failure | One vendor failing must not stop the other four |
| Idempotent loads | MERGE on business key + `source_system` |
| Observability | Run log per source: status, rows in/out/rejected, freshness; alert on failure or late data |

More background: [Design an ETL pipeline for multiple sources](../Data_Engineering_ETL_Pipelines_Interview_QA.md#scenario-1-design-an-etl-pipeline-for-crm-website-lms-and-payment-data) and [Integrating data from multiple sources](../Data_Management_Interview_QA.md#2-how-do-you-integrate-data-from-multiple-sources).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the key is to treat each source separately at the edge, but process them with one shared framework.

First, I would build one connector per source. For databases like the ERP and WMS I would use CDC with DMS, for SFTP files a Lambda trigger, and for vendor APIs a Python extractor with pagination and retries. Every source lands its raw data in S3, partitioned by source and date, so I can always reprocess.

Then I would validate each source against its own contract, quarantine bad rows, and map everything into one common staging model, with SKU, warehouse, quantity, a UTC timestamp, the source system and a batch ID. After that I would merge it into the warehouse on the business key.

Finally, I would orchestrate it with Airflow or Step Functions, so one failing vendor does not block the others, with alerts on every run. A sixth source is then mostly a config change.

</details>

---

## Q17. One source sends dates as DD-MM-YYYY and another as YYYY-MM-DD – how do you standardise them?

**Answer:**

1. **Never let the code guess.** Store an **explicit format per source** in config.
2. Parse with `pd.to_datetime(..., format=..., errors="coerce")` – strict, fast, and a wrong value becomes `NaT` instead of a wrong date.
3. **Avoid `dayfirst=True` / format guessing** – `05-03-2026` can silently become 3 May instead of 5 March.
4. Store dates in **ISO 8601** (`YYYY-MM-DD`) as a real `DATE` type; store timestamps in **UTC** (`TIMESTAMPTZ`) and convert to local time only in the UI.
5. Values that do not match the expected format → **quarantine with a reason**, and alert if the source suddenly changes format.

```python
import pandas as pd

# One explicit format per source – never guess
SOURCE_DATE_FORMATS = {
    "vendor_a": "%d-%m-%Y",   # 05-03-2026
    "vendor_b": "%Y-%m-%d",   # 2026-03-05
}

def standardise_dates(df: pd.DataFrame, source: str, col: str = "order_date"):
    fmt = SOURCE_DATE_FORMATS[source]                  # unknown source -> KeyError, fail fast
    parsed = pd.to_datetime(df[col], format=fmt, errors="coerce")
    bad = parsed.isna() & df[col].notna()              # value present but not parseable
    good = df[~bad].assign(**{col: parsed[~bad].dt.date})
    quarantine = df[bad].assign(reject_reason=f"{col} does not match {fmt}")
    return good, quarantine

a = pd.DataFrame({"order_id": [1, 2, 3], "order_date": ["05-03-2026", "31-12-2026", "2026-03-05"]})
b = pd.DataFrame({"order_id": [4, 5], "order_date": ["2026-03-05", "2026-02-30"]})

good_a, bad_a = standardise_dates(a, "vendor_a")
good_b, bad_b = standardise_dates(b, "vendor_b")
print(pd.concat([good_a, good_b]).to_string(index=False))
#  order_id order_date
#         1 2026-03-05
#         2 2026-12-31
#         4 2026-03-05
print(pd.concat([bad_a, bad_b]).to_string(index=False))
#  order_id order_date                      reject_reason
#         3 2026-03-05 order_date does not match %d-%m-%Y
#         5 2026-02-30 order_date does not match %Y-%m-%d

# Why guessing is dangerous:
print(pd.to_datetime("05-03-2026").date())   # 2026-05-03  -> read as 3 May, not 5 March!
```

**Timestamps with time zones:** `pd.to_datetime(df["ts"], format="%d-%m-%Y %H:%M").dt.tz_localize("Asia/Kolkata").dt.tz_convert("UTC")` – localise with the **source's** time zone, then convert to UTC.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the most important rule is never to let the code guess the date format, because a date like 05-03-2026 can be read as the 5th of March or the 3rd of May, and the pipeline will not fail, it will just be silently wrong.

First, I would store an explicit date format for each source in the config. Then I would parse each source with `pd.to_datetime` using that exact `format` and `errors="coerce"`, so anything that does not match becomes null instead of a wrong date. Those rows go to a quarantine table with a reason, and I raise an alert, because it often means the vendor changed their format.

Finally, I would store all dates in ISO format as a proper date type, and all timestamps in UTC, converting to local time only in the UI. This way every source ends up in one consistent format, and a format change is caught on day one.

</details>

---

## Q18. 10 million records arrive and 5,000 are invalid – what do you do?

**Answer:** 5,000 out of 10 million is **0.05%** – that is normal noise. **Do not fail the whole run.**

1. **Split** the data into valid and invalid rows, with a clear **reason** per invalid row.
2. **Load the valid rows**; write invalid rows to a **quarantine table** (with `batch_id`, `source`, `reject_reason`, raw values).
3. **Threshold:** if invalid rows exceed an agreed limit (for example **1%**), fail the run and alert – a big spike means the *file* is broken, not a few rows.
4. **Report and alert** the count of rejected rows, even when under the threshold, so the source owner can fix them.
5. **Reprocess** quarantined rows after the fix through the same idempotent load (MERGE), so nothing is duplicated.

```python
import pandas as pd

MAX_REJECT_RATE = 0.01          # fail the run if more than 1% of rows are invalid
VALID_WAREHOUSES = {"WH1", "WH2"}

RULES = {
    "missing_sku":       lambda d: d["sku"].isna(),
    "negative_qty":      lambda d: d["qty"] < 0,
    "unknown_warehouse": lambda d: ~d["warehouse_id"].isin(VALID_WAREHOUSES),
}

def split_valid_invalid(df: pd.DataFrame):
    reasons = pd.Series("", index=df.index)
    for name, rule in RULES.items():                      # vectorised – fast on millions of rows
        reasons = reasons.where(~rule(df), reasons + name + ";")
    is_bad = reasons != ""
    return df[~is_bad], df[is_bad].assign(reject_reason=reasons[is_bad])

def check_threshold(total: int, rejected: int):
    rate = rejected / total if total else 0
    if rate > MAX_REJECT_RATE:
        raise RuntimeError(f"Run failed: {rate:.2%} rejected > {MAX_REJECT_RATE:.0%} limit")
    return f"OK: {rejected} rejected ({rate:.2%}), sent to quarantine"

df = pd.DataFrame({
    "sku": ["A1", None, "A3", "A4"],
    "qty": [5, 2, -1, 7],
    "warehouse_id": ["WH1", "WH1", "WH9", "WH2"],
})
valid, invalid = split_valid_invalid(df)
print(len(valid), "valid")                       # 2 valid
print(invalid.to_string(index=False))
#  sku  qty warehouse_id                   reject_reason
# None    2          WH1                    missing_sku;
#   A3   -1          WH9 negative_qty;unknown_warehouse;

print(check_threshold(10_000_000, 5_000))        # OK: 5000 rejected (0.05%), sent to quarantine
try:
    check_threshold(10_000_000, 250_000)
except RuntimeError as e:
    print(e)                                     # Run failed: 2.50% rejected > 1% limit
```

For 10 million rows in PySpark the idea is the same: build a `reject_reason` column with `when(...)`, then `filter` into two DataFrames and write both. See also [Handling bad / corrupt records in PySpark](../PySpark_Interview_QA.md#q3-handling-bad--corrupt-records).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, 5,000 bad rows out of 10 million is only 0.05 percent, so failing the whole run would hurt the business more than it helps.

First, I would apply the validation rules in a vectorised way and split the data into valid and invalid rows, with a clear reject reason on every invalid row. Then I would load the valid rows and write the invalid ones to a quarantine table with the batch ID, the source and the raw values.

I would also set a threshold, for example 1 percent. If the invalid rate goes above it, I fail the run and alert, because then the whole file is probably broken. Even under the threshold, I report the rejected count to the source owner.

Finally, once the data is fixed, I reprocess the quarantined rows through the same idempotent merge, so nothing gets duplicated.

</details>

---

## Q19. The ETL job fails after processing 70% of the data – how do you restart without duplicates?

**Answer:** Design the job so a restart is **always safe**:

| Technique | How it helps |
| --------- | ------------ |
| **Process in chunks** (per file, partition, date or N rows) and **commit each chunk** | A failure only loses the current chunk |
| **Checkpoint table** – record each committed chunk *in the same transaction* as the data | Restart skips chunks already done |
| **Idempotent write** – MERGE / `INSERT ... ON CONFLICT DO UPDATE` on the business key | Even if a chunk is reprocessed, no duplicates |
| **Staging + atomic swap** – load everything into a staging table, then swap/merge in one transaction | Target is never half-loaded; users see all or nothing |
| **Watermark moves only at the end** | The next run does not skip the failed data |

```python
import duckdb   # same SQL works in PostgreSQL

con = duckdb.connect()
con.execute("CREATE TABLE stock (sku VARCHAR PRIMARY KEY, qty INT)")
con.execute("""CREATE TABLE etl_checkpoint (
                   run_date DATE, chunk_no INT, PRIMARY KEY (run_date, chunk_no))""")

source = [(f"SKU{i:03d}", i) for i in range(100)]               # 100 rows
chunks = [source[i:i + 10] for i in range(0, len(source), 10)]  # 10 chunks of 10

def run(run_date: str, fail_at: int | None = None):
    done = {r[0] for r in con.execute(
        "SELECT chunk_no FROM etl_checkpoint WHERE run_date = ?", [run_date]).fetchall()}
    for no, chunk in enumerate(chunks):
        if no in done:
            continue                                   # already committed – skip
        if no == fail_at:
            raise RuntimeError(f"crashed at chunk {no}")
        con.execute("BEGIN")
        con.executemany("""INSERT INTO stock VALUES (?, ?)
                           ON CONFLICT (sku) DO UPDATE SET qty = excluded.qty""", chunk)
        con.execute("INSERT INTO etl_checkpoint VALUES (?, ?)", [run_date, no])
        con.execute("COMMIT")                          # data + checkpoint commit together

try:
    run("2026-12-16", fail_at=7)                       # fails after 70%
except RuntimeError as e:
    print(e, "| rows loaded:", con.execute("SELECT COUNT(*) FROM stock").fetchone()[0])
    # crashed at chunk 7 | rows loaded: 70

run("2026-12-16")                                      # restart: chunks 0–6 are skipped
print("rows after restart:", con.execute("SELECT COUNT(*) FROM stock").fetchone()[0])
# rows after restart: 100   (no duplicates)
```

In AWS Glue, **job bookmarks** give a similar "remember what was processed" behaviour for S3 files ([Glue job bookmarks](../PySpark_Interview_QA.md#q3-glue-job-bookmarks)). The general recovery steps are in [The ETL pipeline fails halfway](../Data_Engineering_ETL_Pipelines_Interview_QA.md#scenario-3-the-etl-pipeline-fails-halfway--what-do-you-do).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the answer is to design the job so that a restart is always safe, instead of cleaning up by hand after a failure.

First, I process the data in chunks, for example per file, per date partition or per fixed number of rows, and I commit each chunk separately. In the same transaction as the data, I write the chunk number into a checkpoint table. So when the job fails at 70 percent, the restart reads the checkpoint table and skips the chunks that are already done.

Second, the write itself is idempotent. I use a merge or `INSERT ... ON CONFLICT DO UPDATE` on the business key, so a chunk processed twice does not create duplicates. Where users must never see half the data, I load into staging and swap or merge in one transaction.

Finally, the watermark only moves after the whole run succeeds, so no data is skipped.

</details>

---

## Q20. The source adds a new column – what happens and what do you do?

**Answer (short):** A well-built pipeline **should not break** – it selects columns explicitly, so an extra column is ignored and logged.

1. **Detect** – compare incoming columns with the expected schema; log/alert "new column `X` found" (do not fail for an *added* column; *do* fail for a *missing or renamed* required one).
2. **Assess** – is it needed by the business? What type, nullable?
3. **Add it** as a **nullable** column in staging and target (`ALTER TABLE ... ADD COLUMN`), update mapping and tests, backfill if history is needed.
4. **Release** with a version bump of the schema/contract and tell downstream users.

Full answers: [Schema evolution](../Data_Architecture_Modelling_Interview_QA.md#q14-what-is-schema-evolution) and [A source system changes its schema](../Data_Architecture_Modelling_Interview_QA.md#scenario-7-a-source-system-changes-its-schema).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a well-built pipeline should not break when a new column appears, because it selects the columns it needs explicitly instead of using everything blindly.

First, my schema check compares incoming columns with the expected ones. A new column only creates a warning and an alert, but a missing or renamed required column fails the load, because that really breaks things.

Then I check with the business whether the new column is needed. If yes, I add it as a nullable column in staging and the target, update the mapping and tests, and backfill history if required. Finally, I release it as a new schema version and inform the downstream users, so reports and APIs are not surprised.

</details>

---

## Q21. The source sends duplicate records every day – how do you handle it?

**Answer (short):**

1. **Deduplicate inside the batch** – keep the latest row per business key with `ROW_NUMBER() OVER (PARTITION BY shipment_id ORDER BY updated_at DESC) = 1`.
2. **Idempotent load** – MERGE / upsert on the business key, so rows already in the target are updated, not inserted again.
3. **Unique constraint** on the business key in the target as a safety net.
4. **Monitor** a duplicate count per run and **tell the source owner** – the real fix may be on their side.

Full answer: [A source system sends duplicate records every day](../Data_Management_Interview_QA.md#scenario-6-a-source-system-sends-duplicate-records-every-day).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the solution is to make the load idempotent, so the same record can arrive many times but is stored only once.

First, I deduplicate inside the batch, keeping the latest row per business key with `ROW_NUMBER()` ordered by the updated timestamp. Then I load with a merge or upsert on that key, so a record that already exists is updated instead of inserted again. I also put a unique constraint on the key in the target table as a safety net.

Finally, I track the number of duplicates per run and share it with the source owner, because the real fix may be in their system. That way the target stays clean however many times the source repeats data.

</details>

---

## Q22. How do you implement incremental loading using timestamps?

**Answer:**

1. Keep a **watermark table**: `table_name → last_value` (the max `updated_at` already loaded).
2. Read rows where `updated_at > watermark – lookback` and `updated_at <= run_start`.
   - The **lookback / overlap window** (for example 2 hours) catches **late-arriving** rows and rows committed late by long transactions.
   - The upper bound (`run_start`) gives a fixed, repeatable window.
3. **Upsert** into the target – re-reading overlap rows is harmless because the load is idempotent.
4. **Move the watermark only after the load commits** (same transaction if possible).
5. Use `>` vs `>=` carefully – with a lookback and upsert, duplicates on the boundary do not matter.

```python
import duckdb
from datetime import datetime, timedelta

LOOKBACK = timedelta(hours=2)

def incremental_load(con, run_started_at: datetime):
    wm = con.execute(
        "SELECT last_value FROM etl_watermark WHERE table_name = 'shipments'").fetchone()[0]
    rows = con.execute("""
        SELECT shipment_id, status, updated_at
        FROM src_shipments
        WHERE updated_at >  ?          -- watermark minus lookback (late data)
          AND updated_at <= ?          -- fixed upper bound for this run
        """, [wm - LOOKBACK, run_started_at]).fetchall()

    con.execute("BEGIN")
    con.executemany("""
        INSERT INTO tgt_shipments VALUES (?, ?, ?)
        ON CONFLICT (shipment_id) DO UPDATE
        SET status = excluded.status, updated_at = excluded.updated_at
        WHERE excluded.updated_at >= tgt_shipments.updated_at   -- never overwrite newer data
        """, rows)
    new_wm = max([wm] + [r[2] for r in rows])
    con.execute("UPDATE etl_watermark SET last_value = ? WHERE table_name = 'shipments'", [new_wm])
    con.execute("COMMIT")                       # data and watermark move together
    return len(rows), new_wm

# --- tiny test ---
con = duckdb.connect()
con.execute("CREATE TABLE src_shipments (shipment_id INT, status VARCHAR, updated_at TIMESTAMP)")
con.execute("CREATE TABLE tgt_shipments (shipment_id INT PRIMARY KEY, status VARCHAR, updated_at TIMESTAMP)")
con.execute("CREATE TABLE etl_watermark (table_name VARCHAR, last_value TIMESTAMP)")
con.execute("INSERT INTO etl_watermark VALUES ('shipments', '2026-12-16 00:00:00')")
con.execute("""INSERT INTO src_shipments VALUES
    (1, 'CREATED', '2026-12-16 08:00:00'),
    (2, 'SHIPPED', '2026-12-16 09:30:00')""")

print(incremental_load(con, datetime(2026, 12, 16, 10, 0)))
# (2, datetime.datetime(2026, 12, 16, 9, 30))

# A late row arrives with an older timestamp (09:00 < watermark 09:30), plus an update
con.execute("""INSERT INTO src_shipments VALUES
    (3, 'CREATED',   '2026-12-16 09:00:00'),
    (1, 'DELIVERED', '2026-12-16 10:45:00')""")
print(incremental_load(con, datetime(2026, 12, 16, 11, 0)))
# (4, datetime.datetime(2026, 12, 16, 10, 45))  -> overlap rows re-read, late row 3 caught
print(con.execute("SELECT * FROM tgt_shipments ORDER BY shipment_id").fetchall())
# 3 rows: shipment 1 is DELIVERED, 2 SHIPPED, 3 CREATED – no duplicates
```

More: [What is a watermark?](../Data_Engineering_ETL_Pipelines_Interview_QA.md#q6-what-is-a-watermark) and [Incremental load with a watermark in PySpark](../PySpark_Interview_QA.md#scenario-2-incremental-load-with-a-watermark).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, incremental loading with timestamps means each run only reads rows whose `updated_at` is newer than what we already loaded, and we remember that point in a watermark table.

First, the job reads the last watermark. Then it selects rows where `updated_at` is greater than the watermark minus a small lookback window, for example two hours, and less than or equal to the run start time. The lookback catches late-arriving rows, and the upper bound keeps the window fixed if the job is rerun.

Then I upsert those rows into the target on the business key, so the overlap rows that are read again do not create duplicates. Finally, I move the watermark to the maximum timestamp loaded, in the same transaction as the data, and only after the load succeeds. If the run fails, the watermark stays where it was, so nothing is skipped.

</details>

---

## Q23. How do you build a pipeline that runs every hour?

**Answer:**

| Concern | What I do |
| ------- | --------- |
| **Scheduler** | Simple: cron (`5 * * * *`) on a server; AWS: **EventBridge** rule `cron(5 * * * ? *)` → Lambda / Glue / Step Functions; many dependent jobs: **Airflow** DAG with `schedule="@hourly"` |
| **Fixed window per run** | Each run processes one clock hour, e.g. the 10:05 run handles `[09:00, 10:00)` – based on the *scheduled* time, not `now()`, so reruns and backfills give the same result |
| **Idempotent** | Delete-and-insert that hour's partition, or MERGE on the key |
| **No overlapping runs** | Airflow `max_active_runs=1`, Glue max concurrency = 1, or a lock (PostgreSQL `pg_try_advisory_lock`, a DynamoDB lock row) – if the previous run is still going, skip or wait |
| **Late data** | Small lookback, or let the next run re-read the previous hour |
| **SLA alerts** | Alert if the run fails, takes longer than ~45 min, or data freshness is older than ~2 hours |
| **Catch-up** | If runs were missed, run the missed hours one by one (Airflow `catchup`, or a backfill loop) |

```python
from datetime import datetime, timedelta

def hour_window(scheduled_at: datetime):
    """The 10:05 run processes the previous full hour [09:00, 10:00)."""
    end = scheduled_at.replace(minute=0, second=0, microsecond=0)
    return end - timedelta(hours=1), end

print(hour_window(datetime(2026, 12, 16, 10, 5)))
# (datetime.datetime(2026, 12, 16, 9, 0), datetime.datetime(2026, 12, 16, 10, 0))
print(hour_window(datetime(2026, 12, 16, 0, 7)))     # crosses midnight correctly
# (datetime.datetime(2026, 12, 15, 23, 0), datetime.datetime(2026, 12, 16, 0, 0))
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, running a pipeline every hour is easy, but running it safely every hour needs a few design choices.

First, the scheduler. For a single job on AWS I would use an EventBridge rule triggering a Lambda, Glue job or Step Function. If there are many dependent jobs, I would use Airflow with an hourly schedule.

Second, each run processes a fixed window based on its scheduled time, for example the 10:05 run processes 9 to 10 o'clock. The load is idempotent, so a rerun of that hour gives the same result.

Third, I make sure runs never overlap, using `max_active_runs` set to one in Airflow, Glue concurrency of one, or a database lock. Finally, I add SLA alerts for failures, long runs and stale data, so a missed hour is noticed by us before the business notices it.

</details>

---

## Q24. How do you monitor pipeline execution and failure rates?

**Answer:** Every run writes **one row to a run-log table** (and the same numbers as metrics to CloudWatch). Dashboards and alerts are built on top.

| Metric | Why |
| ------ | --- |
| Run status (success / failed) and error message | Failure rate, quick triage |
| Start, end, **duration** | Spot slow-downs before they break SLAs |
| **Rows in / loaded / rejected** | Spot silent data loss and quality drops |
| **Freshness** (time since last successful load) | The business cares about late data most |
| Retries per run | Unstable source or network |

```sql
CREATE TABLE etl_run_log (
    run_id        VARCHAR,
    pipeline      VARCHAR,
    started_at    TIMESTAMP,
    finished_at   TIMESTAMP,
    status        VARCHAR,        -- SUCCESS / FAILED
    rows_in       BIGINT,
    rows_loaded   BIGINT,
    rows_rejected BIGINT,
    error_message VARCHAR
);

-- Failure rate, average duration and reject rate per pipeline, last 7 days
SELECT pipeline,
       COUNT(*)                                                        AS runs,
       SUM(CASE WHEN status = 'FAILED' THEN 1 ELSE 0 END)              AS failed_runs,
       ROUND(100.0 * SUM(CASE WHEN status = 'FAILED' THEN 1 ELSE 0 END) / COUNT(*), 1)
                                                                       AS failure_rate_pct,
       ROUND(AVG(EXTRACT(EPOCH FROM finished_at - started_at)) / 60, 1) AS avg_minutes,
       ROUND(100.0 * SUM(rows_rejected) / NULLIF(SUM(rows_in), 0), 2)  AS reject_rate_pct,
       MAX(CASE WHEN status = 'SUCCESS' THEN finished_at END)          AS last_success_at
FROM etl_run_log
WHERE started_at >= CURRENT_DATE - INTERVAL '7 days'
GROUP BY pipeline
ORDER BY failure_rate_pct DESC;
```

**Alerts:** run failed; no successful run in X hours (freshness); duration > 2× normal; reject rate above threshold; rows loaded = 0. Send through CloudWatch Alarms → SNS → email / Slack. More: [How do you monitor an ETL pipeline?](../Data_Engineering_ETL_Pipelines_Interview_QA.md#q13-how-do-you-monitor-an-etl-pipeline) and [06_Production_Debugging_Monitoring_QA.md](06_Production_Debugging_Monitoring_QA.md).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, monitoring starts with every run recording what it did, otherwise we only find problems when a user complains.

First, each run writes one row into a run-log table with the pipeline name, start and end time, status, error message, and the number of rows read, loaded and rejected. I also push the same numbers as CloudWatch metrics.

From that I can build a simple dashboard showing the failure rate, average duration, reject rate and the last successful load per pipeline. Then I set alerts for a failed run, no successful run within the expected time, a run taking twice as long as normal, a high reject rate, or zero rows loaded. The alerts go through CloudWatch alarms and SNS to email or Slack.

This way we catch both loud failures and silent ones, like a job that succeeds but loads nothing.

</details>

---

## Q25. How do you build a reusable ETL framework in Python?

**Answer:** Write the **common parts once** (logging, retries, validation, run log, loading) and make each new pipeline **mostly configuration**.

| Part | Design |
| ---- | ------ |
| Interfaces | `Extractor`, `Loader` abstract base classes – one small class per source/target type (CSV, API, DB, S3) |
| Transforms & validators | Small pure functions `df -> df` registered by name, unit-tested on their own |
| Config | YAML/JSON per pipeline: source, transforms, validations, target, key columns, schedule |
| Shared services | Logging with `run_id`, retry decorator, run-log writer, quarantine writer, alerts |
| Runner | One `Pipeline.run()` that always does extract → transform → validate → load → record metrics |

```python
import io
import logging
from abc import ABC, abstractmethod
import pandas as pd

logging.basicConfig(level=logging.INFO, format="%(levelname)s %(name)s %(message)s")

# ---------- interfaces ----------
class Extractor(ABC):
    @abstractmethod
    def extract(self) -> pd.DataFrame: ...

class Loader(ABC):
    @abstractmethod
    def load(self, df: pd.DataFrame) -> int: ...

# ---------- reusable building blocks ----------
class CsvExtractor(Extractor):
    def __init__(self, path_or_buffer):
        self.src = path_or_buffer
    def extract(self):
        return pd.read_csv(self.src)

class MemoryLoader(Loader):                       # in real life: PostgresUpsertLoader, S3ParquetLoader
    def __init__(self):
        self.rows = []
    def load(self, df):
        self.rows.extend(df.to_dict("records"))
        return len(df)

TRANSFORMS = {
    "upper_sku": lambda df: df.assign(sku=df["sku"].str.strip().str.upper()),
    "add_load_date": lambda df: df.assign(load_date=pd.Timestamp("2026-12-16").date()),
}
VALIDATIONS = {                                    # each returns a mask of BAD rows
    "qty_not_negative": lambda df: df["qty"] < 0,
}

# ---------- the runner: same steps for every pipeline ----------
class Pipeline:
    def __init__(self, name, extractor, loader, transforms=(), validations=()):
        self.name, self.extractor, self.loader = name, extractor, loader
        self.transforms = [TRANSFORMS[t] for t in transforms]
        self.validations = {v: VALIDATIONS[v] for v in validations}
        self.log = logging.getLogger(name)

    def run(self) -> dict:
        df = self.extractor.extract()
        for t in self.transforms:
            df = t(df)
        bad = pd.Series(False, index=df.index)
        for rule_name, rule in self.validations.items():
            bad |= rule(df)
        loaded = self.loader.load(df[~bad])
        stats = {"rows_in": len(df), "loaded": loaded, "rejected": int(bad.sum())}
        self.log.info("run finished %s", stats)   # + write to run-log table, quarantine bad rows
        return stats

# ---------- a new pipeline = config ----------
config = {"name": "vendor_a_inventory", "transforms": ["upper_sku", "add_load_date"],
          "validations": ["qty_not_negative"]}
csv = io.StringIO("sku,qty\n a1 ,10\nb2,-3\nc3,7\n")
loader = MemoryLoader()
pipeline = Pipeline(config["name"], CsvExtractor(csv), loader,
                    config["transforms"], config["validations"])
print(pipeline.run())        # {'rows_in': 3, 'loaded': 2, 'rejected': 1}
print(loader.rows[0])        # {'sku': 'A1', 'qty': 10, 'load_date': datetime.date(2026, 12, 16)}
```

Python OOP background (ABC, classes): [01_Python_Developer_QA.md](01_Python_Developer_QA.md). Testing the transforms with pytest: [07_CICD_Git_Testing_QA.md](07_CICD_Git_Testing_QA.md).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a reusable ETL framework means writing the common parts once and making each new pipeline mostly configuration.

First, I define simple interfaces, an `Extractor` and a `Loader` abstract base class, with one small class per source or target type, like CSV, REST API, PostgreSQL or S3. Transforms and validations are small pure functions that take a DataFrame and return a DataFrame, registered by name, so they can be unit-tested on their own.

Then one `Pipeline` runner always does the same steps: extract, transform, validate, quarantine bad rows, load, and record metrics in the run log. Logging with a run ID, retries and alerts are shared, so every pipeline gets them for free.

Finally, each pipeline is described in a YAML or JSON config with the source, transforms, rules and target. Adding a new vendor then means a new config and maybe one small extractor class, not a new script.

</details>

---

## Q26. How do you handle missing values, nulls and wrong data types?

**Answer:** Decide **per column**, write the rule down, and never hide a problem.

| Case | Action |
| ---- | ------ |
| Required key missing (`sku`, `warehouse_id`) | **Reject** row → quarantine |
| Optional descriptive field missing (`brand`) | Keep `NULL` or a documented default like `'UNKNOWN'` |
| Numeric measure missing (`qty`) | Keep `NULL` – **never fill with 0** (0 stock means "stock-out", which triggers wrong actions) |
| Wrong type (`qty = "abc"`) | Convert with coercion; if conversion fails → reject with reason |
| Empty strings / `"N/A"` / `"null"` text | Convert to real `NULL` first |
| Integer column with nulls in pandas | Use nullable `Int64`, not `float` |

```python
import pandas as pd

df = pd.DataFrame({
    "sku":   ["A1", "A2", None, "A4", "A5"],
    "qty":   ["10", "abc", "5", None, "N/A"],
    "brand": ["Acme", "", "Zen", None, "Acme"],
})

# 1. text placeholders -> real nulls
df = df.replace({"": None, "N/A": None, "null": None})

# 2. convert types; remember which values failed conversion
qty = pd.to_numeric(df["qty"], errors="coerce")
bad_type = qty.isna() & df["qty"].notna()            # value present but not a number

# 3. apply the rules per column
reason = pd.Series(None, index=df.index, dtype="object")
reason[df["sku"].isna()] = "missing sku"
reason[bad_type] = "qty is not a number"

clean = df[reason.isna()].assign(
    qty=qty[reason.isna()].astype("Int64"),          # nullable int: NULL stays NULL, not 0
    brand=df["brand"].fillna("UNKNOWN"),
)
rejected = df[reason.notna()].assign(reject_reason=reason[reason.notna()])

print(clean.to_string(index=False))
# sku  qty   brand
#  A1   10    Acme
#  A4 <NA> UNKNOWN
#  A5 <NA>    Acme
print(rejected.to_string(index=False))
#  sku qty brand       reject_reason
#   A2 abc  None qty is not a number
# None   5   Zen         missing sku
```

In PySpark the same ideas apply: explicit schema, `F.col("qty").cast("int")` (bad values become null), then compare with the original column to find failed casts.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the key is to decide the rule per column, write it down, and never hide a problem by guessing values.

First, I convert placeholder text like empty strings, "N/A" or "null" into real nulls. Then I convert types with coercion, for example `pd.to_numeric` with `errors="coerce"`, and I compare with the original value to find which rows failed conversion.

Then I apply the rules. If a required key like SKU is missing or a quantity is not a number, the row goes to quarantine with a reason. If an optional text field like brand is missing, I fill a documented default like "UNKNOWN". For measures like quantity, I keep null and never fill zero, because zero stock means a stock-out and could trigger wrong reorders. In pandas I use nullable integer types so nulls stay nulls.

This keeps the data honest and every decision traceable.

</details>

---

## Q27. How do you validate that source and destination data match?

**Answer (short):** **Reconciliation** for the same batch or business date:

| Check | Example |
| ----- | ------- |
| Row counts | Source rows = loaded rows + rejected rows |
| Totals | `SUM(qty)`, `SUM(amount)` match |
| Key-level diff | Keys in source but not in target (`LEFT JOIN ... IS NULL` or `EXCEPT`) |
| Duplicates | No duplicate business keys in the target |
| Sample check | A few random records compared field by field |

Automate it as the last pipeline step and **alert on mismatch**. Full answers: [How do you make sure source and target data match?](../Data_Engineering_ETL_Pipelines_Interview_QA.md#scenario-8-how-do-you-make-sure-source-and-target-data-match), [Find exactly which rows are missing in the target](../Data_Engineering_ETL_Pipelines_Interview_QA.md#q7--added--find-exactly-which-rows-are-missing-in-the-target) and [Source and target record counts are different](../Data_Management_Interview_QA.md#scenario-2-source-and-target-record-counts-are-different).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, this is called reconciliation, where we compare the source and the target for the same batch or business date.

First, I compare row counts, and the rule is that source rows must equal loaded rows plus rejected rows, so nothing disappears silently. Then I compare business totals, like total quantity or total amount. If they don't match, I do a key-level comparison, using a left join or `EXCEPT`, to find exactly which records are missing, and I check for duplicate keys in the target.

Finally, I automate these checks as the last step of the pipeline and raise an alert on any mismatch, so the data team finds the problem before the business does.

</details>

---

## Q28. How do you process historical data and new data together?

**Answer:** Run them as **two separate flows that share the same code**.

| Point | What I do |
| ----- | --------- |
| **Separate backfill job** | The hourly/daily incremental job keeps running untouched; the backfill runs as its own job |
| **Same code path** | Backfill calls the same `load_partition(start, end)` function with a different date range – no copy-pasted logic |
| **Chunks / partitions** | Process one day or one month at a time, oldest first, with a checkpoint per partition |
| **Idempotent** | MERGE or replace each partition, so the two jobs never create duplicates if they overlap |
| **Protect the source** | Throttle (limit parallel chunks, run off-peak, respect API rate limits) |
| **Order of updates** | Upsert only if `updated_at` is newer, so old history never overwrites fresher incremental data |
| **Reconcile** | Counts and totals per partition after each chunk |

```python
import pandas as pd

def load_partition(start, end):
    # The SAME function the daily incremental job uses – extract, validate, MERGE
    return f"loaded {start:%Y-%m-%d} -> {end:%Y-%m-%d}"

def backfill(first_month: str, last_month: str):
    for month_start in pd.date_range(first_month, last_month, freq="MS"):
        month_end = month_start + pd.offsets.MonthBegin(1)
        print(load_partition(month_start, month_end))   # + checkpoint + reconcile per month

backfill("2026-01-01", "2026-03-01")
# loaded 2026-01-01 -> 2026-02-01
# loaded 2026-02-01 -> 2026-03-01
# loaded 2026-03-01 -> 2026-04-01
```

Big history in Spark: read only the needed partitions (partition pruning) and write with `partitionBy`. History of changes (SCD): [Source records get updated – keep history](../Data_Engineering_ETL_Pipelines_Interview_QA.md#scenario-6-source-records-get-updated--how-do-you-keep-history).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the safest way is to run history and new data as two separate flows that share exactly the same code.

First, I keep the regular incremental job running as normal, so the business keeps getting fresh data. Then I run a separate backfill job that calls the same load function, just with older date ranges, so the transformation logic is identical and there is no copy-paste.

The backfill processes one day or one month at a time, with a checkpoint per partition, and the load is idempotent, so if the two jobs touch the same data there are no duplicates. I also make sure an older record never overwrites a newer one, by comparing `updated_at`. I throttle the backfill so it doesn't overload the source, and I reconcile counts per partition.

Finally, once the backfill is complete and reconciled, the history and the live data are in one consistent table.

</details>

---

# 4. Quick Revision – Cheat Sheet

| Topic | Remember this |
| ----- | ------------- |
| ETL | Extract → Transform → Load; vendor feeds → raw S3 → clean/enrich → MERGE into warehouse |
| Pipeline stages | Ingest, validate, clean, transform, enrich, load, reconcile, monitor |
| Validation vs cleansing | Validation finds problems; cleansing fixes only what is safe to fix |
| Enrichment | LEFT JOIN master/lookup data, alert on lookup misses, FX rate of the transaction date |
| Schema validation | File-level wrong → reject file; row-level wrong → quarantine row (Pydantic / pandera / StructType) |
| Five sources | One connector per source, shared framework, raw zone, common model, independent failure |
| Date formats | Explicit format per source, `format=` + `errors="coerce"`, ISO dates, UTC timestamps, quarantine bad |
| Invalid rows | Split valid/invalid with reasons, quarantine, threshold (e.g. 1%), reprocess after fix |
| Fail at 70% | Chunks + checkpoint in same transaction + upsert + staging/swap + watermark moves last |
| New column | Don't fail; detect, alert, add as nullable, version the contract |
| Duplicates daily | Dedupe in batch (`ROW_NUMBER`), MERGE on business key, unique constraint |
| Incremental | Watermark – lookback < `updated_at` <= run start; upsert; move watermark after commit |
| Hourly job | Scheduler (EventBridge/Airflow), fixed hour window, idempotent, no overlap, SLA alerts |
| Monitoring | Run-log row per run: status, duration, rows in/loaded/rejected, freshness → dashboard + alarms |
| Reusable framework | Extractor/Loader ABCs, registered transforms, config per pipeline, shared logging/retry |
| Nulls / wrong types | Placeholders → NULL, coerce types, reject bad keys, never fill quantities with 0, `Int64` |
| Source vs target | Counts (in = loaded + rejected), sums, key-level diff, duplicate check, alert |
| History + new | Separate backfill job, same code, partitions + checkpoint, idempotent, throttle, reconcile |
