# Business Problem

## Context

Sales information is split between two systems. The CRM holds customers, products and sales order lines. The ERP holds birthdates, gender, country and product categories.

## Problem

The data cannot be reliably reported on as it stands:

- Customer IDs are formatted differently across systems.
- Some customers are duplicated or have no ID.
- Dates are stored as numbers, and some sales amounts are missing or inconsistent.
- Gender and country values use mixed formats.

## Objective

Build a SQL Server warehouse (Bronze → Silver → Gold) that provides one consistent source for sales reporting.

## Questions to answer

1. What are total sales, orders and units sold?
2. How do sales change over time?
3. Which countries, categories and products generate the most revenue?
4. Which customer groups buy the most?

## Solution

| Object | Grain | Rows |
|---|---|---:|
| `gold.fact_sales` | One sales order line | 60,398 |
| `gold.dim_customers` | One customer | 18,484 |
| `gold.dim_products` | One current product | 295 |

## Out of scope

Incremental loading and product history in the Gold layer.
