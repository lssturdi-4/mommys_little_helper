# Mommy's Little Helper: design map

Last updated 2026-12-20. Stack: Django, React, Azure PostgreSQL, Azure Key Vault, Azure App Service, GitHub Actions. Region: Canada Central.

This project is built as a software developer portfolio piece on an Azure for Students subscription, so it runs a cost-reduced version of the full design. The section "Cost-reduced deployment" lists every place the two differ and how to scale up. Everything else in this document applies to both.

## Overview

Mommy's Little Helper is one shared place where a mother and her support circle log a baby's feeding, the mother's expressed milk, and the baby's daily routine, with an AI assistant, MiMi, that answers questions from that data. This map covers the full stack: Django API, React front end, Azure PostgreSQL, Key Vault, App Service hosting, and the extra Azure services v1 needs.

**Who uses it**

- Primary caregiver (usually the mother): owns the baby profile, controls who can see and edit it.
- Support circle: partner, grandparent, nanny, daycare. Each gets a role-limited view.
- Optional later: lactation consultant or pediatrician with read-only access.

**v1 scope**

- Accounts, baby profiles, and user-to-user connections with per-baby permissions.
- Logging: feeds (breast, bottle, solids), pumping sessions, milk stash inventory, diapers, sleep, other activities.
- Timeline and daily summary shared across connected users.
- MiMi: chat assistant grounded in the baby's logged data.

**Not in v1:** native mobile apps (build the web app as a PWA first), payments, clinician portals, device integrations.

## System architecture

One App Service runs the Django API and serves the React build, so v1 has a single deploy and a single origin with no CORS to manage.

```mermaid
flowchart LR
    B["Browser or phone<br/>React app, PWA"] -->|HTTPS| APP
    subgraph APP["Azure App Service (Linux)"]
        D["Django + DRF API<br/>auth, permissions, logging"]
        M["MiMi module<br/>builds context, calls model"]
        R["React build (static)<br/>served by WhiteNoise"]
    end
    APP --> PG["Azure PostgreSQL<br/>Flexible Server, backups"]
    APP --> KV["Azure Key Vault<br/>secrets and signing keys"]
    APP --> BL["Blob Storage<br/>exports and baby photos"]
    APP --> AI["Azure OpenAI<br/>model behind MiMi"]
    APP --> CS["Communication Services<br/>invite and reminder email"]
    APP --- W["Background worker<br/>same code, scheduled jobs"]
    MON["Application Insights + Log Analytics<br/>watch every component"] -.- APP
```

Browsers reach App Service over HTTPS. Django talks to PostgreSQL, Key Vault, Blob Storage, Azure OpenAI and Communication Services using the app's managed identity, so no service passwords live in config. A scheduled worker runs the same codebase for reminders and summaries. When traffic or team size justifies it, move the React build to Static Web Apps behind Front Door.

The staging and production apps are two separate web apps on one App Service plan, each with its own managed identity and its own database on a shared PostgreSQL server (see "Cost-reduced deployment").

## Cost-reduced deployment

The full design assumes a funded team: separate resource groups, a Premium plan with a production slot, a PostgreSQL server per environment, and private endpoints. That costs several times what a portfolio project on student credit can carry. The cost-reduced deployment keeps the same structure and security model at roughly a quarter of the cost, about US$30 a month (estimate; check the Azure pricing calculator for Canada Central).

