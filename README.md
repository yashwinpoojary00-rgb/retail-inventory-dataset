# Retail Inventory Dataset

A sales and stock dataset for a small retail business with three stores in Karnataka, India: Bengaluru, Mangalore, and Udupi. It covers grocery, snacks, and personal care products sold between January and April 2026.

## Contents# Retail Inventory Dataset

Sales and stock records for a retail business with three stores in Karnataka, India: Bengaluru, Mangalore, and Udupi. The data covers five products (biscuits, oil, rice, soap, and sugar) across three categories (Grocery, Snacks, and Personal Care), with order dates from 1 January 2026 to 6 December 2026.

## Contents

| File | Description |
|---|---|
| `Retail_Inventory_Dataset_project___1_.xlsx` | Order-level data, formula-based cleaning columns, summary tables, KPIs, and a dashboard |

## Key Figures

These figures come from the workbook and were checked against the raw data.

- **Orders:** 510
- **Total sales:** ₹196,230 (sum of Unit Price × absolute Quantity; orders with a missing Unit Price contribute 0)
- **Sales by store:** Bengaluru ₹69,025 · Udupi ₹65,420 · Mangalore ₹61,785
- **Orders by store:** Mangalore 175 · Udupi 172 · Bengaluru 163

## Workbook Structure

| Sheet | Contents |
|---|---|
| **RetailData** | Source table with 510 order rows. All other sheets are built from it. |
| **kpi** | Total sales, total orders, total quantity, and average sale amount (formulas) |
| **Sales by Category & Store** | Sales amount by category and store (pivot table) |
| **Top Products By Quantity Sold** | Quantity sold per product by store (pivot table) |
| **Curent Stock by Product** | Current stock per product by store (pivot table; the sheet name contains a typo) |
| **Store Sales Contribution** | Each store's share of total sales (pivot table with doughnut chart) |
| **Quantity Sold by Product** | Quantity and sales per product |
| **Sheet4** | Average sale amount per store (pivot table) |
| **DASHBOARD** | Charts summarising the sheets above |

The workbook contains 12 charts (bar, pie, and doughnut), 6 pivot tables, and slicers for filtering.

## Data Dictionary (RetailData)

| Column | Type | Description |
|---|---|---|
| Order ID | Text | Order identifier, such as `ORD1002`. Ten IDs appear more than once. |
| Date | Text | Order date. Stored as text in two formats (see below). |
| Store | Text | Bengaluru, Mangalore, or Udupi |
| Product | Text | Product name as entered |
| Category | Text | Category as entered |
| Unit Price | Number | Price per unit in ₹. Blank for 53 rows. |
| Quantity | Number | Units in the order. Negative for 256 rows. |
| Current Stock | Number | Stock value recorded on that row. Blank for 28 rows. |
| Clean product | Formula | `PROPER(TRIM(Product))`: tidies capitalisation and spacing |
| Clear quantity | Formula | `ABS(Quantity)`: makes all quantities positive |
| Sales amount | Formula | `Unit Price × Clear quantity` |
| Clean Category | Formula | `PROPER(TRIM(Category))` |

## Data Quality Notes

- **Negative quantities:** 256 of 510 rows have negative quantities. The workbook converts them to positive values with `ABS()`, which assumes they are sign-entry errors. Check this against the source system before relying on the totals.
- **Missing values:** 53 rows have no Unit Price, so their sales amount is 0 or incomplete. 28 rows have no Current Stock.
- **Duplicate Order IDs:** 10 IDs appear more than once. Decide whether these are duplicate records or separate line items.
- **Inconsistent text:** Product and category names vary in capitalisation and spacing, such as `Rice`, `rice`, and ` Rice `. The "Clean" columns fix this, but the raw columns still contain the variants.
- **Two date formats:** Some dates use `DD-MM-YYYY` and others use `YYYY/MM/DD`. Dates written with dashes are read as day-first. Check any ambiguous dates, such as `05-03-2026`.
- **Uneven monthly coverage:** Orders are roughly 73 to 89 per month from January to June 2026, then 3 to 7 per month from July to December. Check whether the data is complete for the second half of the year before comparing periods.

## How to Use

1. Open the `.xlsx` file in Excel, Google Sheets, or LibreOffice.
2. Review **RetailData** to see the raw and cleaned records.
3. Use **kpi** and **DASHBOARD** for summary figures.
4. Pivot tables do not update automatically. Refresh them (Data → Refresh All in Excel) after changing the data.

## Author

Yashwin A Poojary

## Source

Add the data source, licence, and how it was collected. This information is not recorded in the workbook.

| File | Description |
|---|---|
| `Retail_Inventory_Dataset_project___1_.xlsx` | Raw transactions, cleaned-data formulas, pivot-style summaries, KPIs, and a dashboard |

## Workbook Structure

| Sheet | Purpose |
|---|---|
| **RetailData** | Main data table of 510 orders (the source for all other sheets) |
| **kpi** | Headline metrics: total sales, total orders, total quantity, average sale |
| **Sales by Category & Store** | Sales amount by category and store |
| **Top Products By Quantity Sold** | Units sold per product by store |
| **Curent Stock by Product** | Current stock per product by store |
| **Store Sales Contribution** | Each store's share of total sales |
| **Quantity Sold by Product** | Units and sales value per product |
| **Sheet4** | Average sale amount per store |
| **DASHBOARD** | Summary charts and figures |

## Data Dictionary (RetailData)

| Column | Description |
|---|---|
| Order ID | Order identifier (for example, `ORD1002`) |
| Date | Order date (stored in mixed formats) |
| Store | Store name: Bengaluru, Mangalore, or Udupi |
| Product | Product name as entered: biscuits, rice, oil, sugar, or soap |
| Category | Category as entered: Grocery, Snacks, or Personal Care |
| Unit Price | Price per unit (₹) |
| Quantity | Units in the order as entered |
| Current Stock | Stock level recorded for the item |
| Clean product | Formula: product name trimmed and capitalised |
| Clear quantity | Formula: absolute value of Quantity |
| Sales amount | Formula: Unit Price × Clear quantity |
| Clean Category | Formula: category name trimmed and capitalised |

## Known Data Issues

The raw data has several quality problems that users should handle before analysis:

- **Negative quantities:** 256 of 510 rows have a negative `Quantity`. The workbook uses `ABS()` to convert these to positive values, which assumes they are sign errors. Confirm this against the source system.
- **Missing values:** 53 rows lack a `Unit Price` and 28 lack a `Current Stock`. Sales amounts for those rows are incomplete.
- **Duplicate order IDs:** 10 order IDs appear more than once.
- **Inconsistent text:** Category and product names vary in capitalisation and spacing (for example, `grocery` and `Grocery`). The `Clean` columns address this.
- **Mixed date formats:** Dates appear as both `DD-MM-YYYY` and `YYYY/MM/DD`.

## How to Use

1. Open the `.xlsx` file in Excel, Google Sheets, or LibreOffice.
2. Start with the **RetailData** sheet to see the raw records.
3. Use the **kpi** and **DASHBOARD** sheets for summary figures.
4. Summary sheets are pivot tables. Refresh them after editing the data.

## Source

Created as a project dataset. Add the original source, licence, and collection method here.
