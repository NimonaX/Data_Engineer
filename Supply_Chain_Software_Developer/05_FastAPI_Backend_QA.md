# FastAPI & Backend – Software Developer (Supply Chain Analytics) Interview Q&A

Simple, interview-ready answers on FastAPI and backend design: Pydantic, dependencies, PostgreSQL, JWT, async, background jobs, app structure, logging, security, and real scenarios like 2 GB uploads and 20-minute ETL jobs – with one small, tested example app.

> General REST concepts (methods, status codes, pagination, retries, idempotency) are in [04_REST_API_Integration_QA.md](04_REST_API_Integration_QA.md). Python basics: [01_Python_Developer_QA.md](01_Python_Developer_QA.md). Debugging in production: [06_Production_Debugging_Monitoring_QA.md](06_Production_Debugging_Monitoring_QA.md). Testing and CI/CD: [07_CICD_Git_Testing_QA.md](07_CICD_Git_Testing_QA.md).

## Table of Contents

1. [FastAPI Basics](#1-fastapi-basics)
2. [Database and Authentication](#2-database-and-authentication)
3. [Async, Concurrency and Background Work](#3-async-concurrency-and-background-work)
4. [App Structure, Logging and Security](#4-app-structure-logging-and-security)
5. [Scenario Questions](#5-scenario-questions)
6. [Complete Example App with Tests](#6-complete-example-app-with-tests)
7. [Quick Revision – Cheat Sheet](#7-quick-revision--cheat-sheet)

---

# 1. FastAPI Basics

## Q1. What is FastAPI?

**FastAPI** is a modern Python web framework for building APIs. It is built on two libraries:

- **Starlette** – the web part (routing, requests, responses, ASGI, async).
- **Pydantic** – data validation and serialisation using Python type hints.

You write normal Python functions with type hints, and FastAPI gives you **validation, JSON conversion, error responses and interactive docs** (`/docs` Swagger UI, `/redoc`) automatically.

```python
from fastapi import FastAPI

app = FastAPI(title="Inventory API")

@app.get("/health")
def health():
    return {"status": "ok"}

@app.get("/stock/{sku}")
def get_stock(sku: str, warehouse: str | None = None):   # path param + optional query param
    return {"sku": sku, "warehouse": warehouse}
```

Run it with `uvicorn main:app --reload`, then open `http://localhost:8000/docs`.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, FastAPI is a modern Python framework for building REST APIs. It's built on Starlette for the web layer and Pydantic for data validation.

The main idea is that I write normal functions with type hints, and FastAPI uses those hints to validate the request, convert the data, return clear 422 errors for bad input, and generate Swagger documentation automatically at `/docs`.

It also supports async natively, so it handles many concurrent I/O-bound requests efficiently, and it has built-in dependency injection for things like database sessions and authentication.

For a data team, it's a quick way to expose things like inventory or forecast data as clean, documented APIs that a dashboard or another service can call.

</details>

---

## Q2. Flask vs FastAPI

| Point              | Flask                                        | FastAPI                                             |
| ------------------ | -------------------------------------------- | --------------------------------------------------- |
| Interface          | WSGI (sync by design)                        | ASGI (async native, sync also supported)            |
| Validation         | Manual or extensions (marshmallow, WTForms)  | Built in with Pydantic + type hints                 |
| API docs           | Extensions (flasgger etc.)                   | Automatic Swagger / ReDoc from the code             |
| Dependency injection | No built-in system                         | Built in (`Depends`)                                |
| Performance        | Good                                         | Very good for I/O-heavy APIs (async)                |
| Error for bad input | You write it                                | Automatic 422 with field-level details              |
| Ecosystem / age    | Older, huge ecosystem, HTML templates, admin | Newer, focused on APIs                              |
| Best for           | Server-rendered web apps, existing Flask code | New JSON APIs, microservices, ML/data services     |

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, both are lightweight Python web frameworks, but they're designed differently.

Flask is older and based on WSGI, so it's synchronous by design. It's very flexible with a huge ecosystem, but validation, API docs and things like that come from extensions or my own code.

FastAPI is based on ASGI, so async is native. Validation comes built in through Pydantic and type hints, bad input automatically gets a clear 422 error, Swagger docs are generated from the code, and dependency injection is built in.

So for a new JSON API or a data service, like exposing inventory or forecast data, I'd choose FastAPI. For server-rendered web pages or an existing Flask codebase, Flask is still a good choice.

</details>

---

## Q3. What is Pydantic?

**Pydantic** validates and converts data using Python type hints. You define a class; Pydantic checks the incoming data, converts types where it safely can (`"5"` → `5`), and raises a clear error if something is wrong. Pydantic v2 has its core written in Rust, so it's fast.

```python
from datetime import date
from pydantic import BaseModel, Field, field_validator

class ShipmentIn(BaseModel):
    shipment_id: str
    sku: str = Field(min_length=3, max_length=20)
    qty: int = Field(gt=0)
    ship_date: date
    carrier: str | None = None                  # optional field

    @field_validator("sku")
    @classmethod
    def clean_sku(cls, v: str) -> str:
        return v.strip().upper()

s = ShipmentIn(shipment_id="S1", sku=" ab12 ", qty="5", ship_date="2026-03-01")
s.sku, s.qty, s.ship_date     # ('AB12', 5, datetime.date(2026, 3, 1))
s.model_dump()                # back to a dict (model_dump_json() for JSON)
```

**Where FastAPI uses it:**

| Use                    | Example                                                                  |
| ---------------------- | ------------------------------------------------------------------------ |
| Request body           | `def create(shipment: ShipmentIn)` – body is validated automatically     |
| Response model         | `response_model=UserOut` – only those fields are returned (e.g. no password hash) |
| Settings               | `pydantic-settings` `BaseSettings` reads env vars into a typed object ([Q13](#q13-how-do-you-structure-a-scalable-fastapi-application)) |
| ORM objects → JSON     | `model_config = ConfigDict(from_attributes=True)` ([Q7](#q7-how-do-you-connect-fastapi-to-postgresql)) |

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, Pydantic is a data validation library that uses Python type hints. I define a model class with fields and types, and Pydantic checks incoming data against it, converts safe types, like the string "5" to the integer 5, and raises a clear error listing every field that's wrong.

I can add constraints with `Field`, like a minimum length or a value greater than zero, and custom validators for cleaning, like trimming and upper-casing a SKU.

In FastAPI it's used everywhere: request bodies are validated automatically, response models control exactly which fields go back to the client, so I never leak something like a password hash, and `pydantic-settings` loads configuration from environment variables. Version 2 has a Rust core, so it's fast.

</details>

---

## Q4. What is dependency injection in FastAPI? (`Depends`)

A **dependency** is a function that FastAPI runs **before** your endpoint; its return value is passed into the endpoint. You declare *what you need*, FastAPI provides it.

**Typical dependencies:** database session, current user (from JWT), settings, pagination parameters, permission checks.

```python
from typing import Annotated
from fastapi import Depends, FastAPI, Query

app = FastAPI()

def pagination(limit: int = Query(50, le=500), offset: int = Query(0, ge=0)):
    return {"limit": limit, "offset": offset}

Page = Annotated[dict, Depends(pagination)]      # reusable type alias

@app.get("/shipments")
def list_shipments(page: Page):
    return {"page": page}          # GET /shipments?limit=1000 -> 422 (le=500)
```

| Feature                        | Why it helps                                                           |
| ------------------------------ | ---------------------------------------------------------------------- |
| Reuse                          | Write auth / DB / paging once, use in every endpoint                   |
| Dependencies can depend on others | `get_current_user` depends on `oauth2_scheme`; `require_admin` depends on `get_current_user` |
| `yield` dependencies           | Setup before, cleanup after – e.g. open DB session, always close it ([Q7](#q7-how-do-you-connect-fastapi-to-postgresql)) |
| Cached per request             | Same dependency used twice in one request runs only once               |
| Easy testing                   | `app.dependency_overrides[get_db] = get_test_db` swaps the real DB for a test one |

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, dependency injection in FastAPI means an endpoint declares what it needs, and FastAPI provides it, using `Depends`. A dependency is just a function that runs before the endpoint, and its result is passed in as a parameter.

I use it for common things like getting a database session, getting the current user from a JWT token, loading settings, or reading pagination parameters. I write that logic once and reuse it in every endpoint.

Dependencies can depend on other dependencies, so an admin check can build on the current-user check. With `yield`, I can do setup and cleanup, like always closing the DB session.

The biggest benefit for me is testing, because with `dependency_overrides` I can replace the real database or user with test versions.

</details>

---

## Q5. How does request validation work?

Every input is typed, so FastAPI validates **path params, query params, headers and the JSON body** before your code runs. If anything is wrong, it returns **422 Unprocessable Entity** with the exact field and reason – your function is never called.

```python
from datetime import date
from typing import Annotated
from fastapi import FastAPI, Path, Query
from pydantic import BaseModel, Field, model_validator

app = FastAPI()

class OrderIn(BaseModel):
    sku: str = Field(pattern=r"^[A-Z0-9-]{3,20}$")
    qty: int = Field(gt=0, le=10_000)
    order_date: date
    delivery_date: date

    @model_validator(mode="after")                  # rule across two fields
    def check_dates(self):
        if self.delivery_date < self.order_date:
            raise ValueError("delivery_date must be on or after order_date")
        return self

@app.post("/warehouses/{warehouse_id}/orders", status_code=201)
def create_order(
    warehouse_id: Annotated[int, Path(gt=0)],                               # path
    order: OrderIn,                                                         # JSON body
    priority: Annotated[str, Query(pattern="^(normal|express)$")] = "normal",   # query
):
    return {"warehouse_id": warehouse_id, "priority": priority, **order.model_dump()}
```

Sending `qty: 0` returns:

```json
{"detail": [{"type": "greater_than", "loc": ["body", "qty"],
             "msg": "Input should be greater than 0", "input": 0, "ctx": {"gt": 0}}]}
```

| Where the value comes from | How FastAPI knows                                   |
| -------------------------- | --------------------------------------------------- |
| Path                       | Name appears in the route: `/orders/{order_id}`     |
| Query                      | Simple type (`int`, `str`) not in the path          |
| Body                       | A Pydantic model parameter                          |
| Header / Cookie / Form / File | `Header()`, `Cookie()`, `Form()`, `UploadFile`   |

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, request validation in FastAPI is driven by type hints. Path parameters, query parameters and headers are validated from their types and from helpers like `Path` and `Query`, and the JSON body is validated by a Pydantic model.

I can add constraints, like quantity greater than zero, a regex pattern for SKUs, or an allowed list of priority values. For rules across fields, like delivery date not before order date, I use a model validator.

If anything fails, FastAPI returns a 422 response with the exact location and reason for each error, and my endpoint is never called. That keeps bad data out of the database and keeps the endpoint code clean, because it only deals with valid data.

</details>

---

## Q6. How do you handle exceptions in FastAPI?

| Tool                                    | Use for                                                          |
| --------------------------------------- | ---------------------------------------------------------------- |
| `raise HTTPException(404, "...")`       | Expected errors inside endpoints (not found, forbidden, conflict) |
| Custom exception + `@app.exception_handler` | Domain errors from the service layer, with one consistent JSON format |
| Handler for `RequestValidationError`    | Change the default 422 format if the team needs a standard error shape |
| Catch-all handler for `Exception`       | Log the full error, return a safe generic 500 (no stack trace to the client) |

```python
import logging
from fastapi import FastAPI, HTTPException, Request
from fastapi.responses import JSONResponse

log = logging.getLogger("api")
app = FastAPI()

class InsufficientStock(Exception):                     # domain error – no HTTP inside
    def __init__(self, sku: str, available: int):
        self.sku, self.available = sku, available

@app.exception_handler(InsufficientStock)
async def insufficient_stock_handler(request: Request, exc: InsufficientStock):
    return JSONResponse(status_code=409, content={
        "error": "insufficient_stock", "sku": exc.sku, "available": exc.available})

@app.exception_handler(Exception)
async def unhandled_error_handler(request: Request, exc: Exception):
    log.exception("Unhandled error on %s %s", request.method, request.url.path)
    return JSONResponse(status_code=500, content={"error": "internal_error"})

STOCK = {"SKU-1": 5}

@app.post("/reserve/{sku}")
def reserve(sku: str, qty: int):
    if sku not in STOCK:
        raise HTTPException(status_code=404, detail="SKU not found")
    if qty > STOCK[sku]:
        raise InsufficientStock(sku, STOCK[sku])
    STOCK[sku] -= qty
    return {"sku": sku, "remaining": STOCK[sku]}
```

**Status codes to use:** 400 bad request · 401 not logged in · 403 logged in but not allowed · 404 not found · 409 conflict (e.g. not enough stock, duplicate) · 422 validation · 429 rate limited · 500 our bug · 503 dependency down.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, there are two kinds of errors: expected ones and unexpected ones.

For expected errors inside an endpoint, like a SKU not found, I raise `HTTPException` with the right status code and a clear message.

For business errors that come from the service layer, like not enough stock, I create custom exception classes and register handlers with `@app.exception_handler`. That keeps HTTP details out of the business logic and gives every error the same JSON shape, for example a 409 with the SKU and available quantity.

For unexpected errors, I add a catch-all handler that logs the full traceback with the request path, but returns only a generic 500 message, so internal details never leak to the client.

</details>

---

# 2. Database and Authentication

## Q7. How do you connect FastAPI to PostgreSQL?

**Pattern:** one **engine** with a **connection pool** per process, and one **session per request** given by a `yield` dependency, so it's always closed.

**`db.py`:**

```python
import os
from sqlalchemy import create_engine
from sqlalchemy.orm import DeclarativeBase, sessionmaker

engine = create_engine(
    os.environ["DATABASE_URL"],        # e.g. postgresql+psycopg://app_user:***@host:5432/supply
    pool_size=10,                      # connections kept open
    max_overflow=20,                   # extra connections under load (max 30 per process)
    pool_pre_ping=True,                # replace dead connections before use
    pool_recycle=1800,                 # recycle connections every 30 min
)
SessionLocal = sessionmaker(bind=engine, autoflush=False, expire_on_commit=False)

class Base(DeclarativeBase):
    pass

def get_db():
    with SessionLocal() as db:         # one session per request, always closed
        yield db
```

**Model, schema and endpoints (SQLAlchemy 2.0 style):**

```python
from typing import Annotated
from fastapi import Depends, FastAPI, HTTPException
from pydantic import BaseModel, ConfigDict
from sqlalchemy import String, select
from sqlalchemy.orm import Mapped, Session, mapped_column

class Inventory(Base):                             # table
    __tablename__ = "inventory"
    id: Mapped[int] = mapped_column(primary_key=True)
    sku: Mapped[str] = mapped_column(String(20), index=True)
    warehouse: Mapped[str] = mapped_column(String(10))
    qty: Mapped[int]

class InventoryItem(BaseModel):                    # API schema
    model_config = ConfigDict(from_attributes=True)    # can read ORM objects
    sku: str
    warehouse: str
    qty: int

DB = Annotated[Session, Depends(get_db)]
app = FastAPI()

@app.get("/inventory/{sku}", response_model=list[InventoryItem])
def get_inventory(sku: str, db: DB):
    rows = db.scalars(select(Inventory).where(Inventory.sku == sku)).all()   # parameterised – safe
    if not rows:
        raise HTTPException(404, "SKU not found")
    return rows

@app.post("/inventory", response_model=InventoryItem, status_code=201)
def add_inventory(item: InventoryItem, db: DB):
    row = Inventory(**item.model_dump())
    db.add(row)
    db.commit()
    return row
```

| Point | What to say |
| ----- | ----------- |
| Pool size | `pool_size + max_overflow` × number of workers/containers must stay below Postgres `max_connections` – use **PgBouncer / RDS Proxy** when scaling out |
| Sync vs async | Sync engine + plain `def` endpoints is simple and safe. For `async def` endpoints use `create_async_engine("postgresql+asyncpg://...")` + `AsyncSession` |
| Schema changes | **Alembic** migrations, not `create_all` in production |
| Credentials | From env vars / AWS Secrets Manager, never in code |
| Bulk loads | `COPY` or `insert().values([...])` in batches, not one `INSERT` per row |

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the standard approach is SQLAlchemy 2.0 with one engine per process and one session per request.

The engine is created once at startup from a `DATABASE_URL` that comes from environment variables or Secrets Manager, and it holds a connection pool. I set the pool size and overflow, and enable `pool_pre_ping` so dead connections are replaced automatically.

Then I write a `get_db` dependency that opens a session, yields it to the endpoint, and always closes it afterwards. Endpoints just declare `db` as a parameter, and I use `select` queries, which are parameterised and safe from SQL injection.

When scaling out, I make sure the total connections across all workers stays below Postgres's limit, using PgBouncer or RDS Proxy if needed, and I manage schema changes with Alembic.

</details>

---

## Q8. How do you implement JWT authentication?

**Flow:**

1. User logs in at `POST /token` → server checks the **password hash** (bcrypt/argon2) → returns a signed **JWT**.
2. Client sends it on every call: `Authorization: Bearer <token>`.
3. A dependency **verifies the signature and expiry** and returns the current user. No DB session lookup needed – the token is self-contained.

```python
import os
from datetime import datetime, timedelta, timezone
from typing import Annotated
import jwt
from fastapi import Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer
from pydantic import BaseModel

SECRET_KEY = os.environ["JWT_SECRET"]          # from Secrets Manager / env, never in code
ALGORITHM = "HS256"
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")   # reads the Bearer header

class User(BaseModel):
    id: str
    tenant_id: str

def create_access_token(user_id: str, tenant_id: str, minutes: int = 30) -> str:
    now = datetime.now(timezone.utc)
    payload = {"sub": user_id, "tenant": tenant_id, "iat": now,
               "exp": now + timedelta(minutes=minutes)}
    return jwt.encode(payload, SECRET_KEY, algorithm=ALGORITHM)

def get_current_user(token: Annotated[str, Depends(oauth2_scheme)]) -> User:
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])   # checks signature + exp
    except jwt.ExpiredSignatureError:
        raise HTTPException(status.HTTP_401_UNAUTHORIZED, "Token expired",
                            headers={"WWW-Authenticate": "Bearer"})
    except jwt.InvalidTokenError:
        raise HTTPException(status.HTTP_401_UNAUTHORIZED, "Invalid token",
                            headers={"WWW-Authenticate": "Bearer"})
    return User(id=payload["sub"], tenant_id=payload["tenant"])

CurrentUser = Annotated[User, Depends(get_current_user)]

@app.get("/me")
def me(user: CurrentUser):
    return user
```

**Points interviewers like:**

- A JWT is **signed, not encrypted** – anyone can read the payload, so never put secrets in it.
- Always pass `algorithms=[...]` to `decode` – this blocks "alg: none" / algorithm-swap attacks.
- **Short expiry** (15–60 min) + refresh tokens; revoke by rotating keys or a deny-list.
- With an identity provider (Cognito, Azure AD, Okta) the token is **RS256** – verify it with the provider's **public key (JWKS)** and also check `aud` and `iss`.
- Full working login + protected route: see the [example app](#6-complete-example-app-with-tests).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, JWT authentication works in three steps. The user logs in with a username and password, the server checks the password hash and returns a signed token with the user id, tenant and an expiry time. Then the client sends that token in the `Authorization` header as a Bearer token on every request.

In FastAPI, I use `OAuth2PasswordBearer` to read the header, and a `get_current_user` dependency that decodes the token with PyJWT. Decoding verifies the signature and the expiry, and if either fails I return 401. Protected endpoints just depend on the current user.

I keep the secret in Secrets Manager, always pin the allowed algorithm, keep expiry short, and remember that a JWT is signed, not encrypted, so I never put sensitive data inside it.

</details>

---

# 3. Async, Concurrency and Background Work

## Q9. Background tasks – `BackgroundTasks` vs a real queue

```python
from fastapi import BackgroundTasks

def send_reorder_alert(sku: str, email: str):
    ...                                          # runs AFTER the response is sent

@app.post("/stock/{sku}/low")
def report_low_stock(sku: str, bg: BackgroundTasks):
    bg.add_task(send_reorder_alert, sku, "buyer@example.com")
    return {"status": "accepted"}                # client doesn't wait for the email
```

| Point              | FastAPI `BackgroundTasks`                        | Real queue (Celery, RQ, AWS SQS + worker)              |
| ------------------ | ------------------------------------------------ | ------------------------------------------------------ |
| Where it runs      | Same process as the API, after the response      | Separate worker processes / containers                 |
| Survives restart / deploy? | No – lost if the process dies            | Yes – the message stays in the queue                   |
| Retries            | No (write them yourself)                         | Built in (retry count, backoff, dead-letter queue)     |
| Scaling            | Competes with API requests for CPU/memory        | Scale workers separately from the API                  |
| Visibility         | None                                             | Queue length, failures, flower/CloudWatch dashboards   |
| Good for           | Short, non-critical work: email, audit log, cache refresh | Long or important work: ETL, imports, reports, ML scoring |

**Rule of thumb:** if losing the task would hurt, or it takes more than a few seconds, use a queue.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, FastAPI's `BackgroundTasks` lets me run a function after the response has been sent, so the client doesn't wait. It's great for small things like sending an email, writing an audit log or refreshing a cache.

But it runs inside the same API process. If the process restarts or a deployment happens, the task is simply lost, there are no retries, and heavy tasks steal CPU and memory from API requests.

For anything long-running or important, like an ETL job, a file import or a report, I use a real queue, like Celery or RQ with Redis, or AWS SQS with a worker. The message is stored durably, workers scale independently, and I get retries, dead-letter queues and monitoring.

</details>

---

## Q10. What is asynchronous programming?

**Async** lets one thread handle many tasks by switching to another task **while one is waiting** for I/O (DB, API, disk). An **event loop** manages the switching. It's **concurrency** (overlapping waits), not parallel CPU work.

```python
import asyncio
import time

async def get_stock(warehouse):
    await asyncio.sleep(1)                       # stands for a DB / API call
    return {warehouse: 100}

async def main():
    start = time.perf_counter()
    results = await asyncio.gather(get_stock("PUNE"), get_stock("DELHI"), get_stock("CHENNAI"))
    print(results, round(time.perf_counter() - start, 1), "s")   # ~1.0 s, not 3 s

asyncio.run(main())
```

| Sync                                     | Async                                               |
| ---------------------------------------- | --------------------------------------------------- |
| One task waits → the thread waits        | One task waits → the loop runs another task         |
| 3 calls × 1 s = 3 s                      | 3 calls × 1 s ≈ 1 s                                 |
| Simple, works with every library         | Needs async libraries (`httpx`, `asyncpg`, `aioboto3`) |
| Fine for CPU work and low traffic        | Best for many I/O-bound requests                    |

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, asynchronous programming lets a single thread handle many tasks at the same time by switching between them while they're waiting on I/O, like a database query or an API call. An event loop manages that switching.

So if I need stock from three warehouses and each call takes one second, synchronous code takes three seconds, but with async and `asyncio.gather` all three waits overlap and it takes about one second.

It's important to say this is concurrency, not parallelism. Async doesn't make CPU-heavy work faster, it only helps when the program spends time waiting. For CPU-heavy work I'd use multiprocessing or a separate worker.

</details>

---

## Q11. `async` vs `await`

| Keyword     | What it does                                                                                  |
| ----------- | --------------------------------------------------------------------------------------------- |
| `async def` | Defines a **coroutine**. Calling it does **not** run it – it returns a coroutine object       |
| `await`     | Runs an awaitable and **pauses this coroutine** until it's done, giving control back to the event loop so other tasks can run |

- `await` can only be used **inside** `async def`.
- You can only `await` awaitables (coroutines, tasks, futures) – not `requests.get` or `time.sleep`.
- **Common bug 1:** forgetting `await` → you get a coroutine object and a "never awaited" warning, not the result.
- **Common bug 2:** calling blocking code (`time.sleep`, `requests`, a sync DB driver) inside `async def` → it freezes the whole event loop ([Q12](#q12-how-does-fastapi-handle-many-concurrent-requests)).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, `async def` defines a coroutine, which is a function that can pause and resume. Calling it doesn't run it straight away, it returns a coroutine object that the event loop runs.

`await` is used inside an async function to wait for another awaitable, like an async database query. While it waits, the coroutine pauses and hands control back to the event loop, which can run other requests in the meantime.

The two mistakes I watch for are forgetting `await`, which gives you a coroutine object instead of the result, and calling blocking code like `requests` or `time.sleep` inside an async function, which blocks the whole event loop and every other request.

</details>

---

## Q12. How does FastAPI handle many concurrent requests?

**The key rule: never block the event loop.**

| Endpoint type | Where it runs | Use it when |
| ------------- | ------------- | ----------- |
| `async def`   | On the event loop (one thread) | You only use **async** libraries: `httpx.AsyncClient`, `asyncpg`, async SQLAlchemy |
| `def`         | In a **threadpool** (default 40 threads) – the loop stays free | You use **blocking** libraries: `requests`, `psycopg`, sync SQLAlchemy, `boto3`, Pandas |

```python
import asyncio
import time
from fastapi import FastAPI

app = FastAPI()

@app.get("/bad")
async def bad():
    time.sleep(2)               # blocking call in async def – EVERY other request waits
    return {"ok": True}

@app.get("/good-async")
async def good_async():
    await asyncio.sleep(2)      # non-blocking – other requests keep running
    return {"ok": True}

@app.get("/good-sync")
def good_sync():
    time.sleep(2)               # plain def -> runs in the threadpool, loop stays free
    return {"ok": True}
```

(Tested: 5 requests at once → `/bad` took ~5× longer than `/good-async` and `/good-sync`.)

**Scaling layers:**

1. **Inside one process** – async endpoints, or `def` endpoints in the threadpool; blocking call in async code → `await asyncio.to_thread(func)`.
2. **Several worker processes** – `uvicorn main:app --workers 4` or `gunicorn -k uvicorn.workers.UvicornWorker -w 4` (≈ one per CPU core) – uses all cores.
3. **Several containers** behind a load balancer (ECS / Kubernetes) with **autoscaling** – the app must be **stateless** (no in-memory sessions or jobs).
4. **Protect shared resources** – DB connection pool + PgBouncer/RDS Proxy, Redis cache for hot reads, rate limiting, timeouts on every outbound call.
5. **Move heavy work out** – CPU-heavy or long tasks go to a queue + workers ([Q18](#q18-a-20-minute-etl-task--should-it-run-inside-the-api-request)).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, FastAPI handles concurrency at a few levels, and the main rule is to never block the event loop.

If an endpoint is `async def`, it runs on the event loop, so I must only use async libraries inside it. One blocking call, like `time.sleep` or `requests`, freezes every other request. If I need blocking libraries, I write a normal `def` endpoint, and FastAPI runs it in a threadpool so the loop stays free.

Next, I run several worker processes with Uvicorn or Gunicorn, roughly one per CPU core, and then several stateless containers behind a load balancer with autoscaling.

Finally, I protect shared resources with a properly sized connection pool, caching and rate limits, and move heavy or long work to a queue.

</details>

---

# 4. App Structure, Logging and Security

## Q13. How do you structure a scalable FastAPI application?

Split by **responsibility** (layers), so each part is small, testable and replaceable.

```text
inventory-api/
├── app/
│   ├── main.py                 # create app, include routers, middleware, exception handlers
│   ├── core/
│   │   ├── config.py           # Settings from env vars (pydantic-settings)
│   │   ├── security.py         # JWT create/verify, password hashing
│   │   └── logging.py          # log format, request-id filter
│   ├── db/
│   │   ├── session.py          # engine, SessionLocal, get_db
│   │   └── models.py           # SQLAlchemy tables
│   ├── schemas/                # Pydantic request/response models
│   │   └── inventory.py
│   ├── repositories/           # DB queries only
│   │   └── inventory_repo.py
│   ├── services/               # business logic – no HTTP, no SQL details
│   │   └── inventory_service.py
│   ├── api/
│   │   ├── deps.py             # shared dependencies: DB session, current user
│   │   └── v1/
│   │       ├── inventory.py    # APIRouter – thin endpoints
│   │       └── jobs.py
│   └── workers/
│       └── etl_worker.py       # queue consumers for long jobs
├── migrations/                 # Alembic
├── tests/
│   ├── conftest.py             # TestClient, test DB, dependency_overrides
│   └── test_inventory.py
├── pyproject.toml
└── Dockerfile
```

**Request flow:** router (HTTP in/out) → service (rules) → repository (SQL) → database.

```python
# app/api/v1/inventory.py – thin endpoint, logic lives in the service
from fastapi import APIRouter

router = APIRouter(prefix="/inventory", tags=["inventory"])

@router.get("/{sku}", response_model=list[InventoryItem])
def get_inventory(sku: str, db: DB, user: CurrentUser):
    return inventory_service.get_stock(db, sku=sku, tenant_id=user.tenant_id)

# app/main.py
from fastapi import FastAPI

app = FastAPI(title="Inventory API")
app.include_router(router, prefix="/api/v1")     # -> GET /api/v1/inventory/{sku}
```

```python
# app/core/config.py – typed settings read from environment variables / .env
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env")
    database_url: str                     # DATABASE_URL
    jwt_secret: str                       # JWT_SECRET
    jwt_expire_minutes: int = 30
    allowed_origins: list[str] = []       # ALLOWED_ORIGINS='["https://dash.example.com"]'

settings = Settings()
```

- **Version the API** (`/api/v1`) so you can change it without breaking dashboards.
- **Stateless app** – no data kept in memory between requests, so you can run many copies.
- **Tests** use `TestClient` + `dependency_overrides` for a test DB and a fake user.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a scalable FastAPI app is organised by layers, so each part has one job.

Routers are thin and only handle HTTP, meaning parameters, status codes and response models. Business logic lives in services, which don't know about HTTP. Database queries live in repositories. Pydantic schemas are kept separate from SQLAlchemy models, and a `core` folder holds config, security and logging. Settings come from environment variables through `pydantic-settings`.

Shared dependencies like the DB session and current user sit in one `deps` file, and long-running jobs live in a separate workers package that consumes a queue.

I version the API under `/api/v1`, keep the app stateless so it can run as many containers, use Alembic for migrations, and write tests with `TestClient` and dependency overrides.

</details>

---

## Q14. How do you log API requests?

Use **middleware** – it runs around every request. Give each request a **request id** and log method, path, status and duration in one line.

```python
import logging
import time
import uuid
from fastapi import FastAPI, Request

log = logging.getLogger("api")
app = FastAPI()

@app.middleware("http")
async def log_requests(request: Request, call_next):
    request_id = request.headers.get("X-Request-ID") or str(uuid.uuid4())
    request.state.request_id = request_id               # endpoints can use it too
    start = time.perf_counter()
    try:
        response = await call_next(request)
    except Exception:
        log.exception("request_id=%s %s %s failed", request_id, request.method, request.url.path)
        raise
    duration_ms = (time.perf_counter() - start) * 1000
    response.headers["X-Request-ID"] = request_id         # client can quote it in a support ticket
    log.info("request_id=%s method=%s path=%s status=%s duration_ms=%.1f",
             request_id, request.method, request.url.path, response.status_code, duration_ms)
    return response
```

- Pass the request id to downstream calls and background jobs – one id links the whole story.
- Log **JSON** to stdout → CloudWatch / ELK; then you can search `status>=500` or slow requests.
- **Never log** passwords, tokens, full request bodies with personal data.
- Add **metrics** (request count, error rate, p95 latency) and tracing (OpenTelemetry) – see [06_Production_Debugging_Monitoring_QA.md](06_Production_Debugging_Monitoring_QA.md).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the cleanest way is an HTTP middleware, because it runs around every request in one place.

In the middleware I take the request id from the `X-Request-ID` header, or generate a new UUID, and store it on the request state. I start a timer, call the next handler, and then log one structured line with the request id, method, path, status code and duration. I also return the request id in the response header, so if a user reports a problem, I can find the exact request in the logs.

If an exception happens, I log it with the traceback and the same request id. I log as JSON to CloudWatch, never log tokens or personal data, and add metrics like error rate and p95 latency for alerting.

</details>

---

## Q15. How do you secure backend APIs?

| Area | What to do |
| ---- | ---------- |
| **Authentication** | JWT / OAuth2 via an identity provider (Cognito, Azure AD); short-lived tokens ([Q8](#q8-how-do-you-implement-jwt-authentication)) |
| **Authorisation** | Check roles/scopes **and** ownership on every query – filter by user/tenant ([Q20](#q20-how-do-you-prevent-users-from-accessing-each-others-data)) |
| **Transport** | HTTPS only (TLS at the load balancer / API Gateway) |
| **Input validation** | Pydantic models, max lengths, max upload size, allowed values |
| **SQL injection** | ORM or parameterised queries – never build SQL with f-strings from user input |
| **Secrets** | Env vars / AWS Secrets Manager, rotated; nothing in git |
| **CORS** | Allow only your dashboard's origins, not `*` with credentials |
| **Rate limiting** | API Gateway / WAF / `slowapi` – protects against abuse and accidental loops |
| **Errors** | Generic messages to the client, details only in logs |
| **Least privilege** | DB user with only needed grants; IAM role with only needed S3 buckets |
| **Dependencies** | `pip-audit` / Dependabot; keep FastAPI, Pydantic, etc. up to date |
| **Docs & audit** | Protect or disable `/docs` in production; audit log of who changed what |

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI(docs_url=None, redoc_url=None)            # hide docs in production
app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://dashboard.example.com"],    # only our front-end
    allow_methods=["GET", "POST"],
    allow_headers=["Authorization", "Content-Type"],
)
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, securing an API means several layers, not one setting.

First, authentication, usually JWT tokens from an identity provider with short expiry, and authorisation on every request, meaning I check the user's role and also filter every query by the user or tenant, so nobody can see someone else's data.

Then I protect the inputs: HTTPS only, Pydantic validation with size limits, and parameterised queries through the ORM, so there's no SQL injection. Secrets live in Secrets Manager, not in code.

Around the app, I restrict CORS to our own front-end, add rate limiting at the API gateway, return generic error messages, and give the database user and IAM role only the permissions they need. Finally I keep dependencies patched and keep audit logs.

</details>

---

# 5. Scenario Questions

## Q16. How would you handle 1,000 concurrent requests?

**First ask:** what do the requests do? Reads or writes? Fast DB lookups, slow external APIs, or heavy calculations? Then work through the layers:

| Layer | Action |
| ----- | ------ |
| **Endpoint code** | I/O-bound → `async def` with async clients, or `def` (threadpool). Never block the event loop ([Q12](#q12-how-does-fastapi-handle-many-concurrent-requests)) |
| **Threadpool** | Many slow sync endpoints? The default limit is 40 threads – raise it, or move to async |
| **Processes** | Multiple Uvicorn/Gunicorn workers per container (≈ CPU cores) |
| **Instances** | Several containers behind a load balancer, **autoscaling** on CPU / request count |
| **Database** | 1,000 requests must **not** mean 1,000 connections – connection pool + PgBouncer / RDS Proxy; indexes on filter columns; read replica for heavy reads |
| **Caching** | Redis (or in-process `lru_cache` for reference data like warehouse lists) for hot, rarely-changing reads |
| **Heavy work** | Push to a queue, return 202 ([Q18](#q18-a-20-minute-etl-task--should-it-run-inside-the-api-request)) |
| **Protection** | Timeouts on outbound calls, rate limits, pagination limits on list endpoints |
| **Prove it** | Load test with Locust / k6 – watch p95 latency, error rate, CPU, DB connections |

Raising the threadpool limit for sync endpoints:

```python
from contextlib import asynccontextmanager
import anyio
from fastapi import FastAPI

@asynccontextmanager
async def lifespan(app: FastAPI):
    anyio.to_thread.current_default_thread_limiter().total_tokens = 100   # default is 40
    yield

app = FastAPI(lifespan=lifespan)
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, I'd first find out what those requests do, because the answer for fast reads is different from slow external calls or heavy calculations.

At the code level, I make sure nothing blocks the event loop: async endpoints with async clients, or plain `def` endpoints running in the threadpool. Then I run multiple workers per container and several containers behind a load balancer with autoscaling.

The real bottleneck is usually the database, so I use a connection pool with PgBouncer or RDS Proxy, proper indexes, and a cache like Redis for hot reads. Anything heavy goes to a queue and returns 202. I add timeouts, rate limits and pagination limits.

Finally, I'd prove it with a load test using Locust or k6, and watch p95 latency, error rate and database connections.

</details>

---

## Q17. A user uploads a 2 GB CSV – how do you handle it?

**Never** `await file.read()` the whole file – that puts 2 GB in memory per upload. Two good designs:

**Option A – stream through the API to disk/S3 in chunks, then process as a job:**

```python
import uuid
from pathlib import Path
from fastapi import FastAPI, HTTPException, UploadFile

app = FastAPI()
UPLOAD_DIR = Path("uploads")          # in production: a mounted volume, or stream to S3
UPLOAD_DIR.mkdir(exist_ok=True)
CHUNK = 1024 * 1024                    # 1 MB
MAX_BYTES = 3 * 1024**3                # 3 GB limit

@app.post("/uploads", status_code=202)
def upload_csv(file: UploadFile):      # plain def -> blocking file I/O runs in the threadpool
    if not file.filename.lower().endswith(".csv"):
        raise HTTPException(400, "Only CSV files are allowed")
    upload_id = str(uuid.uuid4())
    dest = UPLOAD_DIR / f"{upload_id}.csv"
    size = 0
    try:
        with dest.open("wb") as out:
            while chunk := file.file.read(CHUNK):     # 1 MB at a time – never the whole file
                size += len(chunk)
                if size > MAX_BYTES:
                    raise HTTPException(413, "File too large")
                out.write(chunk)
    except HTTPException:
        dest.unlink(missing_ok=True)
        raise
    job_id = enqueue_import(upload_id, str(dest))    # create job row + send to queue (Q18/Q19)
    return {"upload_id": upload_id, "job_id": job_id, "bytes": size}
```

**Option B (best for big files) – pre-signed S3 URL: the browser uploads straight to S3, the API never touches the bytes:**

```python
import uuid
import boto3

s3 = boto3.client("s3")

@app.post("/uploads/presign")
def presign_upload(filename: str, user: CurrentUser):
    key = f"uploads/{user.tenant_id}/{uuid.uuid4()}/{filename}"
    url = s3.generate_presigned_url(
        "put_object",
        Params={"Bucket": BUCKET, "Key": key, "ContentType": "text/csv"},
        ExpiresIn=900,                                  # valid for 15 minutes
    )
    return {"upload_url": url, "key": key}
```

Then an **S3 event** (→ SQS / Lambda) or a `POST /uploads/{key}/complete` call starts the processing job.

**Processing the file (in the worker, not the request):** read in chunks (Pandas `chunksize`, DuckDB, or Glue/Spark), validate each chunk, write bad rows to a reject file, bulk-load good rows with `COPY` into a staging table, then merge – and update job progress ([Q19](#q19-how-do-you-track-job-status-for-long-running-pipelines)).

| Point | Option A – through the API | Option B – pre-signed S3 |
| ----- | -------------------------- | ------------------------ |
| API memory / workers | Low memory, but a worker is busy for the whole upload | API not involved in the transfer |
| Large files | OK up to a few GB | Best – S3 multipart for > 5 GB, resumable |
| Extra setup | None | S3 bucket, CORS on bucket, event trigger |

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the main rule is to never read the whole file into memory, and never process it inside the request.

If the upload goes through the API, I use `UploadFile` and copy it in chunks of about one megabyte to disk or S3, with a file type check and a size limit, so memory stays small. Then I create a job and return 202 with the job id.

For a 2 GB file, my preferred design is a pre-signed S3 URL. The API only gives the client a short-lived upload URL, the browser uploads directly to S3, and an S3 event triggers the processing. That way the API isn't busy for minutes moving bytes.

The processing runs in a worker: read in chunks, validate, reject bad rows with reasons, bulk-load with `COPY`, and update job progress so the user can track it.

</details>

---

## Q18. A 20-minute ETL task – should it run inside the API request?

**No.** Reasons:

- Load balancers and gateways time out first (AWS ALB default 60 s, API Gateway ~29 s) – the client gets an error even if the job continues.
- An API worker is blocked for 20 minutes, so fewer requests can be served.
- If the client disconnects, the pod restarts or a deploy happens, the work is lost – no retries.
- No way for the user to see progress.

**Correct pattern – asynchronous job:** `POST` creates a job → puts a message on a queue → returns **202 Accepted** + `job_id` straight away → a worker runs the ETL and updates the job → client polls `GET /jobs/{id}` (or gets a webhook / notification).

```python
from fastapi import Response

@app.post("/etl-runs", status_code=202)
def start_etl(response: Response, db: DB, user: CurrentUser):
    job = Job(kind="inventory_etl", owner_id=user.id)    # status = "queued"
    db.add(job)
    db.commit()
    send_to_queue({"job_id": job.id})                    # SQS / Celery / RQ
    response.headers["Location"] = f"/jobs/{job.id}"
    return {"job_id": job.id, "status": job.status}
```

- **Idempotency:** accept an `Idempotency-Key` header (or check "a run for this date is already queued") so a double-click doesn't start two ETLs.
- The worker could also be **AWS Glue, Step Functions, Airflow or ECS tasks** – the API just triggers it and stores the run id.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, no, a 20-minute job should never run inside the request. The load balancer or API gateway would time out long before it finishes, an API worker would be blocked the whole time, and if the client disconnects or the service restarts, the work is lost with no retry.

Instead, I use an asynchronous job pattern. The POST endpoint creates a job record with status queued, sends a message to a queue like SQS or Celery, and immediately returns 202 Accepted with the job id.

A separate worker picks up the message, runs the ETL, and updates the job's status and progress. The client polls a status endpoint, or gets a notification when it's done. I also make the trigger idempotent, so a double-click doesn't start two runs.

</details>

---

## Q19. How do you track job status for long-running pipelines?

**A `jobs` table** that the API creates and the worker updates:

| Column | Meaning |
| ------ | ------- |
| `id` | UUID returned to the client |
| `kind` / `params` | What to run (e.g. `inventory_etl`, date, file key) |
| `owner_id` / `tenant_id` | Who started it – used for access checks |
| `status` | `queued` → `running` → `succeeded` / `failed` |
| `progress`, `rows_processed` | 0–100 %, counts for the UI |
| `error` | Short error message if failed (full traceback in logs) |
| `created_at`, `started_at`, `finished_at` | Timing, SLA checks, "stuck job" detection |

```python
import uuid
from datetime import datetime, timezone
from pydantic import BaseModel, ConfigDict
from sqlalchemy import DateTime, String, Text, func, select
from sqlalchemy.orm import Mapped, mapped_column

class Job(Base):
    __tablename__ = "jobs"
    id: Mapped[str] = mapped_column(String(36), primary_key=True, default=lambda: str(uuid.uuid4()))
    kind: Mapped[str] = mapped_column(String(50))
    owner_id: Mapped[str] = mapped_column(String(50), index=True)
    status: Mapped[str] = mapped_column(String(20), default="queued")
    progress: Mapped[int] = mapped_column(default=0)
    rows_processed: Mapped[int] = mapped_column(default=0)
    error: Mapped[str | None] = mapped_column(Text)
    created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=func.now())
    started_at: Mapped[datetime | None] = mapped_column(DateTime(timezone=True))
    finished_at: Mapped[datetime | None] = mapped_column(DateTime(timezone=True))

class JobOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    id: str
    kind: str
    status: str
    progress: int
    rows_processed: int
    error: str | None
    created_at: datetime
    finished_at: datetime | None

@app.get("/jobs/{job_id}", response_model=JobOut)
def get_job(job_id: str, db: DB, user: CurrentUser):
    job = db.scalar(select(Job).where(Job.id == job_id, Job.owner_id == user.id))
    if job is None:
        raise HTTPException(404, "Job not found")
    return job
```

**The worker updates the row as it goes:**

```python
def run_inventory_etl(job_id: str):
    with SessionLocal() as db:
        job = db.get(Job, job_id)
        job.status, job.started_at = "running", datetime.now(timezone.utc)
        db.commit()
        try:
            batches = list_batches(job)                  # e.g. S3 part files or date ranges
            for i, batch in enumerate(batches, start=1):
                job.rows_processed += load_batch(batch)
                job.progress = int(i / len(batches) * 100)
                db.commit()                              # progress visible to GET /jobs/{id}
            job.status = "succeeded"
        except Exception as e:
            job.status, job.error = "failed", str(e)[:500]
            raise                                        # let the queue retry / dead-letter it
        finally:
            job.finished_at = datetime.now(timezone.utc)
            db.commit()
```

- **Stuck jobs:** an alert for jobs `running` longer than expected (no `finished_at` after N minutes) – the worker may have died.
- **Retries:** store `attempts`; the queue retries, the worker sets `running` again.
- **Listing:** `GET /jobs?status=failed` for an ops view; feed a dashboard with run times and failure rates.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the simplest reliable way is a jobs table in the database that both the API and the worker use.

When a job is submitted, the API inserts a row with a UUID, the job type and parameters, the owner, and status queued, and returns the id. The worker sets it to running with a start time, updates progress and row counts after each batch, and finally sets succeeded or failed with an error message and a finish time.

The client calls `GET /jobs/{id}`, which only returns jobs the current user owns, to show progress in the UI.

On top of that, I alert on jobs that stay running too long, because that usually means the worker died, and I use the same table for an ops dashboard of failures and run times.

</details>

---

## Q20. How do you prevent users from accessing each other's data?

This is **authorisation** (what you may see), not just authentication (who you are). The classic bug is **IDOR** – changing `/shipments/101` to `/shipments/102` and seeing another customer's data.

**Rules:**

1. Take the user/tenant **from the verified token**, never from the request body or a query parameter.
2. **Filter every query** by that tenant – reads, updates, deletes, lists, exports.
3. Return **404, not 403**, for other people's objects – don't reveal that the id exists.
4. Put the check in **one place** (a dependency / repository helper) so no endpoint can forget it.
5. **Test it** – a test that user A can't read, update or delete user B's record.
6. Defence in depth: PostgreSQL **Row-Level Security**, and random UUIDs instead of guessable ids (but UUIDs alone are *not* security).

```python
from sqlalchemy import String, select
from sqlalchemy.orm import Mapped, Session, mapped_column

class Shipment(Base):
    __tablename__ = "shipments"
    id: Mapped[int] = mapped_column(primary_key=True)
    tenant_id: Mapped[str] = mapped_column(String(50), index=True)
    sku: Mapped[str] = mapped_column(String(20))
    qty: Mapped[int]

def get_owned_shipment(db: Session, shipment_id: int, user: User) -> Shipment:
    shipment = db.scalar(
        select(Shipment).where(Shipment.id == shipment_id,
                               Shipment.tenant_id == user.tenant_id))   # ALWAYS filter by tenant
    if shipment is None:
        raise HTTPException(404, "Shipment not found")   # 404, not 403 – don't reveal it exists
    return shipment

@app.get("/shipments/{shipment_id}")
def read_shipment(shipment_id: int, db: DB, user: CurrentUser):
    s = get_owned_shipment(db, shipment_id, user)
    return {"id": s.id, "sku": s.sku, "qty": s.qty}

@app.get("/shipments")
def list_shipments(db: DB, user: CurrentUser):
    rows = db.scalars(select(Shipment).where(Shipment.tenant_id == user.tenant_id)).all()
    return [{"id": s.id, "sku": s.sku, "qty": s.qty} for s in rows]
```

(Tested: a token for tenant `acme` gets 200 for its own shipment and **404** for another tenant's shipment; the list only returns its own rows.)

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, this is an authorisation problem. Checking that the user is logged in isn't enough; I also have to check that each record belongs to them.

The user id and tenant id always come from the verified JWT, never from the request body or query string. Then every query, whether it's a read, update, delete or list, filters by that tenant. I put this in one shared helper or dependency, so no endpoint can forget it.

If someone asks for a record that belongs to another tenant, I return 404 rather than 403, so I don't even confirm it exists.

I always add tests where user A tries to read or change user B's data, and for extra safety, PostgreSQL row-level security can enforce the same rule in the database.

</details>

---

# 6. Complete Example App with Tests

One small file that shows everything together: **Pydantic model, `Depends`, JWT login + protected routes, custom exception handler, `BackgroundTasks` job + status endpoint**. Storage is in-memory dicts to keep it short – in a real app these are PostgreSQL tables ([Q7](#q7-how-do-you-connect-fastapi-to-postgresql), [Q19](#q19-how-do-you-track-job-status-for-long-running-pipelines)).

**`app.py`** – run with `uvicorn app:app --reload`:

```python
import os
import secrets
import uuid
from datetime import datetime, timedelta, timezone
from typing import Annotated

import jwt
from fastapi import BackgroundTasks, Depends, FastAPI, HTTPException, Request
from fastapi.responses import JSONResponse
from fastapi.security import OAuth2PasswordBearer, OAuth2PasswordRequestForm
from pydantic import BaseModel, Field

SECRET_KEY = os.getenv("JWT_SECRET", "dev-only-secret")
ALGORITHM = "HS256"
USERS = {"asha": "pune123", "ravi": "delhi123"}   # demo only – store password HASHES in real life
STOCK: dict[str, dict] = {}                        # demo only – a PostgreSQL table in real life
JOBS: dict[str, dict] = {}                         # demo only – a jobs table in real life

app = FastAPI(title="Inventory API")
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")

# ---------- schema ----------
class StockIn(BaseModel):
    sku: str = Field(min_length=3, max_length=20)
    warehouse: str
    qty: int = Field(ge=0)

# ---------- custom exception + handler ----------
class SkuNotFound(Exception):
    def __init__(self, sku: str):
        self.sku = sku

@app.exception_handler(SkuNotFound)
async def sku_not_found_handler(request: Request, exc: SkuNotFound):
    return JSONResponse(status_code=404, content={"error": "sku_not_found", "sku": exc.sku})

# ---------- auth ----------
def create_token(username: str, minutes: int = 30) -> str:
    exp = datetime.now(timezone.utc) + timedelta(minutes=minutes)
    return jwt.encode({"sub": username, "exp": exp}, SECRET_KEY, algorithm=ALGORITHM)

def get_current_user(token: Annotated[str, Depends(oauth2_scheme)]) -> str:
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
    except jwt.InvalidTokenError:                  # bad signature, expired, malformed
        raise HTTPException(401, "Invalid or expired token",
                            headers={"WWW-Authenticate": "Bearer"})
    return payload["sub"]

CurrentUser = Annotated[str, Depends(get_current_user)]

@app.post("/token")
def login(form: Annotated[OAuth2PasswordRequestForm, Depends()]):
    expected = USERS.get(form.username, "")
    if not expected or not secrets.compare_digest(expected, form.password):
        raise HTTPException(401, "Wrong username or password")
    return {"access_token": create_token(form.username), "token_type": "bearer"}

# ---------- protected routes ----------
@app.post("/stock", status_code=201)
def add_stock(item: StockIn, user: CurrentUser):
    STOCK[item.sku] = item.model_dump() | {"updated_by": user}
    return STOCK[item.sku]

@app.get("/stock/{sku}")
def get_stock(sku: str, user: CurrentUser):
    if sku not in STOCK:
        raise SkuNotFound(sku)
    return STOCK[sku]

# ---------- background job + status ----------
def refresh_stock_summary(job_id: str):
    JOBS[job_id]["status"] = "running"
    try:
        total = sum(s["qty"] for s in STOCK.values())   # stands for the real ETL work
        JOBS[job_id].update(status="succeeded", result={"total_qty": total})
    except Exception as e:
        JOBS[job_id].update(status="failed", error=str(e))

@app.post("/jobs/stock-summary", status_code=202)
def start_summary(bg: BackgroundTasks, user: CurrentUser):
    job_id = str(uuid.uuid4())
    JOBS[job_id] = {"id": job_id, "owner": user, "status": "queued"}
    bg.add_task(refresh_stock_summary, job_id)        # runs after the response is sent
    return {"job_id": job_id, "status": "queued"}

@app.get("/jobs/{job_id}")
def job_status(job_id: str, user: CurrentUser):
    job = JOBS.get(job_id)
    if job is None or job["owner"] != user:           # other users' jobs look "not found"
        raise HTTPException(404, "Job not found")
    return job
```

**`test_app.py`** – run with `pytest -q`:

```python
import jwt
from fastapi.testclient import TestClient
from app import app, create_token

client = TestClient(app)

def auth(user="asha"):
    return {"Authorization": f"Bearer {create_token(user)}"}

def test_login_returns_token():
    r = client.post("/token", data={"username": "asha", "password": "pune123"})
    assert r.status_code == 200
    assert r.json()["token_type"] == "bearer"

def test_wrong_password_is_401():
    r = client.post("/token", data={"username": "asha", "password": "wrong"})
    assert r.status_code == 401

def test_protected_route_needs_token():
    assert client.get("/stock/ABC1").status_code == 401

def test_expired_and_forged_tokens_are_rejected():
    expired = create_token("asha", minutes=-1)
    forged = jwt.encode({"sub": "asha"}, "not-the-secret", algorithm="HS256")
    for token in (expired, forged):
        r = client.get("/stock/ABC1", headers={"Authorization": f"Bearer {token}"})
        assert r.status_code == 401

def test_validation_error_is_422():
    r = client.post("/stock", json={"sku": "ABC1", "warehouse": "PUNE", "qty": -5}, headers=auth())
    assert r.status_code == 422
    assert r.json()["detail"][0]["loc"] == ["body", "qty"]

def test_add_and_read_stock():
    r = client.post("/stock", json={"sku": "ABC1", "warehouse": "PUNE", "qty": 40}, headers=auth())
    assert r.status_code == 201
    assert client.get("/stock/ABC1", headers=auth()).json()["qty"] == 40

def test_custom_exception_handler():
    r = client.get("/stock/NOPE", headers=auth())
    assert r.status_code == 404
    assert r.json() == {"error": "sku_not_found", "sku": "NOPE"}

def test_background_job_and_status():
    r = client.post("/jobs/stock-summary", headers=auth())
    assert r.status_code == 202
    job_id = r.json()["job_id"]
    # TestClient runs background tasks before returning, so the job is already finished
    r = client.get(f"/jobs/{job_id}", headers=auth())
    assert r.json()["status"] == "succeeded"
    assert client.get(f"/jobs/{job_id}", headers=auth("ravi")).status_code == 404   # not his job
```

Result: `8 passed`.

**Testing tips:** `TestClient` calls the app in-process (no server needed). Use `app.dependency_overrides[get_db] = get_test_db` to point at a test database (e.g. SQLite in-memory or a throwaway Postgres in Docker), and `app.dependency_overrides[get_current_user] = lambda: fake_user` to skip real tokens in tests that aren't about auth. More in [07_CICD_Git_Testing_QA.md](07_CICD_Git_Testing_QA.md).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the best way to show I know FastAPI is to walk through a small app end to end.

A `/token` endpoint checks the credentials and returns a signed JWT with an expiry. A `get_current_user` dependency reads the Bearer token, verifies the signature and expiry with PyJWT, and returns the username, and every protected route just depends on it. Request bodies are Pydantic models, so a negative quantity returns 422 automatically. A custom `SkuNotFound` exception has its own handler that returns a clean 404.

For longer work, a POST endpoint creates a job, schedules it with `BackgroundTasks`, and returns 202 with the job id, and a status endpoint returns the job only to its owner.

I test it all with `TestClient`, including invalid tokens, validation errors and another user's job.

</details>

---

# 7. Quick Revision – Cheat Sheet

| Question | One-line answer |
| -------- | --------------- |
| What is FastAPI | Python API framework on Starlette + Pydantic – type hints give validation, docs, async |
| Flask vs FastAPI | WSGI/sync + extensions vs ASGI/async + built-in validation, docs, DI |
| Pydantic | Validates and converts data from type hints; request/response models, settings |
| `Depends` | Endpoint declares what it needs (DB, user, paging); FastAPI provides it; overridable in tests |
| Request validation | Path/query/body/header typed → automatic 422 with field details |
| Exceptions | `HTTPException` for expected, custom exception + handler for domain errors, generic 500 handler |
| PostgreSQL | SQLAlchemy engine + pool once, `get_db` yield dependency = one session per request |
| JWT | Login → signed token with `exp` → `OAuth2PasswordBearer` + `jwt.decode(..., algorithms=[...])` |
| BackgroundTasks vs queue | Same process, lost on restart, no retries vs durable, retries, separate workers |
| Async | One thread, event loop switches while waiting on I/O – concurrency, not parallelism |
| `async` vs `await` | `async def` makes a coroutine; `await` pauses it until the result is ready |
| Many requests | Don't block the loop; `def` → threadpool; workers; containers + LB; DB pool |
| App structure | routers → services → repositories; schemas, core/config, deps, workers, tests |
| API logging | Middleware: request id + method + path + status + duration, JSON to CloudWatch |
| Security | AuthN + AuthZ, HTTPS, validation, ORM params, secrets manager, CORS, rate limit |
| 1,000 concurrent requests | Async/threadpool, workers, autoscaling, DB pool + PgBouncer, cache, load test |
| 2 GB upload | Stream in chunks (`UploadFile`) or pre-signed S3 URL; process as a job |
| 20-minute ETL | Never in the request – queue it, return 202 + job id |
| Job tracking | `jobs` table: status, progress, timestamps, error; `GET /jobs/{id}` (owner only) |
| Users' data isolation | Tenant from token, filter every query, 404 not 403, one helper, tests, RLS |
