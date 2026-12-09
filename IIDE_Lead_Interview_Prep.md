# Lead – Data Engineering & Analytics (IIDE) – Interview Prep

Prep for this one role, based on your resume and the IIDE job description: your introduction, your 7 projects, PostgreSQL design, lead-level scenarios and HR answers.
The theory is in the topic files. Where a question is already answered there, this file links to it instead of repeating it.

Most questions end with a collapsed **🎤 How to answer in the interview** block. Click the ▶ arrow to see a ready-to-speak answer.

---

## Table of Contents

1. [What This Role Needs](#1-what-this-role-needs)
2. [Tell Me About Yourself](#2-tell-me-about-yourself)
3. [Project 1: Samuel – ETL, Forecasting & AI Assistants](#3-project-1-samuel--etl-forecasting--ai-assistants)
4. [Project 2: Stack Logix – Central Database](#4-project-2-stack-logix--central-database)
5. [Project 3: Tata Power – Data Lake & AWS Migration](#5-project-3-tata-power--data-lake--aws-migration)
6. [Project 4: Federal Bank – Banking Data Ingestion](#6-project-4-federal-bank--banking-data-ingestion)
7. [Project 5: Axis Bank – RAG Chatbot & Multi-Agent Audit](#7-project-5-axis-bank--rag-chatbot--multi-agent-audit)
8. [Project 6: Auxilo – API Modernisation](#8-project-6-auxilo--api-modernisation)
9. [Project 7: Aadhaar Masking & Vault](#9-project-7-aadhaar-masking--vault)
10. [Design IIDE's Centralised Data Platform](#10-design-iides-centralised-data-platform)
11. [Design a Student Database from Scratch (PostgreSQL)](#11-design-a-student-database-from-scratch-postgresql)
12. [PostgreSQL & Database Questions](#12-postgresql--database-questions)
13. [SQL Practice on the IIDE Schema](#13-sql-practice-on-the-iide-schema)
14. [ETL, Source of Truth, BI & AI – IIDE Questions](#14-etl-source-of-truth-bi--ai--iide-questions)
15. [Lead-Level Scenarios](#15-lead-level-scenarios)
16. [HR & Managerial Questions](#16-hr--managerial-questions)
17. [Questions to Ask the Interviewer](#17-questions-to-ask-the-interviewer)
18. [What to Practise Most](#18-what-to-practise-most)

---

# 1. What This Role Needs

The JD has five technical areas plus ownership. This is a **Lead** role, so they will test whether you can **design a solution yourself, explain trade-offs and own it from requirements to deployment**, not just whether you know the tools.

| JD area                                   | What they want                                                        | Your strongest project | Revise in                                                         |
| ----------------------------------------- | --------------------------------------------------------------------- | ---------------------- | ----------------------------------------------------------------- |
| Data architecture & modelling             | Design relational models from scratch, PostgreSQL, ER, normalisation, indexing | Stack Logix   | [Architecture file](Data_Architecture_Modelling_Interview_QA.md), [section 11](#11-design-a-student-database-from-scratch-postgresql), [section 12](#12-postgresql--database-questions) |
| ETL/ELT pipelines                         | CRM, LMS, website, marketing data; incremental loads, retries, monitoring | Tata Power, Federal Bank | [ETL file](Data_Engineering_ETL_Pipelines_Interview_QA.md)   |
| Source of truth & data management         | One trusted data foundation, reconciliation, history, data quality    | Stack Logix            | [Data Management file](Data_Management_Interview_QA.md)          |
| Reporting & BI                            | Reporting datasets, standard metrics, Power BI / Looker Studio         | Tata Power (5 Power BI dashboards) | [BI file](Reporting_BI_Interview_QA.md)              |
| AI & advanced analytics                   | LLM workflows, lead conversion prediction, forecasting, segmentation   | Axis Bank, Samuel      | [AI file](AI_Implementation_Analytics_Interview_QA.md)            |
| Ownership & collaboration                 | Own projects end to end, review, document, mentor                      | All                    | [section 15](#15-lead-level-scenarios)                            |

**How to present yourself:** not only as a Python developer or an AI engineer. Present yourself as someone who can understand a business's data needs, design the database, build the pipelines, keep the data trustworthy, feed the reports and add AI on top.

| IIDE requirement            | Your project to quote |
| --------------------------- | --------------------- |
| Centralised database        | Stack Logix           |
| ETL and data lake           | Tata Power            |
| Large-scale data processing | Federal Bank          |
| AI and automation           | Axis Bank             |
| Forecasting and analytics   | Samuel                |
| Backend integration         | Auxilo                |
| Secure data management      | Aadhaar Vault         |

For every project, be ready to say **why you chose the technology, how you built it, what challenge you faced, and what business result it gave.**

---

# 2. Tell Me About Yourself

Keep it to about 90–120 seconds. Give the overview and let the interviewer pick a project to dig into.

**2-minute version:**

"Hi, I'm Vishal Singh. I have around 3.8 years of experience as a Data Engineer, AI Engineer and Python Developer.

My core skills are Python, SQL, PostgreSQL, PySpark and AWS, and I build data pipelines, backend applications and AI-powered solutions.

Currently I'm at AI-TECH-TURE Labs, where I build ETL pipelines, data platforms, forecasting solutions and AI applications. One of my key contributions was optimising a demand-planning process with Pandas vectorisation and parallel batch processing, which cut processing time from 40 minutes to 6 minutes. I also built a sales forecasting platform that processes more than 50,000 daily transactions, and a natural-language-to-SQL agent using LangGraph and Groq, so business users can query data in plain English. I also designed a centralised database that acts as the single source of truth for several product modules.

Before that, at Applied Cloud Computing, I worked with clients in banking, energy and fintech, including Tata Power, Federal Bank, Axis Bank and Auxilo. At Tata Power, I built AWS ETL pipelines with S3, Glue and PySpark on a Bronze, Silver and Gold data lake, integrated multiple data sources, and delivered Power BI dashboards. At Federal Bank, I automated Glue and PySpark ingestion of over 2 million banking records a day. I also built RAG chatbots and a multi-agent audit system using LangChain, Amazon Bedrock and Gemini, and REST APIs with FastAPI.

What interests me about this role is that it combines data architecture, database design, ETL, analytics and AI. I believe my experience across data engineering and AI can help IIDE build a reliable, centralised data platform and analytics ecosystem."

**30-second version** (for "What are your core technical skills?"):

"My primary skills are Python, SQL, PostgreSQL, PySpark and AWS. In data engineering I work on ETL/ELT pipelines, data lakes, database modelling, incremental loading, data quality and orchestration. On AWS I use Glue, S3, Lambda, Step Functions and RDS. I also build AI applications with LangChain, LangGraph, Amazon Bedrock, RAG and natural-language-to-SQL agents. My focus is building reliable data platforms that support analytics, automation and business decisions."

---

# 3. Project 1: Samuel – ETL, Forecasting & AI Assistants

*AI-TECH-TURE Labs, current company. Highest priority: it matches ETL, reporting datasets, forecasting and AI workflows.*

**Interviewer: "Explain your current project."**

"Currently I'm working on Samuel, a data engineering and AI-powered business intelligence platform. The goal is to process business data from multiple sources, prepare it for analytics and give business users intelligent insights.

My work falls into three areas.

First, ETL. We ingest structured and semi-structured data, clean, validate and transform it, and produce analytics-ready datasets.

Second, demand planning and forecasting. Our demand-planning process took about 40 minutes. I found the bottlenecks and rewrote the processing with Pandas vectorisation and parallel batch processing, which brought it down to about 6 minutes, around 85% faster. I also built a sales forecasting platform with Python, FastAPI and MongoDB that processes more than 50,000 transactions a day, with CI/CD through GitHub Actions and blue-green deployment on EC2.

Third, AI. I built a project-assistant chatbot and a natural-language-to-SQL agent using LangGraph and Groq LLMs. Business users ask a question in plain English, the agent writes the SQL, runs it safely and explains the result.

The aim is to reduce manual analysis and make business data easy to reach."

**Architecture:**

```
Data sources (structured files, semi-structured data, transactions)
        │
        ▼
Python ETL – Pandas: clean → validate → transform → parallel batches
        │
        ▼
Processed datasets / MongoDB ──► Forecasting (sales prediction)
        │
        ▼
AI SQL agent (LangGraph + Groq) ──► Business users' questions & insights
```

> Draw only the components you actually used.

### Q1. How did you reduce processing time from 40 minutes to 6 minutes?

"I first profiled the existing logic and found the slow parts: mainly row-by-row operations with loops and `apply`, and the same calculations being repeated. I replaced those with Pandas vectorised operations, which work on a whole column at once in optimised C code instead of a Python loop per row. Then I split the workload into independent batches and processed them in parallel. Finally, I compared the new output with the old output, checking row counts, totals and sample records, to prove the results were identical. Runtime went from 40 minutes to 6."

More on this: [How do you make Pandas faster?](Pandas_Interview_QA.md#q1-how-do-you-make-pandas-faster) · [Why is `apply` slow?](Pandas_Interview_QA.md#q3-why-is-apply-slow)

### Q2. What is vectorisation in Pandas?

Running an operation on a whole column (array) at once instead of looping through rows.

```python
# Slow – Python function called once per row
df["total"] = df.apply(lambda row: row["price"] * row["quantity"], axis=1)

# Fast – one vectorised operation on whole columns
df["total"] = df["price"] * df["quantity"]
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, vectorisation means applying an operation to a whole column at once instead of looping through rows one by one.

When I use `apply` with `axis=1` or a for loop, Python calls a function for every single row, which is slow. A vectorised expression like `df["price"] * df["quantity"]` runs once on the full arrays in optimised C code through NumPy.

In my demand-planning work, replacing row-level logic with vectorised operations, `np.where` and grouped calculations was the biggest part of cutting the runtime from 40 minutes to 6.

</details>

### Q3. How do you process 50,000 transactions daily?

1. Ingest the incoming transaction data.
2. Validate the schema and required fields.
3. Remove duplicates using the transaction ID.
4. Clean and transform the data.
5. Apply business rules.
6. Store processed records in MongoDB.
7. Monitor failures and processing statistics.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the key is to make the daily processing reliable and repeatable, not just fast.

First, I ingest the day's transactions and validate the schema and mandatory fields, so bad records are separated instead of breaking the run. Then I remove duplicates using the transaction ID, clean and standardise the data, and apply the business rules.

The processed records are written to MongoDB using the transaction ID as the key, so if the job is re-run it updates rather than duplicates. Finally, I log counts for received, rejected and loaded records and alert on failures.

50,000 records a day is a moderate volume, so Pandas with batching handles it well. If it grew to many millions, I would move the heavy steps to PySpark.

</details>

### Q4. How does your natural-language-to-SQL agent work?

1. The user asks a question in plain English.
2. LangGraph receives the question and manages the workflow state.
3. The LLM identifies the intent.
4. The agent retrieves the relevant table schemas (names, columns, relationships).
5. The LLM generates a SQL query.
6. The query is validated: SELECT-only, allowed tables, row limit, syntax check.
7. It runs on the database with a **read-only** user.
8. The result is returned in natural language. If the SQL fails, the error goes back to the LLM to correct it, with a retry limit.

**Safeguards to mention:** read-only database user, allow-list of tables and views, block `INSERT`/`UPDATE`/`DELETE`/`DROP`, row `LIMIT` and query timeout, row-level filters for sensitive data, logging of every question and query. Never let an LLM run arbitrary SQL.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a natural-language-to-SQL agent lets business users ask questions in plain English and get answers from the database without writing SQL.

I built it with LangGraph, which lets me define the workflow as steps with shared state. The user's question comes in, the agent picks up the relevant table schemas and sends them with the question to a Groq-hosted LLM, which generates the SQL. Before running it, I validate the query. It must be a SELECT, only use allowed tables, and have a row limit. If the query fails, the error goes back to the model to fix, with a limited number of retries.

The query runs with a read-only database user and a timeout, and the result is summarised back in business language.

Safety was the main design point. The LLM can never change data, and every question and query is logged for review.

</details>

### Q5. ➕ Your resume says 95% accuracy – how was that measured?

Be ready for this, because any number on a resume will be questioned. Answer it like this, using your real numbers:

"We built a test set of real business questions with known correct answers. For each one we ran the generated SQL and compared the **result** with the expected result, not the SQL text, because two different queries can both be correct. Around 95% returned the correct result. The failures were mostly ambiguous questions or business terms the model didn't know, which we fixed by adding table descriptions and business definitions to the prompt."

> Know how many questions were in the test set and who decided what "correct" meant.

### Q6. ➕ Why MongoDB for the forecasting platform and not PostgreSQL?

| MongoDB fits when                                   | PostgreSQL fits when                                  |
| --------------------------------------------------- | ----------------------------------------------------- |
| Data is semi-structured and its shape changes        | Data is relational, with clear entities and joins     |
| Fast writes of JSON-like records from an API         | You need strong constraints, foreign keys, ACID across tables |
| Each record is read as a whole document              | You run complex analytical SQL and joins              |

"For the forecasting platform, transactions arrived as JSON-like records and the structure evolved, so a document store suited fast ingestion through FastAPI. For a central source of truth like IIDE needs, with students, enrolments and payments related to each other, I would choose PostgreSQL, because constraints and joins matter more there."

### Q7. ➕ How did CI/CD and blue-green deployment work on EC2?

- **CI (GitHub Actions):** on every push or pull request, run linting and tests, then build a Docker image.
- **CD:** deploy the new version to the **idle ("green") environment** while the current ("blue") keeps serving users.
- **Switch:** run health checks on green, then point the load balancer to green. Blue stays ready, so rollback is just switching back.
- **Result:** zero-downtime releases and instant rollback.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, CI/CD automates testing and deployment so releases are frequent and safe.

In GitHub Actions, every push runs the tests and builds the application. For deployment we used blue-green on EC2. The live version is blue, and the new version is deployed to a separate green environment. Once green passes its health checks, traffic is switched to it at the load balancer.

If anything goes wrong, we switch traffic back to blue straight away. This gave us zero-downtime releases and a quick, low-risk rollback.

</details>

### Q8. ➕ How did you run the batches in parallel – threads or processes?

Pandas calculations are **CPU-bound**, and Python's GIL lets only one thread run Python code at a time, so threads don't speed them up. Use **processes** (`multiprocessing` / `ProcessPoolExecutor`): each batch runs in its own process on its own CPU core. Threads are for I/O-bound work like API calls.

See [What is the GIL?](Python_Interview_QA.md#q3-what-is-the-gil) and [Threading vs Multiprocessing vs Asyncio](Python_Interview_QA.md#11-threading-vs-multiprocessing-vs-asyncio).

---

# 4. Project 2: Stack Logix – Central Database

*AI-TECH-TURE Labs. Your strongest match for IIDE: centralised database, single source of truth, schema evolution, data quality.*

**Interviewer: "Tell me about Stack Logix."**

"Stack Logix is a centralised data management and product intelligence platform. The goal was one common database acting as the single source of truth for several modules: Hunter, Stack Logix Core, Drift Detection and the Audit Portal.

Before that, modules could keep their own structures and their own versions of the same information, which causes duplication, inconsistency and reporting problems.

I designed the centralised database: the common entities, relationships, identifiers, schema structures, and an indexing strategy for high-throughput reads and writes, with schema-evolution rules so modules could change without breaking each other.

On top of that, I built the Hunter lead-tracking backend, a drift-detection engine that flags schema, data and behaviour changes, and audit-trail structures for traceability and compliance. I also built a SQL agent so users can query platform data in natural language.

The result is one consistent, scalable data foundation that every module uses."

The example education model you can draw for IIDE is in [section 11](#11-design-a-student-database-from-scratch-postgresql).

### Q1. What is a single source of truth?

One trusted, centralised place for each piece of business data that every application and report uses.

**IIDE example:** a student updates their phone number in the LMS. If the CRM, finance system and reports each keep their own student record, they show different numbers. With a central **student master**, there is one trusted student identity and the change flows from there to every system.

Full answer: [What is a Source of Truth?](Data_Management_Interview_QA.md#1-what-is-a-source-of-truth)

### Q2. How would you design a database from scratch?

1. Understand the business requirements and the questions the data must answer.
2. Identify the entities (student, course, batch, enrolment, payment, lead).
3. Define the attributes of each entity.
4. Choose primary keys and foreign keys.
5. Define relationships: one-to-one, one-to-many, many-to-many (using a bridge table).
6. Normalise to 3NF.
7. Add constraints and data types: `NOT NULL`, `UNIQUE`, `CHECK`, `NUMERIC` for money, `TIMESTAMPTZ` for times.
8. Create indexes based on real query patterns.
9. Implement in PostgreSQL with migration scripts.
10. Test integrity, performance and scale with realistic data.

Worked example: [section 11](#11-design-a-student-database-from-scratch-postgresql). Theory: [Design a database for a new organisation](Data_Architecture_Modelling_Interview_QA.md#scenario-4-design-a-database-for-a-new-organisation-from-scratch).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, database design starts with the business, not with tables.

First, I talk to the teams to understand their processes and the questions they need answered. From that I identify the main entities, like students, courses, batches, enrolments, payments and leads, along with their attributes.

Then I define primary keys and foreign keys, and the relationships between entities. For example, student to course is many-to-many, so I resolve it with an enrolments table. I normalise to third normal form to avoid duplication, and add constraints like `NOT NULL`, `UNIQUE` and `CHECK`, using proper types such as `NUMERIC` for money.

Finally, I add indexes based on the real query patterns, create the schema through version-controlled migration scripts, and test it with realistic data volumes.

This gives a database that stays consistent as the business grows.

</details>

### Q3. What is schema evolution?

Changing a schema over time without breaking the applications, pipelines and reports that use it. For example, adding a `student_category` column must not break existing queries.

**How:** prefer backward-compatible changes (add nullable columns or columns with a default; don't rename or drop straight away), use version-controlled migration scripts, and use **expand → migrate → contract** for breaking changes: add the new column, move the apps over, then remove the old one. See also [Schema Evolution](Data_Architecture_Modelling_Interview_QA.md#q14-what-is-schema-evolution) and [Database migrations](#q8-database-migrations).

### Q4. How do you detect data drift?

Monitor three kinds of change:

- **Schema:** new or removed columns, changed data types.
- **Data:** a jump in null percentage, a changed distribution, unexpected values.
- **Behaviour:** unusual changes in business metrics, for example daily enrolments suddenly dropping 60%.

Compare each day against a baseline, such as the average of the last 30 days, and alert when the change crosses a threshold. See [Data Drift](Data_Management_Interview_QA.md#7-what-is-data-drift).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, data drift means the data changes in a way the system didn't expect, and it often breaks pipelines or reports silently.

In Stack Logix, I built a drift-detection engine that looks at three levels. Schema drift is a column added, removed or changing type. Data drift is a change in null percentages, value distributions or unexpected categories. Behavioural drift is an unusual change in business metrics.

Each run is compared with a baseline, for example the last 30 days, and anything beyond a threshold raises an alert. If daily enrolments suddenly drop by 60%, someone is told the same day instead of finding out from a wrong report.

</details>

### Q5. How do you prevent duplicate records?

- **Unique constraints** on business identifiers (email, external IDs) so the database itself rejects duplicates.
- **Standardise first:** lower-case and trim emails, use one phone format, clean names.
- **Exact matching** on email, phone or external ID.
- **Fuzzy matching** on names and addresses for possible duplicates.
- A **master identity / golden record** for each real person.
- **Manual review** for uncertain matches.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, preventing duplicates needs both database rules and matching logic.

At the database level, I put unique constraints on business identifiers like email or external IDs, so the database itself rejects an exact duplicate. Before matching, I standardise the data: lower-case and trimmed emails, one phone format, cleaned names. Otherwise "Rahul@x.com" and "rahul@x.com " look like two people.

Then I match exactly on strong identifiers like email or phone, and use fuzzy matching on names for possible duplicates. Confirmed matches are merged into one golden record, and uncertain ones go to manual review instead of being merged automatically.

</details>

### Q6. Two systems give different values for the same student – what do you do?

Decide **which system owns each attribute**, not just which system wins overall:

| Attribute          | Owner (system of record)   |
| ------------------ | -------------------------- |
| Student profile    | LMS / student master       |
| Payment status     | Finance system             |
| Lead source        | CRM                        |
| Attendance         | LMS / attendance system    |

Then apply ownership rules and timestamps, and keep an audit trail. **Source of truth does not mean one application owns every field.** See [Two systems have different values](Data_Management_Interview_QA.md#scenario-3-two-systems-have-different-values-for-the-same-customer).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the answer is not to pick one system for everything, but to decide which system owns each attribute.

For example, the LMS or student master owns the profile, the finance system owns payment status, the CRM owns lead source, and the LMS owns attendance. I would document these ownership rules with the business teams.

When values conflict, the owning system wins for that field. If the same system has several versions, the latest timestamp wins. Every change is written to an audit trail, so we can always explain where a value came from.

This keeps one trusted record while respecting that different departments are the experts on different data.

</details>

### Q7. ➕ How did you design indexes for high-throughput reads and writes?

- Index the columns used in `WHERE`, `JOIN` and `ORDER BY` of the **frequent** queries, found using `pg_stat_statements` and `EXPLAIN ANALYZE`.
- **Index foreign-key columns.** PostgreSQL does not do this automatically, and joins need them.
- **Composite indexes** in the order the queries filter, for example `(status, created_at)`.
- **Partial indexes** for hot subsets, for example `WHERE status = 'ACTIVE'`.
- **Don't over-index write-heavy tables.** Every index slows down `INSERT` and `UPDATE`. Drop unused indexes (check `pg_stat_user_indexes`).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, indexing is a balance: indexes speed up reads but slow down every write, so I index for the real query patterns, not every column.

I look at the most frequent and slowest queries using `pg_stat_statements` and `EXPLAIN ANALYZE`. Then I index the columns they filter, join and sort on. That includes foreign-key columns, because PostgreSQL doesn't index those automatically. Where queries filter on two columns, I use a composite index in the same order, and for hot subsets like active records I use partial indexes.

On write-heavy tables I keep indexes to the minimum and remove any that are never used. That's how the central database handled high-throughput reads and writes together.

</details>

### Q8. ➕ How do you design an audit trail?

An append-only table that records every change:

```sql
CREATE TABLE audit_log (
    audit_id    BIGSERIAL PRIMARY KEY,
    table_name  TEXT        NOT NULL,
    record_id   TEXT        NOT NULL,
    action      TEXT        NOT NULL CHECK (action IN ('INSERT', 'UPDATE', 'DELETE')),
    old_value   JSONB,
    new_value   JSONB,
    changed_by  TEXT        NOT NULL,
    changed_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

Fill it from the application layer or with database triggers. Never update or delete audit rows, and restrict who can read them.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, an audit trail is a permanent record of who changed what, when, and from which value to which value.

I design it as an append-only audit table with the table name, the record ID, the action, the old and new values as JSONB, the user, and a timestamp. It's filled either by the application or by database triggers, so no change can bypass it.

Audit rows are never updated or deleted, and access to them is restricted. This gives traceability for compliance and makes it easy to answer "why did this value change?" during an investigation.

</details>

### Q9. ➕ What is a golden record?

The single, trusted, merged version of an entity, for example one student, built by matching duplicate records from different systems and taking the best value for each field using ownership rules. Every system and report uses the golden record's ID. It is the output of [MDM](Data_Management_Interview_QA.md#1-what-is-master-data-management-mdm).

---

# 5. Project 3: Tata Power – Data Lake & AWS Migration

*Applied Cloud Computing. GUR Data Lake and OTON to AWS migration.*

**Interviewer: "Tell me about the Tata Power project."**

"At Tata Power I worked on building a data lake and migrating existing data workflows to AWS.

The goal was to centralise data from many sources (SharePoint Excel files, websites, PDFs, IEX and OSI PI time-series data from power plants) and make it available for reporting and analytics.

We used Amazon S3 as the data lake with a Medallion architecture. Bronze held the raw data as received. In Silver, we cleaned, validated, standardised and transformed it with AWS Glue and PySpark. Gold held curated datasets and business KPIs, which were loaded into PostgreSQL on RDS for reporting. I also designed the IAM policies, the S3 structure, the Glue Data Catalog and an Athena query layer.

I built secure upload and download APIs with Lambda and Cognito, so each user could only access their own S3 folder. I built scrapers with BeautifulSoup and Selenium that ingest over 10,000 records a day, and a pipeline that pulls OSI PI time-series data every 30 minutes for power-plant monitoring dashboards.

I also migrated Apache Airflow DAGs to AWS Step Functions and AWS Batch, which reduced idle compute, upgraded workloads to Python 3.10 with automated Docker builds and CI/CD, and delivered five Power BI dashboards."

**Architecture:**

```
SharePoint / Excel / PDFs / Websites / IEX / OSI PI
        │  (Python, BeautifulSoup, Selenium, Lambda, APIs)
        ▼
S3 Bronze – raw data
        │  AWS Glue + PySpark: clean, validate, deduplicate, transform
        ▼
S3 Silver – clean data
        │  business logic, KPIs
        ▼
S3 Gold – curated datasets ──► Glue Data Catalog + Athena (ad-hoc SQL)
        │
        ▼
PostgreSQL (RDS) ──► Power BI dashboards

Orchestration: Step Functions + AWS Batch (migrated from Airflow)
```

### Q1. Explain Medallion Architecture.

**Bronze** = raw data exactly as received. **Silver** = cleaned, validated, deduplicated, standardised. **Gold** = business-ready, aggregated data for reports. Full answer: [Medallion Architecture](Data_Architecture_Modelling_Interview_QA.md#f--added--medallion-architecture-bronze--silver--gold).

### Q2. Why S3 and not store everything in PostgreSQL?

S3 is cheap, practically unlimited storage for any format (raw files, PDFs, semi-structured data), and keeps the full history. PostgreSQL is for structured, relational data that needs constraints, transactions and fast SQL. So: **S3 for the lake, PostgreSQL for curated relational data that reports and apps query.**

### Q3. AWS Glue vs Lambda?

| AWS Glue                                         | AWS Lambda                                        |
| ------------------------------------------------ | ------------------------------------------------- |
| Distributed Spark ETL for large data             | Short, event-driven functions                      |
| Runs as long as the job needs                    | Max **15 minutes** per run, up to 10 GB memory     |
| Charged per DPU-hour                             | Charged per request and duration                   |
| Large transformations, joins, aggregations       | File-arrival triggers, small transforms, APIs, starting other jobs |

### Q4. How would you implement incremental loading?

Use a watermark column such as `updated_at`, or CDC:

```sql
SELECT *
FROM source_students
WHERE updated_at > :last_watermark;
```

1. Extract new or changed records.
2. Load them into a staging table.
3. Validate them.
4. UPSERT / MERGE into the target ([PostgreSQL example](#q11-upsert-in-postgresql--on-conflict-and-merge)).
5. Update the watermark **only after** a successful load.

Full answers: [Watermark](Data_Engineering_ETL_Pipelines_Interview_QA.md#q6-what-is-a-watermark) · [10M rows, 10K change daily](Data_Engineering_ETL_Pipelines_Interview_QA.md#scenario-2-10-million-rows-in-the-source-only-10000-change-daily--how-do-you-load)

### Q5. How do you handle pipeline failures?

Exception handling, retries with exponential backoff for temporary errors, logging, monitoring and alerts, and failed records written to a quarantine location. For Glue, use job bookmarks or checkpoints so a re-run doesn't reprocess everything, and idempotent writes so a re-run doesn't duplicate. Full answer: [Errors in an ETL pipeline](Data_Engineering_ETL_Pipelines_Interview_QA.md#q9-how-do-you-handle-errors-in-an-etl-pipeline).

### Q6. ➕ How did Cognito enforce user-level S3 folder access?

There are two common ways. Explain the one you actually used.

1. **Pre-signed URLs through Lambda:** the user logs in with Cognito and gets a JWT. API Gateway checks the token with a Cognito authorizer. Lambda reads the user ID from the token and creates a **pre-signed S3 URL only for that user's folder** (for example `uploads/<user_id>/`), valid for a few minutes. The user never gets direct S3 permissions.
2. **Cognito Identity Pool + IAM policy variable:** Cognito gives temporary AWS credentials, and the IAM policy only allows the prefix `${cognito-identity.amazonaws.com:sub}/*`, so each user can reach only their own folder.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the goal was that every user can upload and download files, but only in their own folder.

Users sign in through Amazon Cognito and get a token. The request goes through API Gateway, which validates the token, and then to a Lambda function. Lambda takes the user's identity from the token, checks they are allowed, and generates a short-lived pre-signed S3 URL that only works for that user's folder.

The user uploads or downloads directly with that URL, but never gets broad S3 permissions. Even if someone changes the path, they can't reach another user's files. Combined with least-privilege IAM policies on the Lambda role, this kept the data secure.

</details>

### Q7. ➕ Why migrate from Airflow to Step Functions and AWS Batch?

| Airflow (self-managed or MWAA)                          | Step Functions + Batch                                     |
| ------------------------------------------------------- | ---------------------------------------------------------- |
| Scheduler and workers run all the time → idle cost      | Serverless: pay per state transition; Batch starts compute only when a job runs |
| You manage upgrades, workers and scaling                 | Managed by AWS                                              |
| Great for complex Python DAGs, backfills, many non-AWS tools | Native integration with Lambda, Glue, Batch, ECS; built-in retries and visual flow |

"Our workloads were AWS-native and ran on a schedule, so paying for always-on Airflow infrastructure was wasteful. Step Functions orchestrates the steps with retries and error handling, and Batch spins up containers only while jobs run, so idle compute dropped."

### Q8. ➕ What are the Glue Data Catalog and Athena used for?

- **Glue Data Catalog:** a central metadata store with table names, columns, types, S3 locations and partitions. Glue, Athena and Redshift Spectrum all read it.
- **Athena:** serverless SQL directly on S3 files using the Catalog, **paid per data scanned**. Keep costs low with Parquet, partitioning by date, and selecting only the columns you need.

### Q9. ➕ How did the 30-minute OSI PI time-series pipeline work?

OSI PI is a historian system that stores sensor readings (tags) from power plants.

1. A schedule (EventBridge / Step Functions) triggers every 30 minutes.
2. Read the last successful timestamp (the watermark).
3. Call the PI Web API for the list of tags and the window *watermark → now*.
4. Validate: missing intervals, out-of-range values, duplicate timestamps.
5. Write to S3 partitioned by date, keyed by (tag, timestamp), so re-runs don't duplicate.
6. Move the watermark forward, then refresh the dashboards.

### Q10. ➕ Scraping websites and PDFs – what problems did you handle?

- **BeautifulSoup** for static HTML (fast). **Selenium** for pages that load data with JavaScript or need clicks and logins (slower, so use it only where needed).
- **Page structure changes:** validate the expected fields after each scrape and alert if they're missing, instead of silently loading blanks.
- **Reliability:** timeouts, retries with backoff, polite request rates, and respect for the site's terms.
- **PDFs:** extract tables with a PDF library, then validate row counts and totals.
- **Idempotency:** a unique key per record so re-runs don't duplicate.

---

# 6. Project 4: Federal Bank – Banking Data Ingestion

*Applied Cloud Computing.*

**Interviewer: "What did you do for Federal Bank?"**

"At Federal Bank I automated banking data ingestion and ETL using AWS Glue and PySpark, processing over 2 million records a day.

I built the Glue PySpark jobs that validate, clean and transform the data for downstream reporting. I also built dynamic Glue Crawler workflows to handle schema evolution, so changes in source structure were detected and the Glue Data Catalog stayed up to date.

The workflow was automated with Lambda and EventBridge, with SNS and SES notifications, so the team knew immediately when a job succeeded, failed, or a schema changed.

The main challenges were the data volume, schema changes, data quality and catching failures quickly. The result was reliable, automated processing with much less manual work."

### Q1. How do you process 2 million records daily?

Use distributed processing with PySpark, process only new data each day (incremental loads, Glue job bookmarks), partition the data sensibly, minimise shuffles (filter early, broadcast small lookup tables), and write Parquet partitioned by date. See [Partitioning](PySpark_Interview_QA.md#11-partitioning), [Broadcast join](PySpark_Interview_QA.md#q4-what-is-a-broadcast-join), [Glue job bookmarks](PySpark_Interview_QA.md#q3-glue-job-bookmarks).

### Q2. What is a Glue Crawler?

A Glue Crawler scans a data source such as an S3 path, infers its schema and partitions, and creates or updates tables in the Glue Data Catalog. It is useful for schema discovery, especially with semi-structured data.

### Q3. What happens if the source schema changes?

Detect the change (crawler or schema comparison), check whether it is compatible, update the target schema where appropriate, and make sure downstream jobs handle it. **Don't automatically accept every change**, because a renamed or retyped column can silently break business logic. Alert, review, then apply. Full answer: [A source system changes its schema](Data_Architecture_Modelling_Interview_QA.md#scenario-7-a-source-system-changes-its-schema).

### Q4. How do you ensure data quality in banking data?

Validate:

- primary and business keys
- duplicate transactions
- nulls in mandatory fields
- data types and formats
- valid amounts (no negative or absurd values)
- referential integrity
- source-to-target record counts
- reconciliation of transaction totals

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, in banking, data quality is non-negotiable, because a wrong amount or a duplicate transaction directly affects customers and regulatory reports.

In the Glue jobs, I validated keys and checked for duplicate transactions, nulls in mandatory fields, correct data types and formats, and valid amounts. I also checked referential integrity, for example that every transaction belongs to a known account.

After loading, I reconciled the source and target: record counts and, more importantly, the total transaction amounts, because counts can match while values don't. Records that failed validation were moved to a separate location with the reason, and the team was notified.

So bad data never silently reached the reports, and every rejected record could be traced and fixed.

</details>

### Q5. A Glue job failed – what do you do?

Check the CloudWatch logs to find the failing step and input. Retry if it was a temporary error (throttling, a network issue). Isolate bad records if it was a data problem. Fix and re-run using bookmarks or checkpoints with idempotent writes, so nothing is duplicated. Then add a check or alert so the same failure is caught earlier next time. See [Pipeline fails halfway](Data_Engineering_ETL_Pipelines_Interview_QA.md#scenario-3-the-etl-pipeline-fails-halfway--what-do-you-do).

### Q6. ➕ What did EventBridge, Lambda, SNS and SES each do?

A typical flow:

```
File lands in S3 ─► EventBridge rule ─► Lambda starts the Crawler / Glue job
Glue job state changes (SUCCEEDED / FAILED) ─► EventBridge rule ─► SNS (alerts to the team)
                                                                 └► SES (formatted email reports)
```

- **EventBridge:** routes events (file arrived, job finished) and runs schedules.
- **Lambda:** small glue code that starts jobs and crawlers and checks conditions.
- **SNS:** pub/sub alerts to email, SMS or other subscribers.
- **SES:** sends formatted emails, such as a daily summary with record counts.

---

# 7. Project 5: Axis Bank – RAG Chatbot & Multi-Agent Audit

*Applied Cloud Computing – AI Engineer.*

> Use the framework names from your resume (LangChain + Vertex AI Gemini for the audit system). The [AI file's project section](AI_Implementation_Analytics_Interview_QA.md#8-explaining-your-projects) describes the audit project with Google ADK, so make sure you tell the same story everywhere.

**Interviewer: "Tell me about your AI work for banking."**

"For Axis Bank I built a RAG-based knowledge-base chatbot on Amazon Bedrock, so employees can ask natural-language questions about the bank's internal documents and get answers grounded in those documents.

We extracted text from the documents, split it into chunks, generated embeddings and stored them for vector search. When a user asks a question, we retrieve the most relevant chunks and give them to the LLM as context, so the answer comes from the bank's documents, not the model's memory.

I also designed a multi-agent audit system with LangChain. A root agent coordinates four specialised sub-agents for different audit and compliance areas, using retrieval tools and recommendation workflows with Google Vertex AI and Gemini. We integrated Amazon Bedrock with LangChain too, making it a multi-cloud solution.

The goal was to cut the manual effort of searching documents and reviewing audits."

### Q1. What is RAG?

Retrieval-Augmented Generation: retrieve relevant information from your own knowledge base and give it to the LLM as context, so answers are based on your documents rather than only the model's training. Full answer: [What is RAG?](AI_Implementation_Analytics_Interview_QA.md#q7-what-is-rag-retrieval-augmented-generation)

### Q2. Explain the RAG workflow.

1. Collect the documents.
2. Extract text from PDFs and other files.
3. Split the text into chunks (with some overlap).
4. Generate embeddings for each chunk.
5. Store them in a vector database.
6. Convert the user's question into an embedding.
7. Retrieve the most similar chunks.
8. Pass the chunks and the question to the LLM.
9. Generate the answer with source references.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, RAG has two parts: preparing the knowledge base once, and answering each question.

To prepare, I extract text from the documents and split it into chunks of a few hundred tokens with some overlap, so each chunk holds a complete idea. Each chunk is converted into an embedding and stored in a vector database along with metadata like the document name.

To answer, the user's question is also converted into an embedding, and the vector search finds the most similar chunks. Those chunks go to the LLM with an instruction to answer only from that context and cite the source. If the answer isn't in the documents, it should say so.

This keeps answers grounded in the bank's own documents and lets us update knowledge just by updating documents.

</details>

### Q3. What is an embedding?

A list of numbers (a vector) that represents the meaning of text. Similar meanings give similar vectors, so "How can I apply for a loan?" and "What is the loan application process?" end up close together even though the words differ.

### Q4. RAG vs fine-tuning?

RAG adds **knowledge** (update it by changing documents, with source references). Fine-tuning changes **behaviour or style** (needs retraining, gives no sources). For internal-document Q&A, RAG is the right choice. Full comparison: [RAG vs Fine-tuning](AI_Implementation_Analytics_Interview_QA.md#q8-rag-vs-fine-tuning).

### Q5. What is a multi-agent system?

Several specialised AI agents working together on a complex task, coordinated by a root agent. In the audit example:

- **Root agent:** coordinates the workflow and combines the results.
- **CRM agent:** reviews customer information.
- **RTGS agent:** reviews payment transactions.
- **AML agent:** reviews anti-money-laundering checks.
- **Alerts agent:** reviews raised alerts.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a multi-agent system splits a big task across several specialised agents instead of giving one agent everything.

In the audit system, a root agent receives the audit request and delegates to four sub-agents. One covers customer data, one covers payment transactions, one covers anti-money-laundering checks and one covers alerts. Each has its own instructions and tools, so it stays focused and is easier to test.

The root agent then combines their findings into one audit result with recommendations, which an auditor reviews.

Splitting the work this way gave more accurate results than one large prompt, and let us improve one area without affecting the others.

</details>

### Q6. ➕ How did you improve answer quality and reduce hallucinations?

Tune chunk size and overlap, add metadata filters, use hybrid (keyword + vector) search or re-ranking, set a similarity threshold, tell the model to "answer only from the context, otherwise say you don't know", show sources, keep temperature low, and test against a set of known questions and answers. Details: [RAG follow-up answers](AI_Implementation_Analytics_Interview_QA.md#project-2-idbi-staff-assistance--rag).

### Q7. ➕ Why a multi-cloud setup (Bedrock + Vertex AI)?

Different models and services suited different parts: Bedrock kept bank documents and embeddings inside the AWS environment, while Gemini on Vertex AI was used for the agent reasoning. LangChain abstracts the model provider, so each step can use the best-suited model. Trade-offs: more complex security, networking and cost tracking, so keep sensitive data in one cloud and send only what's needed.

---

# 8. Project 6: Auxilo – API Modernisation

*Applied Cloud Computing – Backend Developer.*

**Interviewer: "Tell me about the Auxilo project."**

"At Auxilo I modernised the backend APIs using FastAPI and AWS serverless services, to improve performance, scalability, security and maintainability.

API Gateway was the entry point, Lambda ran the FastAPI services, and DocumentDB stored the data. Authentication and authorisation used Amazon Cognito with OAuth 2.0.

We implemented traffic splitting for A/B testing with Lambda versions and aliases, so a percentage of traffic could go to a new version before a full rollout, and added SNS notifications and monitoring.

These changes cut API response time by about 40% and made the backend much easier to maintain."

### Q1. What is API Gateway?

The front door for APIs. It handles routing, authentication (for example a Cognito authorizer), throttling and rate limits, request validation, and integration with backends like Lambda.

### Q2. What is AWS Lambda?

Serverless compute: your code runs in response to events (an API call, a file upload, a schedule) without managing servers. You pay only for the time it runs, and it scales automatically.

### Q3. Blue-green vs canary vs A/B testing

| Strategy        | How it works                                                                      |
| --------------- | --------------------------------------------------------------------------------- |
| **Blue-green**  | Two full environments; switch **all** traffic from blue (old) to green (new) at once; switch back to roll back |
| **Canary**      | Send a **small percentage** (e.g. 10%) to the new version, watch errors, then increase gradually |
| **A/B testing** | Split users between versions to compare a **business metric** (conversion, engagement) |

At Auxilo, **Lambda aliases with weighted routing** (for example 90% to v1, 10% to v2) did the traffic splitting.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, these are three ways to release a new version safely, and they differ in how traffic moves.

Blue-green keeps two full environments and switches all traffic from the old one to the new one at once, so rollback is just switching back. Canary sends a small share of traffic, say 10%, to the new version first, watches error rates and latency, and then increases it gradually. A/B testing also splits traffic, but the goal is to compare a business metric between two versions, not just check stability.

At Auxilo, we used Lambda versions and aliases with weighted routing, for example 90% to the current version and 10% to the new one, which let us test changes on real traffic with very low risk.

</details>

### Q4. How do you optimise API performance?

Measure first: response time per endpoint, slow database queries, payload size, and Lambda cold starts. Then fix the cause: add indexes and avoid N+1 queries, return only the needed fields, paginate large lists, cache repeated reads, reuse database connections, and keep the Lambda package small.

### Q5. ➕ How do Cognito and OAuth 2.0 secure the APIs?

1. The user signs in with Cognito (OAuth 2.0 / OpenID Connect flow).
2. Cognito issues tokens: an **ID token** (who the user is) and an **access token** (what they can do), both JWTs with an expiry.
3. Each API call sends the access token in the `Authorization` header.
4. API Gateway's Cognito authorizer validates the signature and expiry, and scopes or groups control what the user can access.

### Q6. ➕ What is a Lambda cold start and how do you reduce it?

The first request to a new Lambda instance must start the runtime and load your code, which adds latency. Reduce it by keeping the deployment package small, initialising clients and DB connections **outside** the handler so they are reused, using **provisioned concurrency** for latency-critical APIs, and avoiding heavy imports.

---

# 9. Project 7: Aadhaar Masking & Vault

*Python Developer – banking sector.*

**Interviewer: "Tell me about the Aadhaar masking project."**

"I built an Aadhaar masking and secure document system for the banking sector, processing more than 1,000 documents a day.

The system reads Aadhaar documents, finds the Aadhaar number and masks it to protect personal data. I used OpenCV and Pillow for image processing and EasyOCR for text extraction. After finding the 12-digit number, the system masks the first 8 digits so only the last 4 are visible, and produces the masked document.

For compliance with Aadhaar Vault rules, the original numbers were encrypted using a Hardware Security Module and stored securely, with documents in CouchDB. I exposed the processing through FastAPI endpoints so other applications could use it."

### Q1. What is OCR?

Optical Character Recognition: converting text inside an image or scanned PDF into machine-readable text, usually with the position (bounding box) of each piece of text.

### Q2. OpenCV vs EasyOCR (vs Pillow)?

| Library     | Role                                                                            |
| ----------- | ------------------------------------------------------------------------------- |
| **OpenCV**  | Image **processing**: grayscale, thresholding, noise removal, deskewing, resizing |
| **EasyOCR** | Deep-learning **OCR**: reads the text and returns it with bounding boxes and confidence |
| **Pillow**  | Simple image handling: open, draw the mask rectangle, save                      |

OpenCV prepares the image so EasyOCR reads it better, and Pillow or OpenCV draws the mask.

### Q3. How do you find Aadhaar numbers in scanned PDFs?

1. Convert each PDF page to an image.
2. Pre-process with OpenCV.
3. Run OCR to get text and bounding boxes.
4. Find candidates with a regex for 12 digits, optionally in groups of 4: `\b[2-9]\d{3}\s?\d{4}\s?\d{4}\b` (Aadhaar numbers don't start with 0 or 1).
5. **Validate with the Verhoeff checksum.** The last digit of an Aadhaar number is a Verhoeff check digit, which filters out random 12-digit numbers such as account numbers.
6. Use the bounding boxes to mask exactly those positions.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, finding the Aadhaar number reliably needs three things: good OCR, a pattern match and a validation step.

First, I convert each PDF page to an image and clean it with OpenCV. Then EasyOCR gives me the text along with the position of each word. I search the text with a regular expression for 12 digits, usually printed in three groups of four, and since Aadhaar numbers don't start with 0 or 1, the pattern excludes those.

Because other 12-digit numbers can appear on a document, I validate every candidate with the Verhoeff checksum, which is how the last digit of an Aadhaar number is calculated. Only valid numbers are masked, using the bounding boxes from the OCR to cover exactly the right area.

</details>

### Q4. How do you handle rotated or low-quality images?

- **Rotation:** detect the skew angle with OpenCV and deskew; or try 0°, 90°, 180° and 270° and keep the orientation with the highest OCR confidence.
- **Low quality:** convert to grayscale, remove noise, use adaptive thresholding, increase contrast, and upscale small images.
- **Still unreadable:** if confidence is low or no valid number is found, send the document to **manual review**. Never pass it on unmasked.

### Q5. How do you protect sensitive data?

- **Mask** the first 8 digits on the output (`XXXX XXXX 1234`).
- **Encrypt** the original number with HSM-managed keys before storage. Keys never leave the HSM.
- Store a **reference token** in business tables instead of the real number (Aadhaar Vault approach).
- **TLS** in transit, encryption at rest, strict role-based access, and audit logs.
- **Never log** Aadhaar numbers, and delete temporary images after processing.

### Q6. Encryption vs hashing?

| Encryption                                   | Hashing                                             |
| -------------------------------------------- | --------------------------------------------------- |
| **Two-way**: can be decrypted with the key   | **One-way**: cannot be reversed                     |
| Use when you need the original value back    | Use to verify or compare without storing the value  |
| Example: storing Aadhaar in the vault (AES, HSM keys) | Example: passwords (bcrypt), matching duplicates (salted SHA-256 / HMAC) |

### Q7. How do you process documents in bulk?

Put the documents in a queue, process them with a pool of worker **processes** (OCR is CPU/GPU-heavy), load the EasyOCR model **once per worker** rather than once per document, use a GPU if available, track each document's status (pending, done, failed) by document ID so re-runs skip finished ones, and monitor throughput and failures.

### Q8. How do you handle failed OCR extraction?

Retry with different pre-processing (another threshold or rotation, upscaling). If there is still no valid Aadhaar number, mark the document as failed with a reason and send it to a manual-review queue. Never release a document as "masked" unless masking was confirmed. Track the failure rate to spot bad scan sources.

---

# 10. Design IIDE's Centralised Data Platform

**Interviewer: "How would you design a centralised data platform for IIDE?"** This is one of the most important questions to prepare.

```
Business sources: CRM · Website · LMS · Payment gateway · Marketing (Meta/Google Ads) · Attendance · Placements
        │   REST APIs · Webhooks · Python · Scheduled jobs · CDC
        ▼
Raw layer (S3 Bronze) – original records, full history, replayable
        │   Glue / Python / SQL: clean · standardise · deduplicate · validate · reconcile
        ▼
Central PostgreSQL – Student master · Lead master · Course & Batch · Enrolments · Payments
        │                 (normalised OLTP model = source of truth)
        ▼
Analytics layer – star schema: fact_enrollments, fact_payments, fact_leads + dimensions
        │
        ├──► BI: Power BI / Looker Studio (standard KPIs, one definition each)
        └──► AI: lead-conversion prediction · RAG student assistant · NL-to-SQL · forecasting

Across everything: orchestration, data-quality checks, reconciliation, monitoring, access control, documentation
```

**How to explain it:**

"First, I would understand the existing systems and where each kind of data lives. For example, students in the LMS, leads in the CRM, payments in the finance system or payment gateway, and campaign data in the marketing platforms.

Then I would identify the common business entities and define a central data model: a student master, lead master, course and batch, enrolments and payments, with clear ownership of each attribute.

Next, I would build ingestion pipelines using APIs, webhooks, scheduled Python jobs and CDC where the source supports it. Raw data lands in a raw layer first, for traceability and replay. Then it is cleaned, standardised, deduplicated and validated before loading into the central PostgreSQL database, designed as a normalised model with primary keys, foreign keys, unique constraints and indexes.

For reporting, I would build a separate analytical model with fact and dimension tables, so dashboards don't load the transactional database. All departments would use the same KPI definitions through Power BI or Looker Studio.

Finally, on this trusted foundation, I would add AI use cases like lead-conversion prediction, a student-support chatbot and natural-language-to-SQL reporting.

My main focus would be one reliable data foundation that every department trusts and that can grow with the business."

**Tables by department:**

| Department | Tables                                |
| ---------- | ------------------------------------- |
| Marketing  | campaigns, lead_sources, ad_spend     |
| Sales      | leads, follow_ups, counsellors        |
| Students   | students, enrollments                 |
| Academics  | courses, batches, attendance          |
| Finance    | payments, invoices, refunds           |
| Placement  | companies, interviews, placements     |

**Key design point:** never one giant table. Separate entities into related tables linked by primary and foreign keys.

Related answers: [Four systems, duplicate students – central architecture](Data_Architecture_Modelling_Interview_QA.md#scenario-1-four-systems-duplicate-student-records--design-a-central-architecture) · [ETL for CRM, Website, LMS and Payments](Data_Engineering_ETL_Pipelines_Interview_QA.md#scenario-1-design-an-etl-pipeline-for-crm-website-lms-and-payment-data) · [Full design answer – step by step](Data_Architecture_Modelling_Interview_QA.md#7-full-design-answer--step-by-step)

---

# 11. Design a Student Database from Scratch (PostgreSQL)

They may ask you to design a student data management system on the spot. This one question covers PostgreSQL, normalisation, relationships, source of truth, ETL, history and reporting, so practise drawing it.

**Entities and relationships:**

```
campaigns 1───* leads *───1 counsellors
                  │ (converts to)
                  ▼
courses 1───* batches 1───* enrollments *───1 students
                              │
                              1───* payments

students *───* batches  → resolved by enrollments (many-to-many bridge table)
attendance: one row per student per batch per class date (composite key)
```

**PostgreSQL schema** (tested on PostgreSQL 17):

```sql
CREATE TABLE counsellors (
    counsellor_id  SERIAL PRIMARY KEY,
    full_name      VARCHAR(100) NOT NULL,
    email          VARCHAR(150) NOT NULL UNIQUE
);

CREATE TABLE campaigns (
    campaign_id  SERIAL PRIMARY KEY,
    name         VARCHAR(150) NOT NULL,
    channel      VARCHAR(50)  NOT NULL,          -- Instagram, Google Ads, Website ...
    start_date   DATE,
    budget       NUMERIC(12,2) CHECK (budget >= 0)
);

CREATE TABLE courses (
    course_id       SERIAL PRIMARY KEY,
    course_name     VARCHAR(150) NOT NULL UNIQUE,
    fee             NUMERIC(10,2) NOT NULL CHECK (fee >= 0),
    duration_weeks  INT CHECK (duration_weeks > 0)
);

CREATE TABLE batches (
    batch_id    SERIAL PRIMARY KEY,
    course_id   INT  NOT NULL REFERENCES courses(course_id),
    start_date  DATE NOT NULL,
    mode        VARCHAR(10) NOT NULL CHECK (mode IN ('ONLINE', 'OFFLINE')),
    campus      VARCHAR(50)
);

CREATE TABLE students (
    student_id  BIGSERIAL PRIMARY KEY,
    full_name   VARCHAR(150) NOT NULL,
    email       VARCHAR(150) NOT NULL UNIQUE,
    phone       VARCHAR(15),
    city        VARCHAR(80),
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE leads (
    lead_id          BIGSERIAL PRIMARY KEY,
    full_name        VARCHAR(150) NOT NULL,
    email            VARCHAR(150),
    phone            VARCHAR(15),
    campaign_id      INT    REFERENCES campaigns(campaign_id),
    counsellor_id    INT    REFERENCES counsellors(counsellor_id),
    course_interest  INT    REFERENCES courses(course_id),
    status           VARCHAR(20) NOT NULL DEFAULT 'NEW'
                     CHECK (status IN ('NEW', 'CONTACTED', 'COUNSELLED', 'CONVERTED', 'LOST')),
    student_id       BIGINT REFERENCES students(student_id),   -- filled when the lead converts
    created_at       TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE enrollments (
    enrollment_id  BIGSERIAL PRIMARY KEY,
    student_id     BIGINT NOT NULL REFERENCES students(student_id),
    batch_id       INT    NOT NULL REFERENCES batches(batch_id),
    lead_id        BIGINT REFERENCES leads(lead_id),
    enrolled_on    DATE   NOT NULL DEFAULT CURRENT_DATE,
    status         VARCHAR(20) NOT NULL DEFAULT 'ACTIVE'
                   CHECK (status IN ('ACTIVE', 'COMPLETED', 'DROPPED')),
    UNIQUE (student_id, batch_id)                -- a student can't join the same batch twice
);

CREATE TABLE payments (
    payment_id      BIGSERIAL PRIMARY KEY,
    enrollment_id   BIGINT NOT NULL REFERENCES enrollments(enrollment_id),
    amount          NUMERIC(10,2) NOT NULL CHECK (amount > 0),
    status          VARCHAR(10) NOT NULL
                    CHECK (status IN ('SUCCESS', 'FAILED', 'PENDING', 'REFUNDED')),
    gateway_txn_id  VARCHAR(100) UNIQUE,         -- stops the same gateway payment loading twice
    paid_at         TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE attendance (
    student_id  BIGINT  NOT NULL REFERENCES students(student_id),
    batch_id    INT     NOT NULL REFERENCES batches(batch_id),
    class_date  DATE    NOT NULL,
    present     BOOLEAN NOT NULL,
    PRIMARY KEY (student_id, batch_id, class_date)   -- composite key
);

-- PostgreSQL does NOT index foreign-key columns automatically – add indexes for joins
CREATE INDEX idx_enrollments_batch    ON enrollments (batch_id);
CREATE INDEX idx_payments_enrollment  ON payments (enrollment_id);
CREATE INDEX idx_leads_status_created ON leads (status, created_at);                   -- composite
CREATE INDEX idx_payments_success_dt  ON payments (paid_at) WHERE status = 'SUCCESS';  -- partial
```

**Design decisions to explain:**

| Decision                                      | Why                                                                      |
| --------------------------------------------- | ------------------------------------------------------------------------ |
| `enrollments` links students and **batches**  | Many-to-many; a course runs many batches, and fees, dates and attendance belong to a batch |
| `UNIQUE (student_id, batch_id)`               | Business rule enforced by the database, not just the app                  |
| `NUMERIC` for money                           | Exact; `FLOAT` gives rounding errors                                      |
| `TIMESTAMPTZ`                                 | Stores the exact moment; safe across time zones                           |
| `CHECK` on status columns                     | Only valid values can enter; easier to extend than an `ENUM` type          |
| `gateway_txn_id UNIQUE`                       | Makes payment loading **idempotent**: a re-run can't double-count revenue  |
| `leads.student_id`                            | Links a lead to the student it converted into → conversion reporting      |
| Separate `leads` and `students`               | Leads are prospects from the CRM; students are confirmed learners. Different owners and lifecycles |
| Indexes on FK columns                         | PostgreSQL does not create them automatically; joins need them            |

**History:** keep changes in an audit table ([Stack Logix Q8](#q8--how-do-you-design-an-audit-trail)) in the OLTP database, and use **SCD Type 2** in the warehouse `dim_student` (with `valid_from`, `valid_to`, `is_current`) so reports can show what was true at any date. See [SCD](Data_Architecture_Modelling_Interview_QA.md#e-slowly-changing-dimensions-scd).

**Reporting layer:** `fact_enrollments`, `fact_payments`, `fact_leads` with `dim_student`, `dim_course`, `dim_batch`, `dim_campaign`, `dim_date` in a star schema. See [Star vs Snowflake](Data_Architecture_Modelling_Interview_QA.md#d-star-schema-vs-snowflake-schema).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the core of a student system is students, courses, batches, enrolments and payments, plus leads and campaigns on the sales side.

A course can run in many batches, and a student can join many batches, so I resolve that many-to-many relationship with an enrolments table that has a unique constraint on student and batch. Payments belong to an enrolment, and attendance has a composite key of student, batch and class date. On the sales side, leads link to a campaign and a counsellor, and when a lead converts it links to the student record, which gives us conversion reporting.

I enforce rules in the database itself: foreign keys, `NOT NULL`, `CHECK` constraints on statuses, `NUMERIC` for money, and a unique gateway transaction ID so the same payment can never be loaded twice. I add indexes on foreign keys and on the columns that reports filter by.

For history, I keep an audit table on the transactional side and SCD Type 2 dimensions in the warehouse. Reporting runs on a separate star schema, so dashboards never slow down the operational system.

</details>

---

# 12. PostgreSQL & Database Questions

The JD asks specifically for strong SQL and PostgreSQL, and your resume doesn't describe your PostgreSQL work in much detail, so expect deep questions here. Be ready to say **which tables you designed, which queries you optimised and what improved.**

| #  | Question                                     | Answer                                                                                     |
| -- | -------------------------------------------- | ------------------------------------------------------------------------------------------ |
| 1  | Design a database from scratch               | [Stack Logix Q2](#q2-how-would-you-design-a-database-from-scratch), [section 11](#11-design-a-student-database-from-scratch-postgresql) |
| 2  | Normalisation                                | [Normalisation](Data_Architecture_Modelling_Interview_QA.md#q8-what-is-normalisation)      |
| 3  | Denormalisation                              | [Denormalisation](Data_Architecture_Modelling_Interview_QA.md#q9-what-is-denormalisation)  |
| 4  | ER diagram                                   | [Q1 below](#q1-what-is-an-er-diagram)                                                      |
| 5  | Primary vs foreign key                       | [PK vs FK](Data_Architecture_Modelling_Interview_QA.md#q10-primary-key-vs-foreign-key), [PK vs unique key](#q3-primary-key-vs-unique-key) |
| 6  | 1:1, 1:many, many:many                       | [Relationship types](Data_Architecture_Modelling_Interview_QA.md#a-relationship-types)     |
| 7  | Indexing                                     | [Q2 below](#q2-what-is-an-index-which-types-does-postgresql-have)                         |
| 8  | Composite index                              | [Q2 below](#q2-what-is-an-index-which-types-does-postgresql-have)                         |
| 9  | Transactions & ACID                          | [Q4 below](#q4-acid-transactions-and-isolation-levels)                                    |
| 10 | Partitioning                                 | [Q5 below](#q5-what-is-table-partitioning)                                                 |
| 11 | Materialized view                            | [Q6 below](#q6-view-vs-materialized-view)                                                  |
| 12 | OLTP vs OLAP                                 | [OLTP vs OLAP](Data_Architecture_Modelling_Interview_QA.md#q3-database-oltp-vs-data-warehouse-olap) |
| 13 | Database migration                           | [Q8 below](#q8-database-migrations)                                                        |
| 14 | Connection pool                              | [Q9 below](#q9-what-is-a-connection-pool)                                                  |
| 15 | Optimise a slow query                        | [Q7 below](#q7-how-do-you-optimise-a-slow-postgresql-query)                               |

### Q1. What is an ER diagram?

An Entity-Relationship diagram is a picture of the data model: **entities** (tables) as boxes, their **attributes** (columns), and **relationships** as lines with cardinality (1:1, 1:many, many:many). It is drawn before building, to agree the design with the business. The diagram at the top of [section 11](#11-design-a-student-database-from-scratch-postgresql) is a simple example.

### Q2. What is an index? Which types does PostgreSQL have?

An index is a separate sorted structure that lets the database find rows without scanning the whole table, like the index at the back of a book.

```sql
CREATE INDEX idx_students_email ON students (email);
```

| Type                      | Use it for                                                      | Example                                                      |
| ------------------------- | --------------------------------------------------------------- | ------------------------------------------------------------ |
| **B-tree** (default)      | `=`, `<`, `>`, `BETWEEN`, `ORDER BY`                            | `ON payments (paid_at)`                                      |
| **Composite**             | Queries filtering on several columns                            | `ON leads (status, created_at)`                              |
| **Partial**               | A frequently queried subset                                     | `ON payments (paid_at) WHERE status = 'SUCCESS'`             |
| **Expression**            | Filters on a function of a column                               | `ON students (LOWER(email))`                                 |
| **Unique**                | Enforcing uniqueness                                            | `UNIQUE (student_id, batch_id)`                              |
| **GIN**                   | JSONB, arrays, full-text search                                 | `USING GIN (metadata)`                                       |

**Composite index rule (leftmost prefix):** an index on `(status, created_at)` helps queries filtering on `status`, or on `status` + `created_at`, but **not** on `created_at` alone. Put the column used with `=` first.

**Trade-offs:** indexes use storage and slow down `INSERT`, `UPDATE` and `DELETE`, so create them for real query patterns only.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, an index is a separate sorted structure that lets PostgreSQL jump straight to matching rows instead of scanning the whole table.

The default is a B-tree, which works for equality, ranges and sorting. I also use composite indexes when queries filter on several columns, keeping in mind that the index only helps when the query uses its leading column. Partial indexes cover hot subsets like successful payments, expression indexes handle things like `LOWER(email)`, and GIN indexes handle JSONB and full-text search.

The trade-off is that every index takes storage and slows down writes, so I create indexes based on real query patterns. Then I confirm with `EXPLAIN ANALYZE` that they are actually used.

</details>

### Q3. Primary key vs unique key?

| Primary key                                  | Unique key                                                           |
| -------------------------------------------- | -------------------------------------------------------------------- |
| Identifies each row; **one** per table       | **Many** allowed per table                                           |
| Can't be `NULL`                              | Allows `NULL`. In PostgreSQL, multiple `NULL`s are allowed by default (PostgreSQL 15+ can block this with `NULLS NOT DISTINCT`) |
| Usually the target of foreign keys           | Enforces business uniqueness, e.g. `email`, `gateway_txn_id`          |

### Q4. ACID, transactions and isolation levels

A **transaction** groups statements so they succeed or fail together:

```sql
BEGIN;
INSERT INTO payments (enrollment_id, amount, status, gateway_txn_id)
VALUES (3, 45000, 'SUCCESS', 'T6');
UPDATE enrollments SET status = 'ACTIVE' WHERE enrollment_id = 3;
COMMIT;   -- or ROLLBACK; if anything fails, neither change is saved
```

| Property        | Meaning                                                     |
| --------------- | ----------------------------------------------------------- |
| **Atomicity**   | All statements succeed, or none do                          |
| **Consistency** | Data always satisfies constraints (keys, `CHECK`, `NOT NULL`) |
| **Isolation**   | Concurrent transactions don't see each other's half-done work |
| **Durability**  | Once committed, it survives a crash (write-ahead log)       |

**Isolation levels in PostgreSQL:**

| Level                         | What it guarantees                                             |
| ----------------------------- | -------------------------------------------------------------- |
| **Read Committed** (default)  | Each statement sees only committed data                         |
| **Repeatable Read**           | The whole transaction sees one consistent snapshot              |
| **Serializable**              | Behaves as if transactions ran one after another; may raise errors you must retry |

PostgreSQL uses **MVCC**: readers don't block writers and writers don't block readers, because each transaction sees its own snapshot of row versions.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a transaction groups several statements so they either all succeed or all fail, and ACID describes what that guarantees.

Atomicity means all or nothing. If I record a payment and activate the enrolment in one transaction, I can never end up with only one of them done. Consistency means constraints always hold. Isolation means concurrent users don't see each other's half-finished changes. Durability means once committed, the data survives a crash.

PostgreSQL's default isolation level is Read Committed. For reports that need one consistent snapshot I would use Repeatable Read, and for critical logic like preventing double booking, Serializable with retries. PostgreSQL implements this with MVCC, so reads and writes don't block each other.

</details>

### Q5. What is table partitioning?

Splitting one large table into smaller physical pieces (partitions) by a key, usually a date, while queries still use the single parent table. PostgreSQL then scans only the relevant partitions (**partition pruning**), and old data can be removed by dropping a partition instead of a slow `DELETE`.

```sql
CREATE TABLE payment_events (
    event_id    BIGINT       NOT NULL,
    payment_id  BIGINT       NOT NULL,
    event_type  VARCHAR(20)  NOT NULL,
    created_at  TIMESTAMPTZ  NOT NULL,
    PRIMARY KEY (event_id, created_at)          -- the partition key must be part of the PK
) PARTITION BY RANGE (created_at);

CREATE TABLE payment_events_2026_12 PARTITION OF payment_events
    FOR VALUES FROM ('2026-12-01') TO ('2027-01-01');
```

Use it for very large, time-based tables such as events, logs and transactions. For small tables a good index is enough. Other types: `LIST` (e.g. by campus) and `HASH`.

### Q6. View vs materialized view?

| View                                        | Materialized view                                          |
| ------------------------------------------- | ---------------------------------------------------------- |
| A saved query; runs every time it's queried | Stores the **result** on disk                              |
| Always up to date                           | Up to date only after `REFRESH`                            |
| No storage                                  | Uses storage, can be indexed, very fast to read            |
| Simplify queries, hide columns (security)   | Heavy aggregations for dashboards                          |

```sql
CREATE MATERIALIZED VIEW mv_monthly_course_revenue AS
SELECT DATE_TRUNC('month', p.paid_at)::date AS month,
       c.course_name,
       SUM(p.amount) AS revenue
FROM payments p
JOIN enrollments e ON e.enrollment_id = p.enrollment_id
JOIN batches b     ON b.batch_id      = e.batch_id
JOIN courses c     ON c.course_id     = b.course_id
WHERE p.status = 'SUCCESS'
GROUP BY 1, 2;

CREATE UNIQUE INDEX ON mv_monthly_course_revenue (month, course_name);  -- needed for CONCURRENTLY
REFRESH MATERIALIZED VIEW CONCURRENTLY mv_monthly_course_revenue;      -- readers are not blocked
```

### Q7. How do you optimise a slow PostgreSQL query?

1. **Measure:** run `EXPLAIN ANALYZE` to see the real plan, row counts and time per step. Use `pg_stat_statements` to find the worst queries overall.
2. **Read the plan:**

| Plan node          | Meaning                                                                  |
| ------------------ | ------------------------------------------------------------------------ |
| **Seq Scan**       | Reads the whole table. Fine for small tables or when most rows are needed; a red flag on big tables with selective filters |
| **Index Scan**     | Uses an index to fetch a few rows                                        |
| **Bitmap Heap Scan** | Uses an index to find many rows, then reads them in page order         |
| **Index Only Scan**| Answered from the index alone. Fastest                                   |

3. **Fix:**
   - Add the right index (composite, partial or expression).
   - Don't wrap indexed columns in functions (`WHERE LOWER(email) = …` needs an expression index).
   - Select only the columns you need.
   - Filter before joining; check the joins don't multiply rows.
   - Replace `NOT IN` with `NOT EXISTS`.
   - Use keyset pagination instead of a large `OFFSET`.
   - Run `ANALYZE` so the planner has fresh statistics, and make sure autovacuum keeps up.
   - Partition very large tables; use materialized views for heavy dashboard aggregations.
4. **Verify:** run `EXPLAIN ANALYZE` again and compare.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, you optimise a query by measuring first, not by guessing.

I start with `EXPLAIN ANALYZE`, which shows the actual plan, the time spent in each step and how many rows each step really produced. The usual problems are a sequential scan on a large table where the filter is selective, a bad join order because statistics are stale, or a join that multiplies rows.

Then I fix the actual cause. I might add the right composite or partial index, rewrite a condition so it can use the index, select only the needed columns, replace `NOT IN` with `NOT EXISTS`, or run `ANALYZE` to refresh statistics. For very large tables I consider partitioning, and for heavy dashboard queries a materialized view.

Finally, I run `EXPLAIN ANALYZE` again to prove the improvement, and I keep an eye on `pg_stat_statements` to catch slow queries early.

</details>

### Q8. Database migrations

A migration is a versioned script that changes the schema (and sometimes moves data) in a controlled, repeatable way.

- Use a tool such as **Alembic** (Python / SQLAlchemy), **Flyway** or **Liquibase**. Keep scripts in Git and run them through CI/CD, never by hand in production.
- Test on staging with production-like data, take a backup first, and have a rollback (down) script.
- For zero downtime use **expand → migrate → contract**: add the new column or table, deploy code that writes both, backfill, switch reads, then drop the old column later.
- Watch out for locks: `CREATE INDEX CONCURRENTLY` on big tables; add new columns as nullable or with a constant default.

For migrating a whole database, see [Lead Scenario 2](#scenario-2-migrate-an-existing-database-without-losing-data).

### Q9. What is a connection pool?

A set of open database connections that the application reuses instead of opening a new one for every request. In PostgreSQL each connection is a separate server process, so opening one is slow and too many will exhaust the server.

- **In the app:** SQLAlchemy's pool (`pool_size`, `max_overflow`, `pool_pre_ping`). See [Connect to a database](Python_Interview_QA.md#q3-connect-to-a-database).
- **In front of the DB:** **PgBouncer**, or **RDS Proxy** on AWS, which is especially important for Lambda, where many short-lived functions can otherwise open hundreds of connections.

### Q10. DELETE vs TRUNCATE vs DROP

| Command      | Removes                      | `WHERE`? | Speed      | Notes                                                                     |
| ------------ | ---------------------------- | -------- | ---------- | ------------------------------------------------------------------------- |
| **DELETE**   | Chosen rows (or all)         | Yes      | Slow on big tables (row by row) | Fires row triggers; space is reclaimed later by VACUUM |
| **TRUNCATE** | All rows                     | No       | Very fast  | Keeps the table; `RESTART IDENTITY` resets IDs; fails if other tables reference it unless `CASCADE` |
| **DROP**     | The table itself and its data | No      | Fast       | Removes structure, indexes and constraints                                |

In PostgreSQL all three are transactional, so even `TRUNCATE` and `DROP` can be rolled back inside a transaction (unlike in some other databases).

### Q11. UPSERT in PostgreSQL – `ON CONFLICT` and `MERGE`

```sql
-- Insert new students, update existing ones – but never overwrite newer data with older
INSERT INTO students (full_name, email, phone, city, updated_at)
VALUES ('Priya Sharma', 'priya@x.com', '9000000099', 'Delhi', '2026-12-05')
ON CONFLICT (email) DO UPDATE
SET full_name  = EXCLUDED.full_name,
    phone      = EXCLUDED.phone,
    city       = EXCLUDED.city,
    updated_at = EXCLUDED.updated_at
WHERE students.updated_at < EXCLUDED.updated_at;

-- PostgreSQL 15+ also supports MERGE (useful from a staging table)
MERGE INTO students t
USING stg_students s
ON t.email = s.email
WHEN MATCHED AND t.updated_at < s.updated_at THEN
    UPDATE SET full_name = s.full_name, phone = s.phone, city = s.city, updated_at = s.updated_at
WHEN NOT MATCHED THEN
    INSERT (full_name, email, phone, city, updated_at)
    VALUES (s.full_name, s.email, s.phone, s.city, s.updated_at);
```

- `ON CONFLICT` needs a unique constraint or index on the conflict column.
- `EXCLUDED` is the row you tried to insert.
- Even when `ON CONFLICT` updates instead of inserting, the `BIGSERIAL` sequence still moves forward, so IDs can have gaps. That is normal; never rely on IDs being continuous.

Concept: [INSERT vs UPDATE vs UPSERT vs MERGE](Data_Engineering_ETL_Pipelines_Interview_QA.md#q11-insert-vs-update-vs-upsert-vs-merge).

### Q12. Stored procedure vs function

| Function                                         | Stored procedure                                    |
| ------------------------------------------------ | --------------------------------------------------- |
| Returns a value or table; used **inside a query** | Called with `CALL`; does not return a value like a function |
| Can't `COMMIT` inside                            | **Can `COMMIT` / `ROLLBACK` inside** (useful for batch jobs) |
| `SELECT course_revenue(1);`                      | `CALL mark_dropped_enrollments(30);`                |

```sql
CREATE FUNCTION course_revenue(p_course_id INT)
RETURNS NUMERIC
LANGUAGE sql
AS $$
    SELECT COALESCE(SUM(p.amount), 0)
    FROM payments p
    JOIN enrollments e ON e.enrollment_id = p.enrollment_id
    JOIN batches b     ON b.batch_id      = e.batch_id
    WHERE b.course_id = p_course_id
      AND p.status = 'SUCCESS';
$$;
```

---

# 13. SQL Practice on the IIDE Schema

All queries use the [section 11 schema](#11-design-a-student-database-from-scratch-postgresql) and were tested on PostgreSQL 17.

### Q1. Find duplicate lead emails

```sql
SELECT LOWER(TRIM(email)) AS email, COUNT(*) AS cnt
FROM leads
GROUP BY LOWER(TRIM(email))
HAVING COUNT(*) > 1;
```

Standardise before comparing, or `RAVI@x.com` and `ravi@x.com` are counted as different people.

### Q2. Second-highest course fee

```sql
-- Option 1: MAX below MAX
SELECT MAX(fee) AS second_highest_fee
FROM courses
WHERE fee < (SELECT MAX(fee) FROM courses);

-- Option 2: DENSE_RANK – easy to change to the Nth highest
SELECT DISTINCT fee
FROM (
    SELECT fee, DENSE_RANK() OVER (ORDER BY fee DESC) AS rnk
    FROM courses
) t
WHERE rnk = 2;
```

### Q3. Students who have not made any successful payment

```sql
SELECT s.student_id, s.full_name
FROM students s
WHERE NOT EXISTS (
    SELECT 1
    FROM enrollments e
    JOIN payments p ON p.enrollment_id = e.enrollment_id
    WHERE e.student_id = s.student_id
      AND p.status = 'SUCCESS'
);
```

Payments link to **enrolments**, not directly to students, so go through `enrollments`. Use `NOT EXISTS` rather than a `LEFT JOIN … IS NULL` here, because one student can have several enrolments and failed payments.

### Q4. Total revenue by course

```sql
SELECT c.course_name,
       SUM(p.amount) AS total_revenue
FROM courses c
JOIN batches b     ON b.course_id     = c.course_id
JOIN enrollments e ON e.batch_id      = b.batch_id
JOIN payments p    ON p.enrollment_id = e.enrollment_id
WHERE p.status = 'SUCCESS'
GROUP BY c.course_name
ORDER BY total_revenue DESC;
```

### Q5. Latest record for each student

```sql
-- Standard SQL
SELECT *
FROM (
    SELECT *,
           ROW_NUMBER() OVER (PARTITION BY student_id ORDER BY updated_at DESC) AS rn
    FROM stg_student_updates
) t
WHERE rn = 1;

-- PostgreSQL shortcut
SELECT DISTINCT ON (student_id) *
FROM stg_student_updates
ORDER BY student_id, updated_at DESC;
```

### Q6. Monthly revenue with month-over-month growth

```sql
WITH monthly AS (
    SELECT DATE_TRUNC('month', paid_at)::date AS month,
           SUM(amount)                         AS revenue
    FROM payments
    WHERE status = 'SUCCESS'
    GROUP BY 1
)
SELECT month,
       revenue,
       LAG(revenue) OVER (ORDER BY month) AS prev_revenue,
       ROUND(100.0 * (revenue - LAG(revenue) OVER (ORDER BY month))
             / NULLIF(LAG(revenue) OVER (ORDER BY month), 0), 2) AS growth_pct
FROM monthly
ORDER BY month;
```

`NULLIF(…, 0)` avoids division by zero.

### Q7. Students who paid more than ₹50,000 (CTE)

```sql
WITH student_revenue AS (
    SELECT e.student_id,
           SUM(p.amount) AS total_paid
    FROM enrollments e
    JOIN payments p ON p.enrollment_id = e.enrollment_id
    WHERE p.status = 'SUCCESS'
    GROUP BY e.student_id
)
SELECT s.full_name, r.total_paid
FROM student_revenue r
JOIN students s ON s.student_id = r.student_id
WHERE r.total_paid > 50000;
```

A **CTE** (`WITH`) is a named temporary result used in the next query. It makes long queries readable, step by step.

### Q8. Lead conversion rate by channel

```sql
SELECT c.channel,
       COUNT(*)                                       AS leads,
       COUNT(*) FILTER (WHERE l.status = 'CONVERTED') AS converted,
       ROUND(100.0 * COUNT(*) FILTER (WHERE l.status = 'CONVERTED') / COUNT(*), 1) AS conversion_pct
FROM leads l
JOIN campaigns c ON c.campaign_id = l.campaign_id
GROUP BY c.channel
ORDER BY conversion_pct DESC;
```

`FILTER (WHERE …)` is PostgreSQL's clean way to do a conditional count (same as `SUM(CASE WHEN … THEN 1 ELSE 0 END)`).

### Q9. Outstanding fees per enrolment

```sql
SELECT e.enrollment_id,
       s.full_name,
       c.course_name,
       c.fee,
       COALESCE(SUM(p.amount) FILTER (WHERE p.status = 'SUCCESS'), 0)         AS paid,
       c.fee - COALESCE(SUM(p.amount) FILTER (WHERE p.status = 'SUCCESS'), 0) AS outstanding
FROM enrollments e
JOIN students s      ON s.student_id     = e.student_id
JOIN batches b       ON b.batch_id       = e.batch_id
JOIN courses c       ON c.course_id      = b.course_id
LEFT JOIN payments p ON p.enrollment_id  = e.enrollment_id
GROUP BY e.enrollment_id, s.full_name, c.course_name, c.fee
HAVING c.fee - COALESCE(SUM(p.amount) FILTER (WHERE p.status = 'SUCCESS'), 0) > 0
ORDER BY outstanding DESC;
```

`LEFT JOIN` keeps enrolments with no payments at all; `COALESCE` turns their `NULL` total into 0.

### Q10. Rank counsellors by conversions

```sql
SELECT counsellor, converted, RANK() OVER (ORDER BY converted DESC) AS rnk
FROM (
    SELECT co.full_name AS counsellor,
           COUNT(*) FILTER (WHERE l.status = 'CONVERTED') AS converted
    FROM leads l
    JOIN counsellors co ON co.counsellor_id = l.counsellor_id
    GROUP BY co.full_name
) t;
```

### SQL concepts to be ready for

| Question                         | Short answer                                                                                         |
| -------------------------------- | ---------------------------------------------------------------------------------------------------- |
| INNER vs LEFT vs FULL OUTER JOIN | INNER = only matches; LEFT = all left rows + matches (`NULL` if none); FULL = all rows from both sides |
| UNION vs UNION ALL               | `UNION` removes duplicates (extra sort, slower); `UNION ALL` keeps all rows. Use `UNION ALL` unless you need de-duplication |
| WHERE vs HAVING                  | `WHERE` filters rows **before** grouping; `HAVING` filters groups **after** aggregation               |
| ROW_NUMBER vs RANK vs DENSE_RANK | For values 100, 90, 90, 80: ROW_NUMBER 1,2,3,4 · RANK 1,2,2,4 · DENSE_RANK 1,2,2,3                    |
| Subquery vs CTE                  | Same result; a CTE is named and readable, can be referenced more than once, and can be recursive       |
| Correlated subquery              | A subquery that uses the outer row (like Q3); runs logically once per outer row                       |
| EXISTS vs IN / NOT IN            | `NOT IN` returns **no rows** if the subquery contains a `NULL`. Use `NOT EXISTS` for "missing" checks |
| Window function                  | Calculates across related rows **without** collapsing them: `SUM(...) OVER (PARTITION BY ... ORDER BY ...)` |
| Views vs materialized views      | [Q6 in section 12](#q6-view-vs-materialized-view)                                                    |
| Execution plan / index vs seq scan | [Q7 in section 12](#q7-how-do-you-optimise-a-slow-postgresql-query)                                |

More SQL: [ETL SQL questions](Data_Engineering_ETL_Pipelines_Interview_QA.md#3-practical-sql-questions) · [BI SQL questions](Reporting_BI_Interview_QA.md#4-practical-sql-questions) · [Architecture SQL questions](Data_Architecture_Modelling_Interview_QA.md#6-practical-sql-questions)

---

# 14. ETL, Source of Truth, BI & AI – IIDE Questions

The basics are in the topic files. This section has the quick map plus the IIDE-specific questions.

### Quick map – where each answer is

| Question                          | One line                                                              | Full answer |
| --------------------------------- | --------------------------------------------------------------------- | ----------- |
| ETL vs ELT                        | Transform before loading vs load raw then transform in the warehouse   | [ETL file Q2](Data_Engineering_ETL_Pipelines_Interview_QA.md#q2-what-is-elt-and-how-is-it-different-from-etl) |
| Incremental loading               | Load only new or changed records                                       | [ETL file Q5](Data_Engineering_ETL_Pipelines_Interview_QA.md#q5-full-load-vs-incremental-load) |
| CDC                               | Capture inserts, updates and deletes from the source's change log      | [ETL file Q7](Data_Engineering_ETL_Pipelines_Interview_QA.md#q7-what-is-cdc-change-data-capture) |
| Watermark                         | Saved "last processed" point for the next run                          | [ETL file Q6](Data_Engineering_ETL_Pipelines_Interview_QA.md#q6-what-is-a-watermark) |
| Idempotency                       | Running again gives the same result, no duplicates                     | [ETL file Q10](Data_Engineering_ETL_Pipelines_Interview_QA.md#q10-idempotency-in-etl) |
| Orchestration                     | Scheduling and ordering pipeline tasks with dependencies and retries   | [ETL file Q12](Data_Engineering_ETL_Pipelines_Interview_QA.md#q12-what-is-pipeline-orchestration) |
| Dead-letter queue                 | Where records that keep failing are parked for review                  | [ETL file Scenario 3](Data_Engineering_ETL_Pipelines_Interview_QA.md#scenario-3-the-etl-pipeline-fails-halfway--what-do-you-do) |
| Incremental ETL pipeline (scenario) | Watermark → staging → validate → MERGE → move watermark              | [ETL file Scenario 2](Data_Engineering_ETL_Pipelines_Interview_QA.md#scenario-2-10-million-rows-in-the-source-only-10000-change-daily--how-do-you-load) |
| MDM                               | Managing core entities (students, courses) consistently                | [Data Mgmt 1](Data_Management_Interview_QA.md#1-what-is-master-data-management-mdm) |
| Governance                        | Ownership, standards, access and policies for data                     | [Data Mgmt 2](Data_Management_Interview_QA.md#2-what-is-data-governance) |
| Lineage                           | Where data came from and how it was transformed                        | [Data Mgmt 3](Data_Management_Interview_QA.md#3-what-is-data-lineage) |
| Golden record                     | The single trusted merged record for an entity                         | [Stack Logix Q9](#q9--what-is-a-golden-record) |
| Reconciliation                    | Comparing source and target to find gaps                               | [Data Mgmt reconciliation](Data_Management_Interview_QA.md#4-what-is-data-reconciliation) |
| Profiling                         | Studying structure, quality and distributions before using data        | [Data Mgmt 5](Data_Management_Interview_QA.md#5-what-is-data-profiling) |
| SCD Type 1 vs 2                   | Overwrite vs keep history with valid-from / valid-to                   | [SCD](Data_Architecture_Modelling_Interview_QA.md#e-slowly-changing-dimensions-scd) |
| Referential integrity             | Every foreign key points to a row that exists                          | [Architecture Q13](Data_Architecture_Modelling_Interview_QA.md#q13-what-is-referential-integrity) |
| Fact vs dimension, star schema    | Facts = measurable events; dimensions = descriptive context            | [Fact vs Dimension](Data_Architecture_Modelling_Interview_QA.md#b-fact-table-vs-dimension-table), [Star vs Snowflake](Data_Architecture_Modelling_Interview_QA.md#d-star-schema-vs-snowflake-schema) |
| Two dashboards show different revenue | Different definitions, filters, refunds, refresh times, duplicates, bad joins | [BI Scenario 9](Reporting_BI_Interview_QA.md#scenario-9-two-dashboards-show-different-customer-counts--why), [Data Mgmt Scenario 5](Data_Management_Interview_QA.md#scenario-5-daily-reports-show-different-revenue-numbers) |
| RAG, agents, hallucination, evaluation | —                                                                 | [AI file](AI_Implementation_Analytics_Interview_QA.md) |
| Text-to-SQL and SQL safety        | Generate SQL from a question; read-only user, SELECT-only, allow-list, limits | [Samuel Q4](#q4-how-does-your-natural-language-to-sql-agent-work) |
| What is LangGraph?                | A framework for building agents as a graph of steps with shared state, loops and retries | [Samuel Q4](#q4-how-does-your-natural-language-to-sql-agent-work) |
| Lead conversion prediction        | Predict the probability that a lead enrols                             | [AI Scenario 3](AI_Implementation_Analytics_Interview_QA.md#scenario-3-predict-whether-a-lead-will-convert) |

### Scenario: The CRM shows 1,000 leads but the central database shows 950

"First, I would compare the two counts using exactly the same date range and filters, because a different time zone or filter often explains the gap by itself.

Then I would compare the unique lead IDs on both sides to list exactly which 50 are missing, rather than just knowing the totals differ.

For those records I would check whether they failed ingestion, were rejected by validation, or were merged by deduplication, which could be correct if they were real duplicates. I would also check the incremental watermark, API pagination, pipeline logs and transformation rules.

Finally, I would reprocess the genuinely missing records, fix the root cause, and add an automated daily reconciliation that alerts when the counts don't match."

See also [API returns 1,000, only 700 loaded](Data_Engineering_ETL_Pipelines_Interview_QA.md#scenario-4-the-api-returns-1000-records-but-only-700-get-loaded).

### Scenario: A student changes their email in the LMS but the CRM still shows the old one

"First, I would confirm which system owns the student email. Say it's the LMS.

Then I would capture the change through CDC, a webhook or the next incremental load, update the central student master, and record the old and new value in the audit history.

From the master, the new email is pushed to downstream systems like the CRM according to the integration rules.

Finally, I would add a reconciliation check that compares key attributes between the master and each system, so any system that missed an update is flagged automatically."

### KPIs I would build for IIDE

| Department | KPIs                                                                        |
| ---------- | --------------------------------------------------------------------------- |
| Marketing  | Leads generated, **CPL** (cost per lead = spend ÷ leads), campaign ROI        |
| Sales      | Lead-to-enrolment **conversion rate**, counsellor conversion, response time  |
| Admissions | Enrolments, admission rate, seats filled per batch                          |
| Finance    | Revenue, outstanding fees, refunds, collection rate                         |
| Academics  | Attendance %, course completion rate, drop-out rate                         |
| Placement  | Placement rate, interview-to-offer conversion, average package              |

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, KPIs should follow the student journey, from the first ad click to placement, so every department sees its part of the same funnel.

For marketing, I would track leads generated, cost per lead and campaign ROI. For sales, the lead-to-enrolment conversion rate and conversion by counsellor. For admissions, enrolments and seats filled per batch. For finance, revenue, outstanding fees and refunds. For academics, attendance, completion and drop-out rates. And for placements, the placement rate and interview-to-offer conversion.

The important part is that each KPI has one agreed definition, for example whether revenue includes refunds, stored centrally and reused by every report. That way leadership sees one consistent number across all departments.

</details>

### Three AI use cases to propose for IIDE

1. **Lead conversion prediction:** use historical CRM data (lead source, campaign, course interest, counselling history, response time, interactions) to score each lead's probability of enrolling. **Output:** a prioritised follow-up list for counsellors.
2. **AI student-support assistant (RAG):** answers student questions from approved documents (course details, academic and fee policies, attendance rules, assignment guidelines, placement information), with sources, and hands over to a human when unsure.
3. **Natural-language-to-SQL reporting agent:** business teams ask "How many leads came from Instagram last month?", "Which course has the best conversion rate?" or "What was revenue this quarter?" and get answers from validated, read-only queries.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, AI at IIDE should start with use cases that have clear business value and data that already exists.

The first is lead conversion prediction. Using historical CRM data like lead source, campaign, course interest, counselling history and response time, a model scores every new lead's chance of enrolling, so counsellors call the most promising leads first. That directly improves conversion and counsellor productivity.

The second is a RAG-based student-support assistant that answers questions about courses, fees, attendance and placements from approved documents, with sources, and hands over to a human when it isn't sure.

The third is a natural-language-to-SQL reporting agent, similar to what I've already built. Business teams ask questions in plain English and get answers from safe, read-only queries on the central database.

All three depend on the clean, centralised data foundation, which is why I would build that first.

</details>

---

# 15. Lead-Level Scenarios

A Lead must show ownership and decision-making, not just coding.

### Scenario 1: Every department maintains its own database – what will you do?

"I would not migrate everything into one database straight away.

First, I would run a data discovery exercise: list the systems, their owners, the entities each one holds and how they're connected. Then I would identify the common entities like students, leads, courses and payments, agree on who owns each entity and attribute, find duplicate records, and design a canonical data model.

Next, I would set up integration using APIs, CDC or scheduled loads, and migrate in phases, one domain at a time, validating each phase with reconciliation. Reporting would move to the central platform step by step.

This way the business keeps running while we move towards one source of truth."

### Scenario 2: Migrate an existing database without losing data

1. Analyse the existing schema, data volumes and dependencies (apps, reports, jobs).
2. Design the target schema and the mapping from old to new.
3. Do an initial full load.
4. Start CDC or incremental sync to keep the target up to date.
5. Validate record counts and key business totals.
6. Run source-to-target reconciliation.
7. Test the applications against the new database.
8. Plan a controlled cutover (freeze writes, final sync, switch connections).
9. Keep a rollback plan and the old database read-only until the business signs off.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a safe migration is about never having a moment where data exists in only one place without a way back.

First, I would analyse the existing schema, data volumes and everything that depends on it, then design the target schema with a clear mapping. I would do an initial full load, then keep the new database in sync with CDC or incremental loads while the old one is still live.

Before switching, I would validate thoroughly: record counts, key business totals like revenue, and reconciliation of sample records, plus testing the applications against the new database.

The cutover is planned. Writes are briefly frozen, a final sync runs and the connections are switched. The old database stays available read-only with a rollback plan until the business confirms everything is correct.

</details>

### Scenario 3: How would you handle 10 million records daily?

"First, I would understand the volume, frequency, latency needs and what the source supports. Then I would use incremental ingestion or CDC so we never reload everything. For transformation I would use PySpark or another distributed engine if the workload needs it, with sensible partitioning, optimised joins and fewer shuffles. I would keep raw data separate from curated data, and use a data lake or warehouse depending on how it's queried. Around it all: orchestration, monitoring, retries, data-quality checks and cost monitoring."

See [10M rows, 10K change daily](Data_Engineering_ETL_Pipelines_Interview_QA.md#scenario-2-10-million-rows-in-the-source-only-10000-change-daily--how-do-you-load) · [PySpark job takes 3 hours](Data_Engineering_ETL_Pipelines_Interview_QA.md#scenario-7-a-pyspark-job-takes-3-hours-for-100-gb--how-do-you-speed-it-up).

### Scenario 4: Management says their reports are wrong – what will you do?

"First, I would find out exactly which metric is wrong and by how much, and which data source the report uses. Then I would trace the data from the source through ingestion and transformation to the report, checking joins, filters, aggregations, duplicates, date ranges and the business definition. I would compare the result with the source system to find the root cause. After fixing it, I would centralise the metric definition and add automated reconciliation, so the same problem can't come back silently."

See [Dashboard shows wrong revenue](Reporting_BI_Interview_QA.md#scenario-4-the-dashboard-shows-wrong-revenue--how-do-you-troubleshoot).

### Scenario 5: How would you maintain historical student data?

Use **SCD Type 2**: when a student changes course or phone number, close the old row (`valid_to`, `is_current = false`) and insert a new current row. Then you can see what the student's data looked like on any date. See [How do you manage historical data?](Data_Management_Interview_QA.md#5-how-do-you-manage-historical-data).

### Scenario 6: How would you manage a team and deliver a project?

"I would break the project into smaller deliverables. I would gather requirements from stakeholders, define the architecture and technical standards, and identify dependencies. Then I would prioritise, assign work according to each person's strengths, and set milestones. I would review database designs, SQL and ETL code, track progress, and raise risks early. I would make sure architecture decisions, pipeline logic and processes are documented so the team doesn't depend on one person."

### Scenario 7: ➕ What would you do in your first 90 days?

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the first 90 days should build understanding first, then deliver a visible quick win, then lay the long-term foundation.

In the first 30 days, I would meet each department, map every system and data flow, and understand which reports leadership relies on and where the numbers don't match. I would document the current state and the biggest data pain points.

In days 30 to 60, I would design the target architecture and the central data model, agree ownership of key entities and KPI definitions with the business, and deliver one quick win. For example, an automated, reconciled lead-to-enrolment funnel report that replaces a manual Excel process.

In days 60 to 90, I would build the first production pipelines into the central PostgreSQL database for the core entities like students, leads, enrolments and payments, with data-quality checks, monitoring and documentation, and agree a roadmap for the remaining sources and the first AI use case.

</details>

### Scenario 8: ➕ How do you maintain quality standards across the team's work?

- **Standards:** naming conventions, SQL style guide, data-model review checklist, and a pipeline template (logging, retries, idempotency built in).
- **Reviews:** every SQL, schema and pipeline change goes through a pull request. Check correctness, performance (`EXPLAIN`), constraints, tests and documentation.
- **Automation:** CI runs linting, unit tests and data-quality tests on every change.
- **Documentation:** data dictionary, KPI definitions and architecture diagrams kept up to date.

### Scenario 9: ➕ Five departments ask for reports at the same time – how do you prioritise?

"I would list all the requests and score each one on business impact and effort, and check whether several departments are really asking for the same underlying data. I would agree the priorities with leadership so the order is transparent, not just whoever asks loudest. I would deliver quick wins first and, where possible, build shared datasets that serve several requests at once, instead of one-off reports."

### Scenario 10: ➕ Build vs buy – would you write custom pipelines or use a tool?

"For standard SaaS sources like CRMs and ad platforms, I would first look at managed connectors such as Airbyte or Fivetran, because maintaining API code for every source is expensive. For transformations in SQL, a tool like dbt gives testing, documentation and lineage. I would write custom Python where the source is unusual, the logic is complex, or the tool's cost is too high for the volume. The decision is total cost: licence plus the engineering time to build and maintain."

### Scenario 11: ➕ How would you mentor a junior engineer?

"I would pair with them on real tasks first, then gradually give them full ownership of small pieces. In code reviews I would explain the *why* behind each comment, not just ask for changes. I would share templates and documentation so they can work independently, and hold regular one-to-ones to check progress and unblock them."

### Scenario 12: ➕ How do you control cloud and infrastructure cost?

Use incremental loads instead of full reloads, right-size Glue workers and instances to the real data volume, use serverless or on-demand compute instead of always-on servers (Airflow → Step Functions + Batch at Tata Power), store data as Parquet partitioned by date to cut Athena and warehouse scans, use S3 lifecycle rules for old raw data, and set budgets and cost alerts.

---

# 16. HR & Managerial Questions

### Q1. Why are you looking for a change?

"I'm looking for a role where I can take more ownership of data engineering and architecture. In my current and previous roles I've built ETL pipelines, designed databases, worked on cloud infrastructure and AI applications. Now I want to build a centralised data platform end to end, define the architecture standards, and improve business decisions through analytics and AI. This role combines all of that, so it's the right next step for me."

### Q2. Why IIDE?

"IIDE is in digital education, where data drives marketing, admissions, student engagement, finance and growth. I see a real opportunity to build a strong data foundation by integrating these systems into one reliable source of truth. I'm also excited by the practical AI opportunities: lead prediction, student-support automation and intelligent reporting. My experience in data engineering, database design and AI applications fits these needs well."

### Q3. Why should we hire you for a Lead role?

"I bring a combination of data engineering, backend development and AI engineering. I have hands-on experience building ETL pipelines on large datasets, designing database structures, integrating many data sources and building cloud applications. I've also built a centralised database platform, RAG applications, SQL agents and forecasting solutions. I can understand business requirements, turn them into a technical architecture and own the implementation end to end, so I can contribute not just pipelines but the whole data and analytics ecosystem."

### Q4. What is your biggest technical achievement?

"Optimising a demand-planning process from about 40 minutes to about 6 minutes, around 85% faster. I analysed the processing logic, found the inefficient row-level operations, and rewrote them with Pandas vectorisation and parallel batch processing, then verified the output matched the original exactly. I'm proud of it because it improved operational efficiency without compromising correctness."

### Q5. What is your weakness?

"Earlier in my career, I focused heavily on the technical implementation. I've learned that understanding business requirements and communicating technical decisions are just as important. I've been improving by documenting requirements before building, discussing architecture decisions with stakeholders, and explaining solutions in terms of business impact."

### Q6. ➕ Tell me about a difficult problem you solved (STAR)

Use **Situation → Task → Action → Result**. Example from Federal Bank, adjusted to what actually happened:

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a good example is from the Federal Bank project.

Situation: we were ingesting over 2 million banking records a day, and source systems sometimes changed their structure, adding or changing columns. That broke downstream jobs or, worse, loaded data incorrectly.

Task: my job was to make the pipeline handle schema changes safely and make sure the team knew immediately when something changed.

Action: I built dynamic Glue Crawler workflows that detect schema changes and update the Glue Data Catalog. I added validation in the PySpark jobs so incompatible changes are stopped instead of silently loaded, and set up EventBridge, Lambda, SNS and SES so the team got an alert as soon as a schema changed or a job failed.

Result: schema changes stopped causing silent data problems, failures were caught the same day, and the amount of manual checking dropped significantly.

</details>

### Q7. ➕ Have you led or mentored a team?

Answer honestly. If you haven't had a formal manager title, say so, then give real examples of technical leadership:

"I haven't had a formal people-manager title yet, but I've taken technical ownership of modules end to end, such as the central database design for Stack Logix. [Add real examples: reviewing teammates' code, guiding juniors, leading client discussions, deciding the architecture.] I'm ready to step into a formal lead role, and this position is a natural next step."

### Q8. ➕ Where do you see yourself in 3–5 years?

"I see myself leading data architecture and analytics for an organisation, owning a platform that every department relies on, mentoring a team of data engineers, and delivering AI solutions that make a measurable difference to the business. I'd like to grow into that here, by building IIDE's data foundation from the start."

### Q9. ➕ If asked about the years between graduating (2016) and 2022

Keep it short, honest and positive, then bring it back to your skills: say what you were doing in those years, what you learned that helps you now, and how you moved into data engineering (the certifications on your resume support this). Don't over-explain; one or two sentences is enough.

### Q10. ➕ Expected salary and notice period

Research the market range for Lead Data Engineer roles in Mumbai beforehand. Give a range based on your current pay and the role's responsibilities, say you are open to discussing the full package, and state your notice period clearly (and whether it can be shortened).

---

# 17. Questions to Ask the Interviewer

As a Lead candidate, always ask a few meaningful questions:

1. Which systems does IIDE currently use for CRM, LMS, student management and finance?
2. Is there already a central database or data warehouse, or will this role design it from scratch?
3. What is the current data infrastructure: PostgreSQL, AWS, BigQuery, Snowflake or something else?
4. What are the biggest data-consistency or reporting problems the business faces today?
5. What would you expect this role to deliver in the first 90 days?
6. Will this role build a data team, or start with individual ownership of the architecture and implementation?

These show you are thinking about their technical roadmap, not just the job description.

---

# 18. What to Practise Most

| Priority     | Topic                                        | Where                                                                 |
| ------------ | -------------------------------------------- | --------------------------------------------------------------------- |
| Very high    | PostgreSQL & database design                 | [section 11](#11-design-a-student-database-from-scratch-postgresql), [section 12](#12-postgresql--database-questions) |
| Very high    | Source of truth & MDM                         | [Data Management file](Data_Management_Interview_QA.md)               |
| Very high    | ETL/ELT & incremental loading                 | [ETL file](Data_Engineering_ETL_Pipelines_Interview_QA.md)            |
| Very high    | SQL queries & optimisation                    | [section 13](#13-sql-practice-on-the-iide-schema), [Q7](#q7-how-do-you-optimise-a-slow-postgresql-query) |
| High         | Data modelling & warehousing                  | [Architecture file](Data_Architecture_Modelling_Interview_QA.md)      |
| High         | Data quality & reconciliation                 | [Data Management file](Data_Management_Interview_QA.md)               |
| High         | Architecture & migrations                     | [section 10](#10-design-iides-centralised-data-platform), [Lead Scenario 2](#scenario-2-migrate-an-existing-database-without-losing-data) |
| High         | AI use cases & SQL agents                     | [section 14](#three-ai-use-cases-to-propose-for-iide), [Samuel Q4](#q4-how-does-your-natural-language-to-sql-agent-work) |
| High         | Leadership & ownership                        | [section 15](#15-lead-level-scenarios)                                |
| Medium       | Power BI & business KPIs                      | [BI file](Reporting_BI_Interview_QA.md)                               |

**Practise out loud:**

- The 2-minute introduction.
- All seven projects without reading, each covering **why, how, challenge and result**.
- Drawing the Stack Logix central database, the Tata Power Bronze/Silver/Gold flow, and the IIDE student database on a whiteboard.
- 15–20 PostgreSQL queries from [section 13](#13-sql-practice-on-the-iide-schema).
- The 90-day plan.

Never invent metrics or claim features you didn't build. Every number on your resume will get a "how exactly?" follow-up.
