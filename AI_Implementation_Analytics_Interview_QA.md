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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, Artificial Intelligence means enabling machines to perform tasks that normally need human intelligence, such as understanding language, recognising patterns, making decisions and solving problems.

In real-world businesses, a lot of work is repetitive and depends on people reading data, spotting patterns and making routine decisions. That is slow, expensive and not always consistent.

AI helps automate this. For example, banks use AI for fraud detection, e-commerce companies use recommendation systems, support teams use chatbots, and operations teams use automated document processing.

As a Data Engineer, my role is to make sure these AI systems get clean, reliable and well-structured data, because the quality of any AI output depends on the quality of the data behind it.

Overall, AI helps organisations work faster, reduce manual effort and make more consistent decisions.

</details>

---

## Q2. What is Generative AI?

**Answer:** GenAI is AI that **creates new content** – text, images, code, summaries – based on the input and context it's given.

**Example:** An LLM reads a financial report and writes a summary of the key business insights.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, Generative AI is a type of AI that creates new content, such as text, images, code or summaries, based on the input and context it is given.

Traditional ML mostly predicts or classifies something, for example whether a customer will churn. Generative AI goes a step further and actually produces new output.

For example, an LLM can read a long financial report and write a short summary of the key business insights, which would otherwise take an analyst hours.

As a Data Engineer, I would focus on feeding the right, trusted data into the model as context, and validating the output before it reaches users.

The benefit is that teams save a lot of time on reading, writing and summarising, and can focus on decisions instead.

</details>

---

## Q3. AI vs ML vs GenAI

| Technology | Meaning                                    | Example                       |
| ---------- | ------------------------------------------ | ----------------------------- |
| AI         | The broad field of "intelligent" machines  | Virtual assistant             |
| ML         | A part of AI that learns patterns from historical data | Predicting customer churn |
| GenAI      | A part of ML that generates new content    | Writing reports with an LLM   |

> **Simple line:** "AI is the umbrella, ML learns from data to predict, GenAI learns from data to create."

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, AI is the umbrella, ML learns from data to predict, and GenAI learns from data to create.

AI is the broad field of making machines behave intelligently, for example a virtual assistant. Machine Learning is a part of AI where the model learns patterns from historical data, like predicting customer churn. Generative AI is a part of ML that generates new content, like writing a report with an LLM.

In practice, I choose based on the problem. If I need to predict a number or a category from historical data, I use ML. If I need to understand or generate text, like summarising documents, I use GenAI.

This way, the business gets the right tool for the right problem instead of using an LLM for everything.

</details>

---

## Q4. What is an LLM?

**Answer:** An LLM (**Large Language Model**) is a model trained on huge amounts of text to understand and generate human-like language.

**It can:** summarise text, answer questions, analyse documents, generate code, extract information (e.g. pull invoice number and amount from a PDF).

**Examples:** GPT, Gemini, Claude.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, an LLM, or Large Language Model, is a model trained on huge amounts of text so it can understand and generate human-like language.

In real-world work, a lot of business information is unstructured, like emails, PDFs, contracts and reports. Traditional code struggles with this kind of data.

An LLM can summarise text, answer questions, analyse documents, generate code and extract information. For example, it can pull the invoice number and amount from a PDF invoice. Popular examples are GPT, Gemini and Claude.

As a Data Engineer, I would use LLMs through their APIs inside pipelines, and always validate the output before saving it.

The benefit is that we can automate work on unstructured data that earlier needed manual reading.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, integrating an LLM into an existing application usually means calling the provider's API from our backend code.

First, I would understand the business requirement and choose the right provider and model. Then I would write the API integration in Python, build the prompt with the required input data, and send the request.

After that, I would validate the response, checking the format, the required fields and whether the values make sense, before returning the result to the application.

In production, I would keep the API key in Secrets Manager instead of in the code, add a timeout and retry with backoff, and log the token usage and latency so I can monitor cost and performance.

This gives the application AI capability while keeping it reliable, secure and easy to monitor.

