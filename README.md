# Incident Response Agent



https://github.com/user-attachments/assets/102d6825-fde0-451a-8be4-44de56675ba0


An AI-assisted incident response system that uses long-term operational memory. It ingests production alerts, finds similar past incidents, recommends remediation steps that worked before, keeps humans in control of every action, and learns from each resolved incident.

The design rests on one idea: an incident response agent should not investigate every outage from scratch. It should remember what happened before, what worked, what failed and what engineers learned.

## Overview

During an incident, engineers spend valuable time searching previous incidents, runbooks, logs and post-mortems. A language model can reason about the current incident, but without organizational memory it cannot know whether the same failure has happened before, what its root cause was, or which fixes worked.

This project combines an LLM-based investigation workflow with long-term incident memory provided by Hindsight:

1. **Alert:** an alert arrives through the API or a webhook (generic or Alertmanager format).
2. **Classification:** the incident is normalized and assigned a severity.
3. **Memory recall:** similar historical incidents, their root causes and their successful and failed fixes are retrieved.
4. **Investigation:** the agent proposes root-cause hypotheses with supporting evidence and a recommended runbook.
5. **Human approval:** an engineer accepts, edits or rejects the recommendation.
6. **Simulated remediation:** approved actions are executed in simulation mode.
7. **Verification and post-mortem:** the outcome is recorded and a post-mortem is generated.
8. **Learning:** the resolved incident is written back to memory for future investigations.

Memory can be switched on and off at runtime to compare investigations with and without historical context.

## Architecture

| Component | Technology | Purpose |
|---|---|---|
| Frontend | Streamlit | Dashboard, simulator, war room, post-mortem and analytics pages |
| Backend | Python, FastAPI | REST API, orchestration and server-sent event streams |
| Validation | Pydantic | Request and response models |
| Language model | Anthropic or Groq, through `backend/llm.py` | Investigation and post-mortem generation |
| Memory | Hindsight | Long-term incident memory |
| Database | SQLite with SQLModel | Incidents, events, actions and audit log |

Backend layout:

- `backend/main.py` creates the FastAPI application, initializes the database and registers the routers.
- `backend/api/` contains the alert, incident, feedback, event, admin, post-mortem and analytics routes.
- `backend/core/` coordinates incident intake, execution, outcomes, severity and event delivery.
- `backend/db/` contains the SQLModel records, database session setup and CRUD helpers.
- `backend/memory/` wraps the memory service.

The backend falls back gracefully when the agent, memory or action integrations are not configured.

## Prerequisites

- Python 3.11 or later
- Optional: Docker Desktop (Linux engine) with Docker Compose
- Optional: credentials for the LLM provider and Hindsight, listed in `backend/.env.example`

## Getting started

### Run locally (PowerShell)

```powershell
cd backend
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
Copy-Item .env.example .env
python -m pip install -r requirements.txt
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

The API is available at `http://localhost:8000`, with interactive documentation at `http://localhost:8000/docs`. The SQLite database is created at `backend/incidents.db` on first start.

To start the console, in a second terminal:

```powershell
cd frontend
python -m pip install -r requirements.txt
streamlit run app.py
```

### Run with Docker Compose

```powershell
docker compose up --build
```

Compose builds and runs the backend only, on port 8000. Incident data is stored in the `backend-data` volume and persists across restarts. `docker compose down --volumes` removes the volume and its data.

### Configuration

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | SQLite connection string |
| `CORS_ORIGINS` | Allowed frontend origins |
| `MEMORY_ENABLED` | Enables or disables memory recall at startup |
| `CRITICAL_SERVICES` | Services treated as critical during severity classification |
| `LLM_PROVIDER`, `LLM_MODEL` | Language model provider and model |
| `ANTHROPIC_API_KEY`, `GROQ_API_KEY` | Provider credentials |
| `HINDSIGHT_URL`, `HINDSIGHT_API_KEY`, `HINDSIGHT_BANK` | Memory service connection |
| `NOVEL_THRESHOLD` | Similarity threshold below which an incident is treated as novel |

Do not commit secrets to the repository.

## Usage

Create the built-in demo incident (a payments database outage) and inspect it:

```powershell
$demo = Invoke-RestMethod -Method Post -Uri http://localhost:8000/alerts/demo
Invoke-RestMethod http://localhost:8000/incidents
Invoke-RestMethod -Method Post -Uri "http://localhost:8000/incidents/$($demo.incident_id)/postmortem"
```

Equivalent `curl` commands:

```sh
curl -X POST http://localhost:8000/alerts/demo
curl http://localhost:8000/analytics
curl -X POST http://localhost:8000/incidents/INC-1001/postmortem
```

## API reference

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/health` | Health and memory status |
| `POST` | `/alerts` | Ingest an alert |
| `POST` | `/alerts/webhook` | Ingest generic or Alertmanager webhook payloads |
| `POST` | `/alerts/demo` | Create the built-in demo incident |
| `GET` | `/incidents` | List incidents; filter by status, service, severity, active and limit |
| `GET` | `/incidents/stats` | Incident statistics |
| `GET` | `/incidents/{id}` | Incident details |
| `GET` | `/incidents/{id}/timeline` | Combined event, action and audit timeline |
| `GET` | `/incidents/{id}/memory-calls` | Memory-related events for the incident |
| `GET` | `/incidents/{id}/similar` | Similar historical incidents |
| `GET` | `/incidents/{id}/events` | Server-sent event stream for one incident |
| `GET` | `/events/stream` | Global server-sent event stream |
| `POST` | `/incidents/{id}/feedback` | Accept, edit or reject a recommendation |
| `POST` | `/incidents/{id}/investigate` | Restart an investigation |
| `POST` | `/incidents/{id}/simulate` | Execute the remediation actions in simulation |
| `POST` | `/incidents/{id}/resolve` | Record the outcome and resolution |
| `GET`, `POST` | `/settings/memory` | Read or change the memory setting |
| `POST` | `/reset` | Delete all incident data and reset the memory setting |
| `GET` | `/audit` | Audit entries; filter by incident and limit |
| `POST` | `/incidents/{id}/postmortem` | Generate a post-mortem from the recorded incident data |
| `GET` | `/analytics` | Statistics, memory usage, time-to-resolve and outcome distributions |

## Testing

```powershell
cd backend
python -m pip install pytest
python -m pytest tests
```

## Safety and scope

All remediation is simulated; the system does not execute actions against real infrastructure. Every recommended action requires explicit human approval, and every step is recorded in the audit log.

## Known limitations

- Scenario routes (`GET /simulate/scenarios`, `POST /simulate/{scenario_id}`) are not implemented; per-incident simulation is available at `POST /incidents/{id}/simulate`.
- The `/assistant` router has no endpoints yet.
- The Docker Compose setup does not include the Streamlit frontend.

## Documentation

The original design document, including the full incident lifecycle and feature tiers, is in [docs/DESIGN.md](docs/DESIGN.md). Further detail is in [FEATURES.md](FEATURES.md) and [DEVELOPMENT_PLAN.md](DEVELOPMENT_PLAN.md).
