# Black_Friday_Sales_Analysis
# Black Friday Sales Analysis

Capstone Project | Data Analytics with GenAI

An end-to-end retail analytics project that turns Black Friday transaction data into customer, product and city-level insights, with SQL, Python, statistics and an interactive dashboard.

## Business Context

Black Friday is a major revenue opportunity for large retailers, but it also brings fragmented customer behavior, uneven product demand, differences between metro and Tier-2/Tier-3 cities, and pressure to prove marketing ROI.

Leadership wants a data-driven answer to four questions:

- Which customer segments contribute the most to sales, and which are underpenetrated?
- How do age, occupation and city tenure influence purchase size and category mix?
- Which product categories dominate, and where are the cross-selling and upselling opportunities?
- How can targeted campaigns and loyalty strategies retain high-value customers beyond Black Friday?

## Project Objective

Acting as a Data Analytics Consultant for a Retail Analytics Center of Excellence, this project uncovers patterns in customer behavior, product demand and sales performance by:

- Analyzing customer demographics and lifestyle factors to find high-value and underserved segments
- Evaluating product category performance, cross-category affinities and underperformers
- Developing KPIs such as average purchase per customer, repeat purchase rate and city-level contribution
- Applying statistical testing to validate business hypotheses
- Building interactive dashboards in Power BI / Tableau
- Delivering strategic recommendations for campaigns, loyalty programs and inventory planning

## Suggested Project Scope & Tools

| Tool | Applications |
|------|--------------|
| Excel | Data validation, exploratory summaries, hypothesis tracking |
| SQL | Data extraction, joins and aggregations |
| Python | Data wrangling, EDA, anomaly detection, visualization |
| Statistics | Hypothesis testing, correlation and inferential analysis |
| Power BI / Tableau | Executive dashboard with KPIs, visuals and filters |

## Project Deliverables

1. **Business Understanding & KPI Framework** – business needs translated into analytical objectives and KPIs (total sales, average purchase per customer, repeat purchase rate, category penetration, city-wise contribution, high-value segment share).
2. **Data Acquisition & Validation** – data imported and checked for completeness, with missing values in Product_Category_2 and Product_Category_3 handled and categorical fields standardized.
3. **Exploratory Data Analysis & Descriptive Statistics** – purchase distributions, category frequency, city-level revenue, high-spending segments and outlier detection.
4. **Customer & Product Segmentation Analysis** – segments by demographics and city tenure, product affinities, customer profiles (loyal, high-value, deal-seekers, one-time buyers) and spending across city categories A/B/C.
5. **Performance Dashboarding (Power BI / Tableau)** – interactive dashboards with drill-down by customer segment, product category, city and age group.
6. **Strategic Insights & Recommendations** – executive summary, top 5 insights and actionable recommendations backed by charts and KPIs.

## List of Datasets

| Table | Description |
|-------|-------------|
| Black Friday Data | Customer profiles, product details and purchase transactions (~550,000 records) |

## Data Tables Provided

| Column Name | Data Type | Description |
|-------------|-----------|-------------|
| User_ID | int64 | Unique identifier for each user (customer ID) |
| Product_ID | object | Unique identifier for each product |
| Gender | object | Sex of user (M/F) |
| Age | object | Age in bins (e.g., 0-17, 18-25) |
| Occupation | int64 | Occupation code of the customer (masked categorical value) |
| City_Category | object | Category of the city (A, B, C) |
| Stay_In_Current_City_Years | object | Number of years the user has stayed in the current city |
| Marital_Status | int64 | 0 = Single, 1 = Married |
| Product_Category_1 | int64 | Primary product category (masked; always present) |
| Product_Category_2 | float64 | Secondary product category (masked; may be missing) |
| Product_Category_3 | float64 | Tertiary product category (masked; may be missing) |
| Purchase | int64 | Purchase amount (final spend per transaction; target variable) |

## Project Workflow

- **Step 1: Business Understanding & Analytical Planning** – define challenges, goals, KPIs and hypotheses.
- **Step 2: Data Validation Using Excel** – check key fields, flag outliers and missing values, and maintain a Data Quality Log.
- **Step 3: Database Design and Table Creation (SQL DDL)** – create the `black_friday_data` table with keys and constraints.
- **Step 4: Data Ingestion into SQL** – load the CSV, verify row counts and run sanity queries.
- **Step 5: Connecting Python to SQL** – connect with SQLAlchemy / PyMySQL and query tables into Pandas.
- **Step 6: Data Cleaning, Transformations & Enhanced EDA in Python** – treat missing values, create Customer Lifetime Value, Category Breadth and City Loyalty Index, and plot with Matplotlib and Seaborn.
- **Step 7: Statistical Analysis in Python** – T-tests, ANOVA and correlation analysis with interpretation of results.
- **Step 8: Power BI / Tableau Dashboard Development** – build the Executive and Marketing dashboards.
- **Step 9: Strategic Insights & Recommendations** – summarize top insights and recommendations.

## Tools Used

SQL (MySQL), Python (Pandas, NumPy, Matplotlib, Seaborn, SciPy, Statsmodels), Excel, Power BI / Tableau
