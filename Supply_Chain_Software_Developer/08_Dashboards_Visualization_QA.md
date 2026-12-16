# Dashboards & Data Visualisation – Software Developer (Supply Chain Analytics) Interview Q&A

Simple, interview-ready answers on building analytics dashboards (Chart.js, D3.js) on top of Python backend APIs, with supply-chain examples like inventory levels, shortages and excess stock.

**Running example:** a retailer has several warehouses (Delhi, Mumbai, Chennai). The planning team wants a web dashboard that shows stock by warehouse, items at risk of stockout and items with too much stock. Data sits in a SQL database, a **FastAPI** backend serves aggregated JSON, and the browser draws charts with **Chart.js** (or D3.js).

> Topics already covered elsewhere are **linked, not repeated**:
> [Reporting_BI_Interview_QA.md](../Reporting_BI_Interview_QA.md) (KPIs, dashboard vs report, Power BI performance, scheduled refresh, RLS),
> [04_REST_API_Integration_QA.md](04_REST_API_Integration_QA.md) and [05_FastAPI_Backend_QA.md](05_FastAPI_Backend_QA.md) (API design, FastAPI details),
> [02_SQL_Analytical_Databases_QA.md](02_SQL_Analytical_Databases_QA.md) (indexes, aggregation, materialized views),
> [10_Supply_Chain_Domain_QA.md](10_Supply_Chain_Domain_QA.md) (safety stock, reorder point, days of cover formulas).

## Table of Contents

