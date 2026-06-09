SQL Data Analysis Project (PostgreSQL)
## Overview

This project demonstrates a complete SQL-based data analysis workflow using PostgreSQL.
It covers database creation, data ingestion from CSV, and analytical queries to extract business insights.

The dataset simulates retail sales data including orders, products, regions, sales, quantity, and profit.

Tech Stack
PostgreSQL 14
SQL (DDL + DML + Analytical Queries)
CSV Data Import
Linux (WSL Ubuntu)
Dataset

A sample sales dataset containing:

Order ID
Order Date
Region
Category
Product
Sales
Quantity
Profit
Project Steps
1. Database Setup
Created PostgreSQL database: sales_db
Created table sales with proper schema
2. Data Import
Imported CSV data using \copy command
\copy sales(order_id, order_date, region, category, product, sales, quantity, profit)
FROM 'sales.csv'
DELIMITER ','
CSV HEADER;
3. Data Verification
SELECT * FROM sales;
SQL Analysis Performed
Total Metrics
Total Sales: 3660
Total Profit: 612
Total Quantity: 26
Average Order Value: 457.5
Sales Analysis
Highest sales region: East (1810)
Highest performing category: Technology (2600)
Product Insights
Top product by sales: Laptop
Top 3 profitable products:
Laptop
Phone
Tablet
Profit Analysis
Highest profit region: East
Profit margin calculated per product
Advanced SQL
Window functions used for ranking products by sales
RANK() OVER (ORDER BY SUM(sales) DESC)
Key Insights
East region dominates revenue generation
Technology category is the highest contributor
A small number of products generate most revenue
Sales distribution is highly skewed (Pareto pattern observed)
Skills Demonstrated
PostgreSQL database management
SQL querying (basic → advanced)
Data aggregation & grouping
Window functions
Business analytics thinking
Data cleaning & import workflows
Screenshots

Future Improvements
Power BI dashboard visualization
Python + SQL integration (Pandas + SQLAlchemy)
Automated reporting pipeline
Author

Built as part of a Data Analytics learning portfolio
