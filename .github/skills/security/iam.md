# Skill: IAM least privilege
**Category**: security | **Severity**: required | **Owner**: security-team

---

## Rule

Never assign primitive IAM roles. Use predefined or custom roles scoped to
the minimum necessary resource. One service account per workload.

## Forbidden roles — never generate these

```hcl
# NEVER — at any resource scope
role = "roles/owner"
role = "roles/editor"
role = "roles/viewer"   # prefer resource-scoped predefined alternatives
```

If Copilot is asked to generate code that would assign one of these roles,
refuse and offer the correct predefined role instead.

## Correct pattern — scoped predefined role

```hcl
# Cloud Run invoker — scoped to the specific service, not the project
resource "google_cloud_run_service_iam_member" "frontend_invoker" {
  project  = var.project_id
  location = var.region
  service  = google_cloud_run_service.order_api.name
  role     = "roles/run.invoker"
  member   = "serviceAccount:${google_service_account.frontend.email}"
}
```

## One service account per workload

```hcl
# Each service gets its own SA — never reuse across workloads
resource "google_service_account" "order_api" {
  project      = var.project_id
  account_id   = "${var.env}-order-api"
  display_name = "Order API (${var.env})"
}

resource "google_service_account" "fulfillment_worker" {
  project      = var.project_id
  account_id   = "${var.env}-fulfillment-worker"
  display_name = "Fulfillment Worker (${var.env})"
}
```

## GKE: Workload Identity only

Never mount service account key JSON files into pods.

```hcl
resource "google_service_account_iam_member" "workload_identity" {
  service_account_id = google_service_account.app.name
  role               = "roles/iam.workloadIdentityUser"
  member = "serviceAccount:${var.project_id}.svc.id.goog[${var.namespace}/${var.ksa_name}]"
}
```

## Justification comment required for project-level bindings

If project-level scope is genuinely necessary (rare), add a comment:

```hcl
# Justification: Cloud Build SA needs project-level logging write because
# builds run across multiple services and cannot be scoped to a single resource.
resource "google_project_iam_member" "cloudbuild_logging" {
  project = var.project_id
  role    = "roles/logging.logWriter"
  member  = "serviceAccount:${data.google_project.project.number}@cloudbuild.gserviceaccount.com"
}
```
