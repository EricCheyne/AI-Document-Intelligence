# AI Document Intelligence Platform

An end-to-end AI-powered document understanding system built with FastAPI, Next.js, and PostgreSQL (pgvector).

Upload documents → extract text → chunk → embed → store vectors → semantic search → chat with citations.

---

## 🚀 Overview

AI Document Intelligence Platform allows users to:

- Upload PDF, DOCX, and TXT files
- Extract and process document text
- Generate embeddings for semantic search
- Store vectors in PostgreSQL using pgvector
- Ask natural language questions about documents
- Receive AI-generated answers with source citations
- Support multi-user isolation
- Rate limit AI usage
- Track audit logs

This project demonstrates:

- Retrieval-Augmented Generation (RAG)
- Vector databases
- Clean service separation
- Production-style backend architecture
- Dockerized infrastructure
- Full-stack integration

---

## 🧠 Architecture

Frontend (Next.js)
        ↓
FastAPI Backend
        ↓
Document Parsing → Chunking → Embeddings
        ↓
Postgres + pgvector
        ↓
Semantic Retrieval
        ↓
LLM Response with Context + Citations

---

## 🏗 Tech Stack

### Frontend
- Next.js (App Router)
- Tailwind CSS

### Backend
- FastAPI
- Uvicorn
- Python 3.11+

### AI
- OpenAI (Embeddings + Chat Completion)

### Database
- PostgreSQL 16
- pgvector extension

### Infrastructure
- Docker Compose

---

## 📁 Project Structure


ai-doc-intel/
apps/
web/ # Next.js frontend
api/ # FastAPI backend
infra/
docker-compose.yml
postgres/
init.sql
docs/
architecture.md
.env.example
README.md


---

## ⚙️ Setup Instructions

### 1️⃣ Clone the repository

```bash
git clone <your-repo-url>
cd ai-doc-intel
2️⃣ Start PostgreSQL with pgvector
docker compose -f infra/docker-compose.yml up -d
3️⃣ Configure Environment Variables

Copy .env.example to .env and update:

POSTGRES_DB=docintel
POSTGRES_USER=docintel
POSTGRES_PASSWORD=docintel
POSTGRES_HOST=localhost
POSTGRES_PORT=5432

OPENAI_API_KEY=your_key_here
4️⃣ Run Backend (FastAPI)
cd apps/api
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload --port 8000

API available at:

http://localhost:8000
5️⃣ Run Frontend (Next.js)
cd apps/web
npm install
npm run dev

Frontend available at:

http://localhost:3000
🔄 Workflow
Upload Document

POST /documents/upload

Extract text

Create document record

Chunk + embed

Store in pgvector

Ask Question

POST /chat

Embed question

Vector similarity search

Retrieve top chunks

Send context to LLM

Return answer + citations

🧩 Database Schema
documents

id (UUID)

user_id (TEXT)

filename (TEXT)

created_at (TIMESTAMPTZ)

chunks

id (UUID)

document_id (UUID)

chunk_index (INT)

content (TEXT)

embedding (vector)

created_at (TIMESTAMPTZ)

📊 Key Features

Semantic vector search

Context-aware AI responses

Citation-backed answers

Multi-user isolation

Rate limiting

Audit logging

Dockerized infrastructure

🔐 Security Considerations

User-scoped document access

API rate limiting

Input validation

Environment-based secrets management

📈 Future Improvements

OCR pipeline for scanned PDFs

Role-based access control (RBAC)

Hybrid keyword + vector search

Streaming AI responses

Evaluation framework for retrieval accuracy

Caching layer (Redis)

Deployment to AWS / GCP / Azure

🧪 Testing Strategy

Unit tests for parsing and chunking

Integration tests for retrieval pipeline

End-to-end test for upload → chat flow

📚 Why This Project Matters

This project demonstrates practical understanding of:

AI system design

Retrieval-Augmented Generation (RAG)

Vector databases

Backend service design

API contracts

Production thinking

It is structured to reflect how real-world AI document systems operate in fintech, legal-tech, and enterprise SaaS environments.

🧑‍💻 Author

Eric

📄 License

MIT