# AI, LLM & Agentic AI – Software Developer (Supply Chain Analytics) Interview Q&A

AI is a **preferred** skill for this role: be clear on LLM integration, LangChain/LangGraph, agents, tool calling, cost and safety, and always show that **numbers come from the database, not from the model**.

> The basics (LLM, prompt engineering, RAG, agents) are already in [AI_Implementation_Analytics_Interview_QA.md](../AI_Implementation_Analytics_Interview_QA.md). This file links there and adds the developer and supply chain angle. All code below runs offline – the LLM is faked, no real API is called.

## Table of Contents

1. [LLM & Prompt Basics](#1-llm--prompt-basics)
2. [Building LLM Features in Python](#2-building-llm-features-in-python)
3. [Agents, RAG & Tool Calling](#3-agents-rag--tool-calling)
4. [Reliability, Hallucinations & Cost](#4-reliability-hallucinations--cost)
5. [AI for Data Quality, Reporting & Forecasting](#5-ai-for-data-quality-reporting--forecasting)
6. [Practical Scenarios](#6-practical-scenarios)
7. [Quick Revision – Cheat Sheet](#7-quick-revision--cheat-sheet)

---

# 1. LLM & Prompt Basics

## Q1. What is an LLM?

A Large Language Model is a model trained on huge amounts of text that predicts the next token, so it can understand and generate language – summarise, extract fields, answer questions, write SQL or code. Examples: GPT, Claude, Gemini, Llama (served by Groq). It does **not** look up facts or calculate reliably – you give it the data.

[Full answer](../AI_Implementation_Analytics_Interview_QA.md#q4-what-is-an-llm)

---

## Q2. What is prompt engineering?

Writing clear instructions with the right context: **role, task, data, output format, constraints** ("use only the data given; say you don't know otherwise"). For developers add: few-shot examples, a fixed JSON output format, and low temperature for factual tasks.

[Full answer](../AI_Implementation_Analytics_Interview_QA.md#q6-what-is-prompt-engineering)

---

# 2. Building LLM Features in Python

## Q3. How do you integrate an LLM API into a Python application?

| Step | What I do |
| ---- | --------- |
| Client | Create the SDK client **once** (reuse connections). API key from env / Secrets Manager, never in code |
| System prompt | Fixed role and rules: "You are a supply chain analyst. Use only the data given." |
| Structured output | Ask for JSON (or use the provider's JSON / structured-output mode) and **validate it with Pydantic** |
| Timeouts & retries | Timeout on every call; retry only on 429 / 5xx / timeout, with exponential backoff |
| Invalid output | Re-ask once with "reply with JSON only", then fail cleanly |
| Logging | Request id, model, latency, input/output tokens – **not** sensitive data |
| Cost | Tokens × price per request, logged and summed per feature / per day |

```python
import json
import logging
import time

from pydantic import BaseModel, Field, ValidationError

logging.basicConfig(level=logging.INFO, format="%(levelname)s %(message)s")
log = logging.getLogger("llm")

PRICE_PER_1K = {"input": 0.0005, "output": 0.0015}   # example prices – check your provider


class TransientLLMError(Exception):
    """Timeout, 429 or 5xx – worth retrying."""


class StockInsight(BaseModel):
    warehouse: str
    risk: str = Field(pattern="^(shortage|excess|ok)$")
    summary: str = Field(max_length=300)


SYSTEM_PROMPT = (
    "You are a supply chain analyst. Use ONLY the data given. "
    'Reply with JSON only: {"warehouse": str, "risk": "shortage|excess|ok", "summary": str}'
)


def call_llm(send, user_prompt: str, max_retries: int = 3) -> StockInsight:
    """send(messages, timeout, max_tokens) is the provider SDK call, injected so it can be mocked."""
    messages = [{"role": "system", "content": SYSTEM_PROMPT},
                {"role": "user", "content": user_prompt}]
    for attempt in range(1, max_retries + 1):
        start = time.perf_counter()
        try:
            reply = send(messages, timeout=20, max_tokens=300)
        except TransientLLMError as exc:
            wait = 2 ** attempt * 0.01                     # real code: 2, 4, 8 seconds + jitter
            log.warning("attempt=%s error=%s retry_in=%.2fs", attempt, exc, wait)
            time.sleep(wait)
            continue
        latency_ms = (time.perf_counter() - start) * 1000
        cost = (reply["usage"]["input_tokens"] * PRICE_PER_1K["input"]
                + reply["usage"]["output_tokens"] * PRICE_PER_1K["output"]) / 1000
        log.info("latency_ms=%.0f tokens=%s cost_usd=%.6f", latency_ms, reply["usage"], cost)
        try:
            return StockInsight.model_validate(json.loads(reply["text"]))
        except (json.JSONDecodeError, ValidationError) as exc:
            log.warning("attempt=%s invalid output: %s", attempt, exc.__class__.__name__)
            messages.append({"role": "user", "content": "Invalid JSON. Reply with the JSON object only."})
    raise RuntimeError("LLM failed after retries")


# ---- offline fake provider: first a 429, then bad JSON, then a good answer ----
replies = iter([
    TransientLLMError("429 Too Many Requests"),
    {"text": "Sure! Here is the answer...", "usage": {"input_tokens": 120, "output_tokens": 10}},
    {"text": '{"warehouse": "Pune", "risk": "excess", "summary": "95 days of cover vs a 60-day target."}',
     "usage": {"input_tokens": 140, "output_tokens": 30}},
])

def fake_send(messages, timeout, max_tokens):
    item = next(replies)
    if isinstance(item, Exception):
        raise item
    return item

print(call_llm(fake_send, "Pune: on hand 9,500 units, avg daily sales 100."))
```

Output: a 429 warning, an "invalid output" warning, then `warehouse='Pune' risk='excess' summary='95 days of cover vs a 60-day target.'`.

> **Why inject `send`?** The LLM call can be replaced by a fake in pytest, so tests run offline and free (see [07_CICD_Git_Testing_QA.md](07_CICD_Git_Testing_QA.md)). Basic version: [Integrating an LLM](../AI_Implementation_Analytics_Interview_QA.md#q5-how-do-you-integrate-an-llm-into-an-existing-application).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, integrating an LLM is like integrating any external API, but the output is less predictable, so validation matters more.

I create the client once and read the API key from environment variables or Secrets Manager. I keep a fixed system prompt with the role and rules, such as "use only the data given", and I ask for a fixed JSON format, which I validate with a Pydantic model. If the JSON is invalid, I ask once more and then fail cleanly.

Every call has a timeout, and I retry only on timeouts, 429s and 5xx errors, with exponential backoff. I log the request id, latency and token counts, and calculate the cost per request, so I can see the cost per feature. I also wrap the call in a function I can mock, so tests run without calling the real API.

</details>

---

## Q4. What is LangChain?

A Python framework with **ready-made building blocks** for LLM apps:

| Block | What it gives you |
| ----- | ----------------- |
| Chat model wrappers | Same interface for OpenAI, Groq, Bedrock, Gemini – switch provider in one line |
| Prompt templates | Reusable prompts with variables |
| Output parsers / structured output | Turn the reply into a string, JSON or a Pydantic object |
| Retrievers & vector stores | Building blocks for RAG |
| Tools | Python functions the model can call |
| LCEL | Join steps with the pipe operator: `prompt \| llm \| parser` |

```python
from langchain_core.language_models import FakeListChatModel   # stands in for ChatGroq / ChatOpenAI
from langchain_core.output_parsers import StrOutputParser
from langchain_core.prompts import ChatPromptTemplate

prompt = ChatPromptTemplate.from_messages([
    ("system", "You are a supply chain analyst. Answer in one sentence."),
    ("user", "Explain this metric for {warehouse}: {metric}"),
])
llm = FakeListChatModel(responses=["Pune holds 95 days of stock, well above the 60-day target."])

chain = prompt | llm | StrOutputParser()        # LCEL: prompt -> model -> parser
print(chain.invoke({"warehouse": "Pune", "metric": "days_of_cover = 95"}))
```

**When not to use it:** for one simple LLM call, the provider SDK directly is simpler and easier to debug.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, LangChain is a framework that gives ready-made building blocks for LLM applications, so we don't write the same plumbing again and again.

It gives a common interface for chat models, so I can switch from one provider to another, for example to a Groq-hosted model, with a one-line change. It also has prompt templates, output parsers for structured output, retrievers and vector store integrations for RAG, and tools that the model can call. Steps can be joined like a pipeline: prompt, then model, then parser.

I used LangChain in RAG and agent projects. For a single simple call, though, I would use the provider SDK directly, because it has fewer layers and is easier to debug.

</details>

---

## Q5. What is LangGraph?

A library (from the LangChain team) to build LLM workflows and agents as a **graph**:

| Concept | Meaning |
| ------- | ------- |
| **Nodes** | Python functions – call the LLM, validate, run a query, call an API |
| **Shared state** | One typed dict passed through the graph; each node returns the fields it updates |
| **Edges** | Fixed next step (`generate_sql → validate_sql`) |
| **Conditional edges** | A function picks the next node from the state (valid → run, invalid → retry) |
| **Loops** | An edge can go back – "fix the SQL and try again", with a max-attempt limit |
| **Checkpoints** | State saved after every step (per `thread_id`) – resume after failure, keep conversation memory |
| **Human-in-the-loop** | Pause before a risky node (e.g. sending a report), wait for approval, then continue |

```python
from typing import TypedDict

from langgraph.checkpoint.memory import MemorySaver
from langgraph.graph import END, START, StateGraph


class State(TypedDict):
    question: str
    sql: str
    error: str
    attempts: int
    answer: str


def generate_sql(state: State) -> dict:
    # Real code: call the LLM with schema + question (+ previous error).
    sql = "SELEC * FROM inventory" if state["attempts"] == 0 else "SELECT warehouse, qty FROM inventory"
    return {"sql": sql, "attempts": state["attempts"] + 1}


def validate_sql(state: State) -> dict:
    ok = state["sql"].upper().startswith("SELECT ")
    return {"error": "" if ok else "Query must start with SELECT"}


def run_query(state: State) -> dict:
    return {"answer": f"Ran: {state['sql']}"}      # real code: read-only DB user + timeout


def route_after_validation(state: State) -> str:
    if not state["error"]:
        return "run_query"
    return "generate_sql" if state["attempts"] < 3 else END   # loop back, max 3 tries


graph = StateGraph(State)
graph.add_node("generate_sql", generate_sql)
graph.add_node("validate_sql", validate_sql)
graph.add_node("run_query", run_query)
graph.add_edge(START, "generate_sql")
graph.add_edge("generate_sql", "validate_sql")
graph.add_conditional_edges("validate_sql", route_after_validation)
graph.add_edge("run_query", END)

app = graph.compile(checkpointer=MemorySaver())        # saves state after every step
config = {"configurable": {"thread_id": "analyst-42"}}
result = app.invoke({"question": "Stock by warehouse?", "sql": "", "error": "", "attempts": 0, "answer": ""}, config)
print(result["attempts"], result["answer"])   # 2 Ran: SELECT warehouse, qty FROM inventory
```

The first SQL fails validation, the conditional edge loops back, the second attempt passes. For human approval you compile with `interrupt_before=["send_report"]`; the graph stops there and resumes from the checkpoint once a person approves.

**LangChain vs LangGraph:** LangChain = building blocks and simple linear chains. LangGraph = control flow – branches, loops, retries, state, memory, human approval. My NL-to-SQL agent used LangGraph – see [Q4 in the IIDE notes](../IIDE_Lead_Interview_Prep.md#q4-how-does-your-natural-language-to-sql-agent-work).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, LangGraph lets me build an LLM workflow as a graph, where I control exactly which steps can happen and in which order.

Each node is a normal Python function, for example generate SQL, validate SQL or run the query. All nodes share one state object, and each node updates only its own fields. Conditional edges decide the next node from the state, so if validation fails, the graph loops back to generate the SQL again with the error message, with a limit on attempts.

Checkpoints save the state after every step, which gives memory per conversation and lets a run resume. I can also pause before a risky step for human approval.

I used LangGraph for the natural-language-to-SQL agent in Samuel, because I needed the validate-and-retry loop, which is hard to express in a simple chain.

</details>

---

# 3. Agents, RAG & Tool Calling

## Q6. What is an AI agent?

An LLM in a loop that **decides the next action**, calls tools (APIs, DB queries, functions), looks at the result and continues until the task is done – inside limits you set (allowed tools, max steps, approvals).

[Full answer](../AI_Implementation_Analytics_Interview_QA.md#q9-what-is-an-ai-agent) · [Chatbot vs agent](../AI_Implementation_Analytics_Interview_QA.md#q10-llm-chatbot-vs-ai-agent)

---

## Q7. How is an agent different from a traditional application?

| Traditional application | AI agent |
| ----------------------- | -------- |
| Developer writes every step and branch | Model decides which step / tool comes next |
| Deterministic – same input, same output | Non-deterministic – may take a different path |
| Easy to unit test | Needs evaluation sets, tracing of every step, guardrails |
| Fails with a clear exception | Can fail "softly" – a wrong but confident answer |
| Cheap and fast | Each step costs tokens and latency |
| Best for known, fixed processes | Best for open questions where the path depends on the data |

**My rule:** use normal code for anything that must be exact (calculations, approvals, writes). Use an agent only where flexibility is needed, and give it **tested functions** as tools, not free access.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the main difference is who decides the steps. In a traditional application, I write every step and branch, so the same input always gives the same output, and it is easy to test.

In an agent, the model decides which tool to call next based on the question and the results so far. That makes it flexible for open questions, but it is non-deterministic, it costs tokens on every step, and it can be confidently wrong.

So I keep anything that must be exact, like calculations, approvals or writes to the database, in normal tested code. The agent gets those tested functions as tools, with a step limit and logging of every action. That way I get flexibility without losing control.

</details>

---

## Q8. What is RAG?

Retrieval-Augmented Generation: find the relevant chunks from your own documents (embeddings + vector DB), put them in the prompt, and let the LLM answer **only from them, with sources**. In supply chain: answering from SOPs, vendor contracts, SLA documents or past incident notes.

For **numbers** (stock, sales), don't use RAG over documents – query the database through tested metric functions or validated SQL (see [Q17](#q17-an-analyst-asks-which-warehouse-has-excess-inventory--build-an-ai-powered-app-to-answer)).

[Full answer](../AI_Implementation_Analytics_Interview_QA.md#q7-what-is-rag-retrieval-augmented-generation) · [RAG vs fine-tuning](../AI_Implementation_Analytics_Interview_QA.md#q8-rag-vs-fine-tuning)

---

## Q9. How do you connect an agent to external APIs?

Through **tool / function calling**:

1. **Describe each tool** with a name, a description and a JSON schema for its arguments.
2. Send the question + tool list to the model.
3. The model replies with a **tool call** (name + JSON arguments), not text.
4. **Your code executes it** – after checking the tool is allow-listed, the arguments are valid (Pydantic), and the user has permission.
5. Send the result back to the model as a tool message.
6. Repeat until the model gives a final answer – with a **max-steps** limit.

```python
import json

from pydantic import BaseModel, Field, ValidationError

# 1. Tool schema – what the model is told it can call
TOOLS = [{
    "name": "get_stock_level",
    "description": "Current on-hand units for one SKU in one warehouse.",
    "parameters": {
        "type": "object",
        "properties": {"sku": {"type": "string"}, "warehouse": {"type": "string"}},
        "required": ["sku", "warehouse"],
    },
}]


class StockArgs(BaseModel):
    sku: str = Field(pattern=r"^SKU-\d{3}$")
    warehouse: str


def get_stock_level(sku: str, warehouse: str) -> dict:
    return {"sku": sku, "warehouse": warehouse, "on_hand": 420}   # real code: calls the WMS API


REGISTRY = {"get_stock_level": (get_stock_level, StockArgs)}   # allow-list of tools


def run_tool(call: dict, user_role: str) -> dict:
    name = call["name"]
    if name not in REGISTRY:
        return {"error": f"unknown tool {name}"}
    if user_role not in {"analyst", "planner"}:
        return {"error": "not allowed"}
    func, schema = REGISTRY[name]
    try:
        args = schema.model_validate(json.loads(call["arguments"]))
    except (json.JSONDecodeError, ValidationError) as exc:
        return {"error": f"bad arguments: {exc.__class__.__name__}"}
    return func(**args.model_dump())


# 2. Fake model: first asks for a tool, then answers using the tool result
def fake_model(messages, tools):
    if messages[-1]["role"] == "user":
        return {"tool_call": {"name": "get_stock_level",
                              "arguments": '{"sku": "SKU-101", "warehouse": "Pune"}'}}
    result = json.loads(messages[-1]["content"])
    return {"text": f"Pune has {result['on_hand']} units of SKU-101."}


def agent(question: str, user_role: str, max_steps: int = 5) -> str:
    messages = [{"role": "user", "content": question}]
    for _ in range(max_steps):                       # hard limit on the loop
        reply = fake_model(messages, TOOLS)
        if "text" in reply:
            return reply["text"]
        result = run_tool(reply["tool_call"], user_role)   # YOUR code executes the tool
        messages.append({"role": "tool", "content": json.dumps(result)})
    return "Stopped: too many steps."


print(agent("How many SKU-101 are in Pune?", user_role="analyst"))   # Pune has 420 units of SKU-101.
print(run_tool({"name": "delete_order", "arguments": "{}"}, "analyst"))  # {'error': 'unknown tool delete_order'}
```

> **Key point:** the model never calls the API itself. It only *asks*; my code decides whether to run it. The external API call inside the tool still needs timeouts, retries and rate-limit handling – see [04_REST_API_Integration_QA.md](04_REST_API_Integration_QA.md). Short definition: [function calling](../AI_Implementation_Analytics_Interview_QA.md#7-production-ai-concepts--20-questions-answered).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, an agent connects to external APIs through tool calling. I describe each tool to the model with a name, a description and a JSON schema for its arguments, for example get stock level for a SKU and a warehouse.

The model does not call the API itself. It replies with a tool call, meaning the tool name and the arguments. My code then checks that the tool is on the allow-list, validates the arguments with Pydantic, and checks that the user has permission. Only then does it call the real API, with the usual timeout and retry handling.

The result goes back to the model as a tool message, and the loop continues until the model gives a final answer, with a maximum number of steps. Read-only tools run automatically, while anything that changes data needs human approval.

</details>

---

# 4. Reliability, Hallucinations & Cost

## Q10. How do you handle hallucinations?

| Technique | Example |
| --------- | ------- |
| Ground the model | Give it the real data (query results, RAG chunks); "use only this data" |
| Let it say "I don't know" | Explicit instruction + a fallback message |
| **Don't let it calculate** | SQL/Python computes numbers; the LLM only writes text around them |
| Structured output + validation | Pydantic schema, allowed values, numbers checked against the source (see [Q14](#q14-how-can-ai-automate-reporting)) |
| Low temperature | 0–0.2 for factual tasks |
| Citations | Show which table, API or document each fact came from |
| Evaluation set | Fixed questions with known answers, run on every prompt/model change |
| Human review | For decisions with money or customer impact |

More: [hallucination](../AI_Implementation_Analytics_Interview_QA.md#7-production-ai-concepts--20-questions-answered) · [how I reduced it in the RAG project](../IIDE_Lead_Interview_Prep.md#q6--how-did-you-improve-answer-quality-and-reduce-hallucinations)

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a hallucination is a confident but wrong answer, and in analytics the dangerous case is a wrong number that looks right.

My main rule is that the LLM never calculates important numbers. SQL or Python computes them, and the model only explains them. I ground the model with the real data and tell it to answer only from that data, or say it does not know.

I ask for structured output and validate it, and for reports I check that every number in the text exists in the computed metrics. I keep the temperature low and show the data source for each fact.

Finally, I keep an evaluation set of questions with known answers and run it whenever the prompt or model changes. For decisions with business impact, a person reviews the output.

</details>

---

## Q11. How do you handle LLM API failures?

| Failure | Handling |
| ------- | -------- |
| Timeout | Set a timeout on every call (e.g. 20–30 s); retry |
| 429 rate limit | Retry with exponential backoff + jitter; respect `Retry-After`; queue / limit concurrency |
| 5xx / overloaded | Retry a few times, then **fall back** to another model or provider |
| Provider keeps failing | **Circuit breaker** – stop calling it for a cool-down period |
| 400 / bad request, invalid key | Don't retry – fix the request; alert |
| Invalid output | Re-ask once, then fail cleanly |
| Everything failed | **Graceful message** – the core feature (numbers, dashboard) still works without the AI part |

```python
import random
import time


class RetryableError(Exception):      # timeout, 429, 500, 502, 503
    pass


class CircuitBreaker:
    def __init__(self, max_failures=5, cooldown_s=60):
        self.max_failures, self.cooldown_s = max_failures, cooldown_s
        self.failures, self.opened_at = 0, None

    def is_open(self) -> bool:
        if self.opened_at and time.time() - self.opened_at < self.cooldown_s:
            return True
        if self.opened_at:                                # cooldown over: try again
            self.opened_at, self.failures = None, 0
        return False

    def record(self, ok: bool):
        self.failures = 0 if ok else self.failures + 1
        if self.failures >= self.max_failures:
            self.opened_at = time.time()


def call_with_retry(call, prompt, retries=3, base_delay=1.0):
    for attempt in range(retries):
        try:
            return call(prompt)
        except RetryableError:
            if attempt == retries - 1:
                raise
            time.sleep(base_delay * 2 ** attempt + random.uniform(0, 0.1))   # backoff + jitter


def ask(prompt, providers, breakers):
    for name, call in providers:                          # primary first, then fallback
        if breakers[name].is_open():
            continue
        try:
            answer = call_with_retry(call, prompt, base_delay=0.01)
            breakers[name].record(ok=True)
            return answer
        except RetryableError:
            breakers[name].record(ok=False)
    return "The AI summary is unavailable right now. The report numbers are still shown below."


def primary(prompt):
    raise RetryableError("503 from primary")


def backup(prompt):
    return f"[backup model] summary of: {prompt}"


breakers = {"primary": CircuitBreaker(max_failures=2), "backup": CircuitBreaker()}
providers = [("primary", primary), ("backup", backup)]
for _ in range(3):
    print(ask("weekly stock report", providers, breakers))   # served by the backup model
print("primary breaker open:", breakers["primary"].is_open())   # True – primary is skipped now
```

Same patterns as any third-party API: [04_REST_API_Integration_QA.md](04_REST_API_Integration_QA.md). In production you can use a library like `tenacity` for retries.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, an LLM API is just another external dependency, so I handle it like a vendor API that can be slow or down.

Every call has a timeout. On timeouts, 429s and 5xx errors I retry with exponential backoff and jitter, and I respect the Retry-After header. On a 400 or an authentication error I don't retry, because retrying won't fix it, and I raise an alert instead.

If the main model keeps failing, I fall back to a second model or provider, and a circuit breaker stops calling the failing one for a cool-down period. If everything fails, the user gets a clear message, and the core feature, like the numbers on the dashboard, still works without the AI summary. I also monitor error rates and latency per provider.

</details>

---

## Q12. How do you control token usage and cost?

| Lever | How |
| ----- | --- |
| Shorter prompts | Remove repeated instructions and long examples |
| Only relevant context | Send only the tables/columns needed (schema retrieval), top-k chunks, aggregated data – **never raw millions of rows** |
| Caching | Cache answers for repeated questions (key = hash of prompt + model); use the provider's prompt caching for the fixed system prompt |
| Right model per step | Small, cheap model for classification / routing; large model only for hard reasoning |
| `max_tokens` | Cap the output length; ask for short JSON |
| Batching | Classify 50 product names in one call instead of 50 calls; batch APIs for offline jobs |
| Limits | Max agent steps, per-user / per-day token budgets |
| Monitoring | Log tokens and cost per request, feature and user; alert when daily cost jumps |

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, LLM cost is driven by tokens, so I control what goes in and what comes out.

On the input side, I keep prompts short and send only the relevant context. For example, for SQL generation I send only the tables and columns related to the question, not the whole schema, and I never send raw data when an aggregate is enough.

I cache answers to repeated questions, use a small, cheap model for simple steps like classification or routing, and keep the large model for the hard steps. I set max tokens on the output, batch many small items into one call, and limit the number of agent steps.

Finally, I log tokens and cost for every request, so I can see the cost per feature and alert when it suddenly increases.

</details>

---

# 5. AI for Data Quality, Reporting & Forecasting

## Q13. How can AI improve data quality?

| Use | Example in supply chain | Guardrail |
| --- | ----------------------- | --------- |
| **Standardise messy text** | "BLU T-SHRT L", "T Shirt Blue Large" → `Blue T-Shirt, L` | Output must match an allowed list / schema |
| **Classify** | Map vendor product names to our category or SKU | Confidence score; low confidence → human queue |
| **Suggest mappings** | New vendor file columns → our standard columns (`qty_avl` → `available_qty`) | A person approves the mapping once; then it's saved as config |
| **Detect anomalies** | Sudden 10× stock jump, negative quantities, odd lead times | Rules + statistics (z-score, IQR) first; LLM explains, doesn't decide |
| **Extract fields** | Read PO PDFs / emails into structured rows | Pydantic validation; totals cross-checked |

**Pattern:** rules first (cheap, exact) → LLM only for the messy leftovers → validate output → low confidence goes to **human review** → approved results saved as mappings, so the LLM isn't asked twice.

Anomaly detection basics: [Detect anomalies in business data](../AI_Implementation_Analytics_Interview_QA.md#scenario-6-detect-anomalies-in-business-data). Validation in pipelines: [03_ETL_Data_Pipelines_QA.md](03_ETL_Data_Pipelines_QA.md).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, AI helps most with the messy part of data quality that rules can't handle well, like free-text product names from different vendors.

For example, one vendor sends "BLU T-SHRT L" and another sends "T Shirt Blue Large". An LLM can standardise these and map them to our SKU or category, and it can suggest column mappings when a new vendor sends a file with different column names.

But I always put rules first, because they are cheap and exact, and I use the LLM only for the leftovers. The output is validated against an allowed list, low-confidence results go to a human review queue, and approved mappings are saved, so the same name is never sent to the model twice. For anomalies, statistics and rules detect them, and the LLM only helps explain them.

</details>

---

## Q14. How can AI automate reporting?

**Numbers are computed by SQL; the LLM only writes the text.**

```text
Warehouse ─► scheduled SQL (KPIs: sales, stock-outs, days of cover, excess value)
          ─► metrics JSON ─► LLM writes a short narrative ─► check numbers ─► email / dashboard
```

A simple, useful check: every number in the LLM text must exist in the computed metrics.

```python
import json
import re

# 1. Numbers come from SQL (here: already computed)
metrics = {"week": "2026-W50", "total_units_sold": 12450, "wow_change_pct": -8.2,
           "stockout_skus": 14, "excess_value_inr": 1830000}

# 2. The LLM only writes the words around them
prompt = (
    "Write a 3-sentence weekly inventory summary for managers. "
    "Use ONLY these numbers, do not calculate new ones:\n" + json.dumps(metrics)
)


def numbers_in(text: str) -> set[float]:
    return {float(n.replace(",", "")) for n in re.findall(r"-?\d[\d,]*\.?\d*", text)}


def check_numbers(summary: str, metrics: dict) -> set[float]:
    """Return numbers in the summary that are NOT in our metrics (possible hallucinations)."""
    allowed = numbers_in(json.dumps(metrics)) | {abs(v) for v in numbers_in(json.dumps(metrics))}
    return numbers_in(summary) - allowed


good = "In week 2026-W50 we sold 12,450 units, down 8.2% on last week. 14 SKUs were out of stock."
bad = "We sold 12,450 units, down 9.5% on last week."
print(check_numbers(good, metrics))   # set() -> safe to send
print(check_numbers(bad, metrics))    # {9.5} -> block or send for review
```

Full pipeline answer: [Automate manual report generation](../AI_Implementation_Analytics_Interview_QA.md#scenario-1-automate-manual-report-generation-using-ai).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the safe way to automate reporting with AI is to split the work: SQL computes every number, and the LLM only writes the narrative around them.

A scheduled job runs the KPI queries, such as units sold, stock-outs, days of cover and excess inventory value, and produces a small metrics JSON. The LLM gets only that JSON with the instruction to use only those numbers and not calculate new ones. It writes a short summary that a manager can read in a minute.

Before sending, I check that every number in the text exists in the metrics. If it doesn't, the report is blocked or sent for review. The dashboard numbers still come straight from the database, so the AI part can fail without breaking the report.

</details>

---

## Q15. How can AI predict inventory demand?

Be precise: **demand prediction is ML / statistical forecasting, not an LLM.** An LLM predicts the next word; it is not built to forecast numbers.

| Need | Right tool |
| ---- | ---------- |
| Forecast weekly demand per SKU / warehouse | Moving average, exponential smoothing, ARIMA/SARIMA, Prophet, or ML regression (XGBoost / LightGBM with lag, seasonality, promotion and holiday features) |
| Measure accuracy | Back-test on recent weeks the model hasn't seen; MAE, MAPE, bias |
| Turn forecast into action | Safety stock and reorder point from the forecast and its error |
| Where an LLM helps | Explaining the forecast, answering questions about it, summarising exceptions |

Supply chain side (safety stock, reorder point, forecasting): [10_Supply_Chain_Domain_QA.md](10_Supply_Chain_Domain_QA.md). ML side: [Sales forecasting](../AI_Implementation_Analytics_Interview_QA.md#scenario-4-sales-forecasting).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, predicting inventory demand is a forecasting problem, so I would use statistical or machine learning models, not an LLM. An LLM generates text; it is not designed to forecast numbers accurately.

I would start with historical sales per SKU and warehouse, aggregated by week, and handle missing weeks, stock-out periods and outliers. Then I would try simple baselines like a moving average or exponential smoothing, and move to models like SARIMA, Prophet or gradient boosting with lag, seasonality, promotion and holiday features if they beat the baseline.

I would back-test on recent weeks the model hasn't seen and track MAPE and bias. The forecast then feeds safety stock and reorder point. An LLM can help on top, by explaining the forecast or answering planners' questions about it.

</details>

---

# 6. Practical Scenarios

## Q16. Build an AI assistant that analyses inventory reports

```text
 Inventory data (ERP / WMS) ─► ETL ─► Warehouse tables (fact_inventory_snapshot, fact_sales, dims)
                                              │
                                 Tested metric functions / views
                        (days_of_cover, stockouts, excess, slow movers)
                                              │
 User question ─► FastAPI ─► LLM (LangGraph) ─► picks tool ─► runs metric ─► LLM explains
                    │                                                         │
                  auth, logging                                  answer + numbers + source
```

**Steps:**

1. **Scope:** which questions? (stock-outs, excess, slow movers, days of cover by warehouse/SKU)
2. **Data:** clean, validated inventory and sales tables – the assistant is only as good as these.
3. **Metric layer:** one tested function or SQL view per metric, with an agreed definition.
4. **LLM layer:** understands the question, picks the right metric tool and filters, explains the result.
5. **For uploaded reports** (Excel/PDF): parse with Pandas, compute metrics in code, send only the summary to the LLM.
6. **Answer:** numbers from the database, the definition used, and the data date.
7. **Guardrails:** read-only, permissions per user/warehouse, max steps, logging, cost limits.
8. **Evaluation:** 30–50 real analyst questions with known answers, re-run on every change.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the key to an inventory assistant is that the numbers come from tested code and the LLM only understands the question and explains the answer.

First, I would agree with the analysts which questions matter, like stock-outs, excess stock, slow movers and days of cover. Then I would make sure the inventory and sales data is clean and validated, and build one tested function or SQL view per metric, with a definition the business has signed off.

The LLM, orchestrated with LangGraph behind a FastAPI endpoint, understands the question, picks the right metric function with the right filters, and explains the result, showing the numbers, the definition and the data date.

Everything is read-only and logged, users see only their warehouses, and I keep a set of real questions with known answers to test every change.

</details>

---

## Q17. An analyst asks "Which warehouse has excess inventory?" – build an AI-powered app to answer

**Two options:**

| Option | How | When |
| ------ | --- | ---- |
| **A. Tool calling over tested metric functions** | LLM picks `get_excess_inventory(target_days=60)`; my code runs the SQL | **Default** for known, frequent questions – safest and most accurate |
| **B. NL-to-SQL** | LLM writes SQL from schema + definitions; validated, then run read-only | For ad-hoc questions the functions don't cover |

**First, define "excess"** – a semantic layer of business definitions:

| Term | Definition (agree with the business) |
| ---- | ------------------------------------ |
| Average daily sales | Units sold in the last 30 days ÷ 30 |
| Days of cover | On-hand units ÷ average daily sales |
| Excess inventory | Days of cover above the target (e.g. 60 days) – or stock above max level |

```python
import duckdb

con = duckdb.connect()   # demo data; real code connects to the warehouse with a read-only user
con.execute("""
    CREATE TABLE inventory_snapshot AS SELECT * FROM (VALUES
        ('Pune',   'SKU-101', 9000), ('Pune',   'SKU-102', 500),
        ('Delhi',  'SKU-101', 1200), ('Delhi',  'SKU-102', 300),
        ('Chennai','SKU-101', 100),  ('Chennai','SKU-102', 50)
    ) AS t(warehouse, sku, on_hand_units)
""")
con.execute("""
    CREATE TABLE fact_sales AS
    SELECT w.warehouse, s.sku, DATE '2026-12-15' - CAST(d AS INTEGER) AS sale_date, w.daily AS units
    FROM (VALUES ('Pune', 50), ('Delhi', 40), ('Chennai', 30)) AS w(warehouse, daily)
    CROSS JOIN (VALUES ('SKU-101'), ('SKU-102')) AS s(sku)
    CROSS JOIN range(30) AS r(d)
""")

# Metric definitions live in ONE tested place (the "semantic layer")
DAYS_OF_COVER_SQL = """
    WITH demand AS (
        SELECT warehouse, SUM(units) / 30.0 AS avg_daily_sales
        FROM fact_sales
        WHERE sale_date > DATE '2026-12-15' - INTERVAL 30 DAY
        GROUP BY warehouse
    ), stock AS (
        SELECT warehouse, SUM(on_hand_units) AS on_hand
        FROM inventory_snapshot GROUP BY warehouse
    )
    SELECT s.warehouse, s.on_hand, d.avg_daily_sales,
           ROUND(s.on_hand / NULLIF(d.avg_daily_sales, 0), 1) AS days_of_cover
    FROM stock s JOIN demand d USING (warehouse)
"""


def get_days_of_cover() -> list[tuple]:
    return con.execute(DAYS_OF_COVER_SQL + " ORDER BY days_of_cover DESC").fetchall()


def get_excess_inventory(target_days: int = 60) -> list[tuple]:
    """Excess = more stock than target_days of demand (target agreed with the business)."""
    sql = f"SELECT * FROM ({DAYS_OF_COVER_SQL}) WHERE days_of_cover > ? ORDER BY days_of_cover DESC"
    return con.execute(sql, [target_days]).fetchall()


print(get_days_of_cover())
# [('Pune', 9500, 100.0, 95.0), ('Delhi', 1500, 80.0, 18.8), ('Chennai', 150, 60.0, 2.5)]
print(get_excess_inventory(target_days=60))
# [('Pune', 9500, 100.0, 95.0)]
```

These functions become the agent's tools (same pattern as [Q9](#q9-how-do-you-connect-an-agent-to-external-apis)). The LLM's answer: *"Pune has excess inventory: 9,500 units on hand = 95 days of cover against a 60-day target (sales of the last 30 days, snapshot of 15 Dec)."* The `target_days` value is passed as a **query parameter**, never pasted into SQL by the model.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the first step is not the AI part but the definition. "Excess inventory" must mean one agreed thing, for example days of cover above a 60-day target, where days of cover is on-hand stock divided by average daily sales over the last 30 days.

I would put these definitions in a semantic layer, meaning tested functions or SQL views like get days of cover and get excess inventory. The LLM then uses tool calling: it understands the question, picks get excess inventory with the right parameters, and my code runs the SQL on the warehouse with a read-only user.

The answer shows the numbers from the database, the definition used and the data date, for example Pune with 95 days of cover against a 60-day target. For questions the functions don't cover, I would fall back to validated NL-to-SQL.

</details>

---

## Q18. How do you use an LLM to generate SQL?

**What goes in the prompt:**

| Part | Example |
| ---- | ------- |
| Role + rules | "Write one read-only DuckDB/PostgreSQL SELECT. Use only these tables. If unsure, ask a clarifying question." |
| **Relevant schema only** | Table and column names, types, short descriptions, join keys |
| **Business definitions** | "Days of cover = on_hand ÷ avg daily sales (last 30 days)"; "active SKU = sold in last 90 days" |
| Few-shot examples | 3–5 question → correct SQL pairs from real analyst questions |
| Output format | SQL only, or JSON `{"sql": ..., "explanation": ...}` |
| Dialect | ClickHouse, BigQuery and Redshift SQL differ – say which one |

**Then:** validate ([Q19](#q19-how-do-you-validate-ai-generated-sql-before-executing-it)) → run read-only → if it fails, send the error back to the LLM to fix (max 2–3 tries) → explain the result.

**Accuracy:** measure on a test set by comparing the **result** of the query, not the SQL text. How I did this: [NL-to-SQL agent](../IIDE_Lead_Interview_Prep.md#q4-how-does-your-natural-language-to-sql-agent-work) · [95% accuracy question](../IIDE_Lead_Interview_Prep.md#q5--your-resume-says-95-accuracy--how-was-that-measured).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the quality of generated SQL depends mostly on the context in the prompt.

I give the model clear rules, like one read-only SELECT using only the listed tables, and I tell it the SQL dialect. I include only the schema relevant to the question, with column descriptions and join keys, plus the business definitions, because the model can't know that "days of cover" or "active SKU" has a specific meaning for us. I also add a few real examples of questions with correct SQL.

The generated SQL is validated before running, executed with a read-only user, and if it fails the error goes back to the model to fix, with a retry limit. In Samuel, I built this with LangGraph and Groq, and we measured accuracy by comparing query results against known answers.

</details>

---

## Q19. How do you validate AI-generated SQL before executing it?

**Layers of defence (never rely on one):**

| Layer | Check |
| ----- | ----- |
| 1. Parse | Ideally a real SQL parser (e.g. `sqlglot`) that gives you the statement type, tables and columns |
| 2. SELECT-only | One statement; must start with `SELECT`/`WITH`; block `INSERT/UPDATE/DELETE/DROP/ALTER/COPY/ATTACH…` |
| 3. Allow-list | Only approved tables/views; columns limited through views |
| 4. LIMIT | Wrap the query and cap rows |
| 5. EXPLAIN | Database parses and plans it without running – catches syntax errors, unknown columns; check estimated cost |
| 6. Read-only user | DB user with SELECT only on approved views – **the real safety net** |
| 7. Timeout | Statement timeout so a huge join can't overload the warehouse |
| 8. Row-level security | User sees only their warehouses/regions (RLS or forced filters) |
| 9. Log | Question, SQL, user, rows, duration |

Simple validator (regex and keyword checks + DuckDB `EXPLAIN`):

```python
import re
import threading

import duckdb

ALLOWED_TABLES = {"inventory_snapshot", "fact_sales"}
FORBIDDEN = re.compile(
    r"\b(INSERT|UPDATE|DELETE|MERGE|DROP|ALTER|CREATE|TRUNCATE|GRANT|REVOKE|COPY|"
    r"ATTACH|DETACH|PRAGMA|INSTALL|LOAD|EXPORT|IMPORT|CALL|SET|RESET|VACUUM)\b",
    re.IGNORECASE,
)
MAX_ROWS = 1000


class UnsafeSQL(ValueError):
    pass


def validate_sql(sql: str, con) -> str:
    # 1. Remove comments so nothing can hide inside them
    clean = re.sub(r"--[^\n]*|/\*.*?\*/", " ", sql, flags=re.DOTALL).strip().rstrip(";").strip()

    # 2. One statement only, and it must be a read
    if ";" in clean:
        raise UnsafeSQL("Only one statement is allowed")
    if not re.match(r"^(SELECT|WITH)\b", clean, re.IGNORECASE):
        raise UnsafeSQL("Only SELECT queries are allowed")
    if m := FORBIDDEN.search(clean):
        raise UnsafeSQL(f"Forbidden keyword: {m.group(1).upper()}")

    # 3. Tables after FROM / JOIN must be allow-listed (CTE names are fine)
    if re.search(r"\bFROM\s+[\w.]+(?:\s+(?:AS\s+)?\w+)?\s*,", clean, re.IGNORECASE):
        raise UnsafeSQL("Use explicit JOINs, not comma-separated tables")
    cte_names = {n.lower() for n in re.findall(r"\b([A-Za-z_]\w*)\s+AS\s*\(", clean, re.IGNORECASE)}
    for name, is_function in re.findall(r"\b(?:FROM|JOIN)\s+([A-Za-z_][\w.]*)\s*(\()?", clean, re.IGNORECASE):
        if is_function:
            raise UnsafeSQL(f"Table functions are not allowed: {name}")   # e.g. read_csv('...')
        if name.lower() not in ALLOWED_TABLES | cte_names:
            raise UnsafeSQL(f"Table not allowed: {name}")

    # 4. Always cap the rows
    limited = f"SELECT * FROM ({clean}) AS q LIMIT {MAX_ROWS}"

    # 5. EXPLAIN = the database parses and plans it without running it
    #    (catches syntax errors and unknown tables/columns)
    try:
        con.execute("EXPLAIN " + limited)
    except duckdb.Error as exc:
        raise UnsafeSQL(f"Database rejected the query: {str(exc).splitlines()[0]}")
    return limited


def run_safely(sql: str, con, timeout_s: int = 10):
    safe_sql = validate_sql(sql, con)
    timer = threading.Timer(timeout_s, con.interrupt)      # stop long-running queries
    timer.start()
    try:
        return con.execute(safe_sql).fetchall()
    finally:
        timer.cancel()


if __name__ == "__main__":
    con = duckdb.connect()
    con.execute("CREATE TABLE inventory_snapshot AS SELECT 'Pune' AS warehouse, 'SKU-101' AS sku, 9000 AS on_hand_units")
    con.execute("CREATE TABLE fact_sales AS SELECT 'Pune' AS warehouse, 'SKU-101' AS sku, DATE '2026-12-15' AS sale_date, 100 AS units")
    con.execute("CREATE TABLE customers AS SELECT 'x' AS email")
    con.execute("SET enable_external_access = false")      # DB-level: no reading local files
    con.execute("SET lock_configuration = true")           # and the AI can't switch it back

    tests = [
        "SELECT warehouse, SUM(on_hand_units) FROM inventory_snapshot GROUP BY warehouse",
        "WITH s AS (SELECT * FROM fact_sales) SELECT warehouse, SUM(units) FROM s GROUP BY 1;",
        "DELETE FROM fact_sales",
        "SELECT 1; DROP TABLE fact_sales",
        "SELECT * FROM customers",
        "SELECT * FROM read_csv('C:/secrets.csv')",
        "SELECT * FROM inventory_snapshot -- harmless comment",
        "SELECT warehous FROM inventory_snapshot",
        "SELEC * FROM fact_sales",
    ]
    for sql in tests:
        try:
            print("OK     ", run_safely(sql, con))
        except UnsafeSQL as exc:
            print("BLOCKED", exc)
```

Output:

```text
OK      [('Pune', 9000)]
OK      [('Pune', 100)]
BLOCKED Only SELECT queries are allowed
BLOCKED Only one statement is allowed
BLOCKED Table not allowed: customers
BLOCKED Table functions are not allowed: read_csv
OK      [('Pune', 'SKU-101', 9000)]
BLOCKED Database rejected the query: Binder Error: Referenced column "warehous" not found in FROM clause!
BLOCKED Only SELECT queries are allowed
```

**Be honest about its limits:** regex can't fully understand SQL. It can reject safe queries (a keyword inside a string like `'drop ship'`) and could miss unusual syntax – DuckDB, for example, can read a file with `FROM 'file.csv'`; here that is stopped by `enable_external_access = false`, not by the regex. A real parser like **`sqlglot`** is better: it gives the exact statement type, every table and column, and can add the `LIMIT` for you. That's why the database-level controls (read-only user, approved views, timeout, row-level security) are the real protection; the validator is an early, clear rejection with a useful error message for the LLM to fix.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, AI-generated SQL must be treated like untrusted user input, so I use several layers and never rely on one.

First, I check the query itself: one statement only, it must be a SELECT, no write or admin keywords, and only allow-listed tables. A proper SQL parser like sqlglot is the best way to do this, because regex can't fully understand SQL. Then I add a row limit and run EXPLAIN, so the database checks syntax and column names without running the query.

The real safety net is at the database level. The query runs as a read-only user that can see only approved views, with a statement timeout and row-level security, so a user sees only their own warehouses. Every question and query is logged. If validation fails, the error goes back to the LLM to fix, with a retry limit.

</details>

---

## Q20. Build an agent that retrieves data from multiple APIs and generates a business report

```text
 Request: "Weekly supplier performance report"
        │
        ▼
 Plan (LLM or a fixed LangGraph flow): which data is needed?
        │
        ▼
 Tools – one per API, each with schema, auth, timeout, retry, rate limit
   get_purchase_orders()   get_shipments()   get_inventory()   get_vendor_scores()
        │  (parallel where independent; failures recorded, not hidden)
        ▼
 Validate each response (Pydantic, counts, dates) ─► store raw + clean in staging
        │
        ▼
 Aggregate IN CODE (Pandas / SQL): on-time %, fill rate, lead-time vs promised, late POs
        │
        ▼
 LLM writes the narrative from the metrics JSON + data-source list
        │
        ▼
 Checks (numbers match, sources cited) ─► human review ─► publish (email / dashboard)
```

| Concern | How |
| ------- | --- |
| Reliability | Per-API timeouts, retries with backoff, partial-failure handling ("vendor-scores API was down – section skipped") |
| Correctness | Metrics computed in Pandas/SQL, not by the LLM; number check on the text |
| Citations | Each section lists its source API and the time the data was fetched |
| Predictability | For a regular report, a **fixed LangGraph workflow** is better than a free agent – same steps every week |
| Safety | Read-only tools; publishing needs human approval (LangGraph interrupt) |
| Audit | Log every tool call, input, output size and duration |
| Cost | Send aggregates to the LLM, not raw API data |

API patterns: [04_REST_API_Integration_QA.md](04_REST_API_Integration_QA.md). Background jobs to run it: [05_FastAPI_Backend_QA.md](05_FastAPI_Backend_QA.md).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the agent should collect and explain the data, while normal code does the calculations.

I would wrap each API as a tool, for example purchase orders, shipments, inventory and vendor scores, each with its own authentication, timeout, retries and rate limiting. For a regular report, I would prefer a fixed LangGraph workflow over a fully free agent, so the same steps run every week.

Each API response is validated and stored in staging. Then Pandas or SQL computes the metrics, like on-time delivery, fill rate and lead time against the promise. The LLM gets only those metrics and writes the narrative, citing which API each section came from and when it was fetched.

If one API fails, the report says so instead of hiding it. Numbers in the text are checked, and a person approves before it is published.

</details>

---

# 7. Quick Revision – Cheat Sheet

| Topic | One line |
| ----- | -------- |
| LLM | Predicts text; great with language, not a calculator or a database |
| Prompt | Role + task + data + output format + constraints |
| LLM integration | Client once, system prompt, JSON + Pydantic, timeout, retry on 429/5xx, log tokens and cost |
| LangChain | Building blocks: models, prompts, parsers, retrievers, tools; `prompt \| llm \| parser` |
| LangGraph | Graph of nodes + shared state + conditional edges + loops + checkpoints + human approval |
| Agent | LLM decides the next tool in a loop, inside limits |
| Agent vs normal app | Model decides vs developer decides; keep exact logic in tested code |
| RAG | Retrieve your documents → answer only from them, with sources |
| Tool calling | Model *asks* for a tool; my code validates and runs it; result goes back |
| Hallucinations | Ground, don't let it calculate, validate, cite, evaluate, human review |
| API failures | Timeout, backoff, fallback model, circuit breaker, graceful message |
| Cost | Less context, caching, small models for easy steps, `max_tokens`, batching, monitor |
| Data quality | Rules first, LLM for messy text, validate, human review, save mappings |
| Reporting | SQL computes, LLM writes, numbers checked |
| Demand prediction | ML / statistical forecasting – not an LLM |
| "Which warehouse has excess?" | Agreed definition → tested metric function → tool calling → numbers from DB |
| SQL validation | SELECT-only, allow-list, LIMIT, EXPLAIN, read-only user, timeout, RLS; parser > regex |
| Multi-API report agent | Tools per API → validate → aggregate in code → LLM narrative → review |
