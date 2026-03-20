# Skill: No hardcoded secrets
**Category**: security | **Severity**: required | **Owner**: security-team

---

## Rule

All credentials, API keys, tokens, passwords, and connection strings must be
fetched from Secret Manager at runtime. They must never appear in source code.

## What counts as a secret

- Database passwords and connection strings
- API keys (Stripe, Twilio, SendGrid, any third party)
- OAuth client secrets
- TLS/mTLS private keys
- HMAC and signing keys
- SSH private keys
- Any string that begins with `-----BEGIN`

## Detection signal for Copilot

If generating a string literal that is long, random-looking, or matches a known
secret pattern, stop and use Secret Manager instead.

## Python — fetch at runtime

```python
from google.cloud import secretmanager

def get_secret(secret_id: str, project_id: str) -> str:
    """Fetch the latest version of a secret from Secret Manager."""
    client = secretmanager.SecretManagerServiceClient()
    name = f"projects/{project_id}/secrets/{secret_id}/versions/latest"
    response = client.access_secret_version(request={"name": name})
    return response.payload.data.decode("UTF-8")

# Usage
db_password = get_secret("prod/payments/db-password", settings.project_id)
```

## Cloud Run — inject via secret binding (preferred)

Avoids SDK calls in application code entirely:

```hcl
resource "google_cloud_run_service" "api" {
  template {
    spec {
      containers {
        env {
          name = "DB_PASSWORD"
          value_from {
            secret_key_ref {
              name = google_secret_manager_secret.db_password.secret_id
              key  = "latest"
            }
          }
        }
      }
    }
  }
}
```

The application reads `os.environ["DB_PASSWORD"]` — no SDK needed.

## Terraform — reference, never define values

```hcl
# Good — reference an existing secret by ID
data "google_secret_manager_secret_version" "db_password" {
  secret = "prod/payments/db-password"
}

# NEVER — secret value in Terraform state
resource "google_secret_manager_secret_version" "bad" {
  secret_data = "mysupersecretpassword"   # NEVER
}
```

## What must never appear in source

- Any file tracked by git: `.py`, `.tf`, `.go`, `.js`, `.ts`, `.yaml`, `.json`, `.env`
- `Dockerfile` or `docker-compose.yml`
- GitHub Actions workflow files (use GitHub Secrets → GCP Secret Manager bridge)
- Log output
