# Retail Sales Analysis -- SQL Project

## 📌 Project Overview

This project analyzes **retail sales data** using **PostgreSQL 17**.\
It demonstrates database creation, table design, data import from CSV,
and writing SQL queries to answer business-related questions such as
monthly sales trends, best-selling months, customer demographics, and
category-level performance.

## 🗂️ Dataset

-   **Source**: `SQL_Retail_Sales_Analysis.csv`\
-   **Table**: `retail_sales`\
-   **Schema**:

``` sql
CREATE TABLE retail_sales (
    transactions_id INT PRIMARY KEY,
    sale_date DATE,
    sale_time TIME,
    customer_id INT,
    gender VARCHAR(15),
    age INT,
    category VARCHAR(50),
    quantity INT,
    price_per_unit FLOAT,
    cogs FLOAT,
    total_sale FLOAT
);
```

Each row represents a single retail transaction with details on date,
time, customer demographics, and sales values.

------------------------------------------------------------------------

## 🚀 Steps to Run the Project

1.  **Set up PostgreSQL 17**

    -   Install [PostgreSQL 17](https://www.postgresql.org/download/)
        and pgAdmin 4.

    -   Create a database:

        ``` sql
        CREATE DATABASE sql_project_p1;
        ```

2.  **Create the Table**

    -   Run the SQL script:

        ``` sql
        \i Sql_retail_sales.sql
        ```

3.  **Import Data**

    -   Using `\copy` in psql:

        ``` sql
        \copy public.retail_sales (
           transactions_id, sale_date, sale_time, customer_id, gender, age, category,
           quantity, price_per_unit, cogs, total_sale
        )
        FROM 'C:/Users/Dell/Downloads/SQL_Retail_Sales_Analysis.csv'
        DELIMITER ',' CSV HEADER;
        ```

    -   Or via **pgAdmin → Import/Export Tool**.

4.  **Verify Import**

    ``` sql
    SELECT COUNT(*) FROM retail_sales;
    ```

------------------------------------------------------------------------

## 📊 Example Analysis Queries

### 1. Total sales by category

``` sql
SELECT category, SUM(total_sale) AS total_sales
FROM retail_sales
GROUP BY category
ORDER BY total_sales DESC;
```

### 2. Average monthly sales

``` sql
SELECT
    EXTRACT(YEAR FROM sale_date) AS year,
    EXTRACT(MONTH FROM sale_date) AS month,
    AVG(total_sale) AS avg_monthly_sale
FROM retail_sales
GROUP BY year, month
ORDER BY year, month;
```

### 3. Best selling month in each year

``` sql
WITH monthly_sales AS (
    SELECT
        EXTRACT(YEAR FROM sale_date) AS year,
        EXTRACT(MONTH FROM sale_date) AS month,
        SUM(total_sale) AS total_monthly_sale
    FROM retail_sales
    GROUP BY year, month
)
SELECT year, month, total_monthly_sale
FROM (
    SELECT year, month, total_monthly_sale,
           RANK() OVER (PARTITION BY year ORDER BY total_monthly_sale DESC) AS rnk
    FROM monthly_sales
) ranked
WHERE rnk = 1
ORDER BY year;
```

------------------------------------------------------------------------

## 📌 Key Learnings

-   Designing and creating tables in PostgreSQL.\
-   Importing CSV data into PostgreSQL using `\copy` and pgAdmin GUI.\
-   Writing SQL queries for **data aggregation, grouping, ranking, and
    analysis**.\
-   Gaining insights into **sales trends, customer demographics, and
    product categories**.

------------------------------------------------------------------------

## 🛠️ Tech Stack

-   **Database**: PostgreSQL 17\
-   **Tool**: pgAdmin 4\
-   **Language**: SQL

------------------------------------------------------------------------

✨ This project is useful for anyone learning **SQL for data analysis**
and understanding **business insights** through retail data.
