# Neo Bank Medallion Data Platform (Databricks)

An end-to-end, metadata-driven data engineering pipeline for **Neo Bank**, built on **Databricks Free Edition** with **Unity Catalog** and a **Bronze → Silver → Gold** medallion architecture. It unifies relational core banking data from **Azure SQL Server** with external batch/streaming CSV feeds (**credit bureau reports** and **payment gateway logs**) into governed Delta Lake tables, paired with automated audit emails, **Databricks AI/BI** dashboards, **Genie**, and **Databricks One**.

---

## Business Context & Problem Statement

Neo Bank generates high-volume operational and external data across multiple systems:

* **Core Banking (Azure SQL Server):** `branches`, `customers`, `accounts`, and `transactions`.
* **External Partner Feeds (CSV via Databricks Volumes):** Credit bureau risk/credit score reports and payment gateway transaction logs.

Without a unified platform, analytics teams lack a single view of customers, accounts, risk, and transactions, while writing one-off pipelines per table creates high maintenance overhead. This project solves that by driving ingestion and layer progression through **metadata control tables** and tracking every run in an **audit table**.

---

## System Architecture

```mermaid
flowchart LR
    subgraph Sources["Source Systems"]
        SQL["Azure SQL Server<br/>branches · customers<br/>accounts · transactions"]
        EXT["External CSV Feeds<br/>credit_bureau_reports<br/>payment_gateway_logs"]
    end

    subgraph UC["Databricks + Unity Catalog"]
        CTL[("metadata<br/>ingestion_config & pipeline_audit")]
        BRZ[("bronze<br/>Raw Delta Tables + Ingestion Metadata")]
        SLV[("silver<br/>Cleansed, Typed & Deduplicated Delta")]
        GLD[("gold<br/>Analytical & Risk Aggregations")]
    end

    subgraph Ops["Orchestration, Alerts & Consumption"]
        WF["Databricks Workflows<br/>Nested Master Job"]
        SMTP["Gmail SMTP<br/>Audit Summary Email"]
        BI["AI/BI Dashboard · Genie<br/>Databricks One"]
    end

    SQL -->|"JDBC"| BRZ
    EXT -->|"Auto Loader (Volumes)"| BRZ
    CTL -.->|"Controls active tables & targets"| BRZ
    BRZ -->|"PySpark / Spark SQL"| SLV
    SLV -->|"Joins & KPIs"| GLD
    GLD -->|"Feeds metrics"| BI
    WF -.->|"Runs tasks & refreshes BI"| BRZ
    WF -.->|"Runs tasks & refreshes BI"| SLV
    WF -.->|"Runs tasks & refreshes BI"| GLD
    GLD -->|"Summarizes run"| SMTP
