# Olist Brazilian E-Commerce Analysis

An end-to-end analysis of 99,441 Brazilian e-commerce orders using SQL, Python, Excel and Tableau to investigate sales performance, customer behaviour, delivery operations and customer satisfaction.

**Key question:** How is delivery performance associated with customer satisfaction?

**Key finding:** Orders delivered late received an average review score of 2.27/5, compared with 4.29/5 for orders delivered on time or early.

<img width="1499" height="1199" alt="Olist E-Commerce Dashboard" src="https://github.com/user-attachments/assets/01c96ecd-fdd0-48eb-9bc4-9ae82fc93dee" />

[Explore the Interactive Tableau Dashboard](https://public.tableau.com/views/OlistBrazilE-CommerceDashboard/Olist-E-CommerceDashboard?:showVizHome=no)

## The Headline Finding

Late deliveries were strongly associated with lower customer review scores.

| Metric | On-time / Early | Late |
|---|---:|---:|
| Orders analysed | 89,443 | 6,381 |
| Average review score | **4.29 / 5** | **2.27 / 5** |
| 1–2 star reviews | 9.3% | 62.4% |

Late orders received an average review score **2.02 points lower** than on-time or early orders (95% CI: 1.98–2.06; Mann–Whitney U test, p < 0.001).

This is an association in observational data, not proof that delivery delays alone caused lower ratings.

## Key Business Insights

- **Sales growth:** Monthly orders increased from 800 in January 2017 to 7,544 in November 2017, before stabilising at around 6,000–7,300 monthly orders through August 2018.
- **Revenue concentration:** The top five product categories generated approximately 40% of R$13.59 million in product revenue.
- **Geographic concentration:** São Paulo accounted for approximately 42% of all orders, while the top three states represented around 67%.
- **Delivery and customer satisfaction:** Late orders had substantially lower average review scores and a much higher proportion of negative reviews.
- **Freight costs:** Freight totalled R$2.25 million, equivalent to approximately 17% of product revenue. Average freight per item was R$19.99, with an average item-level freight-to-price ratio of 32%.
- **Payment behaviour:** Credit cards were used in 76,505 orders, compared with 19,784 orders using boleto. Installment payments were also widely used.
- **Seller concentration:** The ten highest-revenue sellers, out of 3,095, accounted for approximately 13% of product revenue.

## What I Did

I worked across the dataset's relational tables to investigate business performance and identify patterns that could inform operational and commercial decisions.

| Tool | Work performed |
|---|---|
| **SQL (DuckDB)** | Queried relational tables and analysed orders, revenue, products, payments, sellers and delivery performance. |
| **Python** | Cleaned data, performed exploratory analysis, created visualisations and conducted statistical tests using Pandas, NumPy, Matplotlib and SciPy. |
| **Excel** | Integrated data, built PivotTables, used XLOOKUP, calculated KPIs and developed an interactive dashboard. |
| **Tableau** | Developed visual dashboards covering sales trends, product categories, geographic demand and delivery performance. |

## Business Implications

The findings highlight several areas that an e-commerce business could investigate further:

- **Delivery performance monitoring:** Track late-delivery rates alongside customer review scores to identify potential service-quality issues.
- **Operational improvement:** Investigate regional, seller-level and product-category delivery patterns to identify where delays are concentrated.
- **Revenue strategy:** Monitor high-performing product categories and geographic markets to understand where demand and revenue are concentrated.
- **Freight optimisation:** Examine categories with high freight-to-price ratios to identify opportunities to improve shipping efficiency and customer value.
- **Customer experience:** Use delivery performance and review patterns to identify customer segments or order types that may require closer attention.

These are potential areas for further investigation rather than causal conclusions from the analysis.

## Explore the Project

- **Jupyter Notebook:** SQL queries, Python analysis, statistical testing and visualisations are available in `Olist_Analysis.ipynb`.
- **Excel Workbook:** [View the analysis workbook](https://docs.google.com/spreadsheets/d/1vlR8o1Wgl-eUMoxqy97hYonnXAFmkQ4v/edit?usp=drive_link)
- **Tableau Dashboard:** [Explore the interactive dashboard](https://public.tableau.com/views/OlistBrazilE-CommerceDashboard/Olist-E-CommerceDashboard?:showVizHome=no)
- **Dataset:** [Olist Brazilian E-Commerce Public Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

## Methodology

The delivery and review analysis focused on delivered orders with recorded delivery dates and customer reviews.

- **Delivered orders:** Orders with status `delivered` and both delivery and estimated delivery dates recorded.
- **Late deliveries:** Orders delivered on a calendar day after the estimated delivery date. Dates were compared at day level rather than timestamp level to avoid incorrectly classifying same-day deliveries as late.
- **Review selection:** The most recent review was retained for each order because some orders had multiple reviews.
- **Analysis sample:** Of 99,441 orders, 95,824 met the criteria for the delivery and review analysis. This included 6,381 late orders and 89,443 on-time or early orders.
- **Statistical testing:** A Mann–Whitney U test was used to compare review-score distributions, and a 95% confidence interval was calculated for the difference in mean review scores.
- **Cross-validation:** SQL (DuckDB) and Python (Pandas) calculations were cross-checked and produced identical group sizes and average review scores.

### Limitations

- The data is observational, so associations should not be interpreted as causal effects.
- The comparison does not control for potential differences between regions, sellers or product categories.
- Review scores represent customers who chose to leave reviews and may not reflect the experiences of all customers.
- Orders without delivery dates or reviews were excluded from the delivery and review analysis.
- Delivery lateness is measured against the marketplace's estimated delivery date, rather than a universal delivery standard.

## Dataset

The project uses the Olist Brazilian E-Commerce Public Dataset, containing 99,441 order records from 2016–2018 across linked tables covering customers, orders, products, sellers, payments and reviews.

Monetary values are reported in Brazilian reais (BRL).

**Source:** [Kaggle — Olist Brazilian E-Commerce Public Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

**License:** CC BY-NC-SA 4.0.

## Project Structure

```text
Olist-Brazilian-E-Commerce-Analysis/
│
├── Olist_Analysis.ipynb
├── README.md
└── tableau/
    └── README.md
```

The Excel workbook is hosted externally on Google Drive because of its file size.
