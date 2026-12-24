# Supply Chain Sales & Performance Dashboard (Power BI)

An interactive Power BI report analysing sales, profit, shipping performance and customer mix for the **DataCo Supply Chain** dataset (Jan 2015 – Jan 2018). The model is a star schema built entirely in Power Query and DAX.

> **Screenshot:** save an export of the report page as `assets/dashboard_overview.png` and uncomment the line below.
> <!-- ![Dashboard overview](assets/dashboard_overview.png) -->

## Headline numbers (full dataset, no filters)

| KPI | Value |
|---|---|
| Total Sales | $33.05M |
| Total Profit | $3.97M |
| Profit Margin | 12.0% |
| Total Orders | 65,752 |
| Total Shipments (order items) | 180,519 |
| Total Quantity | 384,079 |
| Avg. shipping days (real) | 3.50 |
| Late-delivery risk | 54.8% |

Top regions by sales: Western Europe ($5.30M), Central America ($5.09M), South America ($2.66M). Top category: Fishing ($6.23M).

## Report page – "Overview"

| Visual | Fields |
|---|---|
| KPI cards | Total Sales, Total Orders, Total Profit, Total Quantity, Total Shipments, Profit Margin % |
| Line chart | Sales by `Dim Date[Year_Month]` |
| Bar chart | Sales by `Dim Product[Category]` |
| Bar chart | Sales by `Dim Product[Product Name]` |
| Column chart | Sales by `Order Region` |
| Donut chart | Sales by `Dim Customer[Customer Segment]` |
| Slicers | Year, Order Region, Category, Customer Segment |

Canvas 3840 × 2160, Fluent 2 base theme, custom PNG icons (in `assets/icons`).

## Data model

Star schema, one fact table and three dimensions:

```mermaid
erDiagram
    "Dim Customer" ||--o{ "Fact Supply Chain" : "Customer Id = Order Customer Id"
    "Dim Product"  ||--o{ "Fact Supply Chain" : "Product Id = Product Card Id"
    "Dim Date"     ||--o{ "Fact Supply Chain" : "Date = order date (DateOrders)"
```

All relationships are many-to-one, single direction. Details in [`docs/data_model.md`](docs/data_model.md).

## Repository layout

```
├── report/
│   └── Supply_Chain_Dashboard.pbix      # the Power BI report (open in Power BI Desktop)
├── data/
│   ├── README.md                        # where to get the raw source CSV
│   └── model_tables/                    # tables as loaded in the model (CSV)
│       ├── Dim_Customer.csv
│       ├── Dim_Product.csv
│       ├── Dim_Date.csv
│       ├── Fact_Supply_Chain.csv.zip    # full fact table (180,519 rows), zipped
│       └── Fact_Supply_Chain_sample_1000.csv
├── power_query/                         # M scripts for every table
├── dax/measures.dax                     # all 17 DAX measures
├── docs/
│   ├── data_model.md
│   ├── data_dictionary.md
│   ├── dax_measures.md
│   └── known_issues.md                  # read this: includes a measure bug + fix
├── assets/icons/                        # images used in the report
├── scripts/export_model.py              # re-extract tables/DAX/M from the .pbix
├── .gitattributes  .gitignore  LICENSE
```

## How to use

1. Install **Power BI Desktop** (Windows).
2. Open `report/Supply_Chain_Dashboard.pbix`.
3. The report's queries point to the author's local path (`C:\Users\Harish\Downloads\DataCo_SupplyChain_Dataset.csv`). To refresh: download the raw CSV (see [`data/README.md`](data/README.md)), then **Home → Transform data → Data source settings → Change Source** and select your copy. Without refreshing, the report opens with the data already loaded.

## Tech

Power BI Desktop · Power Query (M) · DAX · Star-schema modelling

## Known issues

See [`docs/known_issues.md`](docs/known_issues.md). Most important: the `On time Shipment` measure filters on `"Shipping Ontime"`, but the data value is `"Shipping on time"`, so **On time Delivery %** evaluates to 0/blank until fixed.

## License

Code, documentation and report are released under the MIT License. The underlying dataset belongs to its original publisher; see `data/README.md`.