</details>

---

## Q6. What is Prompt Engineering?

**Answer:** Writing **clear instructions with the right context** so the LLM gives accurate, useful answers.

| Weak prompt       | Strong prompt                                                                                                      |
| ----------------- | ------------------------------------------------------------------------------------------------------------------ |
| "Analyse sales."  | "Analyse the monthly sales data below. Identify the top five regions, calculate month-over-month growth, and give three business insights as bullet points." |

**Good prompts have:** a role, a clear task, the data / context, the output format, and constraints ("answer only from the context; say 'I don't know' if it's not there").

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, prompt engineering means writing clear instructions with the right context so the LLM gives accurate and useful answers.

The problem is that a vague prompt gives a vague answer. For example, if I just say "analyse sales", the model does not know what to focus on or how to present it.

So I make the prompt specific. A good prompt has a role, a clear task, the data or context, the expected output format, and constraints. For example, I would ask it to identify the top five regions, calculate month-over-month growth, and give three business insights as bullet points. I also add rules like "answer only from the context, and say I don't know if it is not there".

The benefit is more accurate, consistent answers and fewer hallucinations.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, RAG, or Retrieval-Augmented Generation, means retrieving relevant information from our own documents and giving it to the LLM as context, so the answer is based on our data and not just on what the model learned in training.

The problem is that an LLM does not know a company's internal policies or latest documents, so it may guess or hallucinate.

In RAG, I first collect the documents, split them into small chunks, create an embedding for each chunk and store them in a vector database. When a user asks a question, I convert the question into an embedding, retrieve the most similar chunks, and pass those chunks along with the question to the LLM.

For example, with a thousand HR policy PDFs, if an employee asks about the leave policy, RAG finds the leave-policy chunks and the LLM answers with a reference to the document.

The benefit is accurate, up-to-date answers with sources.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the key difference is that RAG gives the model external knowledge at question time, while fine-tuning trains the model further and changes its weights.

With RAG, I update knowledge simply by updating the documents, and the answers can show their sources. With fine-tuning, any new knowledge needs another training run, and the model cannot show where an answer came from.

So for questions on frequently changing company documents and policies, I would choose RAG, because it is cheaper, easy to update and can cite sources.

I would consider fine-tuning only when I need to change how the model behaves, like its style, output format or a specific task behaviour, not what it knows.

This keeps the solution cheaper and easier to maintain.

</details>

---

## Q9. What is an AI Agent?

**Answer:** An AI agent uses an LLM to **understand a task, decide which actions to take, and use tools** (APIs, databases, files, other agents) to complete it – in a loop until the task is done.

**Example – customer support agent:**

1. Understands the customer's question.
2. Calls the CRM API for customer details.
3. Checks the order status.
4. Writes a response.
5. Escalates to a human if needed.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, an AI agent uses an LLM to understand a task, decide which actions to take, and use tools like APIs, databases or files to complete it, working in a loop until the task is done.

A normal chatbot can only reply with text, but many business tasks need real actions, like looking up a customer or checking an order.

For example, a customer support agent first understands the customer's question, then calls the CRM API for customer details, checks the order status, writes a response, and escalates to a human if needed.

In production, I would limit the tools each agent is allowed to use, log every action it takes, and keep a human in the loop for sensitive decisions.

The benefit is that agents can complete multi-step tasks end to end, not just answer questions.

</details>

---

## Q10. LLM Chatbot vs AI Agent

| LLM chatbot                          | AI agent                                          |
| ------------------------------------ | ------------------------------------------------- |
| Answers questions                    | Performs tasks and takes actions                  |
| Follows a conversation               | Decides which tools to use and in what order      |
| Little or no external interaction    | Calls APIs, databases and tools                   |
| Example: FAQ chatbot                 | Example: checks the order and starts an approved refund |

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the key difference is that an LLM chatbot answers questions, while an AI agent performs tasks and takes actions.

