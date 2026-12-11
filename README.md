# Retail Sales Analysis: SQL and Interactive Dashboard

End-to-end analysis of retail sales data. PostgreSQL queries answer core business questions about revenue, customers, categories and shopping times, and an interactive dashboard presents the results with filters.

<!-- Add a screenshot of the dashboard here after saving it to docs/dashboard-preview.png:
![Dashboard preview](docs/dashboard-preview.png) -->

## Project Overview

This project works with 2,000 retail transactions from January 2022 to December 2023. It covers the full analyst workflow: loading the raw data, cleaning it, exploring it with SQL, and presenting the findings in a dashboard that business users can filter themselves.

## Objectives

- Clean the raw data and check it for missing values
- Answer business questions on sales, customers and products using SQL
- Compare revenue and profit across categories, months and customer groups
- Build an interactive dashboard with year, category, gender and age filters

## Dataset

The file `Retail__Sales_raw_data.csv` has 2,000 rows and 11 columns.

| Column | Description |
|---|---|
| `transactions_id` | Unique ID of each transaction |
| `sale_date` | Date of the sale |
| `sale_time` | Time of the sale |
| `customer_id` | ID of the customer |
| `gender` | Gender of the customer |
| `age` | Age of the customer |
| `category` | Product category (Beauty, Clothing, Electronics) |
| `quantiy` | Units sold (the column name is misspelled in the CSV) |
| `price_per_unit` | Price of one unit |
| `cogs` | Cost of goods sold for the transaction |
| `total_sale` | Total sale value (quantity × price per unit) |

**Data quality:** 3 rows have no quantity, price or sale value, and 10 rows have no age. Profit is calculated as `total_sale - cogs`. The file has no currency, so figures are shown without a symbol.

## Tools Used

- **PostgreSQL** for the database, cleaning and analysis queries
- **Python (pandas)** for data checks and dashboard calculations
- **HTML, JavaScript and Chart.js** for the interactive dashboard

## Business Questions Answered with SQL

The queries in `retail_sales_analysis.sql` cover:

1. How many records and how many unique customers are in the dataset?
2. Which product categories exist?
3. What are all sales made on a specific date (2022-11-05)?
4. Which Clothing transactions sold more than 4 units in November 2022?
5. What are the total sales for each category?
6. What is the average age of customers who buy Beauty products?
7. Which transactions have a total sale above 1,000?
8. How many transactions did each gender make in each category?
9. What is the average sale per month, and which month is best in each year?
10. Who are the top 5 customers by total sales?
11. How many unique customers bought from each category?
12. How many orders fall in each shift (Morning before 12:00, Afternoon 12:00 to 17:59, Evening 18:00 and later)?

## Dashboard

The file `dashboard/retail_sales_dashboard.html` is a single-page interactive dashboard.

- **Filters:** year, category, gender and age group, with a reset button
- **Summary numbers:** revenue, gross profit, profit margin, orders, average order value and customers
- **Charts:** monthly revenue (2022 vs 2023), revenue and profit by category, revenue by hour of day, and revenue by customer age group
- **Key findings:** recalculated automatically for the selected filters

To view it, download the file and open it in a web browser. It needs an internet connection to load the chart library and font.

## Key Findings

Based on the 1,997 transactions that have sale values:

- Total revenue is 911,720 and gross profit is 721,957, a profit margin of 79.2%.
- Revenue grew 1.3% from 2022 to 2023.
- Electronics brings in the most revenue (34% of the total), but profit margins are almost the same in all three categories (78.6% to 79.7%).
- December is the strongest month and February the weakest.
- 70 orders (3.5%) were sold below cost, and all of them were single-unit sales.
- The top 5 customers account for 16.3% of revenue.

## How to Run

1. Create a database, for example `CREATE DATABASE p1_retail_db;`.
2. Run the `CREATE TABLE` statement at the top of `retail_sales_analysis.sql`.
3. Import `Retail__Sales_raw_data.csv` into the `retail_sales` table, using the header row. The table column is named `quantity`, while the CSV header is spelled `quantiy`.
4. Run the remaining queries in the SQL file one at a time.
5. Open `dashboard/retail_sales_dashboard.html` in a browser.

## Repository Structure

```
retail-sales-sql-dashboard/
├── data/
│   └── Retail__Sales_raw_data.csv
├── dashboard/
│   └── retail_sales_dashboard.html
├── retail_sales_analysis.sql
└── README.md
```

## Author

**Shantanu Sharma**
Retail operations professional with 5+ years of experience, building data analytics skills in SQL (PostgreSQL), Python, Excel and Power BI.