| Full design | Cost-reduced deployment | What is kept |
| --- | --- | --- |
| A resource group per environment | One resource group, `rg-mlh` | Bicep parameter files still define each environment separately |
| A Premium v3 plan per environment, with a `staging` slot on production | One Basic B1 Linux plan running two web apps, `app-mlh-staging` and `app-mlh-prod` | Deploy to staging, health check, manual approval, deploy to production |
| Rollback by slot swap | Rollback by redeploying the last good build | A practiced, documented rollback |
| A PostgreSQL server per environment | One Burstable B1ms server (32 GB) with two databases, `mlh_staging` and `mlh_prod` | Each app has its own managed identity and database role; staging cannot read production data |
| GitHub deploys with an Entra app registration holding Contributor on each resource group | GitHub deploys with one user-assigned managed identity per environment, each holding Website Contributor on its own web app only | No stored cloud passwords; tighter scope than the full design |
| Private endpoints and VNet integration before real data | Public endpoints with firewall rules, TLS required and Entra-only sign-in; private networking is in the Bicep behind a switch that is off | The network hardening is written and can be turned on |
| Separate everyday and owner accounts | One account (a student subscription allows only one) | Accepted exception; MFA is on |

**Region.** Canada Central: the student subscription's region policy refused PostgreSQL in West US 3, and Canada Central offers App Service, PostgreSQL Flexible Server and Azure OpenAI to this subscription. All resources live there. Azure OpenAI uses a Global Standard deployment, which may process prompts in any Azure region; state this in the privacy policy.

**Keeping cost down**

- Stop the PostgreSQL server when not working on the project. Compute stops billing; storage does not. Azure starts a stopped server again after 7 days.
- Check the subscription's Free services page; B1ms with 32 GB of storage may be covered for part of each month.
- Keep the resource-group budget alert on.

**Scaling up to the full design.** Because every resource is in Bicep, moving to a pay-as-you-go subscription or to the full design is a parameter change and a redeploy: separate resource groups, a Premium v3 plan with a `staging` slot, a second PostgreSQL server, and the private networking switch turned on. Do this before the app holds real user data.

## Azure services map

Beyond App Service, PostgreSQL and Key Vault, v1 also needs Azure OpenAI for MiMi, Communication Services for email, Blob Storage, and Application Insights; networking hardening and caching can follow.

| Service | Used for | When | Note |
| --- | --- | --- | --- |
| App Service (Linux) | Runs Django with gunicorn and serves the React build | v1 | One Basic B1 plan hosting the staging and production web apps; Python 3.14 runtime |
| Database for PostgreSQL, Flexible Server | All app data | v1 | One Burstable B1ms server with a database per environment; automated backups and point-in-time restore; Entra authentication only, no passwords |
| Key Vault | Django SECRET_KEY, third-party keys, web-push signing keys | v1 | Role-based access; App Service reads secrets through Key Vault references and its managed identity |
| Managed identity (Microsoft Entra) | Passwordless access from the app to every service here, and GitHub's login to Azure | v1 | No cost. User-assigned: one per web app, one per GitHub environment |
| Azure OpenAI | The model behind MiMi | v1 | Global Standard deployment; built-in content filtering |
| Communication Services (Email) | Invites, verification, password reset, reminders | v1 | Needs a verified sending domain |
| Blob Storage | Data exports, baby photos, static media | v1 | Private container; short-lived signed URLs |
| Application Insights + Log Analytics | Logs, traces, alerts | v1 | Scrub PII from logs before they leave the app |
| Virtual network + private endpoints | Keeps PostgreSQL, Key Vault and Storage off the public internet | Before real user data | Written in Bicep behind a switch that is off in the cost-reduced deployment; B1 supports VNet integration |
| WebJobs or Container Apps jobs | Reminders, daily summaries, milk-expiry alerts | v1 or v1.1 | Same Django codebase as a management command on a schedule |
| Front Door + WAF | Custom domain, global CDN, web application firewall | Later | v1 can use an App Service custom domain with a managed certificate |
| Cache for Redis | Caching, rate limits, job queue broker | Later | Add when jobs or MiMi rate limiting outgrow the database |
| AI Content Safety | Extra guardrails on MiMi input and output | Later | Add if MiMi usage grows beyond closed beta |
| Static Web Apps | Hosts the React build separately | Later | Only if you split the front end from the API |

On sign-in: Django's own auth is enough for v1. Azure AD B2C no longer accepts new customers, so if you later want social login or a managed identity provider, look at Microsoft Entra External ID.

