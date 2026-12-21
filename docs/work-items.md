# Mommy's Little Helper: work items

Work through the phases in order. Do not start a phase until the gate before it passes. Items tagged **[SEC]** are security work; they are part of the build, not a separate pass at the end.

How to use this file: tick the box when an item is done and tested. Each phase ends with a gate; every gate item must be ticked.

This project runs the cost-reduced deployment described in `docs/design.md` ("Cost-reduced deployment"): one resource group, one App Service plan running a staging and a production web app, and one PostgreSQL server with a database per environment, all in Canada Central. Items below are written for that deployment.

---

## Phase 0: Decisions and accounts

- [x] **0.1** Create a dedicated private GitHub repository. Add the README, put the design doc in `docs/design.md`, and list `.env*` in `.gitignore`.
- [x] **0.2** Set up the Azure subscription with a budget and cost alerts. Check whether Microsoft for Startups credits apply.
- [x] **0.3** Choose one US Azure region that offers Azure OpenAI and PostgreSQL Flexible Server. Confirm Azure OpenAI access and model quota now, since approvals can take time.
- [x] **0.4** Decide the open questions from the design doc: PWA only or Capacitor later, pricing and billing provider, milk stash default visibility, read-only or confirm-to-log MiMi, data retention periods.
- [x] **0.5** Register a domain and plan the email sending domain (SPF, DKIM and DMARC records).
- [x] **0.6** [SEC] Turn on multi-factor authentication for every Azure and GitHub account involved. No shared accounts.
- [x] **0.7** [SEC] In GitHub, enable secret scanning with push protection, Dependabot alerts and security updates, and require two-factor authentication.
- [x] **0.8** [SEC] Use Azure role-based access with least privilege. Keep a separate everyday account from the one with owner rights. *Accepted exception: the Azure for Students subscription allows one account; MFA is on.*

**Gate 0:** repo exists, Azure budget alert is on, region chosen, open questions answered, MFA on everywhere.

---

## Phase 1: Foundation

### Infrastructure (Bicep, in `infra/`)

- [ ] **1.1** Use one resource group, `rg-mlh`, for both environments, with its budget alert on. Remove hand-built resources that Bicep will own; keep `email-mlh`.
- [ ] **1.2** Write Bicep in Canada Central. `shared.bicep`: Basic B1 Linux App Service plan, PostgreSQL Flexible Server (Burstable B1ms, 32 GB), Log Analytics workspace, Azure OpenAI account. `main.bicep`, run once per environment with `staging.bicepparam` and `production.bicepparam`: web app (Python 3.14), database, Key Vault, Storage account, Application Insights. Include the private networking from 3.13 behind a parameter that defaults to off.
- [ ] **1.3** Create a user-assigned managed identity per web app and its role assignments: Key Vault Secrets User on its environment's vault, Storage Blob Data Contributor on its environment's storage account, and a PostgreSQL role with rights on its own database only (created with `pgaadauth_create_principal` as the Entra admin). Set `AZURE_CLIENT_ID` on each app so `DefaultAzureCredential` picks its identity.
- [ ] **1.4** [SEC] Key Vault: use role-based access, turn on soft delete and purge protection, and send its audit logs to Log Analytics.
- [ ] **1.5** [SEC] PostgreSQL: require TLS, use Entra authentication only (password sign-in off), turn on automated backups and point-in-time restore, and allow only Azure services through the firewall until private networking is on.
- [ ] **1.6** [SEC] Storage: disable public blob access and shared-key access, require TLS 1.2, use private containers only.
- [ ] **1.7** Deploy `shared.bicep`, then staging from `main.bicep`, check it works, then deploy production from the same template.

### Application skeletons

- [ ] **1.8** Create the Django project. Make the custom user model (email as login) before running any other migration.
- [ ] **1.9** Read all settings from process environment variables and read secrets from Key Vault with `DefaultAzureCredential`. No `.env` files.
- [ ] **1.10** [SEC] Production settings: `DEBUG` off, `ALLOWED_HOSTS` set, HTTPS redirect, HSTS, secure and HttpOnly cookies, CSRF on. Run `python manage.py check --deploy` and fix every warning.
- [ ] **1.11** Add the `/healthz` view with a database check.
- [ ] **1.12** Create the React, TypeScript, Vite and Tailwind app with lint and test tooling. Serve the build from Django with WhiteNoise.
- [ ] **1.13** Write `docker-compose.yml` for local development (Postgres, backend, frontend) with a stub MiMi backend.

### CI/CD (GitHub Actions)

