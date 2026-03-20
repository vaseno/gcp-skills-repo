# Skill: Async messaging patterns
**Category**: architecture | **Severity**: recommended | **Owner**: platform-team

---

## Rule

Use Pub/Sub for decoupled async communication between services.
Push subscriptions for Cloud Run, pull for GKE. All subscriptions need a dead-letter topic.

## Subscription type

| Consumer | Subscription type | Why |
|---|---|---|
| Cloud Run service | Push — Pub/Sub calls your endpoint | No polling infra needed |
| GKE worker | Pull — worker polls at its own pace | Back-pressure control |
| Cloud Function | Push via Eventarc trigger | Native integration |

## Topic and subscription Terraform

```hcl
resource "google_pubsub_topic" "order_completed" {
  name    = "prod.payments.order-completed"
  project = var.project_id
  labels  = local.common_labels

  message_storage_policy {
    allowed_persistence_regions = [var.region]
  }
}

resource "google_pubsub_topic" "order_completed_dlq" {
  name    = "prod.payments.order-completed.dlq"
  project = var.project_id
  labels  = local.common_labels
}

resource "google_pubsub_subscription" "fulfillment" {
  name    = "prod.payments.order-completed.fulfillment-sub"
  topic   = google_pubsub_topic.order_completed.name
  project = var.project_id

  push_config {
    push_endpoint = "${google_cloud_run_service.fulfillment.status[0].url}/pubsub"
    oidc_token {
      service_account_email = google_service_account.pubsub_invoker.email
    }
  }

  ack_deadline_seconds       = 60
  message_retention_duration = "604800s"   # 7 days

  retry_policy {
    minimum_backoff = "10s"
    maximum_backoff = "600s"
  }

  dead_letter_policy {
    dead_letter_topic     = google_pubsub_topic.order_completed_dlq.id
    max_delivery_attempts = 5
  }
}
```

## Message envelope — required attributes on every message

Every Pub/Sub message must carry these attributes:

| Attribute | Example | Purpose |
|---|---|---|
| `event_type` | `order.completed` | Schema routing and filtering |
| `source_service` | `payments-api` | Tracing origin |
| `schema_version` | `1` | Backward-compat evolution |
| `trace_id` | (propagated from HTTP request) | Distributed tracing |

```python
pubsub_client.publish(
    topic_path,
    data=json.dumps(payload).encode(),
    event_type="order.completed",
    source_service="payments-api",
    schema_version="1",
    trace_id=current_trace_id(),
)
```