## Data model

The baby profile is the permission boundary: every log row carries a baby_id, and a membership row decides which users may read or write it. The one exception is the milk stash, which belongs to the mother and is shared to caregivers through that same membership.

| Table | Key fields | Notes |
| --- | --- | --- |
| User | id, email, password hash, display name, timezone | Django custom user model from day one; email as the login |
| Connection | requester, addressee, status (pending, accepted, blocked) | The user-to-user link; accepting it lets either side invite the other to a baby |
| Baby | id, name, birth date, timezone, photo | Created by one user, who becomes its owner |
| BabyMembership | baby, user, role (owner, caregiver, viewer), permission flags | Where access is decided; flags cover logging, viewing milk stash, using MiMi |
| Feed | baby, logged by, type (breast, bottle, solid), start, end, amount ml, side, notes | Bottle feeds can point to a MilkBag so the stash decrements |
| PumpSession | mother, start, duration, volume per side, notes | Optionally creates MilkBag rows |
| MilkBag | mother, volume ml, pumped at, storage (fridge, freezer), expires at, status | Status: available, used, discarded; expiry drives reminders |
| Diaper | baby, logged by, time, kind (wet, dirty, both), notes | |
| Sleep | baby, logged by, start, end, notes | |
| Activity | baby, logged by, kind, time, duration, notes | Tummy time, bath, outings, and a free-text kind |
| Reminder | user, baby, rule, next fire time, channel | Feeds due, milk expiring, pump schedule |
| MiMiConversation, MiMiMessage | user, baby (optional), role, content, timestamp, model | Kept per user; a user can delete their history |
| AuditLog | actor, action, target, timestamp | Written on membership changes, exports, and deletions |

**Conventions**

- UUID primary keys and timestamptz columns stored in UTC; show times in the baby's timezone.
- Amounts stored as integer millilitres; convert to ounces in the UI.
- Log tables use a soft-delete column so edits and undo sync cleanly between caregivers.
- Index each log table on (baby, start time descending); the timeline view reads it constantly.
- Check constraints: end time not before start time, volumes above zero.

## Accounts, connections and permissions

Each person has their own account; a baby is shared by connecting accounts and then granting a role on that baby, so access is always explicit and revocable.

**How sharing works**

1. A mother signs up, verifies her email, and creates a baby profile. She becomes its owner.
2. She invites someone by email. An existing user receives a connection request; a new user receives a single-use invite link that expires after 7 days.
3. When the invitee accepts, the two accounts are connected.
4. The owner grants a role on a specific baby. Connection alone gives no access to any baby.
5. The owner can change a role or remove a member at any time; the change applies on the next request and is written to the audit log.

**Roles**

| Role | Log entries | View history | See milk stash | Use MiMi | Manage members |
| --- | --- | --- | --- | --- | --- |
| Owner | Yes | Yes | Yes | Yes | Yes |
| Caregiver | Yes | Yes | Yes, if the owner allows | Yes | No |
| Viewer | No | Yes | No | No | No |

The milk stash belongs to the mother who pumped it, so only she can edit its contents; caregivers with access can mark a bag used when they feed from it.

**Implementation notes**

- Use Django session authentication with CSRF protection. React and Django share one origin, so no token juggling is needed (this changes if you add native mobile apps; see "Mobile app option").
- Use django-allauth for email verification, password reset and, later, MFA.
- Enforce access in one place: a DRF permission class plus a queryset helper that returns only babies the user is a member of. A request for a baby the user cannot see returns 404, not 403.
- Rate-limit login, invite and password-reset endpoints.
- Test the permission matrix automatically, including one test per role per endpoint.

## MiMi AI assistant

MiMi is a chat assistant inside the app that answers from the baby's own logged data through tool calls, acts only with the asking user's permissions, and is not a medical provider.

**How a message is handled**

