# Retail Inventory Dataset

A sales and stock dataset for a small retail business with three stores in Karnataka, India: Bengaluru, Mangalore, and Udupi. It covers grocery, snacks, and personal care products sold between January and April 2026.

## Contents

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
