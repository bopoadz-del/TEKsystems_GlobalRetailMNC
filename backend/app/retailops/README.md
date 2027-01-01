# RetailOps application package

This folder is the RetailOps application: API, orchestration, actions, learning, integrations, demo data and interface.

Status, setup, tests, configuration and API routes are described once, in the [main README](../../../README.md). Deployment notes are in [RENDER.md](../../../RENDER.md).

## Where things are

| Path | Content |
| --- | --- |
| `app_factory.py` | Creates the FastAPI app, runs migrations at startup, serves the built interface |
| `api.py` | `/v1` routes and lookup of the user, tenant and project headers |
| `orchestrator.py`, `reasoning/` | Request flow and rule-based planner |
| `retrieval.py`, `embeddings.py`, `embedding_guard.py`, `ingestion.py` | Document parsing, embeddings and hybrid search |
| `kit/` | Local copy of the action contract and the retail actions |
| `learning/` | Advisory calculations from verified outcomes |
| `agents/` | Base agent, ten discipline hats, confirmed memory |
| `integrations/` | Connectors: by default four return generated demo data and four are stubs; none is connected to a vendor system |
| `packs/`, `fixtures/` | Open data loaders and fictional demo data |
| `exports/` | PDF, DOCX and XLSX generation |
| `migrations/`, `models.py`, `db.py` | Database schema and access |
| `frontend/` | React interface |
| `deploy/` | Dockerfile, requirements and copies of the deployment files |

Tests are in `backend/tests/retailops/`.
