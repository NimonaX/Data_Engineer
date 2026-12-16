# Supply Chain Domain – Software Developer (Supply Chain Analytics) Interview Q&A

Simple, interview-ready answers on the supply chain ideas behind analytics apps – inventory, safety stock, reorder points, networks, distribution centres and demand forecasting – each with a small worked example.

**Running example:** a retailer buys from suppliers, stores goods in distribution centres (DCs), ships to stores, and sells to customers. The analytics team builds tools that tell planners **what to order, when, how much, and from where**.

> Topics already covered elsewhere are **linked, not repeated**:
> [AI_Implementation_Analytics_Interview_QA.md](../AI_Implementation_Analytics_Interview_QA.md) (sales forecasting steps, anomaly detection, MAE/RMSE/MAPE),
> [Reporting_BI_Interview_QA.md](../Reporting_BI_Interview_QA.md) (what a KPI is, dashboards),
> [08_Dashboards_Visualization_QA.md](08_Dashboards_Visualization_QA.md) (how to show shortages and excess on a dashboard),
> [02_SQL_Analytical_Databases_QA.md](02_SQL_Analytical_Databases_QA.md) (SQL techniques), [09_AI_LLM_QA.md](09_AI_LLM_QA.md) (AI/ML in production).

## Table of Contents

