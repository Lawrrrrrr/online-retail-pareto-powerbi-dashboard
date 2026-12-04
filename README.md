# Online Retail Sales & Pareto Analytics (Excel & Power BI)

An end-to-end retail analytics project covering data preparation and structuring in **Microsoft Excel** followed by interactive reporting and **Pareto (80/20) analysis** in **Power BI**.

## Workflow & Deliverables

1. **Excel Data Preparation (`excel/`)**
   - Organizes and cleans retail transaction records and product reference fields into structured sheets for downstream analysis.
   - Standardizes metrics and order statuses (`Completed` vs. `Cancelled`) so revenue, order counts, units, and average order value stay consistent.

2. **Power BI Reporting (`powerbi/`)**
   - **Overview:** Tracks `Completed Revenue`, `Lost Revenue`, `AOV`, `Total Orders`, and `Total Units` with slicers for date range, order status, customer type, and country, paired with top product/customer rankings and country/status breakdowns.
   - **Pareto Analysis:** Combines a combo chart (`Completed Revenue` and `Pareto Cumulative %` with a Vital Few threshold) and a sorted product matrix (`Product Name`, `Completed Revenue`, `Pareto Running Revenue`) to highlight high-impact items.
   - **Product Drill Through:** Filters to a selected product from `Overview` or `Pareto` (`Product Name` drill-through), showing a product header, product KPIs, `Revenue by Country`, `Revenue by Customer`, and order-level rows.

## Repository Structure

- `excel/` — Excel workbook and cleaned/sample data structure
- `powerbi/` — Power BI `.pbix` dashboard file
- `screenshots/` — Visual previews of Excel sheets and Power BI pages
- `data/` — Data notes and column overview

## Previews

- **Overview:** `![Overview](screenshots/overview.png)`
- **Pareto Analysis:** `![Pareto Analysis](screenshots/pareto.png)`
- **Product Drill Through:** `![Product Drill Through](screenshots/drill-through.png)`
- **Excel Preparation:** `![Excel Sheet](screenshots/excel-prep.png)`

## Privacy & Data Notes

- Uses retail order records with numeric customer IDs and no personal contact details or confidential internal company records.
