Database Assignment - Week 8

Student: Malyun Ibrahim Mohamed  
Course: Database Management Systems  

---

Question Chosen: Q1 - Build a Complete Database Management System

 Overview
For this assignment, I designed a simple **E-commerce Store** database in MySQL.  
The idea is to manage customers, products, orders, and payments.  

What I Did
- Created tables with **primary keys and foreign keys**  
- Added relationships:
  - Customers → Orders (one-to-many)  
  - Orders → Products (many-to-many using Order_Items)  
  - Order → Payment (one-to-one)  
- Added constraints like **NOT NULL** and **UNIQUE**  

File
- `ecommerce_schema.sql` → contains all SQL statements for the database and tables  

How to Run
1. Open MySQL Workbench (or terminal).  
2. Run:  
   ```sql
   source ecommerce_schema.sql;
