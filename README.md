# Medicare Cost & Utilization Analysis

**Healthcare Payer Analytics | CMS Medicare DE-SynPUF (2008–2010)**

**Author:** Johan Plasencia Toribio  
**Core tools:** SQL (SQLite) · Power Query · Power BI  
**Project type:** End-to-end healthcare analytics portfolio case study

## Executive Summary

This project examines how Medicare claim payments and healthcare utilization vary across care settings, beneficiary populations, and chronic-condition groups. It simulates a healthcare payer analytics workflow to identify spending concentration, characterize high-utilization populations, and inform the design of further cost-management and care-coordination analyses.

**Main business question:** Which Medicare beneficiary populations and chronic conditions are associated with the highest healthcare cost and utilization?

| Dataset / KPI | Result |
|---|---:|
| Unique beneficiaries | 116,352 |
| Beneficiary-year records | 343,644 |
| Inpatient and outpatient claim records | 846,174 |
| Total included Medicare claim payments | $846.1M |
| Inpatient share of payments | 75.26% |
| Top 10% of claim-active beneficiaries' share of payments | 50.52% |

*Results refer to the synthetic project dataset, not actual Medicare performance or current national benchmarks. Cost refers to included claim payments, not all healthcare expenditures.*

## Dashboard Preview

![Medicare Cost and Utilization Overview](Power%20BI%20Dashboard/Screenshots/Medicare%20Cost%20and%20Utilization%20Overview.jpeg)

The Power BI dashboard presents five analytical views:

| Dashboard page | Focus |
|---|---|
| [Cost and Utilization Overview](Power%20BI%20Dashboard/Screenshots/Medicare%20Cost%20and%20Utilization%20Overview.jpeg) | High-level spending and utilization metrics |
| [Cost Analysis](Power%20BI%20Dashboard/Screenshots/Medicare%20Cost%20Analysis.jpeg) | Payment distribution and spending concentration |
| [Utilization Analysis](Power%20BI%20Dashboard/Screenshots/Medicare%20Utilization%20Analysis.jpeg) | Claim activity and utilization patterns |
| [Population Analysis](Power%20BI%20Dashboard/Screenshots/Medicare%20Population%20Analysis.jpeg) | Beneficiary demographic and geographic variation |
| [Chronic Conditions and High-Risk Beneficiaries](Power%20BI%20Dashboard/Screenshots/Medicare%20Chronic%20Conditions%20and%20High-Risk%20Beneficiaries.jpeg) | Chronic-condition burden and exploratory risk segmentation |

[View all dashboard files](Power%20BI%20Dashboard/) · [View screenshots](Power%20BI%20Dashboard/Screenshots/)

## Key Findings and Business Implications

| Finding | Business implication and recommended next step |
|---|---|
| **Inpatient spending concentration:** Inpatient claims represented 7.88% of claim records but 75.26% of included payments. | Examine inpatient payment distributions, lengths of stay, and repeated episodes. If specific patterns reveal reviewable coordination needs, evaluate targeted transition-of-care support. |
| **High-cost beneficiaries:** The top 10% of claim-active beneficiaries by total payments accounted for 50.52% of payments. | Compare this cohort with the top 10% by claim volume to distinguish expensive episodes from persistent high utilization. Use the resulting profiles to guide focused review. |
| **High-cost claims:** Claims with payments of $10,000 to less than $50,000 represented 2.53% of claim records and 42.87% of payments. | Examine the mix of care settings, providers, and episode characteristics to understand payment intensity. Additional diagnosis or procedure detail may be needed. |
| **Utilization concentration:** The top 10% of claim-active beneficiaries by claim volume accounted for 28.85% of claims. | Evaluate persistence across years and the overlap with high-cost beneficiaries before selecting a utilization-management pathway. |
| **Population variation:** Total spending and spending per beneficiary-year reveal different patterns across age and geographic groups. | Separate claim frequency from payment per claim, and compare groups with similar age and chronic-condition burden before interpreting geographic differences. |
| **Chronic-condition burden:** IHD (63.35%), diabetes (55.20%), and CHF (51.09%) were the most prevalent condition flags across the study period. | Estimate outreach scale and assess overlap between common conditions before defining eligibility for coordinated population-health services. |
| **Multimorbidity:** Among claim-active beneficiary-years, average payments increased from $740 with zero flagged conditions to $7,392 with six and $21,537 with ten. | Evaluate condition-count strata alongside prior utilization as candidate screening variables. Validate performance on later-year outcomes before proposing an operational rule. |

### Multimorbidity and Spending Intensity

| Flagged chronic conditions | Claims per beneficiary-year | Payments per beneficiary-year |
|---:|---:|---:|
| 0 | 2.13 | $739.93 |
| 6 | 5.94 | $7,391.60 |
| 10 | 9.56 | $21,536.86 |

The analysis shows that beneficiaries with greater chronic-condition burden are associated with both higher claim frequency and higher payment intensity. These are descriptive associations within matched, claim-active beneficiary-years, not a validated risk prediction model.

