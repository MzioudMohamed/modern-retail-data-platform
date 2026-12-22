<div align="center">

# 🛍️ From Legacy Retail System to Modern Cloud platform 

### An end-to-end data platform powered by Azure and Microsoft Fabric

**Ingest. Transform. Model. Make better decisions.**

[![Azure Data Factory](https://img.shields.io/badge/Azure-Data%20Factory-0078D4?logo=microsoftazure&logoColor=white)](https://azure.microsoft.com/products/data-factory)
[![Microsoft Fabric](https://img.shields.io/badge/Microsoft-Fabric-7B68EE?logo=microsoft&logoColor=white)](https://www.microsoft.com/microsoft-fabric)
[![Power BI](https://img.shields.io/badge/Analytics-Power%20BI-F2C811?logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Terraform](https://img.shields.io/badge/Infrastructure-Terraform-7B42BC?logo=terraform&logoColor=white)](https://www.terraform.io/)
[![GitHub Actions](https://img.shields.io/badge/Automation-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)](https://github.com/features/actions)

<br>

| **28,402**<br>sales orders processed | **17,501**<br>Customer history records | **6**<br>full-load entities |
|:---:|:---:|:---:|

</div>

---

## 🧭 The mission

Retail data began in a traditional SQL Server decision-support system. This project reshapes that flow into a cloud-ready analytics platform: Azure Data Factory extracts and lands the data, Microsoft Fabric builds trustworthy analytical layers, and Power BI turns the curated model into business insight.

The source is a containerised `LegacyRetail` database based on AdventureWorks2022. Its T-SQL simulator advances retail activity day by day, making both the initial historical load and subsequent changes reproducible.

## 🏗️ One journey, from source to insight

<p align="center">
  <img src="images/retail_diagramme.jpg" alt="Retail cloud data architecture" width="100%">
</p>

```mermaid
flowchart LR
    A["🗄️ SQL Server<br/>LegacyRetail"] -->|"SHIR • full / incremental"| B["Azure Data Factory"]
    B -->|"Parquet • load_date"| C["ADLS Gen2<br/>Landing"]
    C -->|"OneLake shortcut"| D["Fabric Lakehouse"]
    D --> E["🥉 Bronze<br/>Raw Delta"]
    E --> F["🥈 Silver<br/>Clean • SCD Type 2"]
    F --> G["🥇 Gold<br/>Star schema"]
    G --> H["Direct Lake<br/>Semantic model"]
    H --> I["📊 Power BI"]
    J["Terraform"] -. infrastructure .-> B
    J -. infrastructure .-> C
    K["GitHub Actions<br/>OIDC • CI • Terraform plan"] -.-> J
    L["Azure Monitor<br/>Log Analytics • alerts"] -.-> B
```

## ⚙️ The pipeline, in four Acts

| Act | What happens |
|---|---|
|  **01&nbsp;·&nbsp;Capture**  | ADF runs full-load and incremental pipelines against six configured retail entities. SHIR bridges the local SQL Server source to Azure. |
| **02 · Land** | Source data is written as Parquet to ADLS Gen2 and organised by load type and `load_date`. |
| **03 · Shape** | Fabric notebooks load Delta Bronze, standardise Silver, apply Customer/Product SCD Type 2 history, and publish Gold dimensions and facts. |
| **04 · Serve** | A Direct Lake semantic model powers interactive Power BI analysis across sales, time, customers, products and territories. |

<p align="center">
  <img src="images/adf_pipeline.png" alt="Azure Data Factory ingestion pipeline" width="100%">
</p>

<p align="center">
  <img src="images/Fabric_pipeline.png" alt="Microsoft Fabric transformation pipeline" width="100%">
</p>

## 📈 The analytical layer

The Gold model is a retail star schema designed for reporting:

- **Dimensions:** `dim_customer`, `dim_product`, `dim_date`, `dim_territory`
- **Fact:** `fact_sales`
- **History:** SCD Type 2 versions preserve changes to Customer and Product attributes.

Baseline validation recorded **28,115 orders at 2014-04-30**, then **28,402 after the 2014-05-01 and 2014-05-02 increments**. Customer history contains **17,501 records**, including **17,471 current versions**.

<p align="center">
  <img src="images/retail_dashboard.png" alt="Retail Power BI dashboard" width="100%">
</p>

## 🧰 Built with

| Capability | Stack |
|---|---|
| **Source & ingestion** | SQL Server 2022 · T-SQL · Azure Data Factory · SHIR |
| **Lake & transformation** | ADLS Gen2 · Parquet · OneLake · Microsoft Fabric · PySpark · Delta Lake |
| **Analytics** | SCD Type 2 · dimensional modelling · Direct Lake · Power BI |
| **Platform engineering** | Terraform · Azure RBAC · Managed Identities · Key Vault · OIDC |
| **Quality & operations** | Python · pytest · Azure Monitor · Log Analytics · GitHub Actions |

## 🚀 Run the local source

### Prerequisites

- Windows with Docker Desktop and Docker Compose
- Python 3.11 for local processing and tests
- An AdventureWorks2022 backup file

### Start SQL Server

```powershell
git clone https://github.com/MzioudMohamed/End-to-End-Data-Engineering-Project.git
Set-Location End-to-End-Data-Engineering-Project
Copy-Item .env.example .env
```

Set a strong local `MSSQL_SA_PASSWORD` in `.env`, then place the AdventureWorks2022 backup in `legacy/backup/` and start the database:

```powershell
docker compose up -d
```

Run the relevant SQL scripts in `legacy/` to restore AdventureWorks2022, initialise `LegacyRetail`, and configure the simulator and ETL metadata. Keep `.env`, credentials and Terraform variable files out of version control.

## 🗺️ Repository map

```text
adf/                 Azure Data Factory datasets and pipelines
bronze/ silver/ gold/ Local data transformations
fabric/notebooks/    Fabric Bronze, Silver and Gold notebooks
fabric/pipelines/    Fabric orchestration definitions
infra/               Terraform infrastructure
legacy/              SQL Server setup and daily data simulator
orchestration/       Local pipeline runner
tests/               pytest quality checks
images/              Architecture, pipeline and dashboard visuals
.github/workflows/   GitHub Actions CI
```
