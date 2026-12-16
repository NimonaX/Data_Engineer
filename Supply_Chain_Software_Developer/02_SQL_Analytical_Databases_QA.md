# SQL & Analytical Databases – Software Developer (Supply Chain Analytics) Interview Q&A

SQL from basics to analytical databases (ClickHouse, BigQuery, Redshift), with every example built on a small supply-chain schema; fundamentals already covered in the older notes are linked, not repeated.

## Table of Contents

1. [Sample Supply-Chain Schema](#1-sample-supply-chain-schema)
2. [SQL Fundamentals – Quick Answers (Q1–Q10)](#2-sql-fundamentals--quick-answers-q1q10)
3. [Intermediate & Advanced SQL (Q11–Q25)](#3-intermediate--advanced-sql-q11q25)
4. [Analytical Databases – ClickHouse, BigQuery, Redshift (Q26–Q35)](#4-analytical-databases--clickhouse-bigquery-redshift-q26q35)
5. [PostgreSQL vs ClickHouse vs BigQuery vs Redshift](#5-postgresql-vs-clickhouse-vs-bigquery-vs-redshift)
6. [Quick Revision – Cheat Sheet](#6-quick-revision--cheat-sheet)

Related files: [01_Python_Developer_QA.md](01_Python_Developer_QA.md) · [03_ETL_Data_Pipelines_QA.md](03_ETL_Data_Pipelines_QA.md) · [06_Production_Debugging_Monitoring_QA.md](06_Production_Debugging_Monitoring_QA.md) · [08_Dashboards_Visualization_QA.md](08_Dashboards_Visualization_QA.md) · [10_Supply_Chain_Domain_QA.md](10_Supply_Chain_Domain_QA.md)

---

# 1. Sample Supply-Chain Schema

All PostgreSQL examples below use this operational (OLTP) schema. The analytical star schema is in [Q33](#q33-design-an-analytical-database-for-sales-and-inventory).

| Table         | One row is…                               | Key columns                                             |
| ------------- | ----------------------------------------- | ------------------------------------------------------- |
| `categories`  | A product category                        | `category_id`, `category_name`                          |
| `products`    | A SKU                                     | `product_id`, `sku`, `category_id`, `unit_price`        |
| `warehouses`  | A warehouse / distribution centre         | `warehouse_id`, `warehouse_name`, `city`                |
| `customers`   | A store, distributor or online customer   | `customer_id`, `customer_name`, `city`                  |
| `orders`      | A sales order shipped from one warehouse  | `order_id`, `customer_id`, `warehouse_id`, `order_date`, `status` |
| `order_items` | One line of an order                      | `order_item_id`, `order_id`, `product_id`, `quantity`, `unit_price` |
| `inventory`   | Current stock of a SKU in a warehouse     | `(warehouse_id, product_id)`, `on_hand_qty`, `reorder_level` |

```sql
CREATE TABLE categories (
    category_id    SERIAL PRIMARY KEY,
    category_name  VARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE products (
    product_id    SERIAL PRIMARY KEY,
    sku           VARCHAR(30)   NOT NULL UNIQUE,
    product_name  VARCHAR(200)  NOT NULL,
    category_id   INT           NOT NULL REFERENCES categories (category_id),
    unit_price    NUMERIC(10,2) NOT NULL
);

CREATE TABLE warehouses (
    warehouse_id    SERIAL PRIMARY KEY,
    warehouse_name  VARCHAR(100) NOT NULL,
    city            VARCHAR(100) NOT NULL
);

CREATE TABLE customers (
    customer_id    SERIAL PRIMARY KEY,
    customer_name  VARCHAR(200) NOT NULL,
    city           VARCHAR(100)
);

CREATE TABLE orders (
    order_id      BIGSERIAL PRIMARY KEY,
    customer_id   INT          NOT NULL REFERENCES customers (customer_id),
    warehouse_id  INT          NOT NULL REFERENCES warehouses (warehouse_id),
    order_date    DATE         NOT NULL,
    status        VARCHAR(20)  NOT NULL      -- PLACED, SHIPPED, DELIVERED, CANCELLED
);

CREATE TABLE order_items (
    order_item_id  BIGSERIAL PRIMARY KEY,
    order_id       BIGINT        NOT NULL REFERENCES orders (order_id),
    product_id     INT           NOT NULL REFERENCES products (product_id),
    quantity       INT           NOT NULL CHECK (quantity > 0),
    unit_price     NUMERIC(10,2) NOT NULL
);

CREATE TABLE inventory (
    warehouse_id   INT          NOT NULL REFERENCES warehouses (warehouse_id),
    product_id     INT          NOT NULL REFERENCES products (product_id),
    on_hand_qty    INT          NOT NULL,
    reorder_level  INT          NOT NULL DEFAULT 0,
    updated_at     TIMESTAMPTZ  NOT NULL DEFAULT now(),
    PRIMARY KEY (warehouse_id, product_id)
);
```

---

# 2. SQL Fundamentals – Quick Answers (Q1–Q10)

These are answered in full in the older notes. Learn the one-liner, open the link if you need more.

| #  | Question                          | Quick answer                                                                                                  | Full answer |
| -- | --------------------------------- | ------------------------------------------------------------------------------------------------------------- | ----------- |
| 1  | WHERE vs HAVING                   | `WHERE` filters **rows before** `GROUP BY`; `HAVING` filters **groups after** aggregation (`HAVING SUM(qty) > 100`) | [SQL concepts](../IIDE_Lead_Interview_Prep.md#sql-concepts-to-be-ready-for) |
| 2  | INNER / LEFT / RIGHT / FULL JOIN  | INNER = only matches; LEFT = all left rows + matches (`NULL` if none); RIGHT = the mirror of LEFT (rarely used, just swap tables); FULL = all rows from both sides | [SQL concepts](../IIDE_Lead_Interview_Prep.md#sql-concepts-to-be-ready-for) |
| 3  | CTE                               | `WITH name AS (…)` – a named temporary result for one query; makes long queries readable, can be reused and can be recursive | [CTE example](../IIDE_Lead_Interview_Prep.md#q7-students-who-paid-more-than-50000-cte) |
| 4  | Subquery                          | A query inside another (in `WHERE`, `FROM` or `SELECT`). **Correlated** = uses the outer row. Prefer `NOT EXISTS` over `NOT IN` (a `NULL` breaks `NOT IN`) | [SQL concepts](../IIDE_Lead_Interview_Prep.md#sql-concepts-to-be-ready-for) |
| 5  | UNION vs UNION ALL                | `UNION` removes duplicates (extra sort/hash, slower); `UNION ALL` keeps every row. Default to `UNION ALL` | [SQL concepts](../IIDE_Lead_Interview_Prep.md#sql-concepts-to-be-ready-for) |
| 6  | Primary key & foreign key         | PK = unique, not-null row identifier (one per table); FK = a column that must match a PK in another table (`order_items.order_id → orders`) | [PK vs FK](../Data_Architecture_Modelling_Interview_QA.md#q10-primary-key-vs-foreign-key) |
| 7  | Normalisation                     | Split data into related tables so each fact is stored once (1NF → 2NF → 3NF); avoids update anomalies. Right for OLTP | [Normalisation](../Data_Architecture_Modelling_Interview_QA.md#q8-what-is-normalisation) |
| 8  | Denormalisation                   | Deliberately repeat data (e.g. `category_name` inside the product dimension) to avoid joins and speed up reads. Right for OLAP / reporting | [Denormalisation](../Data_Architecture_Modelling_Interview_QA.md#q9-what-is-denormalisation) |
| 9  | Indexes                           | A separate sorted structure (B-tree by default) to find rows without a full scan. Speeds reads, slows writes, costs storage | [Index types](../IIDE_Lead_Interview_Prep.md#q2-what-is-an-index-which-types-does-postgresql-have) |
| 10 | DELETE vs TRUNCATE vs DROP        | DELETE = chosen rows, slow, `WHERE` allowed; TRUNCATE = all rows, fast, keeps table; DROP = removes the table itself | [DELETE/TRUNCATE/DROP](../IIDE_Lead_Interview_Prep.md#q10-delete-vs-truncate-vs-drop) |

### The fundamentals on the supply-chain schema

```sql
-- WHERE vs HAVING: categories that sold more than 100 units (cancelled orders excluded)
SELECT c.category_name, SUM(oi.quantity) AS units
FROM order_items oi
JOIN orders o     ON o.order_id    = oi.order_id
JOIN products p   ON p.product_id  = oi.product_id
JOIN categories c ON c.category_id = p.category_id
WHERE o.status <> 'CANCELLED'            -- row filter, before grouping
GROUP BY c.category_name
HAVING SUM(oi.quantity) > 100;           -- group filter, after aggregation

-- LEFT JOIN: products that have never been ordered (dead stock candidates)
SELECT p.sku, p.product_name
FROM products p
LEFT JOIN order_items oi ON oi.product_id = p.product_id
WHERE oi.order_item_id IS NULL;

-- FULL OUTER JOIN: compare stock in two warehouses, including SKUs held in only one
SELECT COALESCE(a.product_id, b.product_id) AS product_id,
       a.on_hand_qty AS wh1_qty,
       b.on_hand_qty AS wh2_qty
FROM (SELECT * FROM inventory WHERE warehouse_id = 1) a
FULL OUTER JOIN (SELECT * FROM inventory WHERE warehouse_id = 2) b
       ON a.product_id = b.product_id
ORDER BY product_id;

-- CTE + subquery: warehouses whose revenue is above the average warehouse
WITH warehouse_sales AS (
    SELECT o.warehouse_id, SUM(oi.quantity * oi.unit_price) AS revenue
    FROM orders o
    JOIN order_items oi ON oi.order_id = o.order_id
    WHERE o.status <> 'CANCELLED'
    GROUP BY o.warehouse_id
)
SELECT w.warehouse_name, ws.revenue
FROM warehouse_sales ws
JOIN warehouses w ON w.warehouse_id = ws.warehouse_id
WHERE ws.revenue > (SELECT AVG(revenue) FROM warehouse_sales);
```

---

# 3. Intermediate & Advanced SQL (Q11–Q25)

## Q11. What are window functions?

A window function calculates across a set of related rows **without collapsing them** into one row the way `GROUP BY` does. You keep every row and add a column such as a rank, the previous value or a running total.

```text
function(...) OVER (PARTITION BY <group> ORDER BY <sequence> ROWS BETWEEN … )
```

| Part            | Meaning                                                    |
| --------------- | ---------------------------------------------------------- |
| `PARTITION BY`  | Restart the calculation for each group (e.g. per product)  |
| `ORDER BY`      | Order of rows inside the group (e.g. by date)              |
| Frame (`ROWS …`)| Which rows around the current one to include (e.g. last 7) |

| Family      | Functions                                   | Supply-chain use                                |
| ----------- | ------------------------------------------- | ----------------------------------------------- |
| Ranking     | `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `NTILE` | Top SKUs per category, latest stock record      |
| Offset      | `LAG`, `LEAD`, `FIRST_VALUE`, `LAST_VALUE`  | Demand vs previous day, days between receipts   |
| Aggregate   | `SUM`, `AVG`, `COUNT`, `MIN`, `MAX` + `OVER` | Running stock balance, 7-day moving average demand, share of category |

```sql
-- Daily demand per product with previous day, 7-row moving average and share of the product total
WITH daily AS (
    SELECT oi.product_id, o.order_date, SUM(oi.quantity) AS units
    FROM orders o
    JOIN order_items oi ON oi.order_id = o.order_id
    WHERE o.status <> 'CANCELLED'
    GROUP BY oi.product_id, o.order_date
)
SELECT product_id,
       order_date,
       units,
       LAG(units) OVER (PARTITION BY product_id ORDER BY order_date)     AS prev_units,
       ROUND(AVG(units) OVER (PARTITION BY product_id ORDER BY order_date
                              ROWS BETWEEN 6 PRECEDING AND CURRENT ROW), 1) AS moving_avg_7,
       ROUND(100.0 * units / SUM(units) OVER (PARTITION BY product_id), 2) AS pct_of_product_total
FROM daily
ORDER BY product_id, order_date;
```

`ROWS BETWEEN 6 PRECEDING` means the last 7 **rows**, not 7 calendar days. If some days have no sales, use `RANGE BETWEEN INTERVAL '6 days' PRECEDING AND CURRENT ROW` (PostgreSQL 11+), or first join to a calendar table so every day has a row.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a window function calculates something across a group of related rows but, unlike `GROUP BY`, it keeps every row. So I can show each day's demand and, next to it, the previous day's demand or a moving average.

The syntax is the function followed by `OVER`, where `PARTITION BY` restarts the calculation for each group, like each product, and `ORDER BY` sets the sequence, like the date. A frame such as "6 preceding and current row" limits it to a sliding window.

In supply-chain analytics I use them all the time: `LAG` to compare demand with the previous period, `AVG OVER` for a 7-day moving average used in forecasting, `SUM OVER` for running stock balances, and `ROW_NUMBER` or `DENSE_RANK` for top-N SKUs or the latest record per key.

</details>

## Q12. ROW_NUMBER vs RANK vs DENSE_RANK

For revenues 500, 400, 400, 300:

| Function       | Result     | Use it when                                              |
| -------------- | ---------- | -------------------------------------------------------- |
| `ROW_NUMBER()` | 1, 2, 3, 4 | You need exactly one row per group (dedupe, latest record) |
| `RANK()`       | 1, 2, 2, 4 | Ties share a rank and the next rank is skipped (sports-style) |
| `DENSE_RANK()` | 1, 2, 2, 3 | Ties share a rank, no gaps ("top 3 revenue levels")       |

Always add a tie-breaker to `ROW_NUMBER` (e.g. `ORDER BY updated_at DESC, id DESC`) or the result can change between runs. More: [SQL concepts](../IIDE_Lead_Interview_Prep.md#sql-concepts-to-be-ready-for).

## Q13. Second-highest salary (or price)

```sql
SELECT MAX(unit_price) AS second_highest_price
FROM products
WHERE unit_price < (SELECT MAX(unit_price) FROM products);
```

For the Nth highest use `DENSE_RANK() … WHERE rnk = N`. Both versions: [Second-highest](../IIDE_Lead_Interview_Prep.md#q2-second-highest-course-fee).

## Q14. How do you find duplicate records?

Group by the **business key** and keep groups with more than one row. Suppose an order-line feed was loaded twice into a staging table:

```sql
CREATE TABLE stg_order_lines (
    stg_id      BIGSERIAL,          -- surrogate id added by the loader
    order_id    BIGINT      NOT NULL,
    line_no     SMALLINT    NOT NULL,
    product_id  INT         NOT NULL,
    quantity    INT         NOT NULL,
    loaded_at   TIMESTAMPTZ NOT NULL
);

-- Which keys are duplicated?
SELECT order_id, line_no, COUNT(*) AS copies
FROM stg_order_lines
GROUP BY order_id, line_no
HAVING COUNT(*) > 1;

-- See the full duplicate rows side by side
SELECT *
FROM (
    SELECT s.*, COUNT(*) OVER (PARTITION BY order_id, line_no) AS copies
    FROM stg_order_lines s
) t
WHERE copies > 1
ORDER BY order_id, line_no, loaded_at;
```

Standardise text keys first (`UPPER(TRIM(sku))`) or `SKU-1` and `sku-1 ` count as different. More: [Find duplicates](../Data_Engineering_ETL_Pipelines_Interview_QA.md#q2-find-duplicate-records).

## Q15. How do you delete duplicates and keep only one?

**Method 1 – the table has a unique id (best):** number the copies with `ROW_NUMBER` and delete everything after the first.

```sql
DELETE FROM stg_order_lines
WHERE stg_id IN (
    SELECT stg_id
    FROM (
        SELECT stg_id,
               ROW_NUMBER() OVER (PARTITION BY order_id, line_no
                                  ORDER BY loaded_at DESC, stg_id DESC) AS rn
        FROM stg_order_lines
    ) t
    WHERE rn > 1                 -- keeps the latest load of each line
);
```

**Method 2 – no id column, rows are exact copies (PostgreSQL):** use `ctid`, the hidden physical address of each row.

```sql
DELETE FROM stg_order_lines a
USING stg_order_lines b
WHERE a.order_id = b.order_id
  AND a.line_no  = b.line_no
  AND a.ctid     > b.ctid;       -- keeps the physically first copy
```

`ctid` changes after an `UPDATE` or `VACUUM FULL`, so only use it inside one statement, never store it.

**Method 3 – very big tables or analytical stores (safest):** build a clean copy, check it, then swap. Deleting millions of rows one by one is slow, bloats PostgreSQL tables, and in ClickHouse/BigQuery/Redshift row-level deletes are expensive.

```sql
BEGIN;

CREATE TABLE stg_order_lines_clean AS
SELECT stg_id, order_id, line_no, product_id, quantity, loaded_at
FROM (
    SELECT s.*,
           ROW_NUMBER() OVER (PARTITION BY order_id, line_no
                              ORDER BY loaded_at DESC, stg_id DESC) AS rn
    FROM stg_order_lines s
) t
WHERE rn = 1;

ALTER TABLE stg_order_lines       RENAME TO stg_order_lines_old;
ALTER TABLE stg_order_lines_clean RENAME TO stg_order_lines;

COMMIT;
-- Compare counts, recreate indexes / constraints / grants (CTAS does not copy them),
-- then: DROP TABLE stg_order_lines_old;
```

| Database   | "Rebuild and swap" version                                                                                   |
| ---------- | ------------------------------------------------------------------------------------------------------------- |
| ClickHouse | `INSERT INTO new SELECT … ORDER BY order_id, line_no, loaded_at DESC LIMIT 1 BY order_id, line_no`, then `EXCHANGE TABLES old AND new` (atomic) |
| BigQuery   | `CREATE OR REPLACE TABLE … PARTITION BY … AS SELECT * EXCEPT(rn) FROM (… ROW_NUMBER …) WHERE rn = 1` |
| Redshift   | `CREATE TABLE … AS` the `rn = 1` rows (or a deep copy), then `ALTER TABLE … RENAME` inside a transaction |

**Then stop it happening again:** add `UNIQUE (order_id, line_no)` and load with `ON CONFLICT DO NOTHING` / `MERGE`, or make the load idempotent. Related: [Remove duplicates and keep the latest](../Data_Architecture_Modelling_Interview_QA.md#q1--added--remove-duplicates-and-keep-the-latest-record).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, first I decide what makes two rows duplicates, which is the business key, for example order id plus line number, and which copy I want to keep, usually the latest load.

If the table has a unique id, I use `ROW_NUMBER` partitioned by the business key, ordered by load time descending, and delete every row where the number is greater than one. If the rows are exact copies with no id, in PostgreSQL I can use the hidden `ctid` column in a self-join to keep just one.

For very large tables, or in analytical databases like ClickHouse, BigQuery or Redshift where row-level deletes are expensive, I prefer to build a clean copy with `ROW_NUMBER = 1`, verify the counts, and then swap the tables.

Finally, I fix the root cause by adding a unique constraint or making the load idempotent with an upsert.

</details>

## Q16. Customers who purchased in the last three months

```sql
-- Rolling 3 months, cancelled orders excluded
SELECT c.customer_id, c.customer_name
FROM customers c
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.customer_id
      AND o.status <> 'CANCELLED'
      AND o.order_date >= CURRENT_DATE - INTERVAL '3 months'
)
ORDER BY c.customer_id;
```

`EXISTS` returns each customer once, however many orders they have. A `JOIN` would need `DISTINCT`.

**Follow-up variants interviewers like:**

```sql
-- (a) Last three FULL calendar months (e.g. in December: September, October, November)
SELECT DISTINCT o.customer_id
FROM orders o
WHERE o.status <> 'CANCELLED'
  AND o.order_date >= DATE_TRUNC('month', CURRENT_DATE) - INTERVAL '3 months'
  AND o.order_date <  DATE_TRUNC('month', CURRENT_DATE);

-- (b) Bought in EVERY one of the last three full months (loyal customers)
SELECT o.customer_id
FROM orders o
WHERE o.status <> 'CANCELLED'
  AND o.order_date >= DATE_TRUNC('month', CURRENT_DATE) - INTERVAL '3 months'
  AND o.order_date <  DATE_TRUNC('month', CURRENT_DATE)
GROUP BY o.customer_id
HAVING COUNT(DISTINCT DATE_TRUNC('month', o.order_date)) = 3;

-- (c) Lapsed: bought before, but NOT in the last three months
SELECT c.customer_id, c.customer_name
FROM customers c
WHERE EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id)
  AND NOT EXISTS (
        SELECT 1
        FROM orders o
        WHERE o.customer_id = c.customer_id
          AND o.order_date >= CURRENT_DATE - INTERVAL '3 months'
  );
```

| Database   | "3 months ago"                                 |
| ---------- | ---------------------------------------------- |
| PostgreSQL | `CURRENT_DATE - INTERVAL '3 months'`           |
| BigQuery   | `DATE_SUB(CURRENT_DATE(), INTERVAL 3 MONTH)`   |
| ClickHouse | `today() - INTERVAL 3 MONTH`                   |
| Redshift   | `DATEADD(month, -3, CURRENT_DATE)`             |

Keep the date column bare (`order_date >= …`), never `DATE_TRUNC('month', order_date) >= …`, so an index, partition or sort key can still be used.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the first thing is to clarify what "last three months" means: a rolling 90-day-style window from today, or the last three full calendar months. I would also confirm that cancelled orders should not count.

For the rolling version, I select from customers where an order exists for that customer with a date greater than or equal to the current date minus three months. I use `EXISTS` because it returns each customer once, while a join would need `DISTINCT`.

For calendar months I use `DATE_TRUNC` on the current date to get clean month boundaries. I also keep the date column itself untouched in the filter, so the index or partition on order date can still be used.

</details>

## Q17. Running total

```sql
-- Monthly units shipped per warehouse, with a running total
WITH monthly AS (
    SELECT o.warehouse_id,
           DATE_TRUNC('month', o.order_date)::date AS month,
           SUM(oi.quantity)                        AS units
    FROM orders o
    JOIN order_items oi ON oi.order_id = o.order_id
    WHERE o.status <> 'CANCELLED'
    GROUP BY 1, 2
)
SELECT warehouse_id,
       month,
       units,
       SUM(units) OVER (PARTITION BY warehouse_id
                        ORDER BY month
                        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_units
FROM monthly
ORDER BY warehouse_id, month;
```

- Year-to-date: add the year to the partition, `PARTITION BY warehouse_id, EXTRACT(YEAR FROM month)`.
- Write `ROWS BETWEEN …` explicitly: the default frame is `RANGE`, which adds all **tied** dates together.
- The same pattern turns a stock-movement ledger (+receipts, −shipments) into a running on-hand balance.

Explained step by step: [Running total](../Reporting_BI_Interview_QA.md#q7--added--running-total-cumulative-revenue).

## Q18. Top three products in each category

```sql
WITH product_revenue AS (
    SELECT c.category_name,
           p.product_name,
           SUM(oi.quantity * oi.unit_price) AS revenue
    FROM order_items oi
    JOIN orders o     ON o.order_id    = oi.order_id
    JOIN products p   ON p.product_id  = oi.product_id
    JOIN categories c ON c.category_id = p.category_id
    WHERE o.status <> 'CANCELLED'
    GROUP BY c.category_name, p.product_name
),
ranked AS (
    SELECT category_name, product_name, revenue,
           DENSE_RANK() OVER (PARTITION BY category_name ORDER BY revenue DESC) AS rnk
    FROM product_revenue
)
SELECT category_name, product_name, revenue, rnk
FROM ranked
WHERE rnk <= 3
ORDER BY category_name, rnk;
```

Window functions can't go in `WHERE` (they are calculated after it), so you rank in a CTE and filter outside. Shorter forms in analytical databases:

```sql
-- QUALIFY: BigQuery, Redshift, Snowflake, DuckDB, recent ClickHouse (not PostgreSQL)
SELECT c.category_name,
       p.product_name,
       SUM(oi.quantity * oi.unit_price) AS revenue
FROM order_items oi
JOIN orders o     ON o.order_id    = oi.order_id
JOIN products p   ON p.product_id  = oi.product_id
JOIN categories c ON c.category_id = p.category_id
WHERE o.status <> 'CANCELLED'
GROUP BY c.category_name, p.product_name
QUALIFY DENSE_RANK() OVER (PARTITION BY c.category_name
                           ORDER BY SUM(oi.quantity * oi.unit_price) DESC) <= 3;
```

```sql
-- ClickHouse: LIMIT n BY keeps the first n rows of each group (ties are cut, like ROW_NUMBER)
SELECT category_name, product_name, sum(quantity * unit_price) AS revenue
FROM sales_flat
GROUP BY category_name, product_name
ORDER BY category_name, revenue DESC
LIMIT 3 BY category_name;
```

Same idea with one winner per group: [Top product in each region](../Reporting_BI_Interview_QA.md#q8--added--top-product-in-each-region).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, this is a top-N-per-group problem, so I use a window function.

First, in a CTE, I join order items to orders, products and categories, exclude cancelled orders, and sum the revenue per category and product. Then I apply `DENSE_RANK` partitioned by category and ordered by revenue descending, so the ranking restarts for every category. In the outer query I keep rows where the rank is three or less.

I would mention the tie choice: `DENSE_RANK` keeps tied products, while `ROW_NUMBER` gives exactly three rows per category. And in BigQuery, Redshift or ClickHouse I can write it more shortly with `QUALIFY`, or `LIMIT 3 BY` in ClickHouse.

</details>

## Q19. How do you optimise a query?

Measure first (`EXPLAIN ANALYZE`), then fix the actual cause. The full PostgreSQL checklist is here: [Optimise a slow PostgreSQL query](../IIDE_Lead_Interview_Prep.md#q7-how-do-you-optimise-a-slow-postgresql-query).

| Rule                                    | Why                                                                                  |
| --------------------------------------- | ------------------------------------------------------------------------------------ |
| Select only needed columns, no `SELECT *` | Less I/O; in columnar DBs it is the biggest saving of all                           |
| Filter early, on bare columns           | `WHERE order_date >= '2026-12-01'` can use an index/partition; `WHERE DATE(order_ts) = …` often can't |
| Right index / partition / sort key      | Matches how the data is filtered (see [Q21](#q21-partitioning-vs-indexing))          |
| Check joins don't multiply rows         | Join on the full key; aggregate before joining a big child table                     |
| `NOT EXISTS` instead of `NOT IN`        | Correct with `NULL`s and usually faster                                              |
| Keyset pagination instead of big `OFFSET` | `OFFSET 100000` still reads 100,000 rows                                           |
| Fresh statistics (`ANALYZE`)            | Bad estimates → bad join order                                                       |
| Pre-aggregate heavy dashboard queries   | Materialized view or summary table (see [Q32](#q32-what-is-a-materialized-view))     |

For billions of rows in analytical databases see [Q30](#q30-how-do-you-optimise-queries-on-billions-of-rows).

## Q20. A query is slow in production – how do you troubleshoot it?

Scenario: *"The inventory dashboard query took 2 seconds last week; today it takes 2 minutes."*

1. **Clarify:** always slow or only sometimes? What changed – data volume, a deployment, a new filter, a new index or a schema change?
2. **Is it running or waiting?** Check for locks and long transactions:

```sql
SELECT pid,
       now() - query_start   AS running_for,
       state,
       wait_event_type,
       wait_event,
       pg_blocking_pids(pid) AS blocked_by,
       LEFT(query, 80)       AS query
FROM pg_stat_activity
WHERE state <> 'idle'
  AND pid <> pg_backend_pid()
ORDER BY running_for DESC;
```

3. **Get the real plan:** `EXPLAIN (ANALYZE, BUFFERS)` on the same parameters (see [Q22](#q22-what-is-an-execution-plan-and-how-do-you-read-it)). Look for estimated vs actual rows far apart, a Seq Scan on a big table, a sort spilling to disk.
4. **Find the cause – the usual suspects:**

| Symptom                                    | Likely cause                       | Fix                                                    |
| ------------------------------------------ | ---------------------------------- | ------------------------------------------------------ |
| Estimates far from actual rows             | Stale statistics after a big load  | `ANALYZE table`; tune autovacuum/analyse               |
| Seq Scan where an index existed            | Function on the column, type mismatch, index dropped | Rewrite the filter, expression index, recreate index |
| Waiting on a lock                          | Long transaction, migration, batch job | Find the blocker, fix the job; add `lock_timeout`   |
| Slower as data grows                       | No partition pruning, growing table | Partition, archive old data, summary table            |
| Table much bigger than its rows            | Bloat from updates/deletes         | Check autovacuum; `VACUUM`, `pg_repack`               |
| `Sort Method: external merge Disk`         | Not enough `work_mem`              | Increase for that session/query, or reduce rows first |

5. **Fix one thing, verify** with `EXPLAIN ANALYZE` again, and compare with the baseline.
6. **Prevent:** `pg_stat_statements` for the top slow queries, slow-query logging (`log_min_duration_statement`), alerts on query latency, and a `statement_timeout` for dashboards.

**Analytical databases:** ClickHouse – `system.query_log` (`read_rows`, `read_bytes`, `memory_usage`) and `EXPLAIN indexes = 1`; BigQuery – the job's execution graph and `INFORMATION_SCHEMA.JOBS` (bytes processed, slot time); Redshift – `EXPLAIN`, `SYS_QUERY_HISTORY` / `SVL_QUERY_SUMMARY`, and the `STL_ALERT_EVENT_LOG` hints. Production troubleshooting in general: [06_Production_Debugging_Monitoring_QA.md](06_Production_Debugging_Monitoring_QA.md).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the key is to find out what changed and to measure, not guess.

First I check whether the query is actually running slowly or just waiting. In PostgreSQL I look at `pg_stat_activity` and `pg_blocking_pids` to see if it is blocked by a lock or a long-running transaction, for example a batch job or a migration.

If it is really running slowly, I take the exact query with the same parameters and run `EXPLAIN ANALYZE` with buffers. I compare estimated and actual rows, and look for sequential scans on big tables, bad join order or sorts spilling to disk. The usual causes are stale statistics after a big load, a filter that stopped using the index, data growth without partition pruning, or table bloat.

I fix one thing at a time, verify with the plan again, and then add monitoring through `pg_stat_statements` and slow-query alerts so we catch it earlier next time.

</details>

## Q21. Partitioning vs indexing

| Indexing                                                        | Partitioning                                                         |
| --------------------------------------------------------------- | -------------------------------------------------------------------- |
| A separate structure that points to rows                        | Splits the table itself into smaller physical pieces                 |
| Finds a **few rows** fast (`WHERE order_id = 42`)               | Skips **whole chunks** of data (`WHERE order_date >= '2026-12-01'`)  |
| Helps selective lookups, joins, sorting                         | Helps large range scans by the partition key + data lifecycle        |
| Costs storage and slows writes                                  | Adds management (create future partitions); too many partitions hurt |
| Any table size                                                  | Only worth it for very large tables (tens of millions of rows +)     |
| Old data removed with a slow `DELETE`                           | Old data removed by dropping a partition – instant                   |

They work **together**: partition `orders` by month, then index `customer_id` inside each partition. PostgreSQL syntax: [Table partitioning](../IIDE_Lead_Interview_Prep.md#q5-what-is-table-partitioning).

A useful middle ground in PostgreSQL for big, append-only tables where rows arrive in date order is a **BRIN** index: it stores only the min/max per block range, so it is tiny compared to a B-tree.

```sql
CREATE INDEX idx_orders_order_date_brin ON orders USING BRIN (order_date);
```

In analytical databases the "index" role is played by the **sort key**: ClickHouse `ORDER BY`, BigQuery `CLUSTER BY`, Redshift `SORTKEY` (see [Q31](#q31-how-does-table-partitioning-work-in-analytical-databases)).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, an index helps you find a few specific rows quickly, while partitioning helps you avoid reading large parts of the table at all.

An index is a separate structure, like a B-tree on order id or customer id, so a lookup does not scan the whole table. Partitioning physically splits a big table, usually by date, so a query for last month only reads last month's partition. That is called partition pruning, and it also makes deleting old data as simple as dropping a partition.

They are not alternatives; I usually combine them. For example, an orders table partitioned by month, with indexes on customer id inside each partition. For small or medium tables, good indexes are enough and partitioning only adds overhead.

</details>

## Q22. What is an execution plan and how do you read it?

The execution plan is the database's step-by-step recipe for running a query: which tables it scans, how (index or full scan), the join method and order, and the estimated cost.

| Command                          | What it does                                                    |
| -------------------------------- | --------------------------------------------------------------- |
| `EXPLAIN`                        | Shows the **estimated** plan; the query does not run            |
| `EXPLAIN ANALYZE`                | **Runs** the query and shows actual rows and time per step      |
| `EXPLAIN (ANALYZE, BUFFERS)`     | Adds pages read from cache vs disk                              |

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT o.warehouse_id, SUM(oi.quantity) AS units
FROM orders o
JOIN order_items oi ON oi.order_id = o.order_id
WHERE o.order_date >= CURRENT_DATE - 30
GROUP BY o.warehouse_id;
```

**How to read it:** read from the **most indented** line upwards – those steps run first. For each node check:

- `rows=` estimated vs `actual … rows=` – a 100× difference means stale statistics or a hard-to-estimate filter.
- The scan type – Seq Scan on a big table with a selective filter is a red flag. Node meanings: [Plan nodes table](../IIDE_Lead_Interview_Prep.md#q7-how-do-you-optimise-a-slow-postgresql-query).
- Join type – **Nested Loop** is good for few rows, bad for millions; **Hash Join** for big unsorted sets; **Merge Join** for sorted inputs.
- The slowest node (`actual time`) – that is where to focus. `ANALYZE` really executes the statement, so wrap `INSERT/UPDATE/DELETE` in `BEGIN … ROLLBACK`.

**In analytical databases:**

```sql
-- ClickHouse: shows how many partitions and granules the filters skip
EXPLAIN indexes = 1
SELECT sum(quantity)
FROM fact_sales
WHERE warehouse_id = 3
  AND order_date >= '2026-12-01';
```

- **BigQuery:** a dry run shows **bytes that will be scanned** (= cost) before running; the execution graph shows stages, slot time and skew.
- **Redshift:** `EXPLAIN` shows data movement between nodes: `DS_DIST_NONE` is good; `DS_BCAST_INNER` or `DS_DIST_BOTH` on a big table means the DISTKEYs don't match the join.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the execution plan is the database's recipe for running a query: which tables it reads, whether it uses an index or a full scan, how it joins them and in what order.

`EXPLAIN` shows only the estimated plan, while `EXPLAIN ANALYZE` actually runs the query and shows the real row counts and time per step, so that is what I use for tuning. I read it from the most indented step outwards, find the slowest node, and compare estimated with actual rows. A big gap usually means stale statistics. I also look for sequential scans on large tables and nested loops over millions of rows.

In analytical databases the idea is the same but the focus is data skipped: in ClickHouse I check how many granules are read, in BigQuery the bytes scanned, and in Redshift whether data is being redistributed between nodes.

</details>

## Q23. Fact vs dimension tables

A **fact** table stores measurable events (numbers + foreign keys) and is huge; a **dimension** table stores descriptive context (text) and is small.

| Supply-chain fact (grain)                                       | Dimensions it joins to                          |
| --------------------------------------------------------------- | ----------------------------------------------- |
| `fact_sales` – one row per order line                           | date, product, warehouse, customer              |
| `fact_inventory_snapshot` – one row per SKU per warehouse per day | date, product, warehouse                       |
| `fact_purchase_order_line` – one row per PO line                | date, product, warehouse, supplier              |
| `fact_shipment` – one row per shipment                          | date, carrier, origin/destination warehouse     |

Full answer: [Fact vs dimension](../Data_Architecture_Modelling_Interview_QA.md#b-fact-table-vs-dimension-table) · [Grain](../Data_Architecture_Modelling_Interview_QA.md#c--added--grain-of-a-fact-table) · [Star vs snowflake](../Data_Architecture_Modelling_Interview_QA.md#d-star-schema-vs-snowflake-schema) · worked design in [Q33](#q33-design-an-analytical-database-for-sales-and-inventory).

## Q24. What is incremental loading?

Load only the rows that are **new or changed since the last successful run**, tracked with a **watermark** (`updated_at` or max id) in a control table, instead of reloading everything. Concepts: [Full vs incremental](../Data_Engineering_ETL_Pipelines_Interview_QA.md#q5-full-load-vs-incremental-load) · [Watermark](../Data_Engineering_ETL_Pipelines_Interview_QA.md#q6-what-is-a-watermark) · [Incremental loading in practice](../IIDE_Lead_Interview_Prep.md#q4-how-would-you-implement-incremental-loading) · pipelines: [03_ETL_Data_Pipelines_QA.md](03_ETL_Data_Pipelines_QA.md).

**The analytical-store pattern – reload a recent window.** Late orders and status changes keep arriving for a few days, so for summary or fact tables I delete and rebuild the last N days in one transaction. Running it twice gives the same result (idempotent).

```sql
CREATE TABLE IF NOT EXISTS daily_warehouse_sales (
    order_date    DATE          NOT NULL,
    warehouse_id  INT           NOT NULL,
    units         BIGINT        NOT NULL,
    revenue       NUMERIC(14,2) NOT NULL,
    PRIMARY KEY (order_date, warehouse_id)
);

BEGIN;

DELETE FROM daily_warehouse_sales
WHERE order_date >= CURRENT_DATE - 3;

INSERT INTO daily_warehouse_sales (order_date, warehouse_id, units, revenue)
SELECT o.order_date,
       o.warehouse_id,
       SUM(oi.quantity),
       SUM(oi.quantity * oi.unit_price)
FROM orders o
JOIN order_items oi ON oi.order_id = o.order_id
WHERE o.status <> 'CANCELLED'
  AND o.order_date >= CURRENT_DATE - 3
GROUP BY o.order_date, o.warehouse_id;

COMMIT;
```

| Database   | Same idea                                                                            |
| ---------- | ------------------------------------------------------------------------------------ |
| ClickHouse | Build the day/month in a staging table, then `ALTER TABLE … REPLACE PARTITION … FROM staging` |
| BigQuery   | `MERGE`, or a load/query job with `WRITE_TRUNCATE` into one partition (`table$20261216`) |
| Redshift   | `DELETE` + `INSERT` from staging in one transaction, or `MERGE`                      |

## Q25. What is an UPSERT?

Insert the row if the key is new, update it if the key already exists – in one atomic statement. Typical use: the current-stock table fed by warehouse system updates.

```sql
INSERT INTO inventory (warehouse_id, product_id, on_hand_qty, reorder_level, updated_at)
VALUES (1, 3, 480, 100, '2026-12-16 09:00+05:30')
ON CONFLICT (warehouse_id, product_id) DO UPDATE
SET on_hand_qty   = EXCLUDED.on_hand_qty,
    reorder_level = EXCLUDED.reorder_level,
    updated_at    = EXCLUDED.updated_at
WHERE inventory.updated_at < EXCLUDED.updated_at;   -- never overwrite newer stock with an older message
```

- Needs a unique constraint / PK on the conflict columns; `EXCLUDED` is the incoming row.
- Send the **absolute** stock level, not `on_hand_qty + delta`: a retried message would add the delta twice. If the source only sends movements, store them in a ledger table with a unique movement id.
- PostgreSQL 15+ `MERGE` and the full explanation: [UPSERT in PostgreSQL](../IIDE_Lead_Interview_Prep.md#q11-upsert-in-postgresql--on-conflict-and-merge) · [INSERT vs UPDATE vs UPSERT vs MERGE](../Data_Engineering_ETL_Pipelines_Interview_QA.md#q11-insert-vs-update-vs-upsert-vs-merge).
- ClickHouse has no real upsert – see [Q35](#q35-how-do-you-handle-frequently-changing-data-in-an-analytical-database).

---

# 4. Analytical Databases – ClickHouse, BigQuery, Redshift (Q26–Q35)

## Q26. What is ClickHouse?

ClickHouse is an **open-source, column-oriented OLAP database** built for very fast aggregations (`SUM`, `COUNT`, `GROUP BY`) over billions of rows, often returning in under a second. It is used for real-time dashboards, event and log analytics, and observability. It runs self-hosted or as ClickHouse Cloud.

```sql
-- ClickHouse: sales fact table on the MergeTree engine
CREATE TABLE fact_sales
(
    order_date    Date,
    order_id      UInt64,
    line_no       UInt16,
    warehouse_id  UInt16,
    product_id    UInt32,
    customer_id   UInt64,
    channel       LowCardinality(String),   -- dictionary-encoded, ideal for few distinct values
    quantity      UInt32,
    net_amount    Decimal(12, 2),
    loaded_at     DateTime DEFAULT now()
)
ENGINE = MergeTree
PARTITION BY toYYYYMM(order_date)            -- one partition per month
ORDER BY (warehouse_id, product_id, order_date);  -- sort key = sparse primary index
```

| Concept                     | What it means                                                                                         |
| --------------------------- | ----------------------------------------------------------------------------------------------------- |
| **MergeTree family**        | The main table engines. Each `INSERT` writes an immutable, sorted, compressed **part**; background jobs **merge** parts into bigger ones |
| **`ORDER BY`**              | How rows are sorted on disk. It is also the **primary key** unless you set `PRIMARY KEY` separately   |
| **Sparse primary index**    | Stores the key of only the first row of every **granule** (8,192 rows by default), so it fits in memory and lets queries skip granules that can't match |
| **`PARTITION BY`**          | Groups parts by e.g. month. Used to skip whole months and to drop/replace old data cheaply. Keep it coarse (months, not customer ids) |
| **No enforced uniqueness**  | The primary key is **not unique**. Inserting the same order line twice gives two rows                  |
| **Other engines**           | `ReplacingMergeTree` (keep latest version of a key), `SummingMergeTree` / `AggregatingMergeTree` (pre-aggregated rollups), `Replicated*` (replication) |

**Choosing the `ORDER BY`:** put the columns you filter on most, usually lower-cardinality first (`warehouse_id`, then `product_id`, then date).

**Not built for:** OLTP – frequent single-row `UPDATE`/`DELETE`, many tiny inserts, strict transactions across tables, or enforced keys. Updates are "mutations" that rewrite parts in the background; insert in **batches** (thousands of rows or more per insert, or `async_insert`), because every insert creates a part and too many small parts cause the "too many parts" error.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, ClickHouse is an open-source columnar database designed for analytics. It is extremely fast at aggregations like sums and counts over billions of rows, which is why it is popular for real-time dashboards and event data.

Its main table engine is MergeTree. Every insert writes a sorted, compressed part, and background merges combine those parts. The `ORDER BY` key decides how data is sorted on disk and acts as a sparse primary index: it stores one entry per block of about eight thousand rows, so a query can skip blocks that can't match. `PARTITION BY`, usually by month, lets it skip whole months and drop old data cheaply.

The trade-off is that it is not an OLTP database. Keys are not unique, single-row updates and deletes are expensive, and you should insert in batches. So I would keep PostgreSQL as the system of record and use ClickHouse for the analytics.

</details>

## Q27. PostgreSQL vs ClickHouse

| Point                    | PostgreSQL                                          | ClickHouse                                                       |
| ------------------------ | --------------------------------------------------- | ---------------------------------------------------------------- |
| Type                     | Row-store OLTP (general-purpose)                    | Column-store OLAP                                                |
| Best at                  | Many small reads/writes, transactions, APIs         | Scans and aggregations over billions of rows                     |
| Storage                  | Whole row stored together                           | Each column stored and compressed separately                     |
| Indexes                  | B-tree, GIN, BRIN… point to individual rows          | Sparse primary index on the `ORDER BY` key + data-skipping indexes |
| Constraints              | PK, FK, UNIQUE, CHECK enforced                      | Not enforced; duplicates possible                                |
| Updates / deletes        | Cheap, row-level, transactional                     | Expensive; use ReplacingMergeTree, lightweight `DELETE`, partition replace |
| Inserts                  | Row by row is fine                                  | Batches only                                                     |
| Transactions             | Full ACID                                           | An insert of one block is atomic; no multi-table transactions    |
| Joins                    | Mature optimiser, any join shape                    | Good, but prefers denormalised wide tables and small right-hand tables |
| Typical speed on 1B rows | Minutes (or needs heavy tuning)                     | Seconds or less                                                  |
| Supply-chain role        | Orders, inventory, users – the system of record     | Dashboards on order lines, stock snapshots, scan/tracking events |

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, PostgreSQL and ClickHouse solve different problems, and in a supply-chain platform I would use both.

PostgreSQL is a row-store OLTP database. It is great for the application side: creating orders, updating stock, enforcing keys and constraints, and running transactions. It handles analytics fine up to a certain size, especially with indexes, partitions and materialized views.

ClickHouse is a column-store OLAP database. It reads only the columns a query needs, compresses them heavily and processes them in batches, so aggregations over billions of order lines or tracking events take seconds. But it doesn't enforce uniqueness, updates and deletes are expensive, and it needs batch inserts.

So the usual pattern is PostgreSQL as the system of record, with a pipeline or CDC copying data into ClickHouse for dashboards and heavy analytical queries.

</details>

## Q28. OLTP vs OLAP

**OLTP** runs the business (many small, fast reads and writes on current data – "create order", "reserve stock"); **OLAP** analyses the business (few, large read-only queries over history – "units sold by warehouse by week for two years"). OLTP is normalised and row-based (PostgreSQL, MySQL); OLAP is usually a star schema on a columnar store (ClickHouse, BigQuery, Redshift). Full answer: [OLTP vs OLAP](../Data_Architecture_Modelling_Interview_QA.md#q3-database-oltp-vs-data-warehouse-olap).

## Q29. Why does columnar storage help analytics?

```text
Row store (PostgreSQL)                  Column store (ClickHouse / BigQuery / Redshift)
-------------------------------------   ------------------------------------------------
[1001 | 2026-12-01 | WH1 | SKU-7 | 5]   order_id:   1001, 1002, 1003, ...
[1002 | 2026-12-01 | WH1 | SKU-2 | 3]   order_date: 2026-12-01, 2026-12-01, ...
[1003 | 2026-12-02 | WH2 | SKU-7 | 8]   warehouse:  WH1, WH1, WH2, ...
                                        quantity:   5, 3, 8, ...
```

Query: `SELECT warehouse, SUM(quantity) FROM sales GROUP BY warehouse` on a 40-column table.

| Reason                       | What happens                                                                                       |
| ---------------------------- | -------------------------------------------------------------------------------------------------- |
| **Reads only needed columns** | A row store reads all 40 columns of every row; a column store reads just 2 columns – often 10–20× less I/O |
| **Compression**              | Values in one column are similar (same warehouse repeated, dates in order), so they compress 5–10× or more with dictionary, run-length and delta encoding |
| **Vectorised execution**     | The engine processes a batch of thousands of values from one column per CPU instruction loop instead of one row at a time |
| **Data skipping**            | Min/max per block (zone maps, granules) lets the engine skip blocks that can't match the filter     |
| **Parallelism**              | Columns and blocks are split across CPU cores (and across nodes in MPP systems like Redshift/BigQuery) |

**The trade-off:** fetching or updating **one whole row** means touching every column file, so single-row lookups and updates are slow – that is why OLTP stays row-based.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, columnar storage stores each column separately instead of storing each row together, and analytical queries benefit for three reasons.

First, they usually touch only a few columns of a wide table, like warehouse and quantity. A column store reads only those columns, while a row store has to read every column of every row. Second, values in one column are similar, such as the same warehouse id repeated, so they compress very well, which means even less disk reading. Third, the engine can process a whole batch of values from one column at once, which is called vectorised execution, and it uses the CPU much more efficiently.

The trade-off is that reading or updating a single complete row is slow, because it is spread across many column files. That is why transactional systems stay row-based and analytics moves to columnar stores.

</details>

## Q30. How do you optimise queries on billions of rows?

The goal is always the same: **read less data**, then **compute less**.

| Technique                              | How                                                                                        |
| -------------------------------------- | ------------------------------------------------------------------------------------------ |
| **Partition pruning**                  | Always filter on the partition column (`order_date`) so only a few months are read. In BigQuery set `require_partition_filter` |
| **Sort key / clustering**              | Lead the ClickHouse `ORDER BY`, BigQuery `CLUSTER BY` or Redshift `SORTKEY` with the columns you filter on (warehouse, product) |
| **Select only needed columns**         | Never `SELECT *` – in BigQuery it directly multiplies the bill; `LIMIT` does not reduce bytes scanned |
| **Filter early**                       | Filter and aggregate before joining; push filters into subqueries; filter on bare columns   |
| **Pre-aggregate**                      | Materialized views / rollup tables at daily × warehouse × SKU level ([Q32](#q32-what-is-a-materialized-view)) – dashboards read thousands of rows instead of billions |
| **Approximate functions**              | `uniq()` in ClickHouse, `APPROX_COUNT_DISTINCT` in BigQuery, `APPROXIMATE COUNT(DISTINCT …)` in Redshift – ~1–2% error, far faster than exact distinct |
| **Join order**                         | ClickHouse's default hash join loads the **right-hand** table into memory, so put the small dimension on the right (or use a dictionary with `dictGet`); in Redshift, co-locate big joins with the same DISTKEY |
| **Denormalise**                        | Store `category_name`, `warehouse_region` in the fact (or a wide table) to avoid joins at query time |
| **Sampling**                           | For exploratory numbers, `SAMPLE 0.1` in ClickHouse (needs a `SAMPLE BY` key) or `TABLESAMPLE` in BigQuery |
| **Right data types**                   | `LowCardinality(String)`, small integer types, `Date` instead of strings – less to read and compare |
| **Batch the writes**                   | Large batch inserts, no row-by-row updates (they fragment data and trigger merges/vacuums)   |

```sql
-- ClickHouse: units and approximate distinct customers per warehouse for last month
SELECT warehouse_id,
       sum(quantity)     AS units,
       uniq(customer_id) AS approx_customers
FROM fact_sales
WHERE order_date >= toStartOfMonth(today() - INTERVAL 1 MONTH)   -- partition pruning
  AND order_date <  toStartOfMonth(today())
GROUP BY warehouse_id
ORDER BY units DESC;
```

```sql
-- ClickHouse: the big fact on the left, the small dimension on the right
SELECT p.category_name, sum(s.quantity) AS units
FROM fact_sales AS s
INNER JOIN dim_product AS p ON p.product_id = s.product_id
WHERE s.order_date >= today() - 30
GROUP BY p.category_name;
```

How a 100-million-row table is handled in PostgreSQL: [Scenario 5](../Data_Architecture_Modelling_Interview_QA.md#scenario-5-the-table-has-100-million-records--how-do-you-improve-performance).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, at billions of rows the only thing that really matters is reading less data, so I think about it in layers.

First the table design: partition by date so queries prune to a few months, and choose the sort key, like ClickHouse `ORDER BY` or BigQuery clustering, to match the most common filters, such as warehouse and product. Then the query itself: select only the needed columns, never `SELECT *`, filter on the partition column, and filter or aggregate before joining. In ClickHouse I keep the small dimension table on the right side of the join.

For dashboards I don't scan raw data at all. I build materialized views or rollup tables at daily, warehouse and SKU level. And where an exact answer isn't required, I use approximate functions like `uniq` or `APPROX_COUNT_DISTINCT`, or sampling. Finally I check the plan or bytes scanned to prove it worked.

</details>

## Q31. How does table partitioning work in analytical databases?

| Database   | Partitioning                                                                          | The "index" that does the fine-grained skipping                 |
| ---------- | ------------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| PostgreSQL | Declarative `PARTITION BY RANGE / LIST / HASH`, each partition is a real table        | B-tree / BRIN indexes                                           |
| ClickHouse | `PARTITION BY toYYYYMM(order_date)` – mainly for **data management** (drop, replace, TTL) and coarse pruning | `ORDER BY` key (sparse primary index) – the main speed tool |
| BigQuery   | `PARTITION BY` a DATE/TIMESTAMP column, ingestion time or integer range               | `CLUSTER BY` up to 4 columns                                    |
| Redshift   | **No user-defined partitions on local tables** (only on Spectrum external tables in S3) | `SORTKEY` + automatic zone maps (min/max per 1 MB block); `DISTKEY` spreads rows across nodes |
| Athena / S3 | Hive-style folders `s3://…/sales/order_date=2026-12-16/` registered in the Glue Catalog | File format (Parquet) statistics                                |

```sql
-- ClickHouse: monthly partitions + automatic deletion after 2 years
CREATE TABLE tracking_events
(
    event_time    DateTime,
    shipment_id   UInt64,
    warehouse_id  UInt16,
    event_type    LowCardinality(String)
)
ENGINE = MergeTree
PARTITION BY toYYYYMM(event_time)
ORDER BY (warehouse_id, event_type, event_time)
TTL event_time + INTERVAL 2 YEAR;

-- Remove a whole month instantly
ALTER TABLE tracking_events DROP PARTITION 202401;
```

```sql
-- BigQuery: partitioned by day, clustered, and every query must filter on the date
CREATE TABLE supply_chain.fact_sales
(
  order_id      INT64,
  line_no       INT64,
  order_date    DATE,
  warehouse_id  INT64,
  product_id    INT64,
  quantity      INT64,
  net_amount    NUMERIC
)
PARTITION BY order_date
CLUSTER BY warehouse_id, product_id
OPTIONS (require_partition_filter = TRUE);
```

```sql
-- Redshift: no partitions; distribute by the join key, sort by the filter columns
CREATE TABLE fact_sales
(
  order_id      BIGINT,
  line_no       SMALLINT,
  order_date    DATE NOT NULL,
  warehouse_id  INTEGER,
  product_id    INTEGER,
  quantity      INTEGER,
  net_amount    DECIMAL(12,2)
)
DISTSTYLE KEY
DISTKEY (product_id)
COMPOUND SORTKEY (order_date, warehouse_id);
```

**Rules of thumb:** partition by the column almost every query filters on (date); keep partitions coarse (ClickHouse: months, typically hundreds of partitions, not tens of thousands; tiny partitions hurt every engine); put the next filter columns in the sort/cluster key.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, partitioning in analytical databases has the same goal as in PostgreSQL, to skip data that the query doesn't need, but each engine does it a bit differently.

In ClickHouse I partition by month using `toYYYYMM` on the date. That helps prune months and makes it cheap to drop or replace old data, but the real speed comes from the `ORDER BY` sort key. In BigQuery I partition by the date column and cluster by up to four columns like warehouse and product, and I set `require_partition_filter` so nobody accidentally scans and pays for the whole table. Redshift has no user partitions on normal tables; instead I choose a sort key, usually the date, so zone maps can skip blocks, and a distribution key for joins.

In all of them I keep partitions coarse, because thousands of tiny partitions slow things down.

</details>

## Q32. What is a materialized view?

A materialized view stores the **result** of a query so dashboards read a small pre-computed table instead of raw data. The big difference is **how it stays up to date**.

| Database   | How it works                                                                                                   |
| ---------- | -------------------------------------------------------------------------------------------------------------- |
| PostgreSQL | Stores the query result; becomes stale until `REFRESH MATERIALIZED VIEW` (full recompute). `CONCURRENTLY` keeps it readable during refresh (needs a unique index) |
| ClickHouse | An **insert trigger**: each new block inserted into the source table is transformed and written into a **target table**, usually `SummingMergeTree` or `AggregatingMergeTree`. Existing data is not processed automatically – backfill with `INSERT … SELECT`. (Separate **refreshable** MVs re-run a query on a schedule.) |
| BigQuery   | Managed by BigQuery: refreshed automatically and incrementally, and queries on the base table can be rewritten to use it |
| Redshift   | Stored result; `REFRESH MATERIALIZED VIEW` (incremental where possible) or `AUTO REFRESH YES`                   |

```sql
-- PostgreSQL: daily sales per warehouse for the dashboard
CREATE MATERIALIZED VIEW mv_daily_warehouse_sales AS
SELECT o.order_date,
       o.warehouse_id,
       SUM(oi.quantity)                 AS units,
       SUM(oi.quantity * oi.unit_price) AS revenue
FROM orders o
JOIN order_items oi ON oi.order_id = o.order_id
WHERE o.status <> 'CANCELLED'
GROUP BY o.order_date, o.warehouse_id;

CREATE UNIQUE INDEX ON mv_daily_warehouse_sales (order_date, warehouse_id);

REFRESH MATERIALIZED VIEW CONCURRENTLY mv_daily_warehouse_sales;   -- e.g. every 15 min from a scheduler
```

```sql
-- ClickHouse: target table + materialized view that fills it on every insert
CREATE TABLE sales_daily
(
    order_date    Date,
    warehouse_id  UInt16,
    product_id    UInt32,
    units         UInt64,
    revenue       Decimal(38, 2)
)
ENGINE = SummingMergeTree
PARTITION BY toYYYYMM(order_date)
ORDER BY (warehouse_id, product_id, order_date);

CREATE MATERIALIZED VIEW mv_sales_daily TO sales_daily AS
SELECT order_date,
       warehouse_id,
       product_id,
       sum(quantity)   AS units,
       sum(net_amount) AS revenue
FROM fact_sales
GROUP BY order_date, warehouse_id, product_id;

-- Rows with the same key are summed only when parts merge, so ALWAYS re-aggregate when reading
SELECT warehouse_id, sum(units) AS units, sum(revenue) AS revenue
FROM sales_daily
WHERE order_date >= today() - 30
GROUP BY warehouse_id;
```

For values that can't simply be added (distinct counts, averages, quantiles) use `AggregatingMergeTree` with `uniqState(customer_id)` in the view and `uniqMerge(...)` when reading. Dashboards built on these: [08_Dashboards_Visualization_QA.md](08_Dashboards_Visualization_QA.md). Plain view vs materialized view: [View vs MV](../IIDE_Lead_Interview_Prep.md#q6-view-vs-materialized-view).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a materialized view stores the result of a query, so a dashboard can read a small pre-aggregated table instead of scanning raw order lines every time.

In PostgreSQL it is a stored snapshot. It becomes stale until I run `REFRESH MATERIALIZED VIEW`, which recomputes everything, so I schedule the refresh and use `CONCURRENTLY` with a unique index so readers aren't blocked.

In ClickHouse it works differently: it is like an insert trigger. Every new batch inserted into the source table is aggregated and written into a target table, often a `SummingMergeTree` or `AggregatingMergeTree`, so the rollup is always current without full refreshes. The catch is that rows are combined only during background merges, so I still use `sum` and `GROUP BY` when reading, and I backfill historical data separately.

BigQuery and Redshift also support materialized views with automatic or incremental refresh.

</details>

## Q33. Design an analytical database for sales and inventory

**Step 1 – business questions:** sales by warehouse/region/category over time; current and historical stock; **days of cover** (how many days the stock will last); stock-outs; supplier lead time and fill rate.

**Step 2 – choose the grain of each fact:**

| Table                       | Type      | Grain (one row = …)                                   | Measures                               |
| --------------------------- | --------- | ----------------------------------------------------- | -------------------------------------- |
| `fact_sales`                | Fact      | One order line                                        | quantity, net_amount, cost_amount      |
| `fact_inventory_snapshot`   | Fact (periodic snapshot) | One SKU per warehouse per day (end of day) | on_hand_qty, on_order_qty              |
| `fact_purchase_order_line`  | Fact      | One purchase-order line                               | ordered_qty, received_qty, dates       |
| `dim_date`                  | Dimension | One calendar day                                      | year, month, week, weekend flag        |
| `dim_product`               | Dimension | One SKU version (SCD Type 2)                          | sku, name, category, brand             |
| `dim_warehouse`             | Dimension | One warehouse                                         | name, city, region                     |
| `dim_customer`              | Dimension | One store / customer                                  | name, channel, city                    |
| `dim_supplier`              | Dimension | One supplier                                          | name, contracted lead time             |

**Step 3 – star schema (PostgreSQL version):**

```sql
CREATE TABLE dim_date (
    date_key     DATE PRIMARY KEY,          -- the date itself is a readable key
    year         SMALLINT NOT NULL,
    month        SMALLINT NOT NULL,
    iso_week     SMALLINT NOT NULL,
    day_of_week  SMALLINT NOT NULL,         -- 1 = Monday … 7 = Sunday
    is_weekend   BOOLEAN  NOT NULL
);

CREATE TABLE dim_product (
    product_key    SERIAL PRIMARY KEY,      -- surrogate key
    product_id     INT          NOT NULL,   -- business key from the source system
    sku            VARCHAR(30)  NOT NULL,
    product_name   VARCHAR(200) NOT NULL,
    category_name  VARCHAR(100) NOT NULL,   -- denormalised: no separate category table
    brand          VARCHAR(100),
    valid_from     DATE    NOT NULL,
    valid_to       DATE    NOT NULL DEFAULT '9999-12-31',
    is_current     BOOLEAN NOT NULL DEFAULT TRUE
);

CREATE TABLE dim_warehouse (
    warehouse_key   SERIAL PRIMARY KEY,
    warehouse_id    INT          NOT NULL UNIQUE,
    warehouse_name  VARCHAR(100) NOT NULL,
    city            VARCHAR(100) NOT NULL,
    region          VARCHAR(50)  NOT NULL
);

CREATE TABLE dim_customer (
    customer_key   SERIAL PRIMARY KEY,
    customer_id    INT          NOT NULL UNIQUE,
    customer_name  VARCHAR(200) NOT NULL,
    channel        VARCHAR(30)  NOT NULL,   -- RETAIL_STORE, ECOMMERCE, DISTRIBUTOR
    city           VARCHAR(100)
);

CREATE TABLE dim_supplier (
    supplier_key    SERIAL PRIMARY KEY,
    supplier_id     INT          NOT NULL UNIQUE,
    supplier_name   VARCHAR(200) NOT NULL,
    lead_time_days  SMALLINT                 -- contracted lead time
);

-- Grain: one row per order line
CREATE TABLE fact_sales (
    order_id       BIGINT        NOT NULL,
    line_no        SMALLINT      NOT NULL,
    date_key       DATE          NOT NULL REFERENCES dim_date (date_key),
    product_key    INT           NOT NULL REFERENCES dim_product (product_key),
    warehouse_key  INT           NOT NULL REFERENCES dim_warehouse (warehouse_key),
    customer_key   INT           NOT NULL REFERENCES dim_customer (customer_key),
    quantity       INT           NOT NULL,
    net_amount     NUMERIC(12,2) NOT NULL,
    cost_amount    NUMERIC(12,2) NOT NULL,
    PRIMARY KEY (order_id, line_no)
);

-- Grain: one row per SKU per warehouse per day (end-of-day stock)
CREATE TABLE fact_inventory_snapshot (
    date_key       DATE NOT NULL REFERENCES dim_date (date_key),
    product_key    INT  NOT NULL REFERENCES dim_product (product_key),
    warehouse_key  INT  NOT NULL REFERENCES dim_warehouse (warehouse_key),
    on_hand_qty    INT  NOT NULL,
    on_order_qty   INT  NOT NULL DEFAULT 0,
    PRIMARY KEY (date_key, product_key, warehouse_key)
);

-- Grain: one row per purchase-order line (inbound from suppliers)
CREATE TABLE fact_purchase_order_line (
    po_id              BIGINT   NOT NULL,
    line_no            SMALLINT NOT NULL,
    order_date_key     DATE     NOT NULL REFERENCES dim_date (date_key),
    received_date_key  DATE     REFERENCES dim_date (date_key),     -- NULL until received
    product_key        INT      NOT NULL REFERENCES dim_product (product_key),
    warehouse_key      INT      NOT NULL REFERENCES dim_warehouse (warehouse_key),
    supplier_key       INT      NOT NULL REFERENCES dim_supplier (supplier_key),
    ordered_qty        INT      NOT NULL,
    received_qty       INT      NOT NULL DEFAULT 0,
    PRIMARY KEY (po_id, line_no)
);
```

At real scale, partition `fact_sales` and `fact_inventory_snapshot` by month on `date_key`, and many warehouses drop or don't enforce the fact-table foreign keys to load faster (the pipeline checks them instead).

**Step 4 – analytical queries:**

```sql
-- 1. Monthly sales and gross margin by warehouse region
SELECT w.region,
       DATE_TRUNC('month', f.date_key)::date                AS month,
       SUM(f.quantity)                                      AS units,
       SUM(f.net_amount)                                    AS revenue,
       ROUND(100 * SUM(f.net_amount - f.cost_amount)
                 / NULLIF(SUM(f.net_amount), 0), 1)         AS margin_pct
FROM fact_sales f
JOIN dim_warehouse w ON w.warehouse_key = f.warehouse_key
GROUP BY w.region, DATE_TRUNC('month', f.date_key)
ORDER BY w.region, month;

-- 2. Days of cover = latest on-hand stock / average daily units sold in the last 28 days
WITH last_day AS (
    SELECT MAX(date_key) AS d FROM fact_inventory_snapshot
),
stock AS (
    SELECT s.product_key, s.warehouse_key, s.on_hand_qty
    FROM fact_inventory_snapshot s
    JOIN last_day ld ON s.date_key = ld.d
),
demand AS (
    SELECT f.product_key, f.warehouse_key, SUM(f.quantity) / 28.0 AS avg_daily_units
    FROM fact_sales f
    JOIN last_day ld ON f.date_key > ld.d - 28 AND f.date_key <= ld.d
    GROUP BY f.product_key, f.warehouse_key
)
SELECT p.sku,
       w.warehouse_name,
       st.on_hand_qty,
       ROUND(d.avg_daily_units, 2)                               AS avg_daily_units,
       ROUND(st.on_hand_qty / NULLIF(d.avg_daily_units, 0), 1)   AS days_of_cover
FROM stock st
JOIN dim_product p   ON p.product_key   = st.product_key
JOIN dim_warehouse w ON w.warehouse_key = st.warehouse_key
LEFT JOIN demand d   ON d.product_key   = st.product_key
                    AND d.warehouse_key = st.warehouse_key
ORDER BY days_of_cover NULLS LAST;                 -- most at-risk SKUs first

-- 3. Supplier performance: average actual lead time and fill rate
SELECT su.supplier_name,
       su.lead_time_days                                              AS contracted_days,
       ROUND(AVG(po.received_date_key - po.order_date_key), 1)        AS avg_actual_days,
       ROUND(100.0 * SUM(po.received_qty) / SUM(po.ordered_qty), 1)   AS fill_rate_pct
FROM fact_purchase_order_line po
JOIN dim_supplier su ON su.supplier_key = po.supplier_key
WHERE po.received_date_key IS NOT NULL
GROUP BY su.supplier_name, su.lead_time_days
ORDER BY avg_actual_days DESC;
```

A `NULL` days-of-cover means no sales in 28 days – stock that isn't moving, which is its own alert (dead stock).

**Step 5 – the same facts in ClickHouse:** fewer joins, so frequently used attributes are copied into the fact (or looked up with dictionaries), and the inventory snapshot uses `ReplacingMergeTree` so a re-loaded day replaces the old rows. `fact_sales` is as in [Q26](#q26-what-is-clickhouse).

```sql
-- ClickHouse: daily stock snapshot; re-loading a day keeps only the newest version
CREATE TABLE fact_inventory_snapshot
(
    snapshot_date  Date,
    warehouse_id   UInt16,
    product_id     UInt32,
    region         LowCardinality(String),     -- denormalised from dim_warehouse
    category_name  LowCardinality(String),     -- denormalised from dim_product
    on_hand_qty    Int32,
    on_order_qty   Int32,
    loaded_at      DateTime
)
ENGINE = ReplacingMergeTree(loaded_at)
PARTITION BY toYYYYMM(snapshot_date)
ORDER BY (warehouse_id, product_id, snapshot_date);
```

**Step 6 – serving:** daily rollups via materialized views ([Q32](#q32-what-is-a-materialized-view)) for dashboards; history kept with SCD Type 2 on `dim_product` ([SCD](../Data_Architecture_Modelling_Interview_QA.md#e-slowly-changing-dimensions-scd)). Domain metrics (fill rate, OTIF, days of cover): [10_Supply_Chain_Domain_QA.md](10_Supply_Chain_Domain_QA.md).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, I would start from the business questions: sales by warehouse and category, stock levels over time, days of cover, and supplier performance. Then I would build a star schema.

The most important decision is the grain. For sales, one row per order line. For inventory, a periodic snapshot with one row per SKU, per warehouse, per day, because stock is a level, not an event, and the business asks "what was the stock on the first of the month". A third fact holds purchase-order lines for supplier lead time and fill rate. Around them I would have date, product, warehouse, customer and supplier dimensions, with SCD Type 2 on product so category changes keep history.

Then days of cover is simply the latest on-hand quantity divided by the average daily sales of the last four weeks. Physically, I partition facts by month and, in ClickHouse, sort by warehouse, product and date, with materialized-view rollups for the dashboards.

</details>

## Q34. When would you choose Redshift (or BigQuery) over PostgreSQL?

**Stay on PostgreSQL** while the analytical data is in the gigabytes to low terabytes, queries are mostly selective (indexes help), concurrency is modest, and you want one system to run. Add read replicas, partitions and materialized views first.

**Move to a warehouse** when most queries scan and aggregate large parts of the data, data is in the terabytes and growing, many BI users run heavy reports at the same time, or analytics is slowing down the application database.

| Choose…        | When                                                                                                       | Key features                                                    |
| -------------- | ---------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| **Redshift**   | On AWS; data already in S3 / RDS / Aurora; steady BI workload; team knows SQL/PostgreSQL                    | Columnar, **MPP** (leader + compute nodes); provisioned RA3 clusters or **Redshift Serverless**; `DISTKEY` / `SORTKEY`; Spectrum queries S3; zero-ETL from Aurora/RDS; PostgreSQL-like SQL |
| **BigQuery**   | On GCP; spiky or unpredictable workloads; no capacity to manage servers                                    | **Serverless** – no clusters; pay **per bytes scanned** (on-demand) or buy slots; partition + cluster; very large scale |
| **ClickHouse** | Sub-second, high-concurrency dashboards on huge event/fact tables; real-time ingestion; cost-sensitive     | Open source, self-host or Cloud; MergeTree; materialized-view rollups |
| **Athena**     | Ad-hoc SQL on files in S3, low and occasional usage                                                        | Serverless, pay per TB scanned, reads Parquet with Glue Catalog |

**Redshift design basics:** `DISTSTYLE KEY` on the big join column (e.g. `product_id`) so joined rows sit on the same node; `DISTSTYLE ALL` for small dimensions (a copy on every node); `SORTKEY` on the date for zone-map skipping; `AUTO` is fine to start. Keys are **informational, not enforced**, so the pipeline must prevent duplicates.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, PostgreSQL is the right default while the data and the workload are moderate. With good indexes, partitions, a read replica and materialized views it handles a lot of reporting.

I would move analytics to Redshift when queries mostly scan and aggregate large volumes, data is in terabytes, many BI users run heavy reports at the same time, or reporting starts slowing down the application database. Redshift is columnar and massively parallel, it fits naturally with S3, Glue and RDS on AWS, and its SQL is close to PostgreSQL. I would design it with a distribution key for big joins, `DISTSTYLE ALL` for small dimensions and a sort key on the date.

If the company is on Google Cloud, or the workload is spiky and nobody wants to manage clusters, BigQuery fits better: it is serverless and you pay for bytes scanned, so partitioning and clustering directly control cost.

</details>

## Q35. How do you handle frequently changing data in an analytical database?

Analytical stores are built for **append, not update**. Order statuses, stock levels and shipment ETAs change all the time, so you pick a pattern instead of running row-by-row `UPDATE`s.

| Pattern                        | How                                                                                   | Good for                                         |
| ------------------------------ | ------------------------------------------------------------------------------------- | ------------------------------------------------ |
| **Append-only events**         | Insert every change as a new row with a timestamp; derive "latest" at query time      | Order status history, stock movements, tracking events |
| **Current-state table**        | Keep one row per key: ClickHouse `ReplacingMergeTree`; BigQuery/Redshift `MERGE` from staging | "Status / stock right now" dashboards and APIs |
| **Periodic snapshot**          | Insert the full state once a day into a new partition, never update it               | Inventory levels, open purchase orders           |
| **Partition overwrite**        | Rebuild a whole day/month and swap it in                                              | Late corrections inside a bounded window         |

**ClickHouse – `ReplacingMergeTree` with a version column:**

```sql
-- ClickHouse: latest state of each order; newer version wins, is_deleted = 1 removes it
CREATE TABLE orders_current
(
    order_id      UInt64,
    order_date    Date,
    warehouse_id  UInt16,
    status        LowCardinality(String),
    total_amount  Decimal(12, 2),
    version       UInt64,                 -- e.g. source updated_at in milliseconds
    is_deleted    UInt8 DEFAULT 0
)
ENGINE = ReplacingMergeTree(version, is_deleted)
PARTITION BY toYYYYMM(order_date)
ORDER BY order_id;

-- Every change is just another INSERT (in batches)
INSERT INTO orders_current VALUES
    (1001, '2026-12-14', 3, 'SHIPPED', 2500.00, 1797206400000, 0);

-- Duplicates disappear only when parts merge (at an unknown time), so either…
-- (a) FINAL: de-duplicate at read time
SELECT status, count() AS orders
FROM orders_current FINAL
WHERE order_date >= '2026-12-01'
GROUP BY status;

-- (b) argMax: pick the value with the highest version per key
SELECT order_id,
       argMax(status, version) AS status
FROM orders_current
GROUP BY order_id
HAVING argMax(is_deleted, version) = 0;
```

Rules: the **`ORDER BY` key is the dedup key**, and duplicates only collapse **inside one partition**, so the partition column (here `order_date`) must never change for a key.

**Other ClickHouse tools:**

| Tool                              | Use                                                                                          |
| --------------------------------- | -------------------------------------------------------------------------------------------- |
| Lightweight `DELETE FROM t WHERE …` | Rows are hidden immediately and physically removed at later merges – fine for occasional deletes (e.g. GDPR) |
| `ALTER TABLE … UPDATE / DELETE`   | "Mutations": rewrite whole parts in the background – only for rare bulk fixes. (Recent versions also add a lighter `UPDATE … SET`, but the patterns above remain the standard design.) |
| `ALTER TABLE … REPLACE PARTITION … FROM staging` | Re-load a full day/month atomically                                              |
| Batch inserts / `async_insert`    | Never insert row by row                                                                      |

**BigQuery / Redshift – `MERGE` from a staging table:** load the changed rows (from CDC or the incremental extract) into staging, keep only the latest row per key, then merge in one statement.

```sql
-- BigQuery (Redshift MERGE is similar, but has no extra AND condition: filter in staging instead)
MERGE supply_chain.inventory_current T
USING supply_chain.stg_inventory S
ON  T.warehouse_id = S.warehouse_id
AND T.product_id   = S.product_id
WHEN MATCHED AND S.updated_at > T.updated_at THEN
  UPDATE SET on_hand_qty = S.on_hand_qty,
             updated_at  = S.updated_at
WHEN NOT MATCHED THEN
  INSERT (warehouse_id, product_id, on_hand_qty, updated_at)
  VALUES (S.warehouse_id, S.product_id, S.on_hand_qty, S.updated_at);
```

Run merges in **batches** (every few minutes), not per event: each DML rewrites storage blocks, and Redshift then needs `VACUUM`. In Redshift the classic alternative is `DELETE … USING staging` + `INSERT` inside one transaction.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, analytical databases are built for appending data, not for frequent row updates, so I design around that instead of firing single-row updates.

First I separate history from current state. Changes like order status updates are inserted as new rows with a timestamp, and for stock I take a daily snapshot into a new partition. When the business needs "current status", I keep a current-state table.

In ClickHouse that table is a `ReplacingMergeTree` with a version column. Every change is just an insert, and the newest version wins. Because duplicates are removed only during background merges, I read with `FINAL` or use `argMax` by version. For occasional deletes I use lightweight `DELETE`, and to reload a whole day I replace the partition.

In BigQuery or Redshift I load changes into a staging table, keep the latest row per key, and run a `MERGE` every few minutes in batches.

</details>

---

# 5. PostgreSQL vs ClickHouse vs BigQuery vs Redshift

| Point                   | PostgreSQL                                  | ClickHouse                                           | BigQuery                                            | Redshift                                               |
| ----------------------- | ------------------------------------------- | ---------------------------------------------------- | --------------------------------------------------- | ------------------------------------------------------ |
| Type                    | Row-store OLTP, general purpose             | Column-store OLAP                                    | Serverless columnar warehouse                       | Columnar MPP warehouse                                 |
| Runs as                 | Self-managed, RDS, Aurora                   | Self-hosted or ClickHouse Cloud                      | Fully managed on Google Cloud                       | Managed on AWS: provisioned (RA3) or Serverless        |
| Sweet spot              | GBs to low TBs; transactions; APIs          | Billions of rows, sub-second dashboards, events      | TBs–PBs, ad-hoc and enterprise BI                   | TBs–PBs, BI on AWS                                     |
| You pay for             | The instance                                | Servers, or Cloud compute + storage                  | Bytes scanned (on-demand) or slot capacity + storage | Node-hours or RPU-hours (Serverless) + storage        |
| Speed-up tools          | B-tree/GIN/BRIN indexes, partitions          | `ORDER BY` sparse index, partitions, skip indexes, projections | Partitioning, clustering, BI Engine        | `SORTKEY` (zone maps), `DISTKEY`, automatic tuning    |
| Partitioning            | `RANGE` / `LIST` / `HASH`                   | `PARTITION BY` expression (e.g. `toYYYYMM`)          | Date/timestamp, ingestion time, integer range       | None on local tables (Spectrum external tables only)   |
| Keys / constraints      | Enforced                                    | Not enforced                                         | PK/FK allowed but `NOT ENFORCED`                    | Informational only                                     |
| Updates / deletes       | Cheap, row-level                            | Expensive; ReplacingMergeTree, lightweight `DELETE`  | DML and `MERGE`, best in batches                    | DML and `MERGE` in batches; `VACUUM` afterwards        |
| Upsert                  | `ON CONFLICT`, `MERGE`                      | `ReplacingMergeTree` (eventual)                      | `MERGE`                                             | `MERGE` or delete + insert from staging                |
| Materialized views      | Stored result + manual `REFRESH`            | Insert trigger into a target table; refreshable MVs  | Automatic, incremental                              | `REFRESH` or `AUTO REFRESH YES`                        |
| Approx. distinct        | Extension needed (`hll`)                    | `uniq()`                                             | `APPROX_COUNT_DISTINCT`                             | `APPROXIMATE COUNT(DISTINCT …)`                        |
| Transactions            | Full ACID                                   | Atomic per insert block; no multi-table transactions | Multi-statement transactions                        | ACID transactions                                      |
| Supply-chain role       | Orders, inventory, users – system of record | Real-time ops dashboards, tracking/scan events       | Company warehouse on GCP                            | Company warehouse on AWS                               |

**One-line answer:** *PostgreSQL runs the operations; ClickHouse makes big dashboards instant; BigQuery is a serverless warehouse where you pay for what you scan; Redshift is the AWS warehouse you tune with distribution and sort keys.*

---

# 6. Quick Revision – Cheat Sheet

| Topic                          | Remember this                                                                                     |
| ------------------------------ | ------------------------------------------------------------------------------------------------- |
| WHERE vs HAVING                | Rows before grouping vs groups after aggregation                                                  |
| JOINs                          | INNER = matches; LEFT = all left; FULL = all both; anti-join = `LEFT JOIN … IS NULL` or `NOT EXISTS` |
| UNION vs UNION ALL             | `UNION` de-duplicates (slower); default to `UNION ALL`                                            |
| Window functions               | Calculate across rows without collapsing them: `f() OVER (PARTITION BY … ORDER BY … ROWS …)`       |
| ROW_NUMBER / RANK / DENSE_RANK | 1,2,3,4 · 1,2,2,4 · 1,2,2,3                                                                       |
| Duplicates                     | Find: `GROUP BY key HAVING COUNT(*) > 1`; delete: `ROW_NUMBER() > 1` (or `ctid`); big tables: rebuild + swap |
| Last 3 months                  | `order_date >= CURRENT_DATE - INTERVAL '3 months'`, `EXISTS`, keep the column bare                 |
| Running total                  | `SUM(x) OVER (PARTITION BY … ORDER BY date ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)`      |
| Top N per group                | `DENSE_RANK() OVER (PARTITION BY category ORDER BY revenue DESC) <= 3`; `QUALIFY`; ClickHouse `LIMIT 3 BY` |
| Slow query                     | Blocked or slow? → `EXPLAIN (ANALYZE, BUFFERS)` → estimates vs actual → fix one thing → verify → monitor |
| Partition vs index             | Index finds few rows; partition skips whole chunks; use both                                      |
| Incremental load               | Watermark for new rows; delete + reload a recent window (or replace partition) for late changes    |
| UPSERT                         | `ON CONFLICT (key) DO UPDATE … WHERE old.updated_at < EXCLUDED.updated_at`                        |
| ClickHouse                     | Open-source columnar OLAP; MergeTree parts + merges; `ORDER BY` = sparse primary index; `PARTITION BY toYYYYMM`; not unique; batch inserts |
| Columnar                       | Read only needed columns + compression + vectorised execution + data skipping                     |
| Billions of rows               | Prune partitions, sort/cluster key, no `SELECT *`, pre-aggregate, approximate functions, small table on the right |
| Materialized view              | PostgreSQL: stored result + `REFRESH`; ClickHouse: insert trigger into Summing/AggregatingMergeTree, re-aggregate on read |
| Star schema for supply chain   | `fact_sales` (order line), `fact_inventory_snapshot` (SKU × warehouse × day), `fact_purchase_order_line`; dims: date, product, warehouse, customer, supplier |
| Days of cover                  | Latest on-hand ÷ average daily units sold (last 28 days)                                          |
| Redshift                       | AWS, MPP, columnar; `DISTKEY` for joins, `SORTKEY` for filters, `DISTSTYLE ALL` for small dims; no user partitions; keys not enforced |
| BigQuery                       | Serverless; pay per bytes scanned; `PARTITION BY` date + `CLUSTER BY`; `require_partition_filter` |
| Changing data                  | Append events + current-state table; ClickHouse `ReplacingMergeTree(version)` + `FINAL`/`argMax`; BigQuery/Redshift `MERGE` from staging in batches |
