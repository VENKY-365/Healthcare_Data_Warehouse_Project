# 🏥 Healthcare Data Warehouse Project

> **Centralized End-to-End Healthcare Data Engineering Solution (ELT)**  
> Built using **Azure Data Factory**, **ADLS Gen2**, **Azure Databricks**, **Unity Catalog**, and **Power BI**—unifying fragmented patient records across **PARCS**, **ECW**, and **eCares** into a single **[HL7 FHIR R4](https://hl7.org/fhir/R4/)** standardized and **[HIPAA Safe Harbor](https://www.hhs.gov/hipaa/for-professionals/special-topics/de-identification/index.html)** compliant platform.

---

## 🛠️ Tech Stack Used

| Layer | Technologies & Standards |
| :--- | :--- |
| **Source Databases** | Microsoft SQL Server (**PARCS**, **ECW**, **eCares** — 1 On-Premises & 2 Cloud) |
| **Data Ingestion (ELT)** | Azure Data Factory (ADF), Self-Hosted Integration Runtime (SHIR), Azure Integration Runtime |
| **Data Lake Storage** | Azure Data Lake Storage (ADLS) Gen2, Apache Parquet |
| **Data Processing** | Azure Databricks, PySpark, Delta Lake (Medallion Architecture) |
| **Governance & Security** | Databricks Unity Catalog, HIPAA Safe Harbor, PII/PHI Data Masking (SHA-256) |
| **Healthcare Standard** | HL7 FHIR R4 (Fast Healthcare Interoperability Resources) |
| **BI & Visualization** | Microsoft Power BI |

---

## 📌 1. Problem Statement

In many healthcare environments, patient information is scattered across disconnected software platforms:

* **Fragmented Patient Records:** Patient data lives across **three separate SQL Server platforms**—**PARCS**, **ECW**, and **eCares** (two hosted in the cloud and one on-premises).
* **Incomplete Clinical View:** When medical practitioners or healthcare teams try to check a patient's full history, they cannot see the complete picture because visits, clinical records, and billing details sit in three different systems.
* **Incompatible Data Formats & Privacy Risks:** Each platform stores patient attributes (such as gender codes, dates, and visit types) in different formats while exposing sensitive Protected Health Information (PHI).

---

## 🎯 2. Project Agenda

The primary goal of this project is to build a **single, centralized Healthcare Data Warehouse** where all patient data resides in one trusted location:

1. **Unify Disconnected Systems:** Automatically collect data from **PARCS**, **ECW**, and **eCares** into one central Azure Lakehouse.
2. **Standardize Healthcare Data:** Translate different source formats into one universal healthcare language (**HL7 FHIR R4**).
3. **Protect Patient Privacy:** Enforce **HIPAA Safe Harbor** rules and **SHA-256 data masking** before any analyst or report accesses the data.
4. **Enable Unified Reporting:** Deliver clean, analytics-ready tables to **Power BI** so practitioners and decision-makers get a complete 360-degree view of every patient.

---

## 🏗️ 3. High-Level Architecture

This project follows a modern **ELT (Extract, Load, Transform)** approach using the **Medallion Architecture (Bronze → Silver → Gold)**:

```mermaid
flowchart LR
    subgraph SRC["🗄️ 1. Source Systems (3 SQL Servers)"]
        S1[("🏢 On-Premises SQL Server\n(eCares Platform)")]
        S2[("☁️ Cloud SQL Server #1\n(PARCS Platform)")]
        S3[("☁️ Cloud SQL Server #2\n(ECW Platform)")]
    end

    subgraph ADF["⚙️ 2. Data Ingestion (Azure Data Factory)"]
        SHIR["🔌 Self-Hosted IR\n(On-Premises Bridge)"]
        AIR["🌐 Azure Integration Runtime\n(Cloud Compute)"]
        P1["📅 Full Load Pipeline\n(Master & Reference Data)"]
        P2["⏱️ Incremental Load Pipeline\n(New & Updated Records)"]
    end

    subgraph LAKE["⚡ 3. Medallion Lakehouse (ADLS Gen2 + Databricks)"]
        BRZ[("🟫 Bronze Layer\nADLS Gen2 (Parquet Format)\nRaw Untouched Data")]
        SLV[("🥈 Silver Layer (Databricks)\n• HL7 FHIR R4 Standardization\n• HIPAA & SHA-256 Masking\n• Data Quality Filtering")]
        GLD[("🥇 Gold Layer (Databricks)\nBusiness-Ready Tables\n(Star Schema Models)")]
    end

    subgraph GOV["🛡️ Governance"]
        UC["🔐 Unity Catalog\nAccess Control, Masking & Lineage"]
    end

    subgraph BI["📊 4. Reporting"]
        PBI["📈 Power BI Dashboards\nUnified Patient & Clinical Insights"]
    end

    S1 --> SHIR
    S2 & S3 --> AIR
    SHIR & AIR --> P1 & P2
    P1 & P2 -->|"Load Raw Parquet"| BRZ
    BRZ --> SLV
    SLV --> GLD
    UC -.->|"Governs & Secures"| SLV & GLD
    GLD --> PBI

    style SRC fill:#f8fafc,stroke:#475569,stroke-width:2px,color:#0f172a
    style ADF fill:#eff6ff,stroke:#2563eb,stroke-width:2px,color:#1e3a8a
    style LAKE fill:#ecfdf5,stroke:#059669,stroke-width:2px,color:#064e3b
    style GOV fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#78350f
    style BI fill:#faf5ff,stroke:#7c3aed,stroke-width:2px,color:#4c1d95
```

---

## ⚙️ 4. How the Pipeline Works (Step-by-Step)

### Step 1: Hybrid Connectivity & Two-Pipeline Ingestion (Azure Data Factory)
To pull data securely from both on-premises and cloud SQL Servers without manual effort, Azure Data Factory uses two dedicated integration runtimes and two separate metadata-driven pipelines:

* **Integration Runtimes:**
  * **Self-Hosted Integration Runtime (SHIR):** Securely connects to the **on-premises SQL Server** inside the private hospital network.
  * **Azure Integration Runtime:** Connects directly to the **two cloud-hosted SQL Server platforms**.
* **Two Dedicated Ingestion Pipelines:**
  * **Full Load Pipeline:** Refreshes smaller master/reference tables (such as departments, providers, and lookup lists) as a complete snapshot using **Lookup**, **ForEach**, and **Copy Data** activities.
  * **Incremental Load Pipeline:** Captures only newly added or modified patient records using watermark timestamps. It uses **Lookup**, **ForEach**, and **Copy Data** activities, followed by a **Stored Procedure** activity to update the latest watermark timestamp after each successful run.
* **Raw Landing (Bronze Layer):** All extracted data lands in **Azure Data Lake Storage (ADLS) Gen2** in compressed **Parquet** file format for fast read performance and reliable auditing.

---

### Step 2: Medallion Lakehouse Processing (Azure Databricks)
Once raw Parquet files are stored in ADLS Gen2, **Azure Databricks** processes and refines the data across three structured layers:

| Medallion Layer | Storage & Engine | Role in This Project |
| :--- | :--- | :--- |
| **🟫 Bronze Layer** | ADLS Gen2 (Parquet) | Stores raw, untouched data copied directly from **PARCS**, **ECW**, and **eCares** as a historical backup. |
| **🥈 Silver Layer** | Azure Databricks (Delta) | Cleans invalid records, translates schemas into **HL7 FHIR R4**, and applies **HIPAA Safe Harbor & SHA-256 data masking**. |
| **🥇 Gold Layer** | Azure Databricks (Delta) | Builds aggregated, business-ready **Fact and Dimension tables** optimized for fast analytical queries. |

---

### Step 3: Healthcare Interoperability, Privacy & Governance

* **Why We Use HL7 FHIR R4 (The Universal Translator):**
  * **Problem Solved:** **PARCS**, **ECW**, and **eCares** each use different table names, date formats, and local codes for the exact same patient details.
  * **How It Works:** In the **Silver Layer**, Databricks maps incoming data into standard **[HL7 FHIR R4](https://hl7.org/fhir/R4/)** healthcare resources (`Patient`, `Encounter`, `Observation`, `Claim`), ensuring every system speaks one common language.
* **Why We Use HIPAA Safe Harbor & SHA-256 Data Masking:**
  * **Problem Solved:** Medical data contains sensitive Protected Health Information (PHI) that must be protected under healthcare privacy regulations.
  * **How It Works:** Patient identifiers (such as MRN and SSN) are pseudonymized using **SHA-256 cryptographic hashing**, allowing records to be linked across all three systems without revealing the patient's real identity. Personal details like names, phone numbers, and emails are masked before reaching reporting.
* **Centralized Governance with Unity Catalog:**
  * **Unity Catalog** manages security across the **Silver and Gold layers**, enforcing role-based access control, dynamic column masking for BI users, and end-to-end data lineage for healthcare compliance audits.

---

### Step 4: Unified Analytics & Decision-Making (Power BI)
The **Gold Layer** connects directly to **Power BI**, giving practitioners, clinical teams, and leadership a single, reliable dashboard to view complete patient journeys, visit trends, and operational performance across all three platforms.

---

## 👤 Author

**Venkatesh C M**  
*Data Engineer | Azure Data Factory • Azure Databricks • PySpark • SQL • Power BI*  
📍 Bengaluru, Karnataka, India  
🔗 [LinkedIn](https://www.linkedin.com/in/venkatesh-c-m-348314290) | 💻 [GitHub](https://github.com/VENKY-365) | 📧 `venkateshcm108@gmail.com`
