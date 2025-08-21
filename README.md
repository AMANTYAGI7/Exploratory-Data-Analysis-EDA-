# Exploratory-Data-Analysis (EDA) 

Welcome to my SQL-based Exploratory Data Analysis (EDA) project! 🚀
This project demonstrates how we can analyze data stored in a relational database using only SQL queries — no Python or R required.

📌 Project Overview

The goal of this project is to explore data stored in a Data Warehouse Analytics database and generate meaningful insights using SQL.
It covers multiple phases of EDA, including:

Data Exploration – Understanding tables, columns, and database structure.

Dimension Exploration – Analyzing dimensions like customers, products, and dates.

Measures Exploration – Calculating key business metrics such as sales, orders, and customers.

Magnitude Analysis – Looking at totals, averages, and revenue across different dimensions.

Ranking Analysis – Identifying top and bottom performers (products & customers).

🗂️ Data Used

The project is based on three tables under the gold schema:

dim_customers – Customer details (demographics, location, etc.)

dim_products – Product details (category, cost, etc.)

fact_sales – Sales transactions (orders, dates, quantities, revenues)

🔎 What This Script Does

Here’s a quick breakdown of the insights generated:

Step 1: Data Exploration

Explore all tables and columns in the database.

Step 2: Dimension Exploration

Find customer countries.

List product categories, subcategories, and product names.

Identify the first & last order dates.

Calculate total years of sales available.

Find youngest and oldest customers.

Step 3: Measures Exploration

Total sales, total orders, total products, and total customers.

Average selling price and number of items sold.

Combined report of all key metrics.

Step 4: Magnitude Analysis

Customers by country & gender.

Products by category (count, average cost, revenue).

Revenue by customers and countries.

Step 5: Ranking Analysis

Top 5 best-performing products.

Bottom 5 worst-performing products.

Top 10 customers by revenue contribution.

📈 Example Insights

Which countries generate the most sales?

What are the top-selling products?

Who are the best customers driving revenue?

How much revenue comes from each product category?

🚀 How to Use

Clone this repository.

Run the SQL script in your SQL Server Management Studio (SSMS).

Make sure the required tables (gold.dim_customers, gold.dim_products, gold.fact_sales) are already loaded with data.

Execute the script step by step to view results.


✨ If you like this project, feel free to star ⭐ the repo or suggest improvements!
