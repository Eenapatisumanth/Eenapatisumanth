## Hi there 👋

I build **machine learning systems** and the **backend infrastructure** that runs them: models trained from first principles, end-to-end ML pipelines with MLOps, and APIs and data stores built to hold up in production.

- 🧠 **ML / AI:** transformers from scratch, LoRA fine-tuning, RAG, classical ML with MLOps
- ⚙️ **Backend:** REST APIs, distributed job queues, storage engines
- 📱 **iOS:** SwiftUI apps with fully on-device AI
- 🧪 ML and backend projects ship with tests, CI and measured results

---

### ⭐ Flagship project: STUDIQ

> 🔒 **The repository is private while the app is in testing.** A demo and code walkthrough are available on request.

**An offline AI study companion for iPhone.** Students import their own notes, textbooks, slides, scans and lecture recordings; STUDIQ organises them into modules and topics, answers questions from the notes with cited sources, generates graded practice questions and mock exams, and plans every day until the exam. **All AI runs on the device.**

- 🧠 On-device LLMs: Apple Foundation Models with an **MLX Swift** (Qwen) fallback, **WhisperKit** transcription, Vision OCR
- 🔎 Hybrid RAG over your notes: BM25 + on-device embeddings, with citations to the exact PDF passage
- 📅 Exam-aware timetable, spaced repetition and grounded question generation, in English, Telugu and Hindi

`Swift 6` `SwiftUI` `SwiftData` `MLX` `WhisperKit` `Vision` `PDFKit`

---

### 🚀 More projects

| Project | What it is | Stack |
|---|---|---|
| [**minigpt-from-scratch**](https://github.com/Eenapatisumanth/minigpt-from-scratch) | GPT-style LM with a byte-level BPE tokenizer, causal attention and KV-cached generation; val loss 6.26 → 3.15 | PyTorch |
| [**emotion-lora-classifier**](https://github.com/Eenapatisumanth/emotion-lora-classifier) | DistilBERT + LoRA training 1.3% of parameters; 91.2% accuracy vs an 88.2% TF-IDF baseline | Transformers, PEFT |
| [**rag-docqa**](https://github.com/Eenapatisumanth/rag-docqa) | Document Q&A with hybrid BM25 + dense retrieval, RRF fusion, reranking and citations | Python, FastAPI |
| [**churn-prediction-mlops**](https://github.com/Eenapatisumanth/churn-prediction-mlops) | End-to-end churn model with threshold tuning, drift monitoring and a CI quality gate | scikit-learn, FastAPI, Docker |
| [**redis-job-queue**](https://github.com/Eenapatisumanth/redis-job-queue) | Distributed job queue with at-least-once delivery, retries with backoff and a dead-letter queue | Redis, Python |
| [**bitcask-kv**](https://github.com/Eenapatisumanth/bitcask-kv) | Crash-safe log-structured key-value store with a Redis-like TCP server | Go |
| [**taskflow-api**](https://github.com/Eenapatisumanth/taskflow-api) | Team task-management API with JWT auth, RBAC, rate limiting and pagination | FastAPI, PostgreSQL |
| [**spendwise**](https://github.com/Eenapatisumanth/spendwise) | Full-stack expense tracker with budgets, charts and JWT auth | React, TypeScript, Express |

---

### 🛠️ Tech stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat&logo=huggingface&logoColor=black)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![Swift](https://img.shields.io/badge/Swift-F05138?style=flat&logo=swift&logoColor=white)
![SwiftUI](https://img.shields.io/badge/SwiftUI-0A84FF?style=flat&logo=swift&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