A chatbot follows a conversation and has little or no interaction with external systems, for example an FAQ chatbot. An agent decides which tools to use and in what order, and calls APIs, databases and other tools. For example, an agent can check a customer's order and start an approved refund, which a simple chatbot cannot do.

I would use a chatbot when users only need information, like FAQs or policy questions. I would use an agent when the task needs real actions across systems, with proper permissions and human approval for sensitive steps.

Choosing correctly keeps the solution simple where possible and powerful where needed.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the goal here is to replace a manual daily sales report, built from Excel downloads, with an automated pipeline where AI explains the numbers.

First, I would extract data from the CRM, ERP, sales database and Excel files using a Python or PySpark ETL pipeline, and clean and validate it. Then I would load it into a warehouse like PostgreSQL or Redshift.

Next, SQL would calculate all the metrics. After that, an LLM would write summaries, explain trends and flag anomalies. Finally, the results would go to a Power BI dashboard and an automated email report.

The key point is that SQL and Python calculate the numbers, and the LLM only explains them. I never let an LLM calculate critical financial figures without validation.

In production, I would monitor pipeline runs, data quality checks and failures, with alerts to the team. The benefit is faster, consistent reports with no manual effort.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the best approach for AI-powered customer support is a RAG chatbot built on the company's knowledge base.

First, I would collect the FAQs, policies and support documents. Then I would create embeddings and store them in a vector database. When a customer asks a question, I would retrieve the relevant chunks and send them with the question to the LLM, which answers with references to the source documents.

If the confidence is low, or the topic is sensitive like complaints, refunds or legal issues, I would escalate to a human.

For the tech stack, I would use Python, FastAPI, LangChain, an embedding model, a vector database and an LLM API.

In production, I would monitor answer quality, user feedback, escalation rate, latency and cost. The benefit is faster, consistent support, with humans still handling the sensitive cases.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, this is a supervised classification problem, because we have historical leads labelled as converted or not converted.

First, I would collect the data and clean missing values and duplicates. Then I would do feature engineering using things like lead source, website visits, previous interactions, location, product interest and follow-up count.

Next, I would split the data into train and test sets and train a model. I would start with Logistic Regression because it is simple and explainable, and then try Random Forest or XGBoost, which is usually more accurate. I would evaluate it using precision, recall and ROC-AUC.

Finally, I would deploy the model with FastAPI to score new leads with a conversion probability and mark them as high, medium or low priority.

In production, I would monitor accuracy as actual results come in and watch for drift. The business value is that the sales team calls the high-priority leads first.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, sales forecasting means predicting future sales using historical sales patterns.

First, I would collect historical sales and aggregate them by day, week or month. Then I would look for trend and seasonality, for example festive-season spikes, and handle missing dates and outliers.

Next, I would train a forecasting model. I usually start simple with a moving average or exponential smoothing, then move to ARIMA or SARIMA, Prophet, or an ML regression model like XGBoost with date features if needed.

To test it, I would keep the most recent months aside, which the model has not seen, and compare the forecast against actuals using metrics like MAE, RMSE or MAPE. Finally, I would show the forecast in Power BI.

In production, I would keep comparing forecast against actual every period and retrain when accuracy drops. This helps the business plan better.

</details>

---

## Scenario 5: Customer segmentation

**Answer:** Use **RFM analysis**, then **K-Means clustering**:

- **Recency** – how recently did they buy?
- **Frequency** – how often do they buy?
- **Monetary** – how much do they spend?

**Typical segments:** high-value, regular, new, at-risk customers. Marketing then targets each segment differently (e.g. win-back offers for at-risk customers).

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, customer segmentation means grouping customers with similar behaviour so the business can target each group differently.

First, I would calculate RFM features for each customer: Recency, meaning how recently they bought; Frequency, meaning how often they buy; and Monetary, meaning how much they spend.

Then I would apply K-Means clustering, which is an unsupervised method, to group similar customers, and check the quality of the clusters using the silhouette score. Typical segments would be high-value, regular, new and at-risk customers.

