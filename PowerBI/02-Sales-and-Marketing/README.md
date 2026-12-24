# Sales Data Warehouse

[![SQL Server](https://img.shields.io/badge/SQL%20Server-2016%2B-CC2927?logo=microsoftsqlserver)](https://www.microsoft.com/en-us/sql-server)
![T-SQL](https://img.shields.io/badge/Language-T--SQL-blue)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

An end-to-end sales analytics project: six CRM and ERP CSV extracts are loaded into SQL Server, cleaned through a Medallion architecture (Bronze → Silver → Gold), modeled as a star schema and reported in Power BI.

![Sales Performance Dashboard](PowerBI/Screenshots/dashboard-overview.png)

## Highlights

| Total Sales | Orders | Customers | Avg Order Value |
|---:|---:|---:|---:|
| 29M | 28K | 18K | 1.06K |

- Bikes account for 96.46% of sales.
- The United States and Australia are the largest markets.
- Monthly sales grow strongly through 2013.

## Architecture

```mermaid
flowchart LR
    CRM[CRM CSVs] --> B[Bronze: raw]
    ERP[ERP CSVs] --> B
    B --> S[Silver: cleaned]
    S --> G[Gold: star schema]
    G --> P[Power BI]
```

| Object | Grain | Rows |
|---|---|---:|
| `gold.fact_sales` | One sales order line | 60,398 |
| `gold.dim_customers` | One customer | 18,484 |
| `gold.dim_products` | One current product | 295 |

## Getting started

### Prerequisites

- SQL Server 2016 or later (Express works)
- SSMS, VS Code with the SQL Server extension, or `sqlcmd`
- Power BI Desktop
- The six source CSV files (**not included in this repository**), placed in `datasets/source_crm/` and `datasets/source_erp/`

### Setup

```bash
git clone https://github.com/vishal-kushwaha-9912/Data_Warehouse_Project.git
cd Data_Warehouse_Project
```

1. Set `:setvar DataPath` in `scripts/bronze/proc_load_bronze.sql` to your `datasets` folder. Enable SQLCMD mode, and give the SQL Server service account read access to the folder.
2. Run the scripts in this order:

| # | Script | Purpose |
|---|---|---|
| 1 | `scripts/init_database.sql` | Create the database and schemas |
| 2 | `scripts/bronze/ddl_bronze.sql` | Create Bronze tables |
| 3 | `scripts/bronze/proc_load_bronze.sql` | Create the Bronze load procedure |
| 4 | `scripts/silver/ddl_silver.sql` | Create Silver tables |
| 5 | `scripts/silver/proc_load_silver.sql` | Create the Silver load procedure |
| 6 | `scripts/run.sql` | Load Bronze and Silver |
| 7 | `scripts/gold/ddl_gold.sql` | Create Gold views |

> **Warning:** step 1 drops any existing `DataWarehouse` database.

3. Build the dashboard using the steps below.

## Power BI dashboard

This project is part of my **Power BI dashboard portfolio**.

1. In Power BI Desktop, choose **Get data → SQL Server** and connect to the `DataWarehouse` database.
2. Load `gold.fact_sales`, `gold.dim_customers` and `gold.dim_products`, and remove the `gold` prefix from their names.
3. Relate both dimensions to `fact_sales` on `customer_key` and `product_key`.
4. Create the Total Sales, Total Orders, Total Customers and Avg Order Value measures.
5. Add KPI cards, monthly sales, sales by country, top 10 products, sales by category and a year slicer.

Measure formulas and screenshots are in the [Power BI guide](PowerBI/README.md).

## Data quality

Run `tests/quality_checks_gold.sql` to check for duplicate keys, orphan fact rows and invalid sales values. Every `failure_count` should be `0`. `tests/ci_checks.sql` additionally fails with an error if key tables or views are empty.

## Project structure

```text
├── docs/              # Data catalog and diagrams
├── Documentation/     # Business problem, cleaning rules, DAX
├── PowerBI/           # Dashboard guide and screenshots
├── scripts/           # bronze/, silver/, gold/
├── tests/             # SQL quality checks
├── LICENSE
└── README.md
```

## Documentation

- [Business problem](Documentation/business-problem.md)
- [Data cleaning](Documentation/data-cleaning.md)
- [DAX measures](Documentation/dax-measures.md)
- [Data catalog](docs/data_catalog.md)
- [Power BI guide](PowerBI/README.md)

## Limitations

- Full reloads only; no incremental loading.
- The Gold layer holds current product versions only.
- The Bronze load is not transactional.
- The first and last months of sales data appear to be partial.

## Author

**Vishal Kushwaha** · [GitHub](https://github.com/vishal-kushwaha-9912) · [LinkedIn](https://linkedin.com/in/vishalkushwaha9912)

## License

[MIT](LICENSE)
