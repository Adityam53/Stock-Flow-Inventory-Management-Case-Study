# StockFlow - Inventory Management Case Study

## Candidate

Aditya Moorjmalani

## GDrive Document Link
https://drive.google.com/file/d/1qf8ODCjg9sQcwf8kiBo9m0jcQFKWbF7B/view?usp=drive_link

## Overview

This repository contains my solution for the StockFlow B2B Inventory Management case study.

The case study focuses on:

* Debugging and improving an existing API
* Designing a scalable database schema
* Implementing a low-stock alert system

## Part 1: Code Review and Debugging

Identified multiple issues in the provided API including:

* Missing input validation
* Lack of transaction handling
* SKU uniqueness not enforced
* No error handling
* Incorrect product-warehouse relationship

Refactored the implementation using:

* Proper validation
* Database transactions
* Clean error responses

---

## Part 2: Database Design

Designed a relational schema to support:

* Multiple warehouses per company
* Products stored across warehouses
* Inventory tracking with audit logs
* Supplier relationships
* Product bundles

Key design decisions:

* Separate inventory table for scalability
* Inventory logs for tracking changes
* Many-to-many mapping for suppliers

---

## Part 3: Low Stock Alerts API

Implemented an API to:

* Identify low-stock products
* Consider recent sales activity
* Support multiple warehouses
* Include supplier details for reordering

Key logic:

* Calculate sales velocity (last 30 days)
* Estimate days until stockout
* Compare against threshold

---

## Assumptions

* SKU is globally unique
* Recent sales window is 30 days
* Threshold is fixed or configurable per product
* Each product has at least one supplier

---

## Tech Stack

* Node.js
* Express.js
* PostgreSQL (assumed)
* SQL queries with transaction handling

---

## Notes

The focus of this solution was on:

* Data consistency
* Scalability
* Clean API design
* Real-world production considerations
