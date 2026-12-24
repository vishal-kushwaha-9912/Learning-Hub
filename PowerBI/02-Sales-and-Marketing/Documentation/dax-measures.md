# DAX Measures for Sales Reporting

> **Status: proposed.** The repository has no Power BI dashboard yet. Test these measures after building the model.

## Model setup

Import the three Gold views and rename them `fact_sales`, `dim_customers` and `dim_products`. Relate each dimension to `fact_sales` (one-to-many) on `customer_key` and `product_key`.

## Date table

```DAX
Date = CALENDAR ( DATE ( YEAR ( MIN ( fact_sales[order_date] ) ), 1, 1 ),
                  DATE ( YEAR ( MAX ( fact_sales[order_date] ) ), 12, 31 ) )
```

Mark it as a date table and relate `Date[Date]` to `fact_sales[order_date]`.

## Measures

```DAX
Total Sales = SUM ( fact_sales[sales_amount] )

Total Orders = DISTINCTCOUNT ( fact_sales[order_number] )

Units Sold = SUM ( fact_sales[quantity] )

Active Customers = DISTINCTCOUNT ( fact_sales[customer_key] )

Average Order Value = DIVIDE ( [Total Sales], [Total Orders] )

Sales Previous Year =
CALCULATE ( [Total Sales], SAMEPERIODLASTYEAR ( 'Date'[Date] ) )

YoY Growth % =
DIVIDE ( [Total Sales] - [Sales Previous Year], [Sales Previous Year] )

Estimated Cost =
SUMX ( fact_sales, fact_sales[quantity] * RELATED ( dim_products[cost] ) )

Estimated Margin = [Total Sales] - [Estimated Cost]
```

Format `YoY Growth %` as a percentage.

## Caveats

- Cost is the current product cost (missing costs are 0), so margin is only an estimate.
- Rows with no order date are excluded from time-based visuals.
- Compare partial years with care.
