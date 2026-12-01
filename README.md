# Rahul Zandennavar

**AWS Data Engineer** | `PySpark` • `Databricks` • `Delta Lake` • `SQL` • `AWS Glue` • `Apache Airflow`  
📍 Bengaluru, India · 📧 [rahul.shashidhar.tech@gmail.com](mailto:rahul.shashidhar.tech@gmail.com)

---

### About Me
AWS Data Engineer with **4+ years of experience** designing and building batch and incremental ETL/ELT data pipelines using **Python, SQL, PySpark, AWS Glue, and Databricks Delta Lake**. Focused on turning messy operational datasets into reliable, analytics-ready Lakehouse models with strong data quality, idempotency, and production observability.

---

### Core Technical Stack

| Domain | Technologies & Practices |
| :--- | :--- |
| **Cloud & Storage** | AWS (`Amazon S3`, `AWS Glue`, `Glue Data Catalog`, `Step Functions`, `Athena`, `Redshift`, `IAM`, `CloudWatch`) |
| **Lakehouse & Compute** | `Databricks`, `Apache Spark`, `PySpark`, `Spark SQL`, `Delta Lake` (`MERGE INTO`, `Time Travel`, `OPTIMIZE`) |
| **Data Modeling & Quality** | Medallion Architecture (`Bronze / Silver / Gold`), `Star Schema`, `SCD Type 1 & 2`, `CDC`, Quarantine & Source-to-Target Reconciliation |
| **Orchestration & BI** | `Apache Airflow (Amazon MWAA)`, `Databricks Workflows`, `AWS Step Functions`, `Power BI (DAX)` |
| **Languages & DevOps** | `Python`, `SQL` (CTEs, Window Functions, Query Tuning), `PostgreSQL`, `Git`, `GitHub Actions (CI/CD)`, `pytest` |

---

### Engineering Focus Areas
- **Metadata-Driven Ingestion:** Parameterized AWS Glue & PySpark frameworks driven by configuration registries rather than repetitive per-table boilerplate.
- **Idempotent CDC & Late-Arriving Data:** Delta `MERGE INTO` pipelines with watermark lookback windows, deduplication (`ROW_NUMBER`), and safe rerun guarantees.
- **Data Quality & Quarantine:** Separating valid records from schema/constraint violations into quarantine tables with automated row-count and financial/quantity reconciliation.
- **Spark Performance Tuning:** Partition pruning, broadcast joins, adaptive query execution (AQE), skew mitigation, caching, and small-file compaction.

---

### Certifications
- **DataCamp Certified – Data Engineer** (Professional & Associate)
- **DataCamp Certified – Python Data Associate & SQL Associate**
- **Databricks Fundamentals** – Accreditation (Lakehouse, Spark, Delta Lake)

---

### Featured Projects
- **[ecommerce-lakehouse-aws-databricks](https://github.com/rahulsz/ecommerce-lakehouse-aws-databricks)** [![Lakehouse CI](https://github.com/rahulsz/ecommerce-lakehouse-aws-databricks/actions/workflows/ci.yml/badge.svg)](https://github.com/rahulsz/ecommerce-lakehouse-aws-databricks/actions/workflows/ci.yml)  
  End-to-end **Order-to-Cash & Payments Medallion Lakehouse** built with **PySpark, Delta Lake, AWS Glue / Step Functions, Apache Airflow (MWAA), Databricks Asset Bundles, and `pytest` CI**:
  - Metadata-driven ingestion (`configs/pipeline_registry.yaml`) + idempotent Bronze (`replaceWhere` & `mergeSchema`)
  - Window deduplication, rule-based **DQ Quarantine + circuit breaker**, idempotent **`MERGE INTO` CDC** (with soft deletes), and **SHA-256 hash-based SCD Type 2** (`-1` Unknown dimension fallback)
  - Gold Star Schema (`fact_orders`, `fact_payments`, `dim_customer`, `dim_product`, `dim_date`), Spark SQL KPI views, and automated source-to-target reconciliation audit logging (`ops/reconciliation_log`)