- [ ] **1.14** Add `ci.yml`: backend lint (ruff), tests, migration check and a check that `requirements.txt` matches `uv.lock`; front-end lint, tests and build.
- [ ] **1.15** In Bicep, create a user-assigned managed identity for GitHub per environment, with a federated credential for that GitHub environment (`repo:USER/REPO:environment:staging` or `:production`). Give each Website Contributor on its own web app only.
- [ ] **1.16** Add `deploy.yml`. Create the GitHub Environments with their variables (`AZURE_CLIENT_ID`, `APP_NAME`, `APP_HOST`) and make yourself required reviewer on `production`.
- [ ] **1.17** Turn on branch protection for `main`: pull request required, `backend` and `frontend` checks required, no force pushes.
- [ ] **1.18** [SEC] Add to CI: `pip-audit`, `npm audit`, CodeQL code scanning, and a step that fails if any `.env` file is committed.
- [ ] **1.19** Turn on Dependabot version updates for Python, npm and GitHub Actions.
- [ ] **1.20** Make a trivial change and run it through staging and production. Practice a rollback by re-running the last good deploy, and write the steps in the runbook.

### Accounts and authentication

- [ ] **1.21** Add django-allauth: email verification, password reset, login and logout.
- [ ] **1.22** [SEC] Hash passwords with Argon2. Enforce Django's password validators and a minimum length. Add a breached-password check.
- [ ] **1.23** Set up Azure Communication Services email with the verified sending domain.
- [ ] **1.24** [SEC] Rate-limit login, sign-up and password-reset endpoints. Return the same message whether or not an email has an account.
- [ ] **1.25** [SEC] Set session cookie lifetime and flags, and CSRF settings for the React client.
- [ ] **1.26** [SEC] Create the AuditLog model and a helper for writing to it.
- [ ] **1.27** Sign-up screen with an "I am 18 or older" confirmation and recorded acceptance of the terms.
- [ ] **1.28** [SEC] Configure logging so emails, names and tokens never reach logs. Connect Application Insights.

**Gate 1:** a new user signs up, verifies email and logs in on staging; CI passes; a production deploy works end to end and a rollback has been practiced; `check --deploy` is clean; secret scanning is on.

---

## Phase 2: Core logging

### Permissions first

- [ ] **2.1** Models for Baby and BabyMembership. Creating a baby makes the creator its owner.
- [ ] **2.2** [SEC] Build the access layer before any log endpoint: a DRF permission class and a queryset helper that returns only babies the user belongs to. A baby the user cannot see returns 404.
- [ ] **2.3** [SEC] Write the test scaffold for the role-by-endpoint matrix now, and add to it with every new endpoint.

### Logs

- [ ] **2.4** Models for Feed, Diaper, Sleep and Activity: UUID keys set by the client, UTC timestamps, soft delete, check constraints, an index on baby and start time.
- [ ] **2.5** REST endpoints with serializers, date-range filters and pagination.
- [ ] **2.6** [SEC] Validate every input: field lengths, allowed choices, volumes above zero, end time not before start. Reject unknown fields.
- [ ] **2.7** Timeline and daily summary endpoints.

### Front end

- [ ] **2.8** Today screen with one-tap log buttons and a running feed timer. Timeline screen.
- [ ] **2.9** PWA manifest and service worker. Offline queue that retries safely, using the client-generated IDs.
- [ ] **2.10** [SEC] Add a Content Security Policy and the other security headers (django-csp or equivalent). No inline scripts. Check that the React app still loads.
- [ ] **2.11** [SEC] Keep tokens and personal data out of localStorage and out of the service worker cache.

### Testing

- [ ] **2.12** [SEC] Tests that user A cannot read, edit or delete user B's baby data on every endpoint (insecure direct object reference tests).
- [ ] **2.13** Deploy to staging and log a full day of test data from a phone.

**Gate 2:** one user logs feeds, diapers and sleep from a phone, including offline; the permission tests pass for every endpoint built so far; the CSP is active with no console errors.

---

## Phase 3: Sharing, milk stash and reminders

### Connections and roles

- [ ] **3.1** Connection model and invite flow: single-use invite tokens stored hashed, expiring after 7 days.
- [ ] **3.2** Invite and connection emails through Communication Services.
- [ ] **3.3** [SEC] Invites cannot be used to find out who has an account; rate-limit invites per user; an invite grants no access until accepted.
- [ ] **3.4** Endpoints for roles and permission flags; only owners manage members.
- [ ] **3.5** [SEC] Write AuditLog entries for invites, accepts, role changes, removals, exports and deletions. Removal takes effect on the next request.

### Milk stash

- [ ] **3.6** Models for PumpSession and MilkBag with expiry; link a bottle feed to a bag so the stash decrements.
- [ ] **3.7** [SEC] Stash permissions: only the mother edits contents; caregivers see it only if allowed and can mark bags used.

### Reminders and background jobs

- [ ] **3.8** Reminder model and a management command for due reminders. Run it as a scheduled WebJob or Container Apps job.
- [ ] **3.9** Email and web-push reminders. Generate the push signing keys and keep them in Key Vault.

### Front end

- [ ] **3.10** Screens for sharing and roles, milk stash, reminders and settings.

### Privacy and data rights

- [ ] **3.11** [SEC] Data export: build the file, store it in Blob Storage, deliver by a time-limited link, delete it after a short period.
- [ ] **3.12** [SEC] Account deletion and baby deletion, with tests that the data is gone and that other members lose access. Write down how long backups keep deleted data.

### Network hardening

