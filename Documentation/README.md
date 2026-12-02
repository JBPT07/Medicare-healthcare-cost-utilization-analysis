# Project Documentation

This folder contains the supporting documentation for the **Medicare Cost & Utilization Analysis Using CMS DE-SynPUF** portfolio project.

Its purpose is to make the analysis easier to review, reproduce, and defend in a technical or business interview by documenting how the data was prepared, modeled, measured, and interpreted.

## Documentation Map

| Document | Purpose |
|---|---|
| [Data Dictionary](data_dictionary.md) | Defines the final analytical tables, important fields, and derived variables used in the project. |
| [Data Cleaning & ETL](data_cleaning.md) | Summarizes the Power Query cleaning, integration, validation, and feature-engineering workflow. |
| [Data Model](data_model.md) | Explains table granularity, keys, relationships, and how join choices affect the analysis. |
| [KPI Definitions](kpi_definitions.md) | Defines the main cost, utilization, population, and chronic-condition metrics. |
| [Methodology & Limitations](methodology_and_limitations.md) | Documents the analytical approach, denominator choices, assumptions, and known limitations. |

## Main Business Question

**Which Medicare beneficiary populations and chronic conditions are associated with the highest healthcare cost and utilization?**

## Analytical Scope

The project uses synthetic CMS Medicare DE-SynPUF beneficiary summary and inpatient/outpatient claims data from the 2008–2010 project period.

The final SQLite analytical database contains:

- **343,644 beneficiary-year records**
- **846,174 claim records**
- `Beneficiary_Table`
- `Claims_Table`

The analysis focuses on:

- Healthcare cost concentration
- Inpatient vs. outpatient spending
- Beneficiary utilization
- Geographic and age variation
- Chronic-condition prevalence and intensity
- Multimorbidity and exploratory risk segmentation

## Related Project Sections

- [Main Project README](../README.md)
- [Data Profiling](../Data%20Profiling/Data_Profiling.md)
- [SQL Analysis](../SQL%20analysis/)
- [Insights & Reporting](../Insights%20and%20reporting/Insights_Reporting.md)
- [Power BI Dashboard](../Power%20BI%20Dashboard/)

## Documentation Principle

This project separates:

1. **Observed findings** from the data
2. **Interpretation** of those findings
3. **Recommended next analysis**
4. **Potential business actions** that would require additional validation

This distinction is important because descriptive claims data can identify patterns and associations, but it does not by itself establish causality, preventability, fraud, or intervention effectiveness.
