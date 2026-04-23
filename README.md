# 🧠 RAG-Based SaaS Billing & Refund Assistant

**(LangGraph + Human-in-the-Loop)**

## 🚀 Overview

This project is an AI-powered assistant built to handle SaaS billing and refund-related queries in a **reliable and controlled way**.

It combines:

* Retrieval-Augmented Generation (RAG) for accurate answers
* LangGraph for structured workflow orchestration
* Human-in-the-Loop (HITL) for sensitive financial decisions

The goal is simple: **automate common support queries while keeping critical decisions safe and controlled**.

---

## 🎯 Problem

Most customer support systems today struggle with:

* Repetitive manual work
* Inconsistent responses from LLMs (hallucinations)
* Risky automation in financial decisions

This project addresses these challenges by:

* Grounding responses using policy documents
* Separating information retrieval from decision logic
* Introducing human approval where automation shouldn’t take over

---

## 🧠 Key Features

* 📄 PDF-based knowledge system for billing policies
* 🔍 Semantic search powered by embeddings (ChromaDB)
* 🧠 Intent classification (Billing / Refund / Out-of-Scope)
* 🔁 Workflow orchestration using LangGraph
* 🛑 Human approval layer for sensitive refund requests
* 💻 Runs locally (no dependency on external APIs)

---

## 🏗️ System Architecture

```
User Query → Intent Router →

→ Billing Query:
Retrieve (ChromaDB) → LLM → Response

→ Refund Request:
Pause → Human Approval → Resume → Response

→ Out-of-Scope:
Fallback Response
```

The system operates through two main flows:

* Automated RAG pipeline
* Human-in-the-Loop pipeline

---

## 📊 Policy Rules (Source of Truth)

The assistant strictly follows predefined rules:

### Subscription Plans

* Basic → $10/month
* Pro → $50/month
* Enterprise → $200/month

### Refund Policy

* ✅ Full refund within 7 days
* ❌ No refunds after 14 days

### Requires Human Approval

* Enterprise plan refunds
* Refunds above $100

---

## ⚙️ Tech Stack

* LangChain
* LangGraph
* ChromaDB
* Ollama (Phi-3 Mini)
* Sentence Transformers
* PyPDF

---

## 🧱 Project Structure

```
src/
├── rag/
│   ├── ingestion.py
│   └── chain.py
├── graph/
│   ├── router.py
│   └── workflow.py
├── hitl/
│   └── manager_ui.py
└── models.py

data/
├── raw_docs/
├── vectorstore/

docs/
├── HLD.pdf
├── LLD.pdf
├── Technical_Documentation.pdf
```

---

## 🔄 How It Works

1. User submits a query
2. System classifies intent
3. Based on intent:

   * Billing → handled via RAG
   * Refund → routed through HITL workflow
4. Response is generated

LangGraph handles:

* State transitions
* Conditional routing
* Pause and resume logic

---

## 🛑 Human-in-the-Loop (HITL)

For sensitive financial actions:

* The system pauses execution
* A manager reviews the request
* Decision is made → Approve / Reject
* Workflow resumes

This ensures **AI remains assistive, not blindly autonomous**.

---

## ▶️ Running the Project

```bash
pip install -r requirements.txt
python main.py
```

---

## 💡 Sample Queries

* What is the price of the Pro plan?
* Can I get a refund within 5 days?
* Refund my $200 Enterprise plan
* What happens after 3 failed payments?

---

## 🧪 Testing

* ✔ Accurate pricing retrieval
* ✔ Refund rule validation
* ✔ HITL triggers for critical cases
* ✔ No hallucinated responses

---

## 📄 Documentation

* High-Level Design (HLD)
* Low-Level Design (LLD)
* Technical Documentation

---

## 🧠 Key Takeaway

Not every decision should be automated.

This project focuses on building AI systems that are:

* Safe
* Practical
* Aligned with real-world constraints

---

## 🚀 Future Improvements

* Support for multiple documents
* Web-based interface
* User memory and personalization
* Cloud deployment

---
