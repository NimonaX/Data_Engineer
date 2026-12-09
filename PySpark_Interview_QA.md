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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, Apache Spark is an open-source distributed processing engine for big data.

Instead of processing a huge dataset on one machine, Spark splits the data into partitions, spreads them across many machines, and processes them in parallel, mostly in memory. That is what makes it fast and scalable.

As a Data Engineer, I use Spark mainly for batch ETL, like reading raw files from S3, cleaning and joining them, and writing curated Parquet or Delta tables. The same engine also supports SQL analytics, streaming and machine learning.

So in short, Spark is my go-to tool whenever the data is too big for a single machine.

</details>

---

## Q2. What is PySpark?

The **Python API for Spark**. You write Python; Spark runs the work on the cluster (the heavy lifting happens in the JVM, not in Python).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, PySpark is the Python API for Apache Spark.

I write my transformations in Python, but the heavy processing does not happen in Python. Spark builds a plan from my code and runs it inside the JVM on the executors, so I get the simplicity of Python with the distributed performance of Spark.

That is also why I prefer built-in DataFrame functions over Python UDFs. Built-in functions stay inside the optimised JVM engine, while UDFs force every row to move between the JVM and Python.

So PySpark lets me build large-scale data pipelines in Python without writing Scala or Java.

</details>

---

## Q3. Why is Spark faster than Hadoop MapReduce?

| Hadoop MapReduce                         | Spark                                         |
| ---------------------------------------- | --------------------------------------------- |
| Writes intermediate results to **disk** after every step | Keeps intermediate data **in memory** |
| Only map and reduce steps                | Rich API – SQL, joins, windows, streaming, ML |
| Each job planned separately              | Optimises the **whole DAG** of steps together |
| Batch only                               | Batch + streaming                             |

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the main reason Spark is faster is that it keeps intermediate data in memory, while Hadoop MapReduce writes intermediate results to disk after every step.

In MapReduce, a multi-step pipeline becomes a chain of separate map and reduce jobs, each one reading from and writing to disk, and each planned separately. Spark instead builds a DAG of the whole pipeline and optimises all the steps together before running them.

Spark also has a much richer API, like SQL, joins, window functions, streaming and ML, while MapReduce only gives map and reduce steps and is batch only.

So for multi-step and iterative ETL workloads, Spark is much faster and much easier to write.

</details>

---

## Q4. Main components of Spark

| Component             | Used for                              |
| --------------------- | ------------------------------------- |
| Spark Core            | Task scheduling, memory, fault tolerance |
| Spark SQL / DataFrames| Structured data and SQL queries       |
| Structured Streaming  | Real-time / micro-batch processing    |
| MLlib                 | Machine learning                      |
| GraphX                | Graph processing (Scala only)         |

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, Spark is one unified engine with a few main components built on top of Spark Core.

Spark Core handles the basics like task scheduling, memory management and fault tolerance. On top of it, Spark SQL and DataFrames handle structured data and SQL queries, Structured Streaming handles real-time or micro-batch processing, MLlib is for machine learning, and GraphX is for graph processing, which is Scala only.

As a Data Engineer, I mostly work with Spark SQL and DataFrames for batch ETL, and Structured Streaming when I need to process data from sources like Kafka.

The big advantage is that all of them share the same engine, so I can mix batch, SQL and streaming in one application.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, Spark follows a master and worker architecture with three main parts: the driver, the cluster manager and the executors.

The driver runs my main program and creates the SparkSession. It turns my code into a DAG, splits it into stages and tasks, and schedules them. The cluster manager, like YARN or Kubernetes, allocates CPU and memory for the executors. The executors are the worker processes that run the tasks on partitions of data, cache data, and send results back to the driver.

So when I submit a job, the driver plans the work, the cluster manager provides the resources, and the executors do the actual processing in parallel.

</details>

## Q1. Driver vs Executor

| Driver                                          | Executor                                     |
| ----------------------------------------------- | -------------------------------------------- |
| One per application – the "brain"               | Many per application – the "workers"         |
| Runs your main program, creates `SparkSession`  | Runs the tasks on partitions of data         |
| Builds the DAG, schedules tasks                 | Stores cached data                           |
| Collects results of actions like `collect()`    | Sends results back to the driver             |

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the driver is the brain of a Spark application and the executors are the workers.

There is only one driver per application. It runs my main program, creates the `SparkSession`, builds the DAG, schedules the tasks, and collects the results of actions like `collect()`. There are many executors, and they run the tasks on partitions of data, store cached data, and send results back to the driver.

In practice, this difference helps me debug memory issues. If I call `collect()` or `toPandas()` on a big DataFrame, the driver can run out of memory, so I write results to storage instead. If one partition is too big, an executor runs out of memory, so I look at partitioning and skew.

So the driver plans the work, and the executors do the work.

</details>

---

## Q2. What is the Cluster Manager?

It **allocates resources** (CPU, memory) for executors. Examples: **YARN** (EMR, Hadoop), **Kubernetes**, Spark **Standalone**. In AWS Glue and Databricks it's managed for you.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the cluster manager is the component that allocates resources, like CPU and memory, for the executors of a Spark application.

When the driver starts, it asks the cluster manager for executors, and the cluster manager launches them on the worker nodes. Common examples are YARN on EMR or Hadoop, Kubernetes, and Spark's own Standalone mode.

On managed platforms like AWS Glue or Databricks, the cluster manager is handled for me, so I mainly focus on choosing the right worker type and the number of workers.

So the cluster manager is basically the resource manager between my Spark application and the machines.

</details>

---

## Q3. SparkSession vs SparkContext

- **SparkSession** – the single entry point since Spark 2.0 (DataFrames, SQL, reading data).
- **SparkContext** – the older, lower-level entry point (RDDs). Still available as `spark.sparkContext`.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, SparkSession is the single, modern entry point to Spark, and SparkContext is the older, lower-level entry point.

