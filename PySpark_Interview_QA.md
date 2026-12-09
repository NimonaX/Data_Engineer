# PySpark – Data Engineer Interview Q&A

Simple, interview-ready answers covering Spark architecture, DataFrames, joins, window functions, partitioning, performance tuning, streaming, Delta Lake, AWS Glue, and the coding questions interviewers ask most.

> Related: [Pandas_Interview_QA.md](Pandas_Interview_QA.md) (Pandas vs PySpark), [ETL file → PySpark job optimisation scenario](Data_Engineering_ETL_Pipelines_Interview_QA.md#scenario-7-a-pyspark-job-takes-3-hours-for-100-gb--how-do-you-speed-it-up).

## Table of Contents

1. [Spark Basics](#1-spark-basics)
2. [Spark Architecture](#2-spark-architecture)
3. [Lazy Evaluation, Transformations and Actions](#3-lazy-evaluation-transformations-and-actions)
4. [RDD vs DataFrame vs Dataset](#4-rdd-vs-dataframe-vs-dataset)
5. [Reading and Writing Data](#5-reading-and-writing-data)
6. [Common DataFrame Operations](#6-common-dataframe-operations)
7. [Aggregations](#7-aggregations)
8. [Joins](#8-joins)
9. [Window Functions](#9-window-functions)
10. [UDFs and Spark SQL](#10-udfs-and-spark-sql)
11. [Partitioning](#11-partitioning)
12. [Caching and Persistence](#12-caching-and-persistence)
13. [Performance Tuning](#13-performance-tuning)
14. [Memory Errors and Fault Tolerance](#14-memory-errors-and-fault-tolerance)
15. [Structured Streaming](#15-structured-streaming)
16. [Delta Lake](#16-delta-lake)
17. [AWS Glue with PySpark](#17-aws-glue-with-pyspark)
18. [Scenario-Based Questions](#18-scenario-based-questions)
19. [Coding Questions](#19-coding-questions)
20. [Quick Revision – Cheat Sheet](#20-quick-revision--cheat-sheet)
21. [Mock Test (Self-Check)](#21-mock-test-self-check)

Imports used in the examples:

```python
from pyspark.sql import SparkSession, Window
from pyspark.sql import functions as F
from pyspark.sql.types import StructType, StructField, IntegerType, StringType, DoubleType, DateType

spark = SparkSession.builder.appName("student_etl").getOrCreate()
```

---

# 1. Spark Basics

## Q1. What is Apache Spark?

Spark is an **open-source distributed processing engine** for big data. It splits data across many machines and processes the parts **in parallel**, mostly **in memory**.

**Used for:** batch ETL, SQL analytics, streaming, and machine learning on data too big for one machine.

---

## Q2. What is PySpark?

The **Python API for Spark**. You write Python; Spark runs the work on the cluster (the heavy lifting happens in the JVM, not in Python).

---

## Q3. Why is Spark faster than Hadoop MapReduce?

| Hadoop MapReduce                         | Spark                                         |
| ---------------------------------------- | --------------------------------------------- |
| Writes intermediate results to **disk** after every step | Keeps intermediate data **in memory** |
| Only map and reduce steps                | Rich API – SQL, joins, windows, streaming, ML |
| Each job planned separately              | Optimises the **whole DAG** of steps together |
| Batch only                               | Batch + streaming                             |

---

## Q4. Main components of Spark

| Component             | Used for                              |
| --------------------- | ------------------------------------- |
| Spark Core            | Task scheduling, memory, fault tolerance |
| Spark SQL / DataFrames| Structured data and SQL queries       |
| Structured Streaming  | Real-time / micro-batch processing    |
| MLlib                 | Machine learning                      |
| GraphX                | Graph processing (Scala only)         |

---

# 2. Spark Architecture

```
               ┌──────────────────────────┐
               │      Driver Program      │  SparkSession, builds the plan (DAG),
               │                          │  splits it into stages and tasks
               └────────────┬─────────────┘
                            │ asks for resources
               ┌────────────▼─────────────┐
               │     Cluster Manager      │  YARN / Kubernetes / Standalone
               └────────────┬─────────────┘
              ┌─────────────┼─────────────┐
        ┌─────▼─────┐ ┌─────▼─────┐ ┌─────▼─────┐
        │ Executor  │ │ Executor  │ │ Executor  │  run tasks on data partitions,
        │ task task │ │ task task │ │ task task │  cache data, send results back
        └───────────┘ └───────────┘ └───────────┘
```

## Q1. Driver vs Executor

| Driver                                          | Executor                                     |
| ----------------------------------------------- | -------------------------------------------- |
| One per application – the "brain"               | Many per application – the "workers"         |
| Runs your main program, creates `SparkSession`  | Runs the tasks on partitions of data         |
| Builds the DAG, schedules tasks                 | Stores cached data                           |
| Collects results of actions like `collect()`    | Sends results back to the driver             |

---

## Q2. What is the Cluster Manager?

It **allocates resources** (CPU, memory) for executors. Examples: **YARN** (EMR, Hadoop), **Kubernetes**, Spark **Standalone**. In AWS Glue and Databricks it's managed for you.

---

## Q3. SparkSession vs SparkContext

- **SparkSession** – the single entry point since Spark 2.0 (DataFrames, SQL, reading data).
- **SparkContext** – the older, lower-level entry point (RDDs). Still available as `spark.sparkContext`.

---

## Q4. Job vs Stage vs Task

| Term      | What it is                                                                 |
| --------- | -------------------------------------------------------------------------- |
| **Job**   | Created by each **action** (`count`, `write`, `collect`)                   |
| **Stage** | A part of the job; a new stage starts at every **shuffle** (wide transformation) |
| **Task**  | The smallest unit – **one task per partition** in a stage, runs on one core |

**Example:** `df.filter(...).groupBy("city").count().show()`
→ 1 job → 2 stages (before and after the `groupBy` shuffle) → in each stage, one task per partition.

---

## Q5. What is a DAG?

A **Directed Acyclic Graph** – the plan of all the steps Spark needs to produce the result. Spark builds it from your transformations, optimises it, and splits it into stages at shuffle boundaries. You can see it in the **Spark UI**.

---

# 3. Lazy Evaluation, Transformations and Actions

## Q1. What is lazy evaluation?

Transformations **don't run immediately** – Spark only records them in a plan. Work starts only when an **action** is called.

**Why:** Spark sees the full plan first and can optimise it – combine steps, push filters down, skip unneeded columns.

```python
df2 = df.filter(F.col("city") == "Pune")      # nothing runs yet
df3 = df2.select("name", "amount")            # nothing runs yet
df3.show()                                    # action – now everything runs
```

---

## Q2. Transformations vs Actions

| Transformations (lazy, return a new DataFrame) | Actions (trigger execution, return a result) |
| ---------------------------------------------- | -------------------------------------------- |
| `select`, `filter` / `where`, `withColumn`     | `show()`, `count()`, `collect()`             |
| `groupBy().agg()`, `join`, `union`             | `take(n)`, `first()`, `head()`               |
| `orderBy`, `distinct`, `dropDuplicates`        | `write...save()`, `foreach()`                |
| `repartition`, `coalesce`                      | `toPandas()`                                 |

---

## Q3. Narrow vs Wide transformations

| Narrow                                         | Wide                                              |
| ---------------------------------------------- | ------------------------------------------------- |
| Each output partition needs data from **one** input partition | Needs data from **many** partitions        |
| **No shuffle** – fast                          | Causes a **shuffle** – data moves across the network |
| `select`, `filter`, `withColumn`, `union`, `map` | `groupBy`, `join` (non-broadcast), `distinct`, `orderBy`, `repartition` |

---

## Q4. What is a shuffle? Why is it expensive?

A shuffle **redistributes data across executors** so rows with the same key end up together (needed for `groupBy`, `join`, `orderBy`).

**Expensive because:** data is written to disk, sent over the network, and read back. Reducing shuffles is the #1 performance tip.

---

# 4. RDD vs DataFrame vs Dataset

| RDD                                   | DataFrame                                       | Dataset                         |
| ------------------------------------- | ----------------------------------------------- | ------------------------------- |
| Low-level distributed collection of objects | Distributed **table with named columns** (like SQL) | Typed DataFrame          |
| No schema                             | Has a schema                                    | Has a schema + compile-time types |
| **Not optimised** by Catalyst         | Optimised by **Catalyst + Tungsten**            | Optimised                       |
| Python, Scala, Java                   | Python, Scala, Java, R                          | **Scala / Java only**           |

**Interview answer:** "In PySpark I use **DataFrames** – they're optimised by the Catalyst optimizer and Tungsten engine, so they're much faster than RDDs. I'd use RDDs only for very low-level, unstructured processing."

- **Catalyst optimizer** – rewrites your query plan into a faster one (filter pushdown, column pruning, join selection).
- **Tungsten** – efficient memory management and code generation for the CPU.

---

# 5. Reading and Writing Data

## Q1. Reading data

```python
df = spark.read.csv("s3://bucket/raw/students/", header=True, inferSchema=True)
df = spark.read.json("s3://bucket/raw/events/")
df = spark.read.parquet("s3://bucket/processed/students/")

df = (spark.read.format("jdbc")
      .option("url", "jdbc:postgresql://host:5432/db")
      .option("dbtable", "students")
      .option("user", user).option("password", password)
      .load())
```

---

## Q2. Why define a schema instead of `inferSchema`?

`inferSchema=True` makes Spark **read the data an extra time** to guess types – slow on big files, and the guess can be wrong (e.g. IDs with leading zeros become integers).

```python
schema = StructType([
    StructField("student_id", IntegerType(), nullable=False),
    StructField("name", StringType(), True),
    StructField("city", StringType(), True),
    StructField("amount", DoubleType(), True),
])

df = spark.read.csv("s3://bucket/raw/students/", header=True, schema=schema)
```

---

## Q3. Handling bad / corrupt records

| Read mode                 | What happens to bad rows                              |
| ------------------------- | ----------------------------------------------------- |
| `PERMISSIVE` (default)    | Keeps the row, sets bad fields to null, can store the raw line in `_corrupt_record` |
| `DROPMALFORMED`           | Silently drops bad rows                               |
| `FAILFAST`                | Fails the job on the first bad row                    |

```python
schema_with_corrupt = StructType(schema.fields + [StructField("_corrupt_record", StringType(), True)])

df = (spark.read
      .option("mode", "PERMISSIVE")
      .option("columnNameOfCorruptRecord", "_corrupt_record")
      .schema(schema_with_corrupt)
      .csv("s3://bucket/raw/students/", header=True))

df = df.cache()     # cache before filtering on the corrupt column
bad_rows = df.filter(F.col("_corrupt_record").isNotNull())   # send to quarantine
good_rows = df.filter(F.col("_corrupt_record").isNull()).drop("_corrupt_record")
```

---

## Q4. Writing data and save modes

```python
(df.write
   .mode("overwrite")
   .partitionBy("year", "month")
   .parquet("s3://bucket/processed/students/"))
```

| Mode                         | Behaviour if data already exists        |
| ---------------------------- | --------------------------------------- |
| `error` / `errorifexists` (default) | Fails                            |
| `overwrite`                  | Replaces existing data                  |
| `append`                     | Adds new data                           |
| `ignore`                     | Does nothing                            |

**Overwrite only the partitions you're writing** (not the whole table):

```python
spark.conf.set("spark.sql.sources.partitionOverwriteMode", "dynamic")
```

---

## Q5. File formats

| Format   | Type      | Notes                                                       |
| -------- | --------- | ----------------------------------------------------------- |
| CSV      | Row, text | Simple, no types, slow, big                                 |
| JSON     | Row, text | Nested data, slow, big                                      |
| **Parquet** | **Columnar** | **Default choice** – compressed, typed, column pruning, predicate pushdown |
| ORC      | Columnar  | Similar to Parquet, common in Hive                          |
| Avro     | Row, binary | Good for streaming / Kafka, schema evolution             |
| **Delta**| Parquet + transaction log | ACID, MERGE, time travel ([section 16](#16-delta-lake)) |

---

# 6. Common DataFrame Operations

```python
df.printSchema()
df.show(5, truncate=False)
df.columns
df.count()

df.select("name", "city")
df.select(F.col("amount") * 1.18)
df.filter(F.col("city") == "Pune")                    # same as where()
df.filter((F.col("city") == "Pune") & (F.col("amount") > 1000))
df.filter(F.col("city").isin("Pune", "Delhi"))
df.filter(F.col("email").isNull())

df.withColumn("amount_with_tax", F.col("amount") * 1.18)   # add / replace a column
df.withColumn("source", F.lit("CRM"))                       # constant value
df.withColumnRenamed("name", "student_name")
df.drop("temp_col")
df.withColumn("amount", F.col("amount").cast("double"))

df.distinct()
df.dropDuplicates(["student_id"])
df.orderBy(F.col("amount").desc())
df.limit(10)
```

## Conditional column – `when / otherwise`

```python
df = df.withColumn(
    "band",
    F.when(F.col("amount") >= 15000, "High")
     .when(F.col("amount") >= 5000, "Medium")
     .otherwise("Low"),
)
```

## Null handling

```python
df.na.drop()                                  # drop rows with any null
df.na.drop(subset=["student_id"])
df.na.fill({"name": "Unknown", "amount": 0})
df.withColumn("city", F.coalesce(F.col("city"), F.lit("Unknown")))   # first non-null
```

## String functions

```python
F.lower("email"), F.upper("name"), F.trim("name"), F.initcap("name")
F.concat_ws(" ", "first_name", "last_name")
F.split("email", "@").getItem(1)                     # domain
F.regexp_replace("phone", r"[^0-9]", "")             # digits only
F.substring("phone", 1, 3)
F.length("name")
```

## Date functions

```python
F.to_date("paid_on", "yyyy-MM-dd")
F.to_timestamp("created_at", "yyyy-MM-dd HH:mm:ss")
F.current_date(), F.current_timestamp()
F.year("paid_on"), F.month("paid_on"), F.dayofmonth("paid_on")
F.date_add("paid_on", 7), F.datediff(F.current_date(), "paid_on")
F.date_trunc("month", "paid_on")
F.date_format("paid_on", "yyyy-MM")
```

## Arrays and nested data

```python
df.withColumn("skill", F.explode("skills"))           # one row per array element
df.withColumn("skill", F.explode_outer("skills"))     # keeps rows with empty / null arrays
df.select("address.city")                             # nested struct field
df.withColumn("data", F.from_json("json_string", json_schema))   # parse a JSON string column
```

---

# 7. Aggregations

```python
df.groupBy("city").count()

df.groupBy("city").agg(
    F.sum("amount").alias("total_amount"),
    F.avg("amount").alias("avg_amount"),
    F.countDistinct("student_id").alias("students"),
    F.max("paid_on").alias("last_payment"),
)

df.groupBy("region").pivot("month").sum("amount")     # long -> wide
```

**`countDistinct` vs `approx_count_distinct`:** exact count needs a big shuffle; `approx_count_distinct` is much faster on huge data with a small error (~5% default) – fine for dashboards, not for finance.

---

# 8. Joins

## Q1. Join types

```python
students.join(payments, on="student_id", how="inner")
students.join(payments, on="student_id", how="left")
students.join(payments, on="student_id", how="right")
students.join(payments, on="student_id", how="full")       # full outer
students.join(payments, on="student_id", how="left_semi")  # students WITH a payment (left columns only)
students.join(payments, on="student_id", how="left_anti")  # students WITHOUT any payment
students.crossJoin(courses)                                 # every combination – careful!
```

| Join          | Returns                                                         |
| ------------- | --------------------------------------------------------------- |
| `inner`       | Only matching rows                                              |
| `left`        | All left rows + matches (nulls where no match)                  |
| `full`        | All rows from both sides                                        |
| `left_semi`   | Left rows that **have** a match – like `WHERE EXISTS`           |
| `left_anti`   | Left rows that **don't** have a match – like `WHERE NOT EXISTS` |

> **`left_anti` is the go-to for "records in source but missing in target".**

---

## Q2. Joining when key names differ / avoiding duplicate columns

```python
a.join(b, a["id"] == b["student_id"], "left").drop(b["student_id"])

# Using on="student_id" (a string or list) keeps ONE key column automatically
a.join(b, on="student_id", how="left")
```

---

## Q3. Join strategies Spark uses

| Strategy                  | When                                              | Shuffle?          |
| ------------------------- | ------------------------------------------------- | ----------------- |
| **Broadcast Hash Join**   | One side is small (≤ 10 MB by default)            | **No** – fastest  |
| **Sort-Merge Join**       | Both sides large – default for big joins          | Yes (both sides)  |
| Shuffle Hash Join         | One side medium-sized, fits in memory per partition | Yes             |

---

## Q4. What is a broadcast join?

Spark **sends a copy of the small table to every executor**, so the big table can be joined where it is – **no shuffle of the big table**.

```python
from pyspark.sql.functions import broadcast

orders.join(broadcast(countries), on="country_code", how="left")
```

- Automatic when a table is under `spark.sql.autoBroadcastJoinThreshold` (default **10 MB**).
- Don't broadcast big tables – it can cause **driver / executor out-of-memory**.

---

# 9. Window Functions

A window function calculates a value **for each row using a group of related rows**, without collapsing rows (unlike `groupBy`).

```python
w = Window.partitionBy("city").orderBy(F.col("amount").desc())

df.withColumn("row_num", F.row_number().over(w))     # 1,2,3,4 – unique
df.withColumn("rank", F.rank().over(w))              # 1,2,2,4 – gaps after ties
df.withColumn("dense_rank", F.dense_rank().over(w))  # 1,2,2,3 – no gaps
```

**LAG / LEAD – compare with previous / next row:**

```python
w2 = Window.partitionBy("student_id").orderBy("paid_on")

df.withColumn("prev_amount", F.lag("amount", 1).over(w2))
df.withColumn("next_amount", F.lead("amount", 1).over(w2))
```

**Running total and moving average:**

```python
running = Window.partitionBy("city").orderBy("paid_on") \
                .rowsBetween(Window.unboundedPreceding, Window.currentRow)
df.withColumn("running_total", F.sum("amount").over(running))

last_3 = Window.partitionBy("city").orderBy("paid_on").rowsBetween(-2, 0)
df.withColumn("moving_avg_3", F.avg("amount").over(last_3))
```

**Group total on every row (like Pandas `transform`):**

```python
df.withColumn("city_total", F.sum("amount").over(Window.partitionBy("city")))
```

---

# 10. UDFs and Spark SQL

## Q1. What is a UDF? Why avoid it?

A **User Defined Function** – your own Python function applied to a column.

```python
from pyspark.sql.functions import udf

@udf(returnType=StringType())
def mask_phone(phone):
    return None if phone is None else "XXXXXX" + phone[-4:]

df.withColumn("masked", mask_phone("phone"))
```

**Why avoid:** Python UDFs are a **black box** to the Catalyst optimizer, and every row must be **sent from the JVM to Python and back** – very slow.

**Order of preference:**
1. **Built-in functions** (`F.concat`, `F.regexp_replace`, `F.when`…) – fastest.
2. **Pandas UDF** (`@pandas_udf`) – vectorised with Apache Arrow, works on batches – much faster than a normal UDF.
3. Plain Python UDF – last resort.

```python
F.concat(F.lit("XXXXXX"), F.substring("phone", -4, 4))   # same result, built-in
```

---

## Q2. Spark SQL

```python
df.createOrReplaceTempView("students")

result = spark.sql("""
    SELECT city, SUM(amount) AS total
    FROM students
    WHERE amount > 0
    GROUP BY city
""")
```

SQL and DataFrame code produce the **same optimised plan** – choose whichever is more readable.

- **Temp view** – visible in this SparkSession only.
- **Global temp view** – shared across sessions in the same application (`global_temp.name`).

---

# 11. Partitioning

## Q1. What is a partition?

A **chunk of the data** that one task processes on one core. More partitions → more parallelism, but too many tiny partitions → overhead.

```python
df.rdd.getNumPartitions()
```

**Rule of thumb:** aim for partitions of about **100–200 MB**, and at least 2–3× as many partitions as total cores.

---

## Q2. `repartition` vs `coalesce`

| `repartition(n)`                          | `coalesce(n)`                                   |
| ----------------------------------------- | ----------------------------------------------- |
| **Full shuffle**                          | **No full shuffle** – merges existing partitions |
| Can **increase or decrease** partitions   | Can only **decrease**                           |
| Gives evenly sized partitions             | Partitions can be uneven                        |
| Can partition by a column: `repartition("city")` | –                                        |
| Use before a heavy join / to fix skew     | Use to reduce output files before writing       |

```python
df.repartition(200, "student_id")     # even spread by key
df.coalesce(10).write.parquet(path)   # fewer, bigger output files
```

---

## Q3. `spark.sql.shuffle.partitions`

The number of partitions created **after a shuffle** (joins, groupBy). Default **200**.

- Small data → 200 is too many (tiny tasks) → lower it.
- Huge data → raise it.
- With **AQE** on (default in Spark 3.2+), Spark **automatically merges** small shuffle partitions.

```python
spark.conf.set("spark.sql.shuffle.partitions", "400")
```

---

## Q4. `partitionBy` on write (disk partitioning)

```python
df.write.partitionBy("year", "month").parquet("s3://bucket/sales/")
# s3://bucket/sales/year=2026/month=12/part-0000.parquet
```

Queries with `WHERE year = 2026 AND month = 12` read **only that folder** → **partition pruning**.

**Choose partition columns with low cardinality** (year, month, country). Partitioning by `customer_id` creates millions of tiny folders – very bad.

---

## Q5. Bucketing

Pre-shuffles data into a **fixed number of buckets by a column** and saves it as a table, so later joins / aggregations on that column **avoid a shuffle**.

```python
df.write.bucketBy(16, "student_id").sortBy("student_id").saveAsTable("students_bucketed")
```

| partitionBy                     | bucketBy                                   |
| ------------------------------- | ------------------------------------------ |
| Folder per value                | Fixed number of files by hash of the column |
| For low-cardinality filter columns | For high-cardinality join keys          |
| Helps **filtering**             | Helps **joins and aggregations**           |

---

## Q6. The small files problem

Thousands of tiny files (KBs each) make reads slow – each file has overhead to open and list (especially on S3).

**Causes:** too many partitions on write, streaming micro-batches, over-partitioning.
**Fixes:** `coalesce` / `repartition` before writing, sensible `partitionBy`, periodic **compaction** (Delta `OPTIMIZE`), AQE.

---

# 12. Caching and Persistence

## Q1. `cache()` vs `persist()`

- `cache()` – keeps the DataFrame (memory, spilling to disk if needed) so later actions **reuse it instead of recomputing**.
- `persist(level)` – same, but you choose the **storage level**.

```python
from pyspark import StorageLevel

clean_df = raw_df.filter(...).withColumn(...)
clean_df.cache()
clean_df.count()                       # action materialises the cache

clean_df.groupBy("city").count().show()   # reuses cache
clean_df.write.parquet(path)              # reuses cache

clean_df.unpersist()                   # free memory when done

df.persist(StorageLevel.MEMORY_AND_DISK)
```

| Storage level       | Meaning                                         |
| ------------------- | ----------------------------------------------- |
| `MEMORY_ONLY`       | Memory only; recompute if it doesn't fit        |
| `MEMORY_AND_DISK`   | Memory, spill the rest to disk                  |
| `DISK_ONLY`         | Disk only                                       |
| `..._2` variants    | Replicated on 2 nodes                           |

**When to cache:** a DataFrame **used more than once** that is expensive to compute.
**When not to:** used once, or bigger than the cluster's memory – caching then wastes memory.

---

# 13. Performance Tuning

## Q1. Top ways to speed up a Spark job

| Technique                             | Why it helps                                                       |
| ------------------------------------- | ------------------------------------------------------------------ |
| Filter early, select only needed columns | Less data flows through every step                              |
| Use **Parquet / Delta**               | Column pruning + predicate pushdown + compression                  |
| **Partition pruning**                 | Filter on partition columns so Spark skips folders                 |
| **Broadcast** small tables            | Avoids shuffling the big table                                     |
| Reduce shuffles                       | Shuffles are the slowest part (disk + network)                     |
| Right-size `shuffle.partitions`       | Avoid thousands of tiny tasks or a few giant ones                  |
| Enable **AQE**                        | Spark adjusts partitions, join strategy and skew at runtime        |
| Fix **data skew** (salting, AQE)      | One huge partition makes the whole stage wait                      |
| Built-in functions instead of UDFs    | Stays inside the optimised JVM engine                              |
| Cache reused DataFrames               | No recomputation                                                   |
| Avoid `collect()` / `toPandas()` on big data | Pulls everything into the driver → OOM                     |
| Define schemas                        | No extra pass for `inferSchema`                                    |

---

## Q2. What is AQE (Adaptive Query Execution)?

Spark **re-optimises the plan while the job runs**, using real statistics from completed stages. **On by default since Spark 3.2.**

It can:
1. **Coalesce shuffle partitions** – merge many tiny partitions into fewer.
2. **Switch join strategy** – change sort-merge to broadcast if a side turns out small.
3. **Handle skew joins** – split oversized partitions into smaller ones.

```python
spark.conf.set("spark.sql.adaptive.enabled", "true")
spark.conf.set("spark.sql.adaptive.skewJoin.enabled", "true")
```

---

## Q3. What is data skew and how do you fix it?

**Skew** = data is unevenly spread – one key has far more rows than others (e.g. 80% of orders from one city). That key's partition becomes huge, so **one task runs for hours** while the others finished long ago.

**How to spot it:** in the Spark UI, one task in a stage takes much longer and processes far more data than the rest.

**Fixes:**
1. **Enable AQE skew join** handling.
2. **Broadcast** the smaller table if possible.
3. **Salting** – add a random number to the hot key to spread it across partitions:

```python
SALT = 10

big = big.withColumn("salt", (F.rand() * SALT).cast("int"))
small = small.withColumn("salt", F.explode(F.array([F.lit(i) for i in range(SALT)])))

joined = big.join(small, on=["city", "salt"], how="inner").drop("salt")
```

**Explain salting:** the big table's hot key is split into 10 sub-keys (salt 0–9); the small table is copied 10 times, once per salt, so every sub-key still finds its match. Work spreads across 10 tasks instead of 1.

4. Filter out or handle **null keys** separately (nulls often cause skew).

---

## Q4. Predicate pushdown, column pruning, partition pruning

| Term                 | Meaning                                                           |
| -------------------- | ----------------------------------------------------------------- |
| **Predicate pushdown** | Apply filters **at the source** (Parquet row groups, JDBC `WHERE`) so less data is read |
| **Column pruning**   | Read **only the columns** the query needs (works with columnar formats) |
| **Partition pruning**| Skip whole **folders / partitions** that don't match the filter   |

Check with `df.explain()` – look for `PushedFilters` and `PartitionFilters`.

---

## Q5. How do you read an execution plan?

```python
df.explain()            # physical plan
df.explain("formatted") # readable version
```

Look for: `Exchange` (= shuffle), `BroadcastHashJoin` vs `SortMergeJoin`, `PushedFilters`, `PartitionFilters`.

---

## Q6. Key configurations

| Config                                        | What it controls                                   |
| --------------------------------------------- | -------------------------------------------------- |
| `spark.executor.memory`                       | Memory per executor                                |
| `spark.executor.cores`                        | Cores per executor (≈ tasks in parallel)           |
| `spark.executor.instances`                    | Number of executors                                |
| `spark.driver.memory`                         | Driver memory                                      |
| `spark.sql.shuffle.partitions`                | Partitions after a shuffle (default 200)           |
| `spark.sql.autoBroadcastJoinThreshold`        | Max size to auto-broadcast (default 10 MB, -1 = off) |
| `spark.sql.adaptive.enabled`                  | AQE on / off                                       |
| `spark.dynamicAllocation.enabled`             | Add / remove executors based on load               |

---

# 14. Memory Errors and Fault Tolerance

## Q1. Driver OOM vs Executor OOM

| Driver out-of-memory                              | Executor out-of-memory                              |
| ------------------------------------------------- | --------------------------------------------------- |
| `collect()` / `toPandas()` on large data          | A partition is too big (skew, too few partitions)   |
| Broadcasting a big table                          | Large joins / aggregations, huge rows               |
| Too many small files to list                      | Too much data cached                                |
| **Fix:** avoid collect, write results to storage, raise `driver.memory` | **Fix:** more partitions, fix skew, avoid big broadcasts, raise `executor.memory` |

---

## Q2. How is Spark fault tolerant?

Through **lineage**. Spark remembers **how** each partition was built (the chain of transformations). If an executor dies, Spark **recomputes only the lost partitions** from the source using that lineage – no need to restart the whole job.

---

## Q3. What is checkpointing?

Saving a DataFrame to **reliable storage and cutting its lineage**. Used when lineage becomes very long (iterative jobs) and in **streaming** to store progress (offsets and state) so a restarted query continues where it stopped.

```python
spark.sparkContext.setCheckpointDir("s3://bucket/checkpoints/")
df = df.checkpoint()
```

---

## Q4. `collect()` vs `take()` vs `show()`

- `collect()` – brings **all** rows to the driver → dangerous on big data.
- `take(n)` / `limit(n)` – only `n` rows.
- `show(n)` – prints `n` rows (20 by default).

---

# 15. Structured Streaming

## Q1. What is Structured Streaming?

Spark's streaming engine. You write the **same DataFrame code as batch**, and Spark runs it continuously on new data in **micro-batches**.

```python
events = (spark.readStream
          .format("kafka")
          .option("kafka.bootstrap.servers", "broker:9092")
          .option("subscribe", "payments")
          .load())

payments = (events
            .select(F.from_json(F.col("value").cast("string"), payment_schema).alias("p"))
            .select("p.*"))

query = (payments.writeStream
         .format("parquet")
         .option("path", "s3://bucket/streaming/payments/")
         .option("checkpointLocation", "s3://bucket/checkpoints/payments/")
         .outputMode("append")
         .trigger(processingTime="1 minute")
         .start())
```

---

## Q2. Key streaming concepts

| Concept              | Meaning                                                                 |
| -------------------- | ----------------------------------------------------------------------- |
| **Micro-batch**      | New data processed in small batches every trigger interval              |
| **Trigger**          | How often to run – `processingTime="1 minute"`, `availableNow=True` (process what's there, then stop) |
| **Checkpoint**       | Saves offsets and state so a restart continues exactly where it stopped |
| **Output modes**     | `append` (new rows only), `update` (changed rows), `complete` (whole result) |
| **Watermark**        | How long to wait for **late events** before finalising a time window    |
| Exactly-once         | Achieved with checkpoints + replayable source + idempotent sink         |

**Watermark example** – count payments per 10-minute window, accept events up to 15 minutes late:

```python
(payments
   .withWatermark("event_time", "15 minutes")
   .groupBy(F.window("event_time", "10 minutes"))
   .count())
```

---

# 16. Delta Lake

## Q1. What is Delta Lake?

An open-source **storage layer on top of Parquet** that adds a **transaction log** (`_delta_log`), giving data lakes database-like features.

| Feature                 | What it gives you                                              |
| ----------------------- | -------------------------------------------------------------- |
| **ACID transactions**   | No half-written data; readers never see partial writes         |
| **MERGE / UPDATE / DELETE** | Upserts and SCD on files in S3                             |
| **Time travel**         | Query older versions – `versionAsOf`, `timestampAsOf`          |
| **Schema enforcement**  | Rejects writes with the wrong schema                           |
| **Schema evolution**    | Add new columns safely with `mergeSchema`                      |
| **OPTIMIZE / Z-ORDER**  | Compact small files, co-locate related data for faster filters |

---

## Q2. Upsert with Delta MERGE

```python
from delta.tables import DeltaTable

target = DeltaTable.forPath(spark, "s3://bucket/delta/students/")

(target.alias("t")
   .merge(updates.alias("s"), "t.student_id = s.student_id")
   .whenMatchedUpdateAll()
   .whenNotMatchedInsertAll()
   .execute())
```

Running it twice with the same input gives the same result → **idempotent** load.

---

## Q3. Time travel

```python
spark.read.format("delta").option("versionAsOf", 5).load(path)
spark.read.format("delta").option("timestampAsOf", "2026-12-01").load(path)
```

**Use:** audit, debugging, rolling back a bad load.

---

# 17. AWS Glue with PySpark

## Q1. What is AWS Glue?

A **serverless Spark service** on AWS – you write PySpark, AWS runs the cluster. It also has the **Glue Data Catalog** (table metadata), **Crawlers** (discover schemas), and **job scheduling / triggers**.

---

## Q2. DynamicFrame vs DataFrame

| DynamicFrame (Glue)                               | DataFrame (Spark)                          |
| ------------------------------------------------- | ------------------------------------------ |
| Schema can differ per record                      | One fixed schema                           |
| Handles messy / inconsistent data (`resolveChoice`) | Needs a clean schema                     |
| Glue-specific transforms, Data Catalog integration | Full Spark API, more functions            |

```python
dyf = glueContext.create_dynamic_frame.from_catalog(database="raw", table_name="students")
df = dyf.toDF()                                   # to Spark DataFrame for complex logic
dyf_out = DynamicFrame.fromDF(df, glueContext, "students_clean")
```

**Common practice:** read as DynamicFrame, convert to DataFrame for transformations, write back.

---

## Q3. Glue job bookmarks

Bookmarks **remember which data was already processed** (S3 files, JDBC rows), so the next run processes only **new data** – built-in incremental loading. Requires `transformation_ctx` on sources and `job.commit()` at the end.

---

## Q4. Glue worker types and cost

- **G.1X** – 1 DPU (4 vCPU, 16 GB) per worker – general ETL.
- **G.2X** – 2 DPU (8 vCPU, 32 GB) – memory-heavy jobs.
- Cost = **DPU-hours**, so right-sizing workers directly cuts cost. Enable **auto scaling** so Glue adds / removes workers as needed.

---

## Q5. Pushdown predicate in Glue

Read only certain partitions from the Data Catalog:

```python
dyf = glueContext.create_dynamic_frame.from_catalog(
    database="raw", table_name="sales",
    push_down_predicate="year == '2026' and month == '12'",
)
```

---

# 18. Scenario-Based Questions

## Scenario 1: Keep only the latest record per student

```python
w = Window.partitionBy("student_id").orderBy(F.col("updated_at").desc())

latest = (df.withColumn("rn", F.row_number().over(w))
            .filter(F.col("rn") == 1)
            .drop("rn"))
```

**Why not `dropDuplicates`?** `dropDuplicates(["student_id"])` keeps an **arbitrary** row – you can't control which. The window gives the **latest** one.

---

## Scenario 2: Incremental load with a watermark

```python
last_wm = (spark.read.table("control.watermarks")
           .filter(F.col("pipeline") == "students")
           .first()["last_watermark"])

new_rows = (spark.read.parquet("s3://bucket/raw/students/")
            .filter(F.col("updated_at") > F.lit(last_wm)))

# validate -> dedupe latest -> MERGE into target (Delta) ->
# update control table with max(updated_at) ONLY after success
new_wm = new_rows.agg(F.max("updated_at")).first()[0]
```

Full concept: [ETL file → Watermark](Data_Engineering_ETL_Pipelines_Interview_QA.md#q6-what-is-a-watermark).

---

## Scenario 3: The job is slow – how do you debug it?

1. Open the **Spark UI** → find the slowest **stage**.
2. Check its tasks: is one task much slower? → **skew**. Huge shuffle read / write? → too many shuffles.
3. Check **spill to disk** → partitions too large / not enough memory.
4. Run `df.explain()` → are filters pushed down? Is the join broadcast or sort-merge?
5. Fix: filter early, broadcast small tables, fix skew, tune partitions, enable AQE, use Parquet, remove UDFs.

---

## Scenario 4: Source has 1 million rows, target has 990,000

```python
missing = source.join(target, on="txn_id", how="left_anti")   # rows not in target
missing.count()
missing.show()
```

Then check whether those rows were **rejected by validation**, **removed as duplicates**, **filtered**, or **failed to load**. Also compare totals:

```python
source.agg(F.count("*"), F.sum("amount")).show()
target.agg(F.count("*"), F.sum("amount")).show()
```

---

## Scenario 5: SCD Type 2 in PySpark – explain the approach

(SCD concept: [Data_Management_Interview_QA.md → SCD](Data_Management_Interview_QA.md#5-how-do-you-manage-historical-data).)

1. Read the **current** rows of the dimension (`is_current = true`) and the **incoming** data.
2. Join them on the business key (`customer_id`).
3. **New keys** (not in dimension) → insert with `start_date = today`, `end_date = null`, `is_current = true`.
4. **Changed rows** (tracked column like `city` differs) → **expire** the old row (`end_date = today - 1`, `is_current = false`) **and insert** a new current row.
5. **Unchanged rows** → keep as they are.
6. Union everything with the historical rows and write back – or, with **Delta Lake**, do steps 3–4 in a single **MERGE**.

---

## Scenario 6: Too many small files in S3

Before writing, reduce partitions with `coalesce(n)` (or `repartition` by the partition column so each folder gets a few files), avoid over-partitioning, and run **compaction** periodically (Delta `OPTIMIZE`). Target file size ~128 MB – 1 GB.

---

## Scenario 7: Job fails with "Container killed – exceeding memory limits"

Executor is out of memory. Check the Spark UI for **skew** or huge partitions. Fixes: increase `spark.sql.shuffle.partitions` / repartition, fix skew (salting / AQE), avoid broadcasting large tables, don't cache unnecessarily, increase `spark.executor.memory` or `memoryOverhead`, or use bigger workers (Glue **G.2X**).

---

# 19. Coding Questions

## Q1. Word count

```python
lines = spark.read.text("s3://bucket/input.txt")     # one column: "value"

word_counts = (lines
    .select(F.explode(F.split(F.lower(F.col("value")), r"\s+")).alias("word"))
    .filter(F.col("word") != "")
    .groupBy("word")
    .count()
    .orderBy(F.col("count").desc()))
```

## Q2. Top 3 earners in each department

```python
w = Window.partitionBy("department").orderBy(F.col("salary").desc())

top3 = (emp.withColumn("rnk", F.dense_rank().over(w))
           .filter(F.col("rnk") <= 3))
```

## Q3. Second highest salary

```python
w = Window.orderBy(F.col("salary").desc())
emp.withColumn("rnk", F.dense_rank().over(w)).filter("rnk = 2").select("salary").distinct()
```

## Q4. Count nulls in every column

```python
df.select([F.count(F.when(F.col(c).isNull(), c)).alias(c) for c in df.columns]).show()
```

## Q5. Find duplicate records

```python
df.groupBy("student_id").count().filter(F.col("count") > 1).show()
```

## Q6. Rows in one DataFrame but not the other

```python
df1.subtract(df2)          # like EXCEPT DISTINCT – whole rows, removes duplicates
df1.exceptAll(df2)         # keeps duplicates
df1.join(df2, "id", "left_anti")   # by key only
```

## Q7. Month-over-month revenue growth

```python
monthly = (sales.groupBy(F.date_trunc("month", "sale_date").alias("month"))
                .agg(F.sum("amount").alias("revenue")))

w = Window.orderBy("month")

growth = (monthly
    .withColumn("prev_revenue", F.lag("revenue").over(w))
    .withColumn("growth_pct",
                F.round((F.col("revenue") - F.col("prev_revenue")) / F.col("prev_revenue") * 100, 2)))
```

## Q8. Explode a JSON array into rows

```python
# {"order_id": 1, "items": [{"sku": "A", "qty": 2}, {"sku": "B", "qty": 1}]}
orders = spark.read.json("s3://bucket/raw/orders/")

items = (orders
    .select("order_id", F.explode("items").alias("item"))
    .select("order_id", "item.sku", "item.qty"))
```

## Q9. Pivot sales by month

```python
sales.groupBy("region").pivot("month").agg(F.sum("amount")).fillna(0)
```

## Q10. Customers who ordered in consecutive months

```python
w = Window.partitionBy("customer_id").orderBy("order_month")

(orders.select("customer_id", F.date_trunc("month", "order_date").alias("order_month")).distinct()
       .withColumn("prev_month", F.lag("order_month").over(w))
       .filter(F.months_between("order_month", "prev_month") == 1)
       .select("customer_id").distinct())
```

---

# 20. Quick Revision – Cheat Sheet

| Question                          | One-line answer                                                          |
| --------------------------------- | ------------------------------------------------------------------------ |
| Driver vs Executor                | Brain that plans vs workers that run tasks                               |
| Job / Stage / Task                | Per action / split at shuffles / one per partition                       |
| Lazy evaluation                   | Transformations build a plan; actions run it                             |
| Narrow vs Wide                    | No shuffle vs shuffle (groupBy, join, orderBy)                           |
| RDD vs DataFrame                  | Low-level, unoptimised vs schema + Catalyst optimised                    |
| Catalyst / Tungsten               | Query optimiser / memory + CPU execution engine                          |
| `repartition` vs `coalesce`       | Full shuffle, up or down vs merge only, down                             |
| `shuffle.partitions`              | Partitions after a shuffle – default 200                                 |
| Broadcast join                    | Copy small table to all executors – no big shuffle (auto ≤ 10 MB)        |
| `left_anti`                       | Rows in left with no match in right                                      |
| `cache` vs `persist`              | Default storage vs choose storage level                                  |
| Data skew fix                     | AQE skew join, broadcast, salting                                        |
| AQE                               | Runtime re-optimisation – merge partitions, switch joins, fix skew       |
| UDF                               | Slow black box – prefer built-ins, then Pandas UDF                       |
| `partitionBy` vs `bucketBy`       | Folders for filtering vs hashed files for joins                          |
| Fault tolerance                   | Lineage – recompute lost partitions                                      |
| Small files                       | coalesce before write, compaction (OPTIMIZE)                             |
| Latest row per key                | `row_number()` over window partitioned by key ordered by date desc       |
| Delta Lake                        | Parquet + transaction log → ACID, MERGE, time travel                     |
| Glue bookmarks                    | Built-in incremental processing                                          |
| Streaming checkpoint              | Saves offsets / state for exactly-once restarts                          |

---

# 21. Mock Test (Self-Check)

**1. Which of these is an action?**
a) `filter`  b) `withColumn`  c) `count`  d) `groupBy`

<details><summary>Answer</summary>

**c) `count`** – it triggers execution. The others are lazy transformations.

</details>

**2. You join a 500 GB orders table with a 2 MB country table. What's the best join?**
a) Sort-merge join  b) Broadcast join on the country table  c) Cross join  d) Repartition both to 1 partition

<details><summary>Answer</summary>

**b) Broadcast join** – the small table is copied to every executor, so the big table isn't shuffled.

</details>

**3. You need fewer output files before writing. Which is cheaper?**
a) `repartition(10)`  b) `coalesce(10)`

<details><summary>Answer</summary>

**b) `coalesce(10)`** – it merges partitions without a full shuffle.

</details>

**4. One task in a stage runs for 2 hours while 199 finish in 2 minutes. What's the problem and a fix?**

<details><summary>Answer</summary>

**Data skew** – one key has most of the data. Fix with AQE skew join, broadcasting the smaller side, or **salting** the hot key.

</details>

**5. Why should you avoid Python UDFs?**

<details><summary>Answer</summary>

They're a black box to the Catalyst optimizer and each row is sent between the JVM and Python – very slow. Use built-in functions, or a Pandas UDF if custom logic is unavoidable.

</details>

**6. How do you find records present in the source but missing in the target?**

<details><summary>Answer</summary>

`source.join(target, on="id", how="left_anti")`.

</details>
