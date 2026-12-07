# AI Implementation & Advanced Analytics – Interview Q&A

Simple, interview-ready answers connecting **Data Engineering + Python + GenAI**: LLMs, RAG, agents, ML for business problems, and running AI in production.

> Related topics in the other files: [Data Drift](Data_Management_Interview_QA.md#7-what-is-data-drift), [Data Validation](Data_Management_Interview_QA.md#10-what-is-data-validation), [API retries with backoff](Data_Engineering_ETL_Pipelines_Interview_QA.md#scenario-5-how-do-you-handle-api-rate-limits).
> Sections marked **➕ Added** are answers that were missing from the original notes.

## Table of Contents

1. [AI & GenAI Basics](#1-ai--genai-basics)
2. [Business Scenario Questions](#2-business-scenario-questions)
3. [Machine Learning Concepts](#3-machine-learning-concepts)
4. [Tools – What Each One Does](#4-tools--what-each-one-does)
5. [Production AI – Short Answers](#5-production-ai--short-answers)
6. [Choosing AI vs ML vs Rules](#6-choosing-ai-vs-ml-vs-rules)
7. [Production AI Concepts – 20 Questions Answered](#7-production-ai-concepts--20-questions-answered)
8. [Explaining Your Projects](#8-explaining-your-projects)
9. [Mock Test (Self-Check)](#9-mock-test-self-check)

---

# 1. AI & GenAI Basics

## Q1. What is Artificial Intelligence?

**Answer:** AI lets machines do tasks that normally need human intelligence – understanding language, recognising patterns, making decisions and solving problems.

**Examples:** customer-support chatbots, fraud detection in banking, recommendation systems, automated document processing.

---

## Q2. What is Generative AI?

**Answer:** GenAI is AI that **creates new content** – text, images, code, summaries – based on the input and context it's given.

**Example:** An LLM reads a financial report and writes a summary of the key business insights.

---

## Q3. AI vs ML vs GenAI

| Technology | Meaning                                    | Example                       |
| ---------- | ------------------------------------------ | ----------------------------- |
| AI         | The broad field of "intelligent" machines  | Virtual assistant             |
| ML         | A part of AI that learns patterns from historical data | Predicting customer churn |
| GenAI      | A part of ML that generates new content    | Writing reports with an LLM   |

> **Simple line:** "AI is the umbrella, ML learns from data to predict, GenAI learns from data to create."

---

## Q4. What is an LLM?

**Answer:** An LLM (**Large Language Model**) is a model trained on huge amounts of text to understand and generate human-like language.

**It can:** summarise text, answer questions, analyse documents, generate code, extract information (e.g. pull invoice number and amount from a PDF).

**Examples:** GPT, Gemini, Claude.

---

## Q5. How do you integrate an LLM into an existing application?

**Answer:** Through the provider's **API**:

1. Understand the business requirement.
2. Choose the LLM provider and model.
3. Write the API integration in Python.
4. Build the prompt with the required input data.
5. Send the request.
6. **Validate** the response (format, required fields, sensible values).
7. Return the result to the application.

```python
from openai import OpenAI

client = OpenAI()   # reads the API key from the OPENAI_API_KEY environment variable

response = client.chat.completions.create(
    model="gpt-4.1-mini",
    messages=[
        {"role": "system", "content": "You are a business analyst. Be concise."},
        {"role": "user", "content": "Summarise this sales report: ..."},
    ],
)

print(response.choices[0].message.content)
```

**In production I'd add:** API key in Secrets Manager (not in code), a timeout, retry with backoff, logging of tokens and latency, and validation of the output.

---

## Q6. What is Prompt Engineering?

**Answer:** Writing **clear instructions with the right context** so the LLM gives accurate, useful answers.

| Weak prompt       | Strong prompt                                                                                                      |
| ----------------- | ------------------------------------------------------------------------------------------------------------------ |
| "Analyse sales."  | "Analyse the monthly sales data below. Identify the top five regions, calculate month-over-month growth, and give three business insights as bullet points." |

**Good prompts have:** a role, a clear task, the data / context, the output format, and constraints ("answer only from the context; say 'I don't know' if it's not there").

---

## Q7. What is RAG (Retrieval-Augmented Generation)?

**Answer:** RAG **retrieves relevant information from your own documents and gives it to the LLM as context**, so the answer is based on your data, not just what the model learned in training.

**How it works:**

```
 INDEXING (once / on update)
 Documents (PDF, DB, web) → split into chunks → embedding model → vectors → vector database

 QUESTION TIME
 User question → embedding → search vector DB for similar chunks → top chunks + question → LLM → answer (with sources)
```

1. Collect documents (PDFs, databases, websites).
2. Split them into small **chunks**.
3. Create an **embedding** for each chunk.
4. Store embeddings in a **vector database**.
5. Convert the user's question into an embedding.
6. Retrieve the most similar chunks.
7. Pass those chunks + the question to the LLM.
8. The LLM answers using only that context.

**Example:** 1,000 HR policy PDFs. An employee asks *"What is the leave policy?"* → RAG finds the leave-policy chunks → the LLM answers with a reference to the document.

---

## Q8. RAG vs Fine-tuning

| RAG                                              | Fine-tuning                                         |
| ------------------------------------------------ | --------------------------------------------------- |
| Retrieves external information at question time  | Trains the model further on example data            |
| Update knowledge by updating documents           | New knowledge needs another training run            |
| Best for company documents and policies          | Best for changing style, format or task behaviour   |
| Model weights unchanged                          | Model weights changed                               |
| Can show sources                                 | Can't show where an answer came from                |

**Interview answer:** "For questions on frequently changing company documents I choose **RAG** – it's cheaper, easy to update, and answers can cite sources. I'd consider fine-tuning only to change how the model behaves, not what it knows."

---

## Q9. What is an AI Agent?

**Answer:** An AI agent uses an LLM to **understand a task, decide which actions to take, and use tools** (APIs, databases, files, other agents) to complete it – in a loop until the task is done.

**Example – customer support agent:**

1. Understands the customer's question.
2. Calls the CRM API for customer details.
3. Checks the order status.
4. Writes a response.
5. Escalates to a human if needed.

---

## Q10. LLM Chatbot vs AI Agent

| LLM chatbot                          | AI agent                                          |
| ------------------------------------ | ------------------------------------------------- |
| Answers questions                    | Performs tasks and takes actions                  |
| Follows a conversation               | Decides which tools to use and in what order      |
| Little or no external interaction    | Calls APIs, databases and tools                   |
| Example: FAQ chatbot                 | Example: checks the order and starts an approved refund |

---

# 2. Business Scenario Questions

## Scenario 1: Automate manual report generation using AI

**Answer:** A company builds daily sales reports by hand from Excel downloads. I would:

```
CRM / ERP / Sales DB / Excel → Python / PySpark ETL (extract, clean, validate) → Warehouse (PostgreSQL / Redshift)
      → SQL calculates the metrics → LLM writes summaries, explains trends, flags anomalies
      → Power BI dashboard + automated email report
```

> **Key point:** "SQL / Python calculates the numbers; the LLM only **explains** them. I never let an LLM calculate critical financial figures without validation."

---

## Scenario 2: AI-powered customer support

**Answer:** A **RAG chatbot** on the company knowledge base:

1. Collect FAQs, policies and support documents.
2. Create embeddings and store them in a vector database.
3. Retrieve relevant chunks for each question.
4. Send chunks + question to the LLM.
5. Answer with references to the source documents.
6. If confidence is low or the topic is sensitive (complaints, refunds, legal) → **escalate to a human**.

**Tech:** Python, FastAPI, LangChain, embeddings, vector DB, LLM API.

---

## Scenario 3: Predict whether a lead will convert

**Answer:** A **supervised classification model** trained on historical leads labelled *converted / not converted*.

**Features:** lead source, website visits, previous interactions, location, product interest, follow-up count, past conversion history.

**Steps:** collect data → clean missing / duplicates → feature engineering → train/test split → train model → evaluate (precision, recall, ROC-AUC) → deploy with FastAPI → score new leads.

| Lead   | Conversion probability | Priority |
| ------ | ---------------------- | -------- |
| Lead A | 90%                    | High     |
| Lead B | 65%                    | Medium   |
| Lead C | 20%                    | Low      |

**Algorithms:** Logistic Regression (simple, explainable), Random Forest, XGBoost (usually most accurate).

**Business value:** sales team calls high-priority leads first.

---

## Scenario 4: Sales forecasting

**Answer:**

1. Collect historical sales.
2. Aggregate by day / week / month.
3. Find **trend** and **seasonality** (e.g. festive-season spikes).
4. Handle missing dates and outliers.
5. Train a forecasting model.
6. Test on recent months the model hasn't seen (compare forecast vs actual).
7. Show the forecast in Power BI.

**Methods (simple → advanced):** Moving Average → Exponential Smoothing → ARIMA / SARIMA → Prophet → ML regression (XGBoost with date features).

---

## Scenario 5: Customer segmentation

**Answer:** Use **RFM analysis**, then **K-Means clustering**:

- **Recency** – how recently did they buy?
- **Frequency** – how often do they buy?
- **Monetary** – how much do they spend?

**Typical segments:** high-value, regular, new, at-risk customers. Marketing then targets each segment differently (e.g. win-back offers for at-risk customers).

---

## Scenario 6: Detect anomalies in business data

**Answer:** Daily transactions are normally 5,000–7,000 but suddenly jump to 50,000.

1. Learn the normal pattern from history.
2. Apply a statistical method or anomaly model.
3. Flag unusual records.
4. Alert the relevant team.
5. Investigate: **real business event** (a sale campaign) or **data problem** (duplicate load)?

**Techniques:**

| Technique          | Simple idea                                                |
| ------------------ | ---------------------------------------------------------- |
| Z-score            | Flag values more than 3 standard deviations from the mean  |
| IQR                | Flag values far outside the middle 50% of the data         |
| Isolation Forest   | ML model that isolates unusual points quickly              |
| Time-series methods| Compare against the expected value for that day / season   |

---

# 3. Machine Learning Concepts

## Types of predictive analytics

| Concept           | What it predicts / does           | Example                   |
| ----------------- | --------------------------------- | ------------------------- |
| Classification    | A category                        | Will the lead convert?    |
| Regression        | A number                          | Next month's revenue      |
| Clustering        | Groups of similar records         | Customer segments         |
| Forecasting       | Future values over time           | Next month's sales        |
| Anomaly detection | Unusual patterns                  | Suspicious transactions   |
| Recommendation    | Relevant items                    | "Customers also bought"   |

## Q1. Supervised learning

The model learns from **labelled** history (the answer is known). Example: leads labelled converted / not converted.

## Q2. Unsupervised learning

The data has **no labels**; the model finds hidden groups or patterns. Example: K-Means customer segments.

## Q3. Overfitting

The model **memorises the training data** (including noise) and performs badly on new data – like a student who memorised answers but can't solve new questions.

**Fix:** cross-validation, regularisation, simpler models / pruning, more and better training data.

## Q4. Precision vs Recall

- **Precision** – of everything predicted positive, how many were really positive? *("When I raise an alert, am I right?")*
- **Recall** – of all real positives, how many did I catch? *("Did I miss any?")*

**➕ Added – example:** 100 real frauds. The model flags 80 transactions, 60 of them truly fraud.
- Precision = 60 / 80 = **75%**
- Recall = 60 / 100 = **60%**
- **F1-score** = balance of both = 2 × (P × R) / (P + R) ≈ **67%**

In fraud detection **recall** matters (don't miss fraud), but low **precision** floods the team with false alerts.

## Q5. How do you evaluate a model?

| Problem        | Metrics                                        |
| -------------- | ---------------------------------------------- |
| Classification | Accuracy, Precision, Recall, F1, ROC-AUC       |
| Regression     | MAE, MSE, RMSE, R²                             |
| Forecasting    | MAE, RMSE, MAPE                                |
| Clustering     | Silhouette score                               |

> **Simple line for RMSE:** "On average, how far off are the predictions – in the same unit as the target (e.g. ₹)."

---

# 4. Tools – What Each One Does

| Tool             | What it's for                                                   |
| ---------------- | --------------------------------------------------------------- |
| LangChain        | Building LLM apps – prompts, retrieval (RAG), tool integrations |
| LangGraph        | Stateful, multi-step and multi-agent workflows (graphs of steps)|
| Google ADK       | Google's Agent Development Kit for building (multi-)agent systems with Gemini |
| Google Gemini    | Google's LLM family – text, multimodal (images, PDFs)           |
| Amazon Bedrock   | AWS managed access to foundation models (Claude, Titan, Llama…) |
| Hugging Face     | Hub for open-source models and datasets                         |
| Scikit-learn     | Classic ML in Python (regression, classification, clustering)   |
| OpenAI API       | Access to GPT models                                            |
| Vector database  | Stores embeddings and finds similar ones fast                   |
| FAISS            | Library for fast similarity search (in-memory)                  |
| Chroma           | Lightweight open-source vector database                         |
| OpenSearch       | Search engine with vector (k-NN) search – used on AWS           |
| MLflow           | Tracks ML experiments, versions and models                      |
| FastAPI          | Exposes models / AI workflows as REST APIs                      |
| Docker           | Packages the app so it runs the same everywhere                 |
| Pandas / PySpark | Data preparation – small / large scale                          |
| Power BI         | Showing predictions and results to the business                 |

---

# 5. Production AI – Short Answers

| Interview question                     | What to explain                                                                      |
| -------------------------------------- | ------------------------------------------------------------------------------------ |
| How do you reduce hallucinations?      | RAG grounding, "answer only from context", citations, output validation, human review |
| How do you reduce LLM API cost?        | Smaller models for simple tasks, caching repeated answers, shorter prompts, token limits |
| How do you handle LLM API failures?    | Timeout, retry with backoff, fallback model, logging                                 |
| How do you secure an AI application?   | Authentication, authorisation, encryption, PII masking before sending to the LLM     |
| How do you evaluate an LLM app?        | Correctness, relevance, groundedness, latency, cost – on a fixed test set            |
| How do you handle large documents?     | Parse → chunk → embed → retrieve only relevant parts                                 |
| How do you monitor an AI app?          | Logs, latency, token usage, error rate, user feedback, quality scores                |
| How do you deploy an ML model?         | Save model → FastAPI endpoint → Docker → cloud (ECS / Lambda / SageMaker)            |
| How do you prevent prompt injection?   | Keep system instructions separate, treat user / document text as data, limit tool permissions, validate outputs |
| When should you NOT use an LLM?        | When SQL, fixed rules or classic ML is more accurate, cheaper and predictable (e.g. tax calculation) |

---

# 6. Choosing AI vs ML vs Rules

**Interviewer: "How do you choose between an LLM, ML and rule-based automation?"**

"I start from the problem, not the tool:

- **Understanding text** – documents, summaries, natural-language questions → **LLM**.
- **Predicting outcomes** from historical data → **machine learning**.
- **Fixed business conditions** (if amount > ₹1 lakh then approval needed) → **rules / SQL**.
- **Reporting and trends** → **analytical models and BI**.

I choose based on accuracy, complexity, cost, maintainability and the business requirement. Many problems are better solved with SQL or Python than with an LLM."

---

# 7. Production AI Concepts – 20 Questions Answered

➕ Added – these were listed in the original notes without answers.

**1. What is an embedding model?**
A model that turns text into a **list of numbers (a vector)** that captures its meaning. Texts with similar meaning get similar vectors – "leave policy" and "holiday rules" end up close together. Example: Amazon Titan Text Embeddings V2.

**2. What is a vector database?**
A database built to **store embeddings and quickly find the most similar ones**. Normal databases match exact values; vector DBs match by meaning. Examples: OpenSearch, Pinecone, Chroma, pgvector.

**3. What is cosine similarity?**
A score of **how similar two vectors are** by the angle between them: 1 = same meaning, 0 = unrelated. RAG uses it to find the chunks closest to the question.

**4. What is semantic search?**
Searching by **meaning instead of exact keywords**. Searching "how many days off do I get?" finds the "annual leave entitlement" section even though no words match.

**5. What is function calling / tool calling?**
The LLM **returns a structured request to call a function** (e.g. `get_order_status(order_id=123)`) instead of plain text. Our code runs the function and gives the result back to the LLM. This is how agents use APIs and databases.

**6. What is an AI workflow?**
A **fixed, predefined sequence of steps** that includes LLM calls – e.g. extract text from PDF → LLM extracts fields → validate → save to DB. The path is decided by the developer, not the LLM.

**7. What is a multi-agent system?**
Several **specialised agents working together**, each with its own role and tools, usually coordinated by a root / supervisor agent. Example: one agent for CRM checks, one for AML, one for alerts.

**8. Agent vs chain?**
A **chain** runs fixed steps in a fixed order (step 1 → 2 → 3). An **agent** lets the LLM **decide** the next step and which tool to use, based on results so far. Chains are predictable; agents are flexible.

**9. What is hallucination?**
When the LLM gives a **confident but wrong or made-up answer** (e.g. invents a policy rule). Reduced with RAG, "say I don't know if not in context", citations, low temperature and validation.

**10. What is temperature?**
A setting that controls **randomness**: low (0–0.3) = consistent, factual answers (good for extraction, Q&A); high (0.7+) = more creative, varied answers (good for brainstorming).

**11. What is tokenisation?**
Splitting text into **tokens** (word pieces) that the model processes. Roughly 1 token ≈ ¾ of an English word. API cost and limits are counted in tokens.

**12. What is a context window?**
The **maximum number of tokens** the model can read and write in one request (prompt + documents + answer). Large documents that don't fit must be chunked and retrieved with RAG.

**13. What is model evaluation?**
Measuring how well a model performs **on data it hasn't seen**. For ML: precision, recall, RMSE etc. For LLM apps: a fixed test set of questions with expected answers, scored for correctness, relevance and groundedness.

**14. What is model drift?**
Model accuracy **drops over time because real-world data changes** (e.g. customer behaviour after a price change). Detected by monitoring accuracy and input data distribution; fixed by retraining. (Related: [Data Drift](Data_Management_Interview_QA.md#7-what-is-data-drift).)

**15. How do you monitor an ML model in production?**
Track **prediction accuracy** (when actual results arrive), **input data drift**, latency, error rate and volume. Alert when they cross thresholds, and retrain on a schedule or when drift is detected.

**16. What is feature engineering?**
Creating **useful input columns** from raw data so the model learns better. Example: from `order_dates` create `days_since_last_purchase` and `orders_last_30_days`.

**17. What is data leakage?**
When the model is trained with **information it won't have at prediction time**, so test scores look great but real performance is poor. Example: using `payment_received_date` to predict whether a lead converts – that column only exists *after* conversion.

**18. What is class imbalance?**
When one class is **much rarer** than the other – e.g. 1% fraud, 99% normal. A model saying "never fraud" is 99% accurate but useless. Fix: use precision / recall / F1 instead of accuracy, resample (oversample / SMOTE), or class weights.

**19. What is MLOps?**
**DevOps for machine learning** – automating training, versioning (data, code, model), testing, deployment, monitoring and retraining. Tools: MLflow, SageMaker, Docker, CI/CD.

**20. Predictive vs prescriptive analytics?**

| Type         | Question it answers         | Example                                     |
| ------------ | --------------------------- | ------------------------------------------- |
| Descriptive  | What happened?              | Last month's sales report                   |
| Diagnostic   | Why did it happen?          | Sales dropped because of a stock-out        |
| Predictive   | What will happen?           | Next month's forecast                       |
| Prescriptive | What should we do?          | Reorder 500 units of product X by Friday    |

---

# 8. Explaining Your Projects

> Say only what you personally built or can confidently explain. The follow-up answers below are general – adjust them to what your project actually did.

## Project 1: Leon – Your Agentic Auditor

**Interviewer: "Explain an AI project you've worked on."**

"I worked on an **Agentic AI branch audit solution called Leon – Your Agentic Auditor**. The goal was to automate branch audit activities using AI agents that analyse data from different business systems.

We used **Google ADK with Gemini** and a **multi-agent architecture**: a **root agent** coordinates specialised **sub-agents** for different audit areas – CRM, RTGS, AML and alerts. The agents pull information from business data sources, analyse it, and help generate audit findings.

My work involved developing the agent workflows and integrating the required data sources and tools. The main objective was to reduce manual audit effort and make audits faster and more consistent."

**➕ Added – Follow-up answers:**

| Follow-up                                   | Answer                                                                                                     |
| ------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| What is a multi-agent architecture?          | Splitting a big task across specialised agents, each with its own instructions and tools, coordinated by a root agent. Each agent stays focused, so results are more accurate and easier to test. |
| What does the root agent do?                 | Understands the audit request, decides which sub-agents are needed, delegates to them, and combines their outputs into the final findings. |
| How do agents communicate?                   | In Google ADK the root agent delegates to sub-agents (or calls them as tools), and agents share data through the **session state** – one agent writes its result, the next reads it. |
| How do you prevent hallucinations?           | Agents answer only from data returned by tools / databases, use structured outputs, low temperature, validation rules on findings, and human review before an audit finding is final. |
| How do you handle API failures?              | Timeouts, retries with backoff, clear error messages back to the agent, logging, and marking that audit area as "incomplete" rather than guessing. |
| How do you evaluate agent responses?         | A test set of past audit cases with known findings – compare agent output for correctness and completeness, plus auditor feedback. |
| Why Google ADK?                              | Built-in support for multi-agent hierarchies, tools and session state, native Gemini integration, built-in evaluation, and easy deployment on Google Cloud. |
| How do you secure sensitive audit data?      | Role-based access, least-privilege tool permissions, encryption, masking PII before sending to the model, and audit logs of every agent action. |

---

## Project 2: IDBI Staff Assistance – RAG

**Interviewer: "Tell me about your RAG project."**

"I worked on an **IDBI Staff Assistance RAG solution** that lets employees ask questions about internal documents in natural language.

Documents were stored in **Amazon S3**, **Amazon Bedrock Titan Text Embeddings V2** created **1024-dimensional embeddings**, and **OpenSearch Serverless** was the vector search layer. When a user asks a question, the system retrieves the most relevant chunks and gives them to the LLM as context to generate the answer.

This lets employees find information without manually searching through many PDFs."

```
S3 (PDFs) → parse + chunk → Titan V2 embeddings (1024-d) → OpenSearch Serverless (vector index)
User question → Titan V2 embedding → OpenSearch k-NN search → top chunks + question → LLM (Bedrock) → answer
```

**➕ Added – Follow-up answers:**

| Follow-up                                  | Answer                                                                                                      |
| ------------------------------------------ | ----------------------------------------------------------------------------------------------------------- |
| What are embeddings?                        | Number vectors that represent the meaning of text – similar meaning, similar vectors. (See Q1 in section 7.) |
| Why a vector database?                      | To search by meaning across thousands of chunks in milliseconds – keyword search misses differently-worded questions. |
| What is cosine similarity?                  | A 0–1 score of how close two vectors point – used to rank chunks against the question. |
| Why Titan V2?                               | Native in Bedrock (data stays inside AWS), supports 256 / 512 / 1024 dimensions, multilingual, low cost. 1024 gives the best retrieval quality. |
| What is chunking?                           | Splitting documents into small pieces (e.g. a few hundred tokens with some overlap) so retrieval returns focused, relevant text that fits in the context window. |
| How do you handle irrelevant retrieval?     | Tune chunk size, set a similarity threshold, add metadata filters (department, document type), use hybrid keyword + vector search, or re-rank results. |
| How do you prevent hallucinations?          | Prompt says "answer only from the provided context, otherwise say you don't know", show source documents, keep temperature low, and test on known Q&A pairs. |

---

# 9. Mock Test (Self-Check)

Answer first, then open the answer.

**1. What is the difference between RAG and fine-tuning?**
a) Both are the same  b) RAG retrieves external knowledge, fine-tuning adapts model weights  c) RAG trains a model from scratch  d) Fine-tuning is only for databases

<details><summary>Answer</summary>

**b) RAG retrieves external knowledge; fine-tuning adapts model weights.**

</details>

**2. Which algorithm can be used for customer segmentation?**
a) Linear Regression  b) K-Means Clustering  c) Logistic Regression  d) ARIMA

<details><summary>Answer</summary>

**b) K-Means Clustering** – unsupervised grouping, often on RFM features.

</details>

**3. Which metric is commonly used for a regression model?**
a) Precision  b) Recall  c) RMSE  d) F1-score

<details><summary>Answer</summary>

**c) RMSE** – the others are classification metrics.

</details>

**4. What is the main purpose of embeddings in RAG?**
a) Encrypt documents  b) Convert text into numerical vectors for similarity search  c) Generate SQL  d) Train a database

<details><summary>Answer</summary>

**b) Convert text into numerical vectors for similarity search.**

</details>

**5. When should you use an LLM instead of rule-based logic?**
a) For every business calculation  b) For deterministic tax calculations  c) For understanding and summarising unstructured text  d) For simple SQL filtering

<details><summary>Answer</summary>

**c) For understanding and summarising unstructured text.** Calculations and filters belong to rules / SQL.

</details>