Since Spark 2.0, SparkSession gives me everything in one place, like creating DataFrames, running SQL, and reading or writing data. SparkContext was mainly used for working with RDDs, and it is still available inside the session as `spark.sparkContext`.

In my day-to-day work, I always start with a SparkSession, and I only use SparkContext for low-level things, like setting a checkpoint directory.

So SparkSession is what I use, and SparkContext still sits underneath it.

</details>

---

## Q4. Job vs Stage vs Task

| Term      | What it is                                                                 |
| --------- | -------------------------------------------------------------------------- |
| **Job**   | Created by each **action** (`count`, `write`, `collect`)                   |
| **Stage** | A part of the job; a new stage starts at every **shuffle** (wide transformation) |
| **Task**  | The smallest unit – **one task per partition** in a stage, runs on one core |

**Example:** `df.filter(...).groupBy("city").count().show()`
→ 1 job → 2 stages (before and after the `groupBy` shuffle) → in each stage, one task per partition.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, job, stage and task are the three levels at which Spark breaks down the work.

A job is created every time I call an action, like `count`, `write` or `collect`. Each job is split into stages, and a new stage starts at every shuffle, which happens with wide transformations like `groupBy` or a join. Each stage is then split into tasks, one task per partition, and each task runs on one core.

For example, if I filter, group by city, count and show, that is one job with two stages, before and after the `groupBy` shuffle, and each stage runs one task per partition.

This is very useful in the Spark UI, because I can drill down from the slow job to the slow stage, and then to the slow task.

</details>

---

## Q5. What is a DAG?

A **Directed Acyclic Graph** – the plan of all the steps Spark needs to produce the result. Spark builds it from your transformations, optimises it, and splits it into stages at shuffle boundaries. You can see it in the **Spark UI**.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a DAG, or Directed Acyclic Graph, is the plan of all the steps Spark needs to produce the final result.

As I write transformations, Spark does not run them. It records them as a graph, where each step depends on the previous ones and there are no loops. When an action is called, Spark optimises this graph and splits it into stages at the shuffle boundaries.

When I debug a job, I open the DAG view in the Spark UI to see where the shuffles happen and which stage takes the most time.

So the DAG is what lets Spark see the whole pipeline and optimise it before running anything.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, lazy evaluation means Spark does not execute transformations immediately. It only records them in a plan, and the real work starts when an action is called.

For example, if I write a filter and then a select, nothing runs yet. Only when I call `show()`, `count()` or `write`, Spark looks at the full plan, optimises it, and then executes it.

The benefit is optimisation. Because Spark sees all the steps first, it can combine steps, push filters down to the source, and read only the columns I actually need.

One thing I keep in mind is that every action runs the plan again from the start, so if I reuse an expensive DataFrame many times, I cache it.

</details>

---

## Q2. Transformations vs Actions

| Transformations (lazy, return a new DataFrame) | Actions (trigger execution, return a result) |
| ---------------------------------------------- | -------------------------------------------- |
| `select`, `filter` / `where`, `withColumn`     | `show()`, `count()`, `collect()`             |
| `groupBy().agg()`, `join`, `union`             | `take(n)`, `first()`, `head()`               |
| `orderBy`, `distinct`, `dropDuplicates`        | `write...save()`, `foreach()`                |
| `repartition`, `coalesce`                      | `toPandas()`                                 |

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the key difference is that transformations are lazy and return a new DataFrame, while actions trigger execution and return a result.

Transformations are things like `select`, `filter`, `withColumn`, `join`, `groupBy().agg()` and `repartition`. They only add steps to the plan. Actions are things like `show()`, `count()`, `collect()`, `take()` and `write`, and they make Spark actually run a job.

In practice, I chain my transformations to build the pipeline and keep actions to a minimum, ideally just the final write, because every action starts a new job. I also avoid `collect()` on big data, because it brings everything to the driver.

So transformations describe what to do, and actions tell Spark to do it now.

</details>

---

## Q3. Narrow vs Wide transformations

| Narrow                                         | Wide                                              |
| ---------------------------------------------- | ------------------------------------------------- |
| Each output partition needs data from **one** input partition | Needs data from **many** partitions        |
| **No shuffle** – fast                          | Causes a **shuffle** – data moves across the network |
| `select`, `filter`, `withColumn`, `union`, `map` | `groupBy`, `join` (non-broadcast), `distinct`, `orderBy`, `repartition` |

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the key difference is that a narrow transformation does not need a shuffle, while a wide transformation does.

In a narrow transformation, like `select`, `filter` or `withColumn`, each output partition is built from just one input partition, so the work happens locally and is fast. In a wide transformation, like `groupBy`, a non-broadcast join, `distinct` or `orderBy`, rows with the same key must come together from many partitions, so Spark shuffles data across the network.

Wide transformations are also where Spark starts a new stage. So when I tune a job, I filter and select only the needed columns before the wide steps, and I use broadcast joins where possible so the big table is not shuffled.

</details>

---

## Q4. What is a shuffle? Why is it expensive?

A shuffle **redistributes data across executors** so rows with the same key end up together (needed for `groupBy`, `join`, `orderBy`).

**Expensive because:** data is written to disk, sent over the network, and read back. Reducing shuffles is the #1 performance tip.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a shuffle is when Spark redistributes data across executors so that all rows with the same key end up together. It is needed for operations like `groupBy`, `join` and `orderBy`.

It is expensive because the data is written to disk, sent over the network, and then read back on the other side. It also creates a new stage in the job.

That is why reducing shuffles is my first performance tip. I filter early and select only the needed columns before a shuffle, broadcast small tables in joins, tune `spark.sql.shuffle.partitions`, and let AQE merge small shuffle partitions.

In the execution plan, I look for `Exchange` nodes, because each one is a shuffle.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, an RDD is a low-level distributed collection of objects, a DataFrame is a distributed table with named columns and a schema, and a Dataset is a typed DataFrame.

