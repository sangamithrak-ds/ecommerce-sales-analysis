# E-commerce Sales Analysis (2010–2011)

## Project Overview

This project analyzes an online retail dataset to identify sales trends, customer purchasing behaviour, top-performing products, and country-wise revenue.

The objective is to extract meaningful business insights using Python, SQL, and Tableau.

## Live Dashboard

**[View Interactive Tableau Dashboard](https://public.tableau.com/app/profile/sangamithra.k2707/viz/Ecommerce_Sales_Analysis_2010_2011/E-commerceSalesDashboard?publish=yes)**

## Dataset

- **Dataset:** UCI Online Retail Dataset
- **Period:** December 2010 – December 2011
- **Original Records:** 541,909
- **Original Features:** 8

The dataset contains invoice numbers, product descriptions, quantities, unit prices, invoice dates, customer IDs, and countries.

## Tools and Technologies

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- SQL (SQLite)
- Tableau Public
- Jupyter Notebook

## Project Workflow

### 1. Data Cleaning and Preprocessing

- Identified and removed duplicate records.
- Removed cancelled transactions.
- Excluded records with non-positive quantities and unit prices.
- Handled missing values where necessary.
- Created a Revenue column using Quantity × UnitPrice.

### 2. Exploratory Data Analysis (Python)

Performed analysis on:

- Total revenue
- Best-selling products
- Top products by revenue
- Monthly revenue trends
- Country-wise sales
- Customer purchasing behaviour
- Repeat customer analysis

### 3. SQL Analysis

Used SQLite to perform:

- Total revenue calculation
- Transaction analysis
- Top 10 products by revenue
- Monthly revenue analysis
- Country-wise revenue analysis
- Top 10 customers by spending
- Repeat customer identification

### 4. Tableau Visualization

Created an interactive dashboard containing:

- Total Revenue KPI
- Total Transactions KPI
- Monthly Revenue Trend
- Country-wise Revenue
- Top 10 Products
- Top 10 Customers
- Repeat Customer Analysis

## Key Business Insights

- **Total Revenue:** £10,642,110.80
- **Total Transactions:** 19,959 unique invoices.
- **Cleaned Records:** 524,878.
- **Top Revenue Market:** United Kingdom.
- **Highest Revenue Month:** November 2011.
- **Lowest Revenue Month:** February 2011.
- **Repeat Customers:** Approximately 65.58% of identified customers.

Note: December 2011 contains data only through December 9. Customer statistics exclude records with missing CustomerID values.

## Project Files

- `ecommerce_sales_analysis.ipynb` – Python analysis and visualizations.
- `data/cleaned_sales_data.csv` – Cleaned dataset.
- `sales_analysis.db` – SQLite database.

## Conclusion

This project demonstrates how Python, SQL, and Tableau can be combined to clean, analyze, and visualize retail sales data. The findings provide insights into revenue performance, customer behaviour, and product sales.

---

**Author:** Integrated MSc Data Science Student

**Project Type:** Data Analytics / Exploratory Data Analysis