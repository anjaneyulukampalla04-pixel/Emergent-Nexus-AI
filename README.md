# Aether Intelligence

Aether Intelligence is a multi-agent AI platform that turns a user's goal into a planned workflow, specialist-agent work, and reviewable deliverables. The application brings software development, research, business intelligence, process automation, security review, and HR evaluation tools into one workspace.

## Project Focus & Philosophy

Aether Intelligence focuses on coordinating specialized AI agents to turn a clearly stated goal into organized work and reviewable outputs. Its design emphasizes visible plans, role-specific steps, context handoffs, saved execution records, and human review where an action has consequences. Generated code and analysis are presented as artifacts to inspect and verify, so people can understand what the system did before relying on the result.

## Key Features

- Breaks a goal into ordered agent steps and passes useful context between agents.
- Shows workflow progress, agent outputs, execution traces, and approval steps.
- Packages software projects and business/research work as downloadable files, including ZIP, PDF, Markdown, JSON, and spreadsheet artifacts.
- Ingests workspace documents into the Knowledge Hub for semantic retrieval and grounded answers.
- Analyzes CSV, Excel, and JSON datasets and creates reports and downloadable outputs.
- Runs approval-gated notifications and HTTPS webhooks.
- Scans authorized source code and dependencies for security risks.
- Evaluates resumes against role requirements while leaving hiring decisions to a person.
- Supports workspaces and roles, Google sign-in, governance controls, audit history, and encrypted integration credentials.
- Offers a workspace-scoped HubSpot connector for explicitly submitted contact creation.
- Validates supported generated project layouts with isolated Python, Vite/TypeScript, Node, Go, Java, and C#/.NET runners.

## Architecture

```mermaid
flowchart LR
    U[User in React dashboard] -->|HTTPS / JSON| API[FastAPI application]
    API --> ORCH[Orchestrator and specialist agents]
    ORCH --> LLM[Configured LLM provider]
    API --> DB[(Application database)]
    API --> KB[(Knowledge store)]
    ORCH --> PKG[Deliverables packager]
    PKG --> ART[Downloadable artifacts]
    API --> Q[Workflow and validation queues]
    Q --> WORK[Workers and isolated validators]
    API --> CRM[Optional HubSpot connector]
```

The local Docker Compose setup starts the browser UI, API, and isolated project-validation services. Generated artifacts and local application data use Compose-managed volumes.

## How Does the Workflow Architecture Work?

### Multi-Agent Execution Sequence

```mermaid
sequenceDiagram
    actor User
    participant UI as React dashboard
    participant API as FastAPI API
    participant DB as Database
    participant Planner as Orchestrator
    participant Agents as Specialist agents
    participant Queue as Worker queue
    participant Validator as Isolated validators
    participant Files as Deliverables

    User->>UI: Submit a goal
    UI->>API: Create workflow for active workspace
    API->>DB: Save workflow and dispatch intent
    API->>Planner: Plan work from goal and agent roster
    Planner->>DB: Save ordered plan
    API-->>UI: Return workflow status and plan
    UI-->>User: Show plan and approval step
    User->>UI: Approve the plan
    UI->>API: Approve workflow
    API->>Queue: Dispatch approved workflow
    Queue->>Agents: Run planned steps in order
    loop Each planned agent step
        Agents->>Agents: Use prior step context when configured
        Agents->>DB: Save result, trace, and checkpoint
    end
    Agents->>Files: Package source or domain deliverables
    opt Software project has a supported layout
        Files->>Queue: Queue matching validation job
        Queue->>Validator: Run supported checks in isolation
        Validator->>DB: Save validation result
        Validator->>Files: Retain validation report
    end
    UI->>API: Refresh workflow and artifact status
    API-->>UI: Return outputs, progress, and download metadata
    UI-->>User: Show results in workflow and Deliverables Center
```

The orchestrator chooses and orders specialist roles from the task description and available roster. Agents work step by step; configured context handoffs pass earlier results forward. Workflow state, traces, and checkpoints are persisted so the interface can show progress and results. For software tasks, Aether packages the generated source and queues matching supported checks; validation runs with fixed toolchains in isolated workers. The Deliverables Center exposes the resulting source archive, reports, and validation status for review and download.

