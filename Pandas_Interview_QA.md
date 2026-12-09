# Pandas – Data Engineer Interview Q&A

Simple, interview-ready answers covering everything you do with Pandas in a pipeline: reading, cleaning, filtering, grouping, joining, reshaping, performance, and real data-engineering scenarios.

> Core Python: [Python_Interview_QA.md](Python_Interview_QA.md). For data too big for one machine: [PySpark_Interview_QA.md](PySpark_Interview_QA.md).

## Table of Contents

1. [Basics – Series and DataFrame](#1-basics--series-and-dataframe)
2. [Reading and Writing Data](#2-reading-and-writing-data)
3. [Exploring Data](#3-exploring-data)
4. [Selecting and Filtering](#4-selecting-and-filtering)
5. [Missing Values](#5-missing-values)
6. [Duplicates](#6-duplicates)
7. [Changing Columns and Types](#7-changing-columns-and-types)
8. [String and Date Operations](#8-string-and-date-operations)
9. [Sorting and Ranking](#9-sorting-and-ranking)
10. [GroupBy and Aggregation](#10-groupby-and-aggregation)
11. [Merge, Join and Concat](#11-merge-join-and-concat)
12. [Reshaping – Pivot and Melt](#12-reshaping--pivot-and-melt)
13. [Window Operations – shift, rolling, cumsum](#13-window-operations--shift-rolling-cumsum)
14. [Performance and Memory](#14-performance-and-memory)
15. [Common Pitfalls](#15-common-pitfalls)
16. [Data Engineering Scenarios](#16-data-engineering-scenarios)
17. [Pandas vs PySpark](#17-pandas-vs-pyspark)
18. [Quick Revision – Cheat Sheet](#18-quick-revision--cheat-sheet)
19. [Mock Test (Self-Check)](#19-mock-test-self-check)

All examples use this sample data:

```python
import pandas as pd
import numpy as np

df = pd.DataFrame({
    "student_id": [101, 102, 103, 101, 104],
    "name":       ["Rahul", "Amit", "Priya", "Rahul", None],
    "city":       ["Mumbai", "Pune", "Delhi", "Mumbai", "Pune"],
    "amount":     [15000, 20000, None, 15000, 5000],
    "paid_on":    ["2026-01-05", "2026-01-20", "2026-02-03", "2026-01-05", "2026-02-15"],
})
```

---

# 1. Basics – Series and DataFrame

## Q1. What is Pandas?

A Python library for **working with tabular data in memory** – reading files, cleaning, transforming, aggregating and writing results. Built on top of **NumPy**.

**Used for:** small-to-medium data (fits in one machine's RAM), data validation, quick analysis, and light ETL steps.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, Pandas is a Python library for working with tabular data in memory, and it is built on top of NumPy.

It gives me two main structures, the Series for a single column and the DataFrame for a full table, and with them I can read files, clean data, transform it, aggregate it and write the result back out.

As a Data Engineer, I use Pandas for small-to-medium data that fits in one machine's RAM, for example data validation, quick analysis, reconciliation checks and light ETL steps. When the data becomes too big for one machine, I move to PySpark.

</details>

---

## Q2. Series vs DataFrame

| Series                          | DataFrame                                |
| ------------------------------- | ---------------------------------------- |
| One-dimensional – a single column | Two-dimensional – a table of rows and columns |
| Has an index and values         | Has an index, columns, and values        |
| `df["city"]` returns a Series   | `df[["city"]]` returns a DataFrame       |

```python
s = pd.Series([10, 20, 30], name="amount")
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the key difference is that a Series is one-dimensional, a single column, while a DataFrame is two-dimensional, a table of rows and columns.

A Series has an index and values. A DataFrame has an index, column names and values, and each column inside it is actually a Series.

In practice, when I select one column with single brackets, like `df["city"]`, I get a Series, which I use for column operations such as `value_counts` or `map`. When I select with double brackets, I get a DataFrame, which I use when I want to keep the table shape, for example to write it to a file or merge it.

</details>

---

## Q3. What is the index?

The **row labels** of a DataFrame (by default 0, 1, 2…). It's used for lookups with `.loc`, alignment in joins, and time-series operations.

```python
df = df.set_index("student_id")   # use a column as the index
df = df.reset_index()             # move the index back to a column
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the index is the row labels of a DataFrame. By default it is just 0, 1, 2 and so on, but I can make any column the index with `set_index`, and move it back to a normal column with `reset_index`.

The index matters because Pandas uses it for lookups with `.loc`, for aligning data when I join or combine DataFrames, and for time-series operations when the index is a date.

In a pipeline, before writing a file I make sure the index doesn't end up as an extra, unwanted column, either by calling `reset_index` or by writing with `index=False`.

</details>

---

# 2. Reading and Writing Data

## Q1. Reading files

```python
pd.read_csv("students.csv")
pd.read_excel("students.xlsx", sheet_name="Sheet1")   # needs openpyxl
pd.read_json("students.json")
pd.read_parquet("students.parquet")                   # needs pyarrow
pd.read_sql("SELECT * FROM students", engine)         # SQLAlchemy engine
```

**Useful `read_csv` options:**

```python
pd.read_csv(
    "students.csv",
    usecols=["student_id", "name", "amount"],    # read only needed columns
    dtype={"student_id": "int64", "name": "string"},
    parse_dates=["paid_on"],                      # convert to datetime while reading
    na_values=["NA", "-", ""],                    # extra values to treat as missing
    sep=",",
    encoding="utf-8",
)
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, Pandas has a reader for each common format, like `read_csv`, `read_excel`, `read_json`, `read_parquet`, and `read_sql` for databases.

The important point is not just reading the file, but reading it correctly. With `read_csv` I use `usecols` to read only the columns I need, `dtype` to fix data types up front, `parse_dates` to convert dates while reading, and `na_values` to tell Pandas which extra values, like "NA" or a dash, should count as missing.

This saves memory and avoids type problems later in the pipeline, so the data is clean from the very first step.

</details>

---

## Q2. Read a file too big for memory

```python
for chunk in pd.read_csv("big.csv", chunksize=100_000):
    process(chunk)          # each chunk is a DataFrame of 100,000 rows
```

Full example with writing: [ETL file → chunking](Data_Engineering_ETL_Pipelines_Interview_QA.md#q2-process-a-large-csv-file-chunking).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, when a file is bigger than the available memory, I should not load it all at once. Instead I read it in chunks using the `chunksize` option of `read_csv`.

Each chunk is a normal DataFrame, for example 100,000 rows, so I can clean, validate or aggregate it and write the result before moving to the next chunk. That way memory usage stays fixed no matter how big the file is.

I would also read only the needed columns with `usecols`. And if the data keeps growing or the processing becomes heavy, I would move to PySpark, or a single-machine tool like DuckDB or Polars.

</details>

---

## Q3. Writing files

```python
df.to_csv("out.csv", index=False)         # index=False avoids an extra index column
df.to_parquet("out.parquet", index=False)
df.to_excel("out.xlsx", index=False)
df.to_sql("students", engine, if_exists="append", index=False)
```

`if_exists`: `"fail"` (default), `"replace"`, `"append"`.

---

## Q4. Read / write S3 directly

```python
df = pd.read_csv("s3://my-bucket/raw/students.csv")       # needs the s3fs package
df.to_parquet("s3://my-bucket/processed/students.parquet")
```

---

## Q5. CSV vs Parquet – why prefer Parquet?

| CSV                          | Parquet                                     |
| ---------------------------- | ------------------------------------------- |
| Text, row-based              | Binary, **columnar**                        |
| No data types stored         | Stores schema and data types                |
| Large files                  | Compressed – often 5–10× smaller            |
| Must read every column       | Can read only the columns you need          |
| Readable by humans and Excel | Best for analytics, Spark, Athena, Redshift |

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the key difference is that CSV is a plain text, row-based format, while Parquet is a binary, columnar format.

Parquet stores the schema and data types along with the data, it is compressed, often five to ten times smaller than CSV, and because it is columnar I can read only the columns I need instead of the whole file.

So I use CSV mainly when people or Excel need to open the file, or when a source system only gives CSV. Inside the pipeline, for processed data and anything read by Spark, Athena or Redshift, I prefer Parquet because it is faster, smaller and keeps the data types safe.

</details>

---

# 3. Exploring Data

```python
df.head(5)            # first 5 rows
df.tail(5)            # last 5 rows
df.shape              # (rows, columns)
df.columns            # column names
df.dtypes             # data type of each column
df.info()             # columns, non-null counts, types, memory
df.describe()         # count, mean, std, min, max, quartiles (numeric columns)
df["city"].value_counts()   # count of each value
df["city"].nunique()        # number of distinct values
df.isna().sum()             # missing values per column
df.memory_usage(deep=True)  # memory per column
```

> **Data profiling in one line:** `df.info()` + `df.describe()` + `df.isna().sum()` + `df.duplicated().sum()`.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, exploring data means profiling a new dataset before I transform it, so I know exactly what I'm dealing with.

First I check the size and structure with `shape`, `columns` and `dtypes`, and look at a few rows with `head`. Then I use `info` to see non-null counts and memory, and `describe` to see the ranges of the numeric columns, which quickly shows things like negative amounts or outliers.

After that I check data quality: missing values per column with `isna().sum()`, duplicate rows with `duplicated().sum()`, and the distinct values of key columns with `value_counts` or `nunique`. This tells me which cleaning steps the pipeline needs.

</details>

---

# 4. Selecting and Filtering

## Q1. Selecting columns

```python
df["name"]                    # one column -> Series
df[["name", "city"]]          # several columns -> DataFrame
```

---

## Q2. `loc` vs `iloc`

| `loc`                                | `iloc`                               |
| ------------------------------------ | ------------------------------------ |
| Selects by **label** (index / column names) | Selects by **position** (0, 1, 2…) |
| End of a slice is **included**       | End of a slice is **excluded**       |
| Accepts boolean conditions           | Integer positions only               |

```python
df.loc[0:2, ["name", "city"]]       # rows labelled 0,1,2 – includes 2
df.iloc[0:2, 0:2]                   # rows at position 0,1 – excludes 2
df.loc[df["city"] == "Pune", "name"]
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the key difference is that `loc` selects by label, meaning index labels and column names, while `iloc` selects by integer position.

Another important difference is slicing. With `loc` the end of the slice is included, so `loc[0:2]` gives three rows, but with `iloc` the end is excluded, so `iloc[0:2]` gives two rows. Also, `loc` accepts boolean conditions, while `iloc` takes only positions.

In practice I use `loc` most of the time, especially to filter rows and update a column in one step, like setting a value only where the city is Pune. I use `iloc` only when I really need position, like the first few rows.

</details>

---

## Q3. Filtering rows

```python
df[df["amount"] > 10000]
df[(df["city"] == "Pune") & (df["amount"] > 1000)]      # AND – use &, with brackets
df[(df["city"] == "Pune") | (df["city"] == "Delhi")]    # OR  – use |
df[~df["city"].isin(["Pune", "Delhi"])]                 # NOT IN – use ~
df[df["city"].isin(["Pune", "Delhi"])]
df[df["amount"].between(5000, 15000)]
df.query("city == 'Pune' and amount > 1000")            # SQL-like string
```

> Use `&`, `|`, `~` (not `and`, `or`, `not`) and **wrap each condition in brackets**.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, filtering rows in Pandas is done with a boolean condition, so I keep only the rows where the condition is True.

For multiple conditions I must use `&` for AND, `|` for OR and `~` for NOT, not the Python words and, or, not, and I have to wrap each condition in brackets, otherwise I get an error or a wrong result. For a list of values I use `isin`, for ranges I use `between`, and for readability `query` lets me write the filter like a SQL string.

In a pipeline, I use this to split good and bad records, for example keeping rows where the key is present and the amount is not negative.

</details>

---

# 5. Missing Values

```python
df.isna()                          # True where missing (same as isnull())
df.isna().sum()                    # count per column
df.dropna()                        # drop rows with any missing value
df.dropna(subset=["student_id"])   # drop only if a key column is missing
df["amount"].fillna(0)                          # fill with a constant
df["amount"].fillna(df["amount"].median())      # fill with the median
df["name"].fillna("Unknown")
df["amount"].ffill()               # forward fill – use the previous value
df["amount"].interpolate()         # estimate between known values (time series)
```

**How do you decide how to handle missing values?**
It depends on the column and the business:
- **Key columns** (IDs) → don't guess – send the row to a **quarantine** table.
- **Numeric measures** → 0, mean or median, depending on meaning.
- **Text** → "Unknown".
- **Time series** → forward fill or interpolate.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, handling missing values is a business decision, not just a technical one, so first I measure them with `isna().sum()` for each column.

Then I decide based on the column. For key columns like IDs, I don't guess, I send those rows to a quarantine table. For numeric measures I fill with zero, the mean or the median, depending on what the number means. For text I use something like "Unknown", and for time-series data I use forward fill or interpolation.

I also use `dropna` with a `subset`, so I only drop rows where an important column is missing, instead of dropping a row just because any column is empty.

</details>

---

# 6. Duplicates

```python
df.duplicated().sum()                                   # count fully duplicate rows
df[df.duplicated(subset=["student_id"], keep=False)]    # show ALL rows of duplicated IDs
df.drop_duplicates()                                    # drop fully identical rows
df.drop_duplicates(subset=["student_id"], keep="first") # keep first per ID
```

`keep`: `"first"` (default), `"last"`, or `False` (drop all copies).

**Keep the latest record per ID:**

```python
latest = (df.sort_values("paid_on")
            .drop_duplicates(subset=["student_id"], keep="last"))
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, duplicates can be fully identical rows, or rows with the same business key, like the same student ID appearing more than once.

First I measure them with `duplicated().sum()`, and to investigate I look at all copies of a duplicated key using `keep=False`. Then I remove them with `drop_duplicates`, using `subset` for the key columns and `keep` to decide whether the first or the last record survives.

A very common pipeline case is keeping the latest record per ID. For that I sort by the date column and then drop duplicates on the ID with `keep="last"`, so only the most recent version of each record is loaded.

</details>

---

# 7. Changing Columns and Types

## Q1. Add, rename, drop columns

```python
df["amount_with_tax"] = df["amount"] * 1.18           # new column
df = df.assign(amount_k=df["amount"] / 1000)          # chain-friendly
df = df.rename(columns={"name": "student_name"})
df = df.drop(columns=["amount_k"])
df.columns = df.columns.str.lower().str.strip()       # clean all column names
```

---

## Q2. Change data types

```python
df["student_id"] = df["student_id"].astype("int64")
df["amount"] = pd.to_numeric(df["amount"], errors="coerce")   # bad values -> NaN
df["paid_on"] = pd.to_datetime(df["paid_on"], errors="coerce")
df["city"] = df["city"].astype("category")                    # saves memory
```

`errors="coerce"` turns unparseable values into `NaN` / `NaT` instead of crashing – then you can count and quarantine them.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, correct data types are important because wrong types break calculations, joins and memory usage.

I use `astype` when I'm sure the conversion will work, for example converting repeated text like city into `category` to save memory. For data coming from raw files, I prefer `pd.to_numeric` and `pd.to_datetime` with `errors="coerce"`.

The benefit of coerce is that bad values become NaN or NaT instead of crashing the whole pipeline. After conversion I count those new missing values and quarantine the bad rows, so one wrong value doesn't stop the load, but it is still tracked.

</details>

---

## Q3. Conditional columns

```python
df["size"] = np.where(df["amount"] >= 15000, "High", "Low")      # if / else

conditions = [df["amount"] >= 15000, df["amount"] >= 5000]
choices = ["High", "Medium"]
df["band"] = np.select(conditions, choices, default="Low")      # if / elif / else

df["band2"] = pd.cut(df["amount"], bins=[0, 5000, 15000, np.inf],
                     labels=["Low", "Medium", "High"])          # numeric ranges
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, conditional columns are the Pandas version of a SQL CASE WHEN, and I create them in a vectorised way instead of looping over rows.

For a simple if-else I use `np.where`. When there are several conditions, like if, else-if, else, I use `np.select` with a list of conditions, a list of choices and a default. And when I'm just putting numbers into ranges, like Low, Medium and High amount bands, `pd.cut` with bins and labels is the cleanest option.

All three work on the whole column at once, so they are much faster than `apply` with a row-wise function.

</details>

---

## Q4. `apply` vs `map` vs vectorised operations

| Method                     | Works on      | Use for                                          |
| -------------------------- | ------------- | ------------------------------------------------ |
| Vectorised (`df["a"] * 2`) | Whole column  | **Always first choice – fastest**                |
| `Series.map(dict / func)`  | Each value of a Series | Look-up / replace values (`{"M": "Male"}`) |
| `Series.apply(func)`       | Each value of a Series | Custom logic that can't be vectorised     |
| `DataFrame.apply(func, axis=1)` | Each row  | Logic needing several columns – **slow**         |
| `DataFrame.map(func)`      | Every cell    | Element-wise on whole frame (was `applymap`)     |

```python
df["city_code"] = df["city"].map({"Mumbai": "MUM", "Pune": "PUN", "Delhi": "DEL"})
df["name_len"] = df["name"].apply(lambda x: len(x) if isinstance(x, str) else 0)
```

> **Simple line:** "Vectorised first, `map` for lookups, `apply` only when nothing else works."

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the key difference is speed: vectorised operations work on the whole column at once, while `map` and `apply` call a function for each value or row.

So my order is: vectorised first, because it is the fastest. I use `map` with a dictionary for lookups or replacing values, like converting city names into codes. I use `apply` only for custom logic that can't be vectorised, and `apply` with `axis=1` only when the logic needs several columns and there is no vectorised option, because it is slow.

In short: vectorised first, `map` for lookups, and `apply` only when nothing else works.

</details>

---

# 8. String and Date Operations

## Q1. The `.str` accessor

```python
df["name"].str.lower()
df["name"].str.strip()
df["name"].str.contains("ra", case=False, na=False)
df["email"].str.split("@").str[1]                 # domain part
df["phone"].str.replace(r"\D", "", regex=True)    # keep digits only
df["name"].str.len()
df["name"].str.title()
```

---

## Q2. The `.dt` accessor

```python
df["paid_on"] = pd.to_datetime(df["paid_on"])

df["year"]  = df["paid_on"].dt.year
df["month"] = df["paid_on"].dt.month
df["day_name"] = df["paid_on"].dt.day_name()
df["month_start"] = df["paid_on"].dt.to_period("M").dt.to_timestamp()
df["days_ago"] = (pd.Timestamp.today() - df["paid_on"]).dt.days
```

**Monthly totals:**

```python
df.groupby(df["paid_on"].dt.to_period("M"))["amount"].sum()
```

---

# 9. Sorting and Ranking

```python
df.sort_values("amount", ascending=False)
df.sort_values(["city", "amount"], ascending=[True, False])
df.nlargest(3, "amount")          # top 3 – faster than sort + head
df.nsmallest(3, "amount")
df["rank"] = df["amount"].rank(method="dense", ascending=False)
```

`rank(method=...)`: `"first"` (like ROW_NUMBER), `"min"` (like RANK), `"dense"` (like DENSE_RANK).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, sorting and ranking in Pandas map very closely to SQL.

I sort with `sort_values`, and I can sort by several columns with a different direction for each. For top-N I prefer `nlargest` or `nsmallest`, because they are faster than sorting everything and taking the head.

For ranking I use `rank`, and the `method` decides how ties are handled: `first` behaves like ROW_NUMBER, `min` behaves like RANK, and `dense` behaves like DENSE_RANK. So if I'm asked to write a SQL ranking query in Pandas, I pick the method that matches the SQL function.

</details>

---

# 10. GroupBy and Aggregation

## Q1. How does `groupby` work?

**Split → Apply → Combine**: split rows into groups, apply a function to each group, combine the results.

```python
df.groupby("city")["amount"].sum()
df.groupby("city")["amount"].agg(["sum", "mean", "count"])
df.groupby(["city", "month"])["amount"].sum().reset_index()
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, `groupby` works in three steps: split, apply and combine. It splits the rows into groups based on one or more columns, applies a function like sum or mean to each group, and combines the results into one output.

It is the same idea as GROUP BY in SQL. I can group by one column or several, and use `agg` to calculate multiple metrics at once, like sum, mean and count.

In a pipeline I use it for summaries such as total amount per city or monthly revenue, and I usually call `reset_index` at the end, so the group columns become normal columns again before writing the output.

</details>

---

## Q2. Named aggregation (clean output column names)

```python
summary = df.groupby("city").agg(
    total_amount=("amount", "sum"),
    avg_amount=("amount", "mean"),
    students=("student_id", "nunique"),
).reset_index()
```

---

## Q3. `agg` vs `transform` vs `apply` vs `filter`

| Method      | Returns                                      | Use for                                        |
| ----------- | -------------------------------------------- | ---------------------------------------------- |
| `agg`       | **One row per group**                        | Summaries (total per city)                     |
| `transform` | **Same number of rows as the original**      | Add a group value to every row (city total on each row) |
| `apply`     | Anything – flexible but slow                 | Complex custom group logic                     |
| `filter`    | Original rows of groups that pass a test     | Keep only cities with > 100 students           |

```python
# % share of each payment within its city
df["city_total"] = df.groupby("city")["amount"].transform("sum")
df["share_pct"] = df["amount"] / df["city_total"] * 100

# keep only cities with more than 1 payment
df.groupby("city").filter(lambda g: len(g) > 1)
```

> **Simple line:** "`agg` shrinks, `transform` keeps the shape."

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the key difference is the shape of the output: `agg` shrinks the data to one row per group, while `transform` keeps the same number of rows as the original.

I use `agg` for summaries, like total amount per city. I use `transform` when I want a group value on every row, for example the city total next to each payment, so I can calculate each payment's percentage share. I use `filter` to keep only the original rows of groups that pass a test, like cities with more than a hundred students.

And `apply` is the flexible option for complex custom group logic, but it is slow, so I use it last.

</details>

---

## Q4. Count vs size vs nunique

- `count()` – non-null values.
- `size()` – all rows, including nulls.
- `nunique()` – distinct values.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the difference is in what gets counted. `count` gives the number of non-null values, `size` gives all rows including nulls, and `nunique` gives the number of distinct values.

So if `size` is bigger than `count` for a group, I know that column has missing values there. And I use `nunique` when I need something like the number of unique students per city, not just the number of payments.

</details>

---

# 11. Merge, Join and Concat

## Q1. `merge` – SQL-style joins

```python
students = pd.DataFrame({"student_id": [101, 102, 103], "name": ["Rahul", "Amit", "Priya"]})
payments = pd.DataFrame({"student_id": [101, 101, 104], "amount": [5000, 7000, 3000]})

pd.merge(students, payments, on="student_id", how="inner")   # matching only
pd.merge(students, payments, on="student_id", how="left")    # all students
pd.merge(students, payments, on="student_id", how="right")   # all payments
pd.merge(students, payments, on="student_id", how="outer")   # everything
pd.merge(a, b, left_on="id", right_on="student_id")          # different key names
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, `merge` is the Pandas way of doing SQL-style joins between two DataFrames on one or more key columns.

The `how` parameter decides the join type: inner keeps only matching rows, left keeps all rows from the left table, right keeps all rows from the right table, and outer keeps everything from both. If the key columns have different names, I use `left_on` and `right_on`.

In a pipeline, I typically use a left join to enrich data with master or reference data, like adding student details, and then I check for unmatched rows so missing reference data doesn't go unnoticed.

</details>

---

## Q2. Reconciliation with `indicator=True` (very useful)

```python
recon = pd.merge(source, target, on="student_id", how="outer", indicator=True)

recon["_merge"].value_counts()
missing_in_target = recon[recon["_merge"] == "left_only"]
extra_in_target   = recon[recon["_merge"] == "right_only"]
```

`_merge` values: `"both"`, `"left_only"`, `"right_only"`.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, `indicator=True` adds a `_merge` column to the merge result that tells me where each row came from: `both`, `left_only` or `right_only`.

This makes it very useful for reconciliation. I do an outer merge between the source and the target on the key. Then `left_only` rows are records missing in the target, and `right_only` rows are extra records in the target that don't exist in the source.

After a load, I run `value_counts` on the `_merge` column to get a quick summary, and then I report or reprocess the missing and extra records, so I can prove the load is complete.

</details>

---

## Q3. `merge` vs `join` vs `concat`

| Method     | What it does                                       |
| ---------- | -------------------------------------------------- |
| `merge`    | SQL-style join **on columns**                      |
| `join`     | Join **on the index** (shortcut for merge)         |
| `concat`   | **Stack** DataFrames vertically (UNION ALL) or side by side |

```python
all_months = pd.concat([jan_df, feb_df, mar_df], ignore_index=True)   # UNION ALL
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the key difference is that `merge` and `join` combine tables side by side using keys, while `concat` mainly stacks tables on top of each other.

`merge` is the SQL-style join on columns, and it's the one I use most. `join` does the same thing but on the index, so it's basically a shortcut for merge when the key is already the index.

`concat` is like UNION ALL in SQL. I use it when I have the same structure in several pieces, for example monthly files for January, February and March, and I want one combined DataFrame. I pass `ignore_index=True` so the index is rebuilt cleanly.

</details>

---

## Q4. Join problems to watch for

- **Duplicate keys** on both sides → rows multiply (many-to-many). Check with `validate="one_to_many"`:

```python
pd.merge(students, payments, on="student_id", how="left", validate="one_to_many")
# raises an error if student_id is duplicated in `students`
```

- **Same column names** on both sides → get suffixes `_x`, `_y` (control with `suffixes=("_src", "_tgt")`).
- **Different key types** (`int` vs `str`) → no matches. Align types first.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the biggest join problem is duplicate keys on both sides, because that creates a many-to-many join and the row count multiplies silently.

To catch this, I use the `validate` parameter, for example `validate="one_to_many"`, so Pandas raises an error if the key is duplicated on the side where it should be unique. I also compare row counts before and after the join.

Two other common issues: if both tables have columns with the same name, Pandas adds `_x` and `_y` suffixes, so I set clear suffixes like `_src` and `_tgt`. And if the key types differ, like integer on one side and string on the other, nothing matches, so I align the types before joining.

</details>

---

# 12. Reshaping – Pivot and Melt

## Q1. `pivot_table` – long → wide (with aggregation)

```python
sales = pd.DataFrame({
    "region": ["West", "West", "East", "East"],
    "month":  ["Jan", "Feb", "Jan", "Feb"],
    "amount": [100, 150, 80, 120],
})

sales.pivot_table(index="region", columns="month", values="amount",
                  aggfunc="sum", fill_value=0)
# month   Feb  Jan
# region
# East    120   80
# West    150  100
```

`pivot` does the same **without** aggregation – it fails if there are duplicate index/column pairs. `pivot_table` handles duplicates by aggregating.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, `pivot_table` reshapes data from long to wide, turning the values of one column into new columns, like months becoming separate columns, and it aggregates while doing it.

The key difference from `pivot` is duplicates. `pivot` only reshapes, so it fails if the same index and column pair appears more than once. `pivot_table` handles that by aggregating with a function like sum, and I can use `fill_value` to replace missing combinations with zero.

I use it mainly to build report-style outputs, like revenue by region per month, that business users read in Excel or a dashboard.

</details>

---

## Q2. `melt` – wide → long

```python
wide = pd.DataFrame({"region": ["West"], "Jan": [100], "Feb": [150]})
wide.melt(id_vars="region", var_name="month", value_name="amount")
#   region month  amount
# 0   West   Jan     100
# 1   West   Feb     150
```

**Use:** Excel-style reports with one column per month → a clean table for loading into a database.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, `melt` is the opposite of pivot: it reshapes data from wide to long. Columns like Jan and Feb become rows, with one column holding the month name and another holding the value.

I keep the identifier columns with `id_vars`, and I name the new columns with `var_name` and `value_name`.

This is very useful in pipelines because source data often comes as Excel-style reports with one column per month, while databases prefer a clean long table. So I melt the report into rows like region, month and amount before loading it. In short, pivot is long to wide for reporting, and melt is wide to long for loading.

</details>

---

## Q3. `crosstab`

```python
pd.crosstab(df["city"], df["band"])   # count of each city × band combination
```

---

# 13. Window Operations – shift, rolling, cumsum

```python
monthly = pd.DataFrame({
    "month": ["2026-01", "2026-02", "2026-03"],
    "revenue": [100, 120, 90],
})

monthly["prev_revenue"] = monthly["revenue"].shift(1)        # like SQL LAG
monthly["growth_pct"] = monthly["revenue"].pct_change() * 100
monthly["running_total"] = monthly["revenue"].cumsum()
monthly["moving_avg_2"] = monthly["revenue"].rolling(2).mean()
```

**Per group:**

```python
df["running_total_by_city"] = df.groupby("city")["amount"].cumsum()
df["prev_amount"] = df.groupby("student_id")["amount"].shift(1)
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, window operations in Pandas let me look at previous rows or a range of rows, just like window functions in SQL.

`shift(1)` works like LAG, so I can bring the previous month's value next to the current one. `pct_change` gives the growth percentage, `cumsum` gives a running total, and `rolling` with a window size, like a two-period `rolling` mean, gives a moving average.

To do these per group, like per city or per student, I combine them with `groupby`, for example a running total by city or the previous payment of each student. I make sure the data is sorted by date first, because these operations depend on row order.

</details>

---

# 14. Performance and Memory

## Q1. How do you make Pandas faster?

1. **Vectorise** – column operations instead of loops / `apply(axis=1)`.
2. **Never use `iterrows()`** on big data – it's very slow. If you must loop, `itertuples()` is much faster.
3. **Read less** – `usecols`, filter early.
4. **Right data types** – `category` for repeated text, smaller numeric types.
5. **Parquet** instead of CSV.
6. **Chunks** for files bigger than memory.
7. Data still too big? → **PySpark** (or Polars / DuckDB on one machine).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, making Pandas faster is mainly about doing less work and letting NumPy do the work in C code.

First I vectorise, so I use column operations instead of loops or row-wise `apply`, and I never use `iterrows` on big data. If I really must loop, `itertuples` is much faster. Then I read less: only the needed columns with `usecols`, and I filter early. I also use the right data types, like `category` for repeated text and smaller numeric types, and I prefer Parquet over CSV.

For files bigger than memory I process in chunks, and if the data is still too big, I move to PySpark, or Polars or DuckDB on one machine.

</details>

---

## Q2. Reduce memory usage

```python
df.memory_usage(deep=True).sum() / 1024**2           # MB used

df["city"] = df["city"].astype("category")           # few distinct values repeated many times
df["student_id"] = pd.to_numeric(df["student_id"], downcast="integer")
df["amount"] = pd.to_numeric(df["amount"], downcast="float")
```

A `city` column with 10 distinct values over 10 million rows can shrink by **90%+** as `category`.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, reducing memory starts with measuring it, so I check `memory_usage(deep=True)` to see which columns are heavy.

The biggest win is usually converting text columns with few distinct values into the `category` type. For example, a city column with only ten distinct values over ten million rows can shrink by more than ninety percent. For numbers, I use `pd.to_numeric` with `downcast`, so integers and floats use smaller types.

And the easiest saving is not loading unnecessary data at all, by using `usecols` when reading the file.

</details>

---

## Q3. Why is `apply` slow?

It calls a Python function **once per value / row**. Vectorised operations run in optimised C code (NumPy) on the whole column at once – often **10–100× faster**.

```python
# slow
df["total"] = df.apply(lambda r: r["amount"] * 1.18, axis=1)
# fast
df["total"] = df["amount"] * 1.18
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, `apply` is slow because it calls a Python function once for every value or every row, so with millions of rows that means millions of Python calls.

Vectorised operations work differently. They run in optimised C code through NumPy on the whole column at once, which is often ten to a hundred times faster.

So if I see an `apply` with a lambda that just multiplies the amount by a tax rate, I replace it with a direct column calculation. For conditions I use `np.where` or `np.select`, and for lookups I use `map`.

</details>

---

# 15. Common Pitfalls

## Q1. `SettingWithCopyWarning`

Appears when you change a **slice** of a DataFrame – Pandas can't tell if you meant to change the original.

```python
pune = df[df["city"] == "Pune"]
pune["amount"] = 0                      # warning – may or may not change df

# Fix 1: change the original with .loc
df.loc[df["city"] == "Pune", "amount"] = 0

# Fix 2: take an explicit copy if you want a separate DataFrame
pune = df[df["city"] == "Pune"].copy()
pune["amount"] = 0
```

> Newer Pandas versions use **Copy-on-Write**, which removes this ambiguity – but `.loc` and `.copy()` are still the right habits.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, `SettingWithCopyWarning` appears when I change a slice of a DataFrame, because Pandas can't tell whether I wanted to change the original data or just a separate copy.

For example, if I filter the Pune rows into a new variable and then set the amount, the original DataFrame may or may not change, which is dangerous in a pipeline.

There are two clean fixes. If I want to change the original, I use `.loc` with the condition and the column in one step. If I want a separate DataFrame, I take an explicit `.copy()` of the slice. Newer Pandas versions use Copy-on-Write, which removes this ambiguity, but `.loc` and `.copy()` are still the right habits.

</details>

---

## Q2. `NaN` behaviour

- `NaN != NaN` → use `isna()`, never `== np.nan`.
- An int column with a missing value becomes **float** (`101` → `101.0`). Use the nullable type `"Int64"` to keep integers.
- `sum()` skips `NaN` by default; `count()` excludes it.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, NaN has a few behaviours that cause silent bugs if I'm not careful.

First, NaN is not equal to NaN, so comparing with `== np.nan` never works, and I always use `isna` instead. Second, if an integer column has a missing value, Pandas converts it to float, so an ID like 101 becomes 101.0. To keep integers, I use the nullable `Int64` type, which matters a lot for IDs and keys.

Third, `sum` skips NaN by default and `count` excludes it. That's why I always check null counts before trusting totals.

</details>

---

## Q3. `inplace=True`

Avoid it – it doesn't save memory in most cases and breaks method chaining. Prefer `df = df.dropna()`.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, `inplace=True` changes the DataFrame directly instead of returning a new one, but I avoid it.

In most cases it doesn't actually save memory, and it breaks method chaining, because the method no longer returns the DataFrame.

So I prefer to assign the result back, like `df = df.dropna()`. This keeps the code clear and lets me chain steps like cleaning, filtering and renaming in one readable flow.

</details>

---

# 16. Data Engineering Scenarios

## Scenario 1: Clean a raw CSV before loading

```python
df = pd.read_csv("raw_students.csv")

df.columns = df.columns.str.strip().str.lower().str.replace(" ", "_")
df["email"] = df["email"].str.strip().str.lower()
df["name"] = df["name"].str.strip().str.title()
df["phone"] = df["phone"].astype(str).str.replace(r"\D", "", regex=True)
df["created_at"] = pd.to_datetime(df["created_at"], errors="coerce")
df = df.drop_duplicates(subset=["student_id"], keep="last")

df.to_parquet("clean_students.parquet", index=False)
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, cleaning a raw file means making it consistent and safe before it reaches the target table.

First I would read the file and standardise the column names by stripping spaces, making them lowercase and replacing spaces with underscores. Then I would clean the values: trim and lowercase the emails, trim and title-case the names, and keep only digits in phone numbers.

Next I would convert the date column with `pd.to_datetime` using `errors="coerce"`, so bad dates become NaT instead of crashing the job, and remove duplicates on the student ID, keeping the last record.

Finally, I would write the clean data to Parquet, so the data types are preserved for the next step.

</details>

---

## Scenario 2: Validate and split into good and bad rows

```python
is_valid = (
    df["student_id"].notna()
    & df["email"].str.contains("@", na=False)
    & (df["amount"] >= 0)
)

valid_df = df[is_valid]
invalid_df = df[~is_valid]

invalid_df.to_csv("quarantine/students_rejected.csv", index=False)
print(f"Valid: {len(valid_df)}, Rejected: {len(invalid_df)}")
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, validation means checking every record against business rules and separating good data from bad data, instead of failing the whole load.

First I would build one boolean condition that combines all the rules, for example the student ID must not be null, the email must contain an "@", and the amount must not be negative.

Then I would split the DataFrame using that condition: rows that pass go to the valid DataFrame for loading, and using `~` on the same condition, the failing rows go to an invalid DataFrame.

Finally, I would write the rejected rows to a quarantine file so they can be checked and fixed, and log the valid and rejected counts for monitoring.

</details>

---

## Scenario 3: Reconcile source vs target

```python
recon = source.merge(target, on="txn_id", how="outer",
                     suffixes=("_src", "_tgt"), indicator=True)

missing = recon[recon["_merge"] == "left_only"]
extra = recon[recon["_merge"] == "right_only"]
both = recon[recon["_merge"] == "both"]
mismatched = both[both["amount_src"] != both["amount_tgt"]]

print(f"Missing: {len(missing)}, Extra: {len(extra)}, Amount mismatch: {len(mismatched)}")
print("Source total:", source["amount"].sum(), "Target total:", target["amount"].sum())
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, reconciliation is proving that the target has exactly the same data as the source after a load.

First I would do an outer merge of source and target on the transaction ID, with `indicator=True` and suffixes like `_src` and `_tgt`. Then I would use the `_merge` column: `left_only` rows are missing in the target, and `right_only` rows are extra in the target.

Next, for rows that exist in both, I would compare the source and target amount columns to find value mismatches. Finally, I would compare the total amount on both sides and report all the counts, so any gap is caught before business users see the data.

</details>

---

## Scenario 4: Find what changed between yesterday and today (simple CDC)

```python
merged = today.merge(yesterday, on="student_id", how="outer",
                     suffixes=("_new", "_old"), indicator=True)

new_rows = merged[merged["_merge"] == "left_only"]
deleted_rows = merged[merged["_merge"] == "right_only"]
changed_rows = merged[(merged["_merge"] == "both") &
                      (merged["city_new"] != merged["city_old"])]
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, simple change data capture means comparing today's snapshot with yesterday's to find what is new, what is deleted and what has changed.

First I would do an outer merge of today and yesterday on the student ID, with `indicator=True` and suffixes like `_new` and `_old`. Then rows that are `left_only` exist only today, so they are new, and rows that are `right_only` existed only yesterday, so they were deleted.

Finally, for rows present in both, I would compare the important columns, like the new city against the old city, and the ones that differ are changed records. These changes can then feed an incremental load or an SCD Type 2 history table.

</details>

---

## Scenario 5: Data profiling report

```python
profile = pd.DataFrame({
    "dtype": df.dtypes.astype(str),
    "nulls": df.isna().sum(),
    "null_pct": (df.isna().mean() * 100).round(2),
    "distinct": df.nunique(),
})
print(profile)
print("Duplicate rows:", df.duplicated().sum())
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a data profiling report is a quick health check of a dataset before I build or run a pipeline on it.

First I would build a small summary DataFrame with one row per column, showing the data type, the number of nulls, the null percentage and the number of distinct values. Then I would separately count the fully duplicated rows.

From this report I can quickly spot problems, like a key column with nulls, a date stored as text, or an ID column that isn't unique. Finally, I would use these findings to decide the cleaning and validation rules, and I can rerun the same report on every load to monitor data quality.

</details>

---

## Scenario 6: Monthly revenue with month-over-month growth

```python
df["paid_on"] = pd.to_datetime(df["paid_on"])

monthly = (df.groupby(df["paid_on"].dt.to_period("M"))["amount"]
             .sum()
             .reset_index(name="revenue"))
monthly["growth_pct"] = (monthly["revenue"].pct_change() * 100).round(2)
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, this is a group-by-month followed by a simple window calculation.

First I would convert the payment date to datetime, because grouping by month needs a real date type. Then I would group by month using `dt.to_period("M")`, sum the amount to get monthly revenue, and reset the index so I get a clean table.

Finally, I would use `pct_change` on the revenue column and multiply by 100 to get the month-over-month growth percentage, rounded to two decimals. The first month will have no growth value, because there is no previous month to compare with.

</details>

---

## Scenario 7: Top 2 payments in each city

```python
top2 = (df.sort_values("amount", ascending=False)
          .groupby("city")
          .head(2))
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, top N per group is like using ROW_NUMBER with PARTITION BY in SQL and keeping ranks one and two.

In Pandas, first I would sort the whole DataFrame by amount in descending order. Then I would group by city and call `head(2)`, which keeps the first two rows of each group. Because the data is already sorted, those are the two highest payments in each city.

This is simpler and faster than writing a custom `apply` for each group. If ties matter, I would use `rank` with a method like `dense` instead, and filter on the rank.

</details>

---

# 17. Pandas vs PySpark

| Pandas                                  | PySpark                                         |
| --------------------------------------- | ----------------------------------------------- |
| Runs on **one machine**                 | Runs **distributed** across a cluster           |
| Data must fit in RAM                    | Handles terabytes                               |
| **Eager** – runs each line immediately  | **Lazy** – builds a plan, runs on an action     |
| Mutable DataFrames                      | Immutable DataFrames                            |
| Great for < a few GB, quick analysis    | Great for big data ETL (Glue, Databricks, EMR)  |
| Has a row index                         | No row index                                    |

> **Simple line:** "If it fits comfortably in memory, Pandas is simpler and faster to write. If it doesn't, PySpark."

Pandas code can also run on Spark with the **Pandas API on Spark** (`import pyspark.pandas as ps`).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the key difference is scale: Pandas runs on one machine and the data must fit in RAM, while PySpark runs distributed across a cluster and can handle terabytes.

They also run differently. Pandas is eager, so each line runs immediately, while PySpark is lazy, so it builds a plan and runs only when an action is called. Pandas DataFrames are mutable and have a row index, while Spark DataFrames are immutable and have no row index.

So if the data fits comfortably in memory, I use Pandas, because it is simpler and faster to write, especially for quick analysis and validation. For big data ETL on platforms like Glue, Databricks or EMR, I use PySpark.

</details>

---

# 18. Quick Revision – Cheat Sheet

| Question                         | One-line answer                                                    |
| -------------------------------- | ------------------------------------------------------------------ |
| Series vs DataFrame              | One column vs a table                                              |
| `loc` vs `iloc`                  | By label (end included) vs by position (end excluded)              |
| Filter with AND / OR / NOT       | `&`, `\|`, `~` with brackets around each condition                 |
| Missing values                   | `isna().sum()`, `fillna()`, `dropna(subset=...)`                   |
| Remove duplicates                | `drop_duplicates(subset=..., keep=...)`                            |
| Keep latest per ID               | `sort_values(date).drop_duplicates(id, keep="last")`               |
| `agg` vs `transform`             | One row per group vs same shape as the original                    |
| `merge` vs `concat`              | SQL join vs UNION / stack                                          |
| Reconcile two tables             | `merge(how="outer", indicator=True)`                               |
| `pivot_table` vs `melt`          | Long → wide vs wide → long                                         |
| LAG in Pandas                    | `shift(1)`                                                         |
| Growth %                         | `pct_change() * 100`                                               |
| Speed up Pandas                  | Vectorise, avoid `iterrows`/`apply`, right dtypes, Parquet, chunks |
| Save memory                      | `category` dtype, downcast numbers, `usecols`                      |
| Big file                         | `read_csv(chunksize=...)` or PySpark                               |
| SettingWithCopyWarning           | Use `.loc` on the original, or `.copy()` the slice                 |

---

# 19. Mock Test (Self-Check)

**1. `df.loc[0:3]` vs `df.iloc[0:3]` with the default index – how many rows does each return?**

<details><summary>Answer</summary>

`loc` returns **4 rows** (labels 0–3, end included); `iloc` returns **3 rows** (positions 0–2, end excluded).

</details>

**2. You want each row to show its city's total amount. Which method?**
a) `agg`  b) `transform`  c) `filter`  d) `pivot`

<details><summary>Answer</summary>

**b) `transform`** – it returns a value for every row, keeping the original shape.

</details>

**3. How do you find rows in the source that are missing in the target?**

<details><summary>Answer</summary>

`source.merge(target, on="id", how="left", indicator=True)` and keep rows where `_merge == "left_only"`.

</details>

**4. A 20 GB CSV must be processed on a laptop with 8 GB RAM. What do you do?**

<details><summary>Answer</summary>

Read it with `chunksize` and process chunk by chunk (and only the needed `usecols`), or use PySpark / DuckDB. Convert to Parquet for later reads.

</details>

**5. Why is `df.apply(func, axis=1)` slow and what do you use instead?**

<details><summary>Answer</summary>

It runs a Python function once per row. Use **vectorised** column operations, `np.where` / `np.select`, or `map` for lookups.

</details>
