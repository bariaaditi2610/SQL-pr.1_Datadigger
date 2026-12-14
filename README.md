DataDigger – SQL Database Management Project

Project Overview
DataDigger is a beginner-friendly SQL project created using MySQL. This project focuses on managing customer information, orders, products, and order details using SQL queries.

It demonstrates basic database operations such as creating tables, inserting records, updating data, deleting records, filtering data, sorting data, and performing aggregate calculations.

#Project Objectives
- Create and manage a database using MySQL.
- Store customer and product information.
- Manage customer orders and order details.
- Perform CRUD operations.
- Retrieve useful information using SQL queries.
- Calculate total revenue, average price, and product sales.

#Database Name
`DataDigger`

 Database Tables

1. Customers
Stores customer information.

- CustomerID
- Name
- Email
- Address

2. Orders
Stores customer order information.

- OrdersID
- CustomerID
- OrderDate
- TotalAmount

3. Products
Stores product information.

- ProductID
- ProductName
- Price
- Stock

4. OrderDetails
Stores details of products included in orders.

- OrderDetailID
- OrderID
- ProductID
- Quantity
- SubTotal

#SQL Concepts Used

- CREATE DATABASE
- CREATE TABLE
- INSERT INTO
- SELECT
- UPDATE
- DELETE
- WHERE
- ORDER BY
- BETWEEN
- GROUP BY
- SUM()
- COUNT()
- MAX()
- MIN()
- AVG()
- LIMIT
- CURDATE()
- INTERVAL

#Key Operations Performed

- Added customer, order, product, and order detail records.
- Updated customer addresses and order amounts.
- Deleted selected customer and order records.
- Filtered customers and orders using conditions.
- Sorted products by price.
- Calculated total revenue.
- Found the highest and lowest product prices.
- Identified the top 3 most sold products.
- Counted how many times a product was sold.

#Technology Used

- Database: MySQL
- Language: SQL
- Tool: MySQL Workbench / MySQL Editor

#How to Run the Project

1. Open MySQL Workbench or your MySQL editor.
2. Copy the SQL project code.
3. Execute the SQL script.
4. The `DataDigger` database will be created.
5. Explore the four tables and execute the queries.
6. View the results of each SQL operation.

#Learning Outcomes

Through this project, I learned how to:
- Create and manage databases.
- Perform CRUD operations.
- Write SQL queries.
- Filter and sort records.
- Use aggregate functions.
- Analyze customer, order, and product data.

#Project Name
DataDigger – SQL Database Management Project
