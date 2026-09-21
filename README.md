 E-Commerce Customer Churn Analysis Using MySQL

Project Overview

This project analyzes e-commerce customer data to identify customer
churn patterns and the factors associated with customer attrition.

Objectives

- Clean missing and inconsistent data
- Remove outliers
- Transform columns for easier analysis
- Compare churned and active customers
- Analyze tenure, complaints, orders and cashback
- Identify customer segments with higher churn
- Analyze customer return information using SQL joins

 Tools Used

- MySQL
- MySQL Workbench
- GitHub




Dataset Features

The dataset contains customer information including:

- Customer ID
- Churn status
- Tenure
- Preferred login device
- City tier
- Warehouse-to-home distance
- Preferred payment mode
- Gender
- Hours spent on the app
- Satisfaction score
- Marital status
- Complaints
- Coupon usage
- Order count
- Cashback amount

 Data Cleaning

The following operations were performed:

- Replaced missing numerical values using mean and mode
- Removed WarehouseToHome values greater than 100
- Standardized login devices and order categories
- Standardized payment-mode names
- Renamed incorrectly spelled columns

Data Transformation

- Created ComplaintReceived as Yes or No
- Created ChurnStatus as Churned or Active
- Dropped the original Churn and Complain columns
- Categorized customers according to warehouse distance

SQL Concepts Used

- SELECT
- UPDATE and DELETE
- ALTER TABLE
- Aggregate functions
- CASE statements
- GROUP BY and HAVING
- Subqueries
- INNER JOIN
- ORDER BY and LIMIT




Analysis Performed

1. Counted churned and active customers.
2. Calculated average tenure and total cashback for churned customers.
3. Calculated the percentage of churned customers who complained.
4. Identified churn by city tier and preferred order category.
5. Found the most common payment mode among active customers.
6. Analyzed coupon usage by gender.
7. Compared customer activity across order categories.
8. Identified married Tier-1 customers with above-average orders.
9. Combined customer-return and churn information using an INNER JOIN.

Repository Structure
- `SQL/` – Complete MySQL project script
- `Dataset/` – Dataset used in the project
- `Screenshots/` – Query-result screenshots
- `README.md` – Project explanation
How to Run the Project
1. Open MySQL Workbench.
2. Create or select the `ecomm` database.
3. Import the customer-churn dataset.
4. Open the SQL file from the `SQL` folder.
5. Execute the queries section by section.

Author
SILAMBARASAN KASILINGAM
