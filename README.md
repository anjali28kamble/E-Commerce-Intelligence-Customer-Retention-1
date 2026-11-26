E-Commerce Intelligence & Customer Retention Analytics
An end-to-end data analytics portfolio project using the Brazilian Olist e-commerce dataset. The project explores marketplace performance, customer retention, product and payment patterns, and delivery experience using Python, DuckDB SQL, and Power BI.

Data period: 2016–2018
Project type: End-to-end Data Analytics / Business Intelligence
Report: Four-page interactive Power BI dashboard
Business objective
Understand marketplace performance across customers, orders, products, payments, sellers, and delivery experience. Identify retention patterns and operational signals that can inform business investigation and measurement.
Key business questions
1. What are the overall order and payment-value trends?
2. How many customers make repeat purchases, and how does retention evolve by cohort?
3. Which customer segments have the highest historical monetary value?
4. Which product categories, sellers, and payment methods contribute most to observed item sales/payment value?
5. How do delivery outcomes relate to customer review scores?
6. Which states and months show higher late-delivery rates?
Tools and technologies
- Python: pandas, NumPy, Jupyter Notebook; Matplotlib/Seaborn where used
- SQL: DuckDB
- BI: Microsoft Power BI, DAX, Power Query
- Version control: Git and GitHub
Workflow
1. Data preparation and cleaning, including date handling and analysis-ready tables.
2. SQL exploration of orders, customers, items, payments, reviews, products, and sellers.
3. Monthly cohort retention and customer-level RFM analysis.
4. Four-page Power BI report with a consistent Midnight Executive dark theme.
5. Validation of customer/order counts, payment totals, KPI definitions, and filter behaviour.
Power BI report pages
Page	Focus	Main content
1. Business Overview	Marketplace health	KPI cards, monthly payment trend, customer mix, state performance
2. Customer Retention	Customer behaviour	Cohort matrix, RFM segmentation, historical segment payment value
3. Revenue & Product	Commercial performance	Monthly payment trend, category item sales, payment method, seller performance
4. Delivery & Customer Experience	Operations and satisfaction	On-time delivery, late orders, review comparison, late-delivery rate by state


Selected findings
Metric	Finding
Total orders	99,441
Delivered orders	96,478
Unique delivered customers	93,358
Delivered payment value	R$15,422,461.77
Average order value	R$159.86
Repeat customers	2,801
Ever-repeat customer rate	3.0%
Delivered orders with valid delivery dates	96,470
On-time deliveries	88,644
Late deliveries	7,826
Late-delivery rate among valid-date deliveries	8.11%
Average review for on-time deliveries	4.29 / 5
Average review for late deliveries	2.57 / 5


Retention and RFM
- Customer frequency is based on distinct orders per customer_unique_id.
- Cohort analysis groups customers by first purchase month and tracks subsequent monthly activity.
- RFM uses recency, frequency, and monetary value to create customer groups.
- The analysis identified 1,373 Champions and 1,258 At Risk Repeat customers.
Metric definitions and limitations
- Payment value is not profit or net revenue. Cost data needed for profit calculation is not available in this analysis.
- AOV is delivered payment value divided by delivered orders.
- Item sales use order-item price and exclude freight; they should not be directly reconciled to payment totals.
- Repeat customer rate is the share of delivered customers with more than one delivered order in the observed dataset. It is an ever-repeat measure, not fixed-period retention.
- RFM monetary value represents historical observed payment value, not predicted lifetime value or recoverable revenue.
- Delivery/review comparison is observational. Lower reviews among late deliveries indicate association, not causation.
- Delivery-rate calculations use delivered orders classified as On Time or Late with valid delivery dates.
- The dataset is historical (2016–2018), not current marketplace performance.

ecommerce-customer-retention-analytics/
├── README.md
├── .gitignore
├── presentation/
│   └── Ecommerce_Customer_Retention_Presentation.pptx
├── notebooks/
│   ├── 01_Data_Cleaning.ipynb
│   ├── 02_SQL_Analysis.ipynb
│   └── 03_Customer_Retention_RFM_Analysis.ipynb
├── sql/
│   └── analysis_queries.sql
├── powerbi/
│   ├── Ecommerce_Customer_Retention.pbix
│   └── screenshots/
└── outputs/
    ├── cohort_retention.csv
    ├── customer_rfm_segments.csv
    └── rfm_segment_summary.csv

Adjust names to match your actual files. Do not add empty or misleading files just to match this example.
Reproduce the analysis
1. Download the Brazilian E-Commerce Public Dataset by Olist: https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce
2. Store source files locally in data/raw/ (do not commit raw files without checking dataset terms and repository size).
3. Open the notebooks in Jupyter and update local data paths.
4. Run notebooks in sequence.
5. Open the .pbix file in Power BI Desktop. Update local source paths in Power Query before refreshing if needed.


Author:
Anjali Kamble..

Dataset acknowledgement:
Brazilian E-Commerce Public Dataset by Olist, distributed via Kaggle