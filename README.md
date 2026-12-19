# E-Commerce Performance Analysis

A Python and Power BI project that takes a retail dataset from raw files to a 3-page interactive dashboard: data cleaning, business analysis, and recommendations.

**Author:** Shankarananda G T
**Tools:** Python (pandas) in Jupyter Notebook, Power BI Desktop

## Dashboard

![Executive Overview](dashboard/page1_executive_overview.png)
![Products and Regions](dashboard/page2_products_and_regions.png)
![Customers and Orders](dashboard/page3_customers_and_orders.png)

## Business problem

An online clothing retailer wants to understand where its revenue and profit come from, how customers behave, and where it loses sales. The project answers four questions:

1. Which categories and products drive the most revenue and profit?
2. How has revenue grown, and is the growth from more customers or bigger orders?
3. Which countries and traffic channels bring the most revenue?
4. How much revenue is lost to cancellations and returns, and how much do repeat customers matter?

## Dataset

- **TheLook eCommerce** from Kaggle: https://www.kaggle.com/datasets/mustafakeser4/looker-ecommerce-bigquery-dataset
- A **synthetic** dataset for a fictional online clothing store, January 2019 to January 2024, so findings are illustrative.
- 5 tables used: users (100,000 rows), orders (125,226), order_items (181,759), products (29,120), inventory_items (490,705).
- The data files are not included in this repository. See "How to reproduce" below.

## Workflow

1. **Data:** downloaded the CSV files from Kaggle and checked their structure and limitations.
2. **Cleaning (Python, pandas):** missing values, duplicates, dates, prices, categories and totals were checked table by table. No rows were deleted. Every decision is in `docs/cleaning_log.md`.
3. **Analysis (Python, pandas):** revenue, profit, margin, average order value, growth, repeat purchase rate, returns, and revenue by category, country and traffic source.
4. **Dashboard (Power BI):** data model with three relationships, DAX measures, 3 pages and synced slicers.
5. **Recommendations:** five findings and three prioritised actions.

## Key results

| Metric | Value |
|---|---|
| Revenue (valid sales) | 8,127,337 |
| Profit | 4,217,377 |
| Profit margin | 51.9% |
| Valid orders | 94,087 |
| Customers who bought | 66,254 |
| Average order value | 86.38 |
| Repeat purchase rate | 30.9% |
| Cancellation rate (of items) | 14.9% |
| Return rate (of delivered items) | 28.6% |

**Findings**

1. Growth comes from more customers, not bigger baskets: 2023 revenue grew 104.8% while average order value stayed near 86.
2. Repeat customers are 30.9% of buyers but bring 51.4% of revenue.
3. Cancellations and returns remove about 25% of item revenue.
4. Revenue and margin rank differently by category: Jeans is second by revenue but earns 46.5%, while Blazers & Jackets earn 62.1%.
5. China, the US and Brazil bring about 71% of revenue, Search brings 70.1%, and the top 10 products bring only 1.0%.

**Recommendations**

1. Reduce cancellations and returns.
2. Grow repeat purchases.
3. Review pricing and cost in low-margin categories.

## Assumptions and limitations

- Revenue and profit count valid sales only (Complete, Shipped, Processing). Cancelled and Returned items are excluded.
- Profit is product margin only. There is no shipping, marketing or return-handling cost in the data.
- The data is synthetic, has no discounts and no quantity column, and has no marketing spend.
- Item-level shipping dates are unreliable, so no delivery-time analysis was done.
- 2024 is a partial year. Trend charts use 2019 to 2023 only; overall totals include all the data.

## Repository structure

```
notebooks/    02_cleaning, 03_analysis_simple, 03_analysis (Jupyter notebooks)
dashboard/    Power BI file and dashboard screenshots
docs/         cleaning log, findings summary, project workflow, presentation
```

## How to reproduce

1. Download the dataset from the Kaggle link above and save the CSV files in `data/raw/`.
2. Run `notebooks/02_cleaning.ipynb` to create the cleaned files in `data/clean/`.
3. Run `notebooks/03_analysis_simple.ipynb` for the analysis.
4. Open `dashboard/ecommerce_dashboard.pbix` in Power BI Desktop and point the data source to `data/clean/`.
