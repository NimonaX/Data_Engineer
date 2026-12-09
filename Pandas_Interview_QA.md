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

---

## Q3. What is the index?

The **row labels** of a DataFrame (by default 0, 1, 2…). It's used for lookups with `.loc`, alignment in joins, and time-series operations.

```python
df = df.set_index("student_id")   # use a column as the index
df = df.reset_index()             # move the index back to a column
```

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

---

## Q2. Read a file too big for memory

```python
for chunk in pd.read_csv("big.csv", chunksize=100_000):
    process(chunk)          # each chunk is a DataFrame of 100,000 rows
```

Full example with writing: [ETL file → chunking](Data_Engineering_ETL_Pipelines_Interview_QA.md#q2-process-a-large-csv-file-chunking).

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

---

# 10. GroupBy and Aggregation

## Q1. How does `groupby` work?

**Split → Apply → Combine**: split rows into groups, apply a function to each group, combine the results.

```python
df.groupby("city")["amount"].sum()
df.groupby("city")["amount"].agg(["sum", "mean", "count"])
df.groupby(["city", "month"])["amount"].sum().reset_index()
```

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

---

## Q4. Count vs size vs nunique

- `count()` – non-null values.
- `size()` – all rows, including nulls.
- `nunique()` – distinct values.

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

---

## Q2. Reconciliation with `indicator=True` (very useful)

```python
recon = pd.merge(source, target, on="student_id", how="outer", indicator=True)

recon["_merge"].value_counts()
missing_in_target = recon[recon["_merge"] == "left_only"]
extra_in_target   = recon[recon["_merge"] == "right_only"]
```

`_merge` values: `"both"`, `"left_only"`, `"right_only"`.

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

---

## Q4. Join problems to watch for

- **Duplicate keys** on both sides → rows multiply (many-to-many). Check with `validate="one_to_many"`:

```python
pd.merge(students, payments, on="student_id", how="left", validate="one_to_many")
# raises an error if student_id is duplicated in `students`
```

- **Same column names** on both sides → get suffixes `_x`, `_y` (control with `suffixes=("_src", "_tgt")`).
- **Different key types** (`int` vs `str`) → no matches. Align types first.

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

---

## Q2. Reduce memory usage

```python
df.memory_usage(deep=True).sum() / 1024**2           # MB used

df["city"] = df["city"].astype("category")           # few distinct values repeated many times
df["student_id"] = pd.to_numeric(df["student_id"], downcast="integer")
df["amount"] = pd.to_numeric(df["amount"], downcast="float")
```

A `city` column with 10 distinct values over 10 million rows can shrink by **90%+** as `category`.

---

## Q3. Why is `apply` slow?

It calls a Python function **once per value / row**. Vectorised operations run in optimised C code (NumPy) on the whole column at once – often **10–100× faster**.

```python
# slow
df["total"] = df.apply(lambda r: r["amount"] * 1.18, axis=1)
# fast
df["total"] = df["amount"] * 1.18
```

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

---

## Q2. `NaN` behaviour

- `NaN != NaN` → use `isna()`, never `== np.nan`.
- An int column with a missing value becomes **float** (`101` → `101.0`). Use the nullable type `"Int64"` to keep integers.
- `sum()` skips `NaN` by default; `count()` excludes it.

---

## Q3. `inplace=True`

Avoid it – it doesn't save memory in most cases and breaks method chaining. Prefer `df = df.dropna()`.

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

---

## Scenario 6: Monthly revenue with month-over-month growth

```python
df["paid_on"] = pd.to_datetime(df["paid_on"])

monthly = (df.groupby(df["paid_on"].dt.to_period("M"))["amount"]
             .sum()
             .reset_index(name="revenue"))
monthly["growth_pct"] = (monthly["revenue"].pct_change() * 100).round(2)
```

---

## Scenario 7: Top 2 payments in each city

```python
top2 = (df.sort_values("amount", ascending=False)
          .groupby("city")
          .head(2))
```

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
