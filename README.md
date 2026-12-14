# AskLedger

**An enterprise knowledge assistant built around RAG, stateful AI workflows, and human oversight.**

AskLedger is an enterprise document intelligence application that turns organizational documents into a conversational knowledge base. Built with FastAPI, LangGraph, Amazon Bedrock, Pinecone, and PostgreSQL, it combines document ingestion, semantic retrieval, conversational memory, guardrails, and human-in-the-loop approvals in a unified application.

The platform also includes AI workflow observability and an automated AWS deployment pipeline using Docker, Amazon ECR, Amazon EC2, and GitHub Actions.

## What it does

- **Document Intelligence** — Upload organizational documents directly to private Amazon S3 using presigned URLs and index their contents for semantic search.
- **Conversational RAG** — Retrieve relevant document chunks from Pinecone and generate context-grounded responses using Amazon Bedrock Nova Lite.
- **Stateful Workflows** — Orchestrate retrieval, generation, guardrail validation, and conversation context through LangGraph.
- **Conversational Memory** — Persist chat history in PostgreSQL and maintain context across follow-up questions.
- **Guardrails** — Apply deterministic input and output checks to configured safety rules.
- **Human-in-the-Loop** — Route selected sensitive requests into an approval queue and persist human review decisions.
- **Audit & Feedback** — Record application events, approval decisions, and user feedback.
- **Observability** — Integrate GlassFlow Rius for AI execution tracing and diagnostics.
- **Operational Dashboard** — Manage documents, conversations, approvals, and application metrics through a browser-based interface.
- **AWS CI/CD** — Build versioned Docker images, publish them to ECR, and deploy to EC2 through GitHub Actions.

## Architecture

```mermaid
flowchart TD
    U[Browser Interface]

    U -->|Upload Request| API[FastAPI]
    API -->|Presigned URL| U
    U -->|Direct Upload| S3[Amazon S3]

    API --> ING[Document Ingestion]
    ING --> S3
    ING --> EMB[Bedrock Titan Embeddings V2]
    EMB --> PC[Pinecone]
    ING --> DB[(PostgreSQL)]

    U -->|Chat Query| API
    API --> LG[LangGraph Workflow]

    LG --> PC
    LG --> DB
    LG --> GR[Guardrails]
    GR --> NOVA[Amazon Bedrock Nova Lite]

    NOVA --> API
    API --> U

    API --> DB
    API -.-> OBS[GlassFlow Rius]
```

## AWS Deployment

```mermaid
flowchart LR
    DEV[Developer] --> GH[GitHub]
    GH --> GA[GitHub Actions]

    GA --> CI[CI Checks]
    CI --> BUILD[Docker Build]
    BUILD --> ECR[Amazon ECR]

    GA --> RUNNER[EC2 Self-hosted Runner]
    ECR --> RUNNER

    RUNNER --> EC2[Amazon EC2]
    EC2 --> APP[AskLedger Container]

    APP --> AWS[Bedrock / S3]
    APP --> PC[Pinecone]
    APP --> DB[PostgreSQL]
```

A push to `main` triggers the deployment workflow. GitHub Actions authenticates through AWS OIDC, builds a Docker image tagged with the commit SHA, and publishes it to ECR. The EC2 self-hosted runner pulls the image and replaces the running application container.

## Technology Stack

| Component | Technologies |
|---|---|
| Backend | Python, FastAPI, Uvicorn |
| Frontend | HTML, CSS, JavaScript |
| Orchestration | LangGraph |
| LLM | Amazon Bedrock – Nova Lite |
| Embeddings | Amazon Titan Text Embeddings V2 |
| Vector Database | Pinecone |
| Database | PostgreSQL |
| Object Storage | Amazon S3 |
| Guardrails & HITL | Custom validation and approval workflows |
| Observability | GlassFlow Rius |
| Containerization | Docker |
| Cloud | AWS EC2, ECR, S3, Bedrock, IAM |
| CI/CD | GitHub Actions, AWS OIDC |

## Project Structure

```text
AskLedger/
├── app/
│   ├── main.py
│   ├── graph.py
│   ├── rag.py
│   ├── vector.py
│   ├── aws.py
│   ├── db.py
│   ├── memory.py
│   ├── guardrails.py
│   ├── observability.py
│   ├── config.py
│   ├── templates/
│   └── static/
├── worker/
│   └── ingest.py
├── infra/
│   └── schema.sql
├── scripts/
│   └── init_db.py
├── docs/
├── .github/
│   └── workflows/
├── Dockerfile
├── requirements.txt
└── .env.example
```

The application separates API handling, graph orchestration, retrieval, vector operations, persistence, memory, guardrails, and observability into independent modules.

## Running it

**Prerequisites:** Python 3.10+, AWS Bedrock access, an S3 bucket, Pinecone account, and PostgreSQL database.

```bash
# Clone repository
git clone https://github.com/rishavranjan808/AskLedger.git
cd AskLedger

# Create virtual environment
python -m venv .venv

# Activate (Windows)
.venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Configure environment
# Create .env using .env.example

# Initialize database
python scripts/init_db.py

# Start application
python -m uvicorn app.main:app --reload
```

Application: `http://127.0.0.1:8000`

### Docker

```bash
docker build -t askledger:local .
docker run --env-file .env -p 8000:8000 askledger:local
```

See `docs/` for infrastructure configuration and deployment details.

## Engineering Notes

- **Retrieval-grounded responses:** Answers are generated using retrieved document context.
- **Persistent conversations:** PostgreSQL stores chat history and application records.
- **Configurable guardrails:** Safety checks are implemented through application-level validation rules.
- **Human review:** Approval decisions are recorded; approved requests are not automatically executed.
- **Deployment:** Commit-based Docker image versioning with GitHub Actions and Amazon ECR.
- **Security scope:** The current implementation uses a demonstration principal and does not provide production authentication or tenant isolation.
- **Deployment scope:** The current EC2 deployment uses container replacement and does not implement zero-downtime rollout or automatic rollback.

