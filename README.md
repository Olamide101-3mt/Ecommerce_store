📦 E-commerce Store Database
📖 Project Overview

This project implements a relational database schema for an E-commerce Store using MySQL.
The database is designed to manage customers, products, categories, orders, and payments, following best practices in database normalization.

🎯 Objectives

Apply database design principles and normalization.

Define relationships between multiple entities.

Enforce constraints such as primary keys, foreign keys, unique, and not null.

Provide a scalable foundation for real-world e-commerce operations.

🗂️ Database Schema
Entities and Relationships

Customers – store customer details.

Categories – classify products.

Products – store product details.

Orders – customer purchase transactions.

Order_Items – junction table for Many-to-Many between Orders & Products.

Payments – payment details for each order.

Relationships

A Customer can place many Orders (1:N).

An Order can contain many Products via Order_Items (M:N).

A Product belongs to one Category (N:1).

Each Order has one Payment (1:1).

🛠️ SQL Features Used

CREATE DATABASE and CREATE TABLE

PRIMARY KEY, FOREIGN KEY, UNIQUE, NOT NULL constraints

ENUM for order status & payment methods

ON DELETE CASCADE / SET NULL for referential integrity

CHECK constraint for product quantities

📂 File Structure
week8-database-assignment/
│── ecommerce_store.sql   # SQL script for database schema
│── README.md             # Documentation

⚙️ Setup Instructions

Clone Repository

git clone <your-repo-url>
cd week8-database-assignment


Run SQL Script in MySQL

SOURCE ecommerce_store.sql;


Verify Tables

SHOW TABLES;

📊 Example Query Usage

Insert a new customer:

INSERT INTO Customers (first_name, last_name, email, phone, address)
VALUES ('John', 'Doe', 'johndoe@email.com', '1234567890', '123 Main St');


Create a new order:

INSERT INTO Orders (customer_id, status) VALUES (1, 'Processing');


Link products to an order:

INSERT INTO Order_Items (order_id, product_id, quantity, subtotal)
VALUES (1, 2, 3, 150.00);

👨‍💻 Author

Wahab, Olamide
