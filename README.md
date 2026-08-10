# 🧠 RAG-Based SaaS Billing & Refund Assistant

### LangGraph + RAG + Human-in-the-Loop

An AI-powered SaaS support assistant designed to handle billing queries and refund requests using **Retrieval-Augmented Generation (RAG)**, **LangGraph**, and **Human-in-the-Loop (HITL)** workflows.

---

## 🚀 Overview

Customer support systems often handle repetitive billing questions while also dealing with sensitive financial requests such as refunds.

This project combines automated AI assistance with controlled human approval to provide accurate, policy-grounded responses while keeping sensitive financial decisions under human supervision.

### Core Components

- 🔍 **RAG** — Grounds responses in billing and refund policy documents.
- 🔄 **LangGraph** — Orchestrates the workflow and manages conditional routing.
- 🛑 **Human-in-the-Loop** — Adds human approval for sensitive refund decisions.
- 💻 **Local LLM** — Runs locally using Ollama and Phi-3 Mini.

---

## 🎯 Problem Statement

Traditional AI customer support systems face several challenges:

- 🔁 Repetitive manual support requests
- 🧠 LLM hallucinations and unreliable answers
- 💰 Risks associated with automated financial decisions
- 📄 Inconsistent policy-based responses

This project addresses these challenges by:

- Grounding responses in predefined policy documents
- Separating information retrieval from decision-making
- Routing different intents through dedicated workflows
- Requiring human approval for high-risk refund requests

---

## ✨ Key Features

- 📄 PDF-based billing and refund knowledge base
- 🔍 Semantic search using embeddings and ChromaDB
- 🧠 Intent classification
- 🔄 LangGraph workflow orchestration
- 🛑 Human approval for sensitive refund requests
- ⏸️ Workflow pause and resume functionality
- 💻 Fully local AI execution
- 🚫 Controlled fallback for out-of-scope queries

---

## 🏗️ System Architecture

```text
                         ┌─────────────────┐
                         │    User Query   │
                         └────────┬────────┘
                                  │
                                  ▼
                         ┌─────────────────┐
                         │  Intent Router  │
                         └────────┬────────┘
                                  │
             ┌────────────────────┼────────────────────┐
             │                    │                    │
             ▼                    ▼                    ▼
       ┌────────────┐      ┌─────────────┐      ┌──────────────┐
       │  Billing   │      │   Refund    │      │ Out-of-Scope │
       │   Query    │      │   Request   │      │    Query     │
       └─────┬──────┘      └──────┬──────┘      └──────┬───────┘
             │                    │                    │
             ▼                    ▼                    ▼
       ┌────────────┐      ┌─────────────┐      ┌──────────────┐
       │  ChromaDB  │      │   Human     │      │   Fallback   │
       │ Retrieval  │      │  Approval   │      │   Response   │
       └─────┬──────┘      └──────┬──────┘      └──────────────┘
             │                    │
             ▼                    ▼
       ┌────────────┐      ┌─────────────┐
       │    LLM     │      │   Resume    │
       │  Response  │      │   Workflow  │
       └─────┬──────┘      └──────┬──────┘
             │                    │
             └──────────┬─────────┘
                        ▼
                 ┌──────────────┐
                 │Final Response│
                 └──────────────┘
````

---

## 🔄 Core Workflows

### 🔹 Automated RAG Workflow

```text
User Query
    ↓
Intent Classification
    ↓
Billing Query
    ↓
Semantic Retrieval
    ↓
Relevant Policy Context
    ↓
LLM
    ↓
Grounded Response
```

### 🔹 Human-in-the-Loop Workflow

```text
User Query
    ↓
Intent Classification
    ↓
Refund Request
    ↓
Policy Validation
    ↓
Human Approval Required
    ↓
Pause Workflow
    ↓
Manager Decision
    ↓
Approve / Reject
    ↓
Resume Workflow
    ↓
