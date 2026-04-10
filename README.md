# Chinook SQL Query Practice

## Overview

This project uses the Chinook sample database in SQLite to practice and demonstrate core SQL skills on a realistic relational schema based on music store data.

The database includes customers, invoices, employees, tracks, albums, artists, and related entities, making it a useful environment for practicing joins, aggregations, filtering, formatting, ranking, and simple data-quality checks.

## Objective

The goal of this project is to:

- practice common SQL query patterns on a realistic relational database
- strengthen skills in joins, aggregation, filtering, and subqueries
- demonstrate business-style query outputs on customer, invoice, employee, and music data
- build confidence with SQLite syntax and query structuring

## Dataset

**Source:** Chinook sample database  
https://github.com/lerocha/chinook-database

This project uses the SQLite version of the Chinook database, which simulates a digital music store with tables such as:

- customers
- invoices
- invoice lines
- employees
- tracks
- albums
- artists

## Tools

- SQL
- SQLite
- DB Browser for SQLite or DBeaver

## What This Project Does

The SQL script demonstrates a range of core query patterns, including:

- subqueries
- aggregations with `COUNT()` and `GROUP BY`
- `JOIN` and `LEFT JOIN`
- self-joins for manager–employee relationships
- anti-join patterns using `LEFT JOIN ... IS NULL`
- `UNION`
- string formatting and concatenation
- date calculations in SQLite
- ranking with window functions
- lightweight table profiling and data checks

## Highlights

The script includes queries such as:

- listing tracks from a specific album using a subquery
- counting total invoices per customer with customer details
- listing tracks with album and artist context
- showing manager and employee reporting relationships
- finding artists who do not have albums
- combining customer and employee names using `UNION`
- checking whether customer city differs from invoice billing city
- formatting customer names and addresses for reporting
- generating employee user IDs from name substrings
- identifying employees with 15+ years at the company
- profiling customer table fields with row counts, distinct counts, and null checks
- ranking cities by number of customers
- creating a custom invoice identifier

## Outputs

This project includes:

- `chinook_queries.sql` — collection of SQL queries for practice and demonstration
- `Chinook_Sqlite.sqlite` — SQLite database file used for the queries

## Project Structure

```text
sql-chinook-analytics-practice/
├── Chinook_Sqlite.sqlite
├── chinook_queries.sql
└── README.md
```

## How to Run

### Option A: SQLite CLI

1. Open the SQLite database file:
   ```bash
   sqlite3 Chinook_Sqlite.sqlite
   ```
2. Run the SQL script:
   ```sql
   .read chinook_queries.sql
   ```

### Option B: DB Browser for SQLite or DBeaver

1. Open `Chinook_Sqlite.sqlite`.
2. Open `chinook_queries.sql`.
3. Run all queries or execute them section by section.

## Notes

- This project is written specifically for SQLite.
- SQLite string concatenation uses `||` instead of `CONCAT()`.
- The project is intended as SQL practice, but the queries are written in a business-style format where possible.
- This repo focuses more on query variety and skill demonstration than on a single business case narrative.

## Future Improvements

Potential next steps include:

- grouping queries into themed sections such as sales, customers, and employees
- adding comments with expected output examples
- expanding the project with more advanced CTE and window function exercises
- adding a short report summarizing the most useful queries