The big difference is optimisation. RDDs have no schema, so Spark cannot optimise them. DataFrames and Datasets have a schema, so the Catalyst optimizer can rewrite the plan, for example pushing filters down and pruning columns, and the Tungsten engine runs it efficiently. Datasets add compile-time type safety, but they are only available in Scala and Java.

So in PySpark I use DataFrames for almost everything, because they are much faster and easier to work with. I would use RDDs only for very low-level or unstructured processing.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, I define an explicit schema instead of using `inferSchema` because it is both faster and safer.

With `inferSchema=True`, Spark has to read the data an extra time just to guess the column types, which is slow on big files. The guess can also be wrong, for example an ID with leading zeros can become an integer and lose those zeros.

So in production pipelines, I define the schema with `StructType` and `StructField` and pass it while reading. This gives me fixed, correct data types, and it also works like a contract, so if the source changes unexpectedly, I catch it early.

I only use `inferSchema` for quick exploration, not in real pipelines.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, Spark gives three read modes to handle bad or corrupt records: `PERMISSIVE`, `DROPMALFORMED` and `FAILFAST`.

`PERMISSIVE` is the default. It keeps the row, sets the bad fields to null, and can store the raw line in a `_corrupt_record` column. `DROPMALFORMED` silently drops the bad rows, and `FAILFAST` fails the job on the first bad row.

In real pipelines, I prefer `PERMISSIVE` with a corrupt record column added to my schema. First I cache the DataFrame, then I split it into good rows and bad rows. The good rows continue through the pipeline, and the bad rows go to a quarantine location, so they can be checked and reprocessed later.

This way I don't lose data silently, and one bad row does not stop the whole load.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the save mode decides what Spark does when data already exists at the target location.

The default is `error`, or `errorifexists`, which fails the write. `overwrite` replaces the existing data, `append` adds new data, and `ignore` does nothing if data is already there.

In real jobs, I use `append` for incremental loads and `overwrite` for full refreshes. When the table is partitioned, I set `spark.sql.sources.partitionOverwriteMode` to `dynamic`, so an overwrite replaces only the partitions I am writing, like today's date, instead of wiping the whole table.

I am always careful with `overwrite`, because using it on the wrong path can delete a lot of data.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, file formats are mainly row-based, like CSV, JSON and Avro, or columnar, like Parquet and ORC.

CSV and JSON are text formats, so they are simple but big and slow, and CSV has no data types. Parquet is my default choice because it is columnar, compressed and typed, and it supports column pruning and predicate pushdown, so Spark reads much less data. ORC is similar and common in Hive. Avro is row-based and binary, and it is good for streaming and Kafka because it handles schema evolution well.

In practice, I land raw data in whatever format the source gives, and convert it to Parquet or Delta for the processed layers. I choose Delta when I need ACID transactions, MERGE or time travel.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, handling nulls is a basic data quality step, and Spark gives a few simple ways to do it.

I can drop rows with `na.drop()`, either when any column is null or only when key columns like `student_id` are null. I can fill default values with `na.fill()`, for example Unknown for a name or 0 for an amount. And I can use `coalesce` to pick the first non-null value from a list of columns.

In real pipelines, I decide based on the business meaning. Rows with a null primary key usually go to a quarantine table, while optional fields can get a default value. I also watch for null join keys, because they never match in a join and they often cause skew.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, aggregation means grouping rows by one or more columns and calculating summary values, like sum, average, count or max, for each group.

In PySpark I use `groupBy` followed by `agg`, and I give each result a clear alias. I can also use `pivot` to turn long data into wide data, for example months as columns. Since `groupBy` is a wide transformation, it causes a shuffle, so I filter and select only the needed columns before aggregating.

A common follow-up is `countDistinct` versus `approx_count_distinct`. An exact distinct count needs a big shuffle, while `approx_count_distinct` is much faster on huge data with a small error. I use the approximate one for dashboards, but never for finance numbers.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, Spark supports all the standard SQL joins, plus two very useful special ones, left semi and left anti.

Inner gives only matching rows, left keeps all left rows with nulls where there is no match, right is the opposite, and full outer keeps all rows from both sides. Left semi returns the left rows that have a match, like `WHERE EXISTS`, and left anti returns the left rows that don't have a match, like `WHERE NOT EXISTS`. A cross join gives every combination, so I use it very carefully.

In real work, `left_anti` is my go-to for reconciliation, for example finding records that are in the source but missing in the target. And I use `left_semi` when I only want to filter one table by another without bringing in extra columns.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, Spark mainly uses three join strategies: broadcast hash join, sort-merge join and shuffle hash join.

Broadcast hash join is used when one side is small, 10 MB or less by default. Spark copies the small table to every executor, so there is no shuffle and it is the fastest. Sort-merge join is the default for joining two large tables, where both sides are shuffled and sorted on the join key and then merged. Shuffle hash join is used when one side is medium-sized and fits in memory per partition.

When a join is slow, I check `explain()` to see which strategy Spark picked. If one side is small enough, I force a broadcast, and with AQE on, Spark can also switch a sort-merge join to a broadcast join at runtime.

</details>

---

## Q4. What is a broadcast join?

Spark **sends a copy of the small table to every executor**, so the big table can be joined where it is – **no shuffle of the big table**.

```python
from pyspark.sql.functions import broadcast

orders.join(broadcast(countries), on="country_code", how="left")
```

- Automatic when a table is under `spark.sql.autoBroadcastJoinThreshold` (default **10 MB**).
- Don't broadcast big tables – it can cause **driver / executor out-of-memory**.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a broadcast join is when Spark sends a full copy of the small table to every executor, so the big table can be joined where it already is, without shuffling it.

Spark does this automatically when a table is smaller than `spark.sql.autoBroadcastJoinThreshold`, which is 10 MB by default, and I can also force it with the `broadcast()` hint.

A typical example is joining a huge orders table with a small country or product lookup table. Broadcasting the lookup removes the shuffle of the big table and makes the join much faster.

