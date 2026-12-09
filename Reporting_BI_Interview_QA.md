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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, Business Intelligence means collecting, integrating, analysing and presenting business data so that people can make better decisions.

In real-world scenarios, management wants to track things like monthly revenue, customer growth and sales performance, and they usually do this through dashboards in tools like Power BI, Tableau or Looker Studio.

As a Data Engineer, my role is to make sure these BI tools get reliable data. I build ETL pipelines to integrate data from different sources, create analytical models like fact and dimension tables, and run data quality checks.

Finally, because every report reads from the same clean and consistent data, management can trust the numbers and take decisions with confidence.

</details>

---

## Q2. Reporting vs Business Intelligence

| Reporting                      | Business Intelligence                               |
| ------------------------------ | --------------------------------------------------- |
| Presents business information  | Supports analysis and decisions                     |
| Mostly fixed, predefined reports | Interactive dashboards, drill-down, comparisons  |
| Answers **what** happened      | Answers **what** happened and **why**               |
| Example: monthly sales report  | Example: sales trends by region and product         |

> **Simple line:** "Reporting shows the numbers; BI helps you understand them."

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the key difference is that reporting shows the numbers, while Business Intelligence helps you understand them.

Reporting is mostly fixed, predefined reports, like a monthly sales report, and it answers what happened. BI is more interactive, with dashboards, drill-down and comparisons, so it answers both what happened and why, for example sales trends by region and product.

I would use reporting when the business needs a regular, standard view of the same numbers every period. I would use BI when users want to explore the data themselves and find the reason behind a change.

As a Data Engineer, both are built on the same clean datasets, so whichever one the business uses, the numbers stay consistent.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a KPI, or Key Performance Indicator, is a measurable value that shows how well the organisation is achieving a specific business goal.

For example, if the goal is to reduce pending payments, the collection rate is a good KPI. It is the collected amount divided by the total due amount, so if we collected ₹8 lakh out of ₹10 lakh due, the collection rate is 80%.

It is also important to separate a KPI from a metric. A metric is any number we can measure, like page views, but a KPI is a metric tied directly to an important business goal. So every KPI is a metric, but not every metric is a KPI.

As a Data Engineer, I make sure each KPI has one agreed definition and is calculated the same way in every report.

</details>

---

## Q4. What is a Reporting Dataset?

**Answer:**

A reporting dataset is a **prepared, clean table or view built specifically for reports**. Instead of every report joining raw operational tables on its own, I build one central dataset that all reports reuse.

**Example – student performance dataset:** student ID, student name, course name, enrollment date, payment amount, payment status, course completion status.

Power BI connects directly to this, so every dashboard uses the same joins and the same logic.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a reporting dataset is a prepared, clean table or view that is built specifically for reports.

Without it, every report joins the raw operational tables in its own way, and that is where different logic and different numbers start to appear.

So as a Data Engineer, I build one central dataset that all reports reuse. For example, a student performance dataset would have the student ID, student name, course name, enrollment date, payment amount, payment status and course completion status, already cleaned and joined.

Power BI then connects directly to this dataset. The benefit is that every dashboard uses the same joins and the same business logic, so the numbers match everywhere.

</details>

---

## Q5. What is a Semantic Layer?

**Answer:**

A semantic layer is a **business-friendly layer on top of the data model** that defines common entities, relationships and measures in business terms – for example one agreed **Revenue** measure.

Instead of each department writing its own revenue formula, everyone uses the same definition, so numbers match across reports.

**Where it lives:** Power BI shared semantic model (dataset), dbt metrics, Looker's LookML, or warehouse views.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a semantic layer is a business-friendly layer on top of the data model, where we define common entities, relationships and measures in business terms.

The problem it solves is that different departments often write their own formula for the same thing, like revenue, and then their reports don't match.

With a semantic layer, we define one agreed Revenue measure, and everyone uses that same definition. In practice, this can live in a Power BI shared semantic model, in dbt metrics, in Looker's LookML, or simply as views in the warehouse.

The benefit is that numbers match across all reports, because nobody is calculating revenue their own way any more.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, data aggregation means summarising detailed rows into business-level numbers.

For example, management doesn't want to see every single payment. They want total revenue by month, by course or by region, so we need to roll the detail up to that level.

