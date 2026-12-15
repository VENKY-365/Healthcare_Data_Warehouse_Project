# 🏥 Enterprise Healthcare Data Warehouse & Medallion Lakehouse Platform

> **End-to-End Healthcare Data Engineering Solution**  
> Built with **Azure Data Factory**, **Azure Data Lake Storage (ADLS) Gen2**, **Azure Databricks**, **Unity Catalog**, and **Power BI**—unifying fragmented hospital, clinic, and insurance data using **[HL7 FHIR R4](https://hl7.org/fhir/R4/)** standards and **[HIPAA Safe Harbor](https://www.hhs.gov/hipaa/for-professionals/special-topics/de-identification/index.html)** data masking.

---

## 🛠️ Tech Stack & Healthcare Standards Used

| Category | Technologies & Standards |
| :--- | :--- |
| **Cloud & Storage** | Microsoft Azure, Azure Data Lake Storage (ADLS) Gen2, Parquet |
| **Data Ingestion** | Azure Data Factory (ADF) — Metadata-Driven Full & Incremental Pipelines |
| **Data Processing** | Azure Databricks, PySpark, Delta Lake, Delta Live Tables (DLT) |
| **Source Databases** | Microsoft SQL Server (3 Distributed Clinical & Billing Databases) |
| **Healthcare & Privacy** | HL7 FHIR R4 Interoperability Standard, HIPAA Safe Harbor, PII/PHI Data Masking |
| **Governance & Security** | Databricks Unity Catalog, Azure Key Vault, Role-Based Access Control (RBAC) |
| **BI & Analytics** | Microsoft Power BI (Dimensional Star Schema & Executive KPIs) |

---

## 📌 1. Project Overview & Business Problem

Hospitals and healthcare networks often store patient data across disconnected systems—inpatient hospital wards, outpatient clinics, and insurance billing teams all maintain separate databases with different formats and naming rules. This creates three major business challenges:

1. **Fragmented Patient Journey:** Leadership cannot easily connect a patient's clinic visit, hospital admission, and insurance claim in one place.
2. **Incompatible Data Formats:** Each database uses different codes for gender, visit types, and diagnoses, causing reporting errors.
3. **Strict Patient Privacy Risks:** Medical records contain sensitive personal details (names, SSNs, phone numbers, birth dates) that cannot be exposed to business analysts.

**The Solution:** This platform automates data collection from **three SQL Server databases** into an **Azure Medallion Lakehouse (Bronze → Silver → Gold)**, translates all records into the global **HL7 FHIR R4** healthcare format, masks sensitive patient information for **HIPAA compliance**, and powers an executive **Power BI** dashboard.

---

## 🏗️ 2. High-Level System Architecture

```mermaid
flowchart LR
    subgraph SRC["🗄️ 1. Data Sources (3 SQL Servers)"]
        S1[("🏥 Inpatient Hospital DB\nAdmissions & ICU Records")]
        S2[("🩺 Outpatient Clinic DB\nAppointments & Prescriptions")]
        S3[("💳 Insurance & Billing DB\nClaims & Payer Records")]
    end

    subgraph ADF["⚙️ 2. Data Ingestion (ADF)"]
        P1["📅 Full Load Pipeline\n(Daily Master Data)"]
        P2["⏱️ Incremental Pipeline\n(Hourly New Records)"]
    end

    subgraph LAKE["⚡ 3. Azure Medallion Lakehouse (ADLS Gen2 + Databricks)"]
        BRZ[("🟫 Bronze Layer\nRaw Parquet Backup")]
        SLV[("🥈 Silver Layer\n• HL7 FHIR R4 Format\n• HIPAA Data Masking\n• Quality Filtering")]
        GLD[("🥇 Gold Layer\nBusiness Star Schema\n(Fact & Dimension Tables)")]
    end

    subgraph BI["📊 4. Executive Analytics"]
        PBI["📈 Power BI Dashboard\n• 30-Day Readmissions\n• Avg Length of Stay\n• Claim Denial Rate"]
    end

    S1 & S2 & S3 --> P1 & P2
    P1 & P2 --> BRZ
    BRZ --> SLV
    SLV --> GLD
    GLD --> PBI

    style SRC fill:#f8fafc,stroke:#475569,stroke-width:2px,color:#0f172a
    style ADF fill:#eff6ff,stroke:#2563eb,stroke-width:2px,color:#1e3a8a
    style LAKE fill:#ecfdf5,stroke:#059669,stroke-width:2px,color:#064e3b
    style BI fill:#faf5ff,stroke:#7c3aed,stroke-width:2px,color:#4c1d95