But I never broadcast a big table, because the copy has to fit in memory on the driver and on every executor, and it can cause out-of-memory errors.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a window function calculates a value for each row using a group of related rows, but unlike `groupBy`, it does not collapse the rows.

I define a window with `partitionBy` to group the rows and `orderBy` to sort them inside each group, and then apply a function over it. `row_number` gives a unique sequence, `rank` gives the same rank to ties but leaves gaps, and `dense_rank` gives the same rank to ties without gaps. `lag` and `lead` let me compare a row with the previous or next row, and with `rowsBetween` I can calculate running totals and moving averages.

In real pipelines I use them a lot, for example `row_number` to keep only the latest record per key, `lag` for month-over-month growth, and running sums for cumulative revenue.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a UDF, or User Defined Function, is my own Python function that I apply to a column when there is no built-in function for the logic.

The problem is performance. A Python UDF is a black box for the Catalyst optimizer, so Spark cannot optimise around it, and every row has to be sent from the JVM to Python and back, which is very slow on big data.

So I follow an order of preference. First I try built-in functions, like `when`, `concat` or `regexp_replace`, because they stay inside the JVM. If I really need custom logic, I use a Pandas UDF, which works on batches using Apache Arrow and is much faster. A plain Python UDF is my last resort.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, Spark SQL lets me run normal SQL queries on DataFrames by registering them as temporary views.

Both SQL and DataFrame code go through the same Catalyst optimizer and produce the same plan, so there is no performance difference. I choose whichever is more readable for the logic, and SQL is often easier to share with analysts.

A temp view is visible only in the current SparkSession, while a global temp view is shared across sessions in the same application.

</details>

---

# 11. Partitioning

## Q1. What is a partition?

A **chunk of the data** that one task processes on one core. More partitions → more parallelism, but too many tiny partitions → overhead.

```python
df.rdd.getNumPartitions()
```

**Rule of thumb:** aim for partitions of about **100–200 MB**, and at least 2–3× as many partitions as total cores.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a partition is a chunk of the data, and one task processes one partition on one core.

So partitions decide parallelism. More partitions means more tasks can run in parallel, but too many tiny partitions add scheduling overhead, and too few large partitions leave cores idle and can cause memory errors.

As a rule of thumb, I aim for partitions of around 100 to 200 MB, and at least two to three times as many partitions as the total number of cores. I check the count with `getNumPartitions()`, and adjust it with `repartition`, `coalesce` or the shuffle partitions setting.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the key difference is that `repartition` does a full shuffle and can increase or decrease partitions, while `coalesce` avoids a full shuffle and can only decrease them.

Because `repartition` reshuffles everything, it gives evenly sized partitions, and I can also partition by a column. `coalesce` just merges existing partitions, so it is cheaper, but the partitions can be uneven.

So I use `repartition` when I need more parallelism or an even spread by a key before a heavy join, or to help with skew. I use `coalesce` at the end of a job to reduce the number of output files before writing.

</details>

---

## Q3. `spark.sql.shuffle.partitions`

The number of partitions created **after a shuffle** (joins, groupBy). Default **200**.

- Small data → 200 is too many (tiny tasks) → lower it.
- Huge data → raise it.
- With **AQE** on (default in Spark 3.2+), Spark **automatically merges** small shuffle partitions.