Finally, marketing can target each segment differently, for example by sending win-back offers to at-risk customers.

In production, I would refresh the segments regularly, because customer behaviour changes over time. The benefit is better-targeted campaigns and better use of the marketing budget.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, anomaly detection means finding data that does not fit the normal pattern. For example, daily transactions are normally between 5,000 and 7,000, but suddenly jump to 50,000.

First, I would learn the normal pattern from historical data. Then I would apply a statistical method like Z-score or IQR, or an ML model like Isolation Forest. For seasonal data, I would compare against the expected value for that day or season.

Next, I would flag the unusual records and alert the relevant team. Finally, we would investigate whether it is a real business event, like a sale campaign, or a data problem, like a duplicate load.

In production, I would run these checks automatically after every load and tune the thresholds to avoid too many false alerts. The benefit is that we catch data issues and business risks early, before they reach the reports.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, predictive analytics uses historical data to predict outcomes, and the main types depend on what we want to predict.

Classification predicts a category, for example whether a lead will convert. Regression predicts a number, like next month's revenue. Forecasting predicts future values over time, like next month's sales.

Clustering finds groups of similar records, like customer segments. Anomaly detection finds unusual patterns, like suspicious transactions. Recommendation suggests relevant items, like "customers also bought".

When I get a business problem, I first identify which of these types it is, because that decides the algorithm and the evaluation metric. This helps me pick the right approach quickly instead of trying random models.

</details>

## Q1. Supervised learning

The model learns from **labelled** history (the answer is known). Example: leads labelled converted / not converted.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, supervised learning means the model learns from labelled historical data, where the correct answer is already known.

For example, if we have past leads labelled as converted or not converted, the model learns the patterns behind conversion and can then predict for new leads.

It is used for two main types of problems: classification, where we predict a category, and regression, where we predict a number like revenue.

As a Data Engineer, the most important part for me is preparing clean, correctly labelled data and making sure the training data does not contain information that will not be available at prediction time.

The benefit is accurate predictions that the business can act on.

</details>

## Q2. Unsupervised learning

The data has **no labels**; the model finds hidden groups or patterns. Example: K-Means customer segments.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, unsupervised learning is used when the data has no labels, and the model finds hidden groups or patterns by itself.

In many real-world cases, we do not have a known answer. For example, nobody has already labelled customers as high-value or at-risk.

So I would use a method like K-Means clustering on features such as recency, frequency and monetary value to group similar customers. Anomaly detection with something like Isolation Forest is another example, where the model learns what is normal and flags what is not.

Because there is no right answer to train against, I check the quality using measures like the silhouette score and a review with the business.

The benefit is that it reveals patterns the business did not know about.

</details>

## Q3. Overfitting

The model **memorises the training data** (including noise) and performs badly on new data – like a student who memorised answers but can't solve new questions.

**Fix:** cross-validation, regularisation, simpler models / pruning, more and better training data.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, overfitting happens when a model memorises the training data, including its noise, and then performs badly on new data. It is like a student who memorised the answers but cannot solve new questions.

The usual sign is a very high score on the training data but a much lower score on the test data.

To fix it, I would use cross-validation to check performance on different splits, apply regularisation, use a simpler model or pruning for tree models, and add more and better-quality training data.

In production, I would always evaluate on data the model has not seen and keep monitoring accuracy after deployment. The benefit is a model that works reliably on real-world data, not just on the training set.

</details>

## Q4. Precision vs Recall

- **Precision** – of everything predicted positive, how many were really positive? *("When I raise an alert, am I right?")*
- **Recall** – of all real positives, how many did I catch? *("Did I miss any?")*

**➕ Added – example:** 100 real frauds. The model flags 80 transactions, 60 of them truly fraud.
- Precision = 60 / 80 = **75%**
- Recall = 60 / 100 = **60%**
- **F1-score** = balance of both = 2 × (P × R) / (P + R) ≈ **67%**

