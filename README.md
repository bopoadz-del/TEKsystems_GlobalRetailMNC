# The Product # 2 - CEREBRUM RetailOps

RetailOps is a retail operations web app: a FastAPI backend with PostgreSQL 16 + pgvector and a React interface.
It answers questions from uploaded documents with citations, runs a fixed set of retail actions, and gives advisory reorder and supplier figures from recorded outcomes. All data shipped in this repository is demo data or open datasets.

## Status

Checked on 1 January 2027 at commit `49c9bf2`.

- **State: paused.** This is a demo-stage build. Feature development was frozen on 16 July 2026 ([docs/CLOSURE_REPORT.md](docs/CLOSURE_REPORT.md)). The last code change is from 23 July 2026 (a dependency fix). Since then there have only been automatic dependency pull requests, and none of them is merged.
- **CI:** the run for that commit (23 July 2026) passed all six jobs listed under [CI](#ci).
- **Deployment:** the repository has a Render blueprint, and its release notes record checks that passed against a Render deployment on 15 and 16 July 2026. Whether that deployment still runs was not checked on 1 January 2027.
- **Data and integrations:** no real retailer data and no live vendor system is connected.
- **Access:** there is no password login, session or single sign-on. Run it on a private network with demo data. It has not been reviewed for public exposure.

## What works

Each item below has code and tests that run in CI.

- **Document ingestion** through the API: PDF, DOCX, TXT, MD, CSV, XLSX.
- **Hybrid search**: pgvector cosine search and PostgreSQL full-text search, merged with reciprocal rank fusion. Tenant and project filters are applied before the merge.
- **Question routing**: a LangGraph flow with a rule-based reasoner sends each request to document search, to a registered action, or to "unsupported".
- **Seven registered actions** (see [Actions](#actions)), with input checks, permission checks and a stored run record.
- **PDF, DOCX and XLSX generation** on the server.
- **Advisory learning** from verified outcomes only, with fixed formulas and no machine-learning training.
- **One base agent manifest and ten discipline manifests** ("hats") with playbooks and confirmed memory entries.
- **Tenant and project isolation tests** for documents, action records, agent memory and integration runs (`backend/tests/retailops/test_isolation.py`, `test_db_retrieval.py`).
- **Embedding guard**: documents and queries made with different embedding models are rejected instead of mixed.

## What does not work yet, or is not real

- **Integrations are not connected.** By default POS, inventory/WMS, supplier EDI and Power BI return generated fictional data. The first three can read from a generic REST endpoint if you set its address and key, but this has never been tested against a vendor system. Publishing to Power BI is not implemented; only CSV and XLSX export is. SAP, CRM and loyalty, store digital twin and Microsoft Entra ID are stubs. The interface text mentions ServiceNow, but there is no ServiceNow code.
- **Some interface figures are decorative.** In `frontend/src/App.tsx` the "Operational confidence" percentage starts at a fixed 68 and rises with the number of successful runs, and the "Last 8 periods" bar chart uses fixed heights. Neither is a measurement.
- **Upload in the interface is paste-text only.** Uploading files needs the API.
- **Some interface downloads are not real office files.** The outcome report offered as PDF, DOC and XLS is an HTML page saved with another extension. Use the export action in the Actions tab, or `/v1/exports`, for real PDF, DOCX and XLSX.
- **Document questions are not written to the audit table.** Only action runs are.
- **Integration run history is kept in memory** and is lost on restart.
- **Retrieval quality is not proven.** The recorded live check on 15 July 2026 found the expected text for 1 of 3 test questions ([docs/live_fastembed_release_eval.md](docs/live_fastembed_release_eval.md)). The offline report scores 3 of 3, but on a five-document sample and with a test embedder.
- **CI never calls a real language model.** It uses the built-in `fake` provider and the `hash` test embedder.
- The learning tab is read-only. Recording an outcome needs the API: the form in the Actions tab has no field for the outcome data.
- Nothing places orders or chooses suppliers.

## Run locally with Docker

```bash
# From the repository root
docker compose up --build
# App:    http://localhost:8000/
# Health: http://localhost:8000/health
```

Compose uses the `fake` language model provider unless you set `RETAILOPS_LLM_PROVIDER`. It passes only `OLLAMA_API_KEY` to the container and points `OPENAI_BASE_URL` at Ollama. For another provider, add its key to `docker-compose.yml` as an environment variable and change that address. Database migrations run at startup.

A new database has no users or projects, so sign-in fails until you load demo content. The interface is prefilled with the identity that the first of these commands creates:

```bash
docker compose exec app python -m app.retailops.packs.load_retail_core_open_v1 --profile mini
docker compose exec app python -m app.retailops.packs.load_hf_retail_packs --pack all --profile mini
```

To load the fictional Australia Region and Global Region projects as well (this prints their project ids):

```bash
docker compose exec app python -c "
from app.retailops.db import init_engine, session_scope
from app.retailops.fixtures.loader import load_fixtures
init_engine()
with session_scope() as s:
    print(load_fixtures(s))
"
```

## Run locally without Docker

You need Python 3.11 (the version used in CI) and a PostgreSQL 16 server with the pgvector extension available.

```bash
export RETAILOPS_DATABASE_URL="postgresql+psycopg://USER:PASSWORD@localhost:5432/retailops"
pip install -r backend/app/retailops/deploy/requirements.txt
cd backend && uvicorn app.retailops.app_factory:app --host 0.0.0.0 --port 8000
```

Load the demo content with the same `python -m app.retailops.packs...` commands as above, run from `backend/`.

The interface is served only if it has been built (Node 20 is used in CI):

```bash
cd backend/app/retailops/frontend && npm ci && npm run build
```

## Test

```bash
export RETAILOPS_TEST_DATABASE_URL="postgresql+psycopg://USER:PASSWORD@localhost:5432/retailops_test"
pip install -r backend/app/retailops/deploy/requirements.txt pytest pytest-asyncio httpx
cd backend && PYTHONPATH=. pytest tests/retailops -q
```

Use a throwaway database: the test setup downgrades and rebuilds its tables. If the database cannot be reached, database tests are skipped, unless `CI=true` or `RETAILOPS_REQUIRE_DB=1` is set, in which case the run fails.

Against a running server that has the demo packs loaded:

```bash
python scripts/oracle_smoke.py --base-url http://localhost:8000
python scripts/release_gate.py --base-url http://localhost:8000
```

Always pass `--base-url`; the default is a remote address. `python scripts/retrieval_eval.py` needs no server and rewrites `docs/retrieval_eval_report.md`.

### CI

[`.github/workflows/ci.yml`](.github/workflows/ci.yml) runs on pull requests and on pushes to `main`:

| Job | What it does |
| --- | --- |
| Backend unit/contract | Selected tests that need no database |
| Postgres + pgvector integration | The full `tests/retailops` suite; fails if the database is missing |
| Frontend npm ci/lint/build | Installs, lints and builds the interface |
| Docker build + health | Builds the image, starts it on a real database, checks `/health` and the shared API key |
| E2E release oracle (full stack) | Loads the demo data, starts the server, runs `oracle_smoke.py` and `release_gate.py` |
| Retrieval eval report | Runs the small offline search evaluation |

## How a request flows

```
question
  -> classify_request -> reason_retail_request (rule-based plan)
  -> document search   OR   action (resolve -> execute)
  -> answer text
  -> action runs are stored in action_runs
```

The reasoner never runs an action itself. It returns a plan with the route, the recommended action, the reasons and the active hats. `action:<id>` in a question addresses one action directly. Related domains are listed in `reasoning/domain_map.py`.

### Actions

| Action | Purpose |
| --- | --- |
| `retail.generate_operations_brief` | Daily or weekly brief from the project records |
| `retail.analyse_inventory_risk` | Check stock data for stockout, overstock, slow stock and anomalies |
| `retail.check_promotion_compliance` | Check a promotion against project rules |
| `retail.record_verified_outcome` | Store a verified outcome; needs permission and `confirm: true` |
| `retail.get_learning_summary` | Read the advisory learning summary |
| `retail.recommend_reorder_parameters` | Suggest a reorder point; advisory |
| `retail.export_document` | Build a PDF, DOCX or XLSX, returned as base64 |

### Learning

Four fixed-formula modules cover demand and reorder, supplier fulfilment, promotion effect and store exceptions. Events are stored in `retail_learning_events` and the results in `retail_learning_profiles`. Confidence is low below 3 samples, medium from 3 to 7 and high from 8. Only a high-confidence profile can change the reorder point used in the inventory analysis, and the output shows both values.

### Discipline hats

`backend/app/retailops/agents/manifests/` holds one base file and ten hats. A hat lists its triggers, allowed actions, formulas, standards and procedures. The main hat limits which actions a keyword match can pick. A hat can be switched off for one question with `disabled_agents`. Saving memory needs confirmation, a declared key, and no key names that look like secrets or personal data.

## API

All `/v1` routes except the two `/v1/packs` status routes need the headers `X-User-Id`, `X-Tenant-Id` and `X-Project-Id`, which must match a stored user and project. If `RETAILOPS_API_KEY` is set on the server, `X-API-Key` is needed too.

| Route | Purpose |
| --- | --- |
| `GET /health` | Service and database state |
| `POST /v1/ask` | Ask a question; returns answer, citations and plan |
| `GET /v1/actions`, `GET /v1/actions/{id}`, `POST /v1/actions/{id}/execute` | List, inspect and run actions |
| `GET, POST /v1/documents` | List and add documents (`text` or `content_base64`) |
| `POST /v1/exports` | Download a PDF, DOCX or XLSX |
| `GET /v1/agents`, `GET /v1/agents/{id}`, `GET, POST /v1/agents/memory` | Hats and confirmed memory |
| `GET /v1/learning/summary`, `GET /v1/learning/profiles` | Advisory learning |
| `GET /v1/integrations`, `/v1/integrations/{id}`, `/v1/integrations/{id}/runs` | Connector cards and run history |
| `POST /v1/integrations/{id}/test`, `/v1/integrations/{id}/sync` | Test or sync a connector |
| `GET /v1/audit`, `GET /v1/overview` | Action runs and project overview |
| `GET /v1/packs/retail_core_open_v1`, `GET /v1/packs/hf_retail` | State of the loaded content packs |

Example, after loading the regional demo projects (replace `<PID>` with a printed project id):

```bash
H='-H X-User-Id:u_ops_manager -H X-Tenant-Id:retail -H X-Project-Id:<PID> -H Content-Type:application/json'

curl -s $H -d '{"question":"What is the escalation process for a stock discrepancy?"}' \
  localhost:8000/v1/ask

curl -s $H -d '{"arguments":{"sku":"BEV-2201","store":"Riyadh Olaya","current_reorder_point":20}}' \
  localhost:8000/v1/actions/retail.recommend_reorder_parameters/execute

curl -s $H -d '{"format":"xlsx","document_kind":"inventory_risk"}' \
  localhost:8000/v1/exports -o inventory-risk.xlsx
```

Export kinds: `operations_brief`, `inventory_risk`, `learning_summary`, `custom`.

## Configuration

Names only. Keep values in the environment or a secret store.

| Variable | Use |
| --- | --- |
| `RETAILOPS_DATABASE_URL` (or `DATABASE_URL`) | PostgreSQL connection |
| `RETAILOPS_EMBED_BACKEND` | `fastembed` (default, `BAAI/bge-small-en-v1.5`, 384 dimensions) or `hash` for tests |
| `RETAILOPS_LLM_PROVIDER` | `auto` (default), `openai`, `ollama`, `azure` or `fake` |
| `RETAILOPS_LLM_MODEL`, `OPENAI_BASE_URL`, `OPENAI_API_KEY`, `OLLAMA_API_KEY`, `AZURE_OPENAI_*` | Provider settings |
| `RETAILOPS_API_KEY` | Optional shared key for `/v1` routes |
| `RETAILOPS_ENV`, `RETAILOPS_CORS_ORIGINS` | Production mode and allowed browser origins |
| `RETAILOPS_POS_BASE_URL`, `RETAILOPS_WMS_BASE_URL`, `RETAILOPS_EDI_BASE_URL` and the matching `_API_KEY` names | Optional REST endpoints for three connectors |
| `RETAILOPS_SKIP_MIGRATIONS` | Skip migrations at startup (used by tests) |

With `auto` and no provider key, the app uses the `fake` provider, which builds the answer from the retrieved excerpts. If you select `openai`, `ollama` or `azure` without its key, questions return an error instead. The Render blueprint selects `openai`.

## Demo data and open data

- `backend/app/retailops/fixtures/demo/`: fictional inventory, incidents, supplier notices, promotions and outcomes.
- `packs/retail_core_open_v1`: FDA, OSHA and FTC guidance text, plus samples of two public sales datasets.
- `packs/retail_cx_policies_v1`, `retail_ops_sops_v1`, `promo_leaflet_rag_v1`, `retail_ecom_rag_eval_v1`: small samples from public Hugging Face datasets.

With `--profile mini` the loaders use files committed here. With `--profile full` they download the larger sources. Each pack has a `LICENSES.md`. This repository has no licence file of its own.

## Layout

```
backend/app/retailops/     application package
  api.py, app_factory.py   routes and app setup
  orchestrator.py          LangGraph flow
  reasoning/               rule-based planner
  kit/                     action contract and retail actions
  learning/                advisory calculations
  agents/                  hat manifests and memory
  integrations/            mock and stub connectors
  packs/, fixtures/        open data loaders and demo data
  frontend/                React interface
  migrations/              Alembic migrations
  deploy/                  Dockerfile and requirements
backend/tests/retailops/   tests
scripts/                   smoke, release and evaluation scripts
docs/                      dated release records and guardrails
```

The files in `docs/` are records from July 2026. They describe the state on their own dates. Deployment notes are in [RENDER.md](RENDER.md).

## Relation to other projects

[docs/CEREBRUM_BUILD_PROOF.md](docs/CEREBRUM_BUILD_PROOF.md) records that the first version of this package came from CerebrumDev.ai. The action contract and retail kit are now a local copy under `backend/app/retailops/kit/`, so the app does not need CerebrumDev.ai or Cerebrum-Blocks to run.
