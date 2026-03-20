# Skill: Storage tier selection
**Category**: architecture | **Severity**: recommended | **Owner**: platform-team

---

## Rule

Use the right storage service for the access pattern. Never use BigQuery for OLTP.
Never use Cloud SQL as a cache.

## Decision table

| Use case | Service | Key constraint |
|---|---|---|
| Relational / ACID transactions | Cloud SQL (PostgreSQL) | Private IP only |
| Global relational at scale (>10 TB or >100k QPS) | Cloud Spanner | Cost — justify first |
| Document / flexible schema | Firestore (Native mode) | Not for analytics |
| Wide-column, extreme read throughput | Bigtable | >1 TB or >100k QPS only |
| Analytical queries / data warehouse | BigQuery | Never for OLTP |
| Object / blob storage | Cloud Storage | Set lifecycle rules |
| Ephemeral cache / session | Memorystore (Redis) | Never use Cloud SQL as cache |

## Cloud SQL defaults

```hcl
resource "google_sql_database_instance" "main" {
  name             = "${var.env}-${var.team}-pg"
  database_version = "POSTGRES_15"
  project          = var.project_id
  region           = var.region

  settings {
    tier = var.db_tier   # never hardcode, e.g. "db-g1-small"

    ip_configuration {
      ipv4_enabled    = false                          # private IP only
      private_network = google_compute_network.vpc.id
      require_ssl     = true
    }

    backup_configuration {
      enabled                        = true
      point_in_time_recovery_enabled = true
      start_time                     = "02:00"         # low-traffic window
    }

    maintenance_window {
      day          = 7    # Sunday
      hour         = 3
      update_track = "stable"
    }
  }

  deletion_protection = var.env == "prod"
}
```

## Cloud Storage defaults

```hcl
resource "google_storage_bucket" "artifacts" {
  name          = "${var.env}-${var.team}-artifacts"
  location      = var.region
  project       = var.project_id
  force_destroy = var.env != "prod"

  uniform_bucket_level_access = true   # disable ACLs
  versioning { enabled = true }        # required for state/artifacts/uploads

  lifecycle_rule {
    condition { age = 30 }
    action    { type = "SetStorageClass"; storage_class = "NEARLINE" }
  }
  lifecycle_rule {
    condition { age = 90 }
    action    { type = "SetStorageClass"; storage_class = "COLDLINE" }
  }

  labels = local.common_labels
}
```

## BigQuery rules

- Partition all tables on a date or timestamp column — never create unpartitioned tables
- Cluster on the most frequently filtered columns (up to 4)
- Never run live application queries against BigQuery — use Cloud SQL or Firestore
