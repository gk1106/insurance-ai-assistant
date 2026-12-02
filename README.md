# 🚀 InsuranceHub AI

An AI-powered insurance management platform built with **React, Spring Boot, PostgreSQL, and OpenAI**, featuring multi-agent AI, RAG, MCP, tool calling, and a modern enterprise UI.

## ✨ Features

- 📊 Insurance Dashboard
- 📋 Policy Management
- 🧾 Claims Management
- 🔄 Renewal Management
- 🤖 AI Insurance Assistant
- 🧠 Multi-Agent Architecture
- 🔧 AI Tool Calling
- 📚 RAG (Retrieval-Augmented Generation)
- 🔌 MCP Integration
- 🛡️ JWT Authentication & Authorization
- 🛡️ AI Guardrails
- 📈 AI Observability & Tracing
- 🐳 Docker & Docker Compose
- ⚙️ GitHub Actions CI/CD
- 📱 Responsive Premium UI

---

## 🤖 AI Architecture

The application uses specialized agents for different insurance domains.

```text
                         ┌───────────────┐
                         │     User      │
                         └───────┬───────┘
                                 │
                                 ▼
                     ┌─────────────────────┐
                     │   AI Orchestrator   │
                     └──────────┬──────────┘
                                │
             ┌──────────────────┼──────────────────┐
             ▼                  ▼                  ▼
      ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
      │ Policy Agent│    │ Claims Agent│    │Renewal Agent│
      └──────┬──────┘    └──────┬──────┘    └──────┬──────┘
             │                  │                  │
             ▼                  ▼                  ▼
        Policy Tools       Claims Tools       Renewal Tools
             │                  │                  │
             └──────────────────┼──────────────────┘
                                ▼
                        Spring Boot Services
                                │
                    ┌───────────┴───────────┐
                    ▼                       ▼
              PostgreSQL                RAG System
                                            │
                                            ▼
                                      Vector Store
                                            │
                                            ▼
                                     Insurance Docs
```

The AI does not directly access the database; it uses the application's existing service layer.

## 🛠️ Tech Stack

**Frontend**

* React
* Tailwind CSS
* Modern responsive UI

**Backend**

* Java
* Spring Boot
* Spring AI
* JWT Authentication

**Database**

* PostgreSQL

**AI**

* OpenAI GPT
* Tool Calling

**DevOps**

* Docker
* Docker Compose

## ▶️ Run Locally

```bash
git clone <repository-url>
cd InsuranceHub
cd backend
docker compose up --build
```

Configure your OpenAI API key:

```env
OPENAI_API_KEY=your-api-key
OPENAI_MODEL=gpt-5-mini
```

## 📌 Project Status

Current implementation includes the InsuranceHub dashboard and a working AI Policy Agent with tool calling.

Next planned features:

* Claims Agent
* Renewal Agent
* Multi-Agent Orchestration
* RAG
* MCP
* Evaluation & Guardrails


<img width="1919" height="1034" alt="Screenshot 2026-12-02 164520" src="https://github.com/user-attachments/assets/00fbb085-3943-4549-a311-edb3a3cf9bc0" />
<img width="1919" height="1036" alt="Screenshot 2026-12-02 164916" src="https://github.com/user-attachments/assets/d4e23c0a-4ecb-425b-a5e1-53060269b947" />
<img width="1919" height="1022" alt="Screenshot 2026-12-02 164923" src="https://github.com/user-attachments/assets/dee8fb28-680d-4852-a103-6a3cb98b8e7c" />
<img width="1915" height="1037" alt="Screenshot 2026-12-02 164934" src="https://github.com/user-attachments/assets/84c42204-8229-4242-851e-afeaf1da4ce5" />
<img width="1900" height="1013" alt="Screenshot 2026-12-02 164944" src="https://github.com/user-attachments/assets/e75e0168-8837-4a59-a9b2-3b74cf1f77d9" />
<img width="1919" height="1036" alt="Screenshot 2026-12-02 164953" src="https://github.com/user-attachments/assets/150133d5-8f84-4af2-bb7e-df92d3522584" />
<img width="1919" height="1031" alt="Screenshot 2026-12-02 165014" src="https://github.com/user-attachments/assets/d27a8b7c-bf99-43d4-8e99-20230a51c990" />
<img width="1919" height="1036" alt="Screenshot 2026-12-02 165023" src="https://github.com/user-attachments/assets/c5698a2b-4768-4638-b765-f3edbff00480" />
<img width="1919" height="1032" alt="Screenshot 2026-12-02 165050" src="https://github.com/user-attachments/assets/742b50fa-3dd8-4044-8432-3e7495e1a724" />
<img width="1919" height="1033" alt="Screenshot 2026-12-02 164505" src="https://github.com/user-attachments/assets/a290ca90-8422-4215-ab63-27c3bba30a71" />









