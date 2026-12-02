# Data Model

The final analytical model contains one beneficiary-year table and one consolidated claims table.

## 1. Model Overview

```text
Beneficiary_Table
  one row per beneficiary-year
          |
          | Beneficiary_Year_ID
          | 1-to-many analytical relationship
          v
Claims_Table
  one row per retained claim
```

The primary analytical relationship is:

```text
Beneficiary_Table.Beneficiary_Year_ID
        =
Claims_Table.Beneficiary_Year_ID
```

---

## 2. Table Granularity

### Beneficiary_Table

**Grain:** Beneficiary-year.

A beneficiary may appear in more than one reporting year.

Therefore:

- `Beneficiary_ID` is not expected to be unique across the complete table.
- `Beneficiary_Year_ID` is the appropriate key for annual beneficiary-to-claim joins.

Current table size:

- **343,644 rows**
- **343,644 distinct Beneficiary_Year_ID values**

### Claims_Table

**Grain:** Retained claim record.

Current table size:

- **846,174 rows**
- **846,174 distinct Claim_ID values**

---

## 3. Why Beneficiary-Year Matters

Several project KPIs use a beneficiary-year denominator instead of counting unique people across the entire study period.

For example:

```text
Cost per Beneficiary-Year
=
Total Claim Payments
/
Distinct Beneficiary_Year_ID
```

This aligns cost and utilization with the project’s annual beneficiary observation structure.

---

## 4. Join Behavior

### LEFT JOIN

Used when the population should remain visible even if a beneficiary-year has no matched claim.

Examples:

- Population distribution
- State population share
- Age-group population share

### INNER JOIN

Used when the analysis specifically examines beneficiary-years with matched claims.

Examples:

- Multimorbidity cost/utilization
- Condition-associated claim activity
- Claim-active beneficiary profiling

The join type changes the denominator and therefore changes interpretation.

---

## 5. Relationship Validation

Validation of the final SQLite database identified:

- **149,169 beneficiary-year records without a matched claim**
- **1,076 claims without a matched beneficiary-year record on `Beneficiary_Year_ID`**

Therefore:

- Claims-only analyses
- LEFT JOIN population analyses
- INNER JOIN beneficiary analyses

do not necessarily use the same population.

This should be considered whenever rates or averages are compared.

---

## 6. Time Structure

Beneficiary records cover:

- 2008
- 2009
- 2010

The current claims table contains `Claim_Start_Date` values from:

- **2007-11-27**
- through **2010-12-31**

The presence of a small number of 2007-dated claims should be considered in annual trend calculations and beneficiary-year matching.

---

## 7. Chronic-Condition Structure

Chronic conditions are stored as independent binary indicators.

A beneficiary may belong to several condition groups simultaneously.

For example, the same beneficiary may be counted in:

- Diabetes
- CHF
- CKD
- IHD

Condition-specific claims and payments are therefore overlapping analytical views.

They should not be added together to estimate total utilization or total spending.

---

## 8. Analytical Uses

The model supports:

- Claim-level cost analysis
- Inpatient/outpatient comparisons
- Beneficiary utilization aggregation
- Age segmentation
- Geographic segmentation
- Chronic-condition analysis
- Multimorbidity analysis
- High-cost and high-utilization profiling

The project is designed for descriptive payer analytics rather than clinical prediction.
