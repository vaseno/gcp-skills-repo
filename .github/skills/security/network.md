# Skill: VPC & network controls
**Category**: security | **Severity**: required | **Owner**: security-team

---

## Rule

All services deploy into a named VPC. No public IPs on compute or databases.
External traffic routes through a Load Balancer with Cloud Armor attached.

## Named VPC — always specify, never use `default`

```hcl
resource "google_compute_network" "vpc" {
  name                    = "${var.env}-${var.team}-vpc"
  auto_create_subnetworks = false   # always custom subnets
}

resource "google_compute_subnetwork" "services" {
  name          = "${var.env}-${var.team}-services"
  ip_cidr_range = var.subnet_cidr
  network       = google_compute_network.vpc.id
  region        = var.region
  private_ip_google_access = true   # reach GCP APIs without public internet
}
```

## Cloud Run — VPC connector required

```hcl
resource "google_cloud_run_service" "api" {
  template {
    metadata {
      annotations = {
        "run.googleapis.com/vpc-access-connector" = google_vpc_access_connector.main.name
        "run.googleapis.com/vpc-access-egress"    = "private-ranges-only"
      }
    }
  }
}
```

## Cloud SQL — private IP only

```hcl
resource "google_sql_database_instance" "main" {
  settings {
    ip_configuration {
      ipv4_enabled    = false                          # no public IP
      private_network = google_compute_network.vpc.id
      require_ssl     = true
    }
    backup_configuration {
      enabled                        = true
      point_in_time_recovery_enabled = true
    }
  }
  deletion_protection = true   # required in prod
}
```

## Cloud Armor on all external load balancers

```hcl
resource "google_compute_security_policy" "default" {
  name = "${var.env}-default-policy"

  rule {
    action   = "deny(403)"
    priority = 1000
    match {
      versioned_expr = "SRC_IPS_V1"
      config { src_ip_ranges = ["*"] }
    }
    description = "Default deny — allowlist rules override above this"
  }
}

resource "google_compute_backend_service" "api" {
  security_policy = google_compute_security_policy.default.id
}
```

## Firewall rules

```hcl
resource "google_compute_firewall" "allow_internal" {
  name        = "${var.env}-allow-internal"
  network     = google_compute_network.vpc.name
  description = "Allow internal traffic between services on the VPC."

  allow { protocol = "tcp"; ports = ["8080", "443"] }
  source_ranges = [var.subnet_cidr]
  target_tags   = ["app-service"]   # tag-based, not IP-range-based
}
```
