# Aether Intelligence

Aether Intelligence is a multi-agent AI platform that turns a user's goal into a planned workflow and reviewable deliverables. It includes specialized agents for software development, business intelligence, research, AgentOps, security, and HR tasks.

## Platform Features

- Natural-language task submission and orchestration into ordered specialist-agent steps.
- Agent-to-agent context handoff, execution traces, and human approval gates for consequential actions.
- Software, business, and research workflows with downloadable deliverables such as source archives, reports, PDFs, Markdown, and JSON.
- Knowledge Hub document ingestion and semantic retrieval for grounding agent responses in workspace material.
- Business data analysis for uploaded CSV, Excel, and JSON datasets, with generated reports and downloadable artifacts.
- Approval-gated process automation with in-app notifications and HTTPS webhooks.
- Static code and dependency risk scans, plus human-reviewed recruitment and HR evaluation workflows.
- Workspace-aware accounts and roles, Google sign-in, encrypted application secrets, governance settings, and audit history.
- Isolated generated-project validation for supported Python, JavaScript/TypeScript, Node, Go, Java, and C# project layouts.
- Docker-based local and production configurations, Kubernetes manifests, and Google Cloud infrastructure definitions.

## Quick Start

### 1. Configure the backend

```bash
cp backend/.env.example backend/.env
```

Set an LLM provider key in `backend/.env` to run AI tasks. Keep credentials out of source control.

### 2. Start the backend

```bash
cd backend
pip install -r requirements.txt
alembic upgrade head
uvicorn app.main:app --reload --port 8000
```

The API documentation is available at `http://localhost:8000/docs`.

### 3. Start the frontend

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`.

### 4. Start with Docker Compose

Create `backend/.env` from the example, configure the required provider and database values, then run:

```bash
docker compose up --build
```

For the PostgreSQL, Redis, Prometheus, and Grafana stack, configure the production environment values described in `docker-compose.prod.yml`, then run:

```bash
docker compose -f docker-compose.prod.yml up --build -d
```

## Main UI Areas

- **Dashboard** (`/`) — Overview, tasks, and recent workflows.
- **Orchestration** (`/orchestration`) — Submit goals, inspect the agent plan and execution, and review approval steps.
- **Deliverables Center** (`/deliverables`) — Browse, preview, and download generated artifacts and validation reports.
- **Knowledge Hub** (`/knowledge`) — Add documents and query workspace knowledge.
- **AgentOps** (`/agentops`) — Inspect workflow traces and execution details.
- **Agent Marketplace** (`/marketplace`) — Browse available specialist-agent templates.
- **Enterprise Admin** (`/enterprise`) — Manage workspaces, team roles, governance settings, providers, and audit history.
- **Domain Suite** (`/domains`) — Use business intelligence, automation, security scanning, and HR tools.

## Verification Commands

### Backend

```bash
cd backend
python -m pytest
```

### Frontend production build

```bash
cd frontend
npm run build
```

## Further Documentation

- Architecture diagrams: [docs/architecture.md](docs/architecture.md)
- Generated project validation: [docs/validation-runner-v1.md](docs/validation-runner-v1.md)
- LLM provider failover: [docs/llm-failover-architecture.md](docs/llm-failover-architecture.md)
- Custom agent workflow: [docs/custom-agents.md](docs/custom-agents.md)
- User and operations manual: [docs/user-manual.md](docs/user-manual.md)
- Risks and mitigations: [docs/risks-and-mitigations.md](docs/risks-and-mitigations.md)
- Infrastructure definitions: `infra/k8s/`, `infra/terraform/`, and `infra/gcp/`