[Read the full findings, interpretations, proposed actions, and evaluation KPIs](Insights%20and%20reporting/Insights_Reporting.md).

## Data and Methodology

The project uses the CMS Medicare Data Entrepreneurs' Synthetic Public Use File (DE-SynPUF) data, obtained through Kaggle. The beneficiary observation years are 2008–2010; a small number of claim start dates fall in 2007.

### Analytical workflow

1. **Data profiling:** reviewed data grain, identifiers, missing values, duplicates, dates, payment fields, and chronic-condition flags.
2. **Data preparation (Power Query):** standardized field names and types, mapped categorical values, appended annual beneficiary files and inpatient/outpatient claims, and derived age groups and chronic-condition counts.
3. **Data modeling (SQLite):** linked claims to beneficiary-year attributes using `Beneficiary_Year_ID`.
4. **SQL analysis:** performed data-quality checks, cohort segmentation, aggregation, payment concentration analysis, and comparisons across population groups.
5. **Power BI:** developed dashboard pages for cost, utilization, population, and chronic-condition analysis.
6. **Business reporting:** documented findings, interpretation, next analytical steps, potential payer actions, and measurement approaches.

### Analytical data model

```mermaid
erDiagram
    Beneficiary_Table ||--o{ Claims_Table : "Beneficiary_Year_ID (matched records)"
    Beneficiary_Table {
        string Beneficiary_Year_ID
        string Beneficiary_ID
        string Age_Group
        string State
        int Chronic_Condition_Count
    }
    Claims_Table {
        string Claim_ID
        string Beneficiary_Year_ID
        string Claim_Type
        number Claim_Payment_Amount
        date Claim_Start_Date
    }
```

The beneficiary table has one row per beneficiary-year; the claims table has one row per retained claim record. Some records do not match across the two tables, so the selected join and denominator matter when interpreting results.

[Data dictionary](Documentation/data_dictionary.md) · [Data model](Documentation/data_model.md) · [ETL documentation](Documentation/data_cleaning.md) · [KPI definitions](Documentation/kpi_definitions.md)

## SQL Analysis

The SQL scripts use SQLite syntax and demonstrate joins, CTEs, conditional aggregation, window functions, ranking, distinct counts, and segmentation.

| Script | Analytical purpose |
|---|---|
| [00 — Data Quality Checks](SQL%20analysis/00_Data_Quality_Checks.sql) | Validate counts, key quality, dates, relationships, and payment values |
| [01 — Dataset Overview](SQL%20analysis/01_Dataset_Overview.sql) | Establish population, claims, payment, and provider baselines |
| [02 — Cost Analysis](SQL%20analysis/02_Cost_Analysis.sql) | Compare care settings, payment bands, and high-cost segments |
| [03 — Utilization Analysis](SQL%20analysis/03_Utilization_Analysis.sql) | Analyze claim frequency, distribution, and high-utilization beneficiaries |
| [04 — Population Analysis](SQL%20analysis/04_Population_Analysis.sql) | Compare cost and utilization across population groups |
| [05 — Chronic Condition Analysis](SQL%20analysis/05_Chronic_Condition_Analysis.sql) | Measure period prevalence and condition-associated payments and claims |
| [06 — Multimorbidity Analysis](SQL%20analysis/06_Multimorbidity_Analysis.sql) | Assess utilization and payment intensity by condition count |

To reproduce the SQL analysis, prepare the source data using the documented ETL workflow, load the two analytical tables into SQLite, and execute the scripts in order. Some source-to-table transformation details may require access to the original Power Query setup; the repository documents the workflow but does not include the complete final SQLite database.

## Repository Navigation

| Section | Contents |
|---|---|
| [Documentation](Documentation/README.md) | Data dictionary, cleaning, model, KPI definitions, methodology, and limitations |
| [Data Profiling](Data%20Profiling/Data_Profiling.md) | Initial source-data and quality assessment |
| [Data](Data/) | Source-data notes and detailed ETL log |
| [SQL Analysis](SQL%20analysis/) | Seven SQL analysis scripts |
| [Power BI Dashboard](Power%20BI%20Dashboard/) | Report template and dashboard screenshots |
| [Insights and Reporting](Insights%20and%20reporting/Insights_Reporting.md) | Detailed findings and proposed business responses |

## Limitations

- DE-SynPUF is historical, synthetic data; results demonstrate analytical methods rather than actual Medicare performance.
- Claim records are billing records, not necessarily unique visits or hospitalizations. Included payments do not represent all healthcare spending.
- Condition groups overlap; their payments and claims cannot be summed as independent categories. Period prevalence and beneficiary-year metrics use different denominators.
- Multimorbidity results exclude beneficiary-years without matched claims. Unmatched claims and small cohorts also require consideration.
- Findings establish associations, not causation, preventability, fraud, or intervention effectiveness. No program savings or clinical outcomes have been demonstrated.

[Full methodology and limitations](Documentation/methodology_and_limitations.md)

---

**Johan Plasencia Toribio**  
Healthcare Analytics Portfolio | SQL · Power Query · Power BI