1. [Supply Chain Basics](#1-supply-chain-basics)
2. [Supply Chain KPIs](#2-supply-chain-kpis)
3. [Inventory Optimisation](#3-inventory-optimisation)
4. [Network, Routes and Distribution Centres](#4-network-routes-and-distribution-centres)
5. [Demand Forecasting](#5-demand-forecasting)
6. [How My Experience Connects](#6-how-my-experience-connects)
7. [Quick Revision – Cheat Sheet](#7-quick-revision--cheat-sheet)

---

# 1. Supply Chain Basics

## Q1. What is a supply chain?

**Answer:** A supply chain is **every step that moves a product from raw material to the customer** – plus the information (orders, forecasts) and money that flow back.

```
Supplier → Manufacturer → Distribution centre (DC) / Warehouse → Store → Customer
   (goods flow →)                                    (← orders, demand data, payments flow back)
```

| Stage                 | What happens                                    | Typical data                         |
| --------------------- | ----------------------------------------------- | ------------------------------------ |
| Supplier              | Provides raw material or finished goods          | Purchase orders, supplier lead times |
| Manufacturer          | Makes the product                               | Production plans, capacity           |
| DC / warehouse        | Stores stock, picks and ships orders            | Stock levels, receipts, shipments    |
| Store / channel       | Sells to customers (shop, website)              | Sales (POS), store stock             |
| Customer              | Creates the demand                               | Orders, returns                      |

**The core problem:** have the **right product, in the right place, at the right time, at the lowest cost**. Too little stock = lost sales; too much stock = money stuck and waste.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a supply chain is every step that moves a product from the supplier to the customer. Goods move from the supplier to the manufacturer, then to a distribution centre or warehouse, then to stores, and finally to the customer. In the other direction, orders, demand data and payments flow back.

The main challenge is balance. If there is too little stock, we lose sales and disappoint customers. If there is too much, money is stuck in inventory and products can expire or go out of fashion.

So supply chain analytics is about using data to decide what to order, how much, when and where, so we meet demand at the lowest total cost.

</details>

---

## Q2. Key supply chain terms (with small examples)

| Term                     | Simple meaning                                                       | Small example                                           |
| ------------------------ | -------------------------------------------------------------------- | ------------------------------------------------------- |
| **SKU**                  | Stock Keeping Unit – one unique sellable item (product + size + colour) | "Blue T-shirt, size M" is one SKU                    |
| **Lead time**            | Time from placing an order to having stock ready to use             | Order on 1st, stock arrives on 10th → 9 days           |
| **Stockout**             | No stock when a customer wants the item                             | Demand 50, stock 0 → stockout (lost sale or backorder) |
| **Backorder**            | Order accepted now, delivered later when stock arrives              | Customer orders 10, we have 6 → 4 on backorder         |
| **Fill rate**            | % of demand shipped from available stock                            | 950 of 1,000 units shipped → 95%                       |
| **OTIF**                 | On Time In Full – % of orders delivered on time **and** complete    | 85 of 100 orders both on time and complete → 85%       |
| **Inventory turnover**   | How many times stock is sold and replaced in a year                 | COGS ₹1.2 crore ÷ avg inventory ₹20 lakh = 6 turns     |
| **Days of supply / cover** | How many days current stock will last at normal demand             | 600 units ÷ 40 per day = 15 days                       |
| **Holding (carrying) cost** | Cost of keeping stock: storage, capital, insurance, damage, expiry | Often 20–30% of item value per year: ₹1,000 item × 25% = ₹250/year |
| **Ordering cost**        | Fixed cost per order: admin, transport booking, receiving           | ₹500 per purchase order                                |
| **Service level**        | Probability of **not** stocking out during a replenishment cycle    | 95% → stock out in about 1 cycle out of 20              |
| **Safety stock**         | Extra stock kept to protect against demand/lead-time uncertainty    | See [Q2 of section 3](#q2-what-is-safety-stock-and-how-do-you-calculate-it) |
| **Reorder point (ROP)**  | Stock level at which you place a new order                          | See [Q3 of section 3](#q3-what-is-the-reorder-point-rop)       |

**Common confusion – OTIF is not "on-time % × in-full %":** if 92 orders were on time and 90 were in full, OTIF counts orders that were **both** – e.g. 85, so OTIF = 85%.

**Fill rate vs service level:** fill rate counts **units** served; cycle service level counts **cycles without a stockout**. Ask which one the business means.

---

# 2. Supply Chain KPIs

| KPI                       | Formula                                                          | What it tells you                                  |
| ------------------------- | ---------------------------------------------------------------- | -------------------------------------------------- |
| Fill rate                 | units shipped from stock ÷ units ordered × 100                   | How much demand we served immediately              |
| OTIF                      | orders on time **and** in full ÷ total orders × 100              | Delivery reliability seen by the customer          |
| Stockout rate             | SKU-location-days with zero stock ÷ total SKU-location-days × 100 | How often shelves are empty                        |
| Backorder rate            | units backordered ÷ units ordered × 100                          | Demand we couldn't serve on time                   |
| Inventory turnover        | cost of goods sold ÷ average inventory value                     | How fast stock moves (higher = leaner)             |
| Days of supply / cover    | on-hand units ÷ average daily demand                             | How long stock will last                           |
| Weeks of supply           | on-hand units ÷ average weekly demand                            | Same, in weeks (common in retail)                  |
| Inventory holding cost    | average inventory value × holding rate (e.g. 25%/year)           | Cost of carrying stock                             |
| Forecast accuracy         | 100% − WAPE                                                       | How good the demand forecast is                    |
| Forecast bias             | Σ(forecast − actual) ÷ Σ actual × 100                            | + = over-forecasting, − = under-forecasting        |
| Order cycle time          | delivery time − order time (average)                             | How fast customers get orders                      |
| Cost per unit shipped     | total logistics/DC cost ÷ units shipped                          | Efficiency, normalised for volume                  |
| Warehouse utilisation     | space (or pallet positions) used ÷ capacity × 100                | Is the DC too full or under-used?                  |
| Truck load utilisation    | units (or weight/volume) loaded ÷ truck capacity × 100           | Are we shipping air?                               |

For what a KPI is in general, see [Full answer](../Reporting_BI_Interview_QA.md#q3-what-is-a-kpi).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, supply chain KPIs fall into three groups: service, inventory and cost.

Service KPIs tell us whether customers get what they want, like fill rate, which is the share of demand we shipped from stock, and OTIF, which is the share of orders delivered both on time and in full.

Inventory KPIs tell us if we hold the right amount of stock, like inventory turnover and days of cover. Cost KPIs, like cost per unit shipped or truck utilisation, tell us how efficiently we operate.

The important thing is balance. Pushing fill rate to 100% usually means holding much more stock, so I would always look at service and inventory KPIs together, with one agreed formula for each.

</details>

---

# 3. Inventory Optimisation

## Q1. What is inventory optimisation?

**Answer:** Holding the **minimum stock needed to hit the target service level**, at the lowest total cost.

Total cost to balance:

```
Total inventory cost = holding cost + ordering cost + stockout cost (lost sales, unhappy customers)
```

| Lever                | Question it answers                     | Tool / formula                      |
| -------------------- | --------------------------------------- | ----------------------------------- |
| Safety stock         | How much buffer for uncertainty?        | SS = Z × σ × √LT                    |
| Reorder point        | **When** to order?                      | ROP = daily demand × LT + SS        |
| Order quantity       | **How much** to order?                  | EOQ = √(2DS ÷ H)                    |
| Segmentation         | Which items deserve most attention?     | ABC / XYZ analysis                  |
| Forecasting          | How much will we sell?                  | Demand forecast                     |
| Placement            | **Where** to keep stock?                | Network / DC allocation             |

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, inventory optimisation means holding the minimum stock needed to meet the target service level, at the lowest total cost.

There are three costs to balance: the holding cost of keeping stock, the ordering cost each time we place an order, and the stockout cost when a customer can't buy. If we cut stock too much, stockouts rise; if we hold too much, holding costs rise.

In practice, it comes down to a few decisions per SKU and location: how much safety stock to keep, when to reorder, how much to order, and where to place the stock. A good demand forecast feeds all of these, and ABC analysis tells us which items deserve the most attention.

</details>

---

## Q2. What is safety stock and how do you calculate it?

**Answer:** Safety stock is **extra stock kept to cover uncertainty** – demand higher than expected, or a supplier arriving late.

**Formula (demand varies, lead time fixed):**

```
SS = Z × σ_daily_demand × √(lead_time_days)
```

- **Z** = service level factor: 90% → 1.28, **95% → 1.65**, 98% → 2.05, 99% → 2.33
- **σ_daily_demand** = standard deviation of daily demand
- **lead_time_days** = supplier lead time in days

**Worked example:**

```
Average daily demand = 40 units, σ = 10 units, lead time = 9 days, service level 95% (Z = 1.65)

SS = 1.65 × 10 × √9
   = 1.65 × 10 × 3
   = 49.5 ≈ 50 units (round up)
```

**Version with lead-time variability too:**

```
SS = Z × √( lead_time × σ_demand² + avg_daily_demand² × σ_lead_time² )

Same item, but lead time varies with σ_LT = 2 days:
SS = 1.65 × √( 9 × 10² + 40² × 2² )
   = 1.65 × √( 900 + 6,400 )
   = 1.65 × √7,300 = 1.65 × 85.44 ≈ 141 units
```

**Takeaway:** an unreliable supplier (late by ±2 days) almost **triples** the safety stock here (50 → 141). Fixing supplier reliability can be cheaper than holding stock.

**Notes:**

- Higher service level → higher Z → much more stock (99% needs ~41% more safety stock than 95%).
- Use σ from **true demand** – remove stockout days, see [Q3 of section 5](#q3-historical-sales-vs-forecasted-demand--what-is-the-difference).
- Recalculate regularly (e.g. monthly) as demand changes.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, safety stock is extra stock we keep to cover uncertainty, like demand being higher than expected or a supplier delivering late.

The common formula is Z times the standard deviation of daily demand times the square root of the lead time in days. Z comes from the service level we want; for 95% it's about 1.65. For example, if daily demand varies with a standard deviation of 10 units and lead time is 9 days, safety stock is 1.65 times 10 times 3, which is about 50 units.

If the lead time also varies, there's an extended formula that adds the lead-time variability. In my example, a lead time that varies by two days pushes safety stock to about 141 units. So improving supplier reliability can save a lot of inventory.

</details>

---

## Q3. What is the reorder point (ROP)?

**Answer:** The stock level at which you **place a new order**, so the new stock arrives just before you run out.

```
ROP = average daily demand × lead time (days) + safety stock
```

**Worked example (same item):**

```
ROP = 40 units/day × 9 days + 50
    = 360 + 50
    = 410 units
```

When stock falls to **410 units**, place an order. During the 9-day lead time we expect to sell 360 units; the 50 units of safety stock cover a bad week.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the reorder point is the stock level at which we place a new order, so the new stock arrives before we run out.

The formula is average daily demand multiplied by lead time, plus safety stock. For example, if we sell 40 units a day and the supplier takes 9 days, we expect to sell 360 units while waiting. Adding 50 units of safety stock gives a reorder point of 410. So when stock drops to 410, the system should trigger a purchase order.

In an analytics app, I would calculate this per SKU and location every day, and flag items below their reorder point on the dashboard.

</details>

---

## Q4. What is EOQ (Economic Order Quantity)?

**Answer:** The order size that **minimises ordering cost + holding cost** together.

```
EOQ = √( 2 × D × S ÷ H )

D = annual demand (units), S = cost per order, H = holding cost per unit per year
```

**Worked example:**

```
D = 12,000 units/year, S = ₹500 per order, H = ₹12 per unit per year

EOQ = √( 2 × 12,000 × 500 ÷ 12 ) = √1,000,000 = 1,000 units

Orders per year      = 12,000 ÷ 1,000 = 12 (about one a month)
Annual ordering cost = 12 × ₹500 = ₹6,000
Annual holding cost  = (1,000 ÷ 2) × ₹12 = ₹6,000   ← equal at the EOQ
```

**Limits:** assumes steady demand and fixed costs; ignores quantity discounts, truck sizes, pack sizes and shelf life – adjust in practice. **ROP answers "when", EOQ answers "how much".**

---

## Q5. What is ABC analysis (and XYZ)?

**Answer:** **ABC** ranks SKUs by **annual consumption value** (units × cost) so you focus effort on items that matter most (Pareto rule).

| Class | Share of value (typical) | Share of SKUs (typical) | How to manage                               |
| ----- | ------------------------ | ----------------------- | ------------------------------------------- |
| **A** | ~80%                     | ~20%                    | Tight control, frequent review, accurate forecasts |
| **B** | ~15%                     | ~30%                    | Normal control                              |
| **C** | ~5%                      | ~50%                    | Simple rules, bulk ordering, less review    |

```python
import numpy as np
import pandas as pd

items = pd.DataFrame({
    "sku": ["P1", "P2", "P3", "P4", "P5", "P6", "P7"],
    "annual_value": [500000, 300000, 90000, 60000, 30000, 15000, 5000],
}).sort_values("annual_value", ascending=False)

share = items["annual_value"] / items["annual_value"].sum()
before = share.cumsum().shift(fill_value=0)  # cumulative share before this item
items["abc"] = np.select([before < 0.80, before < 0.95], ["A", "B"], default="C")
print(items.to_string(index=False))
```

Output: P1, P2 = **A** (80% of value, 2 of 7 SKUs); P3, P4 = **B** (15%); P5, P6, P7 = **C** (5%).

**XYZ** ranks SKUs by **demand variability** (coefficient of variation = σ ÷ mean of demand):

- **X** – stable (e.g. CV < 0.5) → easy to forecast
- **Y** – variable (0.5–1.0)
- **Z** – erratic (> 1.0) → hard to forecast

Combine them: **AX** (high value, stable) → automate replenishment, keep lean; **AZ** (high value, erratic) → planner attention, more safety stock; **CZ** → order on demand or keep minimal.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, ABC analysis ranks items by their annual consumption value, which is units times cost, so we focus effort where the money is.

Typically, A items are about 20% of SKUs but around 80% of value, B items are the next 15% of value, and C items are many small items making up the last 5%. A items get tight control and frequent review, while C items can use simple rules.

XYZ adds a second view: how stable the demand is, measured by the coefficient of variation. X is stable, Z is erratic. Combining them is useful. An AX item can be replenished automatically, while an AZ item needs a planner's attention and more safety stock.

</details>

---

## Q6. How do you identify excess inventory?

**Answer:** Excess = stock **well above what demand needs**. Use three checks:

1. **Days of cover above target** – on-hand ÷ average daily demand > e.g. 60 days.
2. **No movement / ageing** – no sales in the last N days (e.g. 90) = dead or slow stock.
3. **Above max level** – on-hand > reorder point + order quantity (the most you should ever have).

Then rank by **excess value in ₹**, because that's the money to free up (markdowns, transfer to another DC where it sells, return to supplier, stop open purchase orders).

**Schema:** `inventory(sku, warehouse_id, on_hand_qty, unit_cost)` (current snapshot) and `sales(sku, warehouse_id, sale_date, qty)`.

```sql
WITH demand AS (
    SELECT sku, warehouse_id,
           SUM(qty) / 90.0 AS avg_daily_demand
    FROM   sales
    WHERE  sale_date >= CURRENT_DATE - INTERVAL '90 days'
    GROUP  BY sku, warehouse_id
)
SELECT i.sku,
       i.warehouse_id,
       i.on_hand_qty,
       ROUND(d.avg_daily_demand, 2)                        AS avg_daily_demand,
       ROUND(i.on_hand_qty / d.avg_daily_demand, 1)        AS days_of_cover,
       i.on_hand_qty * i.unit_cost                         AS stock_value,
       CASE WHEN d.avg_daily_demand IS NULL THEN 'No sales in 90 days'
            ELSE 'Excess (> 60 days of cover)'
       END                                                 AS reason
FROM   inventory i
LEFT JOIN demand d
       ON d.sku = i.sku AND d.warehouse_id = i.warehouse_id
WHERE  i.on_hand_qty > 0
  AND (d.avg_daily_demand IS NULL                      -- no movement
       OR i.on_hand_qty / d.avg_daily_demand > 60)     -- too much cover
ORDER  BY stock_value DESC;
```

**Why `LEFT JOIN`:** items with **no sales at all** have no row in `demand` – an inner join would hide exactly the worst dead stock.

**Better version:** excess value = (on-hand − target days × daily demand) × unit cost, so you see how much is *extra*, not the whole stock value.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, excess inventory is stock that is well above what demand needs, and I would find it with three checks.

First, days of cover: on-hand stock divided by average daily demand. If an item has, say, more than 60 days of cover against a 30-day target, it's excess. Second, ageing: items with no sales in the last 90 days are dead or slow stock. Third, anything above the maximum level, which is the reorder point plus the order quantity.

In SQL, I calculate average daily demand from the last 90 days of sales, left join it to the current inventory so items with zero sales are not lost, and flag the rows. Then I sort by stock value, because the business wants to free up the most money first, through transfers, markdowns or cancelling open orders.

</details>

---

## Q7. Python example – safety stock, reorder point, days of cover and status

```python
import numpy as np
import pandas as pd

Z = 1.65       # 95% service level
MAX_DAYS = 60  # more cover than this = excess

skus = pd.DataFrame({
    "sku":              ["A101", "B202", "C303", "D404"],
    "avg_daily_demand": [40, 25, 10, 5],
    "std_daily_demand": [10, 8, 4, 2],
    "lead_time_days":   [9, 4, 16, 7],
    "on_hand":          [600, 90, 900, 6],
})

skus["safety_stock"] = np.ceil(
    Z * skus["std_daily_demand"] * np.sqrt(skus["lead_time_days"])
).astype(int)
skus["reorder_point"] = skus["avg_daily_demand"] * skus["lead_time_days"] + skus["safety_stock"]
skus["days_of_cover"] = (skus["on_hand"] / skus["avg_daily_demand"]).round(1)

skus["status"] = np.select(
    [
        skus["on_hand"] <= skus["safety_stock"],
        skus["on_hand"] <= skus["reorder_point"],
        skus["days_of_cover"] > MAX_DAYS,
    ],
    ["Shortage risk", "Reorder now", "Excess"],
    default="OK",
)

print(skus[["sku", "on_hand", "safety_stock", "reorder_point", "days_of_cover", "status"]].to_string(index=False))
```

**Output:**

```
 sku  on_hand  safety_stock  reorder_point  days_of_cover        status
A101      600            50            410           15.0            OK
B202       90            27            127            3.6   Reorder now
C303      900            27            187           90.0        Excess
D404        6             9             44            1.2 Shortage risk
```

**Reading it:** A101 is the worked example above (SS 50, ROP 410) and is healthy. B202 is below its reorder point – order now. C303 has 90 days of cover – excess. D404 is already inside its safety stock – urgent. `np.select` checks the conditions **in order**, so the most urgent status wins. Everything is vectorised (no Python loops), so it scales to millions of SKU-location rows.

---

# 4. Network, Routes and Distribution Centres

## Q1. What is supply chain network optimisation?

**Answer:** Deciding **which facilities to use and which DC serves which stores** so total cost is lowest while meeting service level and capacity limits.

| Decision            | Example question                                            |
| ------------------- | ----------------------------------------------------------- |
| Facility location   | Should we open a new DC in Pune or expand Mumbai?           |
| Allocation          | Which DC should serve each store?                           |
| Flow                | How many units go on each lane (DC → store)?                |
| Inventory placement | Which SKUs to stock in which DC?                            |

**Inputs:** store demand, DC capacity, transport cost per unit per lane, fixed DC cost, delivery time limits (service level).

**How it's solved – Linear Programming (LP / MILP):**

- **Decision variables:** units shipped from each DC to each store (and open/close for each DC).
- **Objective:** minimise transport cost (+ fixed DC cost).
- **Constraints:** every store's demand met; no DC ships more than its capacity; delivery time within limit.
- **Tools:** Python **PuLP** or **Google OR-Tools** (solvers), or commercial tools.

**Tiny example:** 2 DCs, 3 stores, cost in ₹ per unit:

| From \ To          | Store A (300) | Store B (400) | Store C (300) | Capacity |
| ------------------ | ------------- | ------------- | ------------- | -------- |
| Delhi DC           | 2             | 4             | 6             | 600      |
| Mumbai DC          | 5             | 3             | 2             | 500      |

Optimal plan: Delhi → A 300, Delhi → B 200; Mumbai → B 200, Mumbai → C 300.
Cost = 300×2 + 200×4 + 200×3 + 300×2 = **₹2,600** (minimum). Mumbai is full (500), so it serves Store C (saves ₹4/unit vs Delhi) before Store B (saves only ₹1/unit).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, network optimisation means deciding which warehouses or DCs to use and which DC should serve which stores, so that total cost is lowest while we still meet the service level and capacity limits.

The inputs are store demand, DC capacity, transport cost per lane, fixed cost of each DC, and delivery time limits. It's usually modelled as a linear programming problem: the decision variables are the units shipped on each lane, the objective is to minimise total cost, and the constraints say every store's demand is met and no DC exceeds capacity.

In Python, I would use a solver library like PuLP or OR-Tools. My role as a developer would be preparing clean input data, running the model, and showing the recommended flows and cost savings in a dashboard.

</details>

---

## Q2. How would you analyse warehouse-to-store delivery routes?

**Answer:** Measure each route on cost, service and utilisation, find the outliers, then fix or re-plan.

| Metric                 | Formula / meaning                                        |
| ---------------------- | -------------------------------------------------------- |
| Cost per unit delivered | route cost ÷ units delivered                            |
| Cost per km            | route cost ÷ distance                                    |
| On-time %              | stops delivered on time ÷ total stops                    |
| Load utilisation %     | units (or volume/weight) loaded ÷ truck capacity         |
| Planned vs actual      | distance and time – shows traffic, detours, waiting      |
| Stops per route        | density of the route                                     |

**Data needed:** trips and stops (route plans), delivery confirmations / proof of delivery with timestamps, GPS/telematics, vehicle capacity, costs (fuel, driver, tolls), store delivery time windows.

```sql
SELECT route_id,
       COUNT(*)                                                       AS trips,
       ROUND(100.0 * (SUM(stops) - SUM(late_stops)) / SUM(stops), 1)  AS on_time_pct,
       ROUND(SUM(trip_cost) / SUM(units_delivered), 2)                AS cost_per_unit,
       ROUND(100.0 * SUM(units_delivered) / SUM(truck_capacity), 1)   AS load_utilisation_pct
FROM   trips
GROUP  BY route_id
ORDER  BY cost_per_unit DESC;
```

**Typical findings and actions:**

- Low load utilisation → **consolidate** routes or use smaller trucks.
- Low on-time % on one route → change departure time, check loading delays at the DC.
- High cost per unit → re-plan stops.

**Route optimisation** = the **Vehicle Routing Problem (VRP)**: find the best set of routes for a fleet to visit all stores, respecting truck capacity and delivery time windows. Solved with heuristics/solvers like **Google OR-Tools**.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, I would analyse routes on three things: cost, service and utilisation.

For each route, I would calculate cost per unit delivered, cost per kilometre, on-time percentage and truck load utilisation, and compare planned versus actual distance and time. The data comes from trip plans, proof-of-delivery timestamps, GPS data, vehicle capacities and cost records.

Then I look for outliers. Low load utilisation suggests we can consolidate routes. A route with poor on-time performance may need a different departure time or faster loading at the DC.

If the business wants to fully re-plan routes, that's the vehicle routing problem, which tools like Google OR-Tools solve with capacity and time-window constraints.

</details>

---

## Q3. How would you identify the most efficient distribution centre?

**Answer:** Compare DCs on a **balanced scorecard**, always **normalised by volume** – a bigger DC naturally has bigger total costs.

| KPI                        | Better when |
| -------------------------- | ----------- |
| Cost per order / per unit shipped | Lower |
| Order cycle time (order → dispatch) | Lower |
| Fill rate                  | Higher      |
| OTIF                       | Higher      |
| Picking accuracy           | Higher      |
| Space / labour utilisation | Higher (but not 100% – no room for peaks) |
| Units picked per labour hour | Higher    |

**Why normalise – example:**

| DC     | Total cost  | Orders | Cost per order |
| ------ | ----------- | ------ | -------------- |
| DC 1   | ₹5,00,000   | 10,000 | **₹50**        |
| DC 2   | ₹3,00,000   | 5,000  | **₹60**        |

DC 2 looks cheaper in total but is **more expensive per order**.

**Steps:**

1. Agree KPI definitions with operations (same formula for every DC).
2. Calculate per DC per month; look at the **trend**, not one month.
3. Compare **like with like** – size, product mix (bulky vs small), region, automation level.
4. Combine into a weighted score (e.g. 40% cost, 40% service, 20% productivity) – a DC that is cheap but misses OTIF is not "efficient".
5. Dig into the root cause for the worst DC (labour, layout, stockouts, carrier).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the most efficient DC is not simply the one with the lowest total cost, because bigger DCs naturally spend more. So I would normalise everything by volume.

I would build a scorecard with cost per order or per unit shipped, order cycle time, fill rate, OTIF, picking accuracy and utilisation. For example, a DC that spends ₹5 lakh on 10,000 orders costs ₹50 per order, while one that spends ₹3 lakh on 5,000 orders costs ₹60, so the smaller one is actually less efficient.

I would agree the KPI definitions with operations first, look at trends over several months, and compare similar DCs. Cost and service must be seen together, because a cheap DC that misses deliveries isn't really efficient.

</details>

---

# 5. Demand Forecasting

## Q1. What is demand forecasting and which methods do you use?

**Answer:** Predicting **how many units of each SKU will be needed, where and when** – it drives purchasing, safety stock, staffing and transport plans.

| Method                         | Idea                                                    | Good for                                |
| ------------------------------ | ------------------------------------------------------- | --------------------------------------- |
| Naive                          | Next week = last week                                   | Baseline to beat                        |
| Moving average                 | Average of last N periods                               | Stable items                            |
| Exponential smoothing          | Weighted average, recent periods count more             | Stable items with gradual change        |
| Holt-Winters / SARIMA          | Adds trend and **seasonality**                          | Seasonal items (festive, summer)        |
| Prophet                        | Trend + seasonality + holidays, easy to use             | Many business series                    |
| ML (LightGBM / XGBoost)        | Learns from features: lags, rolling averages, day of week, **promotions, holidays, price**, weather, stockout flags | Many SKUs, promotions, external drivers |

**Small examples:**

```
Moving average (3 weeks): sales 100, 120, 110 → forecast = (100 + 120 + 110) ÷ 3 = 110

Exponential smoothing: F_next = α × actual + (1 − α) × previous forecast
  α = 0.3, actual = 120, previous forecast = 100 → 0.3 × 120 + 0.7 × 100 = 106
```

**Evaluation metrics:**

| Metric   | Formula                                   | Note                                                   |
| -------- | ----------------------------------------- | ------------------------------------------------------ |
| MAPE     | average of \|actual − forecast\| ÷ actual  | Easy to explain, but explodes on low-volume items      |
| **WAPE** | Σ\|actual − forecast\| ÷ Σ actual           | Preferred in supply chain – weights by volume          |
| Bias     | Σ(forecast − actual) ÷ Σ actual            | + = over-forecast (excess), − = under-forecast (stockouts) |

**Worked example – why WAPE is preferred:**

```
Actual   = 100, 50, 10       Forecast = 90, 60, 20     (each is off by 10 units)

MAPE = (10% + 20% + 100%) ÷ 3 = 43.3%    ← the tiny item dominates
WAPE = (10 + 10 + 10) ÷ (100 + 50 + 10) = 30 ÷ 160 = 18.75%
Bias = (−10 + 10 + 10) ÷ 160 = +6.25%     ← slight over-forecasting
```

For the general forecasting steps and MAE/RMSE, see [Full answer](../AI_Implementation_Analytics_Interview_QA.md#scenario-4-sales-forecasting) and [model evaluation](../AI_Implementation_Analytics_Interview_QA.md#q5-how-do-you-evaluate-a-model).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, demand forecasting means predicting how many units of each product will be needed, where and when. It drives purchasing, safety stock and transport planning.

I start simple, with a naive forecast or a moving average as a baseline, then exponential smoothing. For seasonal products, I use methods that capture seasonality, like Holt-Winters or SARIMA, or Prophet. When there are promotions, holidays and price changes, a machine learning model like LightGBM with lag and calendar features usually works best.

To evaluate, I prefer WAPE over MAPE in supply chain, because MAPE blows up on low-volume items, while WAPE weights errors by volume. I also track bias, because consistent over-forecasting creates excess stock and under-forecasting creates stockouts.

</details>

---

## Q2. How would you predict future product demand? (end-to-end)

**Answer:**

1. **Collect history** – sales by SKU × location × day/week, at least 2 years if seasonal; plus promotions, prices, holidays, stockout days.
2. **Clean** – fill missing dates with 0 (real zero) vs null (unknown), remove returns/bulk one-offs, fix outliers.
3. **Handle stockouts** – on stockout days sales are lower than true demand; exclude or estimate those days (see Q3).
4. **Features** – lags (last week, same week last year), rolling averages, day of week, month, holidays, promotions, price, new-product flags.
5. **Train** – per SKU for big items, or **one global ML model** across similar SKUs/groups (works better for sparse items); for very sparse items, forecast at category level and split down.
6. **Backtest** – train on older data, test on recent weeks the model hasn't seen; compare against a **naive baseline** with WAPE and bias.
7. **Forecast** – produce future weeks, ideally with a range (e.g. P10–P90) for safety stock.
8. **Deploy** – scheduled pipeline (e.g. weekly), results to a table + API + dashboard.
9. **Monitor** – forecast vs actual every week, alert when WAPE or bias drifts, retrain; let planners override and track if overrides help.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, predicting demand is a pipeline, not just a model.

First, I collect sales history by product, location and week, along with promotions, prices, holidays and stockout information. Then I clean it, and handle stockout periods carefully, because on those days sales show what we had in stock, not what customers wanted.

Next, I build features like lags, rolling averages, calendar effects, holidays and promotions, and train a model, either per SKU for big items or one global model across similar items. I backtest it on recent weeks it hasn't seen and compare it with a simple baseline using WAPE and bias.

Finally, I schedule it as a weekly pipeline, publish the forecast through an API and dashboard, and monitor forecast versus actual so I can retrain when accuracy drops.

</details>

---

## Q3. Historical sales vs forecasted demand – what is the difference?

**Answer:**

| Historical sales                               | Forecasted demand                                  |
| ---------------------------------------------- | -------------------------------------------------- |
| What **was actually sold** (past, known)       | What customers **will want** (future, estimated)   |
| **Limited by stock** – you can't sell what you don't have | Should represent **true (unconstrained) demand** |
| Used as the training input                     | Used to plan orders, safety stock, transport       |

**Censored demand:** when a stockout happens, sales are "cut off" at the stock level, so **sales < true demand**.

```
Store had 80 units. 120 customers wanted the item.
Sales recorded = 80   (true demand = 120, but 40 lost sales are invisible in the data)
```

If you forecast from raw sales, the model learns "demand = 80" → you order too little → another stockout → the error repeats.

**Fixes:** flag stockout days (on-hand = 0, or very low), exclude them from training or **estimate the lost demand** (e.g. average of similar non-stockout days, or the rate of sale before the stock ran out); use lost-sales or website "out of stock" view data if available.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, historical sales are what we actually sold in the past, while forecasted demand is what customers will want in the future.

The key difference is that sales are limited by stock. If a store had 80 units but 120 customers wanted the product, sales show 80, and the 40 lost sales are invisible. This is called censored demand.

If I train a forecast on raw sales, the model learns that demand is 80, we order too little, and the stockout repeats. So I flag stockout days and either exclude them from training or estimate the true demand, for example from the selling rate before the stock ran out. That way the forecast reflects real customer demand, not just past stock levels.

</details>

---

# 6. How My Experience Connects

| My work                                          | Supply chain link                                                   |
| ------------------------------------------------ | ------------------------------------------------------------------- |
| Sales forecasting platform, **50,000+ daily transactions** | Demand forecasting is the input to safety stock, reorder points and planning |
| Demand-planning process optimised from **40 minutes to 6 minutes** using Pandas vectorisation and parallel batches | Same techniques make SKU × location calculations (safety stock, ROP, days of cover) fast at scale |
| Python, FastAPI, SQL                             | Build the APIs and data pipelines behind supply chain apps          |
| Power BI and Plotly dashboards                   | Show stock status, shortages and excess to planners                 |

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the heart of supply chain analytics is demand data, and that's where my experience connects most directly.

I've worked on a sales forecasting platform that processed more than 50,000 transactions a day. Forecasts like that are the input to everything in inventory planning: safety stock, reorder points and purchase quantities.

I also optimised a demand-planning process that used to take 40 minutes, bringing it down to 6 minutes by using Pandas vectorisation and running the work in parallel batches. The same approach applies to calculating safety stock, reorder points and days of cover for every SKU and location.

I haven't held a supply chain job title, but I understand the concepts and I've built the data and backend pieces these tools depend on.

</details>

---

# 7. Quick Revision – Cheat Sheet

| Question                         | One-line answer                                                                 |
| -------------------------------- | ------------------------------------------------------------------------------- |
| Supply chain?                    | Supplier → manufacturer → DC/warehouse → store → customer; info and money flow back |
| SKU?                             | One unique sellable item (product + size + colour)                              |
| Lead time?                       | Time from placing an order to stock being available                             |
| Stockout vs backorder?           | No stock when wanted vs order accepted and delivered later                      |
| Fill rate vs OTIF?               | Units served from stock vs orders on time **and** in full                       |
| Inventory turnover?              | COGS ÷ average inventory (₹1.2 cr ÷ ₹20 lakh = 6)                               |
| Days of cover?                   | On-hand ÷ average daily demand (600 ÷ 40 = 15 days)                             |
| Safety stock?                    | Z × σ_daily × √LT → 1.65 × 10 × 3 ≈ 50                                          |
| Safety stock with LT variability? | Z × √(LT × σ_d² + d² × σ_LT²) → ≈ 141 in the example                            |
| Reorder point?                   | Daily demand × LT + SS → 40 × 9 + 50 = 410                                      |
| EOQ?                             | √(2DS ÷ H) → √(2 × 12,000 × 500 ÷ 12) = 1,000                                   |
| ABC / XYZ?                       | ABC by value (80/15/5), XYZ by demand variability (CV)                          |
| Excess inventory?                | Days of cover > target, no sales in N days, above max level; rank by ₹ value    |
| Network optimisation?            | LP: which DC serves which store at min cost within capacity/service (PuLP, OR-Tools) |
| Route analysis?                  | Cost per unit, on-time %, load utilisation; re-plan = vehicle routing problem   |
| Most efficient DC?               | Scorecard normalised by volume: cost per order, cycle time, fill rate, OTIF, accuracy |
| Forecast methods?                | Naive → moving average → exponential smoothing → SARIMA/Prophet → ML with promo/holiday/price features |
| Forecast metrics?                | WAPE (preferred), MAPE, bias                                                    |
| Sales vs demand?                 | Sales are capped by stock (censored); demand can be higher – fix stockout days  |
| My link?                         | Forecasting platform (50,000+ daily transactions); demand planning 40 → 6 min   |