```python
spark.conf.set("spark.sql.shuffle.partitions", "400")
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, `spark.sql.shuffle.partitions` controls how many partitions Spark creates after a shuffle, like after a join or a `groupBy`. The default is 200.

The default does not suit every job. For small data, 200 partitions create many tiny tasks, so I lower it. For huge data, 200 partitions can be too big each, so I raise it.

With AQE, which is on by default since Spark 3.2, Spark automatically merges small shuffle partitions at runtime, so this tuning matters less than before. But for very large jobs, I still set a sensible starting value based on the data size.

</details>

---

## Q4. `partitionBy` on write (disk partitioning)

```python
df.write.partitionBy("year", "month").parquet("s3://bucket/sales/")
# s3://bucket/sales/year=2026/month=12/part-0000.parquet
```

Queries with `WHERE year = 2026 AND month = 12` read **only that folder** → **partition pruning**.

**Choose partition columns with low cardinality** (year, month, country). Partitioning by `customer_id` creates millions of tiny folders – very bad.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, `partitionBy` on write splits the output into folders on disk based on column values, for example one folder per year and month.

The main benefit is partition pruning. When a query filters on those columns, like year 2026 and month 12, Spark reads only that folder and skips the rest, which saves a lot of time and cost on S3.

The key is choosing the right columns. I pick low-cardinality columns that are commonly used in filters, like year, month or country. I never partition by a high-cardinality column like `customer_id`, because that creates millions of tiny folders and files, which makes reads very slow.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, bucketing pre-shuffles data into a fixed number of buckets based on the hash of a column and saves it as a table, so later joins or aggregations on that column can avoid a shuffle.

The difference from `partitionBy` is that partitioning creates a folder per value and helps filtering on low-cardinality columns, while bucketing creates a fixed number of files and helps joins on high-cardinality keys like `student_id`.

I would use bucketing when the same large tables are joined again and again on the same key. I pay the shuffle cost once while writing, and every later join on that key becomes cheaper. Ideally both tables are bucketed on the same key with the same number of buckets.

</details>

---

## Q6. The small files problem

Thousands of tiny files (KBs each) make reads slow – each file has overhead to open and list (especially on S3).

**Causes:** too many partitions on write, streaming micro-batches, over-partitioning.
**Fixes:** `coalesce` / `repartition` before writing, sensible `partitionBy`, periodic **compaction** (Delta `OPTIMIZE`), AQE.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the small files problem is when a table is made up of thousands of tiny files, just a few KB each, which makes reads very slow.

Each file has an overhead to list and open, especially on S3, so Spark spends more time managing files than reading data. It usually happens because of too many partitions at write time, streaming micro-batches, or over-partitioning.

To fix it, I reduce partitions with `coalesce` or `repartition` before writing, choose sensible `partitionBy` columns, and run periodic compaction, for example Delta `OPTIMIZE`. AQE also helps by merging small shuffle partitions.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, both `cache()` and `persist()` store a DataFrame so later actions reuse it instead of recomputing it. The difference is that `cache()` uses the default storage level, while `persist()` lets me choose the storage level.

For a DataFrame, `cache()` keeps the data in memory and spills to disk if needed. With `persist()`, I can choose options like `MEMORY_ONLY`, `MEMORY_AND_DISK`, `DISK_ONLY`, or the replicated versions.

I cache a DataFrame when it is expensive to compute and used more than once, for example a cleaned dataset that feeds several aggregations and a write. Caching is lazy, so I trigger it with an action like `count()`, and I call `unpersist()` when I am done. I don't cache data that is used only once or that is bigger than the cluster memory.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, speeding up a Spark job is mostly about reading less data, shuffling less data, and keeping the work evenly spread.

First, I filter early and select only the columns I need, and I use Parquet or Delta so Spark can do column pruning, predicate pushdown and partition pruning. Then I reduce shuffles, for example by broadcasting small tables in joins, and I right-size `spark.sql.shuffle.partitions`.

I also keep AQE enabled and fix data skew with AQE or salting, because one huge partition makes the whole stage wait. I replace Python UDFs with built-in functions, cache DataFrames that are reused, define schemas instead of using `inferSchema`, and avoid `collect()` or `toPandas()` on big data.

And before changing anything, I check the Spark UI to see where the time is really going.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, AQE, or Adaptive Query Execution, means Spark re-optimises the query plan while the job is running, using real statistics from the stages that have already completed. It is on by default since Spark 3.2.

It does three main things. It coalesces many small shuffle partitions into fewer ones. It can switch a sort-merge join to a broadcast join if one side turns out to be small. And it handles skew joins by splitting oversized partitions into smaller ones.

In practice, I keep AQE and skew join handling enabled, and it removes a lot of manual tuning of shuffle partitions. But it is not magic, so for heavy skew I still check the Spark UI and use salting if needed.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, data skew means the data is unevenly spread across keys, for example 80 percent of orders coming from one city. That key's partition becomes huge, so one task runs for hours while the others finished long ago.

I spot it in the Spark UI. In the slow stage, one task takes much longer and processes far more data than the rest.

To fix it, first I make sure AQE skew join handling is enabled, which splits the oversized partitions automatically. If the other table is small, I broadcast it so the big side is not shuffled. If skew is still a problem, I use salting: I add a random salt number to the hot key in the big table and copy the small table once for each salt value, so every sub-key still finds its match and the work spreads across many tasks. I also check for null keys, because they often cause skew, and handle them separately.

</details>

---

## Q4. Predicate pushdown, column pruning, partition pruning

| Term                 | Meaning                                                           |
| -------------------- | ----------------------------------------------------------------- |
| **Predicate pushdown** | Apply filters **at the source** (Parquet row groups, JDBC `WHERE`) so less data is read |
| **Column pruning**   | Read **only the columns** the query needs (works with columnar formats) |
| **Partition pruning**| Skip whole **folders / partitions** that don't match the filter   |

Check with `df.explain()` – look for `PushedFilters` and `PartitionFilters`.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, these are three ways Spark avoids reading data it does not need.

Predicate pushdown means applying filters at the source, for example skipping Parquet row groups or sending a `WHERE` clause to a JDBC database. Column pruning means reading only the columns the query uses, which works with columnar formats like Parquet. Partition pruning means skipping whole folders or partitions that don't match the filter, like reading only one month's folder.

To get these benefits, I store data in Parquet or Delta, partition it by the common filter columns, and apply filters and selects early. Then I confirm it with `df.explain()` by looking for `PushedFilters` and `PartitionFilters` in the plan.

</details>

---

## Q5. How do you read an execution plan?

```python
df.explain()            # physical plan
df.explain("formatted") # readable version
```

Look for: `Exchange` (= shuffle), `BroadcastHashJoin` vs `SortMergeJoin`, `PushedFilters`, `PartitionFilters`.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the execution plan shows how Spark will actually run my query, and I read it with `df.explain()`, or the formatted version, which is easier to read.

I look for a few key things. `Exchange` means a shuffle, so I check how many there are and where. For joins, I check whether Spark chose a `BroadcastHashJoin` or a `SortMergeJoin`. And I look at `PushedFilters` and `PartitionFilters` to confirm that filters are pushed to the source and partitions are pruned.

For example, if I expected a broadcast join but see a sort-merge join, or my date filter is missing from `PartitionFilters`, I know exactly where to fix the query.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the difference is where the memory runs out. Driver OOM happens when too much data is brought to the driver, while executor OOM happens when the data a task handles is too big for the executor.

Driver OOM is usually caused by `collect()` or `toPandas()` on large data, broadcasting a big table, or listing too many small files. To fix it, I avoid collect, write results to storage instead, and raise `spark.driver.memory` only if really needed.

Executor OOM is usually caused by a very large partition because of skew or too few partitions, heavy joins or aggregations, or caching too much. To fix it, I increase the number of partitions, fix skew, avoid big broadcasts, and only then raise `spark.executor.memory`.

</details>

---

## Q2. How is Spark fault tolerant?

Through **lineage**. Spark remembers **how** each partition was built (the chain of transformations). If an executor dies, Spark **recomputes only the lost partitions** from the source using that lineage – no need to restart the whole job.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, Spark is fault tolerant mainly through lineage.

Spark remembers how each partition was built, meaning the full chain of transformations from the source. If an executor dies and some partitions are lost, Spark does not restart the whole job. It recomputes only the lost partitions from the source using that lineage.

For very long lineages, like in iterative jobs, I can use checkpointing to save the data to reliable storage and cut the lineage. And in streaming, I always set a checkpoint location, so the query can restart from where it stopped.

</details>

---

## Q3. What is checkpointing?

Saving a DataFrame to **reliable storage and cutting its lineage**. Used when lineage becomes very long (iterative jobs) and in **streaming** to store progress (offsets and state) so a restarted query continues where it stopped.

```python
spark.sparkContext.setCheckpointDir("s3://bucket/checkpoints/")
df = df.checkpoint()
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, checkpointing means saving a DataFrame to reliable storage, like S3, and cutting its lineage.

