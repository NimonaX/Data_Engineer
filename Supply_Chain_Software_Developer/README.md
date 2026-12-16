# Software Developer – Supply Chain Analytics – Interview Prep

Revision notes for the **Software Developer – Supply Chain Analytics** role. Most questions end with a collapsed **🎤 How to answer in the interview** block. Click the ▶ arrow to see a ready-to-speak answer.

This is not only a Data Engineer role. It combines:

1. **Python backend developer** – FastAPI, clean reusable code
2. **Data engineer** – ETL pipelines, SQL, analytical databases (ClickHouse, BigQuery, Redshift)
3. **Analytics application developer** – dashboards with Chart.js / D3.js on top of backend APIs
4. **Production support engineer** – debugging, logging, monitoring, retries
5. **AI application developer** – LLMs, agents, AI-assisted analytics

---

## Files

| #  | File | Covers | Priority |
| -- | ---- | ------ | -------- |
| 1  | [01_Python_Developer_QA.md](01_Python_Developer_QA.md) | Python fundamentals, coding questions, large files, concurrency, optimisation, reusable frameworks | Very high |
| 2  | [02_SQL_Analytical_Databases_QA.md](02_SQL_Analytical_Databases_QA.md) | SQL, window functions, query optimisation, ClickHouse, BigQuery, Redshift, columnar storage, sales & inventory design | Very high |
| 3  | [03_ETL_Data_Pipelines_QA.md](03_ETL_Data_Pipelines_QA.md) | ETL/ELT, validation, enrichment, incremental loads, restarts without duplicates, reusable ETL framework | Very high |
| 4  | [04_REST_API_Integration_QA.md](04_REST_API_Integration_QA.md) | REST basics, status codes, JWT, pagination, rate limits, retries with backoff, 10-vendor API design | Very high |
| 5  | [05_FastAPI_Backend_QA.md](05_FastAPI_Backend_QA.md) | FastAPI, Pydantic, dependency injection, JWT, background jobs, async, large uploads, data isolation | High |
| 6  | [06_Production_Debugging_Monitoring_QA.md](06_Production_Debugging_Monitoring_QA.md) | Debugging failed pipelines, structured logging, monitoring, alerts, DLQ, real production scenarios | Very high |
| 7  | [07_CICD_Git_Testing_QA.md](07_CICD_Git_Testing_QA.md) | CI/CD, GitHub Actions, merge vs rebase, pytest, mocking, environments, rollback, coding standards | High |
| 8  | [08_Dashboards_Visualization_QA.md](08_Dashboards_Visualization_QA.md) | Chart.js vs D3.js, dashboards from backend APIs, large data, filters, refresh, inventory visuals | Medium |
| 9  | [09_AI_LLM_QA.md](09_AI_LLM_QA.md) | LLM integration, LangChain, LangGraph, agents, tool calling, cost, AI for inventory analytics, safe SQL generation | Medium |
| 10 | [10_Supply_Chain_Domain_QA.md](10_Supply_Chain_Domain_QA.md) | Inventory optimisation, safety stock, reorder point, EOQ, excess inventory, network analysis, demand forecasting | Medium |
| 11 | [11_Projects_and_Top_Scenarios_QA.md](11_Projects_and_Top_Scenarios_QA.md) | Tell me about yourself, Auxilo and Fedfina project questions, ownership questions, top 15 scenarios | Very high |

The general theory (Python, Pandas, PySpark, ETL, data management, modelling, BI, AI) is in the [main notes folder](../README.md). These files link there instead of repeating it.

---

## Suggested revision order (2–3 days)

| Day | Revise |
| --- | ------ |
| 1 | 11 (introduction and projects) → 01 Python → 02 SQL & analytical databases |
| 2 | 03 ETL → 04 REST APIs → 06 Production debugging → 05 FastAPI |
| 3 | 07 CI/CD & testing → 10 Supply chain → 08 Dashboards → 09 AI → the top 15 scenarios in file 11 again |

## Gaps to close first

ClickHouse and analytical query optimisation (02), BigQuery vs Redshift (02), Chart.js / D3.js with REST APIs (08), safety stock and reorder point (10), pytest and mocking (07), and examples of owning requirements and technical decisions (11).
