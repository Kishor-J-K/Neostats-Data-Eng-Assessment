# Insurance Renewal Pipeline

## Objective
Build a clean, analytics-ready renewal dataset and a Power BI dashboard showing lapse risk, RM performance, premium change and data quality.

## Architecture
Excel (4 sheets) → Databricks Free Edition volume → Python (pandas) notebooks → RENEWAL_MASTER → Power BI star schema

## Repository Structure
- `notebooks/01_ingestion.ipynb`: load, validate and profile
- `notebooks/02_transformation.ipynb`: flag, clean, join and save
- `output/`: RENEWAL_MASTER.csv, HIERARCHY_CLEAN.csv, data_quality_report.csv
- `Dashboard/`: Power BI report

## How to Run
1. In Databricks, create the volume `workspace.default.insurance`.
2. Upload `Insurance_Renewal_Dataset.xlsx` to it (the source file is not included in this repository).
3. Import both notebooks, attach Serverless compute and run `01`, then `02`.
4. Outputs are written to the volume's `output` folder.

## Data Quality Findings
- Exact duplicates removed: hierarchy 3, policy 29, request log 49, tracker 37.
- Fixed: malformed RM IDs, inconsistent text values, negative premiums, invalid PR_RATIO and emails.
- Request log disagrees with the tracker on RM (7,899 policies) and region (6,376).
- STATUS1 and STATUS disagree on renewal for 2,803 policies.
- Full list: `output/data_quality_report.csv`.

## Assumptions
- Tracker and hierarchy are the source of truth where sheets conflict.
- STATUS is the renewal outcome.
- As-of date is 17-Apr-2026, inferred from DAYS_TO_RENEWAL.
- At risk means open and due within 30 days.
- Negative premiums are sign errors.
- All premium amounts are on one currency scale (no exchange rate was given).

## Data Model and KPIs
Fact: FactRenewal (one row per policy). Dimensions: DimRM, DimProduct, DimStatus, DimDate.

| KPI | Value |
|---|---|
| Total policies | 8,000 |
| Renewal rate | 19.5% |
| Overdue | 913 |
| At risk (30 days) | 958 |
| Contact coverage | 75.2% |
| Premium growth | 4.8% |

## Key Findings
- 1,871 open policies need follow-up (overdue or at risk).
- Regional renewal rates range from 18.7% (West) to 20.6% (North).
- Renewal rate differs little between contacted (19.7%) and not contacted (18.9%) clients.

## Limitations and Pending Work
- Azure services were not used.
- Power BI dashboard: in progress.