Normally Spark keeps the full chain of transformations so it can recompute data after a failure. In iterative jobs, this lineage can become very long, which makes planning and recovery expensive. A checkpoint writes the data out once, so Spark can start from that saved copy instead of the original source.

In Structured Streaming, checkpointing is even more important. I always set a `checkpointLocation`, which stores the offsets and state, so if the query restarts, it continues exactly where it stopped.

The difference from caching is that a cache is temporary and keeps the lineage, while a checkpoint is saved reliably and cuts the lineage.

</details>

---

## Q4. `collect()` vs `take()` vs `show()`

- `collect()` – brings **all** rows to the driver → dangerous on big data.
- `take(n)` / `limit(n)` – only `n` rows.
- `show(n)` – prints `n` rows (20 by default).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the difference is how much data comes back to the driver.

`collect()` brings all the rows to the driver, which is dangerous on big data because it can cause a driver out-of-memory error. `take(n)` brings back only n rows, and `show(n)` just prints n rows, 20 by default.

In practice, I use `show()` for a quick look while developing, `take()` or `limit()` when I need a few rows in my code, and `collect()` only when I am sure the result is very small, like a single aggregated value. For large results, I write them to storage instead.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, Structured Streaming is Spark's streaming engine, where I write the same DataFrame code as batch, and Spark runs it continuously on new data in micro-batches.

I read with `readStream`, for example from a Kafka topic, parse the JSON value with a schema, apply my transformations, and write with `writeStream` to a sink like Parquet or Delta. I set a trigger, like every one minute, an output mode like `append`, and always a checkpoint location.

The big advantage is that I reuse the same logic and skills for both batch and streaming. And because of the checkpoint, Spark tracks the progress, so a restarted query continues where it stopped.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the key streaming concepts are micro-batches, triggers, checkpoints, output modes and watermarks.

Spark processes new data in small micro-batches, and the trigger decides how often, for example every minute, or `availableNow` to process whatever is there and then stop. The checkpoint saves offsets and state, so a restart continues exactly where it stopped. The output mode decides what is written: `append` for new rows only, `update` for changed rows, and `complete` for the whole result.

A watermark tells Spark how long to wait for late events before finalising a time window, for example accepting events up to 15 minutes late. And exactly-once processing comes from checkpoints, a replayable source like Kafka, and an idempotent sink.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, Delta Lake is an open-source storage layer on top of Parquet that adds a transaction log, the `_delta_log` folder, to give a data lake database-like features.

Because of the transaction log, I get ACID transactions, so readers never see half-written data. I can run MERGE, UPDATE and DELETE on files in S3, which makes upserts and SCD much easier. It also gives time travel to query older versions, schema enforcement to reject writes with the wrong schema, schema evolution to add new columns safely, and OPTIMIZE and Z-ORDER to compact small files and speed up filters.

So I use Delta for the curated layers where I need reliable updates, auditability and good performance, instead of plain Parquet.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, an upsert means updating a record if it already exists and inserting it if it is new, and in Delta Lake I do this with MERGE.

I load the target as a Delta table and merge the incoming data on the business key, like `student_id`. When a match is found, I update the row, and when there is no match, I insert it. All of this happens as one atomic transaction.

The big benefit is that it is idempotent. If the same batch is processed twice, for example after a retry, the result is the same and no duplicates are created. I also make sure the incoming batch has only one row per key, because MERGE fails if several source rows match the same target row.

</details>

---

## Q3. Time travel

```python
spark.read.format("delta").option("versionAsOf", 5).load(path)
spark.read.format("delta").option("timestampAsOf", "2026-12-01").load(path)
```

**Use:** audit, debugging, rolling back a bad load.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, time travel in Delta Lake lets me query an older version of a table, either by version number or by timestamp.

It works because the transaction log records every change, so Spark can rebuild how the table looked at an earlier version, as long as those old files have not been cleaned up.

I use it mainly for three things: auditing what the data looked like at a point in time, debugging by comparing today's data with an earlier version, and rolling back after a bad load. For example, if a job writes wrong data, I can read the previous version and restore the table from it.

</details>

---

# 17. AWS Glue with PySpark

## Q1. What is AWS Glue?

A **serverless Spark service** on AWS – you write PySpark, AWS runs the cluster. It also has the **Glue Data Catalog** (table metadata), **Crawlers** (discover schemas), and **job scheduling / triggers**.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, AWS Glue is a serverless Spark service on AWS. I write the PySpark code, and AWS runs and manages the cluster, so I don't manage any servers.

Apart from running jobs, Glue has the Data Catalog, which stores table metadata, Crawlers, which discover schemas from the data, and triggers and scheduling to run jobs automatically.

In a typical pipeline, I use the Data Catalog to define tables on raw data in S3, a Glue PySpark job to clean and transform it, and then I write the result back to S3 in Parquet, ready for analytics. Since it is serverless, I pay only for the DPU-hours the job uses.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the key difference is that a DynamicFrame is Glue's own structure where the schema can differ per record, while a Spark DataFrame has one fixed schema.

DynamicFrames are good for messy or inconsistent data, for example a column that is sometimes a string and sometimes a number, which I can fix with `resolveChoice`. They also integrate with the Glue Data Catalog and Glue-specific transforms. DataFrames give me the full Spark API with many more functions.

So my common practice is to read the data as a DynamicFrame from the catalog, convert it to a DataFrame with `toDF()` for the complex transformations, and convert it back to a DynamicFrame to write it out.

</details>

