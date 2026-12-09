# Data Architecture & Modelling – Data Engineer Interview Q&A

Interviewers check whether you can **design a database from scratch, connect multiple systems, remove duplicate data, keep data quality high, and build one trusted source of truth**.

> Topics already explained in [Data_Management_Interview_QA.md](Data_Management_Interview_QA.md) (MDM, Governance, Lineage, Idempotency, SCD Type 2, Reconciliation, Source of Truth) are **linked, not repeated**.
> Sections marked **➕ Added** cover common interview topics that were missing from the original notes.

## Table of Contents

1. [What the Interviewer Is Testing](#1-what-the-interviewer-is-testing)
2. [How to Approach Any Architecture Question](#2-how-to-approach-any-architecture-question)
3. [Theory Questions](#3-theory-questions)
4. [Data Warehouse Modelling](#4-data-warehouse-modelling)
5. [Scenario-Based Questions](#5-scenario-based-questions)
6. [Practical SQL Questions](#6-practical-sql-questions)
7. [Full Design Answer – Step by Step](#7-full-design-answer--step-by-step)
8. [Follow-Up Questions to Be Ready For](#8-follow-up-questions-to-be-ready-for)
9. [Mock Test (Self-Check)](#9-mock-test-self-check)
10. [Revision Priority](#10-revision-priority)

---

# 1. What the Interviewer Is Testing

| Topic                  | What the interviewer wants to know                            |
| ---------------------- | ------------------------------------------------------------- |
| Data architecture      | Can you design an end-to-end data system?                     |
| Data modelling         | Can you identify entities and relationships?                  |
| Database design        | Do you understand primary keys, foreign keys and constraints? |
| Normalisation          | Can you eliminate unnecessary duplication?                    |
| Data warehouse         | Can you design analytical data structures?                    |
| Single source of truth | Can you manage data from multiple systems?                    |
| Data quality           | Can you identify duplicates and inconsistencies?              |
| Scalability            | Can your architecture handle future growth?                   |

---

# 2. How to Approach Any Architecture Question

Don't jump straight to SQL or tool names. Walk through these six steps out loud:

1. **Understand business requirements** – What problem are we solving? What does the business want to achieve?
2. **Identify source systems** – CRM, website, payment gateway, applications, APIs.
3. **Identify entities and relationships** – Student, Course, Payment, Enrollment, Customer, Order.
4. **Design the database structure** – Primary keys, foreign keys, relationships, constraints, data types.
5. **Build integration and quality checks** – ETL/ELT pipelines, validation, deduplication, standardisation.
6. **Plan scalability and governance** – Indexing, partitioning, security, monitoring, future growth.

> **Interview tip:** Explain your *approach* first, then the *technology*. Interviewers want to see your thought process.

---

# 3. Theory Questions

## Q1. What is Data Architecture?

**Answer:**

Data architecture is the overall design of how data is collected, stored, processed, integrated and consumed in an organisation. It defines how systems talk to each other and how data moves from source systems to databases, warehouses and reports.

For example, if an organisation has CRM, website, LMS and payment systems, I would design an architecture that integrates them into one centralised data platform.

**Follow-up: What are the main components?**

| Component        | Examples                         |
| ---------------- | -------------------------------- |
| Data sources     | CRM, APIs, applications          |
| Data ingestion   | Batch, streaming, CDC            |
| Data storage     | S3, RDS, data lake               |
| Data processing  | Python, PySpark, AWS Glue        |
| Data warehouse   | Redshift, Snowflake              |
| Data consumption | Power BI, Tableau, reporting     |

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, data architecture is the overall design of how data is collected, stored, processed, integrated and consumed across an organisation.

It matters because most organisations have many systems, like CRM, website, LMS and payment systems. Without a clear design, each one keeps its own copy of the data and nobody trusts the reports.

As a Data Engineer, I think of it in layers. First the data sources, then ingestion using batch, streaming or CDC, then storage in something like S3 or RDS, processing with Python, PySpark or AWS Glue, a data warehouse like Redshift or Snowflake, and finally consumption through Power BI or Tableau.

So, for example, I would integrate the CRM, website, LMS and payment data into one centralised data platform.

The benefit is that data moves in a controlled and scalable way, and every team reports from the same trusted data.

</details>

---

## Q2. What is Data Modelling?

**Answer:**

Data modelling is designing how data will be organised inside a database. It defines **entities, attributes, relationships, primary keys and foreign keys**.

For example, in an education platform I would create Student, Course, Enrollment and Payment entities. A student can enrol in many courses and a course has many students, so I need an **Enrollment** table to handle that many-to-many relationship.

**Follow-up: What are the three types of data models?**

| Type       | What it contains                                          | Who uses it           |
| ---------- | --------------------------------------------------------- | --------------------- |
| Conceptual | High-level business entities only                         | Business stakeholders |
| Logical    | Attributes, relationships and keys                        | Architects, analysts  |
| Physical   | Actual tables, data types, indexes and constraints        | Engineers, DBAs       |

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, data modelling is designing how data will be organised inside a database. It means defining the entities, their attributes, the relationships between them, and the primary and foreign keys.

It matters because if the model is wrong, we get duplicate data, broken relationships and reports that don't match.

I usually think at three levels. The conceptual model shows only the high-level business entities for stakeholders, the logical model adds attributes, relationships and keys, and the physical model is the actual tables, data types, indexes and constraints that engineers build.

For example, on an education platform I would create Student, Course, Enrollment and Payment entities. Since a student can take many courses and a course has many students, I would add an Enrollment table to handle that many-to-many relationship.

A good model keeps the data consistent and easy to query and extend later.

</details>

---

## Q3. Database (OLTP) vs Data Warehouse (OLAP)

**Answer:**

A database handles day-to-day transactions. A data warehouse is built for analytical reporting and historical analysis.

| Database (OLTP)          | Data Warehouse (OLAP)           |
| ------------------------ | ------------------------------- |
| Transaction processing   | Analytical processing           |
| Frequent INSERT/UPDATE   | Frequent SELECT and aggregation |
| Current operational data | Historical, integrated data     |
| Usually normalised       | Usually dimensional (star)      |
| Used by applications     | Used by BI / reporting          |

**Example:** MySQL stores student registrations and payments. Redshift stores integrated historical data for reporting.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the key difference is that a database, or OLTP system, handles day-to-day transactions, while a data warehouse, or OLAP system, is built for analytical reporting and historical analysis.

An OLTP database deals with frequent inserts and updates on current operational data, so it is usually normalised. A warehouse deals mostly with large SELECT and aggregation queries on integrated historical data, so it is usually modelled as a star schema.

So I would use a database like MySQL behind the application to store student registrations and payments. Then, as a Data Engineer, I would build pipelines to move that data into a warehouse like Redshift, where it is combined with other sources and kept with history for reporting.

Keeping them separate means heavy reports don't slow down the live application, and analysts get data that is designed for analysis.

</details>

---

## Q4. ➕ Added – Data Lake vs Data Warehouse vs Lakehouse

| Data Lake                         | Data Warehouse                     | Lakehouse                                  |
| --------------------------------- | ---------------------------------- | ------------------------------------------ |
| Stores raw data in any format     | Stores cleaned, structured data    | Lake storage + warehouse features          |
| Schema-on-read                    | Schema-on-write                    | Schema enforced on open files              |
| Cheap storage (S3)                | Optimised for SQL analytics        | ACID transactions on S3 (Delta, Iceberg)   |
| Used for ML, exploration          | Used for BI reporting              | One platform for BI + ML                   |

**Answer:**

A data lake keeps raw data cheaply in any format, a warehouse keeps clean structured data for fast reporting, and a lakehouse (for example **Delta Lake** on S3) adds ACID transactions, schema enforcement and time travel on top of lake storage, so one copy of the data serves both BI and ML.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a data lake stores raw data cheaply in any format, a data warehouse stores cleaned and structured data for fast SQL reporting, and a lakehouse combines the two.

A lake like S3 is schema-on-read, so it is great for raw data, exploration and machine learning. A warehouse is schema-on-write and optimised for BI reporting, but it is less flexible for raw data.

A lakehouse, for example Delta Lake or Iceberg on S3, adds ACID transactions, schema enforcement and time travel on top of lake storage.

So I would use a lake for raw landing and ML, a warehouse when the main need is BI reporting, and a lakehouse when I want one copy of the data to serve both BI and ML.

That way we avoid keeping separate copies of the same data, and storage stays cheap.

</details>

---

## Q5. ➕ Added – ETL vs ELT

| ETL                                          | ELT                                                  |
| -------------------------------------------- | ---------------------------------------------------- |
| Transform **before** loading                 | Load raw first, transform **inside** the warehouse   |
| Transformation in Glue / PySpark / Python    | Transformation in SQL (Snowflake, Redshift, dbt)     |
| Good when the target has limited compute     | Good with powerful cloud warehouses                  |
| Raw data is not kept in the target           | Raw data is kept, so you can re-transform later      |

**Answer:** Modern cloud platforms mostly use ELT because warehouse compute is cheap and scalable, and keeping raw data lets us rebuild transformations later. I would still use ETL when data must be cleaned or masked before it lands (for example, sensitive data).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the key difference is where the transformation happens. In ETL we transform the data before loading it, and in ELT we load the raw data first and transform it inside the warehouse.

With ETL, the transformation runs in tools like AWS Glue, PySpark or Python, and the raw data is not kept in the target. With ELT, the transformation is done in SQL inside Snowflake or Redshift, often with dbt, and the raw data stays available.

On modern cloud platforms I would mostly choose ELT, because warehouse compute is cheap and scalable, and keeping the raw data means I can rebuild transformations later if the business logic changes.

But I would still use ETL when data must be cleaned or masked before it lands, for example sensitive data, or when the target has limited compute.

So the choice really depends on the platform and on how sensitive the data is.

</details>

---

## Q6. ➕ Added – Batch vs Streaming

| Batch                                  | Streaming                                     |
| -------------------------------------- | --------------------------------------------- |
| Processes data in scheduled chunks     | Processes data continuously as it arrives     |
| Latency: minutes to hours              | Latency: seconds                              |
| Example: daily sales report            | Example: fraud detection, live dashboards     |
| Tools: Glue, Spark, Airflow            | Tools: Kafka, Kinesis, Spark Streaming        |

**Answer:** I choose based on how fresh the business needs the data. If a daily report is enough, batch is simpler and cheaper. If decisions must happen in seconds, like fraud alerts, I use streaming.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, batch processes data in scheduled chunks, while streaming processes data continuously as it arrives.

Batch has a latency of minutes to hours, so it fits something like a daily sales report, and I would use tools like Glue, Spark and Airflow. Streaming gives a latency of seconds, so it fits fraud detection or live dashboards, with tools like Kafka, Kinesis or Spark Streaming.

As a Data Engineer, I choose based on how fresh the business actually needs the data to be. If a daily report is enough, batch is simpler and cheaper to run and maintain. If decisions must happen in seconds, like a fraud alert, then streaming is worth the extra complexity.

So I always start by asking the business about data freshness before I pick the tool.

</details>

---

## Q7. Single Source of Truth – the key follow-up

The main answer is in [Data_Management_Interview_QA.md → Source of Truth](Data_Management_Interview_QA.md#1-what-is-a-source-of-truth).

**Follow-up: Does a single source of truth mean storing everything in one database?**

No. It means having **consistent, governed and trusted** data. The architecture can use many databases and systems, as long as they share common data definitions and a common identity (for example, one central student ID).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a single source of truth does not mean storing everything in one database. It means having data that is consistent, governed and trusted, wherever it physically lives.

In a real organisation, the architecture will still have many databases and systems, like CRM, LMS and payment systems, and that is fine. The problem only comes when they use different definitions or different IDs for the same thing.

As a Data Engineer, I would make sure all systems share common data definitions and a common identity, for example one central student ID that is mapped to each system's own ID. I would also apply governance, data quality checks and reconciliation so the numbers agree everywhere.

So the goal is one trusted version of each fact, not one giant database.

</details>

---

## Q8. What is Normalisation?

**Answer:**

Normalisation organises tables to **reduce duplication and improve consistency**. Instead of repeating student details for every enrollment, I keep separate Student, Course and Enrollment tables.

| Normal form | Rule (simple words)                                                        |
| ----------- | -------------------------------------------------------------------------- |
| 1NF         | Each column holds one atomic value; no repeating groups                     |
| 2NF         | 1NF + every non-key column depends on the **whole** key (no partial dependency) |
| 3NF         | 2NF + non-key columns don't depend on other non-key columns (no transitive dependency) |

**Bad design (repeating groups – breaks 1NF):**

| Student_ID | Student_Name | Course_1 | Course_2 |
| ---------- | ------------ | -------- | -------- |
| 101        | Rahul        | Python   | SQL      |
| 102        | Amit         | Java     | Python   |

**Better design:**

**Student**

| Student_ID | Student_Name |
| ---------- | ------------ |
| 101        | Rahul        |
| 102        | Amit         |

**Course**

| Course_ID | Course_Name |
| --------- | ----------- |
| 1         | Python      |
| 2         | SQL         |
| 3         | Java        |

**Enrollment**

| Student_ID | Course_ID |
| ---------- | --------- |
| 101        | 1         |
| 101        | 2         |
| 102        | 3         |
| 102        | 1         |

Student and course details are now stored only once.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, normalisation is organising tables to reduce duplication and improve consistency.

If I repeat student details on every enrollment row, or keep columns like Course_1 and Course_2, then one change has to be made in many places and the data easily becomes inconsistent.

So I follow the normal forms. In 1NF, each column holds one atomic value with no repeating groups. In 2NF, every non-key column depends on the whole key, so there is no partial dependency. In 3NF, non-key columns don't depend on other non-key columns, so there is no transitive dependency.

For example, instead of one table with Course_1 and Course_2, I would create separate Student, Course and Enrollment tables, so each student and each course is stored only once.

This keeps the operational database consistent and easy to update.

</details>

---

## Q9. What is Denormalisation?

**Answer:**

Denormalisation means **intentionally combining or duplicating data to make queries faster**, mainly for analytics.

For example, in a warehouse, instead of joining many operational tables for every report, I build a fact table joined to wide dimension tables.

**Trade-off:** faster reads, but more storage and more effort to keep the copies consistent.

> **Interview line:** "I normalise the OLTP database for consistency, and denormalise the warehouse for reporting speed."

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, denormalisation means intentionally combining or duplicating data to make queries faster, mainly for analytics.

In a normalised database, a single report might need to join many operational tables, and that becomes slow on large data volumes.

So in a warehouse, I would build a fact table joined to wide dimension tables, so that reports need only a few simple joins.

The trade-off is that reads become faster, but we use more storage and need more effort to keep the duplicated copies consistent, so I handle that carefully in the pipelines.

My simple rule is: I normalise the OLTP database for consistency, and I denormalise the warehouse for reporting speed.

</details>

---

## Q10. Primary Key vs Foreign Key

**Answer:**

A **primary key** uniquely identifies each row in a table. A **foreign key** links two tables by referencing the primary key (or another unique key) of another table.

```sql
CREATE TABLE students (
    student_id   INT PRIMARY KEY,
    student_name VARCHAR(100)
);

CREATE TABLE enrollments (
    enrollment_id INT PRIMARY KEY,
    student_id    INT,
    course_id     INT,
    FOREIGN KEY (student_id) REFERENCES students(student_id)
);
```

**Quick follow-ups:**

| Question                                 | Answer                                   |
| ---------------------------------------- | ---------------------------------------- |
| Can a primary key be NULL?               | No                                       |
| Can a primary key have duplicates?       | No                                       |
| Can a table have multiple foreign keys?  | Yes                                      |
| Can a foreign key be NULL?               | Yes, unless it is declared NOT NULL      |
| Can a primary key use multiple columns?  | Yes – a composite key                    |

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a primary key uniquely identifies each row in a table, while a foreign key links two tables by referencing the primary key, or another unique key, of another table.

For example, in a students table, `student_id` is the primary key. In an enrollments table, `student_id` is a foreign key pointing back to the students table, so every enrollment belongs to a real student.

A primary key can't be NULL and can't have duplicates, and it can use more than one column, which is called a composite key. A table can have multiple foreign keys, and a foreign key can be NULL unless it is declared NOT NULL.

As a Data Engineer, I use these keys to keep relationships valid and to stop duplicate or orphan records from entering the system.

</details>

---

## Q11. What is a Composite Key?

A composite key uses **two or more columns together** to uniquely identify a row.

```sql
CREATE TABLE enrollment (
    student_id      INT,
    course_id       INT,
    enrollment_date DATE,
    PRIMARY KEY (student_id, course_id)
);
```

The combination of `student_id` + `course_id` identifies one enrollment (a student can't enrol in the same course twice).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a composite key is a key made of two or more columns that together uniquely identify a row.

It is useful when no single column is unique on its own. In an enrollment table, the same student appears many times and the same course appears many times, so neither column alone can be the key.

So I would define the primary key as `student_id` plus `course_id`. That combination identifies one enrollment, and it also stops the same student from enrolling in the same course twice.

This way the database itself enforces the business rule, instead of relying only on the application or the pipeline.

</details>

---

## Q12. Natural Key vs Surrogate Key

| Natural key                              | Surrogate key                    |
| ---------------------------------------- | -------------------------------- |
| Comes from business data                 | Generated by the system          |
| Has business meaning                     | Has no business meaning          |
| Example: email, PAN number               | Example: `student_sk = 1001`     |
| Can change or clash across systems       | Stays stable                     |

**Answer:**

I prefer surrogate keys in a data warehouse because source IDs can change or clash. For example, CRM student ID 101 and LMS student ID 101 may be two different people. A central surrogate key gives each real student one stable identity, and I keep the original source IDs in a mapping table.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a natural key comes from the business data and has business meaning, like an email or a PAN number, while a surrogate key is generated by the system and has no business meaning, like a `student_sk` of 1001.

The problem with natural keys is that they can change or clash across systems. For example, CRM student ID 101 and LMS student ID 101 may actually be two different people.

So in a data warehouse I prefer surrogate keys. I would give each real student one stable central surrogate key, and keep the original source IDs in a mapping table so I can always trace back to each system.

This gives every student one stable identity, even when the source IDs change.

</details>

---

## Q13. What is Referential Integrity?

Referential integrity means **relationships between tables always stay valid**. For example, an enrollment must not point to a student who doesn't exist.

We enforce it with **foreign key constraints** in the database and **validation checks** in the pipeline (because many warehouses like Redshift don't enforce foreign keys).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, referential integrity means the relationships between tables always stay valid. For example, an enrollment must never point to a student who doesn't exist.

If this breaks, we get orphan records, joins silently drop rows, and reports show wrong numbers.

In an operational database, I enforce it with foreign key constraints. But many warehouses, like Redshift, don't enforce foreign keys, so as a Data Engineer I also add validation checks in the pipeline. For example, I check that every `student_id` in the enrollment data exists in the student table before loading.

That way the relationships stay trustworthy both in the source database and in the warehouse.

</details>

---

## Q14. What is Schema Evolution?

Schema evolution means **handling changes to the data structure over time without breaking pipelines or reports**.

For example, the student table starts with `student_id, student_name, email`. Later the business adds `phone_number` and `date_of_birth`.

I would assess the impact, update the schema, keep the pipeline backward-compatible (new columns nullable, old columns not removed suddenly), and test downstream reports. Formats like Delta Lake and Parquet support adding columns safely.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, schema evolution means handling changes to the data structure over time without breaking pipelines or reports.

For example, a student table starts with `student_id`, `student_name` and `email`, and later the business adds `phone_number` and `date_of_birth`. If we don't handle this properly, jobs can fail or reports can break.

As a Data Engineer, I would first assess the impact, then update the schema and keep the pipeline backward-compatible, so new columns are nullable and old columns are not removed suddenly. Then I would test the downstream reports before release.

Formats like Delta Lake and Parquet also help, because they support adding columns safely.

This lets the data model grow with the business without disrupting its users.

</details>

---

## Q15. Data Integrity vs Data Quality

- **Data Integrity** – data stays valid, consistent and reliable throughout its lifecycle (enforced by keys, constraints, transactions).
- **Data Quality** – how fit the data is for its purpose.

| Quality dimension | Question it answers                          |
| ----------------- | -------------------------------------------- |
| Accuracy          | Is the information correct?                  |
| Completeness      | Are mandatory fields filled?                 |
| Consistency       | Is it the same across systems?               |
| Uniqueness        | Are duplicates avoided?                      |
| Validity          | Does it follow expected formats and rules?   |
| Timeliness        | Is it updated when needed?                   |

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, data integrity means data stays valid, consistent and reliable throughout its lifecycle, while data quality means how fit the data is for its purpose.

Integrity is mostly enforced technically, through keys, constraints and transactions. Quality is broader, and we measure it across dimensions like accuracy, completeness, consistency, uniqueness, validity and timeliness.

So data can have perfect integrity, with every foreign key valid, and still have poor quality, for example a wrong phone number or a missing mandatory field.

As a Data Engineer, I use constraints and transactions for integrity, and I add quality checks in the pipeline for mandatory fields, formats, duplicates and freshness.

Together they make sure the data is both technically correct and actually useful to the business.

</details>

---

# 4. Data Warehouse Modelling

## A. Relationship Types

| Type                 | Meaning                                         | Example                                         |
| -------------------- | ----------------------------------------------- | ----------------------------------------------- |
| One-to-One (1:1)     | One row in A matches one row in B               | Person ↔ Passport                               |
| One-to-Many (1:N)    | One row in A matches many rows in B             | One student → many payments                     |
| Many-to-Many (M:N)   | Many rows in A match many rows in B             | Students ↔ Courses (needs a **junction table** like Enrollment) |

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, there are three main relationship types between tables: one-to-one, one-to-many and many-to-many.

In one-to-one, one row in A matches exactly one row in B, like a person and their passport. In one-to-many, one row in A matches many rows in B, like one student having many payments. In many-to-many, many rows on both sides match each other, like students and courses.

As a Data Engineer, I handle one-to-many with a foreign key on the "many" side. For many-to-many, I can't link the tables directly, so I create a junction table, like Enrollment, that holds both `student_id` and `course_id`.

Getting the relationships right is the base of a correct data model and accurate joins.

</details>

---

## B. Fact Table vs Dimension Table

| Fact table                          | Dimension table                    |
| ----------------------------------- | ---------------------------------- |
| Stores measurable business events   | Stores descriptive attributes      |
| Mostly numbers + foreign keys       | Mostly text / descriptions         |
| Example: payment amount, count      | Example: student name, course category |
| Very large, grows fast              | Smaller, changes slowly            |

**Fact_Payment**

| payment_id | student_key | course_key | amount |
| ---------- | ----------- | ---------- | ------ |
| 1          | 101         | 201        | 15000  |
| 2          | 102         | 202        | 20000  |

**Dim_Student**

| student_key | student_name | city   |
| ----------- | ------------ | ------ |
| 101         | Rahul        | Mumbai |
| 102         | Amit         | Pune   |

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a fact table stores measurable business events, while a dimension table stores the descriptive details about those events.

A fact table is mostly numbers and foreign keys, like payment amount or count, and it is very large and grows fast. A dimension table is mostly text and descriptions, like student name, city or course category, and it is smaller and changes slowly.

For example, I would build a Fact_Payment table with `payment_id`, `student_key`, `course_key` and `amount`, and a Dim_Student table with the student's name and city. Reports then join the fact to the dimensions to answer questions like total payments by city.

This separation makes the warehouse easy to understand and fast to query for reporting.

</details>

---

## C. ➕ Added – Grain of a Fact Table

**Grain = what one row in the fact table represents.** It is the **first decision** in dimensional modelling.

Examples:
- `fact_payment` – one row per payment transaction.
- `fact_daily_sales` – one row per product per store per day.

**Answer:** Before designing a fact table I declare the grain, because it decides which dimensions and measures fit. Mixing grains (for example, daily rows and monthly rows in one table) causes double counting in reports.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the grain of a fact table is what one row in that table represents, and it is the first decision in dimensional modelling.

For example, in `fact_payment` the grain is one row per payment transaction, and in `fact_daily_sales` it is one row per product per store per day.

Before designing any fact table, I declare the grain clearly, because it decides which dimensions and measures can fit into that table.

If the grains get mixed, for example daily rows and monthly rows in the same table, reports will double count and show wrong totals.

So fixing the grain first keeps the numbers accurate and the model consistent.

</details>

---

## D. Star Schema vs Snowflake Schema

**Star schema** – the fact table connects directly to denormalised dimensions:

```
              Dim_Student
                   │
 Dim_Date ── Fact_Payment ── Dim_Course
                   │
              Dim_Payment_Method
```

**Snowflake schema** – dimensions are further normalised into sub-tables:

```
 Dim_Course ── Dim_Category ── Dim_Department
     │
 Fact_Payment
```

| Star Schema                         | Snowflake Schema                  |
| ----------------------------------- | --------------------------------- |
| Simpler                             | More complex                      |
| Fewer joins                         | More joins                        |
| Denormalised dimensions             | Normalised dimensions             |
| Usually faster for BI reporting     | Less redundancy in dimensions     |

**Which would you choose?** Usually a **star schema** for BI reporting – it's simpler for users and needs fewer joins. I'd consider snowflake only if dimensions are very large or highly repeated.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the key difference is that in a star schema the fact table connects directly to denormalised dimensions, while in a snowflake schema the dimensions are further normalised into sub-tables.

A star schema is simpler and needs fewer joins, so it is usually faster for BI reporting. For example, Fact_Payment connects straight to Dim_Student, Dim_Course, Dim_Date and Dim_Payment_Method. In a snowflake schema, Dim_Course might link further to Dim_Category and then Dim_Department, which reduces redundancy but adds more joins.

Usually I would choose a star schema for BI reporting, because it is easier for users and faster to query. I would consider snowflake only if the dimensions are very large or highly repeated.

So star is my default, and snowflake is the exception.

</details>

---

## E. Slowly Changing Dimensions (SCD)

Fully explained, with examples, in [Data_Management_Interview_QA.md → Historical Data / SCD](Data_Management_Interview_QA.md#5-how-do-you-manage-historical-data).

**One-line answer:** *SCD Type 1 overwrites the old value; SCD Type 2 keeps history by inserting a new row with start date, end date and an is_current flag.*

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, slowly changing dimensions are about how we handle changes to dimension attributes over time, for example a student moving to a new city.

The key question is whether the business needs the old value or not.

With SCD Type 1, I simply overwrite the old value, so only the latest data is kept. I would use it when history doesn't matter, like correcting a typo.

With SCD Type 2, I keep history by inserting a new row for each change, with a start date, an end date and an `is_current` flag. I would use it when reports must show what the value was at a particular point in time.

This way the warehouse can answer both current and historical questions correctly.

</details>

---

## F. ➕ Added – Medallion Architecture (Bronze / Silver / Gold)

| Layer      | What it holds                                      | Example                          |
| ---------- | -------------------------------------------------- | -------------------------------- |
| **Bronze** | Raw data exactly as received                       | Raw JSON from payment API in S3  |
| **Silver** | Cleaned, validated, deduplicated, standardised     | Clean `payments` table           |
| **Gold**   | Business-ready aggregates, facts and dimensions    | `fact_payment`, monthly revenue  |

**Answer:** It's the same Raw → Processed → Curated layering, named in the Databricks / Delta Lake style. Keeping Bronze lets us reprocess from the original data if a transformation bug is found.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, medallion architecture is a way of organising data in three layers: Bronze, Silver and Gold.

Bronze holds the raw data exactly as received, for example raw JSON from a payment API in S3. Silver holds data that is cleaned, validated, deduplicated and standardised, like a clean payments table. Gold holds business-ready facts, dimensions and aggregates, like `fact_payment` or monthly revenue.

It is really the same Raw, Processed and Curated layering, just named in the Databricks and Delta Lake style.

As a Data Engineer, the big benefit for me is keeping the Bronze layer. If a transformation bug is found, I can reprocess everything from the original data instead of going back to the source systems.

</details>

---

## G. Other Terms to Know (one-liners)

| Term                 | One-line answer                                                    |
| -------------------- | ------------------------------------------------------------------ |
| CDC                  | Capturing inserts, updates and deletes from a source system's log  |
| Data Dictionary      | Documentation of columns, data types and definitions               |
| Metadata Management  | Managing information *about* data (owner, schema, location)        |
| Index                | Structure that speeds up lookups on a column, but slows writes     |
| Partitioning         | Splitting a large table into smaller parts (e.g. by date) so queries scan less data |

For MDM, Lineage, Governance and Idempotency see [Data_Management_Interview_QA.md](Data_Management_Interview_QA.md#part-1--data-management-concepts).

---

# 5. Scenario-Based Questions

## Scenario 1: Four systems, duplicate student records – design a central architecture

**Question:** An education company has CRM (leads), Website (registrations), LMS (enrollments) and Payment Gateway (transactions). Each keeps its own student records, with duplicates and inconsistent data. How would you solve this?

**Answer:**

1. **Identify sources** – pull data from all four systems using APIs, database connections or CDC.
2. **Design a central model** – Student, Course, Enrollment, Payment, and a Source System mapping table.
3. **Create a central student ID** – a surrogate key per real student, mapped to each system's own ID using matching rules (verified email, phone, etc.).
4. **Build ETL pipelines** (Python / SQL / PySpark) – standardise names, phones and emails; merge duplicates; validate mandatory fields; load to central storage.
5. **Define attribute-level ownership:**

| Attribute            | Authoritative system |
| -------------------- | -------------------- |
| Lead source          | CRM                  |
| Registration details | Website              |
| Course enrollment    | LMS                  |
| Payment status       | Payment gateway      |

6. **Reporting** – load into a warehouse and connect Power BI / Tableau.

**Conclusion line:** "This gives one trusted student identity, removes duplication and makes reporting consistent across teams."

<details>
<summary>🎤 How to answer in the interview</summary>

In this scenario, the real problem is that four systems each keep their own student records, so the same student appears many times with different details.

First, I would pull data from the CRM, website, LMS and payment gateway using APIs, database connections or CDC, and design a central model with Student, Course, Enrollment, Payment and a source system mapping table.

Then I would create a central student ID, a surrogate key for each real student, mapped to each system's own ID using matching rules like verified email or phone. My ETL pipelines in Python, SQL or PySpark would standardise names, phones and emails, merge duplicates and validate mandatory fields.

I would also define ownership per attribute, for example CRM owns lead source and the payment gateway owns payment status. Finally, I would load into a warehouse for Power BI or Tableau.

Because these rules run on every load, this gives one trusted student identity and consistent reporting across teams.

</details>

---

## Scenario 2: Two systems disagree about the same customer – which do you trust?

(The basic answer is in [Data_Management_Interview_QA.md → Scenario 3](Data_Management_Interview_QA.md#scenario-3-two-systems-have-different-values-for-the-same-customer).)

**Key point to add:** Don't trust one whole system – define ownership **per attribute** (CRM owns lead source, payment gateway owns payment status), then apply conflict rules using timestamps, verification status and business priority.

**Follow-up: What if both systems have the same timestamp?**
Use a predefined **source-priority rule**, or send the record for **manual review** if it's business-critical.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, when two systems disagree about the same customer, I don't trust one whole system. Instead, I define ownership per attribute.

First, I would agree with the business which system owns which field, for example CRM owns the lead source and the payment gateway owns the payment status. Then, for fields that more than one system can update, I would apply conflict rules based on timestamps, verification status and business priority.

If both systems have the same timestamp, I would fall back on a predefined source-priority rule, or send the record for manual review if it is business-critical.

To stop this from happening again and again, I would document these rules and build them into the pipeline, so every conflict is resolved the same way automatically.

That way the business can trust the final value.

</details>

---

## Scenario 3: Find duplicate records across multiple databases

**Answer:**

1. Pick reliable identifiers – verified email, phone number, or an official ID where legally allowed.
2. Standardise first (lowercase emails, trim spaces, same phone format).
3. Do **exact matching**, then **fuzzy matching** if needed.
4. Merge carefully, keeping the original source IDs and an audit history.

(Exact-duplicate SQL is in [Data_Management_Interview_QA.md → SQL](Data_Management_Interview_QA.md#part-4--practical-sql-questions); deduplication with `ROW_NUMBER()` is in [Section 6](#q1--added--remove-duplicates-and-keep-the-latest-record) below.)

**Follow-up: What is fuzzy matching?**
Finding records that are **similar but not identical**, like `Rahul Sharma`, `Rahul S.`, `Rahul Sharm`. We use string-similarity algorithms (e.g. Levenshtein distance), then confirm matches with business rules.

<details>
<summary>🎤 How to answer in the interview</summary>

For finding duplicates across multiple databases, I would follow a clear step-by-step approach.

First, I would pick reliable identifiers, like a verified email, a phone number, or an official ID where legally allowed. Then I would standardise the data, for example lowercase emails, trim spaces and use one phone format, because otherwise the same person won't match.

Next, I would do exact matching, and then fuzzy matching if needed. Fuzzy matching finds records that are similar but not identical, like "Rahul Sharma" and "Rahul S.", using string-similarity algorithms like Levenshtein distance, and then I confirm those matches with business rules.

Finally, I would merge carefully, keeping the original source IDs and an audit history so every merge can be traced.

To prevent new duplicates, I would run this matching in the pipeline on every load, and remove exact duplicates using `ROW_NUMBER()`.

</details>

---

## Scenario 4: Design a database for a new organisation from scratch

**Answer:**

First I understand the business requirements and identify entities. For an education platform: Student, Course, Instructor, Enrollment, Payment.

| Relationship         | Type         |
| -------------------- | ------------ |
| Student → Enrollment | One-to-many  |
| Course → Enrollment  | One-to-many  |
| Student ↔ Course     | Many-to-many (via Enrollment) |
| Student → Payment    | One-to-many  |

Then I define primary keys, foreign keys, constraints, data types and indexes. I **normalise the operational database** to reduce duplication and build **separate analytical models** (star schema) for reporting.

<details>
<summary>🎤 How to answer in the interview</summary>

When designing a database from scratch, I would start with the business, not the tables.

First, I would understand the business requirements and identify the entities. For an education platform, that would be Student, Course, Instructor, Enrollment and Payment.

Then I would define the relationships. A student has many enrollments and many payments, a course has many enrollments, and student to course is many-to-many, so Enrollment acts as the junction table.

Next, I would define the primary keys, foreign keys, constraints, data types and indexes. I would normalise the operational database to reduce duplication, and finally build a separate analytical model, like a star schema, for reporting.

This gives a design that stays consistent for day-to-day transactions and is still fast for analytics as the organisation grows.

</details>

---

## Scenario 5: The table has 100 million records – how do you improve performance?

**Answer:**

First find the bottleneck using **query execution plans** (`EXPLAIN`) and monitoring. Then:

1. **Index** columns used in filters and joins.
2. **Partition** large tables (e.g. by transaction date).
3. **Optimise queries** – select only needed columns, filter early.
4. **Paginate** large result sets.
5. **Archive** old data based on retention policy.
6. **Cache** frequently used results.
7. **Scale** compute and storage if needed.

For analytics, use a **columnar warehouse** like Redshift or Snowflake.

**Follow-up: Do more indexes always improve performance?**
No. Indexes speed up reads but use storage and slow down INSERT, UPDATE and DELETE.

<details>
<summary>🎤 How to answer in the interview</summary>

For a table with 100 million records, I would not guess the fix. First, I would find the actual bottleneck using the query execution plan with `EXPLAIN`, and monitoring.

Then I would add indexes on the columns used in filters and joins, and partition the table, for example by transaction date, so queries scan less data. I would also optimise the queries themselves by selecting only the needed columns and filtering early, and paginate large result sets.

After that, I would archive old data based on the retention policy, cache frequently used results, and scale compute or storage if it is still needed. For analytics, I would use a columnar warehouse like Redshift or Snowflake.

One thing I keep in mind is that more indexes are not always better, because they use storage and slow down inserts, updates and deletes.

So I tune based on evidence, not assumptions.

</details>

---

## Scenario 6: How do you keep data consistent between systems?

**Answer:** A standard data model and common business identifiers, plus:

- Validation rules and standard formats / data types.
- Primary and foreign key constraints.
- CDC or incremental ingestion.
- Reconciliation checks (see [Data Reconciliation](Data_Management_Interview_QA.md#4-what-is-data-reconciliation)).
- Data quality monitoring and audit logs.

Example: after loading payments, reconcile transaction counts and total amounts against the payment gateway.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, keeping data consistent between systems starts with a standard data model and common business identifiers, so every system means the same thing by a student or a payment.

First, I would define validation rules, standard formats and data types, and enforce primary and foreign key constraints. Then I would move the data using CDC or incremental ingestion, so changes flow between systems reliably.

After each load, I would run reconciliation checks. For example, after loading payments, I would compare the transaction counts and total amounts against the payment gateway.

Finally, I would add data quality monitoring and audit logs, so any mismatch is caught early and can be traced.

This way inconsistencies are prevented by design, and caught quickly if they still happen.

</details>

---

## Scenario 7: A source system changes its schema

**Answer:**

First detect the change and assess impact on downstream pipelines and reports. For example, if the source renames `student_name` to `full_name`, the ETL job may fail.

I handle this with **schema validation** at ingestion, **versioning**, **backward-compatible transformations** (map the new name to the old one), and testing. I also notify downstream teams before releasing any breaking change.

<details>
<summary>🎤 How to answer in the interview</summary>

When a source system changes its schema, the risk is that pipelines fail or reports break.

First, I would detect the change through schema validation at ingestion, and then assess the impact on downstream pipelines and reports. For example, if the source renames `student_name` to `full_name`, the ETL job may fail.

Then I would handle it with a backward-compatible transformation, in this case mapping `full_name` back to `student_name`, so downstream tables and reports keep working. I would also version the schema and test the change before releasing it.

To avoid surprises in future, I would keep schema validation running on every load, and notify downstream teams before releasing any breaking change.

That way the platform can absorb source changes without disrupting the business.

</details>

---

# 6. Practical SQL Questions

## Q1. ➕ Added – Remove duplicates and keep the latest record

Very common in interviews. Keep only the most recently updated row per email:

```sql
WITH ranked AS (
    SELECT *,
           ROW_NUMBER() OVER (
               PARTITION BY email
               ORDER BY updated_at DESC
           ) AS rn
    FROM students
)
SELECT *
FROM ranked
WHERE rn = 1;
```

**Explain it:** `PARTITION BY email` groups duplicates together, `ORDER BY updated_at DESC` puts the newest first, and `rn = 1` keeps one row per email.

<details>
<summary>🎤 How to answer in the interview</summary>

To remove duplicates and keep the latest record, I would use the `ROW_NUMBER()` window function.

First, I would partition the data by the column that identifies a duplicate, for example `email`, so all rows for the same email are grouped together. Then, inside each group, I would order by `updated_at` descending, so the newest record gets row number 1.

Finally, I would keep only the rows where the row number is 1, which leaves exactly one row per email, the most recent one.

I like this approach because I control exactly which duplicate survives, and the same logic works in SQL and in PySpark.

It is a very common cleaning step to make sure each entity appears only once before loading.

</details>

## Q2. Students who have not enrolled in any course

```sql
SELECT s.*
FROM students s
LEFT JOIN enrollments e
    ON s.student_id = e.student_id
WHERE e.student_id IS NULL;
```

## Q3. Total payment per student

```sql
SELECT student_id,
       SUM(amount) AS total_payment
FROM payments
GROUP BY student_id;
```

## Q4. Students enrolled in more than one course

```sql
SELECT student_id,
       COUNT(course_id) AS total_courses
FROM enrollments
GROUP BY student_id
HAVING COUNT(course_id) > 1;
```

## Q5. Records present in one system but missing in another

Students in CRM but not in LMS:

```sql
SELECT c.student_id
FROM crm_students c
LEFT JOIN lms_students l
    ON c.student_id = l.student_id
WHERE l.student_id IS NULL;
```

<details>
<summary>🎤 How to answer in the interview</summary>

To find records present in one system but missing in another, I would use an anti-join.

For example, to find students in CRM who are not in LMS, I would take the CRM students table and do a `LEFT JOIN` to the LMS students table on `student_id`. A left join keeps every CRM row, and where there is no match, the LMS columns come back as NULL.

Then I filter with `WHERE l.student_id IS NULL`, which leaves only the CRM students missing from LMS. I could also write the same thing with `NOT EXISTS`.

As a Data Engineer, I use this kind of query in reconciliation, to check that every record from the source actually reached the target.

It quickly shows the gaps between systems so they can be investigated and fixed.

</details>

---

# 7. Full Design Answer – Step by Step

**Interviewer:** "We are building a new education platform with millions of students, courses, enrollments and payments. Design a scalable database architecture."

Answer in this order:

1. **Requirements** – data volume, read/write patterns, reporting needs, data freshness.
2. **Entities** – Student, Course, Enrollment, Payment, Instructor.
3. **Relationships** – primary and foreign keys between entities.
4. **Database choice** – relational DB (PostgreSQL / MySQL) for transactions.
5. **Integration** – Python, APIs, CDC or ETL pipelines from source systems.
6. **Warehouse** – load transformed data into Redshift (star schema) for analytics.
7. **Performance** – indexes, partitioning, query optimisation, scaling.
8. **Quality & governance** – validation, deduplication, referential integrity, audit logs, access control.

```
 Sources (App DB, CRM, Payment API)
        │  CDC / APIs / batch
        ▼
 S3 Raw (Bronze) → Glue / PySpark (Silver: clean + dedupe) → Redshift (Gold: star schema)
                                                                   │
                                                          Power BI / Analytics / ML
```

> This works because it covers the business problem, the design, integration, analytics and scalability – in that order.

---

# 8. Follow-Up Questions to Be Ready For

| Interviewer asks                                   | What to answer                                                     |
| -------------------------------------------------- | ------------------------------------------------------------------ |
| Two systems generate the same student ID?          | Keep source IDs + create a central surrogate ID                    |
| A student changes their email?                     | Identity resolution on the surrogate key; SCD Type 2 if history is needed |
| How do you prevent duplicate records?              | Unique constraints, idempotent loads, deduplication                |
| A payment fails halfway through?                   | Transactions (commit/rollback), retry, reconciliation              |
| Data arrives late?                                 | Watermarks, incremental processing, late-arriving data handling    |
| How do you keep historical records?                | SCD Type 2 or an event history table                               |
| How do you handle schema changes?                  | Schema evolution, backward compatibility, versioning               |
| How do you secure sensitive data?                  | Encryption, masking, IAM, least privilege                          |
| The ETL pipeline runs twice?                       | Idempotent processing with MERGE / upsert                          |
| How do you validate migrated data?                 | Source-to-target reconciliation and data quality checks            |

---

# 9. Mock Test (Self-Check)

Answer first, then open the answer.

**Q1. CRM, LMS and website databases all use different student IDs. What should you do first?**
a) Delete all existing IDs  b) Create a central identity mapping strategy  c) Move everything into one table  d) Use email as the primary key without validation

<details><summary>Answer</summary>

**b) Create a central identity mapping strategy** – a surrogate student ID mapped to each system's ID.

</details>

**Q2. You need to keep the history of a student's city changes. Which approach?**
a) SCD Type 1  b) SCD Type 2  c) DROP TABLE  d) DELETE and INSERT without history

<details><summary>Answer</summary>

**b) SCD Type 2** – new row per change with start/end dates and an is_current flag.

</details>

**Q3. A fact table has 500 million rows. What helps query performance?**
a) Remove all indexes  b) Partitioning and query optimisation  c) Store everything in one text column  d) Duplicate all records

<details><summary>Answer</summary>

**b) Partitioning and query optimisation.**

</details>

**Q4. Two systems disagree on a student's phone number. What should you do?**
a) Always take the latest  b) Always take CRM  c) Define attribute-level ownership and conflict rules  d) Pick randomly

<details><summary>Answer</summary>

**c) Define attribute-level ownership and conflict rules.**

</details>

**Q5. The ETL pipeline ran twice and created duplicate payments. What should you implement?**
a) Idempotency and deduplication  b) More columns  c) Remove primary keys  d) Full table duplication

<details><summary>Answer</summary>

**a) Idempotency and deduplication** – MERGE/upsert on a unique payment ID.

</details>

---

# 10. Revision Priority

Revise in this order:

| Priority | Topic                                    |
| -------- | ---------------------------------------- |
| 1        | Primary key, foreign key, relationships  |
| 2        | Normalisation (1NF, 2NF, 3NF)            |
| 3        | Data modelling and ER diagrams           |
| 4        | Centralised architecture and SSOT        |
| 5        | Fact vs dimension tables + **grain**     |
| 6        | Star vs Snowflake schema                 |
| 7        | SCD Type 1 and Type 2                    |
| 8        | CDC and incremental loading              |
| 9        | Data quality and reconciliation          |
| 10       | Partitioning, indexing and scalability   |

> **Key advice:** Don't only memorise definitions. Practise explaining **why** you chose a design, what the **alternatives** are, and what **trade-offs** it brings. Use the tools you know – Python, SQL, PySpark, AWS Glue, S3, RDS – when explaining scenarios.