In SQL, I would do this with `SUM` and `GROUP BY`. For monthly revenue, I would filter only successful payments, convert the payment date to its month using `DATE_TRUNC`, and then sum the amount for each month. In MySQL, I would use `DATE_FORMAT` instead.

The benefit is that reports become easier to read, and if I pre-aggregate in the warehouse, the dashboard has much less data to process.

</details>

---

## Q7. Fact Table vs Dimension Table

**Simple line:** a **fact table** stores measurable events (payments, amounts); a **dimension table** stores descriptions used to slice them (student name, city, date).

Full table and examples: [Data_Architecture_Modelling_Interview_QA.md → Fact vs Dimension](Data_Architecture_Modelling_Interview_QA.md#b-fact-table-vs-dimension-table). For BI, use a **star schema**: [Star vs Snowflake](Data_Architecture_Modelling_Interview_QA.md#d-star-schema-vs-snowflake-schema).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the key difference is that a fact table stores measurable events, while a dimension table stores the descriptions we use to slice those events.

For example, a payments fact table stores each payment and its amount, and the dimension tables store details like the student name, city and date.

When I build a model for BI, I use a star schema, with the fact table in the middle and the dimension tables around it. This keeps the joins simple and works very well in Power BI.

So facts answer "how much" and dimensions answer "by what", and together they let users analyse revenue by student, city or month easily.

</details>

---

## Q8. Dashboard vs Report

| Dashboard                           | Report                               |
| ----------------------------------- | ------------------------------------ |
| High-level visual summary           | Detailed information                 |
| Shows the key KPIs on one screen    | Can list detailed records            |
| Used for monitoring                 | Used for detailed analysis           |
| Example: executive sales dashboard  | Example: monthly transaction report  |

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the key difference is that a dashboard is a high-level visual summary, while a report gives detailed information.

A dashboard shows the key KPIs on one screen and is used for monitoring, for example an executive sales dashboard. A report can list detailed records and is used for deeper analysis, for example a monthly transaction report.

I would use a dashboard when a manager needs a quick view of how the business is doing, and a report when someone needs to dig into the individual transactions behind a number.

In both cases, my job as a Data Engineer is the same: make sure they read from the same trusted dataset, so the summary and the detail always agree.

</details>

---

## Q9. Data Reconciliation in Reporting

General reconciliation is explained in [Data_Management_Interview_QA.md → Data Reconciliation](Data_Management_Interview_QA.md#4-what-is-data-reconciliation).

**Reporting-specific point:** when two reports disagree (Finance ₹50 lakh vs Sales ₹47 lakh), compare transaction counts, success/failed payments, refunds and cancellations, date ranges, duplicates, **currency conversion** and transformation logic.

> **Key line:** "I fix the underlying dataset or business logic – I never manually change the number on the dashboard."

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, data reconciliation in reporting means finding out why two reports show different numbers for the same thing, and fixing the root cause.

For example, Finance shows ₹50 lakh and Sales shows ₹47 lakh. Both cannot be right, so I need to compare them properly.

First I would compare the transaction counts, then the successful and failed payments, refunds and cancellations, the date ranges, duplicates, currency conversion and the transformation logic in each report. Usually the gap comes from one of these rules being applied differently.

Most importantly, I fix the underlying dataset or the business logic. I never manually change the number on the dashboard. That way the fix is permanent and both reports stay in agreement going forward.

</details>

---

## Q10. What is Scheduled Refresh?

**Answer:** The BI dataset updates **automatically at set times** – e.g. the sales dashboard refreshes every morning at 7 AM.

I make sure the **ETL pipeline finishes before the refresh** (e.g. ETL at 5 AM, refresh at 7 AM), and I monitor that the latest data actually arrived. In Power BI, refresh is set up in the **Power BI Service**, and on-premises sources need a **Gateway**.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, scheduled refresh means the BI dataset updates automatically at set times, for example the sales dashboard refreshing every morning at 7 AM.

The common problem is timing. If the refresh runs before the ETL pipeline has finished, the dashboard shows old or incomplete data.

So as a Data Engineer, I make sure the ETL finishes before the refresh, for example ETL at 5 AM and refresh at 7 AM, and I monitor that the latest data has actually arrived. In Power BI, the refresh is set up in the Power BI Service, and for on-premises sources we also need a Gateway.

The benefit is that users always open the dashboard to fresh data, without anyone refreshing it manually.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, Row-Level Security makes sure each user sees only the rows they are allowed to see, from the same report.

For example, a regional manager should see only their own region, while the national manager sees everything. Without RLS, we would need a separate report for each region, which is hard to maintain.

The simple way is a static rule, like region equals West. But in practice I would use dynamic RLS. I create a mapping table of user email and region, relate it to the Region dimension, and filter it with `USERPRINCIPALNAME()`, which returns the logged-in user's email. The relationship then filters the sales data automatically.

The benefit is that when a new manager joins, we just add a row to the mapping table, with no change to the report.

</details>

---

## Q12. Import vs DirectQuery

| Import                                  | DirectQuery                                    |
| --------------------------------------- | ---------------------------------------------- |
| Data copied into the Power BI model     | Data stays in the source                       |
| Very fast visuals                       | Speed depends on the source database           |
| Needs scheduled refresh                 | Always shows current source data               |
| Dataset size limits apply               | Good for very large or near-real-time data     |

> **Simple line:** "Import = fast but as fresh as the last refresh. DirectQuery = always fresh but only as fast as the source."

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the key difference is that Import copies the data into the Power BI model, while DirectQuery leaves the data in the source and queries it live.

So Import is very fast, but the data is only as fresh as the last refresh, and dataset size limits apply. DirectQuery always shows current source data, but it is only as fast as the source database.

I would use Import for most dashboards, where a scheduled refresh is fresh enough and speed matters. I would use DirectQuery when the data is very large or the business needs near-real-time numbers.

As a Data Engineer, if we choose DirectQuery, I make sure the source tables are well modelled and optimised, because every visual sends a query to them.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, Power BI is Microsoft's BI tool that lets us connect to data, transform it, model it and build interactive dashboards.

It has a few main parts. Power BI Desktop is where we build reports and data models. Power Query extracts and transforms data using the M language. DAX is the formula language for calculations and measures. Power BI Service is where we publish, share, schedule refresh and manage access. And the Gateway lets the cloud Service reach on-premises data sources.

As a Data Engineer, I mainly work on the data side, giving Power BI clean datasets, and I support the model, the measures and the refresh setup.

The benefit is that the business gets interactive dashboards built on reliable data.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, DAX, or Data Analysis Expressions, is Power BI's formula language for creating measures, calculated columns and calculated tables.

A simple example is a Total Revenue measure, which is just a `SUM` of the sales amount.

The most important DAX function is `CALCULATE`. It evaluates an expression with changed filters. For example, to count successful transactions, I would use `CALCULATE` with `COUNTROWS` of the sales table, but only where the status is SUCCESS.

The benefit of writing KPIs as DAX measures is that they respond to slicers and filters automatically, and the same measure can be reused across every visual and report.

</details>

---

## Q3. ➕ Added – Filter Context vs Row Context

- **Filter context** – the filters active when a measure is calculated (slicers, the row/column of a visual, `CALCULATE` filters). Same `Total Revenue` measure shows different values for each region because the filter context changes.
- **Row context** – "the current row", used in calculated columns and iterators like `SUMX`. `Sales[Revenue] - Sales[Cost]` is calculated for each row separately.

> **Simple line:** "Measures work in filter context; calculated columns work row by row."

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the key difference is that filter context is the set of filters active when a measure is calculated, while row context means "the current row".

Filter context comes from slicers, the row or column of a visual, and filters inside `CALCULATE`. That is why the same Total Revenue measure shows a different value for each region, because the filter context changes.

Row context is used in calculated columns and in iterators like `SUMX`. For example, revenue minus cost is calculated for each row separately.

So the simple way to remember it is that measures work in filter context, and calculated columns work row by row. Understanding this is what helps me debug DAX when a number looks wrong.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the key difference is that a measure is calculated when the visual is shown and changes with filters, while a calculated column is calculated during refresh and stores a fixed value per row.

Because a measure is not stored, it uses no model memory, and it is ideal for totals, KPIs and ratios, like Total Sales. A calculated column is stored in the model, so it uses memory, but it is useful for categories, grouping and relationships, like a Profit value per row.

My rule of thumb is to prefer measures, and use a calculated column only when I need to slice or filter by that value. Even better, as a Data Engineer, I would create that column upstream in SQL.

This keeps the model smaller and the dashboard faster.

</details>

---

## Q5. What is Power Query?

Power Query is the **data preparation tool** in Power BI and Excel (uses the **M language**). It can remove duplicates, handle missing values, change data types, **merge** (join) and **append** (union) tables, filter rows and rename columns.

> **Data Engineer view:** light clean-up in Power Query is fine, but heavy transformations belong in the ETL / warehouse so every report reuses them.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, Power Query is the data preparation tool in Power BI and Excel, and it uses the M language.

It can remove duplicates, handle missing values, change data types, merge tables, which is like a join, append tables, which is like a union, filter rows and rename columns.

As a Data Engineer, my view is that light clean-up in Power Query is fine, but heavy transformations belong in the ETL pipeline or the warehouse. If the logic sits inside one Power BI file, other reports cannot reuse it.

So I keep the business logic central, and the benefit is that every report reuses the same transformations and gets the same numbers.

</details>

---

## Q6. What is a Relationship in Power BI?

A relationship **connects two tables on a common column**, so filters flow from one to the other.

Example: `Customer[customer_id]` (one) → `Sales[customer_id]` (many). Now you can slice sales by customer city, segment, etc.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a relationship in Power BI connects two tables on a common column, so that filters flow from one table to the other.

For example, the Customer table has one row per customer ID, and the Sales table has many rows for each customer ID. So it is a one-to-many relationship from Customer to Sales.

Once that relationship is in place, I can slice sales by customer city, segment or any other customer attribute, without writing joins in every report.

As a Data Engineer, I make sure the keys are clean and unique on the "one" side, and I keep relationships simple, avoiding bidirectional filters unless they are really needed, because that keeps the model correct and fast.

</details>

---

## Q7. Import vs DirectQuery vs Direct Lake

| Mode        | How it works                                                                           |
| ----------- | -------------------------------------------------------------------------------------- |
| Import      | Data loaded into the Power BI model                                                    |
| DirectQuery | Each visual sends a query to the source                                                |
| Direct Lake | Reads Delta/Parquet files in Microsoft Fabric OneLake directly – fast like Import, fresh like DirectQuery |

Direct Lake is only available in **Microsoft Fabric**.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the three modes differ in where the data is read from. Import loads the data into the Power BI model, DirectQuery sends a query to the source for each visual, and Direct Lake reads Delta or Parquet files in Microsoft Fabric OneLake directly.

Import is fast but only as fresh as the last refresh. DirectQuery is always fresh but only as fast as the source.

Direct Lake gives the best of both, because it is fast like Import and fresh like DirectQuery, but it is only available in Microsoft Fabric.

So I would use Import for most standard dashboards, DirectQuery for very large or near-real-time data, and Direct Lake when the organisation's data already sits in Fabric OneLake.

</details>

---

## Q8. ➕ Added – What is Incremental Refresh?

**Answer:** Instead of reloading the whole table on every refresh, Power BI **refreshes only the recent period** and keeps older data as it is.

**Example:** A sales table has 5 years of data. With incremental refresh: *keep 5 years, refresh only the last 10 days.* A refresh that took 1 hour now takes a few minutes.

**How:** create `RangeStart` / `RangeEnd` date parameters in Power Query, filter the table on them, and set the policy on the table. Power BI then splits the table into date partitions.

> Same idea as incremental loading in ETL – process only what changed.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, incremental refresh means Power BI refreshes only the recent period of data and keeps the older data as it is, instead of reloading the whole table every time.

For example, if a sales table has 5 years of data, I can set it to keep 5 years but refresh only the last 10 days. A refresh that took an hour can then finish in a few minutes.

To set it up, I create `RangeStart` and `RangeEnd` date parameters in Power Query, filter the table on them, and then define the refresh policy on the table. Power BI then splits the table into date partitions.

It is the same idea as incremental loading in ETL, which is to process only what has changed, and the benefit is much faster refreshes.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, month-over-month revenue compares this month's revenue with last month's, and in DAX we do it with time intelligence functions.

First, I create a base Revenue measure, which is a `SUM` of the sales amount. Then I create Revenue Last Month using `CALCULATE` with `DATEADD`, which shifts the date filter back by one month. Finally, the growth percentage is the difference divided by last month's revenue, using `DIVIDE`, which safely handles divide-by-zero.

One important point is that time intelligence needs a proper Date table that is marked as a date table in the model.

The benefit is that these are reusable measures, so every report shows the same growth calculation for whichever month the user selects.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, improving Power BI performance needs work at both the data level and the model level.

First, I would use Performance Analyzer to find which visual is actually slow, instead of guessing.

Then on the data side, I remove unused columns and rows, use correct data types like integers instead of text keys, push heavy logic into SQL or pre-aggregated tables in the warehouse, and use incremental refresh for large tables.

On the model side, I use a star schema instead of one huge flat table, prefer measures over calculated columns, avoid heavy row-by-row DAX iterators on large tables, keep relationships simple, and reduce the number of visuals per page.

The result is a dashboard that loads quickly and refreshes reliably.

</details>

---

# 3. Scenario-Based Questions

## Scenario 1: Sales says ₹50 lakh revenue, Finance says ₹45 lakh

The full investigation steps are in [Data_Management_Interview_QA.md → Scenario 5](Data_Management_Interview_QA.md#scenario-5-daily-reports-show-different-revenue-numbers).

**BI-specific points to add:**

- Check **revenue recognition** and **currency conversion** rules as well as status, refunds and date ranges.
- A typical cause: **Sales counts pending payments, Finance counts only settled payments.**
- Fix: agree **one revenue definition** with Finance and the business, build it **once** in the semantic / reporting layer, and point both reports at it.

> **Conclusion line:** "All departments use one approved definition, instead of each report calculating revenue its own way."

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, when Sales says ₹50 lakh and Finance says ₹45 lakh, the problem is usually not the raw data but different revenue definitions.

First, I would compare both calculations: payment status, refunds, date ranges, revenue recognition and currency conversion rules. A very common cause is that Sales counts pending payments, while Finance counts only settled payments.

Then I would sit with Finance and the business and agree one revenue definition. I would build that definition once in the semantic or reporting layer, and point both reports at it.

Finally, to prevent it happening again, I would document the definition in the data dictionary. That way all departments use one approved definition, instead of each report calculating revenue its own way.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, building one central dashboard is mainly about integrating the sources properly before anything reaches Power BI.

First, I would agree the KPIs with management, such as total students, active students, enrollments, revenue, pending payments and completion percentage. Then I would extract the data from the CRM, LMS and payment systems.

Next, I would clean and integrate it using Python, SQL or PySpark, with one central student ID so the same student matches across all three systems. Then I would model it as a star schema, with fact tables for payments and enrollments and dimensions for student, course and date, and build reporting views with the agreed KPI logic.

Finally, I would connect Power BI or Tableau, and automate the flow with scheduled ETL, scheduled refresh and data quality checks, so management gets one trusted dashboard with no manual work.

</details>

---

## Scenario 3: Automate a manual Excel reporting process

The general automation answer is in [Data_Management_Interview_QA.md → Eliminating manual data handling](Data_Management_Interview_QA.md#7-how-would-you-eliminate-manual-data-handling-and-disconnected-data-sources).

**BI-specific points to add:** first **document the Excel formulas** being used today (they become the official KPI logic), then build reporting views and a Power BI dashboard on top, schedule ETL + refresh, and **run old Excel and new dashboard side by side** until the numbers match.

**Result to mention:** less manual work, fewer human errors, consistent reports.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, automating a manual Excel report is about turning the logic hidden in spreadsheets into a reliable, scheduled pipeline.

First, I would document the Excel formulas being used today, because they become the official KPI logic. Then I would build reporting views in the warehouse with that logic, and a Power BI dashboard on top.

Next, I would schedule the ETL and the dashboard refresh, so nobody has to copy and paste data any more.

Finally, before switching off the old process, I would run the old Excel report and the new dashboard side by side until the numbers match, so the business trusts the new version.

The result is less manual work, fewer human errors and consistent reports every time.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the best way to troubleshoot wrong revenue is to go layer by layer from source to dashboard, comparing against a trusted source query, until I find where the number changes.

First, I would check the source to confirm the original transactions are correct, then ingestion to see if all records were extracted. Then I would check the transformation rules, and look in the database for duplicates or missing records.

Next, I would check the SQL, because a bad join can easily double the amounts, and then the BI model, to make sure relationships and measures are correct. Finally, I would check the dashboard filters, slicers and date ranges.

Once I find the layer, I fix the root cause there. To prevent it happening again, I would add automated checks that compare totals against the source after every load.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, consolidating 20 department reports is mainly a standardisation exercise, not just a technical one.

First, I would review all 20 reports to find the common metrics, duplicate calculations and conflicting definitions, and identify the common data sources behind them. Then I would standardise the KPI definitions and get the department owners to approve them.

Next, I would build one central data model as a star schema, and create reusable reporting datasets, or one shared semantic model, on top of it. Then I would build common dashboards, with Row-Level Security so each department sees only its own data.

Finally, I would validate the old and new reports side by side, and only then retire the old ones. The benefit is one consistent system that every department agrees on.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a 15-minute dashboard needs a near-real-time pipeline, and the whole chain of ingest, transform, load and query must fit inside those 15 minutes.

First, I would confirm the real freshness need and the data volume with the business.

Then I would use CDC or event streaming to capture source changes continuously, and land them in S3 or a streaming platform like Kafka or Kinesis. Next, I would run incremental transformations with PySpark or SQL every few minutes, and load them into the warehouse using MERGE. On the Power BI side, I would use DirectQuery or a frequent refresh so the visuals show the latest data.

Finally, I would monitor data freshness and raise an alert if the data is ever older than 15 minutes, so a delay is caught before management notices it.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, when departments define "Active Students" differently, the fix is to agree one definition and implement it once, centrally.

First, I would get the stakeholders together and agree the definition. For example, an active student has a valid enrollment, has not completed or cancelled the course, and is active during the reporting period.

Then I would implement it once in the reporting layer, for example a query that counts distinct student IDs where the enrollment status is ACTIVE, and point every report at it.

Finally, to stop the confusion coming back, I would document it in the data dictionary, so everyone knows exactly what "active" means. The benefit is that every department reports the same number of active students.

</details>

---

## Scenario 8: Compare this month's revenue with last month's

**Answer:** Build a **monthly revenue dataset**, then calculate current month, previous month, the difference, and the growth %:

```
Growth % = (Current Revenue − Previous Revenue) / Previous Revenue × 100
```

SQL version: [SQL Q4](#q4-monthly-revenue-growth-) below. Power BI version: [DAX MoM measure](#q9--added--month-over-month-revenue-in-dax-time-intelligence). Expose them as **reusable measures** so every report uses the same calculation.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, comparing this month's revenue with last month's is a growth calculation, and the key is to build it once and reuse it.

First, I would build a monthly revenue dataset. Then for each month I would calculate the current revenue, the previous month's revenue, the difference, and the growth percentage, which is current minus previous, divided by previous, times 100.

In SQL, I would use the `LAG` window function to bring last month's revenue onto the same row. In Power BI, I would use a DAX measure with `DATEADD` and `DIVIDE`.

Finally, I would expose these as reusable measures, so every report uses the same calculation and the growth figure is consistent everywhere.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, when two dashboards show different customer counts, it almost always means they are not using the same data or the same rules.

First, I would check whether they read from different source tables or use different rules for identifying a customer. Then I would look for duplicate customer records, different date filters, and whether inactive customers are included in one but excluded in the other.

I would also check the joins, because an INNER JOIN with orders drops customers who have no orders, and the refresh times, because one dashboard may simply be older.

Finally, to fix it permanently, I would agree one common customer definition, build one central customer dimension, and build both dashboards on the same reporting dataset, so they cannot drift apart again.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, making sure management sees only verified data means adding a data quality gate before anything is published.

First, after each load, I would run automated checks: record counts, NULLs in critical fields, duplicate business keys, referential integrity, financial totals against the source, data freshness, and source-to-target reconciliation.

Then, only when every critical check passes, I would mark the batch as "ready" and refresh the dashboard.

If any check fails, the old verified data stays on the dashboard and the team is alerted to investigate.

The benefit is that management never sees wrong or half-loaded numbers, so they can trust whatever is on the dashboard.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

To get total monthly revenue, I start from the sales table and keep only the rows where status is SUCCESS, because failed transactions are not revenue.

Then I convert each sale date to its month using `DATE_TRUNC`, and use `SUM` of the amount with `GROUP BY` on that month.

Finally, I order by month so the result reads like a timeline. In MySQL, I would use `DATE_FORMAT` instead of `DATE_TRUNC`.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

For the top 5 customers, I first filter only successful sales, then group by customer ID and sum the amount to get each customer's total revenue.

Then I sort by that total revenue in descending order, so the biggest customers come first, and use `LIMIT 5` to keep only the top five.

If ties matter, I would mention that a `RANK` window function can be used instead, the same way as in the top-product-per-region query.

</details>

## Q3. Region-wise revenue

```sql
SELECT region,
       SUM(amount) AS total_revenue
FROM sales
WHERE status = 'SUCCESS'
GROUP BY region
ORDER BY total_revenue DESC;
```

<details>
<summary>🎤 How to answer in the interview</summary>

For region-wise revenue, I filter only successful sales, then group by region and sum the amount.

This gives one row per region with its total revenue, and I sort it in descending order so the strongest region is at the top.

It is a simple aggregation, but I always remember the status filter, because including failed transactions would overstate the revenue.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

For monthly growth, I break the problem into steps using CTEs. First, I calculate the total successful revenue per month.

Then I use the `LAG` window function, ordered by month, to bring the previous month's revenue onto the same row as the current month.

Finally, I apply the growth formula, current minus previous, divided by previous, times 100, and round it. I wrap the denominator in `NULLIF` with zero, so the first month returns NULL instead of a divide-by-zero error.

</details>

## Q5. Successful vs failed transactions

```sql
SELECT status,
       COUNT(*)    AS total_transactions,
       SUM(amount) AS total_amount
FROM sales
GROUP BY status;
```

<details>
<summary>🎤 How to answer in the interview</summary>

To compare successful and failed transactions, I don't filter on status at all, because I want every status in the result.

Instead, I group by status, and for each group I use `COUNT(*)` to get the number of transactions and `SUM` of the amount to get the total value.

This quickly shows how many payments are failing and how much money is involved, which is useful for tracking payment failures.

</details>

## Q6. Average order value

```sql
SELECT SUM(amount) / NULLIF(COUNT(DISTINCT sale_id), 0) AS average_order_value
FROM sales
WHERE status = 'SUCCESS';
```

> If one order has several sales rows, group by the order ID first and then average.

<details>
<summary>🎤 How to answer in the interview</summary>

Average order value is total revenue divided by the number of orders, so I filter only successful sales first.

Then I divide `SUM` of the amount by `COUNT(DISTINCT sale_id)`, and wrap the count in `NULLIF` with zero to avoid a divide-by-zero error.

One thing I would point out is that if one order has several sales rows, I would group by the order ID first and then take the average, otherwise the result would be wrong.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

For a running total, I first group successful sales by sale date to get the daily revenue.

Then I add a window function on top: a `SUM` of that daily `SUM`, with `OVER` ordered by sale date. This keeps adding each day's revenue to all the previous days.

The result shows daily revenue and cumulative revenue side by side, which is exactly what we need for "revenue so far this year" type KPIs.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

For the top product in each region, I first group successful sales by region and product, and sum the amount to get each product's revenue.

In the same step, I use `RANK` with `PARTITION BY region`, ordered by revenue descending, so products are ranked separately inside each region.

Then in the outer query I keep only rank 1. I would also mention that `RANK` keeps ties, while `ROW_NUMBER` would pick only one product per region.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the key difference is that a Data Engineer makes sure the data is accurate and ready, while a BI Developer presents that data in reports and dashboards.

As a Data Engineer, I build data pipelines, integrate source systems, create warehouse models, do ETL or ELT, ensure data quality and optimise data processing. The BI Developer connects to those reporting datasets, builds BI semantic models and dashboards, validates report calculations and optimises dashboard performance.

In practice, we work closely together. I also work with Power BI to understand requirements, validate metrics and support dashboards, but my main focus is reliable pipelines and analytical datasets.

So the BI Developer presents the information, and I make sure the information behind it is accurate, consistent and reliable.

</details>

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
