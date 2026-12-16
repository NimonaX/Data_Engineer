# REST API Integration – Software Developer (Supply Chain Analytics) Interview Q&A

Simple, interview-ready answers on consuming external REST APIs safely: status codes, auth, pagination, rate limits, retries, timeouts, batch failures, duplicates and monitoring – with tested Python code.

> Already answered in the older notes – **linked, not repeated**: [Call a REST API safely](../Python_Interview_QA.md#q1-call-a-rest-api-safely), [API pagination loop](../Data_Engineering_ETL_Pipelines_Interview_QA.md#q3-handle-api-pagination), [API rate limits](../Data_Engineering_ETL_Pipelines_Interview_QA.md#scenario-5-how-do-you-handle-api-rate-limits), [API returns 1,000 but only 700 loaded](../Data_Engineering_ETL_Pipelines_Interview_QA.md#scenario-4-the-api-returns-1000-records-but-only-700-get-loaded), [Cognito / OAuth 2.0 / JWT flow](../IIDE_Lead_Interview_Prep.md#q5--how-do-cognito-and-oauth-20-secure-the-apis).
> Building APIs (FastAPI, JWT implementation) is in [05_FastAPI_Backend_QA.md](05_FastAPI_Backend_QA.md). Testing API code is in [07_CICD_Git_Testing_QA.md](07_CICD_Git_Testing_QA.md). Monitoring and debugging in production is in [06_Production_Debugging_Monitoring_QA.md](06_Production_Debugging_Monitoring_QA.md).

## Table of Contents

1. [REST API Fundamentals](#1-rest-api-fundamentals)
2. [API Integration Scenarios](#2-api-integration-scenarios)
3. [Design Scenario – Inventory Data from 10 Vendor APIs](#3-design-scenario--inventory-data-from-10-vendor-apis)
4. [Quick Revision – Cheat Sheet](#4-quick-revision--cheat-sheet)

---

# 1. REST API Fundamentals

## Q1. What is a REST API?

A **REST API** lets two systems talk over **HTTP** using **resources** (nouns) identified by URLs, and **HTTP methods** (verbs) to act on them. Data is usually sent as **JSON**.

```
GET    /api/v1/warehouses/PUNE/inventory?sku=A-100     -> read stock
POST   /api/v1/purchase-orders                         -> create a PO
PATCH  /api/v1/shipments/SHP-981                       -> update status
```

Key REST ideas:

| Idea | Meaning |
| --- | --- |
| **Resources + URLs** | Everything is a resource: `/shipments/SHP-981` |
| **HTTP methods** | GET reads, POST creates, PUT/PATCH update, DELETE removes |
| **Stateless** | Every request carries everything needed (e.g. the token); the server keeps no session |
| **Representations** | The resource is returned as JSON (sometimes XML/CSV) |
| **Status codes** | The result is told by the code: 200, 404, 429, 503… |

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a REST API is a way for two systems to talk over HTTP. Everything is treated as a resource with its own URL, like a shipment or a warehouse's inventory, and we use HTTP methods to act on it: GET to read, POST to create, PUT or PATCH to update and DELETE to remove.

REST is stateless, which means every request carries everything the server needs, such as the auth token, so the server does not remember anything between calls. Data usually travels as JSON, and the status code tells us the result.

In supply chain work, this is how we pull inventory, orders and shipment updates from vendors and carriers into our own systems.

</details>

---

## Q2. HTTP methods – GET, POST, PUT, PATCH, DELETE

| Method | Use | Safe? (no change on server) | Idempotent? (repeat = same result) | Example |
| --- | --- | --- | --- | --- |
| **GET** | Read | Yes | Yes | `GET /inventory?sku=A-100` |
| **POST** | Create / trigger an action | No | **No** – twice = two POs | `POST /purchase-orders` |
| **PUT** | Replace the whole resource | No | Yes | `PUT /skus/A-100` |
| **PATCH** | Change some fields | No | Not guaranteed | `PATCH /shipments/SHP-981 {"status": "DELIVERED"}` |
| **DELETE** | Remove | No | Yes (already deleted = still deleted) | `DELETE /reservations/77` |

**Why it matters:** idempotent methods are **safe to retry**. A POST is not – retrying it can create duplicates unless you send an **idempotency key** (see [Q17](#q17-how-do-you-prevent-duplicates-when-retrying)).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, GET reads data, POST creates something or triggers an action, PUT replaces a whole resource, PATCH changes only some fields, and DELETE removes it.

Two properties matter a lot for integrations. Safe means the call does not change anything on the server, and only GET is safe. Idempotent means calling it twice gives the same result as calling it once. GET, PUT and DELETE are idempotent, but POST is not, because sending the same purchase order twice can create two orders.

This is why I retry GET calls freely, but for POST I only retry when the API supports an idempotency key, so the server can recognise the repeat and ignore it.

</details>

---

## Q3. HTTP status codes – which ones matter and which are retryable?

| Code | Meaning | What I do | Retry? |
| --- | --- | --- | --- |
| **200** OK | Success, body has data | Parse it | – |
| **201** Created | New resource created (POST) | Read its id / `Location` header | – |
| **202** Accepted | Request queued, work happens later (async) | Poll the status URL or wait for a webhook | – |
| **204** No Content | Success, empty body (often DELETE/PUT) | Don't call `.json()` | – |
| **301 / 302** | Moved permanently / temporarily | `requests` follows redirects automatically; update the URL if 301 | – |
| **304** Not Modified | Data unchanged since your `ETag` / `If-Modified-Since` | Use the cached copy – saves bandwidth | – |
| **400** Bad Request | Malformed request | Fix the code / payload | **No** |
| **401** Unauthorized | Not authenticated (missing / expired token) | Refresh the token **once**, then retry | Once, after refresh |
| **403** Forbidden | Authenticated but not allowed | Check permissions / scopes | **No** |
| **404** Not Found | Resource doesn't exist | Log it; maybe the id is wrong | **No** |
| **409** Conflict | Clashes with current state (duplicate, version mismatch) | Re-read and resolve | **No** (not blindly) |
| **422** Unprocessable | Valid JSON but fails validation | Quarantine the record | **No** |
| **429** Too Many Requests | Rate limit hit | Wait for `Retry-After`, then retry | **Yes** |
| **500** Internal Server Error | Bug / temporary problem on their side | Retry a few times with backoff | **Yes** (limited) |
| **502** Bad Gateway | Proxy got a bad reply from the server | Retry with backoff | **Yes** |
| **503** Service Unavailable | Overloaded / maintenance | Retry with backoff, respect `Retry-After` | **Yes** |
| **504** Gateway Timeout | Proxy timed out waiting for the server | Retry – but the work **may have happened**, so only if idempotent | **Yes** (careful) |

> **Simple rule:** 2xx = success · 4xx = **my** request is wrong (don't retry, except 429 and a token refresh on 401) · 5xx = **their** side failed (retry with backoff).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, status codes fall into simple groups. 2xx means success: 200 is OK, 201 means something was created, 202 means the request was accepted but will be processed later, and 204 means success with no body. 3xx means redirect, and 304 means the data has not changed, so I can use my cached copy.

4xx means my request is wrong, so retrying won't help: 400 bad request, 401 not authenticated, 403 not allowed, 404 not found, 409 conflict and 422 validation failure. The exceptions are 429, which means I hit the rate limit and should wait and retry, and 401, where I refresh the token once.

5xx means the server side failed, like 500, 502, 503 or 504. These are usually temporary, so I retry with exponential backoff, but carefully for 504, because the work may already have happened.

</details>

---

## Q4. Authentication vs authorisation

| | Authentication (AuthN) | Authorisation (AuthZ) |
| --- | --- | --- |
| Question | **Who are you?** | **What are you allowed to do?** |
| Happens | First | After authentication |
| Examples | Username + password, API key, OAuth 2.0 client credentials, JWT | Roles (planner, admin), scopes (`inventory:read`), IAM policies |
| Failure code | **401** Unauthorized | **403** Forbidden |

**Common API auth methods for integrations:**

| Method | How it works | Typical use |
| --- | --- | --- |
| **API key** | Static key in a header (`x-api-key`) | Simple vendor APIs |
| **Basic auth** | `user:password` base64-encoded in the header (HTTPS only) | Older systems |
| **OAuth 2.0 client credentials** | App sends client id + secret to a token URL, gets a short-lived **access token** | Server-to-server (most modern vendor and ERP APIs) |
| **Bearer token / JWT** | `Authorization: Bearer <token>` on every call | Most APIs after OAuth login |
| **mTLS** | Both sides present certificates | Banks, high-security partners |

Full Cognito / OAuth 2.0 flow: [IIDE notes → Cognito and OAuth 2.0](../IIDE_Lead_Interview_Prep.md#q5--how-do-cognito-and-oauth-20-secure-the-apis).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, authentication answers "who are you?" and authorisation answers "what are you allowed to do?". Authentication always comes first.

For example, when our pipeline calls a vendor API, it first authenticates, usually with OAuth 2.0 client credentials: it sends a client id and secret and gets back a short-lived access token. Then on every call it sends that token as a bearer token. Authorisation is the vendor checking whether that token has the right scope, for example read access to inventory but not write access to orders.

If authentication fails, the API returns 401. If I am authenticated but not allowed, it returns 403. That difference tells me immediately whether to fix the token or the permissions.

</details>

---

## Q5. What is a JWT?

A **JSON Web Token** is a compact, **signed** token that carries claims (user id, roles, expiry). It has three base64url parts separated by dots:

```
header.payload.signature
eyJhbGciOiJIUzI1NiJ9 . eyJzdWIiOiJ1c2VyLTQyIiwicm9sZSI6InBsYW5uZXIiLCJleHAiOjE3NjU4ODAwMDB9 . 4kQ…
   {"alg":"HS256"}        {"sub":"user-42","role":"planner","exp":1765880000}                  HMAC/RSA signature
```

| Part | Contains |
| --- | --- |
| **Header** | Algorithm (`HS256` shared secret, `RS256` private/public key) and type |
| **Payload** | Claims: `sub` (who), `role`/`scope`, `iss` (issuer), `aud` (audience), `iat`, **`exp` (expiry)** |
| **Signature** | Proves the token was issued by the server and **not changed** |

Key points:

- **Signed, not encrypted** – anyone can base64-decode and read the payload. Never put passwords or personal data in it.
- The server **verifies** the signature, `exp`, `iss` and `aud` on every request – no DB lookup needed (stateless).
- **Access token** = short-lived (5–60 min). **Refresh token** = long-lived, used only to get a new access token, stored securely, can be revoked.
- A JWT can't easily be revoked before expiry – that's why access tokens are kept short.

```python
import base64
import json

import jwt   # PyJWT

token = jwt.encode({"sub": "user-42", "role": "planner", "exp": 4102444800}, "secret", algorithm="HS256")

payload_b64 = token.split(".")[1]
print(json.loads(base64.urlsafe_b64decode(payload_b64 + "=" * (-len(payload_b64) % 4))))
# {'sub': 'user-42', 'role': 'planner', 'exp': 4102444800}   <- readable without the secret!

jwt.decode(token, "secret", algorithms=["HS256"])   # verifies signature + expiry, else raises
```

Implementing JWT login in FastAPI: [05_FastAPI_Backend_QA.md](05_FastAPI_Backend_QA.md).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a JWT is a signed token that carries claims about the caller, such as the user id, role and expiry time. It has three parts separated by dots: a header with the algorithm, a payload with the claims, and a signature.

The important point is that a JWT is signed, not encrypted. Anyone can decode the payload and read it, so I never put secrets in it. The signature only proves the token came from the issuer and was not changed. The server checks the signature, the expiry, the issuer and the audience on every request, without a database lookup.

Access tokens are kept short-lived, like fifteen minutes, because a JWT is hard to revoke. A longer-lived refresh token, stored securely, is used to get a new access token when the old one expires.

</details>

---

## Q6. Pagination – what types are there?

APIs return large results in **pages**, not all at once.

| Type | Request looks like | Pros | Cons |
| --- | --- | --- | --- |
| **Offset / limit** | `?offset=2000&limit=1000` | Simple, can jump to any page | Slow for deep pages; **skips / duplicates if data changes** while paging |
| **Page number** | `?page=3&page_size=1000` | Simple for UIs | Same problems as offset |
| **Cursor / keyset** | `?cursor=eyJpZCI6MTAwMH0&limit=1000` | Stable and fast even for millions of rows | Can't jump to page 50; sequential only |
| **Next link** | Response has `"next": "https://…?cursor=…"` or a `Link` header | Client just follows the URL | Same as cursor |

**Why cursor is safer for changing data:** with offset, if 5 new rows are inserted before your current position while you page, everything shifts by 5 – you read some rows **twice** and (on delete) **skip** others. A cursor says "give me rows **after this id / timestamp**", so inserts and deletes elsewhere don't move your position. It is also faster: the database uses an index (`WHERE (updated_at, id) > (:last_ts, :last_id) ORDER BY updated_at, id LIMIT 1000`) instead of reading and throwing away 2,000,000 rows for a deep offset.

Simple page-number loop: [ETL notes → Handle API pagination](../Data_Engineering_ETL_Pipelines_Interview_QA.md#q3-handle-api-pagination). Cursor generator with checkpointing: [Q12](#q12-how-do-you-fetch-1-million-records-from-a-paginated-api).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, pagination is how an API returns a big result in smaller pages. The common types are offset and limit, page numbers, cursors, and next links where the response simply gives the URL of the next page.

Offset and page numbers are simple, but they have two problems. Deep pages are slow, because the database still reads and skips all the earlier rows. And if data is inserted or deleted while I am paging, the rows shift, so I can read some records twice and miss others.

Cursor or keyset pagination fixes this. The cursor says "give me the rows after this id or timestamp", so changes elsewhere don't move my position, and the database can use an index. So for large or frequently changing data, like inventory updates, I always prefer cursor pagination.

</details>

---

## Q7. What is rate limiting?

The API caps how many requests a client can make in a time window (e.g. **100 requests/minute per API key**) to protect itself.

- Going over the limit → **429 Too Many Requests**.
- **`Retry-After`** header says how long to wait (seconds, or an HTTP date).
- Many APIs also send `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset` (names vary by vendor).

**Common algorithms (server side – useful to know):**

| Algorithm | Idea |
| --- | --- |
| **Fixed window** | Count requests per calendar minute; resets at :00 (allows bursts at the boundary) |
| **Sliding window** | Count requests in the **last** 60 seconds – smoother |
| **Token bucket** | A bucket holds N tokens and refills at a steady rate; each request takes one token. Allows short bursts up to N, then a steady rate. No token → 429 |
| **Leaky bucket** | Requests queue and leave at a fixed rate – output is perfectly smooth |

**My client-side job:** stay under the limit with a **limiter** ([Q11](#q11-the-api-allows-only-100-requestsminute--how-do-you-handle-it)), and when a 429 still happens, **wait for `Retry-After`** and retry with backoff ([Q14](#q14-implement-retry-with-exponential-backoff-and-jitter)).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, rate limiting is when an API caps how many requests a client can send in a time window, for example 100 requests per minute, to protect itself from overload. If I go over it, the API returns 429 Too Many Requests, often with a `Retry-After` header saying how long to wait.

On the server side this is often done with a token bucket: the bucket holds a number of tokens and refills at a steady rate, and every request uses one token. That allows short bursts but a steady average.

On my side as the client, I do two things. I throttle my own calls with a client-side rate limiter so I stay under the limit, and if a 429 still comes back, I wait for the `Retry-After` time and retry with backoff instead of failing the job.

</details>

---

## Q8. Synchronous vs asynchronous APIs

| | Synchronous | Asynchronous |
| --- | --- | --- |
| Flow | Client sends request and **waits** for the result | Server replies **202 Accepted** + a job id immediately; work runs in the background |
| Getting the result | In the same response | **Poll** a status URL, or receive a **callback / webhook** |
| Good for | Fast operations (< a few seconds): get stock for a SKU | Slow work: generate a 2 GB inventory export, bulk-upload 50,000 forecasts, run a planning job |
| Risk | Timeouts on slow work | More moving parts (job status, polling, expiry of result links) |

**Polling a 202 job (tested):**

```python
import time


def submit_and_wait(session, base_url: str, payload: dict, poll_every: float = 5,
                    max_wait: float = 900, sleep=time.sleep) -> dict:
    resp = session.post(f"{base_url}/reports", json=payload, timeout=(3.05, 30))
    resp.raise_for_status()                                  # expect 202 Accepted
    status_url = resp.headers["Location"]                    # where to check progress
    waited = 0.0
    while waited < max_wait:
        job = session.get(status_url, timeout=(3.05, 30)).json()
        if job["status"] == "SUCCEEDED":
            return job                                       # contains the result link
        if job["status"] == "FAILED":
            raise RuntimeError(f"job failed: {job.get('error')}")
        sleep(poll_every)
        waited += poll_every
    raise TimeoutError(f"job not finished after {max_wait}s")
```

> Note: "asynchronous API" (202 + polling) is a design pattern. It is different from Python's `asyncio`, which is about making many I/O calls concurrently from one process.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, with a synchronous API the client sends a request and waits for the result in the same response. That is fine for quick operations, like getting the stock for one SKU.

With an asynchronous API, the server accepts the request, returns 202 Accepted with a job id straight away, and does the work in the background. The client then either polls a status URL every few seconds until the job succeeds or fails, or gives a callback URL so the server can call it back with a webhook when it is done.

I use the asynchronous pattern for slow work, like generating a large inventory export or bulk-uploading forecasts, because a synchronous call would simply time out. When polling, I always set a maximum wait so the job can never hang forever.

</details>

---

## Q9. What is a webhook? Webhook vs polling

A **webhook** is a **reverse API call**: instead of us asking "any updates?" every 5 minutes, the provider **calls our URL** when something happens (e.g. a carrier POSTs `shipment.delivered`).

| | Polling | Webhook |
| --- | --- | --- |
| Who calls | We call them on a schedule | They call us on an event |
| Freshness | Delay up to the poll interval | Near real-time |
| Wasted calls | Many (most return "nothing new") | None |
| Our effort | Simple; we control timing | Need a public HTTPS endpoint, security, duplicate handling |

**How to handle webhooks properly:**

1. **Verify the signature** – the provider signs the body with a shared secret (HMAC-SHA256); reject anything that doesn't match (401). Use HTTPS only.
2. **Respond fast** (2xx within a few seconds) – otherwise the provider times out and resends.
3. **Process asynchronously** – put the event on a queue (SQS) and let a worker handle it.
4. **Be idempotent by event id** – providers deliver **at least once**, so the same event can arrive twice; store processed event ids with a unique key.
5. **Handle out-of-order events** – use the event's timestamp / version; don't overwrite "delivered" with an older "in transit".
6. **Reconcile** – a periodic polling job catches events that were never delivered.

```python
import hashlib
import hmac
import os

from fastapi import BackgroundTasks, FastAPI, Header, HTTPException, Request

app = FastAPI()
WEBHOOK_SECRET = os.environ.get("WEBHOOK_SECRET", "").encode()
processed_ids: set[str] = set()       # in production: a DB table with a unique key on event_id


def valid_signature(body: bytes, signature: str, secret: bytes) -> bool:
    expected = hmac.new(secret, body, hashlib.sha256).hexdigest()
    return hmac.compare_digest(expected, signature)     # constant-time compare


def handle_event(event: dict) -> None:
    if event["id"] in processed_ids:                    # same event delivered twice -> ignore
        return
    processed_ids.add(event["id"])
    ...                                                 # update shipment status, etc.


@app.post("/webhooks/shipments")
async def shipment_webhook(request: Request, background: BackgroundTasks,
                           x_signature: str = Header(...)):
    body = await request.body()
    if not valid_signature(body, x_signature, WEBHOOK_SECRET):
        raise HTTPException(status_code=401, detail="bad signature")
    background.add_task(handle_event, await request.json())   # do the work after replying
    return {"received": True}                                  # reply fast (200)
```

> `BackgroundTasks` keeps the example small. In production I would push the event to **SQS** and return 200, so nothing is lost if the server restarts.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a webhook is a reverse API call. Instead of us polling a carrier every few minutes asking for updates, the carrier calls our endpoint when something happens, like a shipment being delivered. It is more real-time and saves a lot of wasted calls.

When I build a webhook receiver, I do four things. First, I verify the signature, which is an HMAC of the body using a shared secret, and reject anything that doesn't match. Then I respond quickly with a 200, because slow responses make the provider retry. The actual processing happens asynchronously, ideally through a queue like SQS. Finally, I make processing idempotent using the event id, because providers deliver at least once and duplicates are normal.

I also keep a periodic reconciliation job, in case some events were never delivered.

</details>

---

## Q10. How do you consume an API with `requests`?

The basics (timeout, `params`, headers, `raise_for_status`) are in [Python notes → Call a REST API safely](../Python_Interview_QA.md#q1-call-a-rest-api-safely). For a **production integration** I add a **`Session`** with **automatic retries**:

```python
import requests
from requests.adapters import HTTPAdapter
from urllib3.util.retry import Retry


def build_session(token: str) -> requests.Session:
    retry = Retry(
        total=5,                                    # at most 5 retries
        backoff_factor=1,                           # exponential wait between retries
        status_forcelist=[429, 500, 502, 503, 504], # retry only temporary errors
        allowed_methods=["GET", "PUT", "DELETE"],   # only idempotent methods (not POST)
        respect_retry_after_header=True,            # obey Retry-After on 429/503
        raise_on_status=False,                      # give back the last response; we call raise_for_status
    )
    adapter = HTTPAdapter(max_retries=retry, pool_maxsize=10)  # connection pool, reused
    session = requests.Session()
    session.mount("https://", adapter)
    session.mount("http://", adapter)
    session.headers.update({"Authorization": f"Bearer {token}", "Accept": "application/json"})
    return session


def get_inventory(session: requests.Session, base_url: str, warehouse: str) -> list[dict]:
    response = session.get(
        f"{base_url}/inventory",
        params={"warehouse": warehouse, "limit": 500},  # requests builds ?warehouse=...&limit=500
        timeout=(3.05, 30),                              # (connect, read) – a Session has no default timeout
    )
    response.raise_for_status()                          # 4xx/5xx -> HTTPError
    return response.json()["data"]
```

| Piece | Why |
| --- | --- |
| `Session` | Reuses TCP/TLS connections (much faster for many calls) and shares headers |
| `HTTPAdapter(max_retries=Retry(...))` | Automatic retries with exponential backoff (waits 0, 2, 4, 8, 16 s with `backoff_factor=1`) |
| `params=` | Query string, correctly URL-encoded |
| `json=` (for POST) | Serialises the body and sets `Content-Type: application/json` |
| `timeout=(connect, read)` | **Never** call without one – `requests` waits forever by default |
| `raise_for_status()` | Turns 4xx/5xx into an exception instead of silently parsing an error page |

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, consuming an API in production needs more than a single `requests.get`.

I create one `requests.Session` and reuse it, because it keeps connections open, which is much faster when I make thousands of calls, and it holds common headers like the bearer token. I mount an `HTTPAdapter` with a urllib3 `Retry` policy, so 429 and 5xx errors are retried automatically with exponential backoff and the `Retry-After` header is respected. I only allow retries on idempotent methods, not POST.

On every call I pass a timeout as a connect and read tuple, because by default `requests` can wait forever. I pass filters through `params`, call `raise_for_status` so errors are never treated as data, and only then parse the JSON.

</details>

---

# 2. API Integration Scenarios

## Q11. The API allows only 100 requests/minute – how do you handle it?

**Answer:** Stay under the limit **on my side** with a client-side rate limiter, and still handle 429 properly.

1. **Read the policy** – is the limit per API key, per IP or per endpoint? Is it a fixed or sliding window?
2. **Leave headroom** – target ~90/minute, not 100 (clocks differ, other jobs may use the same key).
3. **Client-side limiter** – every call waits for a free slot (code below).
4. **Still handle 429** – wait for `Retry-After`, then retry with backoff ([Q14](#q14-implement-retry-with-exponential-backoff-and-jitter)).
5. **Multiple workers share one limit** – 4 workers × 100/min = 400/min → blocked. Either split the budget (each worker ~22/min), or use **one shared limiter** (e.g. a token bucket in Redis / DynamoDB, or a single queue consumer that makes all calls).
6. **Make fewer calls** – use the biggest allowed page size, bulk endpoints, incremental filters (`updated_since`), and cache data that rarely changes.

**Quick maths to say:** 1,000,000 records at 1,000 per page = 1,000 calls → at 90 calls/min ≈ **11 minutes**.

**Client-side rate limiter (sliding window, thread-safe, tested):**

```python
import threading
import time
from collections import deque


class RateLimiter:
    """Allow at most `max_calls` in any rolling window of `period` seconds. Thread-safe."""

    def __init__(self, max_calls: int, period: float, clock=time.monotonic, sleep=time.sleep):
        self.max_calls = max_calls
        self.period = period
        self._clock = clock          # injectable, so tests can use a fake clock
        self._sleep = sleep
        self._calls = deque()        # timestamps of the recent calls
        self._lock = threading.Lock()

    def acquire(self) -> None:
        while True:
            with self._lock:
                now = self._clock()
                while self._calls and now - self._calls[0] >= self.period:
                    self._calls.popleft()                   # forget calls older than the window
                if len(self._calls) < self.max_calls:
                    self._calls.append(now)                 # free slot -> go
                    return
                wait = self.period - (now - self._calls[0]) # until the oldest call leaves the window
            self._sleep(wait)                               # sleep outside the lock


limiter = RateLimiter(max_calls=90, period=60)   # vendor allows 100/min – keep a safety margin


def call_api(session, url, **kwargs):
    limiter.acquire()                            # blocks until we are allowed to call
    return session.get(url, timeout=(3.05, 30), **kwargs)
```

**How it was tested (no internet):** a fake clock whose `sleep` just moves time forward – 250 calls at 100/60 s: calls 1–100 run at t=0, call 101 at t=60, call 201 at t=120, and no 60-second window ever contains more than 100 calls. A second test runs 12 real threads at 5 calls / 0.2 s and checks the limit holds across threads.

> A **sliding window** never lets more than N calls into **any** 60 seconds, so it is the safest match for "100 per minute". A token bucket with capacity 100 could allow up to ~200 calls in a rolling minute (a full burst, then refills).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the best way to handle a limit of 100 requests per minute is to never hit it, rather than waiting for 429 errors.

First, I would check the policy: whether the limit is per key or per IP, and how the window works. Then I would add a client-side rate limiter, set a bit below the limit, say 90 per minute, to leave headroom. My limiter remembers the timestamps of recent calls and, if 90 calls already happened in the last 60 seconds, it sleeps until the oldest one drops out. It is thread-safe, so several threads can share it.

Then I would still handle 429 properly by respecting `Retry-After` and backing off. If several workers share one API key, I would split the budget or use one shared limiter. Finally, I would reduce calls with bigger pages and incremental filters.

</details>

---

## Q12. How do you fetch 1 million records from a paginated API?

**Answer:** Page through with a **cursor**, process **page by page** (never all in memory), **write each page** before asking for the next, and **checkpoint the cursor** so a crash resumes where it stopped.

```python
import json
from pathlib import Path

from api_retry import fetch_json   # the retry-wrapped GET from Q14


def iter_pages(session, url: str, page_size: int = 1000, cursor: str | None = None):
    """Yield (records, next_cursor) one page at a time – never the whole dataset in memory."""
    while True:
        params = {"limit": page_size}
        if cursor:
            params["cursor"] = cursor
        body = fetch_json(session, url, params)
        cursor = body.get("next_cursor")
        yield body["data"], cursor
        if not cursor:                     # no next cursor = last page
            return


class Checkpoint:
    """Remembers the last finished cursor (in production: DynamoDB, a control table or S3)."""

    def __init__(self, path: Path):
        self.path = Path(path)

    def load(self) -> str | None:
        return json.loads(self.path.read_text())["cursor"] if self.path.exists() else None

    def save(self, cursor: str | None) -> None:
        self.path.write_text(json.dumps({"cursor": cursor}))

    def clear(self) -> None:
        self.path.unlink(missing_ok=True)


def sync_all(session, url: str, checkpoint: Checkpoint, write_page) -> int:
    total = 0
    for records, next_cursor in iter_pages(session, url, cursor=checkpoint.load()):
        write_page(records)              # e.g. one file per page to S3, or an upsert batch
        checkpoint.save(next_cursor)     # only AFTER the page is safely written
        total += len(records)
    checkpoint.clear()                   # finished – next run starts fresh
    return total
```

**Tested with a fake API of 3 pages:** the writer crashes on page 2 → the checkpoint holds the cursor for page 2 → the rerun fetches only pages 2 and 3, and the final store has all 5 records exactly once.

Other points to mention:

- **Max page size** the API allows → fewer calls (and fewer rate-limit problems).
- **Incremental** – ask only for `updated_since=<last watermark>` on daily runs instead of the full million.
- **Idempotent writes** – if the job crashes after writing a page but before saving the cursor, that page is written again. Deterministic file names (`page-00042.json`, overwritten) or an upsert keep this safe.
- **Reconcile** – compare the loaded count with the API's `total_count` (see [ETL notes → 1,000 vs 700](../Data_Engineering_ETL_Pipelines_Interview_QA.md#scenario-4-the-api-returns-1000-records-but-only-700-get-loaded)).
- **Parallelism** – a cursor is sequential. To go faster, split the work into independent slices the API supports (per warehouse, per date range) and page each slice in parallel, within the rate limit.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the key with a million records is to never hold them all in memory and never have to start again from page one.

First, I would use cursor pagination with the largest page size the API allows. I write a generator that yields one page at a time with its next cursor, so memory stays flat. Then, for each page, I write it to the target, for example one file per page in S3 or an upsert batch, and only after that write succeeds do I save the cursor as a checkpoint.

If the job crashes, the next run reads the checkpoint and continues from that page. Because a page might be written twice after a crash, the writes are idempotent. Finally, I compare the loaded count with the API's total, and for daily runs I fetch only records updated since the last watermark.

</details>

---

## Q13. The API sometimes returns 500 – what do you do?

**Answer:** Treat it as **temporary first, permanent if it repeats**.

1. **Retry with exponential backoff + jitter**, a limited number of times ([Q14](#q14-implement-retry-with-exponential-backoff-and-jitter)). Only for idempotent calls (GET) or POSTs with an idempotency key.
2. **Log everything useful** – URL, params, status, a snippet of the response body, and the vendor's request id header (e.g. `X-Request-Id`) to share with the vendor.
3. **Look for a pattern** – always the **same page or record**? It may be a "poison" request: try a smaller page size, skip and record it, and raise a ticket with the vendor.
4. **Circuit breaker** – after N failures in a row, stop calling the vendor for a cool-down period instead of hammering a broken service.
5. **Fail safely** – don't crash the whole pipeline. Mark this vendor's run as `FAILED` / `PARTIAL`, keep the last good data, show its **data freshness** on the dashboard, and alert.
6. **Track the 5xx rate per vendor** – if it keeps rising, discuss it with the vendor using the evidence ([Q20](#q20-how-do-you-monitor-api-response-time-and-failure-rates)).

General ETL error handling: [ETL notes → Handle errors](../Data_Engineering_ETL_Pipelines_Interview_QA.md#q9-how-do-you-handle-errors-in-an-etl-pipeline).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a 500 is an error on the vendor's side, and most of the time it is temporary, so the first step is a controlled retry.

First, I would retry with exponential backoff and jitter, a limited number of times, and only for idempotent calls or POSTs with an idempotency key. Then I would log the URL, parameters, status, part of the response body and the vendor's request id, so I can give the vendor real evidence.

Next, I would look for a pattern. If the same page always fails, it may be a bad record on their side, so I would try a smaller page, skip and record it, and raise a ticket. If the vendor is fully down, a circuit breaker stops us hammering it.

Finally, I make sure one vendor's failure doesn't crash the whole pipeline: its run is marked failed, the last good data stays, and we get an alert.

</details>

---

## Q14. Implement retry with exponential backoff and jitter

**Rules:**

| Retry | Don't retry |
| --- | --- |
| 429, 500, 502, 503, 504 | 400, 401 (refresh token instead), 403, 404, 409, 422 |
| Timeouts, connection errors | Bugs in my code (`KeyError`, `TypeError`) |

- **Exponential backoff** – wait 1, 2, 4, 8 … seconds, with a **cap** (e.g. 60 s) and a **max number of attempts**.
- **Jitter** – add randomness, so 50 workers that failed together don't all retry at the same second (the "thundering herd").
- **`Retry-After`** wins if the server sends it.

**Retry decorator (tested) – saved as `api_retry.py` and reused in Q12:**

```python
import functools
import logging
import random
import time

import requests

log = logging.getLogger(__name__)
RETRYABLE_STATUS = {429, 500, 502, 503, 504}


def is_retryable(exc: Exception) -> bool:
    if isinstance(exc, (requests.Timeout, requests.ConnectionError)):
        return True                                           # network blip / slow server
    if isinstance(exc, requests.HTTPError) and exc.response is not None:
        return exc.response.status_code in RETRYABLE_STATUS   # 429 and 5xx only
    return False                                              # 400/401/404/422, bugs -> fail fast


def retry_after(exc: Exception) -> float | None:
    response = getattr(exc, "response", None)
    value = response.headers.get("Retry-After") if response is not None else None
    return float(value) if value and value.isdigit() else None


def retry(max_attempts: int = 5, base: float = 1.0, cap: float = 60.0, sleep=time.sleep):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(1, max_attempts + 1):
                try:
                    return func(*args, **kwargs)
                except Exception as exc:
                    if not is_retryable(exc) or attempt == max_attempts:
                        raise                                 # permanent error or out of attempts
                    wait = retry_after(exc)
                    if wait is None:                          # exponential backoff + full jitter
                        wait = random.uniform(0, min(cap, base * 2 ** (attempt - 1)))
                    log.warning("%s attempt %d/%d failed: %s – retrying in %.1fs",
                                func.__name__, attempt, max_attempts, exc, wait)
                    sleep(wait)
        return wrapper
    return decorator


@retry(max_attempts=5)
def fetch_json(session: requests.Session, url: str, params: dict | None = None) -> dict:
    response = session.get(url, params=params, timeout=(3.05, 30))
    response.raise_for_status()
    return response.json()
```

**Tests (fake responses, a fake `sleep`, no network):** 500 → timeout → connection error → success returns the data after 3 waits, each inside its jitter range · 404 raises at once with no wait · 429 with `Retry-After: 7` waits exactly 7 s · five 503s in a row raise after 5 attempts and 4 waits.

**Same thing with the `tenacity` library (tested):**

```python
from tenacity import retry, retry_if_exception, stop_after_attempt, wait_random_exponential

from api_retry import is_retryable


@retry(
    retry=retry_if_exception(is_retryable),              # same rule: only 429/5xx/timeouts
    wait=wait_random_exponential(multiplier=1, max=60),  # exponential backoff with jitter
    stop=stop_after_attempt(5),
    reraise=True,                                        # raise the real error, not RetryError
)
def fetch_json_tenacity(session, url, params=None):
    response = session.get(url, params=params, timeout=(3.05, 30))
    response.raise_for_status()
    return response.json()
```

> Three options, simplest first: urllib3 `Retry` on a `Session` ([Q10](#q10-how-do-you-consume-an-api-with-requests)) · `tenacity` · your own decorator. Simple retry decorator basics: [Python notes → decorators](../Python_Interview_QA.md#q1-what-is-a-decorator).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a good retry only retries errors that can fix themselves, waits longer each time, and gives up after a limit.

First, I decide what is retryable: 429, the 5xx codes, timeouts and connection errors. Everything else, like 400, 404 or 422, or a bug in my code, fails immediately, because retrying won't change the result.

Then I wait using exponential backoff, one, two, four, eight seconds, capped at a maximum, and I add jitter, a random part, so that many workers that failed together don't retry at the same moment. If the server sends `Retry-After`, I use that instead. After the maximum attempts I raise the real error so the pipeline can alert.

I usually write this as a decorator, or use the `tenacity` library, which has the same features built in. I keep the sleep function injectable so it is easy to unit test.

</details>

---

## Q15. How do you handle request timeouts?

**Two timeouts in `requests`:** `timeout=(connect, read)`

| | Connect timeout | Read timeout |
| --- | --- | --- |
| What it limits | Time to open the TCP/TLS connection | Time waiting for the server to send data (between bytes) |
| Typical value | Short – 3 to 5 s | Longer – 30 to 60 s for big pages |
| If it fires | The request **never reached** the server | The server **may have done the work** but the reply didn't arrive |
| Safe to retry? | **Always** | **Only if idempotent** (GET/PUT/DELETE) or with an idempotency key |

```python
import requests


def get_with_timeouts(session: requests.Session, url: str, params: dict) -> requests.Response | None:
    try:
        return session.get(url, params=params, timeout=(3.05, 30))   # (connect, read)
    except requests.ConnectTimeout:
        return None      # never reached the server -> always safe to retry
    except requests.ReadTimeout:
        raise            # server may have done the work -> retry only if idempotent
```

Key points:

- `requests` has **no default timeout** – without one a call can hang forever and block the pipeline.
- The read timeout is **not** a total deadline – a server that drips a byte every 20 s never trips it. For a hard total limit, use an overall deadline in your loop, or `httpx` timeouts / `asyncio.wait_for`.
- **For a POST that timed out:** first check whether it happened (e.g. `GET /purchase-orders?ref=PO-123`), or resend with the **same idempotency key** ([Q17](#q17-how-do-you-prevent-duplicates-when-retrying)).
- If a vendor is **always** slow: smaller pages, an async/export endpoint (202 + polling), run it in parallel with other vendors so it doesn't delay them, and track its latency.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the first rule is that every API call must have a timeout, because `requests` will wait forever by default and one stuck call can block a whole pipeline.

I set two values. The connect timeout is short, a few seconds, and covers opening the connection. The read timeout is longer, like 30 seconds, and covers waiting for the response data.

The difference matters for retries. If the connect timeout fires, the request never reached the server, so it is always safe to retry. If the read timeout fires, the server may already have done the work, so I only retry idempotent calls like GET, or a POST that carries an idempotency key. Otherwise I first check whether the order was created before sending it again.

For a vendor that is always slow, I would use smaller pages or an async export endpoint.

</details>

---

## Q16. How do you handle partial failures in batch API processing?

**Example:** we send 10,000 forecast lines to a vendor in batches of 100. Batch 7 times out completely, and inside batch 12, 3 items fail validation.

**Answer:** Never treat a batch as all-or-nothing. **Track every item.**

1. **Per-item status** – good batch APIs return a result per item (sometimes **207 Multi-Status**). Record success / failure + reason for each id.
2. **Whole-batch failure** (timeout, 503) → mark every item in that batch as failed-temporary.
3. **Retry only the failed items**, and only if the failure is temporary (429 / 5xx), for a limited number of rounds.
4. **Permanent failures** (400 / 422 – bad SKU, missing field) → **dead-letter queue** (SQS DLQ, an S3 quarantine file or a `failed_items` table) with the error, so they can be fixed and replayed.
5. **Report** – run summary: sent / succeeded / retried / dead-lettered; run status = `SUCCESS`, `PARTIAL` or `FAILED`; alert if the failure rate is above a threshold (e.g. > 1%).
6. **Idempotent sends** – the retried items must not be applied twice ([Q17](#q17-how-do-you-prevent-duplicates-when-retrying)).

```python
RETRYABLE = {429, 500, 502, 503, 504}


def send_in_batches(items: list[dict], post_batch, batch_size: int = 100, max_rounds: int = 3):
    """post_batch(chunk) returns {item_id: status_code} – one result per item."""
    pending, succeeded, dead_letter = list(items), [], []
    for round_no in range(1, max_rounds + 1):
        retry_next = []
        for start in range(0, len(pending), batch_size):
            chunk = pending[start:start + batch_size]
            try:
                results = post_batch(chunk)
            except Exception:                             # whole call failed (timeout, 503)
                results = {item["id"]: 503 for item in chunk}
            for item in chunk:
                status = results.get(item["id"], 500)     # missing from the response = failed
                if status < 300:
                    succeeded.append(item["id"])
                elif status in RETRYABLE and round_no < max_rounds:
                    retry_next.append(item)               # temporary -> retry only this item
                else:
                    dead_letter.append({"item": item, "status": status})  # permanent -> DLQ
        pending = retry_next
        if not pending:
            break
    return succeeded, dead_letter
```

**Tested with 250 items:** one whole batch times out once, some items return 503 once, some return 422, one always returns 500 → every item ends up **either** succeeded **or** dead-lettered (never lost, never counted twice); 422 items are tried **once**, the always-500 item exactly **3** times.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the main rule with batch APIs is to never treat a batch as all-or-nothing. I track the result of every single item.

First, I read the per-item results that the API returns and record success or failure with the reason for each id. If a whole batch call fails, for example with a timeout, I mark every item in that batch as a temporary failure.

Then I retry only the failed items, and only if the failure is temporary, like 429 or 5xx, for a limited number of rounds. Permanent failures, like a 422 for an invalid SKU, go straight to a dead-letter queue with the error message, so someone can fix and replay them.

Finally, I produce a run summary with counts of sent, succeeded, retried and dead-lettered items, mark the run as partial if needed, and alert if the failure rate crosses a threshold.

</details>

---

## Q17. How do you prevent duplicates when retrying?

Retries are necessary, but a retry can repeat work that **already succeeded** (e.g. the POST worked, only the response was lost).

**1. Idempotency key (when we write to their API)** – send a unique key per **logical operation**; the server stores it and returns the first result for any repeat. The key must be **the same on every retry** – derive it from the business key, or generate once and persist it.

```python
import uuid

NAMESPACE = uuid.UUID("6f1c2a4e-0000-4000-8000-000000000001")   # fixed for our app


def idempotency_key(po_number: str, line_no: int) -> str:
    # Same business record -> same key on every retry, so the vendor can ignore repeats
    return str(uuid.uuid5(NAMESPACE, f"{po_number}:{line_no}"))


def create_po_line(session, url: str, po_number: str, line: dict):
    return session.post(
        url,
        json=line,
        headers={"Idempotency-Key": idempotency_key(po_number, line["line_no"])},
        timeout=(3.05, 30),
    )
```

**2. Upsert on the natural key (when we load their data)** – a rerun updates instead of inserting again:

```sql
INSERT INTO inventory_snapshot (vendor_id, sku, warehouse_id, snapshot_date, qty_on_hand, updated_at)
VALUES (:vendor_id, :sku, :warehouse_id, :snapshot_date, :qty_on_hand, :updated_at)
ON CONFLICT (vendor_id, sku, warehouse_id, snapshot_date)
DO UPDATE SET qty_on_hand = excluded.qty_on_hand,
              updated_at  = excluded.updated_at
```

(Tested on SQLite, which uses the same `ON CONFLICT` syntax as PostgreSQL: loading the same row twice leaves **one** row; a newer value updates it.)

**3. Other guards:**

- **Unique constraint** on the natural key – the database itself refuses duplicates.
- **Dedupe in staging** – keep the latest row per key (`ROW_NUMBER() OVER (PARTITION BY key ORDER BY updated_at DESC) = 1`).
- **Deterministic file names** in S3 (`run_date=2026-12-16/page-00042.json`) – a rerun **overwrites** instead of adding.
- **Webhooks / messages** – store processed event ids and skip repeats.

More: [ETL notes → Idempotency](../Data_Engineering_ETL_Pipelines_Interview_QA.md#q10-idempotency-in-etl) · [IIDE notes → Prevent duplicate records](../IIDE_Lead_Interview_Prep.md#q5-how-do-you-prevent-duplicate-records).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, retries are necessary, but a retry can repeat something that already worked, for example when the POST succeeded but the response got lost. So I design every step to be idempotent.

First, when we write to a vendor's API, I send an idempotency key with each request. The key is derived from the business key, like the PO number and line number, so it is exactly the same on every retry, and the vendor can recognise and ignore the repeat.

Then, when we load data into our own database, I use an upsert on the natural key, such as vendor, SKU, warehouse and snapshot date, backed by a unique constraint. A rerun simply updates the row instead of inserting it again.

Finally, I use deterministic file names in S3 so reruns overwrite, and for webhooks I store processed event ids.

</details>

---

## Q18. How do you securely store API credentials?

Basics (env vars, Secrets Manager with boto3): [Python notes → Secrets and configuration](../Python_Interview_QA.md#q5-secrets-and-configuration). What I add for a production integration:

| Rule | How |
| --- | --- |
| **Never in code or Git** | No keys in source, notebooks or config files; `.env` in `.gitignore`; a secret scanner (gitleaks / detect-secrets) in pre-commit and CI; GitHub secret scanning on |
| **Central secret store** | **AWS Secrets Manager** (built-in rotation, per-secret cost) or **SSM Parameter Store `SecureString`** (cheap, also good for normal config) – one secret per vendor per environment, e.g. `prod/vendors/acme` |
| **Least privilege** | The Lambda / Glue role may only `secretsmanager:GetSecretValue` on **its own** secret ARNs |
| **Rotation** | Rotate on a schedule (e.g. every 90 days) and when someone leaves; support two valid keys during the switch-over |
| **CI/CD** | GitHub Actions **secrets** or, better, **OIDC** to assume an AWS role – no long-lived AWS keys stored anywhere |
| **Never log secrets** | Mask `Authorization` headers; use Pydantic `SecretStr` so values print as `**********` |
| **Cache, don't fetch every call** | Fetch once per container; on a 401, clear the cache and fetch again (the key may have been rotated) |
| **If leaked** | Revoke and rotate **immediately** – deleting it from Git history is not enough |

```python
import functools
import json

import boto3


@functools.lru_cache(maxsize=None)          # fetch once per container, not on every call
def get_vendor_secret(secret_id: str) -> dict:
    client = boto3.client("secretsmanager")
    return json.loads(client.get_secret_value(SecretId=secret_id)["SecretString"])


# api_key = get_vendor_secret("prod/vendors/acme")["api_key"]   # IAM allows only this secret
```

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, API credentials must never live in code or Git, and only the process that needs a secret should be able to read it.

First, I store each vendor's credentials in AWS Secrets Manager or as a SecureString in SSM Parameter Store, separately for each environment. The Lambda or Glue role gets least-privilege access to only its own secrets. The code fetches the secret at runtime and caches it, so we don't call Secrets Manager on every request.

Then I protect against leaks: `.env` files are git-ignored, a secret scanner runs in pre-commit and CI, CI uses OIDC instead of stored AWS keys, and secrets are never logged.

Finally, I rotate keys on a schedule and when people leave. If a key ever leaks, I revoke and rotate it immediately, because removing it from Git history is not enough.

</details>

---

## Q19. How do you integrate multiple third-party APIs into one pipeline?

**Answer:** One **connector (adapter) per vendor** behind a **common interface**, all mapped into **one canonical schema**, driven by **per-vendor config**, with **failures isolated** per vendor.

```python
from abc import ABC, abstractmethod
from dataclasses import dataclass
from datetime import datetime, timezone


@dataclass(frozen=True)
class InventoryRecord:            # the ONE canonical schema every vendor is mapped into
    vendor_id: str
    sku: str
    warehouse_id: str
    qty_on_hand: int
    as_of: datetime


class VendorConnector(ABC):
    vendor_id: str

    @abstractmethod
    def fetch_raw(self) -> list[dict]:
        """Call the vendor API (auth, pagination, retries live here)."""

    @abstractmethod
    def to_canonical(self, raw: dict) -> InventoryRecord:
        """Map one vendor record to the canonical schema."""

    def run(self) -> list[InventoryRecord]:
        return [self.to_canonical(r) for r in self.fetch_raw()]


class AcmeConnector(VendorConnector):
    vendor_id = "acme"

    def __init__(self, client):
        self.client = client

    def fetch_raw(self):
        return self.client.get_stock()           # e.g. {"item": "A-1", "site": "PUNE", "qty": "40", ...}

    def to_canonical(self, raw):
        return InventoryRecord(self.vendor_id, raw["item"].upper(), raw["site"],
                               int(raw["qty"]), datetime.fromisoformat(raw["ts"]))


class GlobexConnector(VendorConnector):
    vendor_id = "globex"

    def __init__(self, client):
        self.client = client

    def fetch_raw(self):
        return self.client.list_inventory()      # e.g. {"productCode": "a-1", "location": {"code": "PUNE"}, ...}

    def to_canonical(self, raw):
        return InventoryRecord(self.vendor_id, raw["productCode"].upper(), raw["location"]["code"],
                               raw["available"] + raw["reserved"],
                               datetime.fromtimestamp(raw["updatedEpoch"], tz=timezone.utc))


def run_all(connectors: list[VendorConnector], log) -> dict[str, list[InventoryRecord]]:
    results = {}
    for connector in connectors:
        try:
            results[connector.vendor_id] = connector.run()
        except Exception:                        # one bad vendor must not stop the others
            log.exception("vendor %s failed", connector.vendor_id)
    return results
```

(Tested with mocked vendor clients: two different payload shapes become identical `InventoryRecord`s, and a vendor that times out is logged while the others still load.)

| Design piece | Why |
| --- | --- |
| **Adapter per vendor** | Each vendor's auth, pagination and field names stay inside its own class |
| **Common interface** | The pipeline only calls `run()` – it doesn't care which vendor it is |
| **Canonical schema** | Downstream SQL, dashboards and validation are written **once** |
| **Per-vendor config** (YAML / DB table) | Base URL, auth type, secret name, rate limit, page size, timeout, schedule, field mapping – adding a vendor is mostly config |
| **Shared utilities** | One HTTP session builder, retry, rate limiter, logging – not copied 10 times |
| **Isolated failures** | Status per vendor; one vendor down ≠ pipeline down |
| **Tests per connector** | Recorded sample responses → mapping tests in CI |

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the key is to keep each vendor's differences in one place and make everything after that identical.

First, I would define one canonical schema, for example an inventory record with vendor, SKU, warehouse, quantity and timestamp. Then I would write one connector per vendor, all following the same interface: one method fetches the raw data, handling that vendor's auth, pagination and retries, and another maps a raw record into the canonical schema.

Next, I would keep vendor-specific settings, like base URL, secret name, rate limit, page size and timeout, in configuration, and share common utilities like the HTTP session, retry logic and rate limiter.

Finally, the pipeline loops over connectors and isolates failures, so if one vendor is down, the others still load and that vendor's failure is logged and alerted. Adding a new vendor becomes one class plus config.

</details>

---

## Q20. How do you monitor API response time and failure rates?

**What to measure – per vendor and per endpoint:**

| Metric | Why |
| --- | --- |
| Request count | Volume, and closeness to the rate limit |
| **Latency p50 / p95 / p99** | p95 shows what slow users / pages feel; an average hides spikes |
| **Error rate** – 4xx vs 5xx separately | 4xx usually = our bug or expired credentials; 5xx = vendor problem |
| **429 count** | We are too aggressive, or the vendor lowered the limit |
| Timeouts and retries | Retries hide problems – if retries rise, the vendor is degrading |
| Records fetched vs expected | Catches "200 OK but empty / partial" responses |
| **Data freshness** | Time since the last successful sync per vendor |
| DLQ / quarantine size | Bad records building up |

**How:** log **one structured line per call**, then turn logs into metrics (CloudWatch Logs metric filters / Embedded Metric Format, or Prometheus / Datadog).

```python
import json
import logging
import time

log = logging.getLogger("api_metrics")


def timed_call(vendor: str, endpoint: str, func, *args, **kwargs):
    """Run an API call and log one structured line per call: vendor, latency, status."""
    start = time.perf_counter()
    status = "exception"
    try:
        response = func(*args, **kwargs)
        status = response.status_code
        return response
    finally:
        log.info(json.dumps({
            "metric": "vendor_api_call",
            "vendor": vendor,
            "endpoint": endpoint,
            "status": status,
            "latency_ms": round((time.perf_counter() - start) * 1000, 1),
        }))
```

**Alerts (examples):** error rate > 5% for 10 min · p95 latency > 2× its normal level · any vendor with no successful sync in 2 hours · 429s rising · DLQ not empty. Each alert says **which vendor** and links to a runbook.

**Dashboard:** one row per vendor – calls, p95, error %, last successful sync, records loaded. A weekly **vendor SLA report** (uptime, p95, completeness) gives evidence for vendor discussions.

Production debugging and alerting in depth: [06_Production_Debugging_Monitoring_QA.md](06_Production_Debugging_Monitoring_QA.md).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, monitoring an integration means knowing, per vendor, how fast it is, how often it fails and how fresh our data is.

First, I would wrap every API call so it logs one structured line with the vendor, endpoint, status code and latency. Then I turn those logs into metrics, for example with CloudWatch metric filters, and track request count, p50 and p95 latency, error rate split into 4xx and 5xx, 429s, retries, and records fetched against expected. I use p95 rather than the average because averages hide slow spikes.

Next, I set alerts, such as the error rate above five percent for ten minutes, p95 doubling, or no successful sync for a vendor in two hours, each with a runbook.

Finally, a dashboard shows one row per vendor, and a weekly SLA report gives us evidence when we talk to vendors.

</details>

---

# 3. Design Scenario – Inventory Data from 10 Vendor APIs

> **"A supply chain company receives inventory data from 10 vendors via REST APIs. Some are slow, some fail, some return incomplete records. Design a Python application to collect, validate, transform and store this data."**

**Architecture:**

```
                 Scheduler: EventBridge / Airflow / Step Functions (per-vendor schedule)
                                            │
                                            ▼
┌──────────────────────────── Ingestion service (Python) ────────────────────────────┐
│ vendors.yaml ──► one Connector per vendor (Acme, Globex, … 10)                      │
│                  shared HTTP client: timeouts · retry + backoff + jitter ·          │
│                  per-vendor rate limiter · circuit breaker · secrets from SM        │
│                  vendors fetched concurrently (asyncio + httpx), failures isolated  │
└───────────────────────────────────────────┬────────────────────────────────────────┘
                                            │ raw JSON, page by page (+ cursor checkpoint)
                                            ▼
                 S3 raw/vendor=acme/date=2026-12-16/run=<run_id>/page-0001.json
                                            │
                                            ▼
                 Validate (Pydantic) ──── invalid / incomplete ───► S3 quarantine/ + quarantine table
                                            │ valid
                                            ▼
                 Transform → canonical schema (SKU mapping, units, UTC, dedupe latest)
                                            │
                                            ▼
                 Staging table ──► MERGE / upsert ──► warehouse: inventory_snapshot
                                            │
              ┌─────────────────────────────┼──────────────────────────────┐
              ▼                             ▼                              ▼
     Run / audit table              Metrics + alerts per vendor       Dashboards + weekly
     (counts, status, cursor)       (CloudWatch → SNS / Slack)        vendor SLA report
```

**Step by step:**

| # | Layer | What it does |
| --- | --- | --- |
| 1 | **Config** | `vendors.yaml` (or a DB table): base URL, auth type, secret name, rate limit, page size, timeouts, schedule, field mapping |
| 2 | **Connectors** | One adapter per vendor with a common interface ([Q19](#q19-how-do-you-integrate-multiple-third-party-apis-into-one-pipeline)) |
| 3 | **Concurrent fetch** | API calls are I/O-bound → `asyncio` + `httpx` (or a thread pool). Each vendor has its **own timeout, rate limiter and retries**, so a slow vendor never delays the others. At larger scale: one Lambda / ECS task per vendor via a Step Functions **Map** state |
| 4 | **Resilience** | Retries with backoff + jitter for 429/5xx/timeouts ([Q14](#q14-implement-retry-with-exponential-backoff-and-jitter)), circuit breaker for vendors that are down, cursor checkpoints ([Q12](#q12-how-do-you-fetch-1-million-records-from-a-paginated-api)) |
| 5 | **Raw landing** | Save responses **exactly as received** in S3, partitioned by vendor / date / run – lets us replay and debug without calling the vendor again |
| 6 | **Validation** | Pydantic model: required fields, types, `qty >= 0`, known warehouse codes. Bad / incomplete rows → **quarantine** with the reason. If > 5% of a vendor's rows fail, stop that vendor's load and alert (probably an API change) |
| 7 | **Transform** | Map to the canonical schema: vendor SKU → internal SKU (mapping table), units (cases → eaches), warehouse codes, timestamps to UTC, keep the latest row per key |
| 8 | **Load** | Staging table + `MERGE` / upsert on `(vendor_id, sku, warehouse_id, snapshot_date)` → reruns are **idempotent** |
| 9 | **Audit** | Run table per vendor: run id, start/end, status (`SUCCESS` / `PARTIAL` / `FAILED`), fetched / valid / quarantined / loaded counts, last cursor |
| 10 | **Monitoring** | Per-vendor latency, error rate, 429s, freshness, quarantine rate → alerts ([Q20](#q20-how-do-you-monitor-api-response-time-and-failure-rates)) |
| 11 | **Reporting** | Dashboard shows data freshness per vendor (so planners know when stock data is stale) + weekly **vendor SLA report** |
| 12 | **Security & quality** | Secrets per vendor in Secrets Manager, least-privilege IAM; unit tests per connector with recorded responses, CI on every PR |

**Validation with quarantine (tested):**

```python
from datetime import datetime

from pydantic import BaseModel, Field, ValidationError, field_validator


class InventoryIn(BaseModel):
    vendor_id: str
    sku: str = Field(min_length=1)
    warehouse_id: str = Field(min_length=1)
    qty_on_hand: int = Field(ge=0)                 # negative stock = bad record
    as_of: datetime

    @field_validator("sku")
    @classmethod
    def clean_sku(cls, value: str) -> str:
        return value.strip().upper()


def validate_batch(rows: list[dict]) -> tuple[list[InventoryIn], list[dict]]:
    good, quarantined = [], []
    for row in rows:
        try:
            good.append(InventoryIn(**row))
        except ValidationError as exc:
            quarantined.append({"row": row, "errors": exc.errors(include_url=False)})
    return good, quarantined
```

**Concurrent fetch with isolated failures (tested with `httpx.MockTransport` – one vendor OK, one returns 503, one times out):**

```python
import asyncio

import httpx


async def fetch_vendor(client: httpx.AsyncClient, vendor: dict) -> list[dict]:
    resp = await client.get(vendor["url"], timeout=vendor["timeout_s"])   # per-vendor timeout
    resp.raise_for_status()
    return resp.json()["data"]


async def fetch_all(vendors: list[dict], transport=None) -> dict[str, list[dict] | Exception]:
    async with httpx.AsyncClient(transport=transport) as client:
        results = await asyncio.gather(
            *(fetch_vendor(client, v) for v in vendors),
            return_exceptions=True,          # one slow or failed vendor doesn't stop the rest
        )
    return {v["vendor_id"]: r for v, r in zip(vendors, results)}
```

The result is a dict where each vendor has either its data or its exception – the healthy vendors are loaded, and the failed ones are marked `FAILED` in the run table and alerted.

**Handling the three problems from the question:**

| Problem | Handling |
| --- | --- |
| **Slow vendors** | Per-vendor timeouts, concurrent fetching, smaller pages or an async export endpoint, incremental `updated_since` pulls, latency tracked |
| **Failing vendors** | Retries with backoff for temporary errors, circuit breaker, checkpoint and resume, failure isolated to that vendor, last good data kept with a "stale" flag, alert |
| **Incomplete records** | Pydantic validation, quarantine with reason, threshold alert, completeness % in the vendor SLA report, replay after the vendor fixes data |

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the design has to assume vendors will be slow, fail and send bad data, and still deliver trustworthy inventory to the business.

First, I would build one config-driven connector per vendor behind a common interface. A shared HTTP client gives each connector timeouts, retries with backoff, a rate limiter and a circuit breaker. Vendors are fetched concurrently with `asyncio` and `httpx`, so one slow vendor never blocks the others.

Then I land the raw responses in S3 exactly as received, so we can replay. Next, I validate each record with Pydantic. Incomplete rows go to quarantine with the reason, and if too many fail, I stop that vendor and alert. Valid rows are mapped to one canonical schema and upserted into the warehouse, so reruns are idempotent.

Finally, a run table records counts and status per vendor, and dashboards show freshness, error rates and a weekly vendor SLA report.

</details>

---

# 4. Quick Revision – Cheat Sheet

| Question | One-line answer |
| --- | --- |
| REST API | Resources + URLs + HTTP methods + JSON, stateless |
| Safe vs idempotent | Safe = no change (GET); idempotent = repeat gives same result (GET, PUT, DELETE – **not POST**) |
| 2xx / 4xx / 5xx | Success / my request is wrong / their side failed |
| Retryable codes | 429, 500, 502, 503, 504 + timeouts and connection errors |
| 401 vs 403 | Not authenticated vs authenticated but not allowed |
| JWT | `header.payload.signature`; signed **not encrypted**; short-lived access + refresh token |
| Cursor vs offset | Cursor = "after this id" → stable when data changes and fast; offset can skip / duplicate |
| Rate limit | 429 + `Retry-After`; stay under it with a client-side limiter; token bucket allows bursts |
| 100 requests/minute | Sliding-window limiter at ~90/min, shared across workers, still handle 429 |
| 1 million records | Cursor generator, page-by-page writes, checkpoint cursor after each write, idempotent writes |
| Backoff + jitter | Wait 1, 2, 4, 8 s (capped) + randomness; limited attempts; `tenacity` or own decorator |
| Connect vs read timeout | Never reached server (always retry) vs server may have done it (retry only if idempotent) |
| Sync vs async API | Wait for result vs 202 + poll status URL / webhook |
| Webhook | They call us: verify HMAC, reply fast, process via queue, dedupe by event id |
| Partial batch failure | Track per item, retry only temporary failures, DLQ permanent ones, report counts |
| No duplicates on retry | Idempotency key + upsert on natural key + unique constraint + deterministic file names |
| API secrets | Secrets Manager / SSM, least privilege, rotation, never in Git or logs, OIDC in CI |
| Many vendors | Adapter per vendor + common interface + canonical schema + per-vendor config + isolated failures |
| Monitoring | Per vendor: p95 latency, error rate (4xx/5xx), 429s, freshness, DLQ size → alerts |
| 10-vendor design | Config → connectors → concurrent fetch → S3 raw → Pydantic validate / quarantine → canonical → upsert → audit + alerts |
