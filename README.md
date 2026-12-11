# Olist Brazilian E-Commerce Analysis

An end-to-end analysis of approximately 100,000 orders from the Olist Brazilian E-Commerce dataset, investigating sales performance, customer behaviour, delivery operations and customer satisfaction.

**The central question:** How is delivery performance associated with customer satisfaction?

<img width="1499" height="1199" alt="Dashboard" src="https://github.com/user-attachments/assets/01c96ecd-fdd0-48eb-9bc4-9ae82fc93dee" />


[Tableau Public Dashboard](https://public.tableau.com/views/OlistBrazilE-CommerceDashboard/OlistE-CommerceDashboard?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

## The Headline Finding

Late deliveries were strongly associated with lower customer review scores.

| Metric | On-time / Early | Late |
|---|---:|---:|
| Orders analysed | 89,443 | 6,381 |
| Average review score | **4.29 / 5** | **2.27 / 5** |
| 1–2 star reviews | 9.3% | 62.4% |

Late orders received an average review score **2.02 points lower** than on-time or early orders (95% CI: 1.98–2.06).

This is an observational finding, not proof that delivery delays alone caused lower ratings.

## Key Business Insights

- **Sales growth:** Monthly orders increased from 800 in January 2017 to 7,544 in November 2017, before stabilising at around 6,000–7,300 monthly orders through August 2018.
- **Revenue concentration:** The top five product categories generated approximately 40% of R$13.59 million in product revenue.
- **Geographic concentration:** São Paulo accounted for approximately 42% of all orders, while the top three states represented around 67%.
- **Delivery and customer satisfaction:** Late orders had substantially lower average review scores and a much higher proportion of negative reviews.
- **Freight costs:** Freight totalled R$2.25 million, equivalent to approximately 17% of product revenue.

## What I Did

I worked across the dataset's relational tables to investigate business performance and identify patterns that could inform operational and commercial decisions.

| Tool | Work performed |
|---|---|
| **SQL (DuckDB)** | Queried relational tables and analysed orders, revenue, products, payments, sellers and delivery performance. |
| **Python** | Cleaned data, performed exploratory analysis, created visualisations and conducted statistical tests using Pandas, NumPy and SciPy. |
| **Excel** | Integrated data, built PivotTables, calculated KPIs and developed an interactive dashboard. |
| **Tableau** | Developed visual dashboards covering sales trends, product categories, geographic demand and delivery performance. |

## Explore the Project

- **SQL and Python:** See the Jupyter Notebook in this repository.
- **Excel:** [View the analysis workbook](https://docs.google.com/spreadsheets/d/1vlR8o1Wgl-eUMoxqy97hYonnXAFmkQ4v/edit?usp=drive_link)
- **Tableau:** Add a direct link to the published dashboard here.
- **Dataset:** [Olist Brazilian E-Commerce Public Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

## Methodology

The delivery analysis focused on delivered orders with recorded delivery dates and customer reviews.

- Used the most recent review for each order.
- Classified orders as late when delivery occurred after the estimated delivery date, comparing calendar days rather than timestamps.
- Analysed 95,824 orders: 6,381 late and 89,443 on time or early.
- Used a Mann–Whitney U test and calculated a 95% confidence interval for the difference in average review scores.
- Cross-checked SQL and Python calculations to confirm identical group sizes and average scores.

The analysis is observational. It does not establish causation or control for potential differences between sellers, regions and product categories. Review scores may also reflect only customers who chose to leave reviews.

## Dataset

The project uses the Olist Brazilian E-Commerce Public Dataset, containing 99,441 order records from 2016–2018 across linked tables covering customers, orders, products, sellers, payments and reviews.

Monetary values are reported in Brazilian reais (BRL).

**Source:** [Kaggle — Olist Brazilian E-Commerce Public Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

**License:** CC BY-NC-SA 4.0.

## Project Structure

```text
Olist-Brazilian-E-Commerce-Analysis/
├── Olist_Analysis.ipynb
├── README.md
└── tableau/
    └── README.md
```

The Excel workbook is hosted externally on Google Drive because of its file size.