1. The React chat sends the message to a Django endpoint; Django checks the user's membership and MiMi permission for the chosen baby.
2. Django builds a short context: the baby's age, today's summary, and the last 7 days in aggregate form. It does not paste raw history.
3. Django calls Azure OpenAI with the system prompt, context and chat history, plus a list of tools.
4. The model calls tools when it needs detail. Each tool runs as the requesting user through the same permission layer as the REST API.
5. The reply streams back to the browser and the exchange is saved.

**Tools for v1**

| Tool | Does | Access |
| --- | --- | --- |
| get_feeds, get_diapers, get_sleep | Returns entries for a date range | Read |
| get_daily_summary | Totals and gaps for a day or week | Read |
| get_milk_stash | Bags on hand, volumes, expiry dates | Read; stash permission needed |
| log_feed, log_diaper, log_sleep | Creates an entry from a spoken-style message | Write; MiMi shows the entry and waits for a tap to confirm |

**Guardrails**

- MiMi describes patterns and answers questions about the logs; it does not diagnose, recommend medication or doses, or replace a pediatrician.
- For warning signs a parent describes, such as fever in a newborn, very few wet diapers, or trouble breathing, MiMi tells them to call their pediatrician or emergency services now. Have a pediatric or lactation professional review this wording before launch.
- Cap tokens per message and messages per user per day, and summarize old turns to control cost.
- Log model calls with token counts but not message text in Application Insights.
- Azure OpenAI does not use customer prompts to train models; confirm the current terms before launch and state this in the privacy policy.

**Technical notes**

- Streaming needs an ASGI server (Uvicorn workers under gunicorn) and server-sent events, not plain WSGI.
- Keep the model deployment name and prompt version in settings so you can change them without a code release.
- Build a small evaluation set (30 to 50 questions with expected tool calls) and run it on every prompt or model change.

## Security, privacy and compliance

The app stores parent emails, a baby's feeding and health-adjacent routine, photos and AI chat history, so treat all of it as sensitive and collect only what a feature needs.

**Legal posture (confirm with counsel before launch; this is not legal advice)**

- A consumer tracking app is usually not covered by HIPAA, but health-app rules still apply: the FTC Health Breach Notification Rule and state consumer health data laws such as Washington's My Health My Data Act.
- Require users to be 18 or older at sign-up. Baby data is entered by parents, so COPPA's under-13 rules should not apply to accounts, but have counsel confirm.
- Publish a privacy policy, terms of service, and a plain statement that MiMi is not medical advice.

**Technical controls**

- Transport and sessions: HTTPS only, HSTS, secure and HttpOnly cookies, CSRF protection.
- Passwords: Argon2 hashing, email verification, breached-password check, optional MFA after v1.
- Secrets: everything in Key Vault; none in the repo, app settings or the React bundle. No `.env` files anywhere in the build: settings come from process environment variables (compose file locally, App Service settings in Azure) and secrets are read from Key Vault with `DefaultAzureCredential`. List `.env*` in `.gitignore` as a safeguard.
- Network: private endpoints for PostgreSQL, Key Vault and Storage before real user data is stored. Until then (cost-reduced deployment), public endpoints are limited by firewall rules, TLS is required, Storage refuses shared-key access, and PostgreSQL accepts Entra sign-in only.
- Access: managed identity for services; Azure role-based access with least privilege; no shared admin accounts.
- At rest: Azure encrypts PostgreSQL and Storage by default; add customer-managed keys only if a customer or regulator requires it.
- Data handling: scrub emails and baby names from logs; keep production data out of dev and staging.
- Auditing: AuditLog table for membership changes, exports and deletions.
- Supply chain: Dependabot, secret scanning, and pinned dependencies in GitHub.

**User rights**

- Export all of a user's data as a file in Blob Storage, delivered by a time-limited link.
- Delete account: remove personal data, remove the user from shared babies, and delete a baby's data when its owner deletes it. Document how long backups retain deleted data.

