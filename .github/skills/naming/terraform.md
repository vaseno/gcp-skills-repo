# Skill: Terraform identifier naming
**Category**: naming | **Severity**: required | **Owner**: platform-team

---

## Rule

Terraform resource identifiers use `snake_case`. Module directories use `kebab-case`.
All module sources are pinned to a git tag.

## Resource and data source identifiers

The identifier describes the resource's *role*, not its type.

```hcl
# Good
resource "google_cloud_run_service" "order_api" {}
resource "google_storage_bucket"    "terraform_state" {}
data     "google_secret_manager_secret_version" "db_password" {}

# Bad
resource "google_cloud_run_service" "myCloudRunService" {}   # camelCase
resource "google_storage_bucket"    "bucket1" {}             # meaningless
```

## Variables and outputs

```hcl
# Good
variable "project_id"          { type = string; description = "GCP project ID." }
variable "enable_vpc_connector" { type = bool;   description = "Attach a Serverless VPC connector." }

output "service_url" {
  value       = google_cloud_run_service.api.status[0].url
  description = "HTTPS URL of the deployed Cloud Run service."
}

# Bad — missing type and description
variable "min_instances" { default = 1 }
```

## Locals

`snake_case`, named for what they compute:

```hcl
locals {
  service_name  = "${var.env}-${var.descriptor}"
  common_labels = { env = var.env, team = var.team, managed-by = "terraform" }
}
```

## Module directories

```
modules/
  cloud-run-service/    # kebab-case directory name
  vpc-network/
  secret-manager/
```

## Module source pinning

Always reference a specific git tag. Never use an unpinned branch or `latest`.

```hcl
# Good
module "vpc" {
  source = "git::https://github.com/org/tf-modules.git//vpc-network?ref=v1.4.2"
}

# Bad — unpinned, breaks on upstream changes
module "vpc" {
  source = "git::https://github.com/org/tf-modules.git//vpc-network"
}
```
