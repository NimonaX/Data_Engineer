# Data Management & Source of Truth – Data Engineer Interview Q&A

Interview-ready answers in simple English, with examples, for quick revision.

## Table of Contents

- [Part 1 – Data Management Concepts](#part-1--data-management-concepts)
  1. [Master Data Management (MDM)](#1-what-is-master-data-management-mdm)
  2. [Data Governance](#2-what-is-data-governance)
  3. [Data Lineage](#3-what-is-data-lineage)
  4. [Data Deduplication](#4-what-is-data-deduplication)
  5. [Data Profiling](#5-what-is-data-profiling)
  6. [Data Catalog](#6-what-is-a-data-catalog)
  7. [Data Drift](#7-what-is-data-drift)
  8. [Idempotency](#8-what-is-idempotency)
  9. [Incremental Loading](#9-what-is-incremental-loading)
  10. [Data Validation](#10-what-is-data-validation)
- [Quick Revision – Cheat Sheet](#quick-revision--cheat-sheet)
- [Part 2 – Source of Truth & Data Management](#part-2--source-of-truth--data-management)
- [Part 3 – Scenario-Based Questions](#part-3--scenario-based-questions)
- [Part 4 – Practical SQL Questions](#part-4--practical-sql-questions)
- [Part 5 – Explaining the Whole Topic in an Interview](#part-5--explaining-the-whole-topic-in-an-interview)
- [Part 6 – Mock Interview (Self-Test)](#part-6--mock-interview-self-test)

---

# Part 1 – Data Management Concepts

## 1. What is Master Data Management (MDM)?

**Answer:**

Master Data Management is a process of managing important business data in a centralised and standardised way. It ensures that critical business entities like customers, employees, products, suppliers, and branches have a single, consistent version across different systems.

**Example:**

Suppose a company stores customer information in CRM, ERP, and billing systems. The same customer may have different names or contact details in each system.

Using MDM, we maintain one standard customer record and synchronise it across all systems.

**Key benefits:**

- Eliminates duplicate records.
- Maintains consistent data.
- Creates a single source of truth.
- Improves data accuracy.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, Master Data Management means managing the most important business entities, like customers, products, employees and suppliers, in one centralised and standardised way.

In real companies, the same customer can be stored in CRM, ERP and billing systems, and each system may have a different name or contact details for that customer. This leads to duplicates and confusing reports.

As a Data Engineer, I would bring the records from these systems together, standardise them, match and remove duplicates, and apply business rules to build one standard customer record. Then that master record is synchronised back across all the systems.

The benefit is that every team works with one consistent and accurate version of the customer, so MDM becomes the base for a single source of truth.

</details>

---

## 2. What is Data Governance?

**Answer:**

Data Governance is a set of policies, rules, and processes used to manage data properly across an organisation.

It defines who owns the data, who can access it, how data should be stored, and what standards should be followed to maintain data quality and security.

**Example:**

In a banking organisation:

- Customer data is owned by the customer management team.
- Only authorised employees can access sensitive customer information.
- Data must follow standard formats.
- Data quality rules must be maintained.

**Key benefits:**

- Improves data security.
- Defines data ownership.
- Maintains data quality.
- Ensures regulatory compliance.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, Data Governance is a set of policies, rules and processes that decide how data is managed across an organisation.

It answers simple questions: who owns the data, who can access it, how it should be stored, and which standards it must follow for quality and security. Without governance, data ends up in different formats and sensitive data can be exposed.

For example, in a bank, customer data is owned by the customer management team, only authorised employees can access sensitive customer information, and data must follow standard formats and quality rules.

As a Data Engineer, I support governance by applying the access rules, following the agreed data standards, and building quality checks into my pipelines.

Overall, governance improves security, makes ownership clear, and helps the organisation stay compliant with regulations.

</details>

---

## 3. What is Data Lineage?

**Answer:**

Data Lineage is the process of tracking data from its original source to its final destination. It helps us understand where the data comes from, what transformations are applied, and where the data is used.

**Example:**

Suppose we build an AWS data pipeline:

1. Data comes from an on-premise SQL Server.
2. AWS DMS moves data into Amazon S3.
3. AWS Glue performs transformations using PySpark.
4. Processed data is stored in Amazon Redshift.
5. Power BI uses the data for reporting.

```
SQL Server (on-prem) → AWS DMS → Amazon S3 → AWS Glue (PySpark) → Amazon Redshift → Power BI
```

Data Lineage helps us track the complete data flow and transformations.

**Key benefits:**

- Helps in debugging.
- Improves transparency.
- Supports auditing.
- Helps identify the impact of changes.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, Data Lineage means tracking data from its original source to its final destination, including every transformation applied on the way.

It matters because when a report shows a wrong number, we need to know where that number came from and which step changed it.

For example, in an AWS pipeline, data moves from an on-premise SQL Server through AWS DMS into Amazon S3, AWS Glue transforms it using PySpark, it is loaded into Amazon Redshift, and finally Power BI uses it for reporting. Lineage lets me see this complete flow.

As a Data Engineer, I use lineage to debug issues faster, to support audits, and to check the impact before changing a table or column, so I know which downstream reports will be affected.

So lineage gives transparency and confidence in the data.

</details>

---

## 4. What is Data Deduplication?

**Answer:**

Data Deduplication is the process of identifying and removing duplicate records from a dataset. It ensures that the same information is not stored multiple times unnecessarily.

**Example:**

| Customer ID | Name  | Email           |
| ----------- | ----- | --------------- |
| 101         | Rahul | rahul@gmail.com |
| 102         | Rahul | rahul@gmail.com |
| 103         | Amit  | amit@gmail.com  |

Here, Rahul's record is duplicated. We can identify duplicates using email or customer ID and retain only the correct record based on business rules.

**PySpark example:**

```python
df = df.dropDuplicates(["email"])
```

**Key benefits:**

- Reduces storage.
- Improves data quality.
- Prevents incorrect reporting.
- Maintains unique records.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, Data Deduplication is the process of identifying and removing duplicate records, so that the same information is not stored multiple times.

Duplicates usually come from multiple sources or repeated loads, and they cause wrong counts, incorrect reporting and extra storage.

As a Data Engineer, I first decide which key defines a duplicate, for example customer ID or email. Then I identify the duplicates and keep only the correct record based on business rules. In PySpark, a simple way is the `dropDuplicates` function on the key columns, and in SQL I can find them using `GROUP BY` with `HAVING COUNT(*) > 1`.

This keeps records unique, improves data quality, and prevents incorrect reports.

</details>

---

## 5. What is Data Profiling?

**Answer:**

Data Profiling is the process of analysing a dataset to understand its structure, quality, completeness, and patterns.

It helps us identify missing values, duplicate records, incorrect formats, and unusual values before processing the data.

**Example:**

Suppose we receive customer data with 10,000 records. During data profiling, we identify:

- 500 records have missing email addresses.
- 100 records have duplicate customer IDs.
- 200 records have invalid phone numbers.
- Some records have incorrect date formats.

Based on these findings, we apply data-cleaning rules before loading the data into the warehouse.

**Key benefits:**

- Identifies data quality issues.
- Helps understand datasets.
- Improves ETL reliability.
- Supports data validation.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, Data Profiling means analysing a dataset to understand its structure, quality, completeness and patterns before I start processing it.

It is important because if I load data without knowing its problems, those problems go straight into the warehouse and the reports.

For example, if I receive 10,000 customer records, profiling may show that 500 have missing email addresses, 100 have duplicate customer IDs, 200 have invalid phone numbers, and some have incorrect date formats.

As a Data Engineer, I use these findings to decide my data-cleaning and validation rules before loading the data into the warehouse.

So profiling helps me understand the dataset early and makes the ETL pipeline more reliable.

</details>

---

## 6. What is a Data Catalog?

**Answer:**

A Data Catalog is a centralised repository that stores information about available datasets, such as table names, column names, data types, descriptions, owners, and locations. This information is called **metadata**.

It helps data engineers, analysts, and business users discover and understand available data.

**Example:**

In AWS, we use the **AWS Glue Data Catalog** to store metadata about tables and databases.

Suppose we have customer data stored in Amazon S3. An AWS Glue Crawler can scan the data and automatically create table definitions in the Glue Data Catalog. We can then query that data using Amazon Athena.

**Key benefits:**

- Helps discover datasets.
- Maintains metadata.
- Improves data accessibility.
- Supports data governance.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a Data Catalog is a centralised repository of metadata, which means information about the data, such as table names, column names, data types, descriptions, owners and locations.

As the number of datasets grows, people struggle to find the right data and to understand what each column means. A catalog solves this by making data easy to discover.

In AWS, I use the AWS Glue Data Catalog. For example, if customer data is stored in Amazon S3, a Glue Crawler can scan it and automatically create table definitions in the catalog, and then I can query that data using Amazon Athena.

The benefit is better data discovery and accessibility, and it also supports data governance.

</details>

---

## 7. What is Data Drift?

**Answer:**

Data Drift refers to changes in the characteristics, patterns, or distribution of data over time. It means that the incoming data is different from the historical data.

**Example:**

- An e-commerce company normally receives 1,000 orders per day, but suddenly it starts receiving 10,000 orders per day. This could indicate a change in business activity or an unexpected data issue.
- The percentage of missing customer email addresses suddenly increases from 2% to 30%.

We can monitor such changes using data quality checks and alerts.

**Key benefits of monitoring data drift:**

- Identifies unexpected changes.
- Detects data quality problems.
- Helps maintain reliable pipelines.
- Supports machine learning model performance.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, Data Drift means that the characteristics, patterns or distribution of incoming data change over time compared to the historical data.

This matters because the pipeline may still run successfully while the data itself has changed. That could be a real business change or a hidden data issue, and it can also affect machine learning models trained on the old patterns.

For example, an e-commerce company normally receives 1,000 orders per day and suddenly receives 10,000, or missing customer emails jump from 2% to 30%.

As a Data Engineer, I monitor such metrics with data quality checks and set up alerts when the values move outside the normal pattern, so the team can investigate quickly.

This helps catch unexpected problems early and keeps pipelines reliable.

</details>

---

## 8. What is Idempotency?

**Answer:**

Idempotency means that executing the same operation multiple times produces the same final result without creating unintended duplicate effects.

It is especially important in ETL pipelines because sometimes jobs fail and need to be rerun.

**Example:**

Suppose we process 1,000 customer records and load them into a database. Due to a network issue, the ETL job fails after loading the records. When we rerun the job, we should not insert the same 1,000 records again.

We can achieve idempotency using:

- Primary keys.
- Upsert operations.
- MERGE statements.
- Unique constraints.
- Process tracking.

**SQL example:**

```sql
MERGE INTO target_customers t
USING source_customers s
ON t.customer_id = s.customer_id

WHEN MATCHED THEN
    UPDATE SET t.name = s.name

WHEN NOT MATCHED THEN
    INSERT (customer_id, name)
    VALUES (s.customer_id, s.name);
```

**Key benefits:**

- Prevents duplicate records.
- Makes pipelines reliable.
- Supports safe job retries.
- Maintains data consistency.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, Idempotency means that if I run the same operation multiple times, the final result stays the same, without creating duplicate effects.

This is very important in ETL because jobs fail and get rerun. For example, if a job loads 1,000 customer records and then fails due to a network issue, the rerun should not insert the same 1,000 records again.

As a Data Engineer, I make loads idempotent by using primary keys and unique constraints, and by using upsert or `MERGE` statements, which update a record if it already exists and insert it if it does not. I also keep process tracking so I know what has already been loaded.

The benefit is that job retries are safe, there are no duplicates, and the data stays consistent.

</details>

---

## 9. What is Incremental Loading?

**Answer:**

Incremental Loading is an ETL technique where we process only new or modified records instead of processing the entire dataset every time.

It helps reduce processing time, resource consumption, and infrastructure costs.

**Example:**

Suppose we have 10 lakh customer records in a database. Every day, only 5,000 new or updated records are available.

Instead of processing all 10 lakh records, we process only those 5,000 records using a timestamp or CDC (Change Data Capture).

**SQL example:**

```sql
SELECT *
FROM customers
WHERE updated_at > '2026-12-06 00:00:00';
```

We can implement incremental loading using:

- Timestamp columns.
- Auto-incrementing IDs.
- CDC (Change Data Capture).
- Database transaction logs.

**Key benefits:**

- Faster ETL processing.
- Reduces resource consumption.
- Saves infrastructure costs.
- Supports scalable pipelines.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, Incremental Loading means processing only the new or modified records instead of processing the entire dataset every time.

This matters because full loads become slow and expensive as data grows. For example, if a table has 10 lakh customer records but only 5,000 are new or updated each day, there is no need to process all 10 lakh.

As a Data Engineer, I identify the changed records using a timestamp column like `updated_at`, an auto-incrementing ID, or CDC, which is Change Data Capture using the database transaction logs. I keep track of the last loaded point, so the next run continues from there.

This gives faster ETL, lower resource consumption, lower infrastructure cost, and pipelines that scale well.

</details>

---

## 10. What is Data Validation?

**Answer:**

Data Validation is the process of checking whether incoming data satisfies predefined business rules and quality requirements before storing or processing it.

It ensures that data is accurate, complete, consistent, and in the expected format.

**Example:**

Suppose we are processing customer data. We define the following validation rules:

- Customer ID should not be NULL.
- Email should follow a valid email format.
- Age should be greater than zero.
- Phone number should contain the expected number of digits.
- Customer ID should be unique.

If a record fails validation, we can reject it or move it to a separate **error / quarantine table** for further investigation.

**PySpark example:**

```python
from pyspark.sql.functions import col

valid_df = df.filter(
    col("customer_id").isNotNull() &
    (col("age") > 0)
)

invalid_df = df.subtract(valid_df)
```

**Key benefits:**

- Improves data accuracy.
- Prevents invalid records.
- Maintains business rules.
- Improves pipeline reliability.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, Data Validation means checking whether incoming data satisfies predefined business rules and quality requirements before storing or processing it.

It matters because even a few bad records, like a NULL customer ID, can break joins and give wrong reports.

As a Data Engineer, I define clear rules. For example, customer ID should not be NULL and should be unique, email should follow a valid format, age should be greater than zero, and phone numbers should have the expected number of digits. In PySpark, I filter out the valid records, and the records that fail go to a separate error or quarantine table so they can be investigated.

This keeps the data accurate and consistent and makes the pipeline more reliable.

</details>

---

# Quick Revision – Cheat Sheet

| Question               | One-line answer                                                  |
| ---------------------- | ---------------------------------------------------------------- |
| Master Data Management | Managing critical business entities consistently across systems. |
| Data Governance        | Defining policies, ownership, access, and data standards.        |
| Data Lineage           | Tracking data from source to destination.                        |
| Data Deduplication     | Identifying and removing duplicate records.                      |
| Data Profiling         | Analysing data structure, quality, and patterns.                 |
| Data Catalog           | A centralised repository of metadata.                            |
| Data Drift             | Changes in data patterns or distributions over time.             |
| Idempotency            | Repeated execution without unintended duplicate effects.         |
| Incremental Loading    | Processing only new or changed records.                          |
| Data Validation        | Checking data against predefined rules.                          |

---

# Part 2 – Source of Truth & Data Management

This topic is very important for a Data Engineer / Data Architect interview. The interviewer wants to understand how you manage data coming from multiple systems, maintain accuracy, remove duplication, and create one trusted source of data for the entire organisation.

## 1. What is a Source of Truth?

**Interview question:** What do you mean by Source of Truth?

**Answer:**

A Source of Truth is a centralised and trusted place where an organisation maintains accurate, consistent, and updated data.

In an organisation, data might come from different systems such as CRM, ERP, payment applications, Excel files, and databases. If every system maintains different information about the same customer, it can create inconsistencies.

To solve this problem, we integrate data from different systems, validate it, remove duplicates, standardise it, and maintain a trusted centralised database or data warehouse.

**Example:**

| System  | Customer Name | Phone      |
| ------- | ------------- | ---------- |
| CRM     | Rahul Sharma  | 9876543210 |
| Billing | Rahul S.      | 9876543210 |
| Sales   | Rahul Sharma  | 9999999999 |

Here, customer information is inconsistent. As a Data Engineer, I would:

1. Extract customer data from all three systems.
2. Standardise customer names and phone numbers.
3. Identify duplicate customer records.
4. Apply business rules to select the correct information.
5. Create a master customer record.
6. Store the final trusted record in a centralised database or data warehouse.

Now, all reporting and analytics teams can use the same trusted customer information.

**Important terms:**

- **Source of Truth:** Trusted source of data.
- **Master Data:** Important business entities such as customers, products, and employees.
- **MDM (Master Data Management):** Process of managing master data consistently across systems.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, Source of Truth means maintaining one trusted and centralised place where the organisation keeps accurate, consistent and updated data.

In real-world scenarios, data comes from multiple systems like CRM, ERP, payment applications, databases and Excel files. The same customer may have a different name or phone number in each system, which creates inconsistencies.

As a Data Engineer, I would extract the data from all these systems, standardise names and formats, identify duplicate records, and apply business rules to select the correct information and create a master record.

Then I would store that trusted record in a centralised database or data warehouse.

Finally, all reporting and analytics teams use the same trusted data, so everyone sees the same numbers.

</details>

---

## 2. How do you integrate data from multiple sources?

**Interview question:** How would you integrate data coming from multiple systems?

**Answer:**

First, I identify all the data sources, understand their structures, and identify common fields between them.

Then I build an ETL or ELT pipeline to extract data, transform it into a standard format, apply validation rules, and load it into a centralised database or data warehouse.

For example, if customer data comes from MySQL, PostgreSQL, APIs, and Excel files, I can use Python, PySpark, or AWS Glue to process and integrate the data.

**Practical architecture – centralised data integration:**

```
 Sources                                    
 ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
 │ MySQL        │ │ PostgreSQL   │ │ REST API     │ │ Excel / CSV  │
 │ Customer data│ │ Transactions │ │ Sales data   │ │ Manual data  │
 └──────┬───────┘ └──────┬───────┘ └──────┬───────┘ └──────┬───────┘
        └────────────────┴───────┬────────┴────────────────┘
                                 ▼
              ┌───────────────────────────────────────┐
              │ ETL / ELT Pipeline                    │
              │ Python · PySpark · AWS Glue           │
              │ Extract → Transform → Validate →      │
              │ Deduplicate                           │
              └───────────────────┬───────────────────┘
                                  ▼
              ┌───────────────────────────────────────┐
              │ Centralised Data Warehouse            │
              │ Amazon Redshift / Snowflake           │
              └───────┬─────────────┬─────────────┬───┘
                      ▼             ▼             ▼
                 Power BI       Analytics       AI / ML
                 (Reports)     (Insights)      (Models)
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, integrating data from multiple sources means bringing data from different systems into one standard format in one centralised place.

The challenge is that every source has its own structure. For example, customer data might come from MySQL, transactions from PostgreSQL, sales data from a REST API, and manual data from Excel files.

First, I would identify all the sources, understand their structures, and find the common fields between them. Then I would build an ETL or ELT pipeline using Python, PySpark or AWS Glue to extract the data, transform it into a standard format, validate it and remove duplicates. Finally, I would load it into a centralised data warehouse like Amazon Redshift or Snowflake.

From there, Power BI reports, analytics and AI or ML models can all use the same integrated data.

</details>

---

## 3. How do you ensure data accuracy, completeness, consistency, and reliability?

**Interview question:** How do you maintain data quality in a data pipeline?

**Answer:**

I maintain data quality by implementing validation checks at different stages of the ETL pipeline. I generally focus on four important areas:

| Data quality | Meaning                                 | Example                           |
| ------------ | --------------------------------------- | --------------------------------- |
| Accuracy     | Data should be correct                  | Correct customer age              |
| Completeness | Required fields should not be missing   | Customer ID cannot be NULL        |
| Consistency  | Data should be the same across systems  | Same customer ID                  |
| Reliability  | Data should be available and dependable | Pipeline should not silently fail |

**Example (Pandas checks on 10,000 customer records):**

```python
# Check missing customer IDs
df[df["customer_id"].isnull()]

# Check duplicate customer IDs
df[df.duplicated(["customer_id"], keep=False)]

# Check invalid email addresses
df[~df["email"].str.contains("@", na=False)]

# Check total records
print(len(df))
```

I also maintain rejected records separately so that invalid data can be investigated and corrected instead of silently being discarded.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, maintaining data quality means making sure the data is accurate, complete, consistent and reliable.

Accuracy means the data is correct, completeness means required fields like customer ID are not missing, consistency means the data is the same across systems, and reliability means the pipeline is dependable and does not silently fail.

As a Data Engineer, I add validation checks at different stages of the ETL pipeline. For example, on customer data I check for missing customer IDs, duplicate customer IDs, invalid email addresses and the total record count, using Pandas.

I also keep rejected records separately, so invalid data can be investigated and corrected instead of silently being discarded.

This way, the business can trust the data that reaches their reports.

</details>

---

## 4. What is Data Reconciliation?

**Interview question:** How do you perform data reconciliation between source and target systems?

**Answer:**

Data reconciliation is the process of comparing data between the source and target systems to ensure that all records and values have been transferred correctly.

For example: the source database contains 10,000 transaction records, but after ETL processing, the target warehouse contains only 9,800 records — a difference of 200 records. I would:

1. Compare source and target record counts.
2. Identify missing records.
3. Check rejected records and validation failures.
4. Compare important business values such as transaction amounts.
5. Check duplicate records.
6. Reprocess missing records if required.

**Example reconciliation:**

| Metric               | Source   | Target   | Status |
| -------------------- | -------- | -------- | ------ |
| Total records        | 10,000   | 10,000   | Match  |
| Transaction amount   | ₹50 lakh | ₹50 lakh | Match  |
| Duplicate records    | 0        | 0        | Match  |
| Missing customer IDs | 0        | 0        | Match  |

A successful reconciliation indicates that source and target data are aligned for the checks performed.

> **Important:** We should not compare only record counts. We should also compare business-level values, aggregates, and individual records where necessary.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, Data Reconciliation is comparing data between the source and target systems to make sure all records and values were transferred correctly.

For example, if the source has 10,000 transaction records but the target warehouse has only 9,800, I need to find out what happened to those 200 records.

First, I would compare the record counts and identify the missing records. Then I would check rejected records and validation failures, compare important business values like transaction amounts, and check for duplicates. Finally, I would reprocess the missing records if required.

One important point is that matching counts alone is not enough. I also compare business-level values, aggregates, and individual records where necessary.

This gives confidence that the target data really matches the source.

</details>

---

## 5. How do you manage historical data?

**Interview question:** Suppose a customer's information changes. How will you maintain historical records?

**Answer:**

I use historical data management techniques to maintain previous versions of records instead of simply overwriting the existing data. One common approach is **SCD (Slowly Changing Dimensions)**, used in data warehousing.

- **SCD Type 1:** Overwrite the old value with the new value. No history is maintained.
- **SCD Type 2:** Create a new record whenever important information changes. Previous records are maintained.
- **SCD Type 3:** Maintain limited history using additional columns.

**Example:** A customer changes their city from Mumbai to Pune.

**SCD Type 1 – Old value overwritten**

| Customer | City |
| -------- | ---- |
| Rahul    | Pune |

**SCD Type 2 – Historical records maintained**

| Customer | City   | Start Date | End Date | Current |
| -------- | ------ | ---------- | -------- | ------- |
| Rahul    | Mumbai | Jan 2024   | Mar 2025 | No      |
| Rahul    | Pune   | Apr 2025   | NULL     | Yes     |

This allows the organisation to understand where the customer was living at a particular point in time.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, managing historical data means keeping the previous versions of a record instead of simply overwriting it when something changes.

The common approach in data warehousing is Slowly Changing Dimensions. SCD Type 1 just overwrites the old value, so no history is kept. SCD Type 2 creates a new record whenever important information changes and keeps the old one. SCD Type 3 keeps limited history using additional columns.

For example, if a customer moves from Mumbai to Pune, with SCD Type 2 I would close the Mumbai record with an end date and mark it as not current, and insert a new Pune record with a start date and mark it as current.

This allows the business to know where the customer was living at any particular point in time.

</details>

---

## 6. How do you monitor data quality?

**Interview question:** How would you identify data quality issues in production?

**Answer:**

I implement automated data quality checks and monitoring in the ETL pipeline. For example:

- Check NULL values.
- Check duplicate records.
- Validate data types.
- Check unexpected values.
- Monitor source and target record counts.
- Monitor pipeline execution time.
- Track failed and rejected records.

I can use Python, SQL, AWS Glue Data Quality, CloudWatch, or tools like Great Expectations.

If a validation fails, I can log the error, move invalid records into a quarantine or reject table, and notify the concerned team through SNS or email. This helps identify data quality issues before they affect business reports.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, monitoring data quality means having automated checks in the pipeline that catch issues in production before they affect business reports.

As a Data Engineer, I check for NULL values, duplicate records, wrong data types and unexpected values. I also monitor source and target record counts, pipeline execution time, and the number of failed and rejected records.

For tools, I can use Python, SQL, AWS Glue Data Quality, CloudWatch, or Great Expectations.

When a validation fails, I log the error, move the invalid records into a quarantine or reject table, and notify the concerned team through SNS or email.

The benefit is that we find data problems early, instead of hearing about them from business users.

</details>

---

## 7. How would you eliminate manual data handling and disconnected data sources?

**Interview question:** Currently, business teams maintain data in multiple Excel files and manually combine them every day. How would you solve this?

**Answer:**

First, I would identify all the Excel files, understand their formats, and identify the common business fields. Then I would develop an automated ETL pipeline using Python or AWS Glue. The pipeline would:

1. Automatically collect Excel files from a centralised S3 location.
2. Read and validate the data.
3. Standardise column names and data formats.
4. Remove duplicate records.
5. Apply business rules.
6. Load clean data into a centralised database or warehouse.
7. Schedule the pipeline using Airflow or AWS services.

Now business teams can access updated data through Power BI dashboards instead of manually combining Excel files.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, this problem is about replacing manual Excel work with an automated and centralised pipeline.

When teams combine many Excel files by hand every day, it is slow and error-prone, and the data stays disconnected.

First, I would identify all the Excel files, understand their formats and find the common business fields. Then I would build an automated ETL pipeline using Python or AWS Glue that collects the files from a centralised S3 location, validates the data, standardises column names and formats, removes duplicates, applies business rules, and loads the clean data into a centralised database or warehouse. Finally, I would schedule it using Airflow or AWS services.

Now business teams simply open Power BI dashboards with updated data instead of combining Excel files manually.

</details>

---

## 8. How do you build a scalable data foundation for reporting, analytics, and AI?

**Interview question:** How would you design a data foundation that supports reporting, analytics, automation, and AI?

**Answer:**

I would design a centralised data platform where data from multiple sources is collected, processed, validated, and stored in a structured manner. I generally divide the architecture into layers:

| Layer             | Purpose                                  |
| ----------------- | ---------------------------------------- |
| Source Layer      | Collect data from APIs, databases, files |
| Raw Layer         | Store original data                      |
| Processing Layer  | Clean, transform, validate data          |
| Curated Layer     | Store business-ready data                |
| Consumption Layer | Reporting, analytics, AI/ML              |

For example, I can use Amazon S3 for raw and processed data, AWS Glue or PySpark for transformation, and Redshift for analytical queries.

Power BI can consume curated data for reporting, while AI/ML applications can use the same trusted data for model training, predictions, and RAG-based applications.

The main objective is to create a reusable, scalable, and reliable data platform.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a scalable data foundation is a centralised data platform where data from multiple sources is collected, processed, validated and stored in a structured way, so it can be reused for many purposes.

I usually design it in layers. A source layer collects data from APIs, databases and files. A raw layer stores the original data. A processing layer cleans, transforms and validates it. A curated layer stores business-ready data. And a consumption layer serves reporting, analytics and AI or ML.

For example, I can use Amazon S3 for raw and processed data, AWS Glue or PySpark for transformation, and Redshift for analytical queries. Power BI uses the curated data for reporting, and AI applications use the same trusted data for model training, predictions and RAG-based applications.

The main goal is a reusable, scalable and reliable data platform.

</details>

---

# Part 3 – Scenario-Based Questions

Interviewers often give real-world business situations rather than asking only definitions.

## Scenario 1: Different departments have different customer information

**Interviewer:** Your organisation has three departments: Sales, Finance, and Marketing. All three maintain separate customer databases, and customer details are different in each system. How would you solve this?

**Answer:**

First, I would identify the customer data available in all three systems and understand the differences. Then I would define a common customer structure and identify a unique customer identifier.

I would integrate all three sources using ETL pipelines, perform data cleansing and deduplication, and apply business rules to identify the correct customer information.

Finally, I would maintain a master customer table in a centralised data warehouse, which would act as the trusted source for reporting and analytics.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, this is a classic master data problem, where there is no single trusted customer record.

First, I would study the customer data in the Sales, Finance and Marketing systems and understand where they differ. Then I would define a common customer structure and identify a unique customer identifier.

Next, I would integrate all three sources using ETL pipelines, perform data cleansing and deduplication, and apply business rules to identify the correct customer information.

Finally, I would maintain a master customer table in a centralised data warehouse, which acts as the trusted source for reporting and analytics.

To stop this from happening again, all departments would use this master customer table instead of maintaining their own versions.

</details>

---

## Scenario 2: Source and target record counts are different

**Interviewer:** Your source database has 1 lakh records, but your target database has only 95,000 records. What will you do?

**Answer:**

First, I would not assume that the ETL pipeline has failed completely. I would investigate the difference by checking:

1. Whether all source records were extracted.
2. Whether any records failed during transformation.
3. Whether any records were rejected due to validation rules.
4. Whether duplicate records were removed.
5. Whether incremental loading missed some records.

I would compare source and target data using primary keys and reconciliation queries. After identifying the root cause, I would reprocess the missing records and verify the final counts.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a count difference does not automatically mean the ETL pipeline failed completely, so I would investigate before reacting.

First, I would check whether all 1 lakh source records were actually extracted. Then I would check whether any records failed during transformation, were rejected by validation rules, were removed as duplicates, or were missed by the incremental loading logic.

Next, I would compare source and target using primary keys and reconciliation queries to find exactly which records are missing.

Finally, after finding the root cause, I would reprocess the missing records and verify the final counts again.

To prevent it in future, I would add automated reconciliation checks on counts and key business values after every load, with alerts when they do not match.

</details>

---

## Scenario 3: Two systems have different values for the same customer

**Interviewer:** CRM shows a customer's phone number as 9876543210, but the billing system shows 9999999999. Which value will you consider correct?

**Answer:**

I would not randomly select one value. First, I would understand the business rules and identify which system is the **authoritative source** for customer contact information.

For example, if CRM is the official system responsible for maintaining customer contact details, I would use CRM as the trusted source.

I would also maintain source information, timestamps, and audit history so that changes can be tracked.

This is called defining **data ownership** and **data survivorship rules**.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, I should never select one value randomly. The answer depends on business rules and data ownership.

First, I would understand the business rules and identify which system is the authoritative source for customer contact information. For example, if CRM is the official system responsible for maintaining contact details, I would use the CRM phone number as the trusted value.

Then I would apply this as a rule in the pipeline, so the same decision is taken automatically every time there is a conflict.

I would also maintain the source information, timestamps and audit history, so every change can be tracked.

This is called defining data ownership and data survivorship rules, and it keeps the customer data consistent.

</details>

---

## Scenario 4: Business wants historical reports

**Interviewer:** A customer changed their city three times. The business wants to know the customer's city during the previous financial year. How will you handle this?

**Answer:**

I would implement **SCD Type 2** in the data warehouse. Whenever the customer's city changes, I would expire the previous record and insert a new record with effective start and end dates.

This allows us to retrieve historical customer information based on a particular date.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, this is a historical tracking requirement, and the right approach is SCD Type 2 in the data warehouse.

Whenever the customer's city changes, I would not overwrite the old value. Instead, I would expire the previous record by setting its end date, and insert a new record with the new city and a new effective start date.

So if the customer changed city three times, the table keeps a separate row for each city, each with its own start and end dates.

To answer the business question, I would simply pick the record whose effective dates cover the previous financial year.

This way, we can always retrieve the customer's information as it was on any particular date.

</details>

---

## Scenario 5: Daily reports show different revenue numbers

**Interviewer:** Finance reports ₹50 lakh revenue, but the Sales dashboard shows ₹55 lakh. How would you investigate?

**Answer:**

First, I would identify the business definitions used by both departments. For example, Finance might calculate revenue after cancellations and refunds, whereas Sales might include gross sales.

Then I would check:

- Source systems used by both reports.
- Date filters and time zones.
- Duplicate transactions.
- Cancelled and refunded transactions.
- Revenue calculation logic.
- ETL transformation rules.

After identifying the difference, I would define a common business metric for revenue and make sure both dashboards use the same approved calculation.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, when two departments show different revenue numbers, the cause is usually a different business definition, not only a technical bug.

First, I would understand how each department defines revenue. For example, Finance might calculate revenue after cancellations and refunds, whereas Sales might include gross sales.

Then I would check the source systems used by both reports, the date filters and time zones, duplicate transactions, cancelled and refunded transactions, the revenue calculation logic, and the ETL transformation rules.

Finally, after identifying the difference, I would define a common business metric for revenue and make sure both dashboards use the same approved calculation.

To prevent this again, that approved definition would be maintained in one central place and reused across all reports.

</details>

---

## Scenario 6: A source system sends duplicate records every day

**Interviewer:** Your source API sends the same transaction records multiple times. How will you prevent duplicates in the target database?

**Answer:**

I would implement an **idempotent** data loading process.

First, I would identify a unique transaction ID or business key. Before inserting records, I would check whether the transaction already exists in the target table.

I can use SQL MERGE or UPSERT operations to insert new records and update existing records when required.

I would also maintain unique constraints and track processed records to prevent duplicate loading during pipeline retries.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the solution is to make the data load idempotent, so the same record can arrive many times but is stored only once.

First, I would identify a unique transaction ID or business key. Then, before inserting records, I would check whether that transaction already exists in the target table.

For the load itself, I would use a SQL `MERGE` or upsert operation, which inserts new records and updates existing records when required.

I would also maintain unique constraints on the target table and track processed records, so even pipeline retries do not create duplicates.

This way, the target table stays clean no matter how many times the source sends the same data.

</details>

---

# Part 4 – Practical SQL Questions

Suppose you have a `customers` table:

| customer_id | customer_name | email           | city   |
| ----------- | ------------- | --------------- | ------ |
| 101         | Rahul         | rahul@gmail.com | Mumbai |
| 102         | Amit          | amit@gmail.com  | Pune   |
| 103         | Rahul         | rahul@gmail.com | Mumbai |
| 104         | Priya         | NULL            | Delhi  |

**Q1. Find duplicate customer records.**

```sql
SELECT email, COUNT(*) AS total
FROM customers
GROUP BY email
HAVING COUNT(*) > 1;
```

**Q2. Find records where email is missing.**

```sql
SELECT *
FROM customers
WHERE email IS NULL;
```

**Q3. Find total records in the customer table.**

```sql
SELECT COUNT(*)
FROM customers;
```

**Q4. Find customers whose email is duplicated and display all their records.**

```sql
SELECT *
FROM customers
WHERE email IN (
    SELECT email
    FROM customers
    WHERE email IS NOT NULL
    GROUP BY email
    HAVING COUNT(*) > 1
);
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, this question has two steps: first find which emails are duplicated, and then show the full records for those emails.

So I write an inner query that groups customers by email and uses `HAVING COUNT(*) > 1` to keep only the emails that appear more than once. I also exclude NULL emails, because a missing email is not really a duplicate.

Then the outer query selects all columns from the customers table where the email is `IN` that list.

In the sample data, this returns both Rahul records, 101 and 103, so I can compare them and decide which one to keep based on business rules.

</details>

**Q5. Find customer counts city-wise.**

```sql
SELECT city, COUNT(*) AS customer_count
FROM customers
GROUP BY city;
```

---

# Part 5 – Explaining the Whole Topic in an Interview

**Interviewer:** "Explain your understanding of Source of Truth and Data Management."

**Interview-ready answer:**

> "In my understanding, Source of Truth means maintaining one trusted and centralised source of data across an organisation.
>
> In real-world scenarios, data comes from multiple systems like CRM, ERP, databases, APIs, and Excel files. Sometimes the same information exists in multiple systems with different values, which creates inconsistencies.
>
> As a Data Engineer, my responsibility is to integrate data from these sources using ETL pipelines, standardise the data structure, apply data quality checks, remove duplicates, and maintain consistent business definitions.
>
> I would also implement data reconciliation to compare source and target records, historical data management using techniques like SCD Type 2, and automated monitoring to identify data quality issues.
>
> Finally, I would store the validated data in a centralised data warehouse or data lake so that different departments can use the same trusted data for reporting, analytics, and AI applications."

---

# Part 6 – Mock Interview (Self-Test)

Try answering out loud first, then expand the suggested answer.

**Q1. Two departments show different revenue numbers for the same month. How would you identify and resolve the issue?**

<details>
<summary>Show suggested answer</summary>

Compare metric definitions, source systems, date filters, refunds, cancellations, duplicates, and transformation logic. Establish one approved revenue definition and reuse it across reports.

</details>

---

## Focus Areas

Focus especially on these — they are highly relevant to Data Engineer and Data Architect interviews:

- Source of Truth
- Data Reconciliation
- Data Quality
- SCD Type 2
- Data Governance
- Handling conflicting data between systems
