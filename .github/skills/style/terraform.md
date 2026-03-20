# Skill: Terraform code style
**Category**: style | **Severity**: required | **Owner**: platform-team

---

## Rule

All Terraform must pass `terraform fmt -check`. No hardcoded IDs or regions.
All variables typed and described. All resources labelled. All outputs described.

## Formatting

`terraform fmt` is enforced in CI. Generated code must be pre-formatted:
- 2-space indentation
- Aligned `=` signs within a block when 3+ attributes share a block
- One blank line between top-level blocks

## No hardcoded project IDs, regions, or zones

```hcl
# Always declare these as variables
variable "project_id" {
  type        = string
  description = "GCP project ID to deploy into."
}

variable "region" {
  type        = string
  description = "Primary GCP region for all resources."
  default     = "europe-west1"
}

# Then reference them — never hardcode
resource "google_cloud_run_service" "api" {
  project  = var.project_id    # Good
  location = var.region        # Good
  # project  = "my-co-prod"   # NEVER
  # location = "us-central1"  # NEVER
}
```

## All variables must have type and description

```hcl
# Good
variable "min_instances" {
  type        = number
  description = "Minimum warm Cloud Run instances. Set >0 to eliminate cold starts."
  default     = 1
}

# Bad
variable "min_instances" { default = 1 }
```

## Standard labels on every resource

```hcl
locals {
  common_labels = {
    env        = var.env
    team       = var.team
    managed-by = "terraform"
  }
}

# Apply to all resources that support labels
resource "google_cloud_run_service" "api" {
  metadata { labels = local.common_labels }
}

resource "google_storage_bucket" "state" {
  labels = local.common_labels
}
```

## Outputs must have descriptions

```hcl
output "service_url" {
  value       = google_cloud_run_service.api.status[0].url
  description = "HTTPS URL of the deployed Cloud Run service."
}
```

## CI enforcement

The repo runs `terraform fmt -check -recursive` and `terraform validate` on every PR.
Code that fails formatting is blocked from merge.
