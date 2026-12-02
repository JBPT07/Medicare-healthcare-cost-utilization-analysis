# Data Dictionary

This document describes the two final analytical tables used in the Medicare Cost & Utilization Analysis project.

## 1. Beneficiary_Table

**Granularity:** One row per beneficiary per reporting year.

**Current row count:** 343,644 beneficiary-year records.

**Primary analytical key:** `Beneficiary_Year_ID`

| Field | Description | Analytical Use |
|---|---|---|
| `Beneficiary_Year_ID` | Composite beneficiary-year identifier | Primary join key to claims and denominator for beneficiary-year metrics |
| `Beneficiary_ID` | Synthetic Medicare beneficiary identifier | Tracks a beneficiary across reporting years |
| `Birthdate` | Beneficiary date of birth | Used to calculate age |
| `Deathdate` | Beneficiary death date when available | Retained as a beneficiary attribute |
| `Gender` | Mapped beneficiary sex category | Demographic segmentation |
| `Race` | Mapped beneficiary race category | Demographic segmentation |
| `State` | Mapped geographic category | State/geographic analysis |
| `ESRD_Indicator` | Binary ESRD indicator | Chronic-condition segmentation |
| `Alzheimer_Indicator` | Binary Alzheimer’s disease indicator | Chronic-condition segmentation |
| `CHF_Indicator` | Binary congestive heart failure indicator | Chronic-condition segmentation |
| `CKD_Indicator` | Binary chronic kidney disease indicator | Chronic-condition segmentation |
| `Cancer_Indicator` | Binary cancer indicator | Chronic-condition segmentation |
| `COPD_Indicator` | Binary COPD indicator | Chronic-condition segmentation |
| `Depression_Indicator` | Binary depression indicator | Chronic-condition segmentation |
| `Diabetes_Indicator` | Binary diabetes indicator | Chronic-condition segmentation |
| `IHD_Indicator` | Binary ischemic heart disease indicator | Chronic-condition segmentation |
| `Osteoporosis_Indicator` | Binary osteoporosis indicator | Chronic-condition segmentation |
| `Osteoarthritis_Indicator` | Binary rheumatoid/osteoarthritis indicator | Chronic-condition segmentation |
| `TIA_Indicator` | Binary stroke/TIA indicator used in the project | Chronic-condition segmentation |
| `Inpatient_Reimbursement` | Beneficiary-level inpatient reimbursement field | Beneficiary reimbursement context |
| `Outpatient_Reimbursement` | Beneficiary-level outpatient reimbursement field | Beneficiary reimbursement context |
| `Year` | Reporting year | Time segmentation |
| `Age` | Age calculated relative to reporting year | Demographic analysis |
| `Age_Group` | Derived age category | Population segmentation |
| `Chronic_Condition_Count` | Count of chronic-condition indicators present | Multimorbidity analysis |
| `High_Risk_Flag` | Derived exploratory risk flag | Risk segmentation |

### Age Groups

The final table includes:

- Under 65
- 65–74
- 75–84
- 85

### High-Risk Flag

In the final analytical database, the observed rule is:

- `N` for 0–2 chronic conditions
- `Y` for 3 or more chronic conditions

This is an exploratory project rule and is **not** a validated clinical risk model.

---

## 2. Claims_Table

**Granularity:** One row per retained claim record.

**Current row count:** 846,174 claims.

**Claim identifier:** `Claim_ID`

| Field | Description | Analytical Use |
|---|---|---|
| `Beneficiary_ID` | Synthetic beneficiary identifier | Beneficiary-level aggregation |
| `Claim_ID` | Claim identifier | Claim counting and claim-level analysis |
| `Claim_Start_Date` | Beginning date of claim/service period | Time analysis |
| `Claim_End_Date` | Ending date of claim/service period | Time analysis |
| `Provider_ID` | Provider identifier | Provider-level aggregation |
| `Claim_Payment_Amount` | Medicare claim payment amount | Core spending metric |
| `Claim_Type` | Inpatient or Outpatient | Site-of-care comparison |
| `Claim_Admission_Date` | Inpatient admission date when available | Inpatient episode analysis |
| `Claim_Discharge_Date` | Inpatient discharge date when available | Inpatient episode analysis |
| `Beneficiary_Year_ID` | Beneficiary-year identifier assigned to the claim | Join key to beneficiary attributes |

### Claim Types

- Inpatient
- Outpatient

Outpatient claims do not contain inpatient admission/discharge information, so those fields remain null where not applicable.

---

## 3. Chronic-Condition Coding

The final analytical table uses binary indicators:

- `0` = condition not flagged
- `1` = condition flagged

The project includes:

- ESRD
- Alzheimer’s disease
- Congestive heart failure
- Chronic kidney disease
- Cancer
- COPD
- Depression
- Diabetes
- Ischemic heart disease
- Osteoporosis
- Rheumatoid/Osteoarthritis
- Stroke/TIA

Beneficiaries may have multiple conditions simultaneously. Therefore, condition-specific claims and payment totals overlap and should not be summed as if the groups were mutually exclusive.

---

## 4. Important Data-Quality Notes

- `Beneficiary_Year_ID` is unique in the final `Beneficiary_Table`.
- `Claim_ID` is unique in the current final `Claims_Table`.
- Some claims do not match a beneficiary-year record on `Beneficiary_Year_ID`; this is documented in [Methodology & Limitations](methodology_and_limitations.md).
- The final `State` field contains a value labeled `Africa`. It should be treated as a mapping/data-quality item rather than interpreted as a U.S. state result until reconciled.
- The final `Race` field contains missing values, so race-based findings are not used as headline results in the current portfolio.
