# Skill: Compute tier selection
**Category**: architecture | **Severity**: recommended | **Owner**: platform-team

---

## Rule

Use the right compute tier for the workload. Default to Cloud Run.
Never suggest App Engine, bare Compute Engine VMs for app workloads, or Cloud Functions 1st gen.

## Decision tree

```
Is the workload stateless HTTP?
  └─ Yes → Cloud Run
       ├─ Request completes in < 60 min?  → Cloud Run (HTTP service)
       └─ Request > 60 min or no HTTP?    → Cloud Run Jobs

Is it event-triggered (Pub/Sub, GCS event, Eventarc)?
  ├─ Simple logic, duration < 10 min     → Cloud Functions 2nd gen
  └─ Complex logic or duration > 10 min  → Cloud Run (triggered via Pub/Sub push)

Is the workload stateful, long-running, or needs sidecar containers?
  └─ GKE Autopilot

Does it need GPUs or specialised hardware?
  └─ GKE Standard with a dedicated node pool
```

## Cloud Run defaults — always include these annotations

```hcl
resource "google_cloud_run_service" "api" {
  name     = "${var.env}-${var.descriptor}"
  location = var.region
  project  = var.project_id

  template {
    metadata {
      annotations = {
        "autoscaling.knative.dev/minScale"      = tostring(var.min_instances)
        "autoscaling.knative.dev/maxScale"      = "20"
        "run.googleapis.com/cpu-throttling"     = "false"   # for latency-sensitive services
        "run.googleapis.com/vpc-access-connector" = google_vpc_access_connector.main.name
        "run.googleapis.com/vpc-access-egress"  = "private-ranges-only"
      }
    }
    spec {
      service_account_name = google_service_account.service.email
      timeout_seconds      = 30

      containers {
        image = var.image

        resources {
          limits = {
            cpu    = "1000m"
            memory = "512Mi"
          }
        }
      }
    }
  }
}
```

## Never use

| Service | Reason |
|---|---|
| App Engine | Legacy — use Cloud Run |
| Compute Engine bare VMs | Use Cloud Run or GKE |
| Cloud Functions 1st gen | Use 2nd gen or Cloud Run |
| Cloud Run with `minScale=0` in prod | Cold starts harm latency — set `minScale=1` |