---

## Q3. Glue job bookmarks

Bookmarks **remember which data was already processed** (S3 files, JDBC rows), so the next run processes only **new data** – built-in incremental loading. Requires `transformation_ctx` on sources and `job.commit()` at the end.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, Glue job bookmarks remember which data has already been processed, so the next run processes only the new data. It is built-in incremental loading.

For S3 sources it tracks which files were already read, and for JDBC sources it tracks which rows were already read, so old data is skipped automatically.

To make it work, I enable bookmarks on the job, give each source a `transformation_ctx`, and call `job.commit()` at the end of the script. The commit is important, because the bookmark is saved only when the job reaches that point, so if a run fails, the next run picks up the same data again instead of skipping it.

</details>

---

## Q4. Glue worker types and cost

- **G.1X** – 1 DPU (4 vCPU, 16 GB) per worker – general ETL.
- **G.2X** – 2 DPU (8 vCPU, 32 GB) – memory-heavy jobs.
- Cost = **DPU-hours**, so right-sizing workers directly cuts cost. Enable **auto scaling** so Glue adds / removes workers as needed.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, Glue worker types decide how much CPU and memory each worker gets, and the cost is based on DPU-hours.

G.1X gives 1 DPU per worker, which is 4 vCPU and 16 GB memory, and it is good for general ETL. G.2X gives 2 DPU, with 8 vCPU and 32 GB, and I use it for memory-heavy jobs, like large joins or when I see out-of-memory errors.

Since I pay for DPU-hours, right-sizing the workers directly cuts the cost. I start with G.1X, check the job metrics, and move to G.2X only if needed. I also enable auto scaling, so Glue adds or removes workers based on the actual load.

</details>

---

## Q5. Pushdown predicate in Glue

Read only certain partitions from the Data Catalog:

```python
dyf = glueContext.create_dynamic_frame.from_catalog(
    database="raw", table_name="sales",
    push_down_predicate="year == '2026' and month == '12'",
)
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a pushdown predicate in Glue lets me read only the partitions I need from a Data Catalog table, instead of reading the whole table and filtering later.

When I create the DynamicFrame from the catalog, I pass a `push_down_predicate`, like year equals 2026 and month equals 12. Glue applies this filter on the partition columns, so it only reads the files in the matching folders.

This saves a lot of time and DPU cost on large partitioned tables in S3, so I use it in any job that processes a specific date range or only the latest partitions.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the right way to keep only the latest record per key is a window function with `row_number`.

First I would define a window partitioned by `student_id` and ordered by `updated_at` in descending order. Then I add a `row_number` column over that window, so the latest record of each student gets the number 1. Finally I filter where the row number is 1 and drop the helper column.

I don't use `dropDuplicates` on `student_id` here, because it keeps an arbitrary row, and I can't control which one survives. The window function guarantees I keep the latest one.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, an incremental load with a watermark means processing only the rows that changed since the last successful run.

First I would read the last watermark value for this pipeline from a control table, which is the maximum `updated_at` from the previous run. Then I read the source and keep only rows where `updated_at` is greater than that watermark. Next I validate the data, keep the latest record per key, and MERGE it into the Delta target, so a rerun does not create duplicates.

Finally, only after the load succeeds, I update the control table with the new maximum `updated_at`. If the job fails in the middle, the watermark does not move, so the next run simply picks up the same data again.

</details>

---

## Scenario 3: The job is slow – how do you debug it?

1. Open the **Spark UI** → find the slowest **stage**.
2. Check its tasks: is one task much slower? → **skew**. Huge shuffle read / write? → too many shuffles.
3. Check **spill to disk** → partitions too large / not enough memory.
4. Run `df.explain()` → are filters pushed down? Is the join broadcast or sort-merge?
5. Fix: filter early, broadcast small tables, fix skew, tune partitions, enable AQE, use Parquet, remove UDFs.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, debugging a slow job should start with evidence, not guessing, so I always begin with the Spark UI.

First I would find the slowest stage. Then I look at its tasks. If one task is much slower than the others, that is skew. If there is a huge shuffle read or write, there are too many shuffles. If I see spill to disk, the partitions are too large or there is not enough memory.

Next I run `df.explain()` to check whether filters are pushed down and whether the join is a broadcast or a sort-merge join.

Finally I apply the matching fix: filter early, broadcast small tables, fix skew, tune partitions, enable AQE, use Parquet, and replace UDFs with built-in functions.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, this is a reconciliation problem, and my goal is to find exactly which 10,000 rows are missing and why.

First I would do a `left_anti` join from the source to the target on the business key, like `txn_id`, which gives me the rows that are in the source but not in the target. I count them and look at some samples.

Then I check the reason: were they rejected by validation, removed as duplicates, filtered out by a business rule, or did they fail to load?

Finally, I also compare totals on both sides, like the row count and the sum of the amount, so I can confirm the numbers match once the missing rows are explained.

</details>

---

## Scenario 5: SCD Type 2 in PySpark – explain the approach

(SCD concept: [Data_Management_Interview_QA.md → SCD](Data_Management_Interview_QA.md#5-how-do-you-manage-historical-data).)

1. Read the **current** rows of the dimension (`is_current = true`) and the **incoming** data.
2. Join them on the business key (`customer_id`).
3. **New keys** (not in dimension) → insert with `start_date = today`, `end_date = null`, `is_current = true`.
4. **Changed rows** (tracked column like `city` differs) → **expire** the old row (`end_date = today - 1`, `is_current = false`) **and insert** a new current row.
5. **Unchanged rows** → keep as they are.
6. Union everything with the historical rows and write back – or, with **Delta Lake**, do steps 3–4 in a single **MERGE**.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, SCD Type 2 keeps full history by expiring the old version of a record and inserting a new version whenever a tracked attribute changes.

First I would read the current rows of the dimension, where `is_current` is true, along with the incoming data, and join them on the business key, like `customer_id`. For new keys, I insert a row with start date as today, end date as null, and `is_current` as true. For changed rows, where a tracked column like city is different, I expire the old row by setting its end date and `is_current` to false, and insert a new current row. Unchanged rows stay as they are.

Finally I union everything with the historical rows and write it back. With Delta Lake, I can do the expire and insert steps in a single MERGE.

</details>

---

## Scenario 6: Too many small files in S3

Before writing, reduce partitions with `coalesce(n)` (or `repartition` by the partition column so each folder gets a few files), avoid over-partitioning, and run **compaction** periodically (Delta `OPTIMIZE`). Target file size ~128 MB – 1 GB.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, too many small files usually come from writing with too many partitions, so the fix is to control the number of files at write time and compact regularly.

First I would reduce the partitions before writing, using `coalesce`, or `repartition` by the partition column so each folder gets only a few files. Then I make sure I am not over-partitioning, for example by partitioning on a high-cardinality column.

Finally, for tables that keep getting small files, like streaming outputs, I run periodic compaction, such as Delta `OPTIMIZE`. My target is files of roughly 128 MB to 1 GB.

</details>

---

## Scenario 7: Job fails with "Container killed – exceeding memory limits"

Executor is out of memory. Check the Spark UI for **skew** or huge partitions. Fixes: increase `spark.sql.shuffle.partitions` / repartition, fix skew (salting / AQE), avoid broadcasting large tables, don't cache unnecessarily, increase `spark.executor.memory` or `memoryOverhead`, or use bigger workers (Glue **G.2X**).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, this error means an executor used more memory than its container allowed, so it is an executor out-of-memory problem.

First I would check the Spark UI for skew or very large partitions, because one huge partition is the most common cause. Then I fix that cause: increase `spark.sql.shuffle.partitions` or repartition so each partition is smaller, fix skew with salting or AQE, avoid broadcasting large tables, and remove unnecessary caching.

Finally, if it is still needed, I increase `spark.executor.memory` or `memoryOverhead`, or move to bigger workers, like G.2X in Glue. I prefer fixing the data distribution first, because adding memory alone only hides the problem and increases the cost.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, word count is a split, explode and group-by problem.

First I read the file as text, so each line is one row. Then I lowercase the line, split it on whitespace, and explode the array so each word becomes its own row. I filter out empty strings, group by word, count, and order by the count in descending order.

</details>

## Q2. Top 3 earners in each department

```python
w = Window.partitionBy("department").orderBy(F.col("salary").desc())