**Region:** keep all resources in one region. The cost-reduced deployment uses Canada Central (see "Cost-reduced deployment"). For a launch with real users, choose one US region that offers both Azure OpenAI and Flexible Server zone redundancy, on a pay-as-you-go subscription.

## API and frontend structure

A versioned REST API built with Django REST Framework serves a React and TypeScript single-page app, and the app is designed for one-handed logging at 3 a.m. on a weak connection.

**Repository layout**

- backend/: Django project (settings package `config`) with apps accounts, connections, babies, tracking (feeds, diapers, sleep, activities), stash (pump sessions, milk bags), reminders, mimi. Python 3.14; dependencies managed with uv (`pyproject.toml`, `uv.lock`), with a generated `requirements.txt` for App Service.
- frontend/: Vite, React, TypeScript, React Router, TanStack Query, Tailwind CSS.
- infra/: Bicep templates for every Azure resource.
- .github/workflows/: build, test and deploy pipelines.

**API surface (under /api/v1/)**

| Area | Endpoints | Notes |
| --- | --- | --- |
| Auth | signup, login, logout, verify email, reset password | Session cookie plus CSRF |
| Connections | list, invite, accept, decline, remove | Invite by email or link |
| Babies | CRUD, plus /babies/{id}/members/ | Membership changes are audited |
| Logs | /babies/{id}/feeds/, diapers/, sleep/, activities/ | Same list, create, edit, delete shape; filter by date range |
| Timeline | /babies/{id}/timeline/ and /babies/{id}/summary/ | Merged log feed and daily totals |
| Stash | /pump-sessions/, /milk-bags/ | Scoped to the mother, shared by membership |
| Reminders | CRUD | |
| MiMi | /mimi/conversations/ and a streaming messages endpoint | Server-sent events |
| Account | /me/export/, delete /me/ | Data export and account deletion |
| Health | /healthz | Returns 200 after a database check; used by deployment health checks (outside /api/v1/) |

**Frontend**

- Screens: Today (one-tap log buttons and a running feed timer), Timeline, Milk stash, Baby and sharing, MiMi chat, Settings.
- Installable PWA with a service worker; log entries made offline are queued and sent when the connection returns.
- The client generates each entry's UUID, so a retried request is idempotent and cannot create duplicates.
- Use optimistic updates so a tap feels instant; poll or use short refetch intervals so a partner's entries appear within seconds. Add real-time push only if that feels too slow.
- Large tap targets, dark mode, and no required typing for common logs.
- No build-time configuration: the web app calls /api/v1/ on its own origin, so there is nothing to put in a Vite env file.

## Environments, CI/CD and cost

Run three environments, deploy from GitHub Actions with no stored cloud credentials, and define every resource in Bicep so staging and production match.

| Environment | Where | Data |
| --- | --- | --- |
| Local | Docker Compose with Postgres, Django and the Vite dev server; settings from the compose file, secrets from Key Vault via `az login` | Seed data only |
| Staging | Web app `app-mlh-staging` on the shared plan; database `mlh_staging` on the shared server | Fake data only |
| Production | Web app `app-mlh-prod` on the shared plan; database `mlh_prod` on the shared server; backups on | Real user data (only after scaling up to the full design) |

All Azure resources live in resource group `rg-mlh` and are defined in `infra/`. `shared.bicep` deploys what both environments use once: the App Service plan, PostgreSQL server, Log Analytics workspace and Azure OpenAI account, and refers to the existing Communication Services resource. `main.bicep` deploys one environment's own resources (web app, managed identities, database, Key Vault, Storage account, Application Insights) and runs once per parameter file, `staging.bicepparam` and `production.bicepparam`.

**Pipeline**

1. On each pull request: lint, run pytest and the front-end tests, check migrations, check that `requirements.txt` matches `uv.lock`, scan dependencies.
2. On merge to main: build the React app and package it with the Django code.
3. Deploy to the staging web app, then run a health check.
4. After a manual approval, deploy the same package to the production web app and run a health check.