In fraud detection **recall** matters (don't miss fraud), but low **precision** floods the team with false alerts.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, precision tells us, of everything the model predicted as positive, how many were really positive. Recall tells us, of all the real positives, how many the model actually caught. In simple terms, precision answers "when I raise an alert, am I right?", and recall answers "did I miss any?".

For example, if there are 100 real fraud cases and the model flags 80 transactions, of which 60 are truly fraud, then precision is 75 percent and recall is 60 percent. The F1-score balances both, and here it is about 67 percent.

In fraud detection, recall matters most because we do not want to miss fraud. But if precision is too low, the team gets flooded with false alerts, so I would tune the threshold to balance both based on the business cost.

This keeps the model genuinely useful for the business.

</details>

## Q5. How do you evaluate a model?

| Problem        | Metrics                                        |
| -------------- | ---------------------------------------------- |
| Classification | Accuracy, Precision, Recall, F1, ROC-AUC       |
| Regression     | MAE, MSE, RMSE, R²                             |
| Forecasting    | MAE, RMSE, MAPE                                |
| Clustering     | Silhouette score                               |

> **Simple line for RMSE:** "On average, how far off are the predictions – in the same unit as the target (e.g. ₹)."

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, evaluating a model means measuring how well it performs on data it has not seen, using metrics that match the type of problem.

For classification, I use accuracy, precision, recall, F1 and ROC-AUC. If the classes are imbalanced, like fraud, I rely on precision, recall and F1 rather than accuracy.

For regression, I use MAE, MSE, RMSE and R-squared. RMSE is easy to explain because it tells us, on average, how far off the predictions are, in the same unit as the target, like rupees. For forecasting, I use MAE, RMSE and MAPE, and for clustering, the silhouette score.

After deployment, I keep tracking these metrics as actual results come in. The benefit is that the business can trust the model based on clear, measurable evidence.

</details>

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

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, I always start from the problem, not the tool.

If the problem is about understanding text, like documents, summaries or natural-language questions, I use an LLM. If it is about predicting outcomes from historical data, I use machine learning. If it is a fixed business condition, for example "if the amount is above one lakh rupees, approval is needed", I use rules or SQL. And for reporting and trends, I use analytical models and BI.

I choose based on accuracy, complexity, cost, maintainability and the business requirement. For example, I would not use an LLM for a tax calculation, because SQL or fixed rules are more accurate, cheaper and predictable.

Many problems are better solved with SQL or Python than with an LLM, and choosing correctly keeps the solution reliable and cost-effective.

</details>

---

# 7. Production AI Concepts – 20 Questions Answered

➕ Added – these were listed in the original notes without answers.

**1. What is an embedding model?**
A model that turns text into a **list of numbers (a vector)** that captures its meaning. Texts with similar meaning get similar vectors – "leave policy" and "holiday rules" end up close together. Example: Amazon Titan Text Embeddings V2.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, an embedding model turns text into a list of numbers, called a vector, that captures its meaning. Texts with similar meaning get similar vectors, so "leave policy" and "holiday rules" end up close together.

This is what makes semantic search and RAG possible, because we can compare meaning instead of exact words. One example is Amazon Titan Text Embeddings V2. The benefit is that users find the right information even when they use different words.

</details>

**2. What is a vector database?**
A database built to **store embeddings and quickly find the most similar ones**. Normal databases match exact values; vector DBs match by meaning. Examples: OpenSearch, Pinecone, Chroma, pgvector.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, a vector database stores embeddings and quickly finds the ones most similar to a query. A normal database matches exact values, but a vector database matches by meaning, for example using cosine similarity.

In a RAG system, I store the document chunk embeddings in it, and at question time it returns the most relevant chunks very quickly. Examples are OpenSearch, Pinecone, Chroma and pgvector. The benefit is fast, meaning-based search across thousands of documents.

</details>

**3. What is cosine similarity?**
A score of **how similar two vectors are** by the angle between them: 1 = same meaning, 0 = unrelated. RAG uses it to find the chunks closest to the question.

**4. What is semantic search?**
Searching by **meaning instead of exact keywords**. Searching "how many days off do I get?" finds the "annual leave entitlement" section even though no words match.

**5. What is function calling / tool calling?**
The LLM **returns a structured request to call a function** (e.g. `get_order_status(order_id=123)`) instead of plain text. Our code runs the function and gives the result back to the LLM. This is how agents use APIs and databases.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, function calling, or tool calling, is when the LLM returns a structured request to call a function, for example "get order status for order 123", instead of plain text.

Our code then runs that function, gets the real result from the API or database, and gives it back to the LLM to write the final answer. This is how agents use real systems. In production, I would validate the arguments and limit which tools the model is allowed to call. The benefit is answers based on live, real data.

</details>

**6. What is an AI workflow?**
A **fixed, predefined sequence of steps** that includes LLM calls – e.g. extract text from PDF → LLM extracts fields → validate → save to DB. The path is decided by the developer, not the LLM.

**7. What is a multi-agent system?**
Several **specialised agents working together**, each with its own role and tools, usually coordinated by a root / supervisor agent. Example: one agent for CRM checks, one for AML, one for alerts.

**8. Agent vs chain?**
A **chain** runs fixed steps in a fixed order (step 1 → 2 → 3). An **agent** lets the LLM **decide** the next step and which tool to use, based on results so far. Chains are predictable; agents are flexible.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the key difference is that a chain runs fixed steps in a fixed order, while an agent lets the LLM decide the next step and which tool to use based on the results so far.

I would use a chain when the process is well known and must be predictable, like extracting fields from a PDF, validating them and saving them to a database. I would use an agent when the path depends on the situation, like investigating an issue across several systems. Chains are predictable; agents are flexible.

</details>

**9. What is hallucination?**
When the LLM gives a **confident but wrong or made-up answer** (e.g. invents a policy rule). Reduced with RAG, "say I don't know if not in context", citations, low temperature and validation.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, hallucination is when an LLM gives a confident but wrong or made-up answer, for example inventing a policy rule that does not exist.

To reduce it, I ground the model with RAG, instruct it to say "I don't know" if the answer is not in the context, ask for citations, keep the temperature low, and validate the output, with human review for critical decisions. I would also test it regularly on a fixed set of known questions. The benefit is answers that users can actually trust.

</details>

**10. What is temperature?**
A setting that controls **randomness**: low (0–0.3) = consistent, factual answers (good for extraction, Q&A); high (0.7+) = more creative, varied answers (good for brainstorming).

**11. What is tokenisation?**
Splitting text into **tokens** (word pieces) that the model processes. Roughly 1 token ≈ ¾ of an English word. API cost and limits are counted in tokens.

**12. What is a context window?**
The **maximum number of tokens** the model can read and write in one request (prompt + documents + answer). Large documents that don't fit must be chunked and retrieved with RAG.

**13. What is model evaluation?**
Measuring how well a model performs **on data it hasn't seen**. For ML: precision, recall, RMSE etc. For LLM apps: a fixed test set of questions with expected answers, scored for correctness, relevance and groundedness.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, model evaluation means measuring how well a model performs on data it has not seen before.

For classic ML, I use metrics like precision, recall or RMSE depending on the problem. For LLM applications, I build a fixed test set of questions with expected answers and score the responses for correctness, relevance and groundedness, while also tracking latency and cost. I rerun this test set after every prompt or model change. The benefit is that quality is measured, not assumed.

</details>

**14. What is model drift?**
Model accuracy **drops over time because real-world data changes** (e.g. customer behaviour after a price change). Detected by monitoring accuracy and input data distribution; fixed by retraining. (Related: [Data Drift](Data_Management_Interview_QA.md#7-what-is-data-drift).)

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, model drift is when a model's accuracy drops over time because real-world data changes, for example customer behaviour changing after a price change.

I detect it by monitoring prediction accuracy and comparing the input data distribution with what the model was trained on. When drift crosses a threshold, I retrain the model on recent data. The benefit is that predictions stay reliable instead of silently getting worse.

</details>

**15. How do you monitor an ML model in production?**
Track **prediction accuracy** (when actual results arrive), **input data drift**, latency, error rate and volume. Alert when they cross thresholds, and retrain on a schedule or when drift is detected.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, monitoring an ML model in production means continuously checking that it is still accurate and healthy after deployment.

I track prediction accuracy when the actual results arrive, input data drift, latency, error rate and prediction volume. I set alerts when these cross thresholds, and retrain on a schedule or when drift is detected. The benefit is that problems are caught early, before they affect business decisions.

</details>

**16. What is feature engineering?**
Creating **useful input columns** from raw data so the model learns better. Example: from `order_dates` create `days_since_last_purchase` and `orders_last_30_days`.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, feature engineering means creating useful input columns from raw data so the model can learn better.

For example, from raw order dates I can create features like days since last purchase and orders in the last 30 days, which say much more about customer behaviour than the raw dates. As a Data Engineer, I build these features in the pipeline and make sure they are calculated the same way for training and for prediction. The benefit is a more accurate model.

</details>

**17. What is data leakage?**
When the model is trained with **information it won't have at prediction time**, so test scores look great but real performance is poor. Example: using `payment_received_date` to predict whether a lead converts – that column only exists *after* conversion.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, data leakage is when a model is trained with information it will not have at prediction time, so test scores look great but real-world performance is poor.

For example, using payment received date to predict whether a lead converts is leakage, because that column only exists after conversion. To avoid it, I check every feature and ask whether it is available at the moment of prediction, and I split train and test data carefully, by time where it makes sense. This gives honest evaluation results.

</details>

**18. What is class imbalance?**
When one class is **much rarer** than the other – e.g. 1% fraud, 99% normal. A model saying "never fraud" is 99% accurate but useless. Fix: use precision / recall / F1 instead of accuracy, resample (oversample / SMOTE), or class weights.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, class imbalance is when one class is much rarer than the other, for example 1 percent fraud and 99 percent normal transactions. A model that always says "not fraud" is 99 percent accurate but completely useless.

To handle it, I use precision, recall and F1 instead of accuracy, resample the data using oversampling or SMOTE, or use class weights so the model pays more attention to the rare class. This makes sure the model actually catches the cases that matter.

</details>

**19. What is MLOps?**
**DevOps for machine learning** – automating training, versioning (data, code, model), testing, deployment, monitoring and retraining. Tools: MLflow, SageMaker, Docker, CI/CD.

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, MLOps is DevOps for machine learning. It means automating the whole model lifecycle: training, versioning of data, code and models, testing, deployment, monitoring and retraining.

Without it, models are trained manually, are hard to reproduce and often go stale in production. I would use MLflow to track experiments and model versions, Docker for packaging, CI/CD for deployment, and SageMaker for training and hosting. The benefit is reliable, repeatable and easily updated models.

</details>

**20. Predictive vs prescriptive analytics?**

| Type         | Question it answers         | Example                                     |
| ------------ | --------------------------- | ------------------------------------------- |
| Descriptive  | What happened?              | Last month's sales report                   |
| Diagnostic   | Why did it happen?          | Sales dropped because of a stock-out        |
| Predictive   | What will happen?           | Next month's forecast                       |
| Prescriptive | What should we do?          | Reorder 500 units of product X by Friday    |

<details>
<summary>🎤 How to answer in the interview</summary>

In my understanding, the key difference is that predictive analytics tells us what will happen, while prescriptive analytics tells us what we should do about it.

They are part of four levels: descriptive tells us what happened, like last month's sales report; diagnostic tells us why, like sales dropping because of a stock-out; predictive forecasts next month's sales; and prescriptive recommends an action, like reordering 500 units of product X by Friday. I use predictive when the business needs a forecast, and prescriptive when it needs a clear next action.

</details>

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
