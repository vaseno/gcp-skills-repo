# GCP Skills Library — Copilot Instructions

You are working in a GCP-based codebase. Follow all rules below when generating,
suggesting, or reviewing code. These rules are non-negotiable for `required` skills.

---

## How to use these instructions

Rules are grouped by category. Each rule links to its full skill file in
`.github/skills/` for detailed examples. When a rule is marked **[REQUIRED]**,
never generate code that violates it — offer a compliant alternative instead.
When marked **[RECOMMENDED]**, apply by default and explain any deviation.

---

## 1. Naming conventions

> Full reference: `.github/skills/naming/resources.md`

**GCP resource names** follow `{env}-{team}-{descriptor}` in lowercase kebab-case (max 63 chars).

| Resource | Pattern | Example |
|---|---|---|
| Cloud Run service | `{env}-{descriptor}` | `prod-order-api` |
| GCS bucket | `{env}-{team}-{purpose}` | `prod-payments-receipts` |
| Pub/Sub topic | `{env}.{team}.{event}` | `prod.payments.order-completed` |
| Secret Manager | `{env}/{team}/{name}` | `prod/payments/stripe-key` |
| GKE cluster | `{env}-{team}-gke` | `prod-data-gke` |

> Full reference: `.github/skills/naming/terraform.md`

**Terraform identifiers**: `snake_case` for resources and variables, `kebab-case` for module
directory names. Always pin module sources to a git tag — never use an unpinned branch.

> Full reference: `.github/skills/naming/python.md`

**Python**: PEP 8 throughout. `snake_case` functions, `PascalCase` classes,
`UPPER_SNAKE_CASE` constants, `_underscore` prefix for private helpers.
GCP client instances suffixed with `_client` (e.g. `pubsub_client`).

---

## 2. Security [REQUIRED]

> Full reference: `.github/skills/security/iam.md`

**IAM — least privilege**:
- NEVER assign `roles/owner`, `roles/editor`, or `roles/viewer` at project level.
- Use predefined or custom roles scoped to the specific resource.
- One dedicated service account per workload — never share across services.
- GKE pods must use Workload Identity — never mount service account key files.

> Full reference: `.github/skills/security/secrets.md`

**No hardcoded secrets**:
- Credentials, API keys, passwords, and connection strings MUST come from Secret Manager.
- Never place secret values in source code, Terraform `.tf` files, `.env` files committed
  to the repo, Dockerfiles, or CI/CD environment variable definitions in plain text.
- Fetch at runtime via the Secret Manager SDK or Cloud Run secret env binding.

> Full reference: `.github/skills/security/network.md`

**VPC & network**:
- All services must deploy into a named VPC — never the `default` VPC.
- No public IPs on Cloud SQL, VMs, or GKE nodes. External traffic via Load Balancer only.
- Cloud Armor security policy required on all external HTTP(S) load balancers.

---

## 3. Code style

> Full reference: `.github/skills/style/terraform.md`

**Terraform [REQUIRED]**:
- All files must pass `terraform fmt -check`.
- No hardcoded `project`, `region`, or `zone` values — always use `var.project_id`, `var.region`.
- Every `variable` block must have `type` and `description`.
- Every resource that supports labels must include: `env`, `team`, `managed-by = "terraform"`.
- Every `output` must have a `description`.

> Full reference: `.github/skills/style/python.md`

**Python [RECOMMENDED]**:
- Format with Black (line length 100). Type hints on all public functions.
- Use `google-cloud-logging` for structured logs — never `print()`.
- Environment config via `pydantic-settings` `BaseSettings` — never raw `os.environ` access
  scattered through business logic.

---

## 4. Architecture patterns

> Full reference: `.github/skills/architecture/compute.md`

**Compute tier selection [RECOMMENDED]**:
- Stateless HTTP → Cloud Run
- Event-triggered, duration < 10 min → Cloud Functions (2nd gen)
- Stateful / long-running / sidecars → GKE Autopilot
- Never suggest App Engine, bare Compute Engine VMs for app workloads,
  or Cloud Functions 1st gen.

> Full reference: `.github/skills/architecture/storage.md`

**Storage tier selection [RECOMMENDED]**:
- Relational / ACID → Cloud SQL (PostgreSQL, private IP only)
- Document / flexible schema → Firestore (Native mode)
- Analytics / data warehouse → BigQuery (never for OLTP queries)
- Cache → Memorystore (Redis)
- Enable versioning on GCS buckets storing state, artifacts, or user uploads.

> Full reference: `.github/skills/architecture/pubsub.md`

**Async messaging [RECOMMENDED]**:
- Prefer Pub/Sub for decoupled async over direct HTTP between services.
- Push subscriptions for Cloud Run consumers, pull for GKE workers.
- All subscriptions must configure a dead-letter topic.
- Every message must carry envelope attributes: `event_type`, `source_service`,
  `schema_version`, `trace_id`.