## Quick start with Docker

### Requirements

- Docker Desktop with Docker Compose available.
- An API key for the LLM provider you intend to use.

### Start the application

1. Create the local backend environment file:

   ```bash
   cp backend/.env.example backend/.env
   ```

   On Windows Command Prompt, use `copy backend\.env.example backend\.env`.

2. Add your LLM provider key to `backend/.env`. Keep this file private; it is excluded from Git.

3. From the repository root, start the services:

   ```bash
   docker compose up --build -d
   ```

4. Open the application and API documentation:

   - Dashboard: [http://localhost:5173](http://localhost:5173)
   - API docs: [http://localhost:8000/docs](http://localhost:8000/docs)

Check service status with `docker compose ps`, view logs with `docker compose logs -f`, and stop services with `docker compose down`.

### Run without Docker

Backend:

```bash
cd backend
python -m pip install -r requirements.txt
alembic upgrade head
uvicorn app.main:app --reload --port 8000
```

In a second terminal, start the frontend:

```bash
cd frontend
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173). Configure `backend/.env` before starting the API.

## Main areas

| Area | Route | Purpose |
|---|---|---|
| Dashboard | `/` | Recent work and shortcuts |
| Orchestration | `/orchestration` | Submit a goal, review the plan, follow agent execution |
| Deliverables Center | `/deliverables` | Preview and download outputs and validation reports |
| Knowledge Hub | `/knowledge` | Ingest workspace documents and query retrieved knowledge |
| AgentOps | `/agentops` | Inspect workflow traces and execution details |
| Marketplace | `/marketplace` | Browse specialist-agent templates |
| Enterprise Admin | `/enterprise` | Manage workspaces, roles, governance, providers, and audit history |
| Domain Suite | `/domains` | Use BI, process automation, security, HR, and the HubSpot contact tool |

## Screenshots

The screenshots below show the implemented dashboard areas:

**Dashboard**

![Aether Intelligence dashboard showing recent workflows](docs/images/dashboard.png)

**Orchestration**

![Orchestration workspace with workflow input and agent roster](docs/images/orchestration.png)

**Deliverables Center**

![Deliverables Center interface](docs/images/deliverables.png)

**Knowledge Hub**

![Knowledge Hub document ingestion and retrieval interface](docs/images/knowledge-hub.png)

**Enterprise Admin Console**

![Enterprise workspace and team administration interface](docs/images/enterprise-console.png)

## Verified demo

The corrected Amazon-like shopping MVP is available as a [demo source archive](docs/Amazon-like-shopping-demo-verified.zip). Its buyer/seller flow and verification results are documented in [the generated app validation report](docs/generated-amazon-mvp-validation.md). The archive is a demo application produced through Aether; it does not connect to Amazon or process real payments or shipping.

Repeatable offline demonstrations of business planning, research/Knowledge Hub, BI, automation, security scanning, and HR review are described in [the product-area demo guide](docs/product-area-demo-guide.md). These use fictional inputs and synthetic provider/search responses.

## Tests and builds

Backend tests:

```bash
cd backend
python -m pytest -q
```

Frontend TypeScript check and production build:

```bash
cd frontend
npm run build
```

The HubSpot integration tests mock provider requests and cover workspace authorization, one-use OAuth state, encrypted token storage, contact field allowlisting, and disconnect behavior. They do not contact a live HubSpot account.

## Documentation

- [Architecture details](docs/architecture.md)
- [User manual](docs/user-manual.md)
- [Generated project validation](docs/validation-runner-v1.md)
- [Amazon-like app verification](docs/generated-amazon-mvp-validation.md)
- [Offline product-area demos](docs/product-area-demo-guide.md)
- [HubSpot connector setup](docs/integrations/hubspot.md)
- [Custom agent workflows](docs/custom-agents.md)
- [Risks and mitigations](docs/risks-and-mitigations.md)

## Contributing

Developers are welcome to try Aether, [report a bug or request an improvement](https://github.com/anjaneyulukampalla04-pixel/Emergent-Nexus-AI-/issues), and submit pull requests. Please include a clear reproduction or use case, avoid sharing credentials or real personal data, and run the relevant backend tests or frontend build before opening a pull request.
