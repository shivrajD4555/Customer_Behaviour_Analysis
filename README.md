# Customer_Behaviour_Analysis
Data Analytics project showcasing Customer Behaviour Analysis Using Python, SQL, PowerBI.
Customer Shopping Behavior Analysis
1. Project Overview
This end-to-end data analytics project explores customer shopping behavior using Python, MySQL, and Power BI. The workflow covers loading a customer dataset, performing exploratory data analysis (EDA), cleaning and preparing the data, answering business questions with SQL, and presenting the analysis in an interactive Power BI dashboard.

Project objective: Turn raw customer shopping data into useful insights about purchasing patterns, product performance, discounts, subscriptions, shipping preferences, and customer segments.
2. Dataset
- File: customer_shopping_behavior (2).csv
- Records: 3,900
- Original columns: 18
- Subject: Customer shopping transactions and purchasing preferences
The dataset includes customer ID, age, gender, item purchased, category, purchase amount, location, size, color, season, review rating, subscription status, shipping type, discount usage, previous purchases, payment method, and purchase frequency.
3. Tools and Technologies
Tool	Purpose
Python	Data loading, exploration, cleaning, and feature creation
Pandas	Data manipulation and preparation
Jupyter Notebook	Running and documenting the Python workflow
MySQL	Storing prepared data and answering business questions
SQL	Aggregations, filtering, subqueries, CTEs, and window functions
SQLAlchemy / PyMySQL	Connecting Python to MySQL
Power BI	Building the customer behavior dashboard


4. Project Workflow
Step 1 — Load and explore the data
The CSV file is loaded into a Pandas DataFrame. Initial inspection uses methods such as:
- head() to preview records
- info() to inspect data types and non-null counts
- describe() to review numerical summaries
- isnull().sum() to identify missing values
Step 2 — Clean and prepare the data
The notebook includes the following preparation steps:
- Fill missing Review Rating values using the median review rating within each product category.
- Standardize column names to lowercase and replace spaces with underscores.
- Rename purchase_amount_(usd) to purchase_amount.
- Create an age_group column using quartile-based age groups: Young Adult, Adult, Middle-aged, and Senior.
- Create purchase_frequency_days by mapping purchase-frequency labels to an approximate number of days.
- Drop promo_code_used after checking that its values match discount_applied in the notebook.
Step 3 — Load prepared data into MySQL
The prepared DataFrame is written to the MySQL table customer in the database customer_behavior1.

The notebook uses SQLAlchemy with the PyMySQL driver to connect to a local MySQL server.
Step 4 — Analyze the data with SQL
The SQL script contains business-focused queries covering:
1. Revenue by customer gender.
2. Customers who used a discount and spent at least the overall average purchase amount.
3. The five products with the highest average review ratings.
4. Average purchase amount for Standard and Express shipping.
5. Customer count, average spend, and total revenue by subscription status.
6. The five products with the highest discount-use percentage.
7. New, Returning, and Loyal customer segmentation based on previous purchases.
8. The top three most-purchased products within each category.
9. Subscription status among customers with more than five previous purchases.
10. Revenue contribution by age group.
The SQL work demonstrates GROUP BY, aggregate functions, filtering, subqueries, CASE, CTEs, and ROW_NUMBER() window functions.
Step 5 — Build the Power BI dashboard
The Power BI report is provided as customer_behavior_dashboard1.pbix.

Use the report to explore customer shopping behavior and review the analysis visually. The SQL questions above describe the main business areas investigated in the project.
5. Analysis Areas and Results
The project is designed to investigate:
- Customer insights: Differences in purchasing behavior across gender and age groups.
- Product performance: Product ratings and most-purchased products within categories.
- Discount behavior: Products with higher discount usage and spending by discount users.
- Subscription analysis: Customer counts, average spending, and revenue for subscribers and non-subscribers.
- Shipping preferences: Average purchase amounts for Standard and Express shipping.
- Customer loyalty: New, Returning, and Loyal customer segments, plus repeat-buyer subscription patterns.
The SQL file contains the queries used to answer these questions. Specific numerical findings should be read from the query output and the Power BI report rather than assumed from the workflow description.
6. How to Run the Project
Prerequisites
Install or have access to:
- Python 3
- Jupyter Notebook
- MySQL Server and MySQL Workbench (or another MySQL client)
- Power BI Desktop
Install the Python dependencies:
pip install pandas sqlalchemy pymysql jupyter
Run the Python notebook
1. Keep the CSV file and notebook in an accessible project folder.
2. Open customer_shopping_behavior-Copy1.ipynb in Jupyter Notebook.
3. Update the CSV path in the pd.read_csv() cell to match your local file location.
4. Run the notebook cells in order.
5. In the MySQL connection cell, enter your own MySQL username, password, host, port, and database details. Do not publish real passwords in the notebook or repository.
6. Run the database-loading cell to create or replace the customer table.
Run the SQL analysis
1. Start MySQL Server.
2. Open Customer_Behavior_SQL.sql in MySQL Workbench.
3. Execute the script. It creates and selects the customer_behavior1 database, then runs the analysis queries.
4. Review the result set for each business question.
Note: The SQL script expects the prepared customer table to exist. Run the notebook's database-loading step first, and confirm that the database and table names match.
Open the Power BI report
1. Open customer_behavior_dashboard1.pbix in Power BI Desktop.
2. If Power BI requests a data-source update or credentials, configure the connection for your local environment.
3. Refresh the report if the underlying data source is connected and available.
7. Project Files
File	Description
customer_shopping_behavior (2).csv	Source customer shopping dataset
customer_shopping_behavior-Copy1.ipynb	Python EDA, cleaning, feature creation, and MySQL loading
Customer_Behavior_SQL.sql	SQL business analysis queries
customer_behavior_dashboard1.pbix	Power BI dashboard report
README.md	Project documentation


8. Skills Demonstrated
Python · Pandas · Exploratory Data Analysis · Data Cleaning · Feature Engineering · MySQL · SQL Queries · Subqueries · CTEs · Window Functions · SQLAlchemy · Power BI · Data Visualization · Business Analysis
