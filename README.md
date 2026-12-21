# Mommy's Little Helper

A web app that gives mothers and their support circle one place to track a baby's feeding, log expressed milk, and record daily routine, with **MiMi**, an AI assistant that answers questions from the baby's own logs.

> **Status:** early development. The design is in [`docs/design.md`](docs/design.md) and the build plan in [`docs/work-items.md`](docs/work-items.md); this README describes the intended structure and will be updated as the code lands.
>
> This is a portfolio project. It runs a cost-reduced Azure deployment in Canada Central (one App Service plan and one PostgreSQL server shared by staging and production) that keeps the full design's structure and security model; see "Cost-reduced deployment" in the design doc for the trade-offs and the path to scale up.

## Features (v1)

- Individual accounts that connect to other users (partner, grandparent, nanny)
- Baby profiles shared by role: owner, caregiver or viewer
- Logging for feeds, pumping sessions, diapers, sleep and other activities
- Milk stash inventory with expiry reminders
- Shared timeline and daily summary
- MiMi, a chat assistant that reads the logs through permission-checked tools
- Installable web app (PWA) with an offline log queue

## Tech stack

| Layer | Choice |
| --- | --- |
| Backend | Django, Django REST Framework, django-allauth |
| Frontend | React, TypeScript, Vite, TanStack Query, Tailwind CSS |
| Database | Azure Database for PostgreSQL (Flexible Server), one database per environment, Entra sign-in only |
| Secrets | Azure Key Vault, accessed through managed identity |
| Hosting | Azure App Service (Linux, Python 3.14): staging and production web apps on one plan |
| AI | Azure OpenAI |
| Email | Azure Communication Services |
| Files | Azure Blob Storage |
| Monitoring | Application Insights and Log Analytics |
| CI/CD | GitHub Actions, deploying to Azure with OpenID Connect |
| Infrastructure | Bicep |
| Python tooling | uv, ruff, pytest |

## Repository layout

```
backend/     Django project: settings in config/, apps accounts, connections, babies, tracking, stash, reminders, mimi
frontend/    React + TypeScript app
infra/       Bicep templates for all Azure resources
docs/        Design documents
.github/workflows/   CI and deployment pipelines
```

## Getting started

### Prerequisites

- Python 3.14 and [uv](https://docs.astral.sh/uv/)
- Node.js 22
- Docker and Docker Compose
- Azure CLI with Bicep (needed to deploy the infrastructure or to test MiMi against a real model)

### Run locally

```bash
# 1. Start Postgres, the Django API and the Vite dev server
docker compose up

# 2. In another terminal, apply migrations and create an admin user
docker compose exec backend python manage.py migrate
docker compose exec backend python manage.py createsuperuser
```

The API runs at http://localhost:8000 and the web app at http://localhost:5173.

Until `docker-compose.yml` exists (work item 1.13), run the backend on its own:

```bash
cd backend
uv sync
uv run python manage.py runserver
```

### Configuration

**This project does not use `.env` files, locally or anywhere else.** Configuration comes from process environment variables, set in one of three places:

| Where | What it supplies |
| --- | --- |
| `docker-compose.yml` | Non-secret local development settings and a throwaway local database |
| Azure App Service settings | Non-secret production and staging settings, plus Key Vault references |
| Azure Key Vault | Every real secret, read through managed identity (in Azure) or your `az login` identity (on your machine) |

Nothing secret is committed to this repository. Locally, MiMi uses a stub model by default (`MIMI_BACKEND=stub`). To test a real model, run the backend on your machine, sign in with `az login`, and point it at a development Key Vault; the code reads secrets with `DefaultAzureCredential`.

| Variable | Purpose |
| --- | --- |
| `DJANGO_SECRET_KEY` | Django signing key (Key Vault in Azure) |
| `DATABASE_URL` | PostgreSQL connection string |
| `DJANGO_ALLOWED_HOSTS` | Comma-separated host names |
| `MIMI_BACKEND` | `stub` for local development, `azure` for a real model |
| `AZURE_OPENAI_ENDPOINT` | Endpoint for the MiMi model |
| `AZURE_OPENAI_DEPLOYMENT` | Model deployment name |
| `KEY_VAULT_URL` | Vault to read secrets from |

Document each new variable in this table when the code starts reading it. The front end needs no build-time settings because it calls `/api/v1/` on its own origin.

### Run the tests

```bash
# Backend
cd backend
uv run pytest
uv run ruff check .
uv run ruff format --check .

# Frontend
cd frontend && npm test
```

### Add a Python dependency

`backend/uv.lock` is the source of truth; App Service installs from a `requirements.txt` generated from it. After adding a package, regenerate the file and commit both (CI fails if they differ):

```bash
cd backend
uv add <package>              # or: uv add --dev <package>
uv export --no-dev --no-emit-project --no-header -o requirements.txt
```

## Deployment

Every deployment goes through GitHub Actions:

1. Pull requests run lint, tests and a migration check (`ci.yml`).
2. A merge to `main` builds the app and deploys it to the staging web app, then runs a health check (`deploy.yml`).
3. After manual approval, it deploys the same build to the production web app and health-checks it.

To roll back, open the last good run of the Deploy workflow in GitHub Actions and choose "Re-run all jobs"; for runs older than 30 days, revert the bad commit on `main`.

Azure resources are defined in `infra/` and deployed by hand with the Azure CLI: `shared.bicep` once, then `main.bicep` once per environment. See the deployment guide in [`docs/design.md`](docs/design.md) for the one-time Azure and GitHub setup.

## Security and privacy

This app handles parent emails, baby routine data and AI chat history.

- All access is checked against per-baby membership; a baby you cannot see returns 404.
- Services authenticate to each other with managed identity, and secrets live in Key Vault.
- Users can export their data and delete their account.
- MiMi is not a medical provider and does not diagnose or advise on medication.

Please report security issues privately to the maintainers rather than opening a public issue.

## Contributing

Work on a branch and open a pull request into `main`. CI must pass before merging. Do not add `.env` files; `.env*` is listed in `.gitignore` as a safeguard.

## License

Not yet chosen. Until a license is added, all rights are reserved.
