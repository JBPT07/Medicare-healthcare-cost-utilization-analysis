# Methodology & Limitations

This document explains how the project approaches descriptive healthcare payer analytics and how the results should be interpreted.

## 1. Analytical Objective

The project evaluates:

- Healthcare spending concentration
- Inpatient vs. outpatient cost differences
- Beneficiary utilization patterns
- Geographic and age-based variation
- Chronic-condition prevalence and intensity
- Multimorbidity and exploratory risk segmentation

The central business question is:

**Which Medicare beneficiary populations and chronic conditions are associated with the highest healthcare cost and utilization?**

---

## 2. Analytical Workflow

The project follows five stages:

1. **Data profiling** — Review structure, keys, missingness, duplicates, dates, cost fields, and chronic-condition variables.
2. **Data cleaning / ETL** — Standardize and integrate beneficiary and claims files in Power Query.
3. **SQL analysis** — Calculate cost, utilization, population, chronic-condition, and multimorbidity metrics.
4. **Power BI visualization** — Present validated patterns in an interactive dashboard.
5. **Business interpretation** — Translate findings into business questions, recommended next analyses, and conditional payer actions.

---

## 3. Units of Analysis

### Claim Level

Used for:

- Claim volume
- Claim payment
- Inpatient/outpatient comparison
- Claim cost bands
- High-cost claim analysis

### Beneficiary Level

Used for:

- Period chronic-condition prevalence
- Multi-year beneficiary profiling

### Beneficiary-Year Level

Used for:

- State comparisons
- Age-group comparisons
- Annual population segmentation
- Multimorbidity analysis

These units are not interchangeable.

---

## 4. Association, Not Causation

The analysis is descriptive.

Preferred language includes:

- associated with
- higher among
- concentrated in
- suggests
- indicates

The analysis does **not** prove that:

- a chronic condition caused a specific claim payment,
- an inpatient admission was avoidable,
- a provider behaved inappropriately,
- a beneficiary should receive a particular clinical intervention,
- a proposed care-management strategy would reduce cost.

Those conclusions require additional clinical, operational, or causal analysis.

---

## 5. Claims Are Billing Records

A claim should not automatically be interpreted as a unique visit, admission, or clinical episode.

Therefore:

- Claim volume is used as a utilization proxy.
- Inpatient episode analysis should use admission/discharge logic when needed.
- Repeated claims should not automatically be labeled repeated hospitalizations.

---

## 6. Join and Denominator Effects

The final database contains:

- **343,644 beneficiary-year records**
- **846,174 claims**

Relationship validation identified:

- **149,169 beneficiary-year records without a matched claim**
- **1,076 claims without a matched beneficiary-year record on `Beneficiary_Year_ID`**

Therefore:

- A LEFT JOIN population analysis can retain zero-claim beneficiary-years.
- An INNER JOIN analysis excludes beneficiary-years without matched claims.
- A claims-only analysis may include claim records not represented in a joined beneficiary-year result.

Rates and averages should always be interpreted according to the population included by the query.

---

## 7. Chronic-Condition Overlap

Beneficiaries may have several chronic-condition flags simultaneously.

Therefore:

- IHD-associated claims may also appear in diabetes-associated claims.
- CKD-associated claims may also appear in ESRD-associated analyses.
- Condition-specific claim/payment totals should not be summed to estimate total project spending.

Condition results represent overlapping population views.

---

## 8. Chronic-Condition Denominator Alignment

The saved prevalence query uses unique beneficiaries across the study period.

The saved utilization-by-condition query joins condition-positive beneficiary-years to claims but uses unique beneficiaries ever flagged with the condition as its denominator.

As a result, reported condition-level claims-per-beneficiary and cost-per-beneficiary metrics are useful descriptive comparisons but are not fully aligned annual beneficiary-year rates.

A stronger future version should calculate:

```text
Condition-positive claims
/
Condition-positive beneficiary-years
```

within the same observation period.

---

## 9. Multimorbidity Interpretation

The multimorbidity query uses an INNER JOIN between beneficiaries and claims.

Therefore, beneficiary-years without matched claims are excluded from those cost/utilization rates.

The current results describe **claim-active beneficiary-years**, not the entire beneficiary-year population.

The relationship between higher condition count and higher cost/utilization is descriptive and should not be presented as a validated predictive model.

---

## 10. Small-Sample Groups

The highest chronic-condition-count groups contain relatively few observations.

The original analysis included:

- 338 beneficiary-years with 11 chronic conditions
- 43 beneficiary-years with 12 chronic conditions

Extreme averages in these groups should therefore be interpreted cautiously.

For portfolio communication, comparisons such as 0, 6, and 10 conditions are easier to defend than relying on the 12-condition group.

---

## 11. Negative Payments

Negative claim payments were retained because they may represent legitimate adjustments, reversals, recoveries, or accounting corrections.

The final analytical database contains:

- **2,616 negative claim-payment rows**
- Approximately **0.31% of claims**

The historical ETL log reports a different approximate percentage. That discrepancy should be reconciled before presenting a percentage externally.

---

## 12. Geographic Limitations

Total state spending is influenced by population size.

State comparisons should therefore consider:

- Cost per beneficiary-year
- Claims per beneficiary-year
- Average cost per claim
- Inpatient share
- Population size

The final `State` field also contains a value labeled `Africa`. It should be treated as a mapping/data-quality item until reconciled.

Because DE-SynPUF is synthetic, state rankings should not be presented as real Medicare market performance.

---

## 13. Date and Observation-Period Limitations

Beneficiary records cover 2008–2010.

The current claims table contains service dates from **2007-11-27 through 2010-12-31**, including a small number of 2007-dated claims.

This should be considered when interpreting:

- Year-over-year trends
- Claim-year assignment
- Beneficiary-year matching

A beneficiary-year record also does not necessarily imply identical full-year exposure for every beneficiary.

---

## 14. Synthetic Data

CMS DE-SynPUF data is synthetic.

The project demonstrates:

- Healthcare analytical reasoning
- SQL skills
- Data modeling
- KPI design
- Power BI communication
- Payer-oriented business interpretation

The resulting rates, rankings, and spending amounts should not be presented as current real-world Medicare benchmarks.

---

## 15. Scope Limitations

The project does not attempt to:

- Diagnose patients
- Predict individual clinical outcomes
- Confirm fraud, waste, or abuse
- Prove preventable admissions
- Estimate causal program savings
- Build a validated clinical risk model
- Perform machine learning

---

## 16. Recommendation Framework

To avoid generic recommendations, business implications are structured as:

```text
Finding
→ Interpretation
→ Business Question
→ Recommended Next Analysis
→ Potential Business Action
→ KPI / Measurement
```

Potential actions are conditional on what additional analysis confirms.

For example:

- High inpatient spending does not automatically justify reducing admissions.
- High utilization does not automatically indicate unnecessary care.
- High-cost beneficiaries do not automatically require case management.
- High chronic-condition prevalence does not imply the same intervention for every condition.

This framework keeps the portfolio analytically defensible and closer to real healthcare payer decision-making.

---

## 17. Reproducibility

Supporting materials are available elsewhere in the repository:

- [Data Profiling](../Data%20Profiling/Data_Profiling.md)
- [ETL Documentation](../Data/Raw%20Data/ETL%20Documentation.md)
- [SQL Analysis](../SQL%20analysis/)
- [Insights & Reporting](../Insights%20and%20reporting/Insights_Reporting.md)
- [Power BI Dashboard](../Power%20BI%20Dashboard/)

Each headline result should be traceable to a documented KPI definition and SQL query before it is used in the main README, dashboard, LinkedIn post, or interview presentation.
