# Retail_Orders_Data_Analysis-main
Retail Orders ETL and Data Analysis project using Python, Pandas, SQL Server, and Kaggle API to generate business insights.
# Retail Orders ETL and Analysis

This project focuses on performing ETL (Extract, Transform, Load) and Data Analysis on a retail orders dataset using Python, Pandas, SQL Server, and Kaggle API.

## Project Overview

The main objective of this project is to clean raw retail data, load it into SQL Server, and perform SQL analysis to uncover valuable business insights such as revenue trends, top products, regional performance, and profit growth.

## Tools & Technologies Used

- Python
- Pandas
- SQL Server
- SQL
- Kaggle API
- Jupyter Notebook / VS Code

## Project Workflow

1. Downloaded dataset using Kaggle API  
2. Cleaned and transformed raw data using Pandas  
3. Handled missing values and optimized columns  
4. Created new KPIs like Profit, Discount, Sales Price  
5. Loaded processed data into SQL Server  
6. Performed SQL queries for business insights  

## Key Insights Generated

- Top revenue generating products  
- Region-wise sales performance  
- Monthly sales growth trends  
- Category-wise highest sales month  
- Profit growth by sub-category  

## Files Included

- `orders.csv` → Raw dataset  
- `etl.py` → Python ETL script  
- `sql_queries.sql` → SQL analysis queries  
- `README.md` → Project documentation  

## How to Run Project

1. Install dependencies

```bash
pip install pandas sqlalchemy kaggle
