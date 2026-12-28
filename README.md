# Healthcare Operations & Cost Analytics (Power BI)

End-to-end Power BI analytics project built around hospital encounters, wait times, readmissions, costs, and departmental targets.

## Architecture & Modeling Plan
- **Source Data:** Raw encounter, patient, and department target CSV files (with intentional data quality issues for Power Query cleaning).
- **Modeling:** Star Schema centered on `Fact_Encounters`, paired with `Dim_Date`, `Dim_Patient`, `Dim_Department`, and extracted dimensions (`Dim_Doctor`, `Dim_Diagnosis`, `Dim_Insurance`).
- **Key Focus Areas:** 30-day readmission rate, length of stay (LOS), wait-time vs. satisfaction trade-offs, and variance against targets.

## Status
- [ ] Power Query cleaning & transformations
- [ ] Star Schema & DAX measures
- [ ] Executive & Operational report pages
- [ ] Screenshots & final executive summary
