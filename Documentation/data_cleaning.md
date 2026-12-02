# Data Cleaning & ETL

This document summarizes the cleaning, transformation, integration, and feature-engineering workflow used to prepare the CMS Medicare DE-SynPUF data for SQL analysis and Power BI.

The ETL work was performed primarily in **Power Query**.

## 1. Data Sources Prepared

The project used:

- Beneficiary Summary files for 2008, 2009, and 2010
- Inpatient Claims files
- Outpatient Claims files

The workflow was designed to standardize the data while preserving valid business records.

---

## 2. Beneficiary Data Preparation

### Data Ingestion

The annual Beneficiary Summary files were imported separately.

### Schema Standardization

Key columns were renamed for readability and consistency.

| Original Field | Final Field |
|---|---|
| `DESYNPUF_ID` | `Beneficiary_ID` |
| `BENE_BIRTH_DT` | `Birthdate` |
| `BENE_DEATH_DT` | `Deathdate` |
| `BENE_SEX_IDENT_CD` | `Gender` |
| `BENE_RACE_CD` | `Race` |
| `MEDREIMB_IP` | `Inpatient_Reimbursement` |
| `MEDREIMB_OP` | `Outpatient_Reimbursement` |

### Value Mapping

Categorical source codes were mapped into analytical labels.

Examples include:

- Gender codes mapped to descriptive categories
- Race codes mapped to descriptive categories
- Chronic-condition flags converted into binary analytical indicators

### Data Integration

The 2008–2010 beneficiary files were appended into one consolidated table.

A reporting-year field was retained so the same beneficiary could be represented separately in each observation year.

### Feature Engineering

| Feature | Purpose |
|---|---|
| `Beneficiary_Year_ID` | Creates a beneficiary-year analytical key |
| `Age` | Measures age relative to the applicable reporting year |
| `Age_Group` | Supports age-based population segmentation |
| `Chronic_Condition_Count` | Measures multimorbidity burden |
| `High_Risk_Flag` | Supports exploratory risk segmentation |

### Age Correction

An early age calculation used the current date and produced implausible ages.

Age was recalculated using the corresponding dataset observation year (2008–2010).

### Beneficiary-Level Reimbursement Treatment

The ETL log documents negative values in beneficiary reimbursement fields.

For those beneficiary-level reimbursement fields, negative values were replaced with zero and flagged during cleaning to prevent distortion of beneficiary reimbursement summaries.

---

## 3. Claims Data Preparation

### Data Ingestion

Inpatient and outpatient claims were imported and standardized separately.

### Schema Standardization

| Original Field | Final Field |
|---|---|
| `DESYNPUF_ID` | `Beneficiary_ID` |
| `CLM_ID` | `Claim_ID` |
| `PRVDR_NUM` | `Provider_ID` |
| `CLM_FROM_DT` | `Claim_Start_Date` |
| `CLM_THRU_DT` | `Claim_End_Date` |
| `CLM_ADMSN_DT` | `Claim_Admission_Date` |
| `NCH_BENE_DSCHRG_DT` | `Claim_Discharge_Date` |
| `CLM_PMT_AMT` | `Claim_Payment_Amount` |

### Data Types

- Date fields were converted to date-compatible values.
- Payment fields were converted to numeric values.
- Identifier fields were retained as text where appropriate.

### Duplicate Review

Repeated claim identifiers were identified during profiling.

Only records determined to be exact duplicates were removed. Valid business records were preserved.

The current final `Claims_Table` contains unique `Claim_ID` values.

### Missing Claim Dates

Claims without a valid `Claim_Start_Date` were removed because a service date is required for time-based analysis.

### Claims Integration

The cleaned inpatient and outpatient datasets were appended into one consolidated claims table.

A `Claim_Type` field distinguishes:

- Inpatient
- Outpatient

Admission and discharge dates remain null for outpatient claims because those fields are not applicable.

---

## 4. Negative Claim Payments

Negative `Claim_Payment_Amount` records were retained because they may represent legitimate adjustments, reversals, recoveries, or other accounting corrections.

The final analytical database contains:

- **2,616 negative claim-payment rows**
- Approximately **0.31% of all claim rows**

The historical ETL log contains a different approximate percentage. The final database count above should be used as the current validated value unless the ETL definition is reconciled.

---

## 5. Final Analytical Tables

### Beneficiary_Table

- 343,644 beneficiary-year records
- Demographics
- Chronic-condition indicators
- Beneficiary reimbursement fields
- Derived age and risk variables

### Claims_Table

- 846,174 claim records
- Inpatient and outpatient claims
- Claim payment
- Provider
- Service dates
- Claim type
- Beneficiary-year linkage

---

## 6. Validation Performed

Validation included:

- Row-count checks
- Duplicate checks
- Null-key checks
- Date-range checks
- Negative-payment checks
- Beneficiary/claim relationship checks
- Validation of age and multimorbidity features
- Review of inpatient/outpatient claim counts

Additional SQL quality checks are available in:

[00_Data_Quality_Checks.sql](../SQL%20analysis/00_Data_Quality_Checks.sql)

The full historical ETL log is available in:

[ETL Documentation](../Data/Raw%20Data/ETL%20Documentation.md)
