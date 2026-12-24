# Data

**Source:** *DataCo Smart Supply Chain for Big Data Analysis* (`DataCo_SupplyChain_Dataset.csv`, 53 columns, 180,519 rows, Windows-1252 encoding), publicly available on Kaggle / Mendeley Data. Check the original licence before redistributing the raw file; it is **not** included here.

## What is included

`model_tables/` holds the tables exactly as loaded into the Power BI model (after Power Query):

| File | Rows | Grain |
|---|---|---|
| `Dim_Customer.csv` | 20,652 | one row per customer |
| `Dim_Product.csv` | 118 | one row per product |
| `Dim_Date.csv` | 1,127 | one row per distinct order date |
| `Fact_Supply_Chain.csv.zip` | 180,519 | one row per order item (unzip before use, ~46 MB) |
| `Fact_Supply_Chain_sample_1000.csv` | 1,000 | quick-look sample of the fact table |

Columns containing sensitive fields in the raw file (e.g. `Customer Email`, `Customer Password`, `Customer Street`) were already dropped by the Power Query steps and are not present.