top3 = (emp.withColumn("rnk", F.dense_rank().over(w))
           .filter(F.col("rnk") <= 3))
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, top N per group is a window function problem.

I define a window partitioned by department and ordered by salary in descending order, add a `dense_rank` over it, and keep the rows where the rank is 3 or less. I use `dense_rank` so employees with the same salary get the same rank and are all included. If the interviewer wants exactly three people per department, I would use `row_number` instead.

</details>

## Q3. Second highest salary

```python
w = Window.orderBy(F.col("salary").desc())
emp.withColumn("rnk", F.dense_rank().over(w)).filter("rnk = 2").select("salary").distinct()
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the cleanest approach is `dense_rank` over salary in descending order.

I rank all salaries, keep the rows where the rank is 2, and select the distinct salary. I use `dense_rank` instead of `row_number` so that duplicate top salaries don't hide the real second highest. For the same answer per department, I just add `partitionBy` on department to the window.

</details>

## Q4. Count nulls in every column

```python
df.select([F.count(F.when(F.col(c).isNull(), c)).alias(c) for c in df.columns]).show()
```

## Q5. Find duplicate records

```python
df.groupBy("student_id").count().filter(F.col("count") > 1).show()
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, finding duplicates means grouping by the column that should be unique and checking which values appear more than once.

I group by `student_id`, count, and filter where the count is greater than 1. If I need to see the full duplicate rows, I join those keys back to the original data, and if I need to remove duplicates while keeping the latest record, I use `row_number` over a window.

</details>

## Q6. Rows in one DataFrame but not the other

```python
df1.subtract(df2)          # like EXCEPT DISTINCT – whole rows, removes duplicates
df1.exceptAll(df2)         # keeps duplicates
df1.join(df2, "id", "left_anti")   # by key only
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the answer depends on whether I compare whole rows or only a key.

To compare whole rows, I use `subtract`, which works like EXCEPT DISTINCT and removes duplicates, or `exceptAll` if I want to keep duplicates. To compare by key only, I use a `left_anti` join on the ID, which returns rows from the first DataFrame that have no matching key in the second. In reconciliation work, `left_anti` on the business key is what I use most.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, month-over-month growth is an aggregate first, then window problem.

First I truncate the sale date to the month and sum the amount to get revenue per month. Then I use `lag` over a window ordered by month to bring the previous month's revenue onto each row. Finally I calculate the growth as current minus previous, divided by previous, times 100, and round it. The first month has no previous value, so its growth is null.

</details>

## Q8. Explode a JSON array into rows

```python
# {"order_id": 1, "items": [{"sku": "A", "qty": 2}, {"sku": "B", "qty": 1}]}
orders = spark.read.json("s3://bucket/raw/orders/")

items = (orders
    .select("order_id", F.explode("items").alias("item"))
    .select("order_id", "item.sku", "item.qty"))
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, flattening a JSON array means turning each array element into its own row.

I read the JSON so Spark gets the nested structure, then use `explode` on the items array, which creates one row per item while keeping the `order_id`. Then I select the nested fields, like `item.sku` and `item.qty`, as normal columns. If some orders can have an empty or null array and I still want to keep them, I use `explode_outer`.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, consecutive-month problems are solved by comparing each row with the previous one using `lag`.

First I reduce the orders to distinct customer and month pairs by truncating the order date to the month. Then I use `lag` over a window partitioned by customer and ordered by month to get the previous order month. Finally I keep the rows where `months_between` the current and previous month is exactly 1, and select the distinct customers.

</details>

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
