# Skill: GCP resource naming
**Category**: naming | **Severity**: required | **Owner**: platform-team

---

## Rule

All GCP resource names follow `{env}-{team}-{descriptor}[-{suffix}]` in lowercase kebab-case.

## Rationale

Consistent naming makes resources discoverable in the GCP console, enables cost attribution
by label, and prevents accidental cross-environment access (e.g. a dev service accidentally
connecting to a prod bucket).

## Character rules

- All lowercase
- Hyphens only — no underscores, dots, or mixed case
- Maximum 63 characters total
- No generic names: `my-service`, `test-bucket`, `new-function` are invalid

## Reference table

| Resource | Pattern | Good | Bad |
|---|---|---|---|
| Cloud Run service | `{env}-{descriptor}` | `prod-order-api` | `orderAPI-prod` |
| GCS bucket | `{env}-{team}-{purpose}` | `prod-payments-receipts` | `my-bucket-123` |
| Pub/Sub topic | `{env}.{team}.{event}` | `prod.payments.order-completed` | `orderTopic` |
| Pub/Sub subscription | `{topic}.{consumer}-sub` | `prod.payments.order-completed.fulfillment-sub` | `sub1` |
| Secret Manager | `{env}/{team}/{name}` | `prod/payments/stripe-api-key` | `stripe_key` |
| GKE cluster | `{env}-{team}-gke[-{region}]` | `prod-data-gke-euw1` | `my-cluster` |
| Service account | `{env}-{descriptor}` | `prod-order-api` | `app-sa` |

## Environment values

| Value | Meaning |
|---|---|
| `dev` | Local developer environment |
| `staging` | Pre-production integration |
| `prod` | Production |

## When to add a region suffix

Add a region abbreviation only when the same team deploys the same resource into multiple regions:

```
prod-payments-receipts-euw1   # europe-west1
prod-payments-receipts-use1   # us-east1
```

Otherwise omit it — region is already encoded in the resource's GCP location.

## Copilot behaviour

When generating a resource name:
1. Ask for `env`, `team`, and `descriptor` if not already in context.
2. Validate against the pattern above.
3. If the requested name is invalid, explain why and suggest the corrected form.