- [ ] **3.13** [SEC] Turn on the private networking parameter: virtual network, App Service VNet integration, private endpoints for PostgreSQL, Key Vault and Storage, and public network access disabled. Private endpoints add a monthly cost each; for the portfolio deployment, turn it on to prove it works, then decide whether to keep it on. It must be on before the app holds real user data.
- [ ] **3.14** [SEC] After this change, confirm the app starts, runs migrations at startup, and passes health checks in both environments. Turning it off again must leave both working.
- [ ] **3.15** [SEC] Complete the permission matrix tests: every role against every endpoint.
- [ ] **3.16** Set alerts for error rate, response time, database CPU and storage.
- [ ] **3.17** [SEC] Review Microsoft Defender for Cloud recommendations and fix the high-severity ones.

**Gate 3:** two real accounts share one baby end to end; the full role matrix passes; export and deletion work; private networking has been turned on with public access disabled and passed health checks; first internal security review is done and its findings fixed.

---

## Phase 4: MiMi and beta

### MiMi

- [ ] **4.1** Create the Azure OpenAI deployment. Put the model name, prompt version and token limits in settings.
- [ ] **4.2** Define a model-client interface with a stub for local development and an Azure implementation.
- [ ] **4.3** Build the read tools: feeds, diapers, sleep, daily summary and milk stash. Each runs as the requesting user through the same permission layer as the API.
- [ ] **4.4** Build the context builder: baby age, today's summary and a seven-day aggregate. No raw history dumps.
- [ ] **4.5** Streaming endpoint with server-sent events. Switch to an ASGI server (Uvicorn workers under gunicorn).
- [ ] **4.6** Write the system prompt with its limits: no diagnosis, no medication or doses, and a clear "call your pediatrician or emergency services" response for warning signs. Version the prompt.
- [ ] **4.7** [SEC] Prompt-injection defenses: treat notes and log text as untrusted data; the server, not the model, chooses the baby and user for every tool call; no tool can change permissions, members or delete data.
- [ ] **4.8** [SEC] If you add write tools, require an explicit confirmation tap before anything is saved.
- [ ] **4.9** [SEC] Limit tokens per message and messages per user per day; add an Azure OpenAI spend alert.
- [ ] **4.10** [SEC] Log token counts and tool names but not message text. Let users delete their MiMi history.
- [ ] **4.11** Chat screen in the React app.
- [ ] **4.12** Build the evaluation set (30 to 50 questions with expected tool calls), including adversarial cases: prompt injection in a note, a request for another baby's data, medication questions, emergency symptoms. Run it on every prompt or model change.
- [ ] **4.13** Have a pediatric or lactation professional review the MiMi warning wording and the disclaimers.

### Pre-launch security and compliance

- [ ] **4.14** [SEC] Run a dynamic scan (OWASP ZAP baseline) against staging and fix findings. Consider a paid external penetration test before a public launch.
- [ ] **4.15** [SEC] Write an incident response plan: who is called, how to revoke access and rotate secrets, how breach notification works under the FTC Health Breach Notification Rule and state laws.
- [ ] **4.16** [SEC] Do a PostgreSQL restore drill into a scratch server and confirm the data.
- [ ] **4.17** [SEC] Rotate every secret once as a rehearsal and write the runbook.
- [ ] **4.18** Publish the privacy policy and terms of service, with the MiMi medical disclaimer. Have counsel review them.
- [ ] **4.19** Write the runbook: rollback by re-running the last good deploy, rotate a secret in Key Vault, restore the database.
- [ ] **4.20** Basic load test on staging with realistic logging and MiMi traffic.

### Closed beta

A beta with real users needs the full design first: see "Scale up to the full design" under Later.

- [ ] **4.21** Invite a small group of real users. Watch errors, alerts and MiMi cost daily for the first week.
- [ ] **4.22** Collect feedback, fix the top issues and re-run the evaluation set and security scans.

**Gate 4:** evaluation set passes, injection cases fail safely, pediatric review done, restore drill and secret rotation done, scans clean, legal documents published, beta running with alerts on.

---

## Ongoing security routine

- [ ] Weekly: review and merge Dependabot updates; check Defender for Cloud and Application Insights alerts.
- [ ] Monthly: review the audit log for unusual membership changes or exports; check Key Vault access logs.
- [ ] Quarterly: restore test, access review (who has Azure and GitHub access), secret rotation, re-run the dynamic scan.
- [ ] After any incident: write down what happened and what changed.

## Later (not v1)

- [ ] Scale up to the full design before any real user data: pay-as-you-go subscription in a US region, separate resource groups, a Premium v3 plan with a `staging` slot and slot-swap deploys, a PostgreSQL server per environment, private networking on, separate everyday and owner accounts.

- [ ] Capacitor wrapper for the app stores, with CORS and token authentication for mobile clients.
- [ ] Billing and subscription tables, once the provider is chosen.
- [ ] Front Door with a web application firewall and a custom domain.
- [ ] Azure Cache for Redis for rate limits and background jobs.
- [ ] Azure AI Content Safety on MiMi input and output.
- [ ] Multi-factor authentication for user accounts.
- [ ] Clinician read-only access.
