# Reporting & Business Intelligence – Data Engineer Interview Q&A

Simple, interview-ready answers on preparing data for reports and dashboards, standardising KPIs, and making sure management sees correct numbers.

**Running example:** an organisation has CRM, LMS, website and payment data. Management wants a dashboard with total students, active students, course-wise enrollment, total revenue, pending payments and monthly revenue growth. The Data Engineer's job is to give Power BI / Tableau / Looker Studio **clean, reliable datasets** to build that from.

> Topics already explained in the other files are **linked, not repeated**:
> [Data_Management_Interview_QA.md](Data_Management_Interview_QA.md) (Reconciliation, different revenue numbers, Excel automation),
> [Data_Architecture_Modelling_Interview_QA.md](Data_Architecture_Modelling_Interview_QA.md) (Fact vs Dimension, Star vs Snowflake),
> [Data_Engineering_ETL_Pipelines_Interview_QA.md](Data_Engineering_ETL_Pipelines_Interview_QA.md) (Incremental loading, CDC, Orchestration).
> Sections marked **➕ Added** are answers that were missing from the original notes.

## Table of Contents

1. [Theory Questions](#1-theory-questions)
2. [Power BI Questions](#2-power-bi-questions)
3. [Scenario-Based Questions](#3-scenario-based-questions)
4. [Practical SQL Questions](#4-practical-sql-questions)
5. [Data Engineer vs BI Developer](#5-data-engineer-vs-bi-developer)
6. [Explaining Your Own Project](#6-explaining-your-own-project)
7. [Quick Revision – Cheat Sheet](#7-quick-revision--cheat-sheet)
8. [Mock Test (Self-Check)](#8-mock-test-self-check)

---

# 1. Theory Questions

## Q1. What is Business Intelligence (BI)?

**Answer:**

BI is **collecting, integrating, analysing and presenting business data so people can make better decisions**. Tools like Power BI, Tableau and Looker Studio turn structured data into dashboards, reports, charts and KPIs.

**Example:** Management uses a BI dashboard to track monthly revenue, customer growth and sales performance.

**Follow-up: What is the Data Engineer's role in BI?**
To make sure BI tools get **reliable data** – build ETL pipelines, integrate sources, create analytical models (fact/dimension tables), and run data quality checks so every report uses consistent numbers.

---

## Q2. Reporting vs Business Intelligence

| Reporting                      | Business Intelligence                               |
| ------------------------------ | --------------------------------------------------- |
| Presents business information  | Supports analysis and decisions                     |
| Mostly fixed, predefined reports | Interactive dashboards, drill-down, comparisons  |
| Answers **what** happened      | Answers **what** happened and **why**               |
| Example: monthly sales report  | Example: sales trends by region and product         |

> **Simple line:** "Reporting shows the numbers; BI helps you understand them."

---

## Q3. What is a KPI?

**Answer:**

KPI = **Key Performance Indicator** – a measurable value that shows how well the organisation is achieving a specific business goal.

Examples: total revenue, monthly active customers, payment collection %, student enrollment growth.

**Example – payment collection rate:**

```
Collection Rate % = (Collected Amount / Total Due Amount) × 100
                  = (₹8 lakh / ₹10 lakh) × 100 = 80%
```

**Follow-up: KPI vs metric?**
A **metric** is any number you can measure (e.g. page views). A **KPI** is a metric tied directly to an important business goal (e.g. collection rate when the goal is to reduce pending payments). *Every KPI is a metric, but not every metric is a KPI.*

---

## Q4. What is a Reporting Dataset?

**Answer:**

A reporting dataset is a **prepared, clean table or view built specifically for reports**. Instead of every report joining raw operational tables on its own, I build one central dataset that all reports reuse.

**Example – student performance dataset:** student ID, student name, course name, enrollment date, payment amount, payment status, course completion status.

Power BI connects directly to this, so every dashboard uses the same joins and the same logic.

---

## Q5. What is a Semantic Layer?

**Answer:**

A semantic layer is a **business-friendly layer on top of the data model** that defines common entities, relationships and measures in business terms – for example one agreed **Revenue** measure.

Instead of each department writing its own revenue formula, everyone uses the same definition, so numbers match across reports.

**Where it lives:** Power BI shared semantic model (dataset), dbt metrics, Looker's LookML, or warehouse views.

---

## Q6. What is Data Aggregation?

**Answer:** Summarising detailed rows into business-level numbers – for example, total revenue **by month, course or region** instead of listing every payment.

```sql
SELECT DATE_TRUNC('month', payment_date) AS month,
       SUM(amount)                       AS total_revenue
FROM payments
WHERE payment_status = 'SUCCESS'
GROUP BY 1
ORDER BY 1;
```

(`DATE_TRUNC` works in PostgreSQL, Redshift and Snowflake. In MySQL use `DATE_FORMAT(payment_date, '%Y-%m-01')`.)

---

## Q7. Fact Table vs Dimension Table

**Simple line:** a **fact table** stores measurable events (payments, amounts); a **dimension table** stores descriptions used to slice them (student name, city, date).

Full table and examples: [Data_Architecture_Modelling_Interview_QA.md → Fact vs Dimension](Data_Architecture_Modelling_Interview_QA.md#b-fact-table-vs-dimension-table). For BI, use a **star schema**: [Star vs Snowflake](Data_Architecture_Modelling_Interview_QA.md#d-star-schema-vs-snowflake-schema).

---

## Q8. Dashboard vs Report

| Dashboard                           | Report                               |
| ----------------------------------- | ------------------------------------ |
| High-level visual summary           | Detailed information                 |
| Shows the key KPIs on one screen    | Can list detailed records            |
| Used for monitoring                 | Used for detailed analysis           |
| Example: executive sales dashboard  | Example: monthly transaction report  |

---

## Q9. Data Reconciliation in Reporting

General reconciliation is explained in [Data_Management_Interview_QA.md → Data Reconciliation](Data_Management_Interview_QA.md#4-what-is-data-reconciliation).

**Reporting-specific point:** when two reports disagree (Finance ₹50 lakh vs Sales ₹47 lakh), compare transaction counts, success/failed payments, refunds and cancellations, date ranges, duplicates, **currency conversion** and transformation logic.

> **Key line:** "I fix the underlying dataset or business logic – I never manually change the number on the dashboard."

---

## Q10. What is Scheduled Refresh?

**Answer:** The BI dataset updates **automatically at set times** – e.g. the sales dashboard refreshes every morning at 7 AM.

I make sure the **ETL pipeline finishes before the refresh** (e.g. ETL at 5 AM, refresh at 7 AM), and I monitor that the latest data actually arrived. In Power BI, refresh is set up in the **Power BI Service**, and on-premises sources need a **Gateway**.

---

## Q11. What is Row-Level Security (RLS)?

**Answer:** RLS makes sure **each user sees only the rows they're allowed to see**. A regional manager sees only their region; the national manager sees everything – from the **same report**.

**Simple version (static):**

```dax
[Region] = "West"
```

➕ Added – **Dynamic RLS (the way it's done in practice):**
Create a mapping table `UserRegion (Email, Region)`, relate it to the Region dimension, and put this filter on the mapping table:

```dax
UserRegion[Email] = USERPRINCIPALNAME()
```

**Explain it:** `USERPRINCIPALNAME()` returns the logged-in user's email; the mapping table keeps only their regions, and the relationship filters the sales data. New managers are added by adding a row – no report change needed.

---

## Q12. Import vs DirectQuery

| Import                                  | DirectQuery                                    |
| --------------------------------------- | ---------------------------------------------- |
| Data copied into the Power BI model     | Data stays in the source                       |
| Very fast visuals                       | Speed depends on the source database           |
| Needs scheduled refresh                 | Always shows current source data               |
| Dataset size limits apply               | Good for very large or near-real-time data     |

> **Simple line:** "Import = fast but as fresh as the last refresh. DirectQuery = always fresh but only as fast as the source."

---

# 2. Power BI Questions

## Q1. What is Power BI?

Power BI is Microsoft's BI tool to **connect to data, transform it, model it and build interactive dashboards**.

| Component         | What it does                                           |
| ----------------- | ------------------------------------------------------ |
| Power BI Desktop  | Build reports and data models                          |
| Power BI Service  | Publish, share, schedule refresh, manage access        |
| Power Query       | Extract and transform data (M language)                |
| DAX               | Calculations and measures                              |
| Gateway           | Lets the cloud Service reach on-premises data sources  |

---

## Q2. What is DAX?

DAX (**Data Analysis Expressions**) is Power BI's formula language for measures, calculated columns and calculated tables.

```dax
Total Revenue = SUM(Sales[Amount])

Successful Transactions =
CALCULATE(
    COUNTROWS(Sales),
    Sales[Status] = "SUCCESS"
)
```

**Explain `CALCULATE`:** it evaluates an expression **with changed filters** – here, count rows *but only where status is SUCCESS*. It's the most important DAX function.

---

## Q3. ➕ Added – Filter Context vs Row Context

- **Filter context** – the filters active when a measure is calculated (slicers, the row/column of a visual, `CALCULATE` filters). Same `Total Revenue` measure shows different values for each region because the filter context changes.
- **Row context** – "the current row", used in calculated columns and iterators like `SUMX`. `Sales[Revenue] - Sales[Cost]` is calculated for each row separately.

> **Simple line:** "Measures work in filter context; calculated columns work row by row."

---

## Q4. Measure vs Calculated Column

| Measure                                  | Calculated Column                       |
| ---------------------------------------- | --------------------------------------- |
| Calculated when the visual is shown      | Calculated during data refresh          |
| Changes with filters (filter context)    | Fixed value per row (row context)       |
| Not stored – uses no model memory        | Stored in the model – uses memory       |
| For totals, KPIs, ratios                 | For categories, grouping, relationships |

```dax
Total Sales = SUM(Sales[Amount])            -- measure
Profit      = Sales[Revenue] - Sales[Cost]  -- calculated column
```

**Rule of thumb:** prefer measures; use a calculated column only when you need to slice / filter by the value. Even better, create the column upstream in SQL.

---

## Q5. What is Power Query?

Power Query is the **data preparation tool** in Power BI and Excel (uses the **M language**). It can remove duplicates, handle missing values, change data types, **merge** (join) and **append** (union) tables, filter rows and rename columns.

> **Data Engineer view:** light clean-up in Power Query is fine, but heavy transformations belong in the ETL / warehouse so every report reuses them.

---

## Q6. What is a Relationship in Power BI?

A relationship **connects two tables on a common column**, so filters flow from one to the other.

Example: `Customer[customer_id]` (one) → `Sales[customer_id]` (many). Now you can slice sales by customer city, segment, etc.

---

## Q7. Import vs DirectQuery vs Direct Lake

| Mode        | How it works                                                                           |
| ----------- | -------------------------------------------------------------------------------------- |
| Import      | Data loaded into the Power BI model                                                    |
| DirectQuery | Each visual sends a query to the source                                                |
| Direct Lake | Reads Delta/Parquet files in Microsoft Fabric OneLake directly – fast like Import, fresh like DirectQuery |

Direct Lake is only available in **Microsoft Fabric**.

---

## Q8. ➕ Added – What is Incremental Refresh?

**Answer:** Instead of reloading the whole table on every refresh, Power BI **refreshes only the recent period** and keeps older data as it is.

**Example:** A sales table has 5 years of data. With incremental refresh: *keep 5 years, refresh only the last 10 days.* A refresh that took 1 hour now takes a few minutes.

**How:** create `RangeStart` / `RangeEnd` date parameters in Power Query, filter the table on them, and set the policy on the table. Power BI then splits the table into date partitions.

> Same idea as incremental loading in ETL – process only what changed.

---

## Q9. ➕ Added – Month-over-Month Revenue in DAX (time intelligence)

```dax
Revenue = SUM(Sales[Amount])

Revenue Last Month =
CALCULATE([Revenue], DATEADD('Date'[Date], -1, MONTH))

MoM Growth % =
DIVIDE([Revenue] - [Revenue Last Month], [Revenue Last Month])
```

**Explain it:** `DATEADD` shifts the date filter back one month; `DIVIDE` safely handles divide-by-zero. Time intelligence needs a proper **Date table** marked as a date table.

---

## Q10. How do you improve Power BI dashboard performance?

**Answer:** At both the data and the model level:

1. Remove unused columns and rows.
2. Use a **star schema** (not one huge flat table or many-to-many chains).
3. Prefer **measures** over calculated columns.
4. Optimise DAX (avoid heavy row-by-row iterators on large tables).
5. Use correct data types (integers instead of text keys).
6. Keep relationships simple (avoid bidirectional filters unless needed).
7. Use **incremental refresh** for large tables.
8. Push heavy logic into SQL / **pre-aggregated tables** in the warehouse.
9. Reduce the number of visuals per page.
10. Use **Performance Analyzer** to find the slow visual.

---

# 3. Scenario-Based Questions

## Scenario 1: Sales says ₹50 lakh revenue, Finance says ₹45 lakh

The full investigation steps are in [Data_Management_Interview_QA.md → Scenario 5](Data_Management_Interview_QA.md#scenario-5-daily-reports-show-different-revenue-numbers).

**BI-specific points to add:**

- Check **revenue recognition** and **currency conversion** rules as well as status, refunds and date ranges.
- A typical cause: **Sales counts pending payments, Finance counts only settled payments.**
- Fix: agree **one revenue definition** with Finance and the business, build it **once** in the semantic / reporting layer, and point both reports at it.

> **Conclusion line:** "All departments use one approved definition, instead of each report calculating revenue its own way."

---

## Scenario 2: Build one central dashboard from CRM, LMS and payment data

**Answer:**

1. **Agree the KPIs** with management – total students, active students, enrollments, revenue, pending payments, completion %.
2. **Extract** from CRM, LMS and payment systems.
3. **Clean and integrate** with Python / SQL / PySpark (one central student ID).
4. **Model** as a star schema – `fact_payment`, `fact_enrollment`, `dim_student`, `dim_course`, `dim_date`.
5. **Build reporting views** with the agreed KPI logic.
6. **Connect** Power BI / Tableau.
7. **Automate** – scheduled ETL, then scheduled refresh, plus data quality checks.

```
CRM / LMS / Payments → ETL (clean, match students) → Warehouse (star schema) → Reporting views → Power BI
```

---

## Scenario 3: Automate a manual Excel reporting process

The general automation answer is in [Data_Management_Interview_QA.md → Eliminating manual data handling](Data_Management_Interview_QA.md#7-how-would-you-eliminate-manual-data-handling-and-disconnected-data-sources).

**BI-specific points to add:** first **document the Excel formulas** being used today (they become the official KPI logic), then build reporting views and a Power BI dashboard on top, schedule ETL + refresh, and **run old Excel and new dashboard side by side** until the numbers match.

**Result to mention:** less manual work, fewer human errors, consistent reports.

---

## Scenario 4: The dashboard shows wrong revenue – how do you troubleshoot?

**Answer:** Go **layer by layer from source to dashboard**, comparing against a trusted source query, until you find where the number changes.

| Layer          | What to check                                  |
| -------------- | ---------------------------------------------- |
| Source         | Are the original transactions correct?         |
| Ingestion      | Were all records extracted?                    |
| Transformation | Are the business rules correct?                |
| Database       | Any duplicates or missing records?             |
| SQL            | Are joins and aggregations correct? (a bad join can double the amounts) |
| BI model       | Are relationships and measures correct?        |
| Dashboard      | Are filters, slicers and date ranges correct?  |

---

## Scenario 5: Consolidate 20 department reports into one standard system

**Answer:**

1. **Review all 20 reports** – find common metrics, duplicate calculations and conflicting definitions.
2. Identify the **common data sources**.
3. **Standardise KPI definitions** and get department owners to approve them.
4. Build **one central data model** (star schema).
5. Create **reusable reporting datasets** / one shared semantic model.
6. Build **common dashboards**, with **RLS** so each department sees its own data.
7. **Validate old vs new** reports side by side, then retire the old ones.

---

## Scenario 6: The dashboard must update every 15 minutes

**Answer:** First confirm the real freshness need and data volume. Then:

- **CDC or event streaming** to capture source changes continuously.
- Land changes in **S3 or a streaming platform** (Kafka / Kinesis).
- **Incremental** transformations with PySpark or SQL every few minutes.
- Load into the **warehouse** with MERGE.
- Power BI in **DirectQuery** (or frequent refresh) so visuals show the latest data.
- **Monitor data freshness** – alert if data is older than 15 minutes.

The **whole chain** (ingest + transform + load + query) must fit inside 15 minutes.

---

## Scenario 7: Departments define "Active Students" differently – how do you standardise?

**Answer:** First **agree the definition with stakeholders**, e.g. an active student:

- has a valid enrollment,
- has not completed or cancelled the course,
- is active during the reporting period.

Then implement it **once, centrally** in the reporting layer:

```sql
SELECT COUNT(DISTINCT student_id) AS active_students
FROM enrollments
WHERE enrollment_status = 'ACTIVE';
```

Document it in the data dictionary so everyone knows exactly what "active" means.

---

## Scenario 8: Compare this month's revenue with last month's

**Answer:** Build a **monthly revenue dataset**, then calculate current month, previous month, the difference, and the growth %:

```
Growth % = (Current Revenue − Previous Revenue) / Previous Revenue × 100
```

SQL version: [SQL Q4](#q4-monthly-revenue-growth-) below. Power BI version: [DAX MoM measure](#q9--added--month-over-month-revenue-in-dax-time-intelligence). Expose them as **reusable measures** so every report uses the same calculation.

---

## Scenario 9: Two dashboards show different customer counts – why?

**Possible reasons:**

1. Different source tables.
2. Different rules for identifying a customer.
3. Duplicate customer records.
4. Different date filters.
5. Inactive customers included in one, excluded in the other.
6. Different joins (an INNER JOIN drops customers with no orders).
7. Different refresh times.

**Fix:** one **common customer definition**, one central **customer dimension**, and both dashboards built on the same reporting dataset.

---

## Scenario 10: How do you make sure management sees only verified data?

**Answer:** Add a **data quality gate before publishing**. Check:

- Record counts.
- NULLs in critical fields.
- Duplicate business keys.
- Referential integrity.
- Financial totals vs source.
- Data freshness.
- Source-to-target reconciliation.

Only when every critical check passes is the batch marked **"ready"** and the dashboard refreshed. If a check fails, the old (verified) data stays and the team is alerted.

---

# 4. Practical SQL Questions

Sample table:

```
sales (sale_id, customer_id, product_id, sale_date, amount, region, status)
```

## Q1. Total monthly revenue

```sql
SELECT DATE_TRUNC('month', sale_date) AS month,
       SUM(amount)                    AS total_revenue
FROM sales
WHERE status = 'SUCCESS'
GROUP BY 1
ORDER BY 1;
```

## Q2. Top 5 customers by revenue

```sql
SELECT customer_id,
       SUM(amount) AS total_revenue
FROM sales
WHERE status = 'SUCCESS'
GROUP BY customer_id
ORDER BY total_revenue DESC
LIMIT 5;
```

## Q3. Region-wise revenue

```sql
SELECT region,
       SUM(amount) AS total_revenue
FROM sales
WHERE status = 'SUCCESS'
GROUP BY region
ORDER BY total_revenue DESC;
```

## Q4. Monthly revenue growth %

```sql
WITH monthly_revenue AS (
    SELECT DATE_TRUNC('month', sale_date) AS month,
           SUM(amount)                    AS revenue
    FROM sales
    WHERE status = 'SUCCESS'
    GROUP BY 1
),
revenue_comparison AS (
    SELECT month,
           revenue,
           LAG(revenue) OVER (ORDER BY month) AS previous_revenue
    FROM monthly_revenue
)
SELECT month,
       revenue,
       previous_revenue,
       ROUND(100.0 * (revenue - previous_revenue)
             / NULLIF(previous_revenue, 0), 2) AS growth_percentage
FROM revenue_comparison;
```

**Explain it:** first total revenue per month; `LAG` brings the previous month's revenue onto the same row; then apply the growth formula. `NULLIF(..., 0)` avoids divide-by-zero in the first month.

## Q5. Successful vs failed transactions

```sql
SELECT status,
       COUNT(*)    AS total_transactions,
       SUM(amount) AS total_amount
FROM sales
GROUP BY status;
```

## Q6. Average order value

```sql
SELECT SUM(amount) / NULLIF(COUNT(DISTINCT sale_id), 0) AS average_order_value
FROM sales
WHERE status = 'SUCCESS';
```

> If one order has several sales rows, group by the order ID first and then average.

## Q7. ➕ Added – Running total (cumulative revenue)

```sql
SELECT sale_date,
       SUM(amount) AS daily_revenue,
       SUM(SUM(amount)) OVER (ORDER BY sale_date) AS running_total
FROM sales
WHERE status = 'SUCCESS'
GROUP BY sale_date
ORDER BY sale_date;
```

**Explain it:** the inner `SUM` is the daily total; the window `SUM(...) OVER (ORDER BY sale_date)` keeps adding each day to the previous ones – "revenue so far this year" type KPIs.

## Q8. ➕ Added – Top product in each region

```sql
WITH product_revenue AS (
    SELECT region,
           product_id,
           SUM(amount) AS revenue,
           RANK() OVER (PARTITION BY region ORDER BY SUM(amount) DESC) AS rnk
    FROM sales
    WHERE status = 'SUCCESS'
    GROUP BY region, product_id
)
SELECT region, product_id, revenue
FROM product_revenue
WHERE rnk = 1;
```

**Explain it:** `PARTITION BY region` ranks products separately inside each region; `rnk = 1` keeps the best seller per region. (`RANK` keeps ties; `ROW_NUMBER` would pick only one.)

---

# 5. Data Engineer vs BI Developer

| Data Engineer                   | BI Developer                        |
| ------------------------------- | ----------------------------------- |
| Builds data pipelines           | Builds reports and dashboards       |
| Integrates source systems       | Connects to reporting datasets      |
| Creates warehouse models        | Creates BI semantic models          |
| Does ETL/ELT                    | Does BI-level transformations       |
| Ensures data quality            | Validates report calculations       |
| Optimises data processing       | Optimises dashboard performance     |

**Interview answer:**

"As a Data Engineer, my main job is to make sure **clean, validated, well-structured data** is available for reporting. I also work with Power BI to understand requirements, validate metrics and support dashboards – but my focus is reliable pipelines and analytical datasets. The BI developer *presents* the information; I make sure the information behind it is **accurate, consistent and reliable**."

---

# 6. Explaining Your Own Project

**Interviewer: "Have you worked on reporting or BI-related projects?"**

"Yes. I've worked on data engineering projects where we integrated data from multiple sources for analytical reporting.

For example, in the **Tata Power** project we ingested PDF and SharePoint data into **Amazon S3** and built processing workflows to prepare data for **Power BI dashboards**.

My responsibilities were:

1. Extracting data from different sources.
2. Processing and cleaning it with Python.
3. Loading it into central storage.
4. Preparing structured datasets for reporting.
5. Supporting Power BI requirements and measures.
6. Validating data so the reports were accurate.

The goal was to reduce manual data handling and give the business reliable information for reporting."

> Say only what you personally did, and be ready for "how exactly?" on each point.

---

# 7. Quick Revision – Cheat Sheet

| Question                              | One-line answer                                                       |
| ------------------------------------- | --------------------------------------------------------------------- |
| What is BI?                           | Turning business data into dashboards and insights for decisions      |
| What is a KPI?                        | A metric tied to an important business goal                           |
| How do you calculate revenue?         | One agreed definition (status, refunds, dates) built once, reused everywhere |
| What is a semantic layer?             | Business-friendly layer with shared, standard measures                |
| What is a reporting dataset?          | A clean, prepared table/view built for reports                        |
| What is a star schema?                | Fact table in the middle, dimension tables around it                  |
| What is DAX?                          | Power BI formula language for measures and columns                    |
| What does CALCULATE do?               | Evaluates an expression with modified filters                         |
| What is Power Query?                  | Power BI's data preparation tool (M language)                         |
| What is RLS?                          | Each user sees only the rows they're allowed to                       |
| What is scheduled refresh?            | Automatic dataset updates at set times                                |
| What is incremental refresh?          | Refresh only the recent period, keep older data as is                 |
| Import vs DirectQuery?                | Fast copy vs always-fresh live query                                  |
| How do you reconcile reports?         | Compare counts, totals and definitions layer by layer                 |
| How do you automate Excel reports?    | ETL + reporting views + Power BI + scheduled refresh                  |
| How do you optimise dashboards?       | Star schema, measures, fewer columns, pre-aggregation, Performance Analyzer |
| How do you handle inconsistent KPIs?  | Agree one definition, build it centrally, document it                 |

---

# 8. Mock Test (Self-Check)

Answer first, then open the answer.

**Q1. Sales shows ₹50 lakh revenue, Finance shows ₹45 lakh. What should you do first?**
a) Manually change the finance report  b) Investigate source data, date ranges and revenue definitions  c) Delete duplicate dashboards  d) Take the average

<details><summary>Answer</summary>

**b) Investigate source data, date ranges and revenue definitions.**

</details>

**Q2. Where should common KPI definitions be maintained?**
a) In every Excel file  b) In users' personal reports  c) In a governed central semantic / reporting layer  d) In emails

<details><summary>Answer</summary>

**c) In a governed central semantic / reporting layer.**

</details>

**Q3. Which schema is commonly preferred for BI reporting?**
a) Star schema  b) Unstructured schema  c) Only normalised OLTP tables  d) Flat files only

<details><summary>Answer</summary>

**a) Star schema** – simple for users, fewer joins, fast in Power BI.

</details>

**Q4. Which DAX function changes the filter context while calculating a measure?**
a) SUM  b) CALCULATE  c) CONCATENATE  d) FORMAT

<details><summary>Answer</summary>

**b) CALCULATE.**

</details>

**Q5. A Power BI dashboard shows outdated data. What should you check?**
a) Chart colours  b) Refresh history, ETL status and data freshness  c) Dashboard title  d) Delete the data model

<details><summary>Answer</summary>

**b) Refresh history, ETL status and data freshness** – did the ETL finish before the refresh, did the refresh succeed, is the gateway working?

</details>
