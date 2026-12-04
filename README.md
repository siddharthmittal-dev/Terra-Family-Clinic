<div align="center">

# Terra Family Clinic

**Appointments, patient records and clinic insights in one workspace.**

A local clinic application where patients can understand their records,<br>
receptionists coordinate visits, and owners review clinic activity.

[The experience](#the-clinic-experience) · [Run locally](#run-locally) · [Architecture](#how-it-works) · [Verification](#verification-and-boundaries)

</div>

---

## The clinic experience

Start with clinic information on the public home page, then scroll to sign in.
Each role opens a workspace with its own record and scheduling permissions.

| Workspace | What you can do |
| --- | --- |
| **Patient** | Manage account appointments, upload records, view original PDFs and ask for cited explanations. |
| **Receptionist** | Coordinate appointments, review aggregate Insights and read explicitly released current notes and prescriptions. Private archived medical records remain restricted. |
| **Owner** | Review all patient records and appointment details, inspect model evaluations and manage internal follow-up tasks. |

**Assistant & records** combines conversation with document access. Select a
record to ask about its written instructions, inspect the supporting page, or ask
about appointments. Proposed booking changes require confirmation. AI-generated
explanations carry a notice and flag unclear instructions for prescriber review.

**Insights** connects current appointment activity with separate model evaluations.
Owners can inspect regression coefficients, daily prediction contributions,
actual-versus-predicted charts and error measures. Individual no-show evaluation
includes receiver operating characteristic (ROC) curves, area under the curve
(AUC), precision-recall curves and calibration.

<details>
<summary><strong>Shared account access</strong></summary>

Registration is closed. The existing local installation has three shared accounts:
`patient@terra.test`, `receptionist@terra.test` and `owner@terra.test`.
Owner maps to the backend `admin` role.

Role buttons fill the email and locally configured password; users still select
**Sign in**. Manually changing the email clears the password. Shortcut passwords
are intentionally included in browser JavaScript, so anyone using this local
presentation app can use those accounts. Keep actual values in the ignored
`frontend/.env.local`, and never publish the generated frontend build with them.

Five approved patient-case PDFs share the Patient account by explicit project
choice. A selected record keeps explanations tied to its case; the shared account
does not provide separate identities or privacy between those five people.
Cloning the repository does not restore accounts or passwords.

See [account access](docs/ACCOUNT-SETUP.txt) for the current sign-in setup.

</details>

## How it works

```mermaid
flowchart TD
    UI[Next.js role workspaces] --> API[FastAPI: sessions and permissions]
    API --> DB[(PostgreSQL: appointments and users)]
    API --> RAG[Permitted document retrieval]
    PDF[PDFs, images and text] --> LOAD[Lazy loading, OCR and recursive chunks]
    LOAD --> EMB[OpenAI embeddings]
    EMB --> IDX[Private and shared document indexes]
    IDX --> RAG
    RAG --> SEARCH[FAISS semantic search and BM25+ fusion]
    SEARCH --> ANSWER[OpenAI answer with checked quotes and page citations]
    ANSWER --> UI
    RAG <--> CACHE[(Redis answer cache)]
    CSV[Approved appointment and calendar CSVs] --> EVAL[Explicit offline validation and backtesting]
    EVAL --> REPORT[Saved evaluation report]
    REPORT --> API
```

Retrieval-augmented generation (RAG) grounds answers in permitted source text.
PDF text extraction uses **pypdfium2**; scanned pages and images use **Tesseract**
optical character recognition (OCR). Recursive chunks use OpenAI embeddings at
512 dimensions. **FAISS** supplies dense semantic search, combined with **BM25+**
lexical search through reciprocal rank fusion. Redis optionally caches repeated
questions with user, prompt, model and index revision in the cache key.

| Layer | Technology and responsibility |
| --- | --- |
| Interface | Next.js, React, TypeScript and Tailwind CSS; role navigation, appointments, records and charts. |
| API | FastAPI, Pydantic and SQLAlchemy; authorization, sessions, scheduling and document access. |
| Persistence | PostgreSQL 16 and Alembic migrations; private document artifacts live in `backend/rag-local/`. |
| Document answers | OpenAI `gpt-5-mini` and `text-embedding-3-small` by default; FAISS, BM25+ and optional Redis caching. |
| Analytics | NumPy and scikit-learn; ordinary least squares (OLS) count forecasts, logistic no-show evaluation and baseline comparisons. |
| Local runtime | Docker Compose runs PostgreSQL, Redis and the Linux API; Node.js runs the frontend. |

The appointment assistant defaults to the local provider. An optional Cloudflare
provider is configurable; document explanations use the OpenAI RAG pipeline.
Training and report regeneration are explicit operator commands, not API-request
side effects.

## Run locally

Use **Docker Desktop with Linux containers**, **Docker Compose** and **Node.js 24**.
The API image supplies Python 3.12, pinned backend dependencies and Tesseract.
The commands below use PowerShell from the repository root unless noted.

### 1. Configure the environment

Create local configuration only when the destination does not already exist:

```powershell
if (!(Test-Path backend/.env)) { Copy-Item .env.example backend/.env }
if (!(Test-Path frontend/.env.local)) { Copy-Item frontend/.env.local.example frontend/.env.local }
```

Set `OPENAI_API_KEY` in `backend/.env` for embeddings and document answers.
OpenAI requests can incur usage charges. Compose supplies the internal database,
Redis and index paths. Keep `ASSISTANT_PROVIDER=local` for the current setup.

In `frontend/.env.local`, retain `NEXT_PUBLIC_API_URL=http://127.0.0.1:8000`. Open the app at `http://127.0.0.1:3000` so the browser session uses a consistent host.
To enable role password autofill, set `NEXT_PUBLIC_PATIENT_PASSWORD`,
`NEXT_PUBLIC_RECEPTIONIST_PASSWORD` and `NEXT_PUBLIC_OWNER_PASSWORD` to the
existing account passwords. Rebuild the frontend after changing these values.
Environment files, private indexes and built assets are Git-ignored.

### 2. Start the database and API

```powershell
docker compose --profile rag build rag-api
docker compose --profile rag up -d db redis
docker compose --profile rag run --rm --no-deps rag-api python -m alembic upgrade head
docker compose --profile rag up -d rag-api
```

These commands migrate the database; they do not provision login accounts.
Existing access requires the local database or a private backup. Account
provisioning on a new installation is a separate operator step.

<details>
<summary><strong>Empty installations: initialize scheduling data</strong></summary>

**The seed truncates application tables. Run it only on an empty installation,
never against an existing clinic database.** It inserts fictional scheduling
fixtures and does not create the three configured shared-account passwords.

```powershell
docker compose --profile rag run --rm --no-deps rag-api python -m app.seed
```

After the intended Patient account has been provisioned, build the shared clinic
library and import the approved case PDFs. These commands use OpenAI embeddings:

```powershell
docker compose --profile rag run --rm --no-deps rag-api python -m app.refresh_clinic_library
docker compose --profile rag run --rm --no-deps rag-api python -m app.import_shared_patient_records data/presentation --email patient@terra.test
docker compose --profile rag restart rag-api
```

The clinic refresh replaces the shared index and preserves patient indexes. The
patient import adds approved case records to the selected account. Review sources
before ingestion; changing the embedding model requires reindexing.

</details>

### 3. Start the frontend

```powershell
Set-Location frontend
npm.cmd ci
npm.cmd run build
npm.cmd start
```

For frontend development, use `npm.cmd run dev` instead of the build/start pair.
Production builds may need network access for the configured Google font.

| Destination | Local address |
| --- | --- |
| Home | http://127.0.0.1:3000/ |
| Sign in | http://127.0.0.1:3000/login#sign-in |
| API health | http://127.0.0.1:8000/health |
| API reference | http://127.0.0.1:8000/docs |

Frontend scripts and published Compose ports bind to loopback. This project is
currently operated on localhost; deployment is outside the current scope.

## Verification and boundaries

From `frontend`:

```powershell
node --test tests/*.test.mjs
npm.cmd run lint
npx.cmd tsc --noEmit
npm.cmd run build
```

Backend tests require a separate PostgreSQL database ending in `_test`. They
truncate and reseed that database. For the default Compose configuration, create
`terra_test` once if it does not already exist:

```powershell
docker compose exec -T db createdb -U terra terra_test
```

Then run from the repository root. Tests and the CSS file they inspect are mounted
because they are excluded from the API image:

```powershell
docker compose --profile rag run --rm --no-deps -v "${PWD}/backend/tests:/app/tests:ro" -v "${PWD}/frontend/app/globals.css:/frontend/app/globals.css:ro" rag-api python -m pytest tests -q --tb=short -p no:cacheprovider
```

To reproduce the bundled CSV evaluation without replacing the displayed report:

```powershell
docker compose --profile rag exec -T rag-api python -m app.check_clinic_csv data/presentation --output /tmp/clinic-evaluation-review.json
```

- **Data provenance:** bundled patient PDFs and training histories are generated
  records. Their results do not establish performance at an operating clinic.
  Approved source PDFs, CSVs and checksums live in `backend/data/presentation/`.
- **Evaluation dates:** the displayed CSV report covers May–October 2026 and a
  November forecast. Current appointment aggregates and the separately trained
  workload scenario represent different populations. Workload artifacts retain
  their seven-day freshness guard and await newer approved history.
- **Prediction limits:** the bundled October individual no-show model
  underperformed its baseline. Independent 90-day retention evaluation needs more
  mature history. OLS bootstrap uncertainty ranges have approximate, unvalidated
  future coverage. See [model status](docs/INSIGHTS-ML-STATUS.txt).
- **Document limits:** PDF, PNG, JPEG and TXT uploads are patient-only, with a
  12 MiB file limit and up to 50 PDF pages. Checked quotes and page citations help
  review answers; generated interpretations still require human judgment.
- **Authentication:** sign-in works with existing accounts; password recovery,
  email verification, multi-factor authentication and login rate limiting remain
  unimplemented. See [known limitations](docs/known-issues.md).

## Project map

| Path | Responsibility |
| --- | --- |
| [`frontend/app`](frontend/app), [`frontend/components`](frontend/components), [`frontend/lib`](frontend/lib) | Pages, interface components and API clients. |
| [`backend/app`](backend/app) | API routes, permissions, document retrieval and model evaluation. |
| [`backend/migrations`](backend/migrations), [`backend/tests`](backend/tests), [`frontend/tests`](frontend/tests) | Schema migrations and automated checks. |
| [`backend/data/presentation`](backend/data/presentation) | Approved patient-case PDFs, appointment/calendar CSVs and source manifest. |
| [`scripts`](scripts) | Development helpers and data-generation tools. |
| [`docs`](docs) | [API contract](docs/api-contract.md), [patient records](docs/PATIENT-DOCUMENTS.md), [RAG operations](docs/DOCUMENT-RAG.md) and [data provenance](docs/DATA-SOURCES.md). |

<details>
<summary><strong>Local data and recovery</strong></summary>

Private uploads, generated retrieval indexes, database volumes, credentials and
local backups are excluded from GitHub. Historical plans and machine-specific
archives are also excluded; a fresh clone contains source files, not the complete
running installation.

The private backup from 27 November 2026 contains a PostgreSQL custom-format dump,
backend configuration and private RAG artifacts. Its restore was verified against
all 12 application tables in a separate database; configuration and index hashes
also matched. Restore instructions are stored beside the ignored backup.

That backup is on the same disk as the project. Separate private backup storage
is needed to protect against drive loss. Backup rotation is not automated.

</details>

Start with the local home page, choose a workspace, and follow a visit from booking
to its records and clinic-level analysis.
