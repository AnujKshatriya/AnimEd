# 🎓 AnimEd

**AnimEd** is an AI-powered personalized learning platform that transforms PDFs, lecture notes, and topic prompts into animated educational videos with an AI tutor for contextual doubt resolution.

The platform combines Large Language Models, asynchronous distributed processing, Retrieval-Augmented Generation (RAG), and programmatic animation generation to deliver an interactive learning experience.

---

# 🚀 Features

* 📚 Generate educational videos from topics or uploaded notes
* 🎬 AI-generated animations using Manim
* 🤖 Context-aware AI Tutor powered by RAG
* ⚡ Asynchronous video generation using BullMQ
* 🎧 Automatic narration generation and synchronization
* 📊 Real-time generation status tracking
* 💰 Token-based credit system
* ⭐ Feedback collection and analytics

---

# 🏗 High-Level Architecture

```mermaid
graph TD

User[Frontend]

User --> API[AnimEd Server]

API --> Queue[BullMQ + Redis]

Queue --> Worker[AnimEd Worker]

Worker --> AI[LLMs + Manim]

Worker --> Storage[Supabase Storage]

API --> DB[(Supabase PostgreSQL)]

API --> Tutor[RAG Pipeline]
```

---

# 📂 Project Structure

| Repository          | Description                                                                     |
| ------------------- | ------------------------------------------------------------------------------- |
| **AnimEd**          | Project overview and architecture                                               |
| **AnimEd-Server**   | Backend APIs, RAG pipeline, authentication, token management and orchestration  |
| **AnimEd-Worker**   | Distributed background worker responsible for AI video generation and rendering |
| **AnimEd-Frontend** | React-based web application for learners                                        |

---

# 🔗 Repository Links

### 📦 Main Repository

https://github.com/AnujKshatriya/AnimEd

### 🖥 Backend Server

https://github.com/AnujKshatriya/AnimEd-Server

### ⚙️ Background Worker

https://github.com/AnujKshatriya/AnimEd-Worker

### 🌐 Frontend

https://github.com/Sanskar0820/AnimEd-Frontend

---

# ⚙️ Technology Stack

| Layer            | Technologies                    |
| ---------------- | ------------------------------- |
| Frontend         | React.js                        |
| Backend          | Node.js, Express.js             |
| Database         | PostgreSQL (Supabase), pgvector |
| Queue            | BullMQ, Redis                   |
| AI               | OpenAI, Groq                    |
| Embeddings       | Sentence Transformers, Xenova   |
| Video Rendering  | Python, Manim                   |
| Media Processing | FFmpeg, gTTS                    |
| Deployment       | Docker                          |

---

# 📖 Documentation

Each repository contains its own detailed documentation:

* **AnimEd-Server** — Backend architecture, RAG pipeline and API orchestration.
* **AnimEd-Worker** — Distributed processing pipeline, rendering workflow and Docker architecture.
* **AnimEd-Frontend** — User interface, authentication flow and client-side architecture.

---

## 🏆 Recognition

🏅 Selected among the **Top 50 teams** from **2,400+ submissions** in the **YUVAi Global Youth Challenge**.

---

## 📌 Future Improvements

* Kubernetes-based worker orchestration
* Distributed rendering across multiple worker instances
* Multi-tenant architecture
* Streaming video generation
* Advanced analytics dashboard
* CI/CD pipeline with automated deployments

```
```