GitHub Actions signs in to Azure through OpenID Connect federation with a user-assigned managed identity per environment, so no Azure secret is stored in GitHub. Migrations run when the app starts. Rolling back means running an older build against a database the newer build already migrated, so write migrations the previous app version still works with: add columns first, remove them a release later.

Without a slot, a production deploy restarts the app, so expect a short interruption during each release. The full design's slot swap removes it.

**Operations**

- Alerts on error rate, response time, database CPU and storage, and Azure OpenAI spend.
- Do a test restore of a PostgreSQL backup before launch and again each quarter.
- Keep a short runbook: rollback by redeploying the last good build, rotating a secret in Key Vault, restoring the database.

**Cost**

The cost-reduced deployment runs at roughly US$30 a month: about half for the B1 App Service plan, the rest mostly PostgreSQL compute and storage. Key Vault, Storage, Application Insights and Azure OpenAI cost little at development volumes, and MiMi's token caps are the control on Azure OpenAI. Price the full design in the Azure pricing calculator before scaling up; its fixed costs come from the Premium plans, a second PostgreSQL server and private endpoints. Check whether Microsoft for Startups offers Azure credits for Sturdy Software.

## GitHub deployment guide

Every deployment goes through GitHub Actions: a workflow is a YAML file in `.github/workflows/` that says when to run and which steps to take. Two files cover this project: `ci.yml` tests every pull request, and `deploy.yml` builds and deploys after a merge to main.

**Five safety layers**

1. Branch protection on main: changes need a pull request and passing checks (Settings, Branches).
2. CI tests, so broken code cannot merge.
3. Staging first, then a manual approval before production (GitHub Environments with a required reviewer).
4. A health check after each deploy, so a bad release is caught on staging before it reaches production, and a practiced rollback.
5. No stored cloud passwords: GitHub logs in to Azure with OpenID Connect.

Branch protection and environment approval rules on a private repository may need a paid GitHub plan; check yours. On a public repository, which suits a portfolio project, they are free.

Use a dedicated repository for the app. Workflows only run from `.github/workflows/` at a repository's root, so a project in a subfolder of another repo complicates everything.

**`.github/workflows/ci.yml`**

```yaml
name: CI

on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  backend:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: backend
    services:
      postgres:
        image: postgres:18
        env:
          POSTGRES_PASSWORD: postgres
          POSTGRES_DB: mlh_test
        ports: ['5432:5432']
        options: >-
          --health-cmd pg_isready --health-interval 10s
          --health-timeout 5s --health-retries 5
    env:
      DATABASE_URL: postgres://postgres:postgres@localhost:5432/mlh_test
      DJANGO_SECRET_KEY: ci-only-not-a-real-secret
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v6
        with:
          enable-cache: true
          cache-dependency-glob: backend/uv.lock
      - run: uv sync --locked
      - name: requirements.txt matches uv.lock
        run: |
          uv export --locked --no-dev --no-emit-project --no-header -o /tmp/requirements.txt
          diff /tmp/requirements.txt requirements.txt
      - run: uv run ruff check .
      - run: uv run ruff format --check .
      - run: uv run python manage.py makemigrations --check --dry-run
      - run: uv run pytest

  frontend:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: frontend
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
          cache-dependency-path: frontend/package-lock.json
      - run: npm ci
      - run: npm run lint
      - run: npm test -- --run
      - run: npm run build
```

The test database uses a throwaway password because it exists only inside the CI run; the deployed apps use Entra sign-in. The variable names `DATABASE_URL` and `DJANGO_SECRET_KEY` assume your Django settings read them; adjust to your code. The `makemigrations --check` step fails the build if a model changed without a migration. The `requirements.txt` check fails if a dependency was added with `uv add` but the export was not re-run; generate the committed file with the same command (`uv export --no-dev --no-emit-project --no-header -o requirements.txt`) so the two compare equal.

**`.github/workflows/deploy.yml`**