1. [Charting Libraries and Chart Choice](#1-charting-libraries-and-chart-choice)
2. [Connecting Dashboards to Backend APIs](#2-connecting-dashboards-to-backend-apis)
3. [Large Data, Performance and Missing Data](#3-large-data-performance-and-missing-data)
4. [Supply Chain Dashboards](#4-supply-chain-dashboards)
5. [Scenario – Build an Inventory Dashboard from Backend APIs](#5-scenario--build-an-inventory-dashboard-from-backend-apis)
6. [Explaining Your Experience](#6-explaining-your-experience)
7. [Quick Revision – Cheat Sheet](#7-quick-revision--cheat-sheet)

---

# 1. Charting Libraries and Chart Choice

## Q1. D3.js vs Chart.js – what is the difference and when do you choose each?

**Answer:** **Chart.js** gives you ready-made charts from a simple config object. **D3.js** is a low-level toolkit: it binds data to SVG elements and you draw the chart yourself.

| Point                  | Chart.js                                           | D3.js                                                       |
| ---------------------- | -------------------------------------------------- | ----------------------------------------------------------- |
| Level of abstraction   | High – pick a chart type, pass data + options      | Low – scales, axes, shapes, data joins built by you         |
| Effort                 | A chart in ~20 lines                               | Much more code for the same bar chart                       |
| Customisation          | Good within its chart types (plus plugins)         | Unlimited – any custom visual you can imagine               |
| Rendering              | **Canvas** (fast for many points, not DOM elements) | Usually **SVG** (each mark is a DOM element; can use canvas) |
| Interactivity          | Built-in tooltips, legend toggle, responsive       | You code it (zoom, brush, drag, transitions)                |
| Learning curve         | Easy                                               | Steep                                                       |
| Choose when            | Standard line/bar/pie dashboards, quick delivery   | Custom visuals: network graphs of DCs and stores, Sankey flows, maps, unusual layouts |

**Other tools in one line each:**

- **Plotly** – high-level interactive charts in Python *and* JavaScript; WebGL mode for large scatter plots.
- **Apache ECharts** – high-level like Chart.js but with more built-in types (heatmap, map, graph, Sankey) and good large-data support.
- **Power BI / Tableau** – no-code BI tools; best for internal business reporting, less control over a custom web app.

**Rule of thumb:** start with Chart.js (or ECharts) for standard dashboards; use D3 only when a chart type doesn't exist in a library.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, Chart.js and D3.js solve different problems. Chart.js is a high-level library: I choose a chart type like bar or line, pass the data and options, and I get a responsive chart with tooltips and legends out of the box. It draws on a canvas, so it handles a lot of points well.

D3.js is a low-level toolkit. It binds data to SVG elements and I build the scales, axes and shapes myself. It takes more effort, but I can build any custom visual, like a network graph of warehouses and stores or a flow diagram.

So for a standard KPI dashboard I would pick Chart.js because delivery is fast and maintenance is easy, and I would reach for D3 only when the chart I need doesn't exist in a library.

</details>

---

## Q2. Line, bar, pie and heatmap – when do you use each?

| Chart       | Use it for                                         | Supply chain example                                  | Avoid when                                   |
| ----------- | -------------------------------------------------- | ----------------------------------------------------- | -------------------------------------------- |
| **Line**    | Trend over time                                    | Daily stock level, weekly demand vs forecast          | Categories with no order (warehouses)        |
| **Bar**     | Comparing categories                               | On-hand stock per warehouse, top 10 SKUs by stockouts | Very long time series (use a line)           |
| **Pie / doughnut** | Parts of a whole, **only 2–5 parts**        | Share of inventory value by ABC class (A/B/C)         | Many slices, or comparing similar values     |
| **Heatmap** | Two categories + one value shown as colour         | SKU × warehouse coloured by days of cover             | Exact values matter more than the pattern    |

**Easy line to remember:** *Line = time, bar = compare, pie = share (few parts), heatmap = pattern across two dimensions.*

**Note:** Chart.js has no built-in heatmap – use the `chartjs-chart-matrix` plugin, ECharts, Plotly or D3.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the chart type should match the question the user is asking.

If the question is about change over time, like daily stock level or demand versus forecast, I use a line chart. If the question is comparing categories, like stock on hand in each warehouse, I use a bar chart. A pie chart is only for a few parts of a whole, like the share of inventory value in A, B and C items; with many slices it becomes unreadable, so I switch to a bar chart.

A heatmap is useful when I have two dimensions and want to see a pattern, for example SKUs against warehouses coloured by days of cover, so the planner can spot red cells immediately.

</details>

---

# 2. Connecting Dashboards to Backend APIs

## Q1. How do you connect a dashboard to a backend API?

**Answer:** The flow is:

```
SQL database → FastAPI endpoint (runs an aggregated query, returns small JSON)
             → browser fetch() → Chart.js draws the chart
```

1. Backend does the heavy work: **filter + GROUP BY in SQL**, return only what the chart needs.
2. Return JSON in a **chart-friendly shape** (labels + values).
3. Enable **CORS** if the dashboard is served from a different origin (domain/port) than the API – otherwise the browser blocks the call.
4. Frontend calls the API with `fetch()`, checks the status, and passes the data to the chart.

**Backend – FastAPI endpoint:**

```python
from fastapi import FastAPI, Query
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI()
app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:5500"],  # where the dashboard is served from
    allow_methods=["GET"],
)

# In a real app this comes from SQL:
# SELECT warehouse, SUM(on_hand) AS on_hand, SUM(reorder_point) AS reorder_point
# FROM inventory GROUP BY warehouse
STOCK = [
    {"warehouse": "Delhi", "on_hand": 1200, "reorder_point": 800},
    {"warehouse": "Mumbai", "on_hand": 450, "reorder_point": 600},
    {"warehouse": "Chennai", "on_hand": 900, "reorder_point": 700},
]

@app.get("/api/inventory/by-warehouse")
def inventory_by_warehouse(min_on_hand: int = Query(0, ge=0)):
    rows = [r for r in STOCK if r["on_hand"] >= min_on_hand]
    return {
        "labels": [r["warehouse"] for r in rows],
        "on_hand": [r["on_hand"] for r in rows],
        "reorder_point": [r["reorder_point"] for r in rows],
    }
```

**Frontend – HTML + Chart.js (bar for stock, line for reorder point):**

```html
<canvas id="stockChart"></canvas>
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
<script>
async function loadChart() {
  const res = await fetch("http://localhost:8000/api/inventory/by-warehouse");
  if (!res.ok) throw new Error(`API error ${res.status}`);
  const data = await res.json();

  new Chart(document.getElementById("stockChart"), {
    type: "bar",
    data: {
      labels: data.labels,
      datasets: [
        { label: "On hand", data: data.on_hand },
        { label: "Reorder point", data: data.reorder_point, type: "line" },
      ],
    },
    options: { responsive: true, scales: { y: { beginAtZero: true } } },
  });
}

loadChart().catch((err) => console.error(err));
</script>
```

**What is CORS (one line)?** The browser only lets a page call another origin if that server replies with `Access-Control-Allow-Origin` for the page's origin. List exact origins in production – avoid `"*"` for private APIs.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the key idea is that the backend does the heavy work and the browser only draws.

In the backend, I would write a FastAPI endpoint that runs an aggregated SQL query, for example total stock and reorder point per warehouse, and returns a small JSON in a chart-friendly shape, with labels and values. If the dashboard runs on a different domain or port, I enable CORS for that exact origin, otherwise the browser blocks the call.

In the frontend, I call the endpoint with `fetch()`, check that the response is OK, and pass the labels and values to Chart.js. I have done the same thing in Python with Plotly and in Power BI, so the principle is the same, just in JavaScript.

</details>

---

## Q2. How do you implement filters (warehouse, date range, category)?

**Answer:** Filters become **query parameters** on the API, and the **database** does the filtering.

```
GET /api/inventory/daily?warehouse=Delhi&start=2026-11-01&end=2026-11-30
```

| Practice                      | Why                                                                 |
| ----------------------------- | ------------------------------------------------------------------- |
| **Server-side filtering**     | Send only the filtered, aggregated rows – not everything            |
| **Validate parameters**       | FastAPI types (`date`, `int`, enums) reject bad input with 422      |
| **Parameterised SQL**         | `WHERE warehouse = :warehouse` – never build SQL with string concatenation (SQL injection) |
| **Debounce** text/slider input | Wait ~300 ms after the user stops typing before calling the API    |
| **Filter state in the URL**   | `?warehouse=Delhi` – page can be bookmarked and shared              |
| **Dropdown values from the API** | `/api/warehouses` – options always match the data              |
| **Security**                  | Users only see warehouses they're allowed to (row-level security in the API) |

**Debounce + URL state (JavaScript):**

```javascript
function debounce(fn, waitMs) {
  let timer;
  return (...args) => {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), waitMs);
  };
}

const onFilterChange = debounce(() => {
  const params = new URLSearchParams({ warehouse: warehouseSelect.value, start: startDate.value });
  history.replaceState(null, "", `?${params}`); // keep filters in the URL
  loadChart(params); // calls /api/inventory/daily?warehouse=...&start=...
}, 300);
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, filters on a dashboard should be applied on the server, not in the browser.

Each filter, like warehouse or date range, becomes a query parameter on the API. FastAPI validates the types, and the SQL uses parameters, not string concatenation, so it's safe from SQL injection. The database filters and aggregates, so only a small result comes back.

On the frontend, I debounce fast-changing inputs like a search box, so we call the API once after the user stops typing instead of on every key press. I also keep the filter values in the URL, so a planner can bookmark or share the exact view. And if users should only see their own warehouses, I enforce that in the API, not just in the UI.

</details>

---

## Q3. How do you auto-refresh a dashboard?

**Answer:** Pick the approach based on **how fresh the data really needs to be**.

| Approach                   | How it works                                                  | Use when                                        |
| -------------------------- | ------------------------------------------------------------- | ----------------------------------------------- |
| **Polling**                | `setInterval` calls the API every N minutes                   | Data changes every few minutes/hours (most dashboards) |
| **Polling + ETag**         | Server returns `ETag`; browser sends `If-None-Match`; server replies **304 Not Modified** if nothing changed | Same, but cheaper – no body sent when data is unchanged |
| **Server-Sent Events (SSE)** | Server pushes updates over one open HTTP connection         | Live one-way feeds (shipment status)            |
| **WebSockets**             | Two-way open connection                                       | Real-time, two-way (live tracking, collaboration) |

**Other good practices:**

- Match the interval to the **pipeline schedule** – if inventory loads hourly, polling every 10 seconds is wasted load.
- **Invalidate the API cache** when the pipeline finishes a load, so the next call gets new data.
- Always show **"Last updated: 16-Dec 10:00"** (time of the last successful data load, not the page load time).
- Pause polling when the browser tab is hidden (`document.visibilityState`).

**ETag in FastAPI:**

```python
import hashlib
import json

from fastapi import FastAPI, Request, Response

app = FastAPI()

def get_summary():
    # In a real app: read the cached summary built by the last pipeline load
    return {"last_updated": "2026-12-16T10:00:00", "skus_at_risk": 42}

@app.get("/api/inventory/summary")
def summary(request: Request, response: Response):
    data = get_summary()
    etag = '"' + hashlib.md5(json.dumps(data, sort_keys=True).encode()).hexdigest() + '"'
    if request.headers.get("if-none-match") == etag:
        return Response(status_code=304)  # nothing changed – browser keeps its copy
    response.headers["ETag"] = etag
    response.headers["Cache-Control"] = "no-cache"  # browser must re-check every time
    return data
```

With `no-cache` + `ETag`, the browser's `fetch()` sends `If-None-Match` automatically and reuses its cached copy on a 304.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the refresh method should match how often the data actually changes.

For most supply chain dashboards, data comes from a pipeline that runs hourly or daily, so simple polling every few minutes is enough. To make polling cheap, I add an ETag to the API response. If nothing has changed, the server returns 304 Not Modified with no body, so the browser reuses what it has.

If the business truly needs live updates, like shipment tracking, I would use Server-Sent Events for one-way pushes or WebSockets for two-way communication.

I also clear the API cache when the pipeline finishes loading, and I always show a "last updated" time on the dashboard, so users know exactly how fresh the numbers are.

</details>

---

# 3. Large Data, Performance and Missing Data

## Q1. How do you visualise large datasets?

**Answer:** **Never send millions of rows to the browser.** A chart is a few hundred pixels wide – it can't show more points than that anyway.

1. **Aggregate on the server / database** – `GROUP BY` day, week, warehouse, category.
2. **Downsample / bin** long time series – e.g. hourly → daily, or LTTB (keeps the shape of the line). Chart.js has a built-in **decimation** plugin for line charts.
3. **Pre-aggregated tables / materialized views** – built by the ETL job, so the API reads a small table.
4. **Pagination** for detail tables (`?page=2&page_size=50`) – charts show summaries, tables show pages.
5. **Canvas over SVG** for many points (Chart.js, ECharts, Plotly WebGL); SVG (D3) slows down with tens of thousands of DOM elements.
6. **Cache** the aggregated result (e.g. in-memory or Redis with a TTL).
7. **Drill-down** – show the summary first, load detail only when the user clicks.

**Example – 5 million sales rows become ~30 rows for the chart:**

```sql
SELECT DATE_TRUNC('day', sale_ts) AS sale_day,
       SUM(qty)                   AS units_sold
FROM   sales
WHERE  sale_ts >= CURRENT_DATE - INTERVAL '30 days'
GROUP  BY 1
ORDER  BY 1;
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the main rule for large datasets is: never send millions of rows to the browser. A chart is only a few hundred pixels wide, so it can't show more points than that anyway.

So I aggregate in the database, for example sales per day or stock per warehouse, and the API returns maybe a few hundred rows. For very long time series I downsample or bin the data. For regular dashboards, I prefer pre-aggregated tables or materialized views built by the ETL, and I cache the result.

On the frontend, I use canvas-based libraries like Chart.js when there are many points, because SVG gets slow with thousands of elements. Detail tables use pagination, and users drill down only when they need the detail.

</details>

---

## Q2. How do you improve dashboard performance?

**Answer:** Find the slow part first (browser dev tools **Network** tab, API logs, SQL `EXPLAIN`), then fix the right layer.

| Layer        | What to do                                                                 |
| ------------ | -------------------------------------------------------------------------- |
| Database     | Server-side aggregation, **indexes** on filter/join columns (date, warehouse, SKU), pre-aggregated tables / materialized views |
| API          | **Cache** results with a TTL (e.g. 5–15 min, or until the next pipeline load), return only needed columns, **gzip** responses (`GZipMiddleware`), async calls where it helps |
| Network      | Fewer, smaller requests; one endpoint per visual or one combined summary call |
| Frontend     | **Fewer visuals** per page, **lazy load** charts below the fold or in hidden tabs, canvas charts, debounce filters |

For Power BI specifically, see [Full answer](../Reporting_BI_Interview_QA.md#q10-how-do-you-improve-power-bi-dashboard-performance).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the first step is to measure where the time goes, instead of guessing. I check the browser Network tab, the API logs and the SQL execution plan.

Most of the time the slow part is the query. So I aggregate on the server, add indexes on the columns used for filters and joins, like date, warehouse and SKU, and use pre-aggregated tables for common views.

In the API, I cache results with a time-to-live that matches the pipeline schedule, return only the columns the chart needs, and compress responses with gzip. On the frontend, I keep fewer visuals per page and lazy-load charts that are not visible yet.

This is the same thinking as optimising a Power BI dashboard, just applied to a custom web app.

</details>

---

## Q3. How do you handle missing data in charts?

**Answer:** Be **honest** – never silently show missing data as zero.

| Situation                          | What to show                                                                |
| ---------------------------------- | --------------------------------------------------------------------------- |
| Data not loaded / unknown          | A **gap** in the line (`null` in Chart.js), or a "No data" label/tooltip    |
| Real zero (no sales that day)      | **0** – this is a true value                                                |
| Whole chart has no data for a filter | A clear message: "No data for Mumbai in this period"                     |
| Short gaps where connecting is safe | `spanGaps: true` draws a line across the gap (mention it in the tooltip/legend) |

```javascript
const missingDataChart = {
  type: "line",
  data: {
    labels: ["Mon", "Tue", "Wed", "Thu", "Fri"],
    datasets: [{ label: "Units sold", data: [120, 135, null, 140, 150], spanGaps: false }],
  },
};
```

`null` = gap (unknown). `0` = a real zero. Mixing them up leads to wrong decisions – a zero-sales day looks like a stockout or a demand drop.

**Then fix upstream:** find out *why* data is missing (failed load, late file, new warehouse not mapped), add a **data quality check** in the pipeline and alert. See [03_ETL_Data_Pipelines_QA.md](03_ETL_Data_Pipelines_QA.md).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the most important thing with missing data is to be honest and not silently show it as zero.

A zero means "we sold nothing", while missing means "we don't know". In a supply chain dashboard, a fake zero can look like a stockout or a demand drop and trigger the wrong decision. So in Chart.js I send `null` for missing values, which shows a gap in the line, and I add a "No data" label or tooltip. I only use `spanGaps` to connect the line when the gap is short and the user knows about it.

Then I fix it upstream. I find out why the data is missing, for example a failed load or a late file, and I add a data quality check in the pipeline with an alert.

</details>

---

# 4. Supply Chain Dashboards

## Q1. How would you visualise inventory levels across multiple warehouses?

**Answer:** Use different visuals for different questions:

| Question from the user                           | Visual                                                                    |
| ------------------------------------------------ | ------------------------------------------------------------------------- |
| How much stock does each warehouse have?         | **Bar per warehouse** + a **line/marker for the reorder point** (the Chart.js snippet in [Q1 of section 2](#q1-how-do-you-connect-a-dashboard-to-a-backend-api)) |
| Which SKU is short in which warehouse?           | **Heatmap SKU × warehouse**, coloured by **days of cover** (red = low, green = healthy, blue = too much) |
| How is stock moving over time?                   | **Line chart** of daily stock level with reorder point and safety stock as horizontal lines |
| Where are the problems geographically?           | **Map** with a circle per warehouse, size = stock value, colour = status  |
| Which items need action today?                   | **Exception table** sorted by risk                                        |

**Design tips:**

- Compare stock in **days of cover** (on-hand ÷ average daily demand), not just units – 500 units can be 2 days for a fast seller and 200 days for a slow one. Formula details: [10_Supply_Chain_Domain_QA.md](10_Supply_Chain_Domain_QA.md).
- Add filters for warehouse, category, ABC class.
- Use a **consistent colour meaning** across all visuals.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, I would design the visuals around the questions the planners ask.

For "how much stock does each warehouse have", I would use a bar per warehouse with the reorder point shown as a line, so anything below the line stands out. For "which SKU is short where", I would use a heatmap of SKUs against warehouses, coloured by days of cover. Days of cover is better than raw units because 500 units might be two days for a fast seller but months for a slow one.

I would add a line chart for stock over time, a map if geography matters, and an exception table so the planner knows exactly which items need action today. Filters for warehouse, category and ABC class make it usable for different teams.

</details>

---

## Q2. How would you display stock shortages and excess inventory?

**Answer:** Turn raw stock into a **status** using **days of cover** (or weeks of supply) against **thresholds**, then show it in three layers: KPI tiles → status chart → exception list.

**1. Status rules (traffic light) – example thresholds:**

| Status                  | Rule (example)                                    | Colour |
| ----------------------- | ------------------------------------------------- | ------ |
| Stockout                | on-hand = 0                                       | Dark red |
| Shortage risk           | days of cover < lead time (will run out before new stock arrives) | Red    |
| Reorder now             | on-hand ≤ reorder point                           | Amber  |
| Healthy                 | between reorder point and max level               | Green  |
| Excess                  | days of cover > 60 days, or above max level, or no sales in 90 days | Blue / purple |

Thresholds should come from the business (by category or ABC class), stored in a config table – not hard-coded in the chart.

**2. KPI tiles at the top:** SKUs at stockout risk, % SKUs in stockout, excess inventory value (₹), fill rate, average days of cover.

**3. Exception list sorted by risk:**

- Shortages: sorted by **days until stockout** (lowest first), then by sales value.
- Excess: sorted by **excess value in ₹** (highest first) – that's where money is stuck.

**Status in SQL (computed in the backend, not in the browser):**

```sql
SELECT sku, warehouse, on_hand, days_of_cover,
       CASE
         WHEN on_hand = 0                     THEN 'Stockout'
         WHEN days_of_cover < lead_time_days  THEN 'Shortage risk'
         WHEN on_hand <= reorder_point        THEN 'Reorder now'
         WHEN days_of_cover > 60              THEN 'Excess'
         ELSE 'Healthy'
       END AS stock_status
FROM   inventory_position;
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the trick is to turn raw stock numbers into a clear status that people can act on.

I would calculate days of cover, which is stock on hand divided by average daily demand, and compare it with thresholds. If days of cover is less than the lead time, the item will run out before new stock arrives, so it's red. If stock is below the reorder point, it's amber. If cover is far above the target, say more than 60 days, it's excess. The thresholds come from the business and are stored in a config table.

On the dashboard, I would put KPI tiles at the top, like the number of SKUs at risk and the value of excess stock, then a status chart, and then an exception list sorted by risk, so the planner starts with the most urgent items.

</details>

---

# 5. Scenario – Build an Inventory Dashboard from Backend APIs

## Scenario: "Build an inventory dashboard for planners using our backend APIs." Walk me through it end to end.

**Answer:**

1. **Requirements** – who uses it (planners, warehouse managers), which decisions it supports, which KPIs (days of cover, stockout risk, excess value, fill rate), how fresh (daily? hourly?), who can see which warehouse.
2. **Data model** – `fact_inventory_snapshot` (date, SKU, warehouse, on-hand), `fact_sales`, `dim_sku`, `dim_warehouse`, and a thresholds table.
3. **Pipeline** – after each load, an ETL job computes average daily demand, safety stock, reorder point, days of cover and status into a **pre-aggregated `inventory_position` table**. Add data quality checks (row counts, no negative stock, all warehouses present).
4. **API (FastAPI)** – a few focused endpoints:
   - `GET /api/inventory/kpis` → tile values + `last_updated`
   - `GET /api/inventory/by-warehouse` → bar chart data
   - `GET /api/inventory/exceptions?warehouse=&status=&page=` → paginated exception list
   - Filters as validated query parameters, parameterised SQL, caching with TTL, auth + warehouse-level access, gzip.
5. **Frontend** – KPI tiles, bar chart (stock vs reorder point), heatmap (SKU × warehouse days of cover), exception table; filters in the URL; `null` for missing data; "Last updated" label.
6. **Refresh** – poll every few minutes (with ETag) or after the pipeline finishes; clear cache on new load.
7. **Testing** – pytest for API endpoints (status codes, response shape), SQL tests that totals match the source system, a check against a few SKUs calculated by hand, user acceptance testing with planners.
8. **Deploy & monitor** – CI/CD, logging of slow endpoints, alert if data is stale (last load older than expected). See [06_Production_Debugging_Monitoring_QA.md](06_Production_Debugging_Monitoring_QA.md) and [07_CICD_Git_Testing_QA.md](07_CICD_Git_Testing_QA.md).

```
Source systems → ETL (daily/hourly) → inventory_position table
            → FastAPI (/kpis, /by-warehouse, /exceptions) + cache
            → Browser: KPI tiles + Chart.js bar/line + heatmap + exception table
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, I would build this in layers, starting from the decisions the planners need to make.

First, I would agree the KPIs with the users, such as days of cover, stockout risk, excess value and fill rate, and how fresh the data must be. Then I would design the data model and have the pipeline calculate reorder point, days of cover and stock status into a pre-aggregated table after every load, with data quality checks.

Next, I would build a few FastAPI endpoints: one for KPI tiles, one for stock by warehouse and one paginated exception list, with validated filters, caching and access control by warehouse.

On the frontend, I would use Chart.js for the bar and line charts, a heatmap for SKU by warehouse, and an exception table, with a "last updated" label. Finally, I would test the API with pytest, reconcile totals with the source, and monitor for stale data after deployment.

</details>

---

# 6. Explaining Your Experience

**If asked: "Have you worked with Chart.js or D3.js?"** – be honest and connect it to what you have done.

| What I have done                                  | How it maps to this role                                      |
| ------------------------------------------------- | ------------------------------------------------------------- |
| Power BI dashboards                               | Same KPI design, chart choice, filters, performance thinking  |
| Plotly charts in Python                           | Plotly.js is the same library in JavaScript                   |
| FastAPI backends and SQL                          | The hard part of a web dashboard: aggregated, fast, secure APIs |
| Sales forecasting platform                        | I know the sales/demand data these dashboards show            |

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the core skills behind a good dashboard are the same in any tool: choosing the right KPIs, aggregating data correctly on the server, picking the right chart, and keeping it fast.

I've built dashboards in Power BI and Plotly, and I've built Python backends with FastAPI and SQL. Chart.js and D3 are the same principles in JavaScript. With Chart.js, I fetch JSON from the API and pass labels and values into a config object, which is very close to how I build a Plotly figure in Python.

D3 has a steeper learning curve, so for standard charts I would use Chart.js and pick up D3 for custom visuals when the project needs them. I'm comfortable learning a new library quickly because the data and backend side is where most of the work is.

</details>

---

# 7. Quick Revision – Cheat Sheet

| Question                               | One-line answer                                                              |
| -------------------------------------- | ---------------------------------------------------------------------------- |
| Chart.js vs D3.js?                     | Chart.js = ready-made charts on canvas, fast to build; D3 = low-level SVG toolkit, fully custom |
| When D3?                               | Custom visuals not in libraries – network graphs, Sankey flows, maps         |
| Line / bar / pie / heatmap?            | Time / compare / share of few parts / pattern across two dimensions          |
| Connect dashboard to API?              | FastAPI returns aggregated JSON → `fetch()` → Chart.js; enable CORS for the dashboard origin |
| What is CORS?                          | Browser rule: a page can call another origin only if that server allows it  |
| Large datasets?                        | Aggregate in the DB, downsample, pre-aggregated tables, pagination, canvas, cache |
| Dashboard performance?                 | Measure first; indexes, server-side aggregation, cache with TTL, gzip, fewer visuals, lazy load |
| Missing data?                          | `null` = gap, not zero; label "No data"; fix and monitor upstream            |
| Filters?                               | Query parameters, server-side filtering, parameterised SQL, debounce, state in URL |
| Auto-refresh?                          | Polling (+ ETag/304) for most; SSE/WebSockets for real-time; show "last updated" |
| Inventory across warehouses?           | Bar vs reorder point line, heatmap SKU × warehouse by days of cover, map, exception table |
| Shortage vs excess?                    | Days of cover vs thresholds → traffic-light status, KPI tiles, exception list sorted by risk |
| Days of cover?                         | On-hand ÷ average daily demand                                               |
| My experience?                         | Power BI + Plotly + FastAPI/SQL; Chart.js/D3 are the same principles in JavaScript |
