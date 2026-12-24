# Data Cleaning and Transformation

Bronze keeps the raw CSV data. `silver.load_silver` cleans it and reloads all Silver tables in one transaction, so a failure rolls back the whole load.

## Customers (CRM)

- Drop rows with a missing `cst_id`.
- Keep the newest record for each `cst_id`.
- Trim first and last names.
- Expand `S`/`M` to Single/Married and `F`/`M` to Female/Male; other values become `n/a`.

## Products

- Split `prd_key` into `cat_id` and the product key.
- Map category `CO_PE` to `CO_PD`.
- Replace a missing cost with 0.
- Expand product line codes: Mountain, Road, Other Sales, Touring.
- Set each version's end date to the day before the next version starts.

## Sales

- Convert `YYYYMMDD` numbers to dates; invalid values become `NULL`.
- Recalculate sales as `quantity × ABS(price)` when price is non-zero and both values exist.
- Otherwise use `ABS(sales)`.
- When price is missing or zero, derive it as `ABS(sales) / quantity`.

## ERP data

| Data | Rule |
|---|---|
| Customer ID | Remove the `NAS` prefix |
| Birthdate | Set future dates to `NULL` |
| Gender | Standardize to Female, Male or `n/a` |
| Location ID | Remove dashes |
| Country | `DE` → Germany, `US`/`USA` → United States, blank → `n/a` |
| Categories | Copied unchanged |

## Gold rules

- CRM gender takes priority; ERP fills the gaps.
- Only current product versions appear in `dim_products`.