Final Response
```

---

## 📊 Policy Rules

The policy documents act as the **source of truth** for billing and refund decisions.

### 💳 Subscription Plans

| Plan       |      Price |
| ---------- | ---------: |
| Basic      |  $10/month |
| Pro        |  $50/month |
| Enterprise | $200/month |

### 💰 Refund Policy

* ✅ Full refund within **7 days**
* ❌ No refunds after **14 days**

### 🛑 Human Approval Required

Human approval is required for:

* Enterprise plan refunds
* Refund requests above **$100**

---

## ⚙️ Tech Stack

| Technology                | Purpose                                |
| ------------------------- | -------------------------------------- |
| **LangChain**             | LLM and RAG components                 |
| **LangGraph**             | Workflow orchestration                 |
| **ChromaDB**              | Vector database and semantic retrieval |
| **Ollama**                | Local LLM execution                    |
| **Phi-3 Mini**            | Local language model                   |
| **Sentence Transformers** | Text embeddings                        |
| **PyPDF**                 | PDF document processing                |
| **Python**                | Application development                |

---

## 🧱 Project Structure

```text
RAG-Billing-Refund-Assistant/
│
├── src/
│   ├── rag/
│   │   ├── ingestion.py
│   │   └── chain.py
│   │
│   ├── graph/
│   │   ├── router.py
│   │   └── workflow.py
│   │
│   ├── hitl/
│   │   └── manager_ui.py
│   │
│   └── models.py
│
├── data/
│   ├── raw_docs/
│   └── vectorstore/
│
├── docs/
│   ├── HLD.pdf
│   ├── LLD.pdf
│   └── Technical_Documentation.pdf
│
├── main.py
├── requirements.txt
└── README.md
```

---

## 🔄 How It Works

### 1. User Query

The user submits a billing, refund, or general support question.

### 2. Intent Classification

The system identifies whether the query is:

* Billing-related
* Refund-related
* Out-of-scope

### 3. Workflow Routing

LangGraph routes the query to the appropriate workflow based on the detected intent.

### 4. Billing Queries

Billing queries are processed through the RAG pipeline:

```text
Query
 ↓
Embedding
 ↓
ChromaDB Search
 ↓
Relevant Policy Documents
 ↓
LLM
 ↓
Grounded Answer
```

### 5. Refund Requests

Refund requests are evaluated against the predefined policy rules.

Sensitive requests are routed through the Human-in-the-Loop workflow.

### 6. Out-of-Scope Queries

Unsupported queries receive a controlled fallback response.

---

## 🛑 Human-in-the-Loop

The HITL layer acts as a safety mechanism for sensitive financial actions.

For requests requiring approval:

1. The workflow evaluates the request.
2. The system determines whether human approval is required.
3. LangGraph pauses execution.
4. A manager reviews the request.
5. The manager selects **Approve** or **Reject**.
6. The workflow resumes.
7. The final response is generated.

This keeps the AI **assistive rather than blindly autonomous**.

---

## ▶️ Running the Project

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Start Ollama

Make sure Ollama is installed and the required model is available.

```bash
ollama run phi3
```

### 3. Run the Application

```bash
python main.py
```

---

## 💡 Sample Queries

### Billing

```text
What is the price of the Pro plan?
```

```text
What happens after 3 failed payments?
```

### Refund

```text
Can I get a refund within 5 days?
```

```text
Refund my $200 Enterprise plan.
```

### Out-of-Scope

```text
What is the weather today?
```

---

## 🧪 Testing

The system is designed to validate:

* ✅ Accurate pricing retrieval
* ✅ Correct refund policy application
* ✅ Proper intent classification
* ✅ Relevant document retrieval
* ✅ HITL triggers for sensitive requests
* ✅ Pause and resume workflow
* ✅ Controlled responses for unsupported queries
* ✅ Reduced hallucinations through policy grounding

---

## 📄 Documentation

The project includes:

* 📘 **High-Level Design (HLD)**
* 📗 **Low-Level Design (LLD)**
* 📙 **Technical Documentation**

These documents describe the system architecture, workflows, components, and implementation details.

---

## 🔐 Design Principles

### Grounded Generation

Responses are generated using retrieved policy information instead of relying entirely on the LLM's internal knowledge.

### Controlled Automation

Sensitive financial operations are not allowed to execute completely autonomously.

### Human Oversight

High-risk refund decisions are routed to a human reviewer.

### Structured Workflows

LangGraph provides explicit state transitions and conditional routing for predictable execution.

---

## 🧠 Key Takeaway

> **Not every decision should be automated.**

This project demonstrates how **RAG, workflow orchestration, and human oversight** can be combined to build AI assistants that are reliable, controlled, and practical for real-world applications.

---

## 🚀 Future Improvements

* 🌐 Web-based user interface
* 📚 Support for multiple knowledge sources
* 🧠 User memory and personalization
* ☁️ Cloud deployment
* 🔐 Authentication and authorization
* 📊 Analytics dashboard
* 📝 Conversation history
* 🔔 Automated support notifications
* 🧪 Expanded evaluation and testing
* 🔄 Integration with real SaaS billing systems

---

<div align="center">

### 🤖 Building AI Systems with Retrieval, Reasoning & Human Oversight

</div>