```yaml
name: Deploy

on:
  push:
    branches: [main]

permissions:
  id-token: write   # lets GitHub request the Azure login token
  contents: read

concurrency:
  group: deploy
  cancel-in-progress: false   # never cut a deploy off halfway

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
          cache-dependency-path: frontend/package-lock.json
      - run: npm ci && npm run build
        working-directory: frontend
      - run: cp -r frontend/dist backend/frontend_dist
      - uses: actions/upload-artifact@v4
        with:
          name: app
          path: backend
          include-hidden-files: true

  deploy-staging:
    needs: build
    runs-on: ubuntu-latest
    environment: staging
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: app
          path: app
      - uses: azure/login@v2
        with:
          client-id: ${{ vars.AZURE_CLIENT_ID }}
          tenant-id: ${{ vars.AZURE_TENANT_ID }}
          subscription-id: ${{ vars.AZURE_SUBSCRIPTION_ID }}
      - uses: azure/webapps-deploy@v3
        with:
          app-name: ${{ vars.APP_NAME }}
          package: app
      - name: Health check
        run: |
          curl --fail --retry 10 --retry-delay 15 --retry-all-errors \
            https://${{ vars.APP_HOST }}/healthz

  deploy-production:
    needs: deploy-staging
    runs-on: ubuntu-latest
    environment: production   # pauses here until you approve
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: app
          path: app
      - uses: azure/login@v2
        with:
          client-id: ${{ vars.AZURE_CLIENT_ID }}
          tenant-id: ${{ vars.AZURE_TENANT_ID }}
          subscription-id: ${{ vars.AZURE_SUBSCRIPTION_ID }}
      - uses: azure/webapps-deploy@v3
        with:
          app-name: ${{ vars.APP_NAME }}
          package: app
      - name: Health check
        run: |
          curl --fail --retry 10 --retry-delay 15 --retry-all-errors \
            https://${{ vars.APP_HOST }}/healthz
```

Both deploy jobs read the same variable names; GitHub fills them from the job's environment, so `vars.APP_NAME` is the staging app in one job and the production app in the other. None of these values is a secret: with OpenID Connect there is no password to protect, so they are stored as variables.

**One-time setup, in order**

1. Add a `/healthz` view in Django that returns 200 after checking the database connection. Both health checks depend on it.
2. Deploy the Bicep in `infra/`. For each environment it creates a user-assigned managed identity for GitHub (`id-mlh-github-staging`, `id-mlh-github-prod`) with a federated credential for subject `repo:YOUR_USER/YOUR_REPO:environment:staging` or `:environment:production`, and gives it Website Contributor on its own web app only. A managed identity is used instead of an Entra app registration because it lives in your resource group and Bicep can create it; university tenants often block app registrations.
3. In GitHub, Settings, Secrets and variables, Actions: add repository variables `AZURE_TENANT_ID` and `AZURE_SUBSCRIPTION_ID`.
4. Create the `staging` and `production` Environments. In each, add environment variables `AZURE_CLIENT_ID` (the client ID of that environment's GitHub identity), `APP_NAME` and `APP_HOST` (the web app's default host name, from `az webapp show --query defaultHostName`). Add yourself as required reviewer on `production`.
5. The Bicep also configures each web app: startup command running `python manage.py migrate --noinput` and then gunicorn, `SCM_DO_BUILD_DURING_DEPLOYMENT=true` so Azure installs the Python packages from `requirements.txt`, and the `/healthz` health check path.
6. Turn on branch protection for main, requiring the backend and frontend checks.
7. Practice with a trivial change on staging, then production, then practice a rollback, before trusting the pipeline.

**Rollback:** in GitHub, open Actions, the Deploy workflow, and the last run that deployed a good version, then choose "Re-run all jobs". It rebuilds that commit and deploys it to staging and, after your approval, production. GitHub allows re-runs for 30 days; for an older version, revert the bad commit on main and let the pipeline deploy the revert.

