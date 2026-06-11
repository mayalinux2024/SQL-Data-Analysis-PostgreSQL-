## Overview

This project demonstrates a complete SQL-based data analysis workflow using PostgreSQL.
It covers database creation, data ingestion from CSV, and analytical queries to extract business insights.

The dataset simulates retail sales data including orders, products, regions, sales, quantity, and profit.

## Tech Stack
PostgreSQL 14
SQL (DDL + DML + Analytical Queries)
CSV Data Import
Linux (WSL Ubuntu)
Dataset

## A sample sales dataset containing:

Order ID
Order Date
Region
Category
Product
Sales
Quantity
Profit

## Project Steps

1. Database Setup
Created PostgreSQL database: sales_db
Created table sales with proper schema

3. Data Import
Imported CSV data using \copy command
\copy sales(order_id, order_date, region, category, product, sales, quantity, profit)
FROM 'sales.csv'
DELIMITER ','
CSV HEADER;

5. Data Verification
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

## Screenshots

<img width="851" height="212" alt="table_view" src="https://github.com/user-attachments/assets/c1c1cf5e-e39d-4d46-a470-9636dd68e87f" />

<img width="438" height="250" alt="total_sales" src="https://github.com/user-attachments/assets/a06fc3d6-cce5-48ff-95b0-4b910ed3c2b6" />

<img width="403" height="316" alt="sales_by_category" src="https://github.com/user-attachments/assets/e3b17abe-206e-4891-8de3-c2a02b04c54a" />

<img width="457" height="367" alt="profit_margin" src="https://github.com/user-attachments/assets/d2d83028-d005-490a-8677-103d8145c61e" />

<img width="427" height="388" alt="profit_by_region" src="https://github.com/user-attachments/assets/801c505b-a7c8-4e11-8d95-a54d958a8364" />

<img width="380" height="229" alt="ranking_products" src="https://github.com/user-attachments/assets/26a00d7b-b7ea-4d6d-aaec-f54d8faddb4c" />


## Future Improvements
Power BI dashboard visualization
Python + SQL integration (Pandas + SQLAlchemy)
Automated reporting pipeline
Author

## Built as part of a Data Analytics learning portfolio
