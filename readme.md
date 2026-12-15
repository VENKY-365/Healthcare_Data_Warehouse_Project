Copy and paste the complete Markdown below directly into your GitHub `README.md` file:

```markdown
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

```

> *Tip: If you export a custom architecture image, save it as `docs/images/architecture_diagram.png` and link it right above this diagram.*

---

## 🔄 3. Industry-Standard Ingestion Design (2 Dedicated Pipelines)

Instead of hardcoding separate pipelines for every table, this platform uses a **metadata-driven design** split into **two dedicated Azure Data Factory pipelines**—matching real-world enterprise best practices for reliability, monitoring, and cost control:

```mermaid
flowchart TD
    subgraph FULL["📅 Pipeline 1: Daily Full Load (pl_full_load)"]
        F1["1. Read Config Table\n(Master & Reference Tables)"] --> F2["2. Loop Through Tables\n(Doctors, Departments, Payers)"]
        F2 --> F3["3. Copy Complete Snapshot\nto Bronze Layer"]
    end

    subgraph INC["⏱️ Pipeline 2: Hourly Incremental Load (pl_incremental_load)"]
        I1["1. Read Config & Last Timestamp\n(High-Volume Tables)"] --> I2["2. Loop Through Tables\n(Visits, Vitals, Insurance Claims)"]
        I2 --> I3["3. Copy Only New or Updated Rows\nSince Last Run"]
        I3 --> I4["4. Save New Timestamp\nfor Next Hourly Run"]
    end

    style FULL fill:#f3e8ff,stroke:#7e22ce,stroke-width:2px,color:#4c1d95
    style INC fill:#dcfce7,stroke:#15803d,stroke-width:2px,color:#14532d

```

| Pipeline Name | Schedule | Target Tables | Why This Approach Is Used |
| --- | --- | --- | --- |
| **`pl_full_load`** | Once Daily | Small reference tables (Departments, Providers, Insurance Payers, Diagnosis Codes) | Master lists rarely change during the day; a clean daily refresh keeps data simple and accurate. |
| **`pl_incremental_load`** | Every Hour | High-volume transactional tables (Patient Visits, ICU Observations, Claims) | Fetches only newly added or modified records using watermark timestamps—making pipelines fast and cost-efficient. |

---

## 🧬 4. Healthcare Interoperability (FHIR R4) & Patient Privacy (HIPAA + Data Masking)

A core highlight of this project is handling real-world healthcare compliance inside the **Silver Layer** before any data reaches business reporting:

### 🔗 Why We Implemented HL7 FHIR R4 (And What Problem It Solves)

* **The Problem It Solves:** Each source database speaks a different "data language." For example, the hospital database records gender as `M/F`, the clinic database uses `1/2`, and the billing system uses `Male/Female`—alongside conflicting date formats and visit codes. Merging them directly causes broken dashboards and duplicate patient records.
* **How We Used It:** We implemented **[HL7 FHIR R4](https://hl7.org/fhir/R4/) (Fast Healthcare Interoperability Resources)**—the global standard for healthcare data exchange—as a **"universal translator"** in Azure Databricks. All incoming records from the three SQL Server databases are mapped into unified, standard healthcare entities (`Patient`, `Encounter`, `Observation`, and `Claim`), allowing clinical and billing teams to analyze the complete patient journey seamlessly.

### 🔐 Why We Implemented HIPAA Compliance & Data Masking

* **The Problem It Solves:** Healthcare data contains strictly regulated **Protected Health Information (PHI)** such as patient names, Social Security Numbers (SSNs), email addresses, phone numbers, and exact dates of birth. Exposing these details in analytics dashboards violates healthcare privacy laws.
* **How We Used It:** Following **[HIPAA Safe Harbor](https://www.hhs.gov/hipaa/for-professionals/special-topics/de-identification/index.html)** guidelines, our pipeline enforces automated **Data Masking** and governance via **Unity Catalog**:
* **Encrypted Patient Tokens:** Direct identifiers (`MRN`, `SSN`) are converted into irreversible encrypted tokens so analysts can link a patient's hospital stay with their insurance claim without ever seeing their real identity.
* **PII Redaction & Generalization:** Names, phone numbers, and emails are masked (`***-MASKED-***`), ZIP codes are generalized to 3 digits, and ages above 89 are grouped into a `90+` category.
* **Data Quality Quarantine:** Any incomplete or invalid records (such as missing patient IDs or negative claim amounts) are automatically separated into a quarantine table for review without breaking the main analytics pipeline.



---

## ⚡ 5. Medallion Lakehouse Architecture (Bronze → Silver → Gold)

| Layer | Purpose | Key Activities |
| --- | --- | --- |
| **🟫 Bronze Layer** *(Raw Landing)* | Exact historical archive of source data | Stores untouched extracts from all 3 SQL Server databases in compressed **Parquet** format, organized by source, table, and date for easy auditing and reprocessing. |
| **🥈 Silver Layer** *(Clean & Compliant)* | Single source of truth for healthcare data | Filters out corrupted rows, standardizes schemas into **HL7 FHIR R4**, and applies **HIPAA Safe Harbor data masking** to protect patient identity. |
| **🥇 Gold Layer** *(Business Ready)* | Fast, analytics-optimized data model | Organizes clean data into a **Star Schema** (Fact & Dimension tables) tracking historical changes (SCD Type 2) in patient insurance plans and hospital departments. |

---

## 📊 6. Power BI Executive Dashboard & Business Impact

The Gold Layer connects directly to **Power BI** to give hospital executives and operations leaders instant visibility into clinical quality and financial performance:

* **🏥 30-Day Hospital Readmission Rate:** Tracks how often discharged patients return within 30 days, helping clinical teams improve follow-up care and reduce penalties.
* **🛏️ Average Length of Stay (ALOS):** Measures inpatient bed utilization across hospital departments to optimize staffing and bed availability.
* **💰 First-Pass Claim Denial Rate:** Identifies why insurance claims get rejected by payer and procedure type, accelerating revenue recovery.
* **📈 Net Collection & Patient Volume Trends:** Compares billed amounts against actual insurance reimbursements across inpatient and outpatient locations.

---

## 📂 7. Repository Structure

```text
healthcare-data-warehouse/
├── README.md                          # High-level project documentation & architecture
├── docs/
│   ├── images/                        # Architecture & dashboard visuals
│   └── fhir_r4_mapping_guide.md       # Source-to-FHIR R4 field standardization rules
├── adf/
│   └── pipelines/
│       ├── pl_full_load.json          # Daily full refresh pipeline for master tables
│       └── pl_incremental_load.json   # Hourly watermark pipeline for transactional data
├── databricks/
│   ├── 01_bronze_to_silver_fhir.py    # Data quality checks, FHIR R4 mapping & HIPAA masking
│   └── 02_silver_to_gold_star.py      # Star Schema Fact & Dimension table builder
└── powerbi/
    └── executive_kpi_definitions.md   # Business definitions for clinical & billing metrics

```

---

## 👤 Author

**Venkatesh C M**

*Data Engineer | Azure Data Factory • Azure Databricks • Microsoft Fabric • PySpark • SQL • Power BI*

📍 Bengaluru, Karnataka, India

🔗 [LinkedIn](https://www.linkedin.com/in/venkatesh-c-m-348314290) | 💻 [GitHub](https://www.google.com/search?q=https://github.com/VENKY-365) | 📧 `venkateshcm108@gmail.com`

```

```
