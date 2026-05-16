# Customer_Behavior_Analysis_Project

Project Overview

This project demonstrates a comprehensive, company-level data analytics workflow designed to help a leading retail company understand customer shopping behavior
. By following the complete data analytics lifecycle—from defining a business problem to final stakeholder presentation—this project uncovers trends in demographics, product categories, and purchasing patterns to optimize marketing and product strategies
.

Business Problem Statement

The management team identified changes in purchasing patterns and sought to answer: "How can the company leverage customer shopping data to identify trends, improve customer engagement, and optimize marketing strategies?"
. Key areas of interest included the impact of discounts, review ratings, and subscription status on long-term loyalty
.

Technical Stack

- Python (Jupyter Notebook): Data cleaning, exploratory data analysis (EDA), and feature engineering
.
- SQL (PostgreSQL/SQL Server): Advanced data analysis and business question answering
.
- Power BI: Interactive dashboard development for KPI tracking
.
- Libraries: pandas, sqlalchemy, psycopg2 (or pyodbc), and SQLAlchemy
.

Project Workflow

1. Data Cleaning & Feature Engineering (Python)
- Imputation: Handled missing values in review_rating by using the median rating within each specific category to maintain data integrity
.
- Standardization: Converted column names to snake_case (all lowercase with underscores) for consistent referencing in SQL and Python
.
- Feature Engineering:

   * Created an age_group column to segment customers into Young Adult, Adult, Middle-Aged, and Senior
.

   * Mapped textual frequency_of_purchases (e.g., Weekly, Monthly) to numeric purchase_frequency_days
.
- Data Integrity: Identified and dropped redundant columns, such as promo_code_used, which perfectly mirrored discount_applied
.


2. Advanced Data Analysis (SQL)

   The cleaned dataset was loaded into a database to answer critical business questions using CTEs, Window Functions, and Subqueries
:
- Demographic Revenue: Calculated the total revenue split between male and female customers
.

- Top Performance: Identified the top five highest-rated products (e.g., gloves, sandals) for premium marketing
.

- Customer Segmentation: Classified the customer base into "New," "Returning," and "Loyal" segments based on previous purchase counts
.

- Subscription ROI: Analyzed whether repeat buyers were likely to subscribe, discovering that a large portion of loyal customers remain unsubscribed
.

- Regional Rankings: Used the ROW_NUMBER() window function to identify the top three most purchased products within every category
.


3. Interactive Dashboard (Power BI)

   Developed a fully interactive dashboard connected directly to the SQL database to track key metrics
:

- KPI Cards: Visualized Number of Customers, Average Purchase Amount ($141 avg), and Average Review Rating
.

- Subscription Insights: A donut chart showing the percentage of customers by subscription status
.

- Revenue Analysis: Clustered bar and column charts visualizing revenue and sales by product category and age group
.

Key Insights

1. Top Demographic: Young adults drive the most revenue for the business, followed by middle-aged and adult groups
.

2. Shipping Impact: Customers opting for express shipping have a higher average spend than those using standard shipping
.

3. Loyalty Gap: While the company has over 3,000 loyal customers, approximately 2,500 repeat buyers are not yet subscribed, signaling an opportunity to improve subscription offers
.
4. Product Quality: Footwear and clothing categories like gloves, sandals, and boots consistently receive the highest customer ratings
.
