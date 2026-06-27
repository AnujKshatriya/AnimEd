# 🎬 AnimEd – AI-Powered Personalized Learning Platform

AnimEd is an AI-powered personalized learning platform that transforms PDFs, lecture notes, and topic prompts into animated educational videos with contextual AI-powered doubt resolution. The platform uses an asynchronous architecture to generate educational content, enabling users to learn through automatically created animations while interacting with an AI tutor.

---

## 🚀 Features

* 📄 Generate animated educational videos from PDFs, lecture notes, and topic prompts
* 🤖 AI-powered contextual doubt resolution using Retrieval-Augmented Generation (RAG)
* ⚡ Asynchronous video generation pipeline using BullMQ
* 🎙️ Automated script generation, voice synthesis, and animation rendering
* 📊 Real-time generation progress tracking
* 🐳 Containerized Python rendering pipeline for independent scaling

---

## Tech Stack

| Category       | Technologies                     |
| -------------- | -------------------------------- |
| Frontend       | React.js, Tailwind CSS           |
| Backend        | Node.js, Express.js              |
| Queue          | BullMQ (Redis)                   |
| Worker         | Python, Manim                    |
| Database       | Supabase (PostgreSQL + pgvector) |
| AI             | OpenAI GPT-4o                    |
| Infrastructure | Docker, Docker Compose           |

---

| Component | Repository |
|-----------|------------|
| Frontend | [AnimEd-Frontend](https://github.com/Sanskar0820/AnimEd-Frontend) |
| Backend API | [AnimEd-Server](https://github.com/AnujKshatriya/AnimEd-Server) |
| Python Worker | [AnimEd-Worker](https://github.com/AnujKshatriya/AnimEd-Worker) |

---

## 🔄 System Workflow

```text
User Upload
      │
      ▼
Backend API (Node.js + Express)
      │
      ▼
BullMQ Queue
      │
      ▼
Python Rendering Worker
      │
 ┌────┴───────────────────────┐
 │                            │
 ▼                            ▼
Script Generation      Voice Synthesis
 │                            │
 └────────────┬───────────────┘
              ▼
      Animation Rendering
              ▼
      Final Video Generated
              ▼
      Progress Updates to User
```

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