**Cautions**

- Rollback runs an older build against a database the newer build already migrated, so migrations must stay compatible with the previous app version.
- Running migrations at startup is fine on one instance. With several instances, move migrations into a separate pre-deploy step.
- Once PostgreSQL is behind private endpoints, a GitHub-hosted runner cannot reach it; that is why migrations run from the app itself.
- Staging and production share one App Service plan and one PostgreSQL server, so heavy load on staging slows production, and stopping the server to save money takes both down.

## Mobile app option (Capacitor)

Capacitor puts the built React app inside a native iOS or Android shell that shows it in a web view, so one codebase serves the web and both stores.

**What happens**

1. Add Capacitor to `frontend/`. It generates an Xcode project (`ios/`) and an Android Studio project (`android/`).
2. Run `npm run build`, then `npx cap sync`, to copy the built files into both native projects.
3. Open each project in Xcode or Android Studio, set the icon, splash screen and name, and sign with your developer certificate.
4. Upload the signed build to App Store Connect or Play Console and pass the stores' review.
5. Resubmit after web changes; live-update services exist but add complexity.

**What it requires**

- An Apple Developer account (about $99 a year) and a Mac with Xcode, or a cloud Mac build service, for iOS.
- A Google Play developer account (about $25 once). Confirm both fees on the stores' sites.
- Store listings: screenshots, a privacy policy URL, Apple's privacy labels and Google's data safety form.
- Native plugins for push notifications (APNs on iOS, FCM on Android) and other device features.

**Design consequences**

- The wrapped app loads its files from the phone and calls the API by full URL, so it is cross-origin. Add CORS and token-based authentication for mobile clients, because session cookies are unreliable in a web view.
- Apple may reject a thin website wrapper; native push, offline logging and haptics help.
- Apple generally requires its in-app purchase system for digital subscriptions, which affects the $2.99 monthly tier. Check the current terms. Apple also requires in-app account deletion, which this design includes.

**Recommendation:** ship the PWA first, build the API so token authentication can be added later, and add Capacitor once the web app works and billing is decided.

## Build roadmap and open questions

Build in four phases and do not start the next until the gate before it passes; the phases are ordered, not dated, so add dates once you know your weekly build time.

```mermaid
flowchart LR
    P1["1 Foundation<br/>Bicep infrastructure<br/>CI/CD pipeline<br/>App skeletons<br/>Sign-up and login"] --> G1{{"Gate: sign-up and login on staging"}}
    G1 --> P2["2 Core logging<br/>Baby profiles<br/>Feeds, diapers, sleep<br/>Timeline and summary<br/>Offline queue"]
    P2 --> G2{{"Gate: two users share one baby end to end"}}
    G2 --> P3["3 Sharing, stash<br/>Connections and roles<br/>Pumping and milk bags<br/>Reminders<br/>Private networking"]
    P3 --> G3{{"Gate: role tests pass and private network"}}
    G3 --> P4["4 MiMi and beta<br/>MiMi read tools<br/>Guardrail review<br/>Evaluation set<br/>Closed beta"]
    P4 --> G4{{"Gate: eval set passes and restore tested"}}
```

**Open questions**

- Mobile apps: the pre-seed deck pitches an iOS and Android beta. Decide whether the installable PWA satisfies that, or whether to wrap this React code with Capacitor for the app stores (see "Mobile app option").
- Pricing: the deck lists a free tier, $2.99 per month and a $19.99 one-time purchase. Decide which features are gated, and whether billing goes through Stripe or the app stores; this adds subscription tables and webhooks to the data model.
- Milk stash default: should caregivers see the stash by default, or only when the mother turns it on?
- MiMi writes: ship v1 with read-only MiMi, or include confirm-to-log from day one?
- Data retention: how long backups keep deleted data, and how long MiMi chat history is stored.
- Counsel review: who reviews the privacy policy and the MiMi medical disclaimer before the beta?
