# Read this first

meta: Guide | 5 min | Front matter | How this handbook works

This handbook takes you from “what is a database?” to answering real SQL interview questions. It is built from the free roadmap, articles and case studies on sqlint.com, arranged in the order a beginner actually needs them. You do not need any programming background; you do need a few minutes of hands-on practice per chapter.

##  The reading path

1. **Part 1, Foundations (chapters 1 to 7):** databases, SELECT, WHERE, ORDER BY, LIMIT, DISTINCT, NULL.
2. **Part 2, Core Querying (chapters 8 to 15):** aggregates, GROUP BY, HAVING, CASE, strings, LIKE, dates, JOINs.
3. **Part 3, Advanced SQL (chapters 16 to 24):** subqueries, CTEs, window functions, views, stored procedures, indexes, optimization, transactions, ACID.
4. **Part 4, SQL for Analytics (chapters 25 and 26):** streaks, funnels, cohorts, experiments and real business scenarios.
5. **Part 5, Case Studies (10 cases):** real business problems with full schema, solution and insight.
6. **Part 6, Interview Playbook (chapter 27):** patterns, method, theory and practice.
7. **Appendices:** cheat sheet, setup scripts, glossary, where to practise next.

##  How every chapter is built

A short story, plain-English explanation, worked examples with real verified output, common mistakes, interview questions, a mini-lab with an answer key and a recap. Case studies add a business problem, a rebuilt dataset, a solution with explanation, the business insight, the interview lens and a “go deeper” extension.

> **DIALECT: Which SQL do we use?** All examples run on SQLite, the engine behind the practice questions on sqlint.com. When PostgreSQL, MySQL or SQL Server behave differently, a dialect note says how.

> **TIP: Practise as you read** Open the free playground at sqlint.com/sql-practice beside this book and run every example, then change it and run it again. The setup script for the sample database is in Appendix B.


---

# Contents

meta: Contents | Full book | Front matter | Every part, chapter, case study and appendix

| Item | Level | Time |
|---|---|---|
| **Part 1: Foundations** |  |  |
| Chapter 1: Introduction to Databases | Beginner | 10 min |
| Chapter 2: SELECT Statement | Beginner | 12 min |
| Chapter 3: WHERE Clause | Beginner | 10 min |
| Chapter 4: ORDER BY | Beginner | 10 min |
| Chapter 5: LIMIT & OFFSET | Beginner | 10 min |
| Chapter 6: DISTINCT | Beginner | 11 min |
| Chapter 7: NULL Handling | Beginner | 10 min |
| **Part 2: Core Querying** |  |  |
| Chapter 8: Aggregate Functions | Intermediate | 12 min |
| Chapter 9: GROUP BY | Intermediate | 12 min |
| Chapter 10: HAVING Clause | Intermediate | 10 min |
| Chapter 11: CASE WHEN | Intermediate | 12 min |
| Chapter 12: String Functions | Intermediate | 10 min |
| Chapter 13: Pattern Matching (LIKE & REGEXP) | Intermediate | 10 min |
| Chapter 14: Date Functions | Intermediate | 12 min |
| Chapter 15: JOINs | Intermediate | 25 min |
| **Part 3: Advanced SQL** |  |  |
| Chapter 16: Subqueries | Advanced | 17 min |
| Chapter 17: Common Table Expressions (CTEs) | Advanced | 15 min |
| Chapter 18: Window Functions | Advanced | 25 min |
| Chapter 19: Views | Advanced | 10 min |
| Chapter 20: Stored Procedures | Advanced | 15 min |
| Chapter 21: Indexes | Advanced | 17 min |
| Chapter 22: Query Optimization | Advanced | 22 min |
| Chapter 23: Transactions: COMMIT & ROLLBACK | Advanced | 12 min |
| Chapter 24: ACID Properties | Advanced | 12 min |
| **Part 4: SQL for Analytics** |  |  |
| Chapter 25: Advanced Analytics SQL | Expert | 30 min |
| Chapter 26: Real Business SQL Scenarios | Expert | 30 min |
| **Part 5: Case Studies** |  |  |
| Case Study 1: Monthly Revenue Report | Beginner | 20 min |
| Case Study 2: Sales Quota Attainment | Intermediate | 30 min |
| Case Study 3: Sales Commission Calculation | Beginner | 20 min |
| Case Study 4: Customer Segmentation with RFM | Intermediate | 30 min |
| Case Study 5: Subscription Cohort Retention | Expert | 40 min |
| Case Study 6: Website Conversion Funnel | Intermediate | 30 min |
| Case Study 7: Multi-Touch Revenue Attribution | Advanced | 40 min |
| Case Study 8: Stockout Risk Prediction | Advanced | 40 min |
| Case Study 9: Fraud Detection with Velocity Rules | Advanced | 40 min |
| Case Study 10: Org Chart Rollups with Recursive Queries | Expert | 45 min |
| **Part 6: Interview Playbook** |  |  |
| Chapter 27: SQL Interview Preparation | Expert | 30 min |
| Appendix A: The SQL Cheat Sheet |  |  |
| Appendix B: Setup Scripts |  |  |
| Appendix C: Glossary |  |  |
| Appendix D: Where to Practise Next |  |  |


---

# Part 1: Foundations

meta: Beginner | 7 chapters | Part 1 | Before you write a clause

Before you write a clause, you need a picture of what a database is, how tables connect and what SQL really does. Part 1 builds that picture, then walks through the seven building blocks every query uses: SELECT, WHERE, ORDER BY, LIMIT, DISTINCT and NULL.


---

# Chapter 1: Introduction to Databases

meta: Beginner | 10 min | Part 1 | From messy spreadsheets to your first SQL queries

## 1.1 Monday morning at Brew & Bite

> **STORY: Meet Kavya** Kavya runs Brew & Bite, a café with an ordering app and regulars in four cities. Every sale since day one lives in one spreadsheet. On Monday she asks: **”Who are my best customers, and what do they order?”** Nobody can answer quickly.

Three things broke as the business grew: the same person was typed three ways (“Aisha Khan”, “aisha khan”, “A. Khan”), everyone edited one file and produced conflicting copies, and the sheet slowed to a crawl at hundreds of thousands of rows. A **database** fixes all three.

## 1.2 What is a database?

A **database** is an organised collection of data, stored so that many people and programs can add, find, change and combine it quickly, safely and at the same time.

|  | Spreadsheet | Database |
|---|---|---|
| Structure | Free-form: any cell holds anything | Strict: every column has a type and rules |
| Users at once | One or a few; conflicting copies | Thousands, coordinated by the system |
| Size | Sluggish early (Excel’s hard limit is about 1 million rows) | Millions to billions of rows |
| Data quality | Typos allowed | Rules reject bad data (constraints) |
| Questions | Filters, pivots, formulas | Anything, in one language: SQL |
| Safety | Save, undo, manual backups | Transactions, permissions, automated backups |

> **TIP: Spreadsheets are not the enemy** They are excellent for quick, one-off analysis. The skill is knowing when your data has outgrown them.

## 1.3 Anatomy of a table

Data lives in **tables**. A table has **columns** (one kind of fact, each with a data type), **rows** (one complete item) and **cells** (one value). A **primary key** is a column whose value is unique for every row and never empty.

| Term | Meaning | In the customers table |
|---|---|---|
| Table | A collection of rows about one kind of thing | customers |
| Column (field) | One attribute with a name and a type | city (TEXT) |
| Row (record) | One item, described by every column | the row for Aisha Khan |
| Cell (value) | Where a row meets a column | ‘Pune’ |
| Primary key | Uniquely identifies each row | customer_id |

Common data types: INTEGER (whole numbers), DECIMAL/NUMERIC (exact decimals, for money), TEXT/VARCHAR (text), DATE/TIMESTAMP (dates and times), BOOLEAN (true or false).

> **DIALECT: SQLite and dates** SQLite has no separate DATE type: dates are stored as text in YYYY-MM-DD form, which sorts correctly. PostgreSQL, MySQL and SQL Server enforce real DATE types.

Three rules of thumb: one table is one kind of thing, one row is one thing, one column is one fact of one type.

## 1.4 Tables that talk to each other

Instead of repeating a customer’s city on every order, a **relational** database splits data into focused tables connected by **keys**. The Brew & Bite database has four tables:

- `customers(customer_id PK, name, city, joined_on)`
- `products(product_id PK, name, category, price)`
- `orders(order_id PK, customer_id FK, order_date)`
- `order_items(order_id FK, product_id FK, quantity)`

A **foreign key (FK)** stores another table’s primary key. One customer places many orders; one order has many items; one product appears on many order lines. Because an order can hold many products and a product can appear in many orders (a many-to-many relationship), the middle table `order_items` turns it into two one-to-many links.

Follow the keys for order 101: it belongs to customer 1 (Aisha Khan, Pune) and contains 2 Cappuccinos at Rs.160 and 1 Blueberry Muffin at Rs.110, a total of **Rs.430**. Nobody retyped her name or the product names: the order stores only small IDs.

Why splitting wins: fix a fact once, no contradictions, smaller and faster tables, and the database can enforce that every order points at a real customer (**referential integrity**).

## 1.5 What is a DBMS, and where does SQL fit?

The **database** is the organised data. A **DBMS** (database management system) is the software that stores it, protects it, serves many users and runs your requests. Think of a restaurant: you are the guest, SQL is the order slip, the DBMS is the kitchen and the disk is the pantry. Inside the DBMS a query is parsed, planned (the fastest route is chosen), executed and read from or written to disk.

| System | What it is | Where you meet it |
|---|---|---|
| SQLite | A tiny database engine in a single file; no server | Phones, browsers, learning tools |
| PostgreSQL | Open-source, feature-rich server database | Startups, analytics, data engineering |
| MySQL / MariaDB | Popular open-source server database | Websites and web apps |
| SQL Server | Microsoft’s database system | Enterprises, reporting |
| Oracle | Long-established commercial database | Banks, large enterprises |
| BigQuery / Snowflake | Cloud data warehouses | Company-wide analytics |

> **DIALECT: One language, many dialects** SQL is a standard, but every system adds its own accent. The core (SELECT, WHERE, JOIN, GROUP BY) works almost everywhere; differences hide in details such as LIMIT versus TOP, date functions and joining text.

## 1.6 SQL: say what you want, not how

SQL is **declarative**: you describe the result and the database decides how to compute it. SQL commands fall into five families:

| Family | Purpose | Example |
|---|---|---|
| DDL | Define or change structure | CREATE TABLE customers (...); |
| DML | Change the rows | INSERT INTO customers VALUES (...); |
| DQL | Read rows | SELECT name FROM customers; |
| DCL | Control permissions | GRANT SELECT ON customers TO analyst; |
| TCL | Group changes safely | COMMIT; |

A query answers three questions: which columns (`SELECT`), which table (`FROM`), which rows (`WHERE`). Statements end with a semicolon, keywords are not case-sensitive, text goes in single quotes, and `--` starts a comment.

## 1.7 Hands-on: your first queries

```sql
SELECT * FROM customers;
```

| customer_id | name | city | joined_on |
|---|---|---|---|
| 1 | Aisha Khan | Pune | 2026-01-12 |
| 2 | Ravi Menon | Mumbai | 2026-01-20 |
| 3 | Sara Lee | Pune | 2026-02-03 |
| 4 | Dev Patel | Bengaluru | 2026-02-14 |
| 5 | Meera Nair | Mumbai | 2026-03-01 |
| 6 | Omar Sheikh | Delhi | 2026-03-09 |
| 7 | Tara Das | Pune | 2026-03-22 |
| 8 | Kabir Rao | Bengaluru | 2026-04-05 |

*8 rows*

```sql
SELECT COUNT(*) AS total_orders
FROM orders;
```

| total_orders |
|---|
| 12 |

*1 row*

```sql
SELECT name, city
FROM customers
WHERE city = 'Pune';
```

| name | city |
|---|---|
| Aisha Khan | Pune |
| Sara Lee | Pune |
| Tara Das | Pune |

*3 rows*

```sql
SELECT name, price
FROM products
WHERE price > 150
ORDER BY price DESC;
```

| name | price |
|---|---|
| Cold Brew | 190 |
| Veg Sandwich | 180 |
| Cappuccino | 160 |

*3 rows*

A sneak peek at joins (Chapter 15 covers them fully):

```sql
SELECT o.order_id, c.name AS customer, o.order_date
FROM orders o
JOIN customers c ON c.customer_id = o.customer_id
WHERE o.order_id <= 105;
```

| order_id | customer | order_date |
|---|---|---|
| 101 | Aisha Khan | 2026-04-01 |
| 102 | Ravi Menon | 2026-04-01 |
| 103 | Aisha Khan | 2026-04-02 |
| 104 | Sara Lee | 2026-04-02 |
| 105 | Dev Patel | 2026-04-03 |

*5 rows*

## 1.8 The payoff: five business questions, five queries

Which products sell best?

```sql
SELECT p.name, SUM(oi.quantity) AS units_sold
FROM order_items oi
JOIN products p ON p.product_id = oi.product_id
GROUP BY p.name
ORDER BY units_sold DESC
LIMIT 2;
```

| name | units_sold |
|---|---|
| Cappuccino | 7 |
| Blueberry Muffin | 6 |

*2 rows*

How much did we earn each day?

```sql
SELECT o.order_date, SUM(oi.quantity * p.price) AS revenue
FROM orders o
JOIN order_items oi ON oi.order_id = o.order_id
JOIN products p ON p.product_id = oi.product_id
GROUP BY o.order_date
ORDER BY o.order_date;
```

| order_date | revenue |
|---|---|
| 2026-04-01 | 680 |
| 2026-04-02 | 770 |
| 2026-04-03 | 340 |
| 2026-04-04 | 710 |
| 2026-04-05 | 650 |
| 2026-04-06 | 720 |
| 2026-04-07 | 390 |

*7 rows*

Who are the loyal customers (two or more orders)?

```sql
SELECT c.name, COUNT(*) AS orders_placed
FROM orders o
JOIN customers c ON c.customer_id = o.customer_id
GROUP BY c.name
HAVING COUNT(*) >= 2
ORDER BY orders_placed DESC, c.name;
```

| name | orders_placed |
|---|---|
| Aisha Khan | 4 |
| Ravi Menon | 2 |
| Sara Lee | 2 |

*3 rows*

Who signed up but never ordered?

```sql
SELECT c.name, c.city, c.joined_on
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE o.order_id IS NULL;
```

| name | city | joined_on |
|---|---|---|
| Kabir Rao | Bengaluru | 2026-04-05 |

*1 row*

Where is the business coming from?

```sql
SELECT c.city,
       COUNT(DISTINCT c.customer_id) AS customers,
       COUNT(o.order_id) AS orders
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
GROUP BY c.city
ORDER BY orders DESC;
```

| city | customers | orders |
|---|---|---|
| Pune | 3 | 7 |
| Mumbai | 2 | 3 |
| Delhi | 1 | 1 |
| Bengaluru | 2 | 1 |

*4 rows*

Insights: Cappuccino leads (7 of the 31 units sold); revenue was Rs.4,260 in seven days with 2 April the best day; Aisha Khan placed a third of all orders; Kabir Rao joined but has not ordered (a welcome-voucher candidate); Pune has 3 customers and 7 orders while Bengaluru has 2 customers and 1 order, the biggest growth opportunity.

## 1.9 Myths and mistakes

| Myth | Reality |
|---|---|
| “SQL is a database.” | SQL is the language; MySQL, PostgreSQL and SQLite are database systems that understand it. |
| “A database is just a big Excel file.” | Databases add types, rules, relationships, many users and safe all-or-nothing changes. |
| “I must learn programming first.” | SQL reads like English; many analysts learn it first. |
| “Keywords must be UPPERCASE.” | Uppercase is a readability convention, not a rule. |
| “SELECT * is fine everywhere.” | Great for exploring; avoid in production queries. |
| “NULL means zero or empty.” | NULL means unknown or missing (Chapter 7). |

Beginner mistakes: double quotes around text (use single quotes), forgetting the semicolon between statements, and assuming text comparisons ignore case.

> **WARN: The safety habit** Before an UPDATE or DELETE, run a SELECT with the same WHERE clause and check the rows. A missing WHERE touches every row.

## 1.10 Interview corner

> **INTERVIEW: Q1. What is the difference between a database and a DBMS?** A database is the organised data; a DBMS (PostgreSQL, MySQL, SQL Server, SQLite) is the software that stores it, enforces rules, handles many users and runs queries.

> **INTERVIEW: Q2. SQL versus MySQL?** SQL is the language; MySQL is one DBMS that understands it, with its own dialect.

> **INTERVIEW: Q3. Primary key versus foreign key?** A primary key uniquely identifies each row of its own table (unique, not null). A foreign key references another table’s primary key to link rows; it can repeat and can be NULL unless declared otherwise.

> **INTERVIEW: Q4. Why use a database instead of Excel?** Many users at once, rules that keep data clean, and scale to millions of rows with one language to ask any question.

> **INTERVIEW: Q5. What is a schema?** The blueprint of a database: tables, columns, types, keys and relationships. (In PostgreSQL and SQL Server it can also mean a named folder of tables.)

## 1.11 Mini-lab

1. How many products does the café sell?
2. List the name and category of every Coffee product.
3. Show the name and join date of customers in Mumbai.
4. Which product is cheapest?
5. How many rows are in order_items, and why is that not the number of units sold?

### Answer key

```sql
SELECT COUNT(*) AS products FROM products;
```

| products |
|---|
| 8 |

*1 row*

```sql
SELECT name, category FROM products WHERE category = 'Coffee';
```

| name | category |
|---|---|
| Espresso | Coffee |
| Cappuccino | Coffee |
| Cold Brew | Coffee |

*3 rows*

```sql
SELECT name, joined_on FROM customers WHERE city = 'Mumbai';
```

| name | joined_on |
|---|---|
| Ravi Menon | 2026-01-20 |
| Meera Nair | 2026-03-01 |

*2 rows*

```sql
SELECT name, price FROM products ORDER BY price LIMIT 1;
```

| name | price |
|---|---|
| Masala Chai | 90 |

*1 row*

```sql
SELECT COUNT(*) AS order_lines, SUM(quantity) AS units_sold FROM order_items;
```

| order_lines | units_sold |
|---|---|
| 24 | 31 |

*1 row*

> **TIP: Exercise 5** Each row is an order line with a quantity, so units sold is the sum of quantity, not the row count.

## 1.12 Recap

- Databases organise data that spreadsheets cannot manage at scale.
- Tables hold one kind of thing; rows are items; columns are typed facts; keys connect tables so every fact is stored once.
- A DBMS runs your requests; SQL describes what you want; the five families are DDL, DML, DQL, DCL and TCL.
- Most of your work will be DQL: SELECT.

**Up next, Chapter 2:** SELECT.


---

# Chapter 2: SELECT Statement

meta: Beginner | 12 min | Part 1 | Choosing exactly the columns you need

## 2.1 What SELECT does

> **STORY: Back at the café** Kavya does not want to look at every column of every table. For the menu board she needs two things: the **name** and the **price** of each product. `SELECT` is how you ask for exactly that.

`SELECT` chooses **which columns** appear in the result. `FROM` says which table to read. Together they are the smallest useful query.

```sql
SELECT name, price
FROM products;
```

| name | price |
|---|---|
| Espresso | 120 |
| Cappuccino | 160 |
| Cold Brew | 190 |
| Masala Chai | 90 |
| Green Tea | 100 |
| Blueberry Muffin | 110 |
| Butter Croissant | 130 |
| Veg Sandwich | 180 |

*8 rows*

Three things to notice. The columns come out in the order you list them. The table itself is not changed: a query only *reads*. And the result is a new, temporary table that exists only for the moment you look at it. Rows appear in the order SQLite returned them; Chapter 4 shows how to guarantee an order with `ORDER BY`.

### Choosing every column with a star

```sql
SELECT *
FROM customers
LIMIT 3;
```

| customer_id | name | city | joined_on |
|---|---|---|---|
| 1 | Aisha Khan | Pune | 2026-01-12 |
| 2 | Ravi Menon | Mumbai | 2026-01-20 |
| 3 | Sara Lee | Pune | 2026-02-03 |

*3 rows*

`*` means “all columns”. It is ideal for a first look at an unfamiliar table. (We added `LIMIT 3` to keep the result short; Chapter 5 covers it.) Avoid `*` in code that other people or programs depend on: it fetches columns you do not need, and the result silently changes when someone adds a column.

### Reordering columns

You are free to list columns in any order, and to leave some out:

```sql
SELECT city, name
FROM customers;
```

| city | name |
|---|---|
| Pune | Aisha Khan |
| Mumbai | Ravi Menon |
| Pune | Sara Lee |
| Bengaluru | Dev Patel |
| Mumbai | Meera Nair |
| Delhi | Omar Sheikh |
| Pune | Tara Das |
| Bengaluru | Kabir Rao |

*8 rows*

## 2.2 Aliases: renaming columns with AS

A column name that is clear to the database is not always clear to a reader. `AS` gives a column a friendlier name in the result.

```sql
SELECT name  AS item,
       price AS price_in_rs
FROM products;
```

| item | price_in_rs |
|---|---|
| Espresso | 120 |
| Cappuccino | 160 |
| Cold Brew | 190 |
| Masala Chai | 90 |
| Green Tea | 100 |
| Blueberry Muffin | 110 |
| Butter Croissant | 130 |
| Veg Sandwich | 180 |

*8 rows*

Aliases change only the **label in the result**. The table is untouched. If an alias contains spaces or special characters, wrap it in double quotes: `AS "Price in Rs"`.

> **TIP: Alias habit** Give every calculated column an alias. Without one, the database invents a name like `price * 90 / 100`, which is hard to read and awkward for the program that receives the result.

## 2.3 Calculated columns

A `SELECT` list can hold **expressions**, not just column names. The database computes them row by row.

```sql
SELECT name,
       price,
       price * 90 / 100 AS festival_price
FROM products;
```

| name | price | festival_price |
|---|---|---|
| Espresso | 120 | 108 |
| Cappuccino | 160 | 144 |
| Cold Brew | 190 | 171 |
| Masala Chai | 90 | 81 |
| Green Tea | 100 | 90 |
| Blueberry Muffin | 110 | 99 |
| Butter Croissant | 130 | 117 |
| Veg Sandwich | 180 | 162 |

*8 rows*

This is a 10% festival discount. We wrote `price * 90 / 100` instead of `price * 0.9` on purpose. Both work here, but with whole numbers the order matters: multiply first, divide last. Integer division throws away the remainder, so `price / 100 * 90` would turn 120 into `1 * 90 = 90` instead of 108.

```sql
SELECT 7 / 2   AS whole_division,
       7 / 2.0 AS decimal_division;
```

| whole_division | decimal_division |
|---|---|
| 3 | 3.5 |

*1 row*

> **WARN: Integer division** In SQLite, PostgreSQL and SQL Server, dividing two whole numbers gives a whole number (`7 / 2` is `3`). MySQL returns `3.5`. When you need decimals, make one side a decimal (`7 / 2.0`) or use CAST.

### Joining text together

The `||` operator glues text values into one:

```sql
SELECT name || ' (' || category || ')' AS menu_label
FROM products;
```

| menu_label |
|---|
| Espresso (Coffee) |
| Cappuccino (Coffee) |
| Cold Brew (Coffee) |
| Masala Chai (Tea) |
| Green Tea (Tea) |
| Blueberry Muffin (Bakery) |
| Butter Croissant (Bakery) |
| Veg Sandwich (Food) |

*8 rows*

> **DIALECT: Concatenation** SQLite and PostgreSQL use `||`. MySQL and SQL Server use `CONCAT(a, b, c)` (SQL Server also accepts `+`). Check the dialect before you copy a query.

## 2.4 SELECT without a table

`FROM` is optional when you only need a value. This is handy for testing an expression or a function:

```sql
SELECT 2 + 3 AS five,
       'hello' AS greeting;
```

| five | greeting |
|---|---|
| 5 | hello |

*1 row*

> **DIALECT: Oracle** Oracle requires a table, so people write `SELECT 2 + 3 FROM dual`. Most other systems do not.

## 2.5 How the database reads your query

You write `SELECT` first, but the database does not start there. Logically it works in this order, and it will explain many “why does this fail?” moments later:

1. `FROM`: find the table.
2. `WHERE`: keep only the matching rows (Chapter 3).
3. `SELECT`: now pick the columns and compute expressions.
4. `ORDER BY`: sort the final result (Chapter 4).
5. `LIMIT`: cut the result to size (Chapter 5).

> **NOTE: Why this matters** Because `SELECT` runs after `WHERE`, standard SQL does not let a `WHERE` clause use an alias created in the `SELECT` list. SQLite is forgiving here and allows it; PostgreSQL and SQL Server will report an error. Write queries that work everywhere.

## 2.6 Common mistakes

### A missing comma becomes an alias

Leave the comma out and the query still runs, but it does not mean what you think:

```sql
SELECT name price
FROM products
LIMIT 3;
```

| price |
|---|
| Espresso |
| Cappuccino |
| Cold Brew |

*3 rows*

SQL read `name price` as “the column `name`, renamed `price`”. The result has one column called `price` that actually contains names. When a result looks odd, check your commas first.

### Asking for a column that does not exist

```sql
SELECT name, cost
FROM products;
```

*Error: no such column: cost*

Read the message: it names the column the database could not find. Typos and wrong table names are the most common errors in everyday SQL.

### Using SELECT * everywhere

It is fine for exploring. In production queries, name the columns: it is faster, safer and documents what the query really needs.

## 2.7 Interview corner

> **INTERVIEW: Q1. What is the difference between SELECT * and naming columns?** `SELECT *` returns every column, including ones you do not need, and changes when the table changes. Naming columns returns only what you need, is more efficient and makes the query’s intent obvious. Use `*` for exploration, named columns for real work.

> **INTERVIEW: Q2. What does AS do, and does it change the table?** AS gives a column (or table) a temporary name in the query result. It never changes the stored table.

> **INTERVIEW: Q3. Can a query run without FROM?** Yes. `SELECT 1 + 1` is valid in most databases, useful for testing expressions. Oracle needs the dummy table `dual`.

> **INTERVIEW: Q4. In what order does a database logically process the parts of a query?** FROM, WHERE, GROUP BY, HAVING, SELECT, ORDER BY, LIMIT. That is why a WHERE clause cannot use a SELECT alias in standard SQL.

## 2.8 Mini-lab

Use the Brew & Bite database.

1. List the name and joined date of every customer, with the column called `member_since`.
2. Show every product name with its price after a 20% discount, called `offer_price`.
3. Build a label like `Pune: Aisha Khan` for every customer.
4. Show today’s math: the result of `15 * 4 + 2` as `answer`.
5. Show each product name and its price **per 100 grams**, assuming every item weighs 250 g. (Think about integer division!)

### Answer key

```sql
SELECT name, joined_on AS member_since
FROM customers;
```

| name | member_since |
|---|---|
| Aisha Khan | 2026-01-12 |
| Ravi Menon | 2026-01-20 |
| Sara Lee | 2026-02-03 |
| Dev Patel | 2026-02-14 |
| Meera Nair | 2026-03-01 |
| Omar Sheikh | 2026-03-09 |
| Tara Das | 2026-03-22 |
| Kabir Rao | 2026-04-05 |

*8 rows*

```sql
SELECT name, price * 80 / 100 AS offer_price
FROM products;
```

| name | offer_price |
|---|---|
| Espresso | 96 |
| Cappuccino | 128 |
| Cold Brew | 152 |
| Masala Chai | 72 |
| Green Tea | 80 |
| Blueberry Muffin | 88 |
| Butter Croissant | 104 |
| Veg Sandwich | 144 |

*8 rows*

```sql
SELECT city || ': ' || name AS label
FROM customers;
```

| label |
|---|
| Pune: Aisha Khan |
| Mumbai: Ravi Menon |
| Pune: Sara Lee |
| Bengaluru: Dev Patel |
| Mumbai: Meera Nair |
| Delhi: Omar Sheikh |
| Pune: Tara Das |
| Bengaluru: Kabir Rao |

*8 rows*

```sql
SELECT 15 * 4 + 2 AS answer;
```

| answer |
|---|
| 62 |

*1 row*

```sql
SELECT name, price * 100 / 250 AS price_per_100g
FROM products;
```

| name | price_per_100g |
|---|---|
| Espresso | 48 |
| Cappuccino | 64 |
| Cold Brew | 76 |
| Masala Chai | 36 |
| Green Tea | 40 |
| Blueberry Muffin | 44 |
| Butter Croissant | 52 |
| Veg Sandwich | 72 |

*8 rows*

> **TIP: Exercise 5** Multiplying by 100 first keeps the precision. `price / 250 * 100` would divide first and lose the remainder.

## 2.9 Recap

- `SELECT` picks columns; `FROM` picks the table. Together they form the smallest query.
- `*` means all columns: great for exploring, avoid it in production code.
- `AS` renames a column in the result only. Alias every calculated column.
- Expressions (`price * 90 / 100`, `a || b`) are computed row by row.
- Whole-number division drops the remainder: multiply first, or use a decimal.
- Logical order: FROM, WHERE, SELECT, ORDER BY, LIMIT.

**Up next, Chapter 3:** WHERE, to choose which *rows* you see.


---

# Chapter 3: WHERE Clause

meta: Beginner | 10 min | Part 1 | Choosing which rows you see

## 3.1 Filtering rows

> **STORY: Back at the café** Kavya asks: “Show me only the drinks above Rs.150, and only the customers from Pune.” Where `SELECT` chooses columns, `WHERE` chooses **rows**: it keeps only the rows for which a condition is true.

```sql
SELECT name, price
FROM products
WHERE price >= 150;
```

| name | price |
|---|---|
| Cappuccino | 160 |
| Cold Brew | 190 |
| Veg Sandwich | 180 |

*3 rows*

The database checks every row against the condition and keeps those that pass. The condition goes after `FROM` and before anything that sorts or limits.

## 3.2 Comparison operators

| Operator | Meaning | Example |
|---|---|---|
| `=` | equal to | `city = 'Pune'` |
| `<>` or `!=` | not equal to | `category <> 'Tea'` |
| `<`, `<=` | less than, at most | `price < 100` |
| `>`, `>=` | greater than, at least | `price >= 150` |

Text values go in single quotes; numbers do not. A single `=` is used for comparison in SQL (not `==`).

```sql
SELECT name, city
FROM customers
WHERE city = 'Pune';
```

| name | city |
|---|---|
| Aisha Khan | Pune |
| Sara Lee | Pune |
| Tara Das | Pune |

*3 rows*

> **WARN: Case sensitivity** In SQLite and PostgreSQL, text comparison is case-sensitive, so `'pune'` does not match `'Pune'`. MySQL and SQL Server usually compare case-insensitively by default.

```sql
SELECT name, city
FROM customers
WHERE city = 'pune';
```

| name | city |
|---|---|

*0 rows*

Zero rows: no error, just no match. When a filter unexpectedly returns nothing, check spelling and case.

## 3.3 Combining conditions: AND, OR, NOT

- `AND`: both conditions must be true.
- `OR`: at least one must be true.
- `NOT`: reverses a condition.

```sql
SELECT name, category, price
FROM products
WHERE category = 'Coffee' AND price < 170;
```

| name | category | price |
|---|---|---|
| Espresso | Coffee | 120 |
| Cappuccino | Coffee | 160 |

*2 rows*

```sql
SELECT name, category
FROM products
WHERE category = 'Tea' OR category = 'Bakery';
```

| name | category |
|---|---|
| Masala Chai | Tea |
| Green Tea | Tea |
| Blueberry Muffin | Bakery |
| Butter Croissant | Bakery |

*4 rows*

```sql
SELECT name, category
FROM products
WHERE NOT category = 'Coffee';
```

| name | category |
|---|---|
| Masala Chai | Tea |
| Green Tea | Tea |
| Blueberry Muffin | Bakery |
| Butter Croissant | Bakery |
| Veg Sandwich | Food |

*5 rows*

### The precedence trap

`AND` is evaluated before `OR`, exactly like multiplication before addition. Without parentheses a query can mean something you did not intend. We want Pune or Mumbai customers who joined on or after 1 March 2026.

```sql
SELECT name, city, joined_on
FROM customers
WHERE city = 'Pune' OR city = 'Mumbai' AND joined_on >= '2026-03-01';
```

| name | city | joined_on |
|---|---|---|
| Aisha Khan | Pune | 2026-01-12 |
| Sara Lee | Pune | 2026-02-03 |
| Meera Nair | Mumbai | 2026-03-01 |
| Tara Das | Pune | 2026-03-22 |

*4 rows*

That returned early Pune customers too, because the database read it as: Pune (any date), **or** (Mumbai and joined late). Add parentheses to say what you mean:

```sql
SELECT name, city, joined_on
FROM customers
WHERE (city = 'Pune' OR city = 'Mumbai') AND joined_on >= '2026-03-01';
```

| name | city | joined_on |
|---|---|---|
| Meera Nair | Mumbai | 2026-03-01 |
| Tara Das | Pune | 2026-03-22 |

*2 rows*

> **TIP: Parentheses are free** Whenever you mix AND with OR, add parentheses, even when you are sure of the precedence. The next reader (often you, in a month) will thank you.

## 3.4 Shortcuts: IN and BETWEEN

`IN` replaces a chain of ORs:

```sql
SELECT name, category
FROM products
WHERE category IN ('Tea', 'Bakery');
```

| name | category |
|---|---|
| Masala Chai | Tea |
| Green Tea | Tea |
| Blueberry Muffin | Bakery |
| Butter Croissant | Bakery |

*4 rows*

`BETWEEN` checks a range, and both ends are **included**:

```sql
SELECT name, price
FROM products
WHERE price BETWEEN 100 AND 130;
```

| name | price |
|---|---|
| Espresso | 120 |
| Green Tea | 100 |
| Blueberry Muffin | 110 |
| Butter Croissant | 130 |

*4 rows*

Dates work the same way. In SQLite dates are text in `YYYY-MM-DD` form, which compares correctly:

```sql
SELECT order_id, customer_id, order_date
FROM orders
WHERE order_date BETWEEN '2026-04-02' AND '2026-04-04';
```

| order_id | customer_id | order_date |
|---|---|---|
| 103 | 1 | 2026-04-02 |
| 104 | 3 | 2026-04-02 |
| 105 | 4 | 2026-04-03 |
| 106 | 1 | 2026-04-04 |
| 107 | 5 | 2026-04-04 |

*5 rows*

## 3.5 Looking ahead: LIKE and NULL

Two special filters deserve their own chapters. `LIKE` matches text patterns (Chapter 13). `NULL` means “unknown”, and it does **not** work with `=` (Chapter 7). A preview of the trap:

```sql
SELECT customer_id, phone
FROM customer_contacts
WHERE phone = NULL;
```

| customer_id | phone |
|---|---|

*0 rows*

Nothing comes back, even though some phones are missing. The correct test is `IS NULL`:

```sql
SELECT customer_id, phone
FROM customer_contacts
WHERE phone IS NULL;
```

| customer_id | phone |
|---|---|
| 2 | NULL |
| 4 | NULL |
| 7 | NULL |

*3 rows*

## 3.6 Common mistakes

- **Using `=` with NULL.** Use `IS NULL` / `IS NOT NULL`.
- **Forgetting quotes around text** (`city = Pune` looks for a column named Pune).
- **Mixing AND and OR without parentheses.**
- **Filtering dates stored as text with the wrong format.** Always use `YYYY-MM-DD`.
- **Putting WHERE after ORDER BY.** The order is fixed: FROM, WHERE, then ORDER BY.

> **WARN: The safety habit** Before an UPDATE or DELETE, run a SELECT with the same WHERE clause and check the rows. A missing WHERE affects every row.

## 3.7 Interview corner

> **INTERVIEW: Q1. What is the difference between WHERE and HAVING?** WHERE filters individual rows before grouping. HAVING filters groups after GROUP BY (Chapter 10). You cannot use aggregate functions such as SUM in WHERE.

> **INTERVIEW: Q2. Which is evaluated first, AND or OR?** AND, like multiplication before addition. Use parentheses to make intent explicit.

> **INTERVIEW: Q3. Is BETWEEN inclusive?** Yes, both boundary values are included. `BETWEEN 100 AND 130` includes 100 and 130.

> **INTERVIEW: Q4. Why does WHERE col = NULL return nothing?** NULL means unknown. Comparing anything with unknown gives unknown, not true, so no row passes. Use IS NULL.

## 3.8 Mini-lab

1. List customers who joined before 1 March 2026.
2. List products in the Bakery category that cost more than Rs.120.
3. List orders placed by customers 1 or 3 (use IN).
4. List products that are not Coffee and not Tea.
5. List customers from Delhi or Bengaluru who joined after 1 March 2026.

### Answer key

```sql
SELECT name, joined_on
FROM customers
WHERE joined_on < '2026-03-01';
```

| name | joined_on |
|---|---|
| Aisha Khan | 2026-01-12 |
| Ravi Menon | 2026-01-20 |
| Sara Lee | 2026-02-03 |
| Dev Patel | 2026-02-14 |

*4 rows*

```sql
SELECT name, price
FROM products
WHERE category = 'Bakery' AND price > 120;
```

| name | price |
|---|---|
| Butter Croissant | 130 |

*1 row*

```sql
SELECT order_id, customer_id
FROM orders
WHERE customer_id IN (1, 3);
```

| order_id | customer_id |
|---|---|
| 101 | 1 |
| 103 | 1 |
| 104 | 3 |
| 106 | 1 |
| 108 | 3 |
| 111 | 1 |

*6 rows*

```sql
SELECT name, category
FROM products
WHERE category NOT IN ('Coffee', 'Tea');
```

| name | category |
|---|---|
| Blueberry Muffin | Bakery |
| Butter Croissant | Bakery |
| Veg Sandwich | Food |

*3 rows*

```sql
SELECT name, city, joined_on
FROM customers
WHERE city IN ('Delhi', 'Bengaluru') AND joined_on > '2026-03-01';
```

| name | city | joined_on |
|---|---|---|
| Omar Sheikh | Delhi | 2026-03-09 |
| Kabir Rao | Bengaluru | 2026-04-05 |

*2 rows*

## 3.9 Recap

- `WHERE` keeps only rows whose condition is true. It sits after FROM and before ORDER BY.
- Compare with `=`, `<>`, `<`, `<=`, `>`, `>=`. Text needs single quotes.
- `AND` binds tighter than `OR`: add parentheses when you mix them.
- `IN` replaces many ORs; `BETWEEN` is inclusive on both ends.
- NULL needs `IS NULL`, never `= NULL`.

**Up next, Chapter 4:** ORDER BY, to put your rows in order.


---

# Chapter 4: ORDER BY

meta: Beginner | 10 min | Part 1 | Putting your results in a meaningful order

## 4.1 Why order matters

> **STORY: Back at the café** Kavya wants the menu sorted from the cheapest item to the most expensive. A table has no built-in order, and a query without `ORDER BY` may return rows in any order at all. If order matters to you, you must ask for it.

```sql
SELECT name, price
FROM products
ORDER BY price;
```

| name | price |
|---|---|
| Masala Chai | 90 |
| Green Tea | 100 |
| Blueberry Muffin | 110 |
| Espresso | 120 |
| Butter Croissant | 130 |
| Cappuccino | 160 |
| Veg Sandwich | 180 |
| Cold Brew | 190 |

*8 rows*

`ORDER BY` goes at the end of the query (before `LIMIT`) and sorts the final result. The default direction is ascending: smallest first.

> **WARN: No ORDER BY, no promise** Without `ORDER BY`, rows can come back in any order, and the order may change between runs or after the data changes. Never rely on “it always looks sorted”.

## 4.2 Ascending and descending

`ASC` is the default; `DESC` reverses it.

```sql
SELECT name, price
FROM products
ORDER BY price DESC;
```

| name | price |
|---|---|
| Cold Brew | 190 |
| Veg Sandwich | 180 |
| Cappuccino | 160 |
| Butter Croissant | 130 |
| Espresso | 120 |
| Blueberry Muffin | 110 |
| Green Tea | 100 |
| Masala Chai | 90 |

*8 rows*

Text sorts alphabetically, and dates stored as `YYYY-MM-DD` sort chronologically:

```sql
SELECT name, joined_on
FROM customers
ORDER BY joined_on DESC;
```

| name | joined_on |
|---|---|
| Kabir Rao | 2026-04-05 |
| Tara Das | 2026-03-22 |
| Omar Sheikh | 2026-03-09 |
| Meera Nair | 2026-03-01 |
| Dev Patel | 2026-02-14 |
| Sara Lee | 2026-02-03 |
| Ravi Menon | 2026-01-20 |
| Aisha Khan | 2026-01-12 |

*8 rows*

## 4.3 Sorting by more than one column

Add more columns, separated by commas. The database sorts by the first, and uses the next only to break ties.

```sql
SELECT category, name, price
FROM products
ORDER BY category, price DESC;
```

| category | name | price |
|---|---|---|
| Bakery | Butter Croissant | 130 |
| Bakery | Blueberry Muffin | 110 |
| Coffee | Cold Brew | 190 |
| Coffee | Cappuccino | 160 |
| Coffee | Espresso | 120 |
| Food | Veg Sandwich | 180 |
| Tea | Green Tea | 100 |
| Tea | Masala Chai | 90 |

*8 rows*

Each column has its own direction. Here categories run A to Z, and within each category the priciest item comes first.

## 4.4 Sorting by expressions, aliases and positions

You can sort by a calculated value, or by the alias you gave it (this works in every major database, because `ORDER BY` runs after `SELECT`):

```sql
SELECT name, price * 90 / 100 AS festival_price
FROM products
ORDER BY festival_price DESC;
```

| name | festival_price |
|---|---|
| Cold Brew | 171 |
| Veg Sandwich | 162 |
| Cappuccino | 144 |
| Butter Croissant | 117 |
| Espresso | 108 |
| Blueberry Muffin | 99 |
| Green Tea | 90 |
| Masala Chai | 81 |

*8 rows*

You may also sort by column **position** (`ORDER BY 2` means the second column in the SELECT list). It is quick for exploration but fragile in saved queries, because adding a column changes what `2` means.

```sql
SELECT name, price
FROM products
ORDER BY 2 DESC;
```

| name | price |
|---|---|
| Cold Brew | 190 |
| Veg Sandwich | 180 |
| Cappuccino | 160 |
| Butter Croissant | 130 |
| Espresso | 120 |
| Blueberry Muffin | 110 |
| Green Tea | 100 |
| Masala Chai | 90 |

*8 rows*

## 4.5 Combining WHERE and ORDER BY

Filter first, then sort what is left. The clause order is fixed: `FROM`, `WHERE`, `ORDER BY`.

```sql
SELECT name, category, price
FROM products
WHERE category = 'Coffee'
ORDER BY price DESC;
```

| name | category | price |
|---|---|---|
| Cold Brew | Coffee | 190 |
| Cappuccino | Coffee | 160 |
| Espresso | Coffee | 120 |

*3 rows*

## 4.6 Where do NULLs go?

Missing values (NULL) have to land somewhere. The rule differs by database.

```sql
SELECT customer_id, phone
FROM customer_contacts
ORDER BY phone;
```

| customer_id | phone |
|---|---|
| 2 | NULL |
| 4 | NULL |
| 7 | NULL |
| 1 | 98200-11111 |
| 3 | 98200-33333 |
| 5 | 98200-55555 |
| 6 | 98200-66666 |
| 8 | 98200-88888 |

*8 rows*

In SQLite and MySQL, NULLs sort **first** in ascending order. In PostgreSQL and Oracle they sort **last**. A portable trick forces NULLs to the end everywhere: sort first on whether the value is NULL.

```sql
SELECT customer_id, phone
FROM customer_contacts
ORDER BY phone IS NULL, phone;
```

| customer_id | phone |
|---|---|
| 1 | 98200-11111 |
| 3 | 98200-33333 |
| 5 | 98200-55555 |
| 6 | 98200-66666 |
| 8 | 98200-88888 |
| 2 | NULL |
| 4 | NULL |
| 7 | NULL |

*8 rows*

> **DIALECT: NULLS FIRST / NULLS LAST** PostgreSQL, Oracle and recent SQLite versions accept `ORDER BY phone NULLS LAST`. MySQL and SQL Server do not, so the `IS NULL` trick above is the portable choice.

## 4.7 Common mistakes

- **Expecting order without ORDER BY.** Add it whenever order matters.
- **Sorting numbers stored as text.** Text sorts character by character, so `'100'` comes before `'20'`. Store numbers as numbers.
- **Putting ORDER BY before WHERE.** It must come after.
- **Using column positions in saved reports.** Prefer names.
- **Forgetting a tie-breaker.** When two rows have the same sort value, their relative order is undefined. Add a second column (such as an ID) for a stable result.

## 4.8 Interview corner

> **INTERVIEW: Q1. Does a table keep its rows in order?** No. A table is an unordered set of rows. Only ORDER BY guarantees the order of a result.

> **INTERVIEW: Q2. Can you use a column alias in ORDER BY? Can you use one in WHERE?** Yes for ORDER BY, because it runs after SELECT. Not in WHERE in standard SQL, because WHERE runs before SELECT (SQLite is lenient, PostgreSQL and SQL Server are not).

> **INTERVIEW: Q3. How do you sort by two columns in different directions?** List both with their own direction: `ORDER BY category ASC, price DESC`.

> **INTERVIEW: Q4. Where do NULLs appear when sorting?** It depends on the database: first in SQLite and MySQL for ascending order, last in PostgreSQL and Oracle. Use `NULLS FIRST/LAST` where supported, or sort on `col IS NULL` for portability.

## 4.9 Mini-lab

1. List all customers by name, A to Z.
2. List the 8 products from most to least expensive, breaking price ties by name.
3. List staff by outlet, then by salary from highest to lowest.
4. List orders from newest to oldest, and by `order_id` descending within a date.
5. List feedback rows with the best ratings first and unrated rows last.

### Answer key

```sql
SELECT name, city
FROM customers
ORDER BY name;
```

| name | city |
|---|---|
| Aisha Khan | Pune |
| Dev Patel | Bengaluru |
| Kabir Rao | Bengaluru |
| Meera Nair | Mumbai |
| Omar Sheikh | Delhi |
| Ravi Menon | Mumbai |
| Sara Lee | Pune |
| Tara Das | Pune |

*8 rows*

```sql
SELECT name, price
FROM products
ORDER BY price DESC, name;
```

| name | price |
|---|---|
| Cold Brew | 190 |
| Veg Sandwich | 180 |
| Cappuccino | 160 |
| Butter Croissant | 130 |
| Espresso | 120 |
| Blueberry Muffin | 110 |
| Green Tea | 100 |
| Masala Chai | 90 |

*8 rows*

```sql
SELECT name, outlet, salary
FROM staff
ORDER BY outlet, salary DESC;
```

| name | outlet | salary |
|---|---|---|
| Kavya Iyer | HQ | 120000 |
| Farah Ali | Mumbai | 62000 |
| Lata Pillai | Mumbai | 31000 |
| Zoya Khan | Mumbai | 29000 |
| Arjun Mehta | Mumbai | 24000 |
| Nikhil Joshi | Pune | 65000 |
| Sameer Bhat | Pune | 32000 |
| Isha Verma | Pune | 30000 |
| Rohan Gupta | Pune | 28000 |
| Neha Kulkarni | Pune | 24000 |

*10 rows*

```sql
SELECT order_id, order_date
FROM orders
ORDER BY order_date DESC, order_id DESC;
```

| order_id | order_date |
|---|---|
| 112 | 2026-04-07 |
| 111 | 2026-04-06 |
| 110 | 2026-04-06 |
| 109 | 2026-04-05 |
| 108 | 2026-04-05 |
| 107 | 2026-04-04 |
| 106 | 2026-04-04 |
| 105 | 2026-04-03 |
| 104 | 2026-04-02 |
| 103 | 2026-04-02 |
| 102 | 2026-04-01 |
| 101 | 2026-04-01 |

*12 rows*

```sql
SELECT feedback_id, rating
FROM feedback
ORDER BY rating IS NULL, rating DESC;
```

| feedback_id | rating |
|---|---|
| 1 | 5 |
| 5 | 5 |
| 9 | 5 |
| 2 | 4 |
| 7 | 4 |
| 4 | 3 |
| 8 | 2 |
| 3 | NULL |
| 6 | NULL |

*9 rows*

## 4.10 Recap

- `ORDER BY` is the only way to guarantee result order. It goes after WHERE and before LIMIT.
- `ASC` (default) and `DESC` set the direction, separately for each column.
- You can sort by expressions and by aliases, or by position (avoid positions in saved queries).
- NULL placement differs by database; `ORDER BY col IS NULL, col` is the portable fix.
- Add a tie-breaker column for a stable, repeatable order.

**Up next, Chapter 5:** LIMIT and OFFSET, to keep just the rows you need.


---

# Chapter 5: LIMIT & OFFSET

meta: Beginner | 10 min | Part 1 | Top-N lists and pagination

## 5.1 Keeping only the first rows

> **STORY: Back at the café** Kavya does not need all eight products on the “best value” board, just the three cheapest. `LIMIT` cuts the result to a maximum number of rows. Combined with `ORDER BY` it answers every “top N” question.

```sql
SELECT name, price
FROM products
ORDER BY price
LIMIT 3;
```

| name | price |
|---|---|
| Masala Chai | 90 |
| Green Tea | 100 |
| Blueberry Muffin | 110 |

*3 rows*

`LIMIT` is applied last, after sorting. That is why it is almost always paired with `ORDER BY`: “the first three rows” means nothing until the rows have an order.

> **WARN: LIMIT without ORDER BY** `LIMIT 3` on an unsorted result returns three arbitrary rows. It runs, but it is not a meaningful question.

## 5.2 Skipping rows with OFFSET

`OFFSET` skips a number of rows before counting begins. Together, they build **pages**. With four orders per page:

```sql
SELECT order_id, order_date
FROM orders
ORDER BY order_id
LIMIT 4 OFFSET 0;
```

| order_id | order_date |
|---|---|
| 101 | 2026-04-01 |
| 102 | 2026-04-01 |
| 103 | 2026-04-02 |
| 104 | 2026-04-02 |

*4 rows*

```sql
SELECT order_id, order_date
FROM orders
ORDER BY order_id
LIMIT 4 OFFSET 4;
```

| order_id | order_date |
|---|---|
| 105 | 2026-04-03 |
| 106 | 2026-04-04 |
| 107 | 2026-04-04 |
| 108 | 2026-04-05 |

*4 rows*

```sql
SELECT order_id, order_date
FROM orders
ORDER BY order_id
LIMIT 4 OFFSET 8;
```

| order_id | order_date |
|---|---|
| 109 | 2026-04-05 |
| 110 | 2026-04-06 |
| 111 | 2026-04-06 |
| 112 | 2026-04-07 |

*4 rows*

The pattern for page *p* with page size *n* is `LIMIT n OFFSET (p - 1) * n`.

> **DIALECT: Same idea, different words** MySQL and PostgreSQL use `LIMIT n OFFSET m`. SQL Server uses `ORDER BY ... OFFSET m ROWS FETCH NEXT n ROWS ONLY` (and `SELECT TOP n` for simple top-N). Oracle 12c+ and PostgreSQL also accept the standard `FETCH FIRST n ROWS ONLY`. In MySQL you can write `LIMIT m, n` (offset first): easy to mix up.

## 5.3 Top-N and the Nth highest value

The most-asked interview question about LIMIT: “find the second highest salary.” Sort descending, skip one row, take one:

```sql
SELECT name, salary
FROM staff
ORDER BY salary DESC
LIMIT 1 OFFSET 1;
```

| name | salary |
|---|---|
| Nikhil Joshi | 65000 |

*1 row*

It works here because no two top salaries are equal. Now meet **ties**: two cashiers earn the same Rs.24,000. Ask for the single lowest-paid person:

```sql
SELECT name, salary
FROM staff
ORDER BY salary
LIMIT 1;
```

| name | salary |
|---|---|
| Arjun Mehta | 24000 |

*1 row*

Only one of the two cashiers appears, and which one is not guaranteed. Add a tie-breaker so the result is repeatable:

```sql
SELECT name, salary
FROM staff
ORDER BY salary, staff_id
LIMIT 1;
```

| name | salary |
|---|---|
| Arjun Mehta | 24000 |

*1 row*

To find the Nth highest **distinct** salary, de-duplicate first (Chapter 6 covers DISTINCT). The 3rd highest distinct salary:

```sql
SELECT DISTINCT salary
FROM staff
ORDER BY salary DESC
LIMIT 1 OFFSET 2;
```

| salary |
|---|
| 62000 |

*1 row*

> **NOTE: Ties need a plan** If you want everyone who ties for a rank, LIMIT is the wrong tool. Window functions with RANK and DENSE_RANK (Chapter 18) handle ties properly.

## 5.4 Pagination in real apps

Offset pagination is simple, but it has costs. To show page 500, the database must still read and discard the 499 pages before it. For big tables, many systems use **keyset pagination** instead: remember the last ID you showed and ask for rows after it.

```sql
SELECT order_id, order_date
FROM orders
WHERE order_id > 104
ORDER BY order_id
LIMIT 4;
```

| order_id | order_date |
|---|---|
| 105 | 2026-04-03 |
| 106 | 2026-04-04 |
| 107 | 2026-04-04 |
| 108 | 2026-04-05 |

*4 rows*

This reads only the rows it needs, so page 500 is as fast as page 1. It also stays stable if new rows are inserted while someone is paging.

## 5.5 Common mistakes

- **LIMIT without ORDER BY.** The “top” rows are arbitrary.
- **Ignoring ties** when asking for “the highest” or “the Nth”.
- **OFFSET without ORDER BY.** Pages can repeat or skip rows.
- **Huge offsets on big tables.** Switch to keyset pagination.
- **Using the wrong syntax for the database.** SQL Server has no LIMIT.

## 5.6 Interview corner

> **INTERVIEW: Q1. How do you get the Nth highest salary?** Sort descending with ORDER BY, then use LIMIT 1 OFFSET N-1. If duplicates exist, select DISTINCT salaries first, or use DENSE_RANK in a window function.

> **INTERVIEW: Q2. What happens if you use LIMIT without ORDER BY?** You get an arbitrary set of rows, because the database makes no promise about order without ORDER BY.

> **INTERVIEW: Q3. How would you paginate a very large table efficiently?** Prefer keyset pagination (WHERE id > last_seen_id ORDER BY id LIMIT n) over a large OFFSET, which forces the database to read and throw away all skipped rows.

> **INTERVIEW: Q4. How do you limit rows in SQL Server?** `SELECT TOP n`, or `OFFSET ... FETCH NEXT ... ROWS ONLY` after ORDER BY.

## 5.7 Mini-lab

1. Show the 2 most expensive products.
2. Show the 3 most recently joined customers.
3. Show page 2 of the staff list (3 per page, ordered by `staff_id`).
4. Show the single highest-paid member of staff.
5. Show the 2nd most expensive product.

### Answer key

```sql
SELECT name, price
FROM products
ORDER BY price DESC
LIMIT 2;
```

| name | price |
|---|---|
| Cold Brew | 190 |
| Veg Sandwich | 180 |

*2 rows*

```sql
SELECT name, joined_on
FROM customers
ORDER BY joined_on DESC
LIMIT 3;
```

| name | joined_on |
|---|---|
| Kabir Rao | 2026-04-05 |
| Tara Das | 2026-03-22 |
| Omar Sheikh | 2026-03-09 |

*3 rows*

```sql
SELECT staff_id, name
FROM staff
ORDER BY staff_id
LIMIT 3 OFFSET 3;
```

| staff_id | name |
|---|---|
| 4 | Rohan Gupta |
| 5 | Isha Verma |
| 6 | Zoya Khan |

*3 rows*

```sql
SELECT name, salary
FROM staff
ORDER BY salary DESC
LIMIT 1;
```

| name | salary |
|---|---|
| Kavya Iyer | 120000 |

*1 row*

```sql
SELECT name, price
FROM products
ORDER BY price DESC
LIMIT 1 OFFSET 1;
```

| name | price |
|---|---|
| Veg Sandwich | 180 |

*1 row*

## 5.8 Recap

- `LIMIT n` keeps the first n rows *after* sorting: always pair it with `ORDER BY`.
- `OFFSET m` skips m rows: page *p* is `LIMIT n OFFSET (p - 1) * n`.
- The Nth highest value is `ORDER BY ... DESC LIMIT 1 OFFSET N-1` (use DISTINCT if values can tie).
- Add a tie-breaker column for repeatable results.
- Large offsets are slow; keyset pagination scales better.
- Syntax varies: TOP and FETCH in SQL Server, FETCH FIRST in Oracle.

**Up next, Chapter 6:** DISTINCT, to remove duplicates.


---

# Chapter 6: DISTINCT

meta: Beginner | 11 min | Part 1 | Removing duplicates and counting unique values

## 6.1 The duplicate problem

> **STORY: Back at the café** Kavya asks, “Which cities do our customers live in?” A plain `SELECT city FROM customers` lists Pune three times. She wants each city once. `DISTINCT` removes duplicate rows from the result.

```sql
SELECT city
FROM customers
ORDER BY city;
```

| city |
|---|
| Bengaluru |
| Bengaluru |
| Delhi |
| Mumbai |
| Mumbai |
| Pune |
| Pune |
| Pune |

*8 rows*

```sql
SELECT DISTINCT city
FROM customers
ORDER BY city;
```

| city |
|---|
| Bengaluru |
| Delhi |
| Mumbai |
| Pune |

*4 rows*

The stored table is not changed; only the result is de-duplicated.

## 6.2 DISTINCT applies to the whole row

`DISTINCT` looks at **all selected columns together**. It does not pick one column. With two columns, a row is a duplicate only if *both* values match another row.

```sql
SELECT DISTINCT category
FROM products;
```

| category |
|---|
| Coffee |
| Tea |
| Bakery |
| Food |

*4 rows*

```sql
SELECT outlet, role
FROM staff
ORDER BY outlet, role;
```

| outlet | role |
|---|---|
| HQ | Owner |
| Mumbai | Baker |
| Mumbai | Barista |
| Mumbai | Cashier |
| Mumbai | Manager |
| Pune | Baker |
| Pune | Barista |
| Pune | Barista |
| Pune | Cashier |
| Pune | Manager |

*10 rows*

```sql
SELECT DISTINCT outlet, role
FROM staff
ORDER BY outlet, role;
```

| outlet | role |
|---|---|
| HQ | Owner |
| Mumbai | Baker |
| Mumbai | Barista |
| Mumbai | Cashier |
| Mumbai | Manager |
| Pune | Baker |
| Pune | Barista |
| Pune | Cashier |
| Pune | Manager |

*9 rows*

Ten staff, but only nine different outlet and role combinations: the two Pune baristas collapsed into one row.

> **WARN: A common misunderstanding** `SELECT DISTINCT city, name FROM customers` does not give “one row per city”. Every name is different, so every row is already unique. DISTINCT cannot choose a “representative” row for you. For that you need GROUP BY or a window function.

## 6.3 Counting unique values

`COUNT(DISTINCT column)` answers “how many different...?” questions:

```sql
SELECT COUNT(*)                    AS total_orders,
       COUNT(DISTINCT customer_id) AS customers_who_ordered,
       COUNT(DISTINCT order_date)  AS days_with_orders
FROM orders;
```

| total_orders | customers_who_ordered | days_with_orders |
|---|---|---|
| 12 | 7 | 7 |

*1 row*

This single query says: twelve orders, placed by only a handful of customers, over a handful of days. “How many orders” and “how many customers ordered” are different questions; do not mix them up.

## 6.4 NULL and DISTINCT

For DISTINCT, all NULLs count as **one** value (they are treated as “the same unknown”). Phones in our contacts table include several NULLs:

```sql
SELECT DISTINCT phone
FROM customer_contacts
ORDER BY phone;
```

| phone |
|---|
| NULL |
| 98200-11111 |
| 98200-33333 |
| 98200-55555 |
| 98200-66666 |
| 98200-88888 |

*6 rows*

Only one NULL row appears. Remember this when counting:

```sql
SELECT COUNT(phone)          AS phones_present,
       COUNT(DISTINCT phone) AS distinct_phones,
       COUNT(*)              AS rows_in_table
FROM customer_contacts;
```

| phones_present | distinct_phones | rows_in_table |
|---|---|---|
| 5 | 5 | 8 |

*1 row*

`COUNT(column)` ignores NULLs, and so does `COUNT(DISTINCT column)`. `COUNT(*)` counts every row.

## 6.5 DISTINCT versus GROUP BY

Both can remove duplicates. `SELECT DISTINCT category FROM products` and `SELECT category FROM products GROUP BY category` give the same list. Use DISTINCT when you only need the unique values. Use GROUP BY (Chapter 9) when you also want to compute something per group, such as a count or a total.

```sql
SELECT category, COUNT(*) AS items
FROM products
GROUP BY category
ORDER BY category;
```

| category | items |
|---|---|
| Bakery | 2 |
| Coffee | 3 |
| Food | 1 |
| Tea | 2 |

*4 rows*

> **DIALECT: DISTINCT ON** PostgreSQL has `SELECT DISTINCT ON (city) ...`, which keeps the first row per city according to ORDER BY. It is handy and non-standard: SQLite, MySQL and SQL Server do not support it. A window function with `ROW_NUMBER()` (Chapter 18) is the portable alternative.

## 6.6 Performance note

DISTINCT forces the database to compare rows to find duplicates, which means sorting or hashing. On large tables that costs time. If you add DISTINCT only to “hide” duplicates created by a bad join, fix the join instead. Duplicates are often a symptom, not the disease.

> **TIP: Fan-out check** If a query joins two tables and the row count suddenly multiplies, you probably joined on a non-unique key. Count rows before and after the join, and treat DISTINCT as a diagnosis, not a cure.

## 6.7 Common mistakes

- **Thinking DISTINCT works on one column** when several are selected.
- **Using `COUNT(city)` when you meant `COUNT(DISTINCT city)`.**
- **Adding DISTINCT to silence duplicates** caused by a wrong join.
- **Forgetting that NULLs collapse into one value.**
- **Putting parentheses after DISTINCT** (`SELECT DISTINCT(city), name` is still DISTINCT on both columns).

## 6.8 Interview corner

> **INTERVIEW: Q1. What does DISTINCT do when you select several columns?** It removes rows where the combination of all selected columns is identical. It does not de-duplicate on just the first column.

> **INTERVIEW: Q2. What is the difference between COUNT(*), COUNT(col) and COUNT(DISTINCT col)?** COUNT(*) counts all rows. COUNT(col) counts rows where col is not NULL. COUNT(DISTINCT col) counts the different non-NULL values.

> **INTERVIEW: Q3. DISTINCT or GROUP BY: which is faster?** Often the same execution plan. Choose by intent: DISTINCT to list unique values, GROUP BY when you aggregate per group.

> **INTERVIEW: Q4. How are NULLs treated by DISTINCT?** All NULLs are considered duplicates of each other, so one NULL row appears.

## 6.9 Mini-lab

1. List the distinct roles in the staff table.
2. List the distinct quantities that appear on order lines.
3. How many different customers have placed an order?
4. How many different products have ever been ordered?
5. How many distinct ratings appear in the feedback table?

### Answer key

```sql
SELECT DISTINCT role
FROM staff;
```

| role |
|---|
| Owner |
| Manager |
| Barista |
| Cashier |
| Baker |

*5 rows*

```sql
SELECT DISTINCT quantity
FROM order_items
ORDER BY quantity;
```

| quantity |
|---|
| 1 |
| 2 |

*2 rows*

```sql
SELECT COUNT(DISTINCT customer_id) AS customers_who_ordered
FROM orders;
```

| customers_who_ordered |
|---|
| 7 |

*1 row*

```sql
SELECT COUNT(DISTINCT product_id) AS products_ordered
FROM order_items;
```

| products_ordered |
|---|
| 8 |

*1 row*

```sql
SELECT COUNT(DISTINCT rating) AS distinct_ratings
FROM feedback;
```

| distinct_ratings |
|---|
| 4 |

*1 row*

> **TIP: Exercise 5** NULL ratings are not counted by COUNT(DISTINCT rating), so the answer counts only real scores.

## 6.10 Recap

- `DISTINCT` removes duplicate rows from a result; the table is untouched.
- It compares the **whole selected row**, not a single column.
- `COUNT(DISTINCT col)` counts unique, non-NULL values.
- NULLs collapse into one value under DISTINCT.
- Use DISTINCT for unique lists and GROUP BY when you also aggregate.
- Do not use DISTINCT to hide a bad join.

**Up next, Chapter 7:** NULL handling, the most misunderstood idea in SQL.


---

# Chapter 7: NULL Handling

meta: Beginner | 10 min | Part 1 | Missing data and how SQL treats it

## 7.1 What NULL really means

> **STORY: Back at the café** Some customers did not leave a phone number. Some reviews have a rating but no comment. These gaps are stored as **NULL**: a marker meaning “unknown or missing”. NULL is not zero. It is not an empty string. It is the absence of a value, and it follows its own rules.

```sql
SELECT feedback_id, rating, comment
FROM feedback;
```

| feedback_id | rating | comment |
|---|---|---|
| 1 | 5 | Loved the cappuccino |
| 2 | 4 | NULL |
| 3 | NULL | Sandwich was cold |
| 4 | 3 | Slow service |
| 5 | 5 | Great ambience |
| 6 | NULL | NULL |
| 7 | 4 | Muffin was fresh |
| 8 | 2 | Chai too sweet |
| 9 | 5 | NULL |

*9 rows*

A rating of `0` would be a score. A comment of `''` would be a blank comment. NULL says “we do not know”.

## 7.2 Testing for NULL

Because NULL means unknown, comparing it to anything (even another NULL) is **unknown**, not true. So `= NULL` never matches. Use `IS NULL` and `IS NOT NULL`.

```sql
SELECT feedback_id, rating
FROM feedback
WHERE rating = NULL;
```

| feedback_id | rating |
|---|---|

*0 rows*

```sql
SELECT feedback_id, rating
FROM feedback
WHERE rating IS NULL;
```

| feedback_id | rating |
|---|---|
| 3 | NULL |
| 6 | NULL |

*2 rows*

```sql
SELECT feedback_id, rating, comment
FROM feedback
WHERE rating IS NOT NULL AND comment IS NOT NULL;
```

| feedback_id | rating | comment |
|---|---|---|
| 1 | 5 | Loved the cappuccino |
| 4 | 3 | Slow service |
| 5 | 5 | Great ambience |
| 7 | 4 | Muffin was fresh |
| 8 | 2 | Chai too sweet |

*5 rows*

## 7.3 Three-valued logic

SQL conditions are **true**, **false** or **unknown**. WHERE keeps only rows that evaluate to true, so unknown rows disappear silently.

| Expression | Result |
|---|---|
| `5 = 5` | true |
| `5 = NULL` | unknown |
| `NULL = NULL` | unknown |
| `TRUE AND unknown` | unknown |
| `TRUE OR unknown` | true |
| `NOT unknown` | unknown |

A consequence: a filter and its opposite do not always cover every row.

```sql
SELECT COUNT(*) AS rated_4_or_more
FROM feedback
WHERE rating >= 4;
```

| rated_4_or_more |
|---|
| 5 |

*1 row*

```sql
SELECT COUNT(*) AS rated_below_4
FROM feedback
WHERE rating < 4;
```

| rated_below_4 |
|---|
| 2 |

*1 row*

Add those two numbers and compare with the total of nine feedback rows: the unrated rows belong to neither group, because for them both conditions are unknown.

## 7.4 NULL in calculations

Any arithmetic or text operation involving NULL gives NULL:

```sql
SELECT 10 + NULL    AS sum_with_null,
       'Hi ' || NULL AS text_with_null;
```

| sum_with_null | text_with_null |
|---|---|
| NULL | NULL |

*1 row*

This bites when you combine columns. If one part is missing, the whole label disappears:

```sql
SELECT customer_id,
       'Call: ' || phone AS call_label
FROM customer_contacts;
```

| customer_id | call_label |
|---|---|
| 1 | Call: 98200-11111 |
| 2 | NULL |
| 3 | Call: 98200-33333 |
| 4 | NULL |
| 5 | Call: 98200-55555 |
| 6 | Call: 98200-66666 |
| 7 | NULL |
| 8 | Call: 98200-88888 |

*8 rows*

## 7.5 Replacing NULLs: COALESCE, IFNULL and NULLIF

`COALESCE(a, b, c, ...)` returns the first value that is not NULL. It is standard SQL and works everywhere.

```sql
SELECT customer_id,
       COALESCE(phone, 'no phone on file') AS phone_display
FROM customer_contacts;
```

| customer_id | phone_display |
|---|---|
| 1 | 98200-11111 |
| 2 | no phone on file |
| 3 | 98200-33333 |
| 4 | no phone on file |
| 5 | 98200-55555 |
| 6 | 98200-66666 |
| 7 | no phone on file |
| 8 | 98200-88888 |

*8 rows*

```sql
SELECT feedback_id,
       COALESCE(rating, 0) AS rating_or_zero
FROM feedback;
```

| feedback_id | rating_or_zero |
|---|---|
| 1 | 5 |
| 2 | 4 |
| 3 | 0 |
| 4 | 3 |
| 5 | 5 |
| 6 | 0 |
| 7 | 4 |
| 8 | 2 |
| 9 | 5 |

*9 rows*

> **WARN: Replacing NULL changes meaning** Turning a missing rating into `0` makes it look like a terrible score and drags averages down. Replace NULLs only when the replacement is honest (“no phone on file” is; `0` for an unknown rating is not).

`NULLIF(a, b)` does the reverse: it returns NULL when the two values are equal. It is the classic way to avoid division by zero:

```sql
SELECT 100 / NULLIF(0, 0) AS safe_division;
```

| safe_division |
|---|
| NULL |

*1 row*

> **DIALECT: IFNULL, ISNULL, NVL** `COALESCE` is portable. SQLite and MySQL also have `IFNULL(a, b)`, SQL Server has `ISNULL(a, b)`, and Oracle has `NVL(a, b)`. They all take two arguments; COALESCE takes any number.

## 7.6 Aggregates ignore NULL

Aggregate functions skip NULLs (except `COUNT(*)`):

```sql
SELECT COUNT(*)      AS all_rows,
       COUNT(rating) AS rows_with_rating,
       AVG(rating)   AS average_rating
FROM feedback;
```

| all_rows | rows_with_rating | average_rating |
|---|---|---|
| 9 | 7 | 4.0 |

*1 row*

The average is computed over the **rated** rows only. If you had replaced NULLs with `0` first, the average would be lower, and wrong.

## 7.7 The NOT IN trap

The most dangerous NULL bug in everyday SQL: `NOT IN` with a list that contains NULL returns **no rows at all**.

```sql
SELECT name
FROM customers
WHERE name NOT IN ('Aisha Khan', 'Ravi Menon');
```

| name |
|---|
| Sara Lee |
| Dev Patel |
| Meera Nair |
| Omar Sheikh |
| Tara Das |
| Kabir Rao |

*6 rows*

That works. Now watch what a single NULL in the list does:

```sql
SELECT name
FROM customers
WHERE name NOT IN ('Aisha Khan', NULL);
```

| name |
|---|

*0 rows*

For every other customer, `name <> NULL` is unknown, so the whole `NOT IN` is never true. The same happens when the list comes from a subquery that returns a NULL. Use `NOT EXISTS`, or filter NULLs out of the subquery, when NULLs are possible.

## 7.8 NULLs in joins and grouping

A `LEFT JOIN` fills missing matches with NULL. That is how you find rows with no partner, such as customers who never ordered (this is the pattern from Chapter 1).

```sql
SELECT c.name, o.order_id
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE o.order_id IS NULL;
```

| name | order_id |
|---|---|
| Kabir Rao | NULL |

*1 row*

In `GROUP BY`, all NULLs form **one** group. In `ORDER BY`, their position depends on the database (Chapter 4).

## 7.9 Common mistakes

- **`= NULL` or `<> NULL`.** Use IS NULL / IS NOT NULL.
- **NOT IN with a NULL in the list or subquery.**
- **Replacing NULL with 0 and distorting averages.**
- **Concatenating with a possibly-NULL column** and losing the whole value.
- **Assuming NULL equals an empty string or zero.**
- **Forgetting that `<>` also hides NULL rows.** `WHERE city <> 'Pune'` skips customers whose city is NULL.

## 7.10 Interview corner

> **INTERVIEW: Q1. What is NULL? How is it different from 0 or an empty string?** NULL means unknown or missing. Zero is a number and an empty string is a known blank text. NULL is not equal to anything, including itself.

> **INTERVIEW: Q2. Why does WHERE col = NULL return nothing?** The comparison evaluates to unknown, and WHERE keeps only true rows. Use IS NULL.

> **INTERVIEW: Q3. What is the difference between COUNT(*) and COUNT(column)?** COUNT(*) counts all rows; COUNT(column) counts only rows where that column is not NULL.

> **INTERVIEW: Q4. What does NOT IN do when the list contains NULL?** It returns no rows, because comparisons with NULL are unknown. Use NOT EXISTS or exclude NULLs.

> **INTERVIEW: Q5. What is COALESCE?** A function that returns its first non-NULL argument, used to supply default values.

## 7.11 Mini-lab

1. List customers (id only) who have an email but no phone.
2. Show each contact’s email, or `no email` when missing.
3. Show the average rating, and how many feedback rows have **no comment**.
4. List orders that have no feedback at all (hint: LEFT JOIN, then IS NULL).
5. Divide 100 by a `stock` value without risking an error, for stock values 0 and 4.

### Answer key

```sql
SELECT customer_id
FROM customer_contacts
WHERE email IS NOT NULL AND phone IS NULL;
```

| customer_id |
|---|
| 2 |
| 4 |
| 7 |

*3 rows*

```sql
SELECT customer_id, COALESCE(email, 'no email') AS email_display
FROM customer_contacts;
```

| customer_id | email_display |
|---|---|
| 1 | aisha.khan@gmail.com |
| 2 | Ravi.Menon@Outlook.com |
| 3 | sara.lee@gmail.com |
| 4 | dev.patel@company.in |
| 5 | meera.nair@gmail.com |
| 6 | no email |
| 7 | tara.das@yahoo.com |
| 8 | kabir.rao@gmail.com |

*8 rows*

```sql
SELECT AVG(rating) AS average_rating,
       SUM(CASE WHEN comment IS NULL THEN 1 ELSE 0 END) AS rows_without_comment
FROM feedback;
```

| average_rating | rows_without_comment |
|---|---|
| 4.0 | 3 |

*1 row*

```sql
SELECT o.order_id
FROM orders o
LEFT JOIN feedback f ON f.order_id = o.order_id
WHERE f.feedback_id IS NULL;
```

| order_id |
|---|
| 106 |
| 109 |
| 112 |

*3 rows*

```sql
SELECT stock, 100 / NULLIF(stock, 0) AS safe_ratio
FROM (SELECT 0 AS stock UNION ALL SELECT 4);
```

| stock | safe_ratio |
|---|---|
| 0 | NULL |
| 4 | 25 |

*2 rows*

## 7.12 Recap

- NULL means unknown, not zero and not blank.
- Test with `IS NULL` / `IS NOT NULL`; never `= NULL`.
- Conditions are true, false or **unknown**; WHERE keeps only true.
- Arithmetic and concatenation with NULL give NULL.
- `COALESCE` supplies defaults; `NULLIF` turns a value into NULL (great against divide-by-zero).
- Aggregates skip NULLs; `COUNT(*)` counts rows.
- `NOT IN` with NULL returns nothing: prefer `NOT EXISTS`.

**Up next, Part 2, Chapter 8:** Aggregate functions: summarising many rows into one answer.


---

# Part 2: Core Querying

meta: Intermediate | 8 chapters | Part 2 | Summarising, labelling and combining data

Part 2 turns rows into answers: aggregate functions, grouping, conditional logic, text and date handling, and the join that stitches tables back together.


---

# Chapter 8: Aggregate Functions

meta: Intermediate | 12 min | Part 2 | Turning many rows into one answer

## 8.1 From rows to answers

> **STORY: Back at the café** Kavya’s questions are no longer about single rows. How many orders did we get? What is the average price on the menu? How much did we earn in total? Questions like these need **aggregate functions**, which collapse many rows into a single value.

The five you will use every day:

| Function | Returns |
|---|---|
| `COUNT` | how many rows (or non-NULL values) |
| `SUM` | the total of a numeric column |
| `AVG` | the average of a numeric column |
| `MIN` | the smallest value |
| `MAX` | the largest value |

```sql
SELECT COUNT(*)   AS products,
       MIN(price) AS cheapest,
       MAX(price) AS priciest,
       SUM(price) AS menu_total,
       AVG(price) AS average_price
FROM products;
```

| products | cheapest | priciest | menu_total | average_price |
|---|---|---|---|---|
| 8 | 90 | 190 | 1080 | 135.0 |

*1 row*

Eight rows went in; one row came out. That is the essence of aggregation.

## 8.2 COUNT in its three forms

```sql
SELECT COUNT(*)             AS all_rows,
       COUNT(manager_id)    AS rows_with_a_manager,
       COUNT(DISTINCT role) AS different_roles
FROM staff;
```

| all_rows | rows_with_a_manager | different_roles |
|---|---|---|
| 10 | 9 | 5 |

*1 row*

- `COUNT(*)` counts every row.
- `COUNT(column)` counts rows where that column is **not NULL**. The owner has no manager, so she is not counted.
- `COUNT(DISTINCT column)` counts the different non-NULL values.

## 8.3 Aggregating a filtered set

`WHERE` runs before aggregation, so it decides which rows get summarised:

```sql
SELECT COUNT(*)              AS coffee_items,
       ROUND(AVG(price), 1)  AS average_coffee_price
FROM products
WHERE category = 'Coffee';
```

| coffee_items | average_coffee_price |
|---|---|
| 3 | 156.7 |

*1 row*

## 8.4 Aggregating a calculation

You can aggregate an **expression**, not just a column. Total revenue is quantity times price for every order line, added up. That needs prices from `products` and quantities from `order_items`, so we join them (Chapter 15 explains joins in full):

```sql
SELECT SUM(oi.quantity * p.price) AS total_revenue
FROM order_items oi
JOIN products p ON p.product_id = oi.product_id;
```

| total_revenue |
|---|
| 4260 |

*1 row*

## 8.5 Averages: two traps

**Trap 1: AVG skips NULLs.** The average of ratings ignores unrated rows. That is usually right, but know that it happened (Chapter 7).

**Trap 2: whole-number division.** Computing an average yourself with `SUM / COUNT` can silently truncate:

```sql
SELECT SUM(price) / COUNT(*)       AS whole_number_average,
       SUM(price) * 1.0 / COUNT(*) AS exact_average,
       AVG(price)                  AS avg_function
FROM products
WHERE category = 'Coffee';
```

| whole_number_average | exact_average | avg_function |
|---|---|---|
| 156 | 156.66666666666666 | 156.66666666666666 |

*1 row*

Prefer `AVG()`. If you must divide, multiply one side by `1.0` first.

## 8.6 MIN and MAX work on text and dates too

```sql
SELECT MIN(joined_on) AS first_signup,
       MAX(joined_on) AS latest_signup,
       MIN(name)      AS first_alphabetically
FROM customers;
```

| first_signup | latest_signup | first_alphabetically |
|---|---|---|
| 2026-01-12 | 2026-04-05 | Aisha Khan |

*1 row*

## 8.7 Combining values into a list

Sometimes you want the values themselves in one cell:

```sql
SELECT GROUP_CONCAT(name, ', ') AS pune_customers
FROM customers
WHERE city = 'Pune';
```

| pune_customers |
|---|
| Aisha Khan, Sara Lee, Tara Das |

*1 row*

> **DIALECT: String aggregation** SQLite and MySQL use `GROUP_CONCAT`, but the separator is written differently: SQLite takes it as a second argument, `GROUP_CONCAT(name, ', ')`, while MySQL uses the `SEPARATOR` keyword, `GROUP_CONCAT(name SEPARATOR ', ')`. PostgreSQL and SQL Server (2017+) use `STRING_AGG(name, ', ')`. Oracle uses `LISTAGG(name, ', ')`.

## 8.8 Common mistakes

### Aggregates are not allowed in WHERE

`WHERE` runs before aggregation, so it cannot see a total or an average:

```sql
SELECT name, price
FROM products
WHERE price > AVG(price);
```

*Error: misuse of aggregate function AVG()*

To compare each row with the average, compute the average in a **subquery** (Chapter 16):

```sql
SELECT name, price
FROM products
WHERE price > (SELECT AVG(price) FROM products)
ORDER BY price DESC;
```

| name | price |
|---|---|
| Cold Brew | 190 |
| Veg Sandwich | 180 |
| Cappuccino | 160 |

*3 rows*

### Mixing aggregated and plain columns

`SELECT name, MAX(price) FROM products` asks for one name next to one maximum, but there are eight names. PostgreSQL, SQL Server and MySQL (in strict mode) reject it. SQLite accepts it and picks a row for you, which looks fine until it silently picks the wrong one. Whenever you aggregate, every other column must be inside an aggregate or listed in `GROUP BY` (Chapter 9).

### Other slips

- Forgetting that `COUNT(col)` ignores NULLs.
- Averaging averages. The average of group averages is not the overall average unless groups are the same size.
- Dividing integers and losing decimals.

## 8.9 Interview corner

> **INTERVIEW: Q1. What is the difference between COUNT(*) and COUNT(column)?** COUNT(*) counts all rows; COUNT(column) counts only rows where the column is not NULL.

> **INTERVIEW: Q2. Can you use an aggregate function in a WHERE clause?** No. WHERE filters rows before aggregation. Use HAVING to filter groups, or compute the aggregate in a subquery.

> **INTERVIEW: Q3. Do aggregate functions ignore NULL?** Yes, SUM, AVG, MIN, MAX and COUNT(column) all skip NULLs. COUNT(*) does not.

> **INTERVIEW: Q4. What does AVG return for an empty set?** NULL. SUM of an empty set is also NULL (not 0), while COUNT returns 0. Wrap with COALESCE if you need a zero.

## 8.10 Mini-lab

1. How many customers does the café have, and when did the first one join?
2. What is the total payroll (sum of salaries), and the highest and lowest salary?
3. What is the average salary of the Pune outlet only?
4. What was total revenue from Bakery items?
5. How many feedback rows have a rating of 4 or more?

### Answer key

```sql
SELECT COUNT(*) AS customers, MIN(joined_on) AS first_joined
FROM customers;
```

| customers | first_joined |
|---|---|
| 8 | 2026-01-12 |

*1 row*

```sql
SELECT SUM(salary) AS payroll, MAX(salary) AS highest, MIN(salary) AS lowest
FROM staff;
```

| payroll | highest | lowest |
|---|---|---|
| 445000 | 120000 | 24000 |

*1 row*

```sql
SELECT AVG(salary) AS pune_average_salary
FROM staff
WHERE outlet = 'Pune';
```

| pune_average_salary |
|---|
| 35800.0 |

*1 row*

```sql
SELECT SUM(oi.quantity * p.price) AS bakery_revenue
FROM order_items oi
JOIN products p ON p.product_id = oi.product_id
WHERE p.category = 'Bakery';
```

| bakery_revenue |
|---|
| 1180 |

*1 row*

```sql
SELECT COUNT(*) AS rated_4_plus
FROM feedback
WHERE rating >= 4;
```

| rated_4_plus |
|---|
| 5 |

*1 row*

## 8.11 Recap

- Aggregates collapse many rows into one value: COUNT, SUM, AVG, MIN, MAX.
- `COUNT(*)` counts rows; `COUNT(col)` skips NULLs; `COUNT(DISTINCT col)` counts unique values.
- WHERE filters rows *before* aggregation; aggregates cannot appear in WHERE.
- You can aggregate expressions such as `quantity * price`.
- Beware integer division when computing averages by hand.
- Every non-aggregated column needs a GROUP BY (next chapter).

**Up next, Chapter 9:** GROUP BY: one answer per group.


---

# Chapter 9: GROUP BY

meta: Intermediate | 12 min | Part 2 | One answer for each group

## 9.1 Aggregates per group

> **STORY: Back at the café** One total for the whole café is useful, but Kavya really wants totals **per category**, **per city**, **per customer**. `GROUP BY` splits the rows into groups and runs the aggregate on each group separately.

```sql
SELECT category,
       COUNT(*)             AS items,
       MIN(price)           AS cheapest,
       MAX(price)           AS priciest,
       ROUND(AVG(price), 1) AS average_price
FROM products
GROUP BY category
ORDER BY category;
```

| category | items | cheapest | priciest | average_price |
|---|---|---|---|---|
| Bakery | 2 | 110 | 130 | 120.0 |
| Coffee | 3 | 120 | 190 | 156.7 |
| Food | 1 | 180 | 180 | 180.0 |
| Tea | 2 | 90 | 100 | 95.0 |

*4 rows*

Picture it in three steps: rows are sorted into buckets by `category`, each bucket is summarised, and you get one result row per bucket.

## 9.2 The golden rule

> **NOTE: The rule** In a query with `GROUP BY`, every column in the `SELECT` list must either appear in the `GROUP BY` clause or be wrapped in an aggregate function. Otherwise the database does not know which of the many values in a group to show.

## 9.3 More examples

Customers per city:

```sql
SELECT city, COUNT(*) AS customers
FROM customers
GROUP BY city
ORDER BY customers DESC, city;
```

| city | customers |
|---|---|
| Pune | 3 |
| Bengaluru | 2 |
| Mumbai | 2 |
| Delhi | 1 |

*4 rows*

Order lines and units per order:

```sql
SELECT order_id,
       COUNT(*)      AS lines,
       SUM(quantity) AS units
FROM order_items
GROUP BY order_id
ORDER BY order_id;
```

| order_id | lines | units |
|---|---|---|
| 101 | 2 | 3 |
| 102 | 2 | 2 |
| 103 | 2 | 2 |
| 104 | 2 | 4 |
| 105 | 2 | 2 |
| 106 | 2 | 3 |
| 107 | 2 | 3 |
| 108 | 2 | 2 |
| 109 | 1 | 2 |
| 110 | 2 | 2 |
| 111 | 2 | 3 |
| 112 | 3 | 3 |

*12 rows*

Revenue per category. The data lives in two tables, so we join first, then group:

```sql
SELECT p.category,
       SUM(oi.quantity * p.price) AS revenue
FROM order_items oi
JOIN products p ON p.product_id = oi.product_id
GROUP BY p.category
ORDER BY revenue DESC;
```

| category | revenue |
|---|---|
| Coffee | 2170 |
| Bakery | 1180 |
| Food | 540 |
| Tea | 370 |

*4 rows*

## 9.4 Grouping by several columns

List several columns to get one group per **combination**:

```sql
SELECT outlet, role,
       COUNT(*)    AS people,
       AVG(salary) AS average_salary
FROM staff
GROUP BY outlet, role
ORDER BY outlet, role;
```

| outlet | role | people | average_salary |
|---|---|---|---|
| HQ | Owner | 1 | 120000.0 |
| Mumbai | Baker | 1 | 31000.0 |
| Mumbai | Barista | 1 | 29000.0 |
| Mumbai | Cashier | 1 | 24000.0 |
| Mumbai | Manager | 1 | 62000.0 |
| Pune | Baker | 1 | 32000.0 |
| Pune | Barista | 2 | 29000.0 |
| Pune | Cashier | 1 | 24000.0 |
| Pune | Manager | 1 | 65000.0 |

*9 rows*

## 9.5 WHERE comes before GROUP BY

Filter rows first, then group what is left:

```sql
SELECT category, COUNT(*) AS items_over_100
FROM products
WHERE price > 100
GROUP BY category
ORDER BY category;
```

| category | items_over_100 |
|---|---|
| Bakery | 2 |
| Coffee | 3 |
| Food | 1 |

*3 rows*

The cheaper items were removed before grouping, so the groups shrink. Both teas cost 100 or less, so the Tea group disappears entirely.

## 9.6 Grouping by an expression

You can group by a calculation, such as the month part of a date. In SQLite `SUBSTR(date, 1, 7)` extracts `YYYY-MM`:

```sql
SELECT SUBSTR(joined_on, 1, 7) AS signup_month,
       COUNT(*)                AS new_customers
FROM customers
GROUP BY SUBSTR(joined_on, 1, 7)
ORDER BY signup_month;
```

| signup_month | new_customers |
|---|---|
| 2026-01 | 2 |
| 2026-02 | 2 |
| 2026-03 | 3 |
| 2026-04 | 1 |

*4 rows*

> **DIALECT: Aliases in GROUP BY** SQLite, MySQL and PostgreSQL let you write `GROUP BY signup_month`. SQL Server and Oracle do not: repeat the expression, as above. Repeating it works everywhere.

## 9.7 NULL forms its own group

All NULLs land in one group. The owner has no manager:

```sql
SELECT manager_id, COUNT(*) AS direct_reports
FROM staff
GROUP BY manager_id
ORDER BY manager_id;
```

| manager_id | direct_reports |
|---|---|
| NULL | 1 |
| 1 | 2 |
| 2 | 4 |
| 3 | 3 |

*4 rows*

## 9.8 Grouping safely: use the ID too

Two different customers can share a name. If you group by name alone they merge into one. Group by the unique ID as well:

```sql
SELECT c.customer_id,
       c.name,
       COUNT(o.order_id) AS orders
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
GROUP BY c.customer_id, c.name
ORDER BY orders DESC, c.name;
```

| customer_id | name | orders |
|---|---|---|
| 1 | Aisha Khan | 4 |
| 2 | Ravi Menon | 2 |
| 3 | Sara Lee | 2 |
| 4 | Dev Patel | 1 |
| 5 | Meera Nair | 1 |
| 6 | Omar Sheikh | 1 |
| 7 | Tara Das | 1 |
| 8 | Kabir Rao | 0 |

*8 rows*

Using `COUNT(o.order_id)` rather than `COUNT(*)` matters here: Kabir has no orders, and `COUNT(o.order_id)` correctly reports 0, whereas `COUNT(*)` would report 1 (the single row that LEFT JOIN made for him).

## 9.9 Order of execution

1. `FROM` (and joins)
2. `WHERE`: remove rows
3. `GROUP BY`: form groups
4. aggregates are computed
5. `HAVING`: remove groups (Chapter 10)
6. `SELECT`
7. `ORDER BY`
8. `LIMIT`

This order explains why WHERE cannot see aggregates, and why ORDER BY can sort by them.

## 9.10 Common mistakes

- **A non-aggregated column not in GROUP BY.** PostgreSQL, SQL Server and Oracle raise an error; SQLite and some MySQL settings silently return an arbitrary value, which is worse.
- **Grouping by a name instead of an ID.**
- **Using COUNT(*) after a LEFT JOIN** when you mean “count the matches”.
- **Filtering aggregates in WHERE** instead of HAVING.
- **Grouping by too many columns,** so every group has one row and nothing is summarised.

## 9.11 Interview corner

> **INTERVIEW: Q1. What does GROUP BY do?** It splits rows into groups that share the same values in the listed columns, so aggregate functions are computed once per group.

> **INTERVIEW: Q2. Which columns may appear in SELECT when you use GROUP BY?** Columns that appear in GROUP BY, and any column wrapped in an aggregate function.

> **INTERVIEW: Q3. What is the difference between WHERE and HAVING?** WHERE filters rows before grouping; HAVING filters groups after aggregation.

> **INTERVIEW: Q4. How is GROUP BY different from DISTINCT?** Both de-duplicate, but GROUP BY also lets you compute aggregates per group.

> **INTERVIEW: Q5. How does GROUP BY treat NULL?** All NULLs are placed in a single group.

## 9.12 Mini-lab

1. Count staff per outlet.
2. Find the average salary per role, highest first.
3. Show units sold per product name (join `order_items` and `products`).
4. Count feedback rows per rating (including the unrated group).
5. Show revenue per order date.

### Answer key

```sql
SELECT outlet, COUNT(*) AS staff_count
FROM staff
GROUP BY outlet
ORDER BY outlet;
```

| outlet | staff_count |
|---|---|
| HQ | 1 |
| Mumbai | 4 |
| Pune | 5 |

*3 rows*

```sql
SELECT role, AVG(salary) AS average_salary
FROM staff
GROUP BY role
ORDER BY average_salary DESC;
```

| role | average_salary |
|---|---|
| Owner | 120000.0 |
| Manager | 63500.0 |
| Baker | 31500.0 |
| Barista | 29000.0 |
| Cashier | 24000.0 |

*5 rows*

```sql
SELECT p.name, SUM(oi.quantity) AS units_sold
FROM order_items oi
JOIN products p ON p.product_id = oi.product_id
GROUP BY p.name
ORDER BY units_sold DESC, p.name;
```

| name | units_sold |
|---|---|
| Cappuccino | 7 |
| Blueberry Muffin | 6 |
| Butter Croissant | 4 |
| Espresso | 4 |
| Cold Brew | 3 |
| Masala Chai | 3 |
| Veg Sandwich | 3 |
| Green Tea | 1 |

*8 rows*

```sql
SELECT rating, COUNT(*) AS feedback_rows
FROM feedback
GROUP BY rating
ORDER BY rating;
```

| rating | feedback_rows |
|---|---|
| NULL | 2 |
| 2 | 1 |
| 3 | 1 |
| 4 | 2 |
| 5 | 3 |

*5 rows*

```sql
SELECT o.order_date, SUM(oi.quantity * p.price) AS revenue
FROM orders o
JOIN order_items oi ON oi.order_id = o.order_id
JOIN products p ON p.product_id = oi.product_id
GROUP BY o.order_date
ORDER BY o.order_date;
```

| order_date | revenue |
|---|---|
| 2026-04-01 | 680 |
| 2026-04-02 | 770 |
| 2026-04-03 | 340 |
| 2026-04-04 | 710 |
| 2026-04-05 | 650 |
| 2026-04-06 | 720 |
| 2026-04-07 | 390 |

*7 rows*

## 9.13 Recap

- `GROUP BY` makes one group per distinct combination of the listed columns and aggregates each.
- Every SELECT column must be grouped or aggregated.
- WHERE filters rows first; HAVING filters groups later.
- Group by the unique ID (plus the name) to avoid merging different entities.
- NULLs form one group.
- After a LEFT JOIN count a column from the right table, not `*`.

**Up next, Chapter 10:** HAVING: filtering the groups themselves.


---

# Chapter 10: HAVING Clause

meta: Intermediate | 10 min | Part 2 | Filtering groups after aggregation

## 10.1 Why HAVING exists

> **STORY: Back at the café** Kavya wants to see **only** the loyal customers: the ones who placed two or more orders. “Two or more orders” is a fact about a *group* of rows (all of a customer’s orders), not about any single row. `WHERE` cannot test it, because WHERE runs before groups exist. `HAVING` filters groups after they are formed.

```sql
SELECT c.name, COUNT(*) AS orders_placed
FROM orders o
JOIN customers c ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.name
HAVING COUNT(*) >= 2
ORDER BY orders_placed DESC, c.name;
```

| name | orders_placed |
|---|---|
| Aisha Khan | 4 |
| Ravi Menon | 2 |
| Sara Lee | 2 |

*3 rows*

## 10.2 WHERE versus HAVING

|  | WHERE | HAVING |
|---|---|---|
| Filters | individual rows | groups |
| Runs | before GROUP BY | after GROUP BY |
| Can use aggregates? | no | yes |
| Typical test | `price > 100` | `COUNT(*) >= 2` |

Trying to use an aggregate in WHERE fails:

```sql
SELECT category, COUNT(*) AS items
FROM products
WHERE COUNT(*) >= 2
GROUP BY category;
```

*Error: misuse of aggregate: COUNT()*

The same filter, in the right clause:

```sql
SELECT category, COUNT(*) AS items
FROM products
GROUP BY category
HAVING COUNT(*) >= 2
ORDER BY category;
```

| category | items |
|---|---|
| Bakery | 2 |
| Coffee | 3 |
| Tea | 2 |

*3 rows*

## 10.3 Using WHERE and HAVING together

Use WHERE to discard rows you do not need **early** (it is cheaper to filter before grouping), and HAVING for the group-level test. Which products sold at least 3 units among orders placed from 3 April onward?

```sql
SELECT p.name, SUM(oi.quantity) AS units
FROM orders o
JOIN order_items oi ON oi.order_id = o.order_id
JOIN products p     ON p.product_id = oi.product_id
WHERE o.order_date >= '2026-04-03'
GROUP BY p.name
HAVING SUM(oi.quantity) >= 3
ORDER BY units DESC, p.name;
```

| name | units |
|---|---|
| Cappuccino | 5 |
| Blueberry Muffin | 3 |
| Butter Croissant | 3 |
| Espresso | 3 |

*4 rows*

Step by step: WHERE keeps orders from 3 April onward; GROUP BY forms one group per product; HAVING keeps products with at least 3 units; ORDER BY sorts.

## 10.4 Filtering on several aggregates

HAVING may combine aggregate tests with AND and OR:

```sql
SELECT p.name,
       SUM(oi.quantity)            AS units,
       SUM(oi.quantity * p.price)  AS revenue
FROM order_items oi
JOIN products p ON p.product_id = oi.product_id
GROUP BY p.name
HAVING SUM(oi.quantity) >= 4 AND SUM(oi.quantity * p.price) > 600
ORDER BY revenue DESC;
```

| name | units | revenue |
|---|---|---|
| Cappuccino | 7 | 1120 |
| Blueberry Muffin | 6 | 660 |

*2 rows*

## 10.5 Finding duplicates

HAVING is the standard tool for finding repeated values. Group by the column that should be unique, and keep groups bigger than one:

```sql
SELECT salary, COUNT(*) AS people
FROM staff
GROUP BY salary
HAVING COUNT(*) > 1;
```

| salary | people |
|---|---|
| 24000 | 2 |

*1 row*

Two people share a salary. To see **who**, combine the idea with a subquery (Chapter 16):

```sql
SELECT name, salary
FROM staff
WHERE salary IN (SELECT salary FROM staff GROUP BY salary HAVING COUNT(*) > 1);
```

| name | salary |
|---|---|
| Arjun Mehta | 24000 |
| Neha Kulkarni | 24000 |

*2 rows*

## 10.6 HAVING on non-aggregates

HAVING can also test a grouped column, but that belongs in WHERE: filtering early means fewer rows to group.

```sql
SELECT category, COUNT(*) AS items
FROM products
GROUP BY category
HAVING category <> 'Food';
```

| category | items |
|---|---|
| Bakery | 2 |
| Coffee | 3 |
| Tea | 2 |

*3 rows*

It works, but this is better:

```sql
SELECT category, COUNT(*) AS items
FROM products
WHERE category <> 'Food'
GROUP BY category;
```

| category | items |
|---|---|
| Bakery | 2 |
| Coffee | 3 |
| Tea | 2 |

*3 rows*

> **DIALECT: Aliases in HAVING** SQLite and MySQL accept `HAVING items >= 2` using the alias. PostgreSQL, SQL Server and Oracle do not: repeat the aggregate, `HAVING COUNT(*) >= 2`, which works everywhere.

## 10.7 Order of execution

`FROM`, `WHERE`, `GROUP BY`, `HAVING`, `SELECT`, `ORDER BY`, `LIMIT`. HAVING sits between grouping and selecting, which is why it can see aggregates but cannot see aliases defined later in SELECT in strict databases.

## 10.8 Common mistakes

- **Using WHERE with aggregates.** Use HAVING.
- **Using HAVING for row-level filters.** Slower; use WHERE.
- **Using a SELECT alias in HAVING** (not portable).
- **Forgetting GROUP BY.** HAVING without GROUP BY treats the whole result as one group, which is rarely what you mean.
- **Mixing up HAVING thresholds.** `COUNT(*) > 2` means three or more; `>= 2` means two or more.

## 10.9 Interview corner

> **INTERVIEW: Q1. Why can’t you use WHERE with aggregate functions?** WHERE runs before grouping, so aggregates do not exist yet. HAVING runs after GROUP BY and can use them.

> **INTERVIEW: Q2. Can you use both WHERE and HAVING in one query?** Yes. WHERE filters rows first, then GROUP BY forms groups, then HAVING filters the groups.

> **INTERVIEW: Q3. How do you find duplicate values in a column?** GROUP BY the column and add HAVING COUNT(*) > 1.

> **INTERVIEW: Q4. Is HAVING without GROUP BY valid?** Yes in most databases: the whole table is treated as a single group. It is uncommon.

## 10.10 Mini-lab

1. Which outlets have more than 3 staff?
2. Which customers have placed exactly 1 order? (Group by customer.)
3. Which products have been ordered in 3 or more different orders?
4. Which roles have an average salary above 30,000?
5. Which cities have at least 2 customers?

### Answer key

```sql
SELECT outlet, COUNT(*) AS staff_count
FROM staff
GROUP BY outlet
HAVING COUNT(*) > 3;
```

| outlet | staff_count |
|---|---|
| Mumbai | 4 |
| Pune | 5 |

*2 rows*

```sql
SELECT c.name, COUNT(*) AS orders
FROM orders o
JOIN customers c ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.name
HAVING COUNT(*) = 1
ORDER BY c.name;
```

| name | orders |
|---|---|
| Dev Patel | 1 |
| Meera Nair | 1 |
| Omar Sheikh | 1 |
| Tara Das | 1 |

*4 rows*

```sql
SELECT p.name, COUNT(DISTINCT oi.order_id) AS in_orders
FROM order_items oi
JOIN products p ON p.product_id = oi.product_id
GROUP BY p.name
HAVING COUNT(DISTINCT oi.order_id) >= 3
ORDER BY in_orders DESC, p.name;
```

| name | in_orders |
|---|---|
| Blueberry Muffin | 5 |
| Cappuccino | 5 |
| Butter Croissant | 3 |
| Espresso | 3 |
| Veg Sandwich | 3 |

*5 rows*

```sql
SELECT role, AVG(salary) AS average_salary
FROM staff
GROUP BY role
HAVING AVG(salary) > 30000
ORDER BY average_salary DESC;
```

| role | average_salary |
|---|---|
| Owner | 120000.0 |
| Manager | 63500.0 |
| Baker | 31500.0 |

*3 rows*

```sql
SELECT city, COUNT(*) AS customers
FROM customers
GROUP BY city
HAVING COUNT(*) >= 2
ORDER BY city;
```

| city | customers |
|---|---|
| Bengaluru | 2 |
| Mumbai | 2 |
| Pune | 3 |

*3 rows*

## 10.11 Recap

- `HAVING` filters **groups** after aggregation; `WHERE` filters **rows** before grouping.
- Only HAVING can test aggregates such as `COUNT(*)` or `SUM(x)`.
- Combine them: WHERE to discard rows early, HAVING for the group test.
- `GROUP BY ... HAVING COUNT(*) > 1` is the classic duplicate finder.
- Repeat the aggregate in HAVING instead of using an alias, so the query is portable.

**Up next, Chapter 11:** CASE WHEN: if-then logic inside SQL.


---

# Chapter 11: CASE WHEN

meta: Intermediate | 12 min | Part 2 | If-then logic inside a query

## 11.1 Conditional logic in SQL

> **STORY: Back at the café** Kavya wants a menu board with labels: items of Rs.180 and above are **Premium**, Rs.120 to 179 are **Standard**, anything cheaper is **Value**. There is no column for that. `CASE` creates a new value by testing conditions, exactly like if / else-if / else.

```sql
SELECT name, price,
       CASE
         WHEN price >= 180 THEN 'Premium'
         WHEN price >= 120 THEN 'Standard'
         ELSE 'Value'
       END AS tier
FROM products
ORDER BY price DESC;
```

| name | price | tier |
|---|---|---|
| Cold Brew | 190 | Premium |
| Veg Sandwich | 180 | Premium |
| Cappuccino | 160 | Standard |
| Butter Croissant | 130 | Standard |
| Espresso | 120 | Standard |
| Blueberry Muffin | 110 | Value |
| Green Tea | 100 | Value |
| Masala Chai | 90 | Value |

*8 rows*

`CASE` checks the `WHEN` conditions **from top to bottom** and returns the result of the **first one that is true**. If none is true, the `ELSE` result is used.

> **WARN: No ELSE means NULL** If no condition matches and you wrote no `ELSE`, the result is NULL. Always add an ELSE so the outcome is deliberate.

## 11.2 Two forms of CASE

The **searched** form above evaluates any condition. The **simple** form compares one expression against several values:

```sql
SELECT name, city,
       CASE city
         WHEN 'Pune'      THEN 'West'
         WHEN 'Mumbai'    THEN 'West'
         WHEN 'Bengaluru' THEN 'South'
         ELSE 'North'
       END AS region
FROM customers;
```

| name | city | region |
|---|---|---|
| Aisha Khan | Pune | West |
| Ravi Menon | Mumbai | West |
| Sara Lee | Pune | West |
| Dev Patel | Bengaluru | South |
| Meera Nair | Mumbai | West |
| Omar Sheikh | Delhi | North |
| Tara Das | Pune | West |
| Kabir Rao | Bengaluru | South |

*8 rows*

Use the simple form for equality tests; use the searched form for ranges and combined conditions.

## 11.3 Order matters

Because the first true condition wins, overlapping conditions must go from most specific to most general. Reverse our tiers and watch every item fall into the first bucket:

```sql
SELECT name, price,
       CASE
         WHEN price >= 0   THEN 'Value'
         WHEN price >= 120 THEN 'Standard'
         WHEN price >= 180 THEN 'Premium'
       END AS tier
FROM products
ORDER BY price DESC
LIMIT 4;
```

| name | price | tier |
|---|---|---|
| Cold Brew | 190 | Value |
| Veg Sandwich | 180 | Value |
| Cappuccino | 160 | Value |
| Butter Croissant | 130 | Value |

*4 rows*

Every price is at least 0, so the first branch always wins.

## 11.4 Labelling data, including NULLs

Test for NULL first, because `rating >= 4` is unknown for a NULL rating:

```sql
SELECT feedback_id, rating,
       CASE
         WHEN rating IS NULL THEN 'unrated'
         WHEN rating >= 4    THEN 'happy'
         WHEN rating = 3     THEN 'neutral'
         ELSE 'unhappy'
       END AS mood
FROM feedback;
```

| feedback_id | rating | mood |
|---|---|---|
| 1 | 5 | happy |
| 2 | 4 | happy |
| 3 | NULL | unrated |
| 4 | 3 | neutral |
| 5 | 5 | happy |
| 6 | NULL | unrated |
| 7 | 4 | happy |
| 8 | 2 | unhappy |
| 9 | 5 | happy |

*9 rows*

## 11.5 CASE inside aggregates: conditional counting

Wrapping a CASE in `SUM` or `COUNT` counts only the rows you care about. This is one of the most useful SQL patterns.

```sql
SELECT SUM(CASE WHEN rating IS NULL THEN 1 ELSE 0 END) AS unrated,
       SUM(CASE WHEN rating >= 4    THEN 1 ELSE 0 END) AS happy,
       SUM(CASE WHEN rating <= 3    THEN 1 ELSE 0 END) AS not_happy
FROM feedback;
```

| unrated | happy | not_happy |
|---|---|---|
| 2 | 5 | 2 |

*1 row*

A percentage built the same way:

```sql
SELECT ROUND(100.0 * SUM(CASE WHEN rating >= 4 THEN 1 ELSE 0 END)
             / COUNT(rating), 1) AS percent_happy
FROM feedback;
```

| percent_happy |
|---|
| 71.4 |

*1 row*

`COUNT(rating)` counts only rated rows, so unrated reviews are left out of the denominator.

## 11.6 Turning rows into columns (a simple pivot)

Revenue per category as **separate columns** in one row:

```sql
SELECT SUM(CASE WHEN p.category = 'Coffee' THEN oi.quantity * p.price ELSE 0 END) AS coffee,
       SUM(CASE WHEN p.category = 'Tea'    THEN oi.quantity * p.price ELSE 0 END) AS tea,
       SUM(CASE WHEN p.category = 'Bakery' THEN oi.quantity * p.price ELSE 0 END) AS bakery,
       SUM(CASE WHEN p.category = 'Food'   THEN oi.quantity * p.price ELSE 0 END) AS food
FROM order_items oi
JOIN products p ON p.product_id = oi.product_id;
```

| coffee | tea | bakery | food |
|---|---|---|---|
| 2170 | 370 | 1180 | 540 |

*1 row*

## 11.7 CASE in ORDER BY and GROUP BY

Custom sort order: coffee first, then tea, then everything else:

```sql
SELECT name, category
FROM products
ORDER BY CASE category WHEN 'Coffee' THEN 1 WHEN 'Tea' THEN 2 ELSE 3 END, name;
```

| name | category |
|---|---|
| Cappuccino | Coffee |
| Cold Brew | Coffee |
| Espresso | Coffee |
| Green Tea | Tea |
| Masala Chai | Tea |
| Blueberry Muffin | Bakery |
| Butter Croissant | Bakery |
| Veg Sandwich | Food |

*8 rows*

Grouping by a CASE turns a numeric column into bands:

```sql
SELECT CASE
         WHEN salary >= 60000 THEN 'Leadership'
         WHEN salary >= 28000 THEN 'Skilled'
         ELSE 'Entry'
       END AS salary_band,
       COUNT(*) AS people
FROM staff
GROUP BY CASE
           WHEN salary >= 60000 THEN 'Leadership'
           WHEN salary >= 28000 THEN 'Skilled'
           ELSE 'Entry'
         END
ORDER BY people DESC;
```

| salary_band | people |
|---|---|
| Skilled | 5 |
| Leadership | 3 |
| Entry | 2 |

*3 rows*

## 11.8 Common mistakes

- **Wrong branch order** with overlapping ranges.
- **Forgetting ELSE,** which silently produces NULL.
- **Mixing result types:** all branches should return the same kind of value (all text, or all numbers).
- **Testing NULL with `=`.** Use `IS NULL` as the first branch.
- **Writing the same big CASE in SELECT and GROUP BY** and letting them drift apart. Put it in a subquery or CTE (Chapter 17) so you write it once.

> **DIALECT: IF and IIF** MySQL has `IF(condition, a, b)` and SQL Server has `IIF(condition, a, b)`. They are shortcuts for a two-way CASE. `CASE` is the standard that works everywhere.

## 11.9 Interview corner

> **INTERVIEW: Q1. What does CASE return if no condition matches and there is no ELSE?** NULL.

> **INTERVIEW: Q2. What is the difference between simple and searched CASE?** Simple CASE compares one expression to several values (`CASE col WHEN 'a' ...`). Searched CASE evaluates independent Boolean conditions (CASE WHEN col > 5 ...).

> **INTERVIEW: Q3. How would you count rows meeting a condition without a WHERE clause?** Use conditional aggregation: SUM(CASE WHEN condition THEN 1 ELSE 0 END), or COUNT(CASE WHEN condition THEN 1 END).

> **INTERVIEW: Q4. How do you pivot rows into columns in standard SQL?** With conditional aggregation: one SUM(CASE WHEN ...) column per target value.

## 11.10 Mini-lab

1. Label each product `cheap` if under 110, `mid` if 110 to 150, otherwise `premium`.
2. Label each customer `early` if they joined before March 2026, otherwise `recent`.
3. Count how many staff earn below 30000 and how many earn 30000 or more, in one row.
4. Show orders from customer 1 as `loyal`, others as `other`, with a count of each.
5. Show feedback ratings as stars (`***** ` for 5 down to `*`), using CASE, with `n/a` for NULL.

### Answer key

```sql
SELECT name, price,
       CASE WHEN price < 110 THEN 'cheap'
            WHEN price <= 150 THEN 'mid'
            ELSE 'premium' END AS label
FROM products
ORDER BY price;
```

| name | price | label |
|---|---|---|
| Masala Chai | 90 | cheap |
| Green Tea | 100 | cheap |
| Blueberry Muffin | 110 | mid |
| Espresso | 120 | mid |
| Butter Croissant | 130 | mid |
| Cappuccino | 160 | premium |
| Veg Sandwich | 180 | premium |
| Cold Brew | 190 | premium |

*8 rows*

```sql
SELECT name, joined_on,
       CASE WHEN joined_on < '2026-03-01' THEN 'early' ELSE 'recent' END AS cohort
FROM customers
ORDER BY joined_on;
```

| name | joined_on | cohort |
|---|---|---|
| Aisha Khan | 2026-01-12 | early |
| Ravi Menon | 2026-01-20 | early |
| Sara Lee | 2026-02-03 | early |
| Dev Patel | 2026-02-14 | early |
| Meera Nair | 2026-03-01 | recent |
| Omar Sheikh | 2026-03-09 | recent |
| Tara Das | 2026-03-22 | recent |
| Kabir Rao | 2026-04-05 | recent |

*8 rows*

```sql
SELECT SUM(CASE WHEN salary < 30000 THEN 1 ELSE 0 END)  AS under_30k,
       SUM(CASE WHEN salary >= 30000 THEN 1 ELSE 0 END) AS thirty_k_plus
FROM staff;
```

| under_30k | thirty_k_plus |
|---|---|
| 4 | 6 |

*1 row*

```sql
SELECT CASE WHEN customer_id = 1 THEN 'loyal' ELSE 'other' END AS segment,
       COUNT(*) AS orders
FROM orders
GROUP BY CASE WHEN customer_id = 1 THEN 'loyal' ELSE 'other' END;
```

| segment | orders |
|---|---|
| loyal | 4 |
| other | 8 |

*2 rows*

```sql
SELECT feedback_id,
       CASE rating
         WHEN 5 THEN '*****'
         WHEN 4 THEN '****'
         WHEN 3 THEN '***'
         WHEN 2 THEN '**'
         WHEN 1 THEN '*'
         ELSE 'n/a'
       END AS stars
FROM feedback;
```

| feedback_id | stars |
|---|---|
| 1 | ***** |
| 2 | **** |
| 3 | n/a |
| 4 | *** |
| 5 | ***** |
| 6 | n/a |
| 7 | **** |
| 8 | ** |
| 9 | ***** |

*9 rows*

## 11.11 Recap

- `CASE WHEN ... THEN ... ELSE ... END` returns the result of the first true condition.
- Always include `ELSE`; test NULL first; order overlapping ranges from specific to general.
- Simple CASE compares one value; searched CASE tests any condition.
- `SUM(CASE WHEN ... THEN 1 ELSE 0 END)` counts conditionally and powers pivots.
- CASE works in SELECT, WHERE, ORDER BY, GROUP BY and inside aggregates.

**Up next, Chapter 12:** String functions: cleaning and reshaping text.


---

# Chapter 12: String Functions

meta: Intermediate | 10 min | Part 2 | Cleaning, slicing and reshaping text

## 12.1 Why text needs functions

> **STORY: Back at the café** Kavya’s marketing tool wants first names, email domains and phone numbers without hyphens. The data has full names, mixed-case emails (`Ravi.Menon@Outlook.com`) and phones like `98200-11111`. String functions slice, clean and reshape text.

## 12.2 The everyday toolkit

```sql
SELECT name,
       UPPER(name)  AS shouting,
       LOWER(name)  AS whispering,
       LENGTH(name) AS characters
FROM customers
LIMIT 4;
```

| name | shouting | whispering | characters |
|---|---|---|---|
| Aisha Khan | AISHA KHAN | aisha khan | 10 |
| Ravi Menon | RAVI MENON | ravi menon | 10 |
| Sara Lee | SARA LEE | sara lee | 8 |
| Dev Patel | DEV PATEL | dev patel | 9 |

*4 rows*

| Function | Does |
|---|---|
| `UPPER(s)`, `LOWER(s)` | change case |
| `LENGTH(s)` | number of characters |
| `TRIM(s)` | remove leading and trailing spaces |
| `REPLACE(s, from, to)` | swap one piece of text for another |
| `SUBSTR(s, start, length)` | cut out part of a string (positions start at 1) |
| `INSTR(s, find)` | position of the first match, or 0 if none |
| `a` and `b` joined with the double-bar operator | concatenation |

## 12.3 Cleaning: TRIM and REPLACE

Stray spaces break comparisons: `'Pune '` is not equal to `'Pune'`.

```sql
SELECT LENGTH('  padded  ')       AS before_trim,
       LENGTH(TRIM('  padded  ')) AS after_trim;
```

| before_trim | after_trim |
|---|---|
| 10 | 6 |

*1 row*

REPLACE removes the hyphen from phone numbers:

```sql
SELECT customer_id,
       phone,
       REPLACE(phone, '-', '') AS digits_only
FROM customer_contacts
WHERE phone IS NOT NULL;
```

| customer_id | phone | digits_only |
|---|---|---|
| 1 | 98200-11111 | 9820011111 |
| 3 | 98200-33333 | 9820033333 |
| 5 | 98200-55555 | 9820055555 |
| 6 | 98200-66666 | 9820066666 |
| 8 | 98200-88888 | 9820088888 |

*5 rows*

## 12.4 Slicing with SUBSTR and INSTR

`SUBSTR(text, start, length)` cuts a piece. `INSTR(text, find)` tells you where something is, so you can cut at that position. The first name is everything before the first space:

```sql
SELECT name,
       INSTR(name, ' ')                           AS space_at,
       SUBSTR(name, 1, INSTR(name, ' ') - 1)      AS first_name,
       SUBSTR(name, INSTR(name, ' ') + 1)         AS last_name
FROM customers;
```

| name | space_at | first_name | last_name |
|---|---|---|---|
| Aisha Khan | 6 | Aisha | Khan |
| Ravi Menon | 5 | Ravi | Menon |
| Sara Lee | 5 | Sara | Lee |
| Dev Patel | 4 | Dev | Patel |
| Meera Nair | 6 | Meera | Nair |
| Omar Sheikh | 5 | Omar | Sheikh |
| Tara Das | 5 | Tara | Das |
| Kabir Rao | 6 | Kabir | Rao |

*8 rows*

Initials in one expression:

```sql
SELECT name,
       SUBSTR(name, 1, 1) || SUBSTR(name, INSTR(name, ' ') + 1, 1) AS initials
FROM customers;
```

| name | initials |
|---|---|
| Aisha Khan | AK |
| Ravi Menon | RM |
| Sara Lee | SL |
| Dev Patel | DP |
| Meera Nair | MN |
| Omar Sheikh | OS |
| Tara Das | TD |
| Kabir Rao | KR |

*8 rows*

## 12.5 A real task: email domains

Normalise case, find the `@`, take everything after it, then count by domain:

```sql
SELECT LOWER(SUBSTR(email, INSTR(email, '@') + 1)) AS domain,
       COUNT(*)                                    AS customers
FROM customer_contacts
WHERE email IS NOT NULL
GROUP BY LOWER(SUBSTR(email, INSTR(email, '@') + 1))
ORDER BY customers DESC, domain;
```

| domain | customers |
|---|---|
| gmail.com | 4 |
| company.in | 1 |
| outlook.com | 1 |
| yahoo.com | 1 |

*4 rows*

Without `LOWER`, `Outlook.com` and `outlook.com` would be counted as different domains.

## 12.6 Formatting numbers as text

`printf` (SQLite) pads and formats. Here, customer IDs as five-digit codes:

```sql
SELECT customer_id,
       printf('CUST-%05d', customer_id) AS customer_code
FROM customers
LIMIT 3;
```

| customer_id | customer_code |
|---|---|
| 1 | CUST-00001 |
| 2 | CUST-00002 |
| 3 | CUST-00003 |

*3 rows*

> **DIALECT: Padding** PostgreSQL and MySQL use `LPAD(customer_id::text, 5, '0')` and `LPAD(customer_id, 5, '0')`. SQL Server uses `RIGHT('00000' + CAST(customer_id AS VARCHAR), 5)` or `FORMAT(customer_id, '00000')`.

## 12.7 NULL and strings

Any string function given NULL returns NULL, and concatenation with NULL gives NULL. Protect values with `COALESCE`:

```sql
SELECT customer_id,
       COALESCE(email, 'missing') || ' / ' || COALESCE(phone, 'missing') AS contact
FROM customer_contacts;
```

| customer_id | contact |
|---|---|
| 1 | aisha.khan@gmail.com / 98200-11111 |
| 2 | Ravi.Menon@Outlook.com / missing |
| 3 | sara.lee@gmail.com / 98200-33333 |
| 4 | dev.patel@company.in / missing |
| 5 | meera.nair@gmail.com / 98200-55555 |
| 6 | missing / 98200-66666 |
| 7 | tara.das@yahoo.com / missing |
| 8 | kabir.rao@gmail.com / 98200-88888 |

*8 rows*

## 12.8 Names differ by database

| Task | SQLite | PostgreSQL | MySQL | SQL Server |
|---|---|---|---|---|
| Length | LENGTH | LENGTH | LENGTH | LEN |
| Cut a piece | SUBSTR | SUBSTRING | SUBSTRING | SUBSTRING |
| Find position | INSTR | POSITION | INSTR | CHARINDEX |
| Join text | double-bar | double-bar or CONCAT | CONCAT | CONCAT or plus sign |
| Pad left | printf | LPAD | LPAD | FORMAT / RIGHT |

> **WARN: Character versus byte** In MySQL, `LENGTH` counts **bytes** (use `CHAR_LENGTH` for characters). Text with accents or non-Latin scripts can give surprising lengths. In SQL Server, `LEN` ignores trailing spaces.

## 12.9 Common mistakes

- **Off-by-one positions.** SQL strings start at position 1, not 0.
- **Cutting before checking.** `INSTR` returns 0 when nothing is found, which makes `SUBSTR(..., 0 - 1)` behave oddly. Filter or guard with CASE.
- **Comparing untrimmed or mixed-case text.** Normalise with `TRIM` and `LOWER` first.
- **Concatenating NULL.** Wrap with COALESCE.
- **Doing heavy cleaning inside WHERE.** Functions on a column often prevent index use (Chapter 21). Clean the data once, in a staging step.

## 12.10 Interview corner

> **INTERVIEW: Q1. How do you extract the domain from an email address?** Find the position of `'@'` with INSTR (or CHARINDEX / POSITION) and take everything after it with SUBSTR, e.g. `SUBSTR(email, INSTR(email, '@') + 1)`.

> **INTERVIEW: Q2. What does concatenating with NULL return?** NULL, in most databases. Use COALESCE to substitute a default. (Oracle treats an empty string as NULL, a notable exception.)

> **INTERVIEW: Q3. How do you make a text comparison case-insensitive?** Convert both sides with LOWER (or UPPER), use a case-insensitive collation, or ILIKE in PostgreSQL.

> **INTERVIEW: Q4. Why is `WHERE LOWER(col) = 'x'` sometimes slow?** Wrapping a column in a function usually stops the database from using a plain index on that column. A function-based index or a pre-cleaned column fixes it.

## 12.11 Mini-lab

1. Show each customer’s name in upper case and its length, longest name first.
2. Show each staff member’s first name only.
3. Show the part of each email before the `@`.
4. Show phone numbers formatted as `(98200) 11111`.
5. Count customers by the **first letter** of their name.

### Answer key

```sql
SELECT UPPER(name) AS shouting, LENGTH(name) AS characters
FROM customers
ORDER BY characters DESC, name;
```

| shouting | characters |
|---|---|
| OMAR SHEIKH | 11 |
| AISHA KHAN | 10 |
| MEERA NAIR | 10 |
| RAVI MENON | 10 |
| DEV PATEL | 9 |
| KABIR RAO | 9 |
| SARA LEE | 8 |
| TARA DAS | 8 |

*8 rows*

```sql
SELECT SUBSTR(name, 1, INSTR(name, ' ') - 1) AS first_name, role
FROM staff
ORDER BY staff_id;
```

| first_name | role |
|---|---|
| Kavya | Owner |
| Nikhil | Manager |
| Farah | Manager |
| Rohan | Barista |
| Isha | Barista |
| Zoya | Barista |
| Arjun | Cashier |
| Neha | Cashier |
| Sameer | Baker |
| Lata | Baker |

*10 rows*

```sql
SELECT customer_id,
       SUBSTR(email, 1, INSTR(email, '@') - 1) AS local_part
FROM customer_contacts
WHERE email IS NOT NULL;
```

| customer_id | local_part |
|---|---|
| 1 | aisha.khan |
| 2 | Ravi.Menon |
| 3 | sara.lee |
| 4 | dev.patel |
| 5 | meera.nair |
| 7 | tara.das |
| 8 | kabir.rao |

*7 rows*

```sql
SELECT customer_id,
       '(' || SUBSTR(phone, 1, 5) || ') ' || SUBSTR(phone, 7) AS formatted
FROM customer_contacts
WHERE phone IS NOT NULL;
```

| customer_id | formatted |
|---|---|
| 1 | (98200) 11111 |
| 3 | (98200) 33333 |
| 5 | (98200) 55555 |
| 6 | (98200) 66666 |
| 8 | (98200) 88888 |

*5 rows*

```sql
SELECT SUBSTR(name, 1, 1) AS initial, COUNT(*) AS customers
FROM customers
GROUP BY SUBSTR(name, 1, 1)
ORDER BY initial;
```

| initial | customers |
|---|---|
| A | 1 |
| D | 1 |
| K | 1 |
| M | 1 |
| O | 1 |
| R | 1 |
| S | 1 |
| T | 1 |

*8 rows*

## 12.12 Recap

- Core toolkit: UPPER, LOWER, LENGTH, TRIM, REPLACE, SUBSTR, INSTR and concatenation.
- Positions start at 1; INSTR returns 0 when it finds nothing.
- Combine INSTR + SUBSTR to split text at a delimiter.
- Normalise case and spaces before comparing or grouping text.
- NULL in, NULL out: protect with COALESCE.
- Function names differ by database (LEN, CHARINDEX, SUBSTRING, CONCAT).

**Up next, Chapter 13:** pattern matching with LIKE and regular expressions.


---

# Chapter 13: Pattern Matching (LIKE & REGEXP)

meta: Intermediate | 10 min | Part 2 | Finding text by shape instead of exact value

## 13.1 Searching by pattern

> **STORY: Back at the café** A reviewer typed “service” in a comment. Kavya wants every comment that mentions it, and every customer with a Gmail address, without knowing the exact text. `LIKE` matches a **pattern** instead of an exact value.

Two wildcards do the work:

| Wildcard | Matches |
|---|---|
| `%` | any number of characters (including none) |
| `_` | exactly one character |

## 13.2 LIKE in action

Names starting with S:

```sql
SELECT name
FROM customers
WHERE name LIKE 'S%';
```

| name |
|---|
| Sara Lee |

*1 row*

Comments that contain “service” anywhere:

```sql
SELECT feedback_id, comment
FROM feedback
WHERE comment LIKE '%service%';
```

| feedback_id | comment |
|---|---|
| 4 | Slow service |

*1 row*

Emails that end with `@gmail.com`:

```sql
SELECT customer_id, email
FROM customer_contacts
WHERE email LIKE '%@gmail.com';
```

| customer_id | email |
|---|---|
| 1 | aisha.khan@gmail.com |
| 3 | sara.lee@gmail.com |
| 5 | meera.nair@gmail.com |
| 8 | kabir.rao@gmail.com |

*4 rows*

Exactly one character wildcarded. Names whose second to fourth letters are “ara”:

```sql
SELECT name
FROM customers
WHERE name LIKE '_ara%';
```

| name |
|---|
| Sara Lee |
| Tara Das |

*2 rows*

Phone numbers in the shape five digits, hyphen, five digits (each `_` is one character):

```sql
SELECT customer_id, phone
FROM customer_contacts
WHERE phone LIKE '_____-_____';
```

| customer_id | phone |
|---|---|
| 1 | 98200-11111 |
| 3 | 98200-33333 |
| 5 | 98200-55555 |
| 6 | 98200-66666 |
| 8 | 98200-88888 |

*5 rows*

## 13.3 NOT LIKE

```sql
SELECT name
FROM customers
WHERE name NOT LIKE '%r%'
ORDER BY name;
```

| name |
|---|
| Aisha Khan |
| Dev Patel |

*2 rows*

Notice that rows with a NULL value never match either `LIKE` or `NOT LIKE` (NULL is unknown, Chapter 7).

## 13.4 Case sensitivity

Does `LIKE 'aisha%'` find “Aisha Khan”?

```sql
SELECT name
FROM customers
WHERE name LIKE 'aisha%';
```

| name |
|---|
| Aisha Khan |

*1 row*

In SQLite, yes: `LIKE` ignores case for ordinary English letters. That is **not** universal.

> **DIALECT: Case rules for LIKE** SQLite: case-insensitive for ASCII letters. PostgreSQL: case-sensitive, so use `ILIKE` for case-insensitive matching. MySQL and SQL Server: depends on the column collation, usually case-insensitive. When portability matters, write `LOWER(col) LIKE 'aisha%'`.

## 13.5 Searching for the wildcard characters themselves

To match a literal `%` or `_`, add an escape character and say so with `ESCAPE`:

```sql
SELECT '50% off' LIKE '50\%%' ESCAPE '\' AS matches_literal_percent;
```

| matches_literal_percent |
|---|
| 1 |

*1 row*

## 13.6 A common mistake: using = with wildcards

`=` compares exact values and treats `%` as an ordinary character:

```sql
SELECT name
FROM customers
WHERE name = 'S%';
```

| name |
|---|

*0 rows*

Zero rows: no customer is literally named “S%”.

## 13.7 GLOB: SQLite’s case-sensitive cousin

SQLite also offers `GLOB`, which uses `*` and `?` and **is** case-sensitive, and supports character ranges:

```sql
SELECT name
FROM customers
WHERE name GLOB '[AS]*';
```

| name |
|---|
| Aisha Khan |
| Sara Lee |

*2 rows*

`GLOB` is SQLite-only. Use it for convenience when you work in SQLite; do not carry it into other databases.

## 13.8 Regular expressions

When wildcards are not expressive enough (“starts with a capital, then at least three letters, then a digit”), databases offer **regular expressions**. The syntax differs, so this section shows the shape of the code rather than running it.

```sql
-- MySQL / MariaDB
SELECT name FROM customers WHERE name REGEXP '^[AS]';

-- PostgreSQL (~ is case-sensitive, ~* is case-insensitive)
SELECT name FROM customers WHERE name ~ '^[AS]';

-- Oracle
SELECT name FROM customers WHERE REGEXP_LIKE(name, '^[AS]');
```

| Database | Regex support |
|---|---|
| MySQL, MariaDB | `REGEXP` / `RLIKE` |
| PostgreSQL | `~`, `~*`, `SIMILAR TO`, `regexp_match` |
| Oracle | `REGEXP_LIKE`, `REGEXP_SUBSTR` |
| SQL Server | no regex; use `LIKE` with character classes like `[A-C]` |
| SQLite | `REGEXP` is defined but needs a function supplied by the application |

## 13.9 Performance: leading wildcards

`LIKE 'Ais%'` can use an index on the column, because the database can jump to the “Ais” part of the index. (SQLite needs an index built with `COLLATE NOCASE` for this; PostgreSQL needs `text_pattern_ops`.) `LIKE '%han'` cannot: with a leading wildcard it has to check every row. On big tables, a leading wildcard is a common cause of slow searches. Consider full-text search for that need.

## 13.10 Common mistakes

- **Using `=` with `%`.**
- **Assuming LIKE is case-insensitive everywhere.**
- **Forgetting NULLs never match LIKE or NOT LIKE.**
- **Leading wildcards on huge tables.**
- **Forgetting to escape `%` or `_`** when searching for them literally.
- **Spaces.** `LIKE 'S%'` does not match `' Sara'` with a leading space; trim first.

## 13.11 Interview corner

> **INTERVIEW: Q1. What do % and _ mean in LIKE?** % matches any sequence of characters, including none; _ matches exactly one character.

> **INTERVIEW: Q2. How do you find rows that contain a word?** `WHERE col LIKE '%word%'`. Be aware this is slow on large tables because of the leading wildcard.

> **INTERVIEW: Q3. Is LIKE case-sensitive?** It depends on the database: not in SQLite, MySQL or SQL Server by default, yes in PostgreSQL (use ILIKE).

> **INTERVIEW: Q4. How do you match a literal percent sign?** Escape it, e.g. `LIKE '50\%%' ESCAPE '\'`.

## 13.12 Mini-lab

1. Find products whose name starts with `C`.
2. Find products whose name contains `Tea` or `Chai`.
3. Find emails whose address ends in `.com`.
4. Find customers whose name has exactly 8 characters (use `_`).
5. Find feedback comments that are not about service and are not NULL.

### Answer key

```sql
SELECT name
FROM products
WHERE name LIKE 'C%';
```

| name |
|---|
| Cappuccino |
| Cold Brew |

*2 rows*

```sql
SELECT name
FROM products
WHERE name LIKE '%Tea%' OR name LIKE '%Chai%';
```

| name |
|---|
| Masala Chai |
| Green Tea |

*2 rows*

```sql
SELECT customer_id, email
FROM customer_contacts
WHERE email LIKE '%.com';
```

| customer_id | email |
|---|---|
| 1 | aisha.khan@gmail.com |
| 2 | Ravi.Menon@Outlook.com |
| 3 | sara.lee@gmail.com |
| 5 | meera.nair@gmail.com |
| 7 | tara.das@yahoo.com |
| 8 | kabir.rao@gmail.com |

*6 rows*

```sql
SELECT name
FROM customers
WHERE name LIKE '________';
```

| name |
|---|
| Sara Lee |
| Tara Das |

*2 rows*

```sql
SELECT feedback_id, comment
FROM feedback
WHERE comment IS NOT NULL AND comment NOT LIKE '%service%';
```

| feedback_id | comment |
|---|---|
| 1 | Loved the cappuccino |
| 3 | Sandwich was cold |
| 5 | Great ambience |
| 7 | Muffin was fresh |
| 8 | Chai too sweet |

*5 rows*

## 13.13 Recap

- `%` = any run of characters; `_` = exactly one.
- `LIKE` for patterns, `=` for exact values; `NOT LIKE` to exclude.
- NULL never matches LIKE or NOT LIKE.
- Case rules differ: use `LOWER()` for portable code, `ILIKE` in PostgreSQL.
- Regular expressions are powerful and dialect-specific.
- Leading wildcards cannot use an ordinary index.

**Up next, Chapter 14:** date functions: working with time.


---

# Chapter 14: Date Functions

meta: Intermediate | 12 min | Part 2 | Working with dates, times and durations

## 14.1 Dates in the real world

> **STORY: Back at the café** Kavya asks: “How long has each customer been with us? Which weekday is busiest? What did we earn per month?” All of these need **date functions**: extracting parts of a date, adding and subtracting time, and measuring gaps.

> **DIALECT: Read this first** Date functions are the most dialect-specific area of SQL. This chapter runs on SQLite, where dates are stored as text (`YYYY-MM-DD`, or `YYYY-MM-DD HH:MM:SS`). The concepts carry over everywhere; a mapping table near the end shows the equivalent functions in PostgreSQL, MySQL and SQL Server.

To keep results repeatable, every example uses a fixed “today” of `2026-04-07` instead of the clock.

## 14.2 Building and moving dates

`date()` normalises a date and applies **modifiers**:

```sql
SELECT date('2026-04-07')                          AS today,
       date('2026-04-07', '+7 days')               AS next_week,
       date('2026-04-07', '-1 month')              AS month_ago,
       date('2026-04-07', 'start of month')        AS first_of_month,
       date('2026-04-07', 'start of month', '+1 month', '-1 day') AS last_of_month;
```

| today | next_week | month_ago | first_of_month | last_of_month |
|---|---|---|---|---|
| 2026-04-07 | 2026-04-14 | 2026-03-07 | 2026-04-01 | 2026-04-30 |

*1 row*

The last column is a classic trick: jump to the first day of next month, step back one day, and you land on the month’s last day, however long the month is.

## 14.3 Extracting parts with strftime

`strftime(format, date)` pulls out pieces of a date:

| Code | Meaning |
|---|---|
| `%Y` | four-digit year |
| `%m` | month (01 to 12) |
| `%d` | day of the month |
| `%w` | day of the week (0 = Sunday ... 6 = Saturday) |
| `%H:%M` | hour and minute |

```sql
SELECT order_id,
       order_date,
       strftime('%Y', order_date) AS year,
       strftime('%m', order_date) AS month,
       strftime('%w', order_date) AS weekday_number
FROM orders
LIMIT 4;
```

| order_id | order_date | year | month | weekday_number |
|---|---|---|---|---|
| 101 | 2026-04-01 | 2026 | 04 | 3 |
| 102 | 2026-04-01 | 2026 | 04 | 3 |
| 103 | 2026-04-02 | 2026 | 04 | 4 |
| 104 | 2026-04-02 | 2026 | 04 | 4 |

*4 rows*

Turn the number into a day name with CASE (Chapter 11) and count orders per weekday:

```sql
SELECT CASE strftime('%w', order_date)
         WHEN '0' THEN 'Sunday'    WHEN '1' THEN 'Monday'
         WHEN '2' THEN 'Tuesday'   WHEN '3' THEN 'Wednesday'
         WHEN '4' THEN 'Thursday'  WHEN '5' THEN 'Friday'
         ELSE 'Saturday'
       END AS weekday,
       COUNT(*) AS orders
FROM orders
GROUP BY strftime('%w', order_date)
ORDER BY strftime('%w', order_date);
```

| weekday | orders |
|---|---|
| Sunday | 2 |
| Monday | 2 |
| Tuesday | 1 |
| Wednesday | 2 |
| Thursday | 2 |
| Friday | 1 |
| Saturday | 2 |

*7 rows*

## 14.4 Measuring gaps

`julianday()` converts a date to a number of days, so subtracting two of them gives the difference in days:

```sql
SELECT name,
       joined_on,
       CAST(julianday('2026-04-07') - julianday(joined_on) AS INTEGER) AS days_as_member
FROM customers
ORDER BY days_as_member DESC;
```

| name | joined_on | days_as_member |
|---|---|---|
| Aisha Khan | 2026-01-12 | 85 |
| Ravi Menon | 2026-01-20 | 77 |
| Sara Lee | 2026-02-03 | 63 |
| Dev Patel | 2026-02-14 | 52 |
| Meera Nair | 2026-03-01 | 37 |
| Omar Sheikh | 2026-03-09 | 29 |
| Tara Das | 2026-03-22 | 16 |
| Kabir Rao | 2026-04-05 | 2 |

*8 rows*

Years of service for each staff member, rounding down:

```sql
SELECT name,
       hired_on,
       CAST((julianday('2026-04-07') - julianday(hired_on)) / 365.25 AS INTEGER) AS full_years
FROM staff
ORDER BY hired_on;
```

| name | hired_on | full_years |
|---|---|---|
| Kavya Iyer | 2023-06-01 | 2 |
| Nikhil Joshi | 2023-09-15 | 2 |
| Farah Ali | 2023-11-01 | 2 |
| Rohan Gupta | 2024-02-10 | 2 |
| Zoya Khan | 2024-03-05 | 2 |
| Isha Verma | 2024-05-20 | 1 |
| Sameer Bhat | 2024-08-19 | 1 |
| Arjun Mehta | 2025-01-12 | 1 |
| Neha Kulkarni | 2025-02-03 | 1 |
| Lata Pillai | 2025-04-08 | 0 |

*10 rows*

## 14.5 Grouping by month and year

Monthly sales are stored as `YYYY-MM` text, so `SUBSTR` extracts the year:

```sql
SELECT SUBSTR(month, 1, 4) AS year,
       SUM(revenue)        AS total_revenue,
       COUNT(*)            AS months_counted
FROM monthly_sales
GROUP BY SUBSTR(month, 1, 4)
ORDER BY year;
```

| year | total_revenue | months_counted |
|---|---|---|
| 2024 | 1110000 | 12 |
| 2025 | 1232000 | 12 |

*2 rows*

The three strongest months of 2025:

```sql
SELECT month, revenue
FROM monthly_sales
WHERE month LIKE '2025%'
ORDER BY revenue DESC
LIMIT 3;
```

| month | revenue |
|---|---|
| 2025-12 | 132000 |
| 2025-11 | 117000 |
| 2025-10 | 111000 |

*3 rows*

## 14.6 Filtering by date: the half-open interval

Filtering a **date and time** column is where most date bugs live. Suppose you want every event on 1 April:

```sql
SELECT COUNT(*) AS events_on_april_1
FROM app_events
WHERE event_time BETWEEN '2026-04-01' AND '2026-04-01';
```

| events_on_april_1 |
|---|
| 0 |

*1 row*

Zero! Event times look like `2026-04-01 10:00`, which is **later** than the plain string `2026-04-01`, so nothing falls inside the range. The reliable pattern is a **half-open interval**: from the start of the day, up to but not including the start of the next day.

```sql
SELECT COUNT(*) AS events_on_april_1
FROM app_events
WHERE event_time >= '2026-04-01'
  AND event_time <  '2026-04-02';
```

| events_on_april_1 |
|---|
| 8 |

*1 row*

> **TIP: Always half-open** Use `>= start AND < next_start` for dates and timestamps. It works for any precision, includes the whole last day, and never double-counts midnight.

## 14.7 Time between events

Minutes between each user’s first and last event:

```sql
SELECT user_id,
       MIN(event_time) AS first_event,
       MAX(event_time) AS last_event,
       CAST(ROUND((julianday(MAX(event_time)) - julianday(MIN(event_time))) * 24 * 60) AS INTEGER) AS minutes
FROM app_events
GROUP BY user_id
HAVING COUNT(*) > 1
ORDER BY user_id;
```

| user_id | first_event | last_event | minutes |
|---|---|---|---|
| 1 | 2026-04-01 10:00 | 2026-04-01 10:12 | 12 |
| 2 | 2026-04-01 11:30 | 2026-04-01 11:55 | 25 |
| 3 | 2026-04-02 09:15 | 2026-04-02 09:33 | 18 |
| 4 | 2026-04-02 14:00 | 2026-04-02 14:25 | 25 |
| 5 | 2026-04-03 08:45 | 2026-04-03 09:20 | 35 |
| 6 | 2026-04-03 19:00 | 2026-04-03 19:05 | 5 |
| 7 | 2026-04-04 12:00 | 2026-04-04 12:02 | 2 |

*7 rows*

## 14.8 Why date format matters

ISO format (`YYYY-MM-DD`) sorts correctly as text. Other formats do not:

```sql
SELECT d
FROM (SELECT '05-01-2026' AS d UNION ALL SELECT '20-12-2025')
ORDER BY d;
```

| d |
|---|
| 05-01-2026 |
| 20-12-2025 |

*2 rows*

December 2025 should come first, but `'05-...'` sorts before `'20-...'`. Store dates in a proper date type, or in ISO format.

## 14.9 The same tasks in other databases

| Task | SQLite | PostgreSQL | MySQL | SQL Server |
|---|---|---|---|---|
| Today | `date('now')` | `CURRENT_DATE` | `CURDATE()` | `CAST(GETDATE() AS DATE)` |
| Add 7 days | `date(d, '+7 days')` | `d + INTERVAL '7 days'` | `DATE_ADD(d, INTERVAL 7 DAY)` | `DATEADD(day, 7, d)` |
| Days between | `julianday(a) - julianday(b)` | `a - b` | `DATEDIFF(a, b)` | `DATEDIFF(day, b, a)` |
| Extract year | `strftime('%Y', d)` | `EXTRACT(YEAR FROM d)` | `YEAR(d)` | `YEAR(d)` |
| First of month | `date(d, 'start of month')` | `DATE_TRUNC('month', d)` | `DATE_FORMAT(d, '%Y-%m-01')` | `DATETRUNC(month, d)` in 2022+ |

> **WARN: Argument order** MySQL’s `DATEDIFF(a, b)` is a minus b, but SQL Server’s `DATEDIFF(day, b, a)` takes the earlier date first. Mixing them up flips the sign.

## 14.10 Common mistakes

- **BETWEEN on timestamps** that misses the last day.
- **Storing dates as text in local formats** (`DD-MM-YYYY`).
- **Using the current date in queries you want to repeat.** Pass the “as of” date as a parameter.
- **Ignoring time zones.** Store timestamps in UTC and convert for display.
- **Counting months by dividing days by 30.** Use proper month arithmetic.

## 14.11 Interview corner

> **INTERVIEW: Q1. How do you find all rows from a given day when the column is a timestamp?** Use a half-open range: `col >= '2026-04-01' AND col < '2026-04-02'`. BETWEEN with the date alone misses everything after midnight.

> **INTERVIEW: Q2. How would you get the last day of the month?** Go to the first day of the next month and subtract one day (or use EOMONTH in SQL Server, LAST_DAY in MySQL).

> **INTERVIEW: Q3. How do you calculate someone’s age or tenure in years?** Take the day difference divided by 365.25 and round down, or use the database’s date-difference/age function. Beware that simple year subtraction ignores whether the birthday has passed.

> **INTERVIEW: Q4. Why store dates in ISO format?** ISO strings sort chronologically as plain text and are unambiguous across locales. Better still, use a real DATE or TIMESTAMP type.

## 14.12 Mini-lab

(Use `2026-04-07` as today.)

1. Show the date 30 days after each customer joined.
2. How many customers joined in each month?
3. Which staff member has the longest tenure, in days?
4. How many app events happened on 3 April (use a half-open range)?
5. For each user, how many days between first and last login? (Table `logins`.)

### Answer key

```sql
SELECT name, joined_on, date(joined_on, '+30 days') AS day_30
FROM customers
ORDER BY joined_on;
```

| name | joined_on | day_30 |
|---|---|---|
| Aisha Khan | 2026-01-12 | 2026-02-11 |
| Ravi Menon | 2026-01-20 | 2026-02-19 |
| Sara Lee | 2026-02-03 | 2026-03-05 |
| Dev Patel | 2026-02-14 | 2026-03-16 |
| Meera Nair | 2026-03-01 | 2026-03-31 |
| Omar Sheikh | 2026-03-09 | 2026-04-08 |
| Tara Das | 2026-03-22 | 2026-04-21 |
| Kabir Rao | 2026-04-05 | 2026-05-05 |

*8 rows*

```sql
SELECT strftime('%Y-%m', joined_on) AS month, COUNT(*) AS customers
FROM customers
GROUP BY strftime('%Y-%m', joined_on)
ORDER BY month;
```

| month | customers |
|---|---|
| 2026-01 | 2 |
| 2026-02 | 2 |
| 2026-03 | 3 |
| 2026-04 | 1 |

*4 rows*

```sql
SELECT name,
       CAST(julianday('2026-04-07') - julianday(hired_on) AS INTEGER) AS days_employed
FROM staff
ORDER BY days_employed DESC
LIMIT 1;
```

| name | days_employed |
|---|---|
| Kavya Iyer | 1041 |

*1 row*

```sql
SELECT COUNT(*) AS events_on_april_3
FROM app_events
WHERE event_time >= '2026-04-03' AND event_time < '2026-04-04';
```

| events_on_april_3 |
|---|
| 5 |

*1 row*

```sql
SELECT user_id,
       MIN(login_date) AS first_login,
       MAX(login_date) AS last_login,
       CAST(julianday(MAX(login_date)) - julianday(MIN(login_date)) AS INTEGER) AS span_days
FROM logins
GROUP BY user_id
ORDER BY user_id;
```

| user_id | first_login | last_login | span_days |
|---|---|---|---|
| 1 | 2026-04-01 | 2026-04-09 | 8 |
| 2 | 2026-04-01 | 2026-04-07 | 6 |
| 3 | 2026-04-02 | 2026-04-02 | 0 |

*3 rows*

## 14.13 Recap

- ISO dates (`YYYY-MM-DD`) sort and compare correctly as text.
- `date(d, modifier)` moves dates; `strftime` extracts parts; `julianday` subtracts.
- Filter timestamps with a half-open range, never `BETWEEN` on a bare date.
- Group by month with `strftime('%Y-%m', d)` or `SUBSTR(d, 1, 7)`.
- Function names differ widely: consult the mapping table when changing database.
- Pass the “as of” date as a parameter so results are repeatable.

**Up next, Chapter 15:** JOINs, the heart of relational SQL.


---

# Chapter 15: JOINs

meta: Intermediate | 25 min | Part 2 | Combining tables: inner, left, right, full, cross and self joins

## 15.1 Why joins exist

> **STORY: Back at the café** Kavya asks: “Who ordered what?” The answer is spread over four tables. `orders` knows the customer ID, `customers` knows the name, `order_items` knows the product ID and `products` knows the product name. A **join** stitches tables back together by matching a key in one table with a key in another.

Remember Chapter 1: we split data into tables to avoid repeating facts. Joins are the other half of that bargain.

## 15.2 INNER JOIN

An inner join keeps only the rows that have a **match on both sides**.

```sql
SELECT o.order_id,
       c.name AS customer,
       o.order_date
FROM orders o
INNER JOIN customers c ON c.customer_id = o.customer_id
ORDER BY o.order_id
LIMIT 5;
```

| order_id | customer | order_date |
|---|---|---|
| 101 | Aisha Khan | 2026-04-01 |
| 102 | Ravi Menon | 2026-04-01 |
| 103 | Aisha Khan | 2026-04-02 |
| 104 | Sara Lee | 2026-04-02 |
| 105 | Dev Patel | 2026-04-03 |

*5 rows*

Read it left to right: take each order, find the customer whose ID equals the order’s `customer_id`, and put them side by side. `o` and `c` are **table aliases**: short names that keep the query readable. `INNER` is optional; plain `JOIN` means inner join.

### Joining more than two tables

Chain joins to walk the chain of keys. A full receipt for the first three orders:

```sql
SELECT o.order_id,
       c.name                    AS customer,
       p.name                    AS product,
       oi.quantity,
       oi.quantity * p.price     AS line_total
FROM orders o
JOIN customers   c  ON c.customer_id = o.customer_id
JOIN order_items oi ON oi.order_id   = o.order_id
JOIN products    p  ON p.product_id  = oi.product_id
WHERE o.order_id <= 103
ORDER BY o.order_id, p.name;
```

| order_id | customer | product | quantity | line_total |
|---|---|---|---|---|
| 101 | Aisha Khan | Blueberry Muffin | 1 | 110 |
| 101 | Aisha Khan | Cappuccino | 2 | 320 |
| 102 | Ravi Menon | Butter Croissant | 1 | 130 |
| 102 | Ravi Menon | Espresso | 1 | 120 |
| 103 | Aisha Khan | Cold Brew | 1 | 190 |
| 103 | Aisha Khan | Veg Sandwich | 1 | 180 |

*6 rows*

## 15.3 LEFT JOIN

A left join keeps **every row from the left table**, whether or not it has a match. Where there is no match, the right-hand columns are NULL.

```sql
SELECT c.name,
       o.order_id
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
ORDER BY c.customer_id, o.order_id
LIMIT 12;
```

| name | order_id |
|---|---|
| Aisha Khan | 101 |
| Aisha Khan | 103 |
| Aisha Khan | 106 |
| Aisha Khan | 111 |
| Ravi Menon | 102 |
| Ravi Menon | 109 |
| Sara Lee | 104 |
| Sara Lee | 108 |
| Dev Patel | 105 |
| Meera Nair | 107 |
| Omar Sheikh | 110 |
| Tara Das | 112 |

*12 rows*

### The anti-join: finding what is missing

Left join, then keep only the rows where the right side came back empty:

```sql
SELECT c.name, c.city
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE o.order_id IS NULL;
```

| name | city |
|---|---|
| Kabir Rao | Bengaluru |

*1 row*

This pattern answers every “which X have no Y?” question: customers without orders, products never sold, employees without reviews.

## 15.4 RIGHT and FULL joins

A **right join** keeps every row from the right table; a **full join** keeps every row from both. The clearest way to see all four joins is with two tiny lists. Imagine `viewers` are people who looked at the menu app, and `buyers` are people who ordered:

```sql
WITH viewers AS (SELECT 1 AS id, 'Aisha' AS name UNION ALL SELECT 2, 'Ravi' UNION ALL SELECT 3, 'Sara'),
     buyers  AS (SELECT 2 AS id, 'Ravi'  AS name UNION ALL SELECT 3, 'Sara' UNION ALL SELECT 4, 'Dev')
SELECT v.name AS viewer, b.name AS buyer
FROM viewers v
INNER JOIN buyers b ON b.id = v.id;
```

| viewer | buyer |
|---|---|
| Ravi | Ravi |
| Sara | Sara |

*2 rows*

Only people in both lists: Ravi and Sara.

```sql
WITH viewers AS (SELECT 1 AS id, 'Aisha' AS name UNION ALL SELECT 2, 'Ravi' UNION ALL SELECT 3, 'Sara'),
     buyers  AS (SELECT 2 AS id, 'Ravi'  AS name UNION ALL SELECT 3, 'Sara' UNION ALL SELECT 4, 'Dev')
SELECT v.name AS viewer, b.name AS buyer
FROM viewers v
LEFT JOIN buyers b ON b.id = v.id;
```

| viewer | buyer |
|---|---|
| Aisha | NULL |
| Ravi | Ravi |
| Sara | Sara |

*3 rows*

All viewers; Aisha has no buyer match, so NULL.

```sql
WITH viewers AS (SELECT 1 AS id, 'Aisha' AS name UNION ALL SELECT 2, 'Ravi' UNION ALL SELECT 3, 'Sara'),
     buyers  AS (SELECT 2 AS id, 'Ravi'  AS name UNION ALL SELECT 3, 'Sara' UNION ALL SELECT 4, 'Dev')
SELECT v.name AS viewer, b.name AS buyer
FROM viewers v
RIGHT JOIN buyers b ON b.id = v.id;
```

| viewer | buyer |
|---|---|
| Ravi | Ravi |
| Sara | Sara |
| NULL | Dev |

*3 rows*

All buyers; Dev has no viewer match.

```sql
WITH viewers AS (SELECT 1 AS id, 'Aisha' AS name UNION ALL SELECT 2, 'Ravi' UNION ALL SELECT 3, 'Sara'),
     buyers  AS (SELECT 2 AS id, 'Ravi'  AS name UNION ALL SELECT 3, 'Sara' UNION ALL SELECT 4, 'Dev')
SELECT v.name AS viewer, b.name AS buyer
FROM viewers v
FULL OUTER JOIN buyers b ON b.id = v.id;
```

| viewer | buyer |
|---|---|
| Aisha | NULL |
| Ravi | Ravi |
| Sara | Sara |
| NULL | Dev |

*4 rows*

Everyone from both sides, matched where possible.

| Join | Keeps |
|---|---|
| INNER | rows that match on both sides |
| LEFT | all left rows, plus matches |
| RIGHT | all right rows, plus matches |
| FULL OUTER | all rows from both sides |

> **DIALECT: RIGHT and FULL** MySQL has no `FULL OUTER JOIN`; emulate it with `LEFT JOIN ... UNION ... RIGHT JOIN`. SQLite supports RIGHT and FULL joins only from version 3.39 onward. In practice, most analysts swap table order and use LEFT JOIN instead of RIGHT.

## 15.5 CROSS JOIN: every combination

A cross join pairs **every** row of one table with **every** row of another: no condition.

```sql
SELECT o.outlet, r.role
FROM (SELECT DISTINCT outlet FROM staff WHERE outlet <> 'HQ') o
CROSS JOIN (SELECT DISTINCT role FROM staff WHERE role IN ('Barista', 'Baker')) r
ORDER BY o.outlet, r.role;
```

| outlet | role |
|---|---|
| Mumbai | Baker |
| Mumbai | Barista |
| Pune | Baker |
| Pune | Barista |

*4 rows*

Two outlets times two roles gives four combinations. Cross joins build grids (every date times every product) that you then LEFT JOIN real data onto, to spot gaps.

> **WARN: The accidental cross join** Forget the `ON` condition and many databases silently return every combination. Joining two eight-row tables without a condition produces 64 rows. Always check the row count after a join.

```sql
SELECT COUNT(*) AS accidental_rows
FROM customers, products;
```

| accidental_rows |
|---|
| 64 |

*1 row*

## 15.6 SELF JOIN: a table joined to itself

Employees and their managers live in the same table: each row’s `manager_id` points at another row’s `staff_id`. Give the table two aliases and join it to itself:

```sql
SELECT e.name AS employee,
       e.role,
       m.name AS manager
FROM staff e
LEFT JOIN staff m ON m.staff_id = e.manager_id
ORDER BY e.staff_id;
```

| employee | role | manager |
|---|---|---|
| Kavya Iyer | Owner | NULL |
| Nikhil Joshi | Manager | Kavya Iyer |
| Farah Ali | Manager | Kavya Iyer |
| Rohan Gupta | Barista | Nikhil Joshi |
| Isha Verma | Barista | Nikhil Joshi |
| Zoya Khan | Barista | Farah Ali |
| Arjun Mehta | Cashier | Farah Ali |
| Neha Kulkarni | Cashier | Nikhil Joshi |
| Sameer Bhat | Baker | Nikhil Joshi |
| Lata Pillai | Baker | Farah Ali |

*10 rows*

LEFT JOIN keeps the owner, who has no manager. Self joins also find **pairs**: people with the same outlet and role. The condition `s1.staff_id < s2.staff_id` prevents pairing someone with themselves and stops each pair appearing twice:

```sql
SELECT s1.name AS person_one, s2.name AS person_two, s1.outlet, s1.role
FROM staff s1
JOIN staff s2
  ON s1.outlet = s2.outlet
 AND s1.role   = s2.role
 AND s1.staff_id < s2.staff_id;
```

| person_one | person_two | outlet | role |
|---|---|---|---|
| Rohan Gupta | Isha Verma | Pune | Barista |

*1 row*

## 15.7 Joins with aggregation

Revenue per customer: join all four tables, then group:

```sql
SELECT c.name,
       COUNT(DISTINCT o.order_id)  AS orders,
       SUM(oi.quantity * p.price)  AS revenue
FROM customers c
JOIN orders o       ON o.customer_id = c.customer_id
JOIN order_items oi ON oi.order_id   = o.order_id
JOIN products p     ON p.product_id  = oi.product_id
GROUP BY c.customer_id, c.name
ORDER BY revenue DESC;
```

| name | orders | revenue |
|---|---|---|
| Aisha Khan | 4 | 1600 |
| Sara Lee | 2 | 670 |
| Ravi Menon | 2 | 630 |
| Tara Das | 1 | 390 |
| Meera Nair | 1 | 360 |
| Dev Patel | 1 | 340 |
| Omar Sheikh | 1 | 270 |

*7 rows*

This answers Kavya’s Monday question from Chapter 1: Aisha Khan is the top customer. To see **what** she buys, filter to her and group by product:

```sql
SELECT p.name AS product, SUM(oi.quantity) AS units
FROM orders o
JOIN order_items oi ON oi.order_id  = o.order_id
JOIN products p     ON p.product_id = oi.product_id
WHERE o.customer_id = 1
GROUP BY p.name
ORDER BY units DESC, p.name;
```

| product | units |
|---|---|
| Cappuccino | 4 |
| Blueberry Muffin | 2 |
| Espresso | 2 |
| Butter Croissant | 1 |
| Cold Brew | 1 |
| Veg Sandwich | 1 |

*6 rows*

## 15.8 Two classic traps

### Trap 1: fan-out

Joining a “one” table to a “many” table repeats the “one” side. Counting after the join counts the repeats:

```sql
SELECT COUNT(*)                 AS rows_after_join,
       COUNT(DISTINCT o.order_id) AS real_orders
FROM orders o
JOIN order_items oi ON oi.order_id = o.order_id;
```

| rows_after_join | real_orders |
|---|---|
| 24 | 12 |

*1 row*

Twenty-four rows came back from twelve orders, because each order repeats once per order line. Use `COUNT(DISTINCT ...)`, or aggregate before you join.

### Trap 2: ON versus WHERE in a LEFT JOIN

A condition in `ON` decides **which matches count**; a condition in `WHERE` filters the **final** rows, including the NULL ones the left join added. Moving a right-table filter to WHERE quietly turns a LEFT JOIN into an inner join.

```sql
SELECT c.name, COUNT(o.order_id) AS orders_since_apr_5
FROM customers c
LEFT JOIN orders o
       ON o.customer_id = c.customer_id
      AND o.order_date >= '2026-04-05'
GROUP BY c.customer_id, c.name
ORDER BY c.customer_id;
```

| name | orders_since_apr_5 |
|---|---|
| Aisha Khan | 1 |
| Ravi Menon | 1 |
| Sara Lee | 1 |
| Dev Patel | 0 |
| Meera Nair | 0 |
| Omar Sheikh | 1 |
| Tara Das | 1 |
| Kabir Rao | 0 |

*8 rows*

All eight customers appear, some with 0. Now the same filter in WHERE:

```sql
SELECT c.name, COUNT(o.order_id) AS orders_since_apr_5
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE o.order_date >= '2026-04-05'
GROUP BY c.customer_id, c.name
ORDER BY c.customer_id;
```

| name | orders_since_apr_5 |
|---|---|
| Aisha Khan | 1 |
| Ravi Menon | 1 |
| Sara Lee | 1 |
| Omar Sheikh | 1 |
| Tara Das | 1 |

*5 rows*

Customers with no recent orders vanished, because their NULL `order_date` fails the WHERE test.

## 15.9 Shortcut syntax

`USING (column)` replaces `ON a.column = b.column` when both tables use the same column name:

```sql
SELECT order_id, customer_id, name
FROM orders
JOIN customers USING (customer_id)
WHERE order_id <= 103;
```

| order_id | customer_id | name |
|---|---|---|
| 101 | 1 | Aisha Khan |
| 102 | 2 | Ravi Menon |
| 103 | 1 | Aisha Khan |

*3 rows*

`USING` works in SQLite, PostgreSQL and MySQL but not in SQL Server. Avoid `NATURAL JOIN`: it joins on every shared column name automatically, and adding a column to either table can change the query silently.

## 15.10 Choosing the right join

1. Need only rows that match on both sides? **INNER JOIN**.
2. Need to keep every row from one table regardless? **LEFT JOIN** (put that table on the left).
3. Need rows that have **no** match? **LEFT JOIN ... WHERE right.key IS NULL**.
4. Table related to itself? **SELF JOIN** with two aliases.
5. Need every combination? **CROSS JOIN**.

## 15.11 Common mistakes

- **Missing or wrong ON condition,** causing a cross join or wrong matches.
- **Filtering the right table in WHERE** after a LEFT JOIN.
- **Counting after a one-to-many join** without DISTINCT (fan-out).
- **Joining on non-unique columns** and multiplying rows.
- **Ambiguous column names.** If both tables have `name`, qualify it (`c.name`).
- **Using SELECT * on joins,** which returns duplicate column names.

## 15.12 Interview corner

> **INTERVIEW: Q1. What is the difference between INNER JOIN and LEFT JOIN?** INNER JOIN returns only rows with a match in both tables. LEFT JOIN returns all rows from the left table, with NULLs for the right-side columns when there is no match.

> **INTERVIEW: Q2. How do you find rows in one table that have no match in another?** LEFT JOIN and filter WHERE right_table.key IS NULL, or use NOT EXISTS.

> **INTERVIEW: Q3. What is a self join and when would you use it?** Joining a table to itself via two aliases, used for hierarchies such as employee and manager, or for comparing rows within the same table.

> **INTERVIEW: Q4. What is the difference between ON and WHERE in a LEFT JOIN?** ON controls which rows match; WHERE filters the joined result and can eliminate the NULL-extended rows, turning the LEFT JOIN into an INNER JOIN.

> **INTERVIEW: Q5. What is a CROSS JOIN?** A join with no condition that returns every combination of rows from both tables (Cartesian product).

> **INTERVIEW: Q6. Your join returns more rows than expected. Why?** Likely a one-to-many relationship (fan-out) or a non-unique join key. Check key uniqueness and use DISTINCT or pre-aggregation as appropriate.

## 15.13 Mini-lab

1. List every order with the customer’s name and city, for orders 104 to 106.
2. List customers who have **never** placed an order.
3. For each staff member show their manager’s name; who has the **most** direct reports?
4. Revenue per city (join customers, orders, order_items, products).
5. List orders that have **no** feedback.
6. Products that were **never** ordered (expect none: explain why).

### Answer key

```sql
SELECT o.order_id, c.name, c.city
FROM orders o
JOIN customers c ON c.customer_id = o.customer_id
WHERE o.order_id BETWEEN 104 AND 106
ORDER BY o.order_id;
```

| order_id | name | city |
|---|---|---|
| 104 | Sara Lee | Pune |
| 105 | Dev Patel | Bengaluru |
| 106 | Aisha Khan | Pune |

*3 rows*

```sql
SELECT c.name
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE o.order_id IS NULL;
```

| name |
|---|
| Kabir Rao |

*1 row*

```sql
SELECT m.name AS manager, COUNT(*) AS direct_reports
FROM staff e
JOIN staff m ON m.staff_id = e.manager_id
GROUP BY m.staff_id, m.name
ORDER BY direct_reports DESC;
```

| manager | direct_reports |
|---|---|
| Nikhil Joshi | 4 |
| Farah Ali | 3 |
| Kavya Iyer | 2 |

*3 rows*

```sql
SELECT c.city, SUM(oi.quantity * p.price) AS revenue
FROM customers c
JOIN orders o       ON o.customer_id = c.customer_id
JOIN order_items oi ON oi.order_id   = o.order_id
JOIN products p     ON p.product_id  = oi.product_id
GROUP BY c.city
ORDER BY revenue DESC;
```

| city | revenue |
|---|---|
| Pune | 2660 |
| Mumbai | 990 |
| Bengaluru | 340 |
| Delhi | 270 |

*4 rows*

```sql
SELECT o.order_id
FROM orders o
LEFT JOIN feedback f ON f.order_id = o.order_id
WHERE f.feedback_id IS NULL;
```

| order_id |
|---|
| 106 |
| 109 |
| 112 |

*3 rows*

```sql
SELECT p.name
FROM products p
LEFT JOIN order_items oi ON oi.product_id = p.product_id
WHERE oi.order_id IS NULL;
```

| name |
|---|

*0 rows*

> **TIP: Exercise 6** Every product appears on at least one order line in this sample, so the anti-join is empty. An empty result is still a valid answer: it tells you the data is clean.

## 15.14 Recap

- A join matches rows across tables using a key; use table aliases to keep it readable.
- INNER keeps matches only; LEFT keeps all left rows; RIGHT keeps all right rows; FULL keeps everything.
- LEFT JOIN + `WHERE right.key IS NULL` finds rows with no match.
- CROSS JOIN produces every combination; a missing ON produces one by accident.
- A self join (two aliases) handles hierarchies and pair comparisons.
- Watch for fan-out when counting after one-to-many joins.
- In a LEFT JOIN, put right-table conditions in ON, not WHERE.

**Up next, Part 3:** Advanced SQL, beginning with subqueries.


---

# Part 3: Advanced SQL

meta: Advanced | 9 chapters | Part 3 | Structure, performance and reliability

Part 3 covers the tools of professional SQL: queries inside queries, named steps, window functions, saved views, in-database logic, indexes, tuning and the guarantees that keep data trustworthy.


---

# Chapter 16: Subqueries

meta: Advanced | 17 min | Part 3 | Queries inside queries

## 16.1 A query inside a query

> **STORY: Back at the café** Kavya asks: “Which products are priced above our average?” To answer, the database must first find the average, then compare every product with it. A **subquery** is a complete `SELECT` placed inside another query, in parentheses. The inner query runs, and its answer feeds the outer one.

```sql
SELECT name, price
FROM products
WHERE price > (SELECT AVG(price) FROM products)
ORDER BY price DESC;
```

| name | price |
|---|---|
| Cold Brew | 190 |
| Veg Sandwich | 180 |
| Cappuccino | 160 |

*3 rows*

The inner query returns one number (135). The outer query then keeps products priced above it. Subqueries let you ask a question that depends on the answer to another question.

## 16.2 Four places a subquery can live

| Where | What it returns | Example use |
|---|---|---|
| `WHERE x > (...)` | a single value (scalar) | compare with an average |
| `WHERE x IN (...)` | a list of values | match against a set |
| `FROM (...) alias` | a whole table | aggregate an aggregate |
| `SELECT (...)` | a single value per row | a lookup column |

## 16.3 Scalar subqueries

A scalar subquery returns exactly **one row and one column**. Use it anywhere a single value fits, including the `SELECT` list:

```sql
SELECT name,
       price,
       price - (SELECT AVG(price) FROM products) AS versus_average
FROM products
ORDER BY versus_average DESC;
```

| name | price | versus_average |
|---|---|---|
| Cold Brew | 190 | 55.0 |
| Veg Sandwich | 180 | 45.0 |
| Cappuccino | 160 | 25.0 |
| Butter Croissant | 130 | -5.0 |
| Espresso | 120 | -15.0 |
| Blueberry Muffin | 110 | -25.0 |
| Green Tea | 100 | -35.0 |
| Masala Chai | 90 | -45.0 |

*8 rows*

> **WARN: More than one row** If a “scalar” subquery returns several rows, PostgreSQL and SQL Server raise an error. SQLite quietly uses the first row, which hides bugs. Make sure your scalar subquery can only produce one row (use an aggregate, or `LIMIT 1` with a clear `ORDER BY`).

## 16.4 Subqueries with IN

When the inner query returns a list, use `IN`. Which customers have ever ordered a coffee?

```sql
SELECT name
FROM customers
WHERE customer_id IN (
        SELECT o.customer_id
        FROM orders o
        JOIN order_items oi ON oi.order_id  = o.order_id
        JOIN products p     ON p.product_id = oi.product_id
        WHERE p.category = 'Coffee')
ORDER BY name;
```

| name |
|---|
| Aisha Khan |
| Dev Patel |
| Ravi Menon |
| Sara Lee |
| Tara Das |

*5 rows*

## 16.5 EXISTS and NOT EXISTS

`EXISTS` asks “does the inner query return at least one row?” It stops at the first match, and it ignores what the inner `SELECT` lists (by convention people write `SELECT 1`).

```sql
SELECT c.name
FROM customers c
WHERE EXISTS (SELECT 1
              FROM orders o
              JOIN feedback f ON f.order_id = o.order_id
              WHERE o.customer_id = c.customer_id);
```

| name |
|---|
| Aisha Khan |
| Ravi Menon |
| Sara Lee |
| Dev Patel |
| Meera Nair |
| Omar Sheikh |

*6 rows*

Customers who left feedback on at least one order. `NOT EXISTS` finds customers with **no** orders, and it is the safe replacement for `NOT IN` when NULLs are possible (Chapter 7):

```sql
SELECT c.name
FROM customers c
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id);
```

| name |
|---|
| Kabir Rao |

*1 row*

## 16.6 Correlated subqueries

A **correlated** subquery refers to a column of the outer query, so it is re-evaluated for each outer row. Which staff earn more than the average of **their own outlet**?

```sql
SELECT s.name, s.outlet, s.salary
FROM staff s
WHERE s.salary > (SELECT AVG(salary)
                  FROM staff
                  WHERE outlet = s.outlet)
ORDER BY s.outlet, s.name;
```

| name | outlet | salary |
|---|---|---|
| Farah Ali | Mumbai | 62000 |
| Nikhil Joshi | Pune | 65000 |

*2 rows*

The inner query uses `s.outlet` from the outer row, so “average” means something different for each person. Correlated subqueries are expressive, but they can be slow on large tables; a join or window function (Chapter 18) is often faster.

A correlated subquery in the `SELECT` list works as a per-row lookup:

```sql
SELECT c.name,
       (SELECT COUNT(*) FROM orders o WHERE o.customer_id = c.customer_id) AS orders
FROM customers c
ORDER BY orders DESC, c.name;
```

| name | orders |
|---|---|
| Aisha Khan | 4 |
| Ravi Menon | 2 |
| Sara Lee | 2 |
| Dev Patel | 1 |
| Meera Nair | 1 |
| Omar Sheikh | 1 |
| Tara Das | 1 |
| Kabir Rao | 0 |

*8 rows*

## 16.7 Subqueries in FROM: aggregate an aggregate

A subquery in `FROM` is a **derived table**. It lets you aggregate in two steps, such as “average order value”: first total each order, then average those totals.

```sql
SELECT COUNT(*)                AS orders,
       ROUND(AVG(total), 1)    AS average_order_value,
       MAX(total)              AS biggest_order
FROM (SELECT o.order_id,
             SUM(oi.quantity * p.price) AS total
      FROM orders o
      JOIN order_items oi ON oi.order_id  = o.order_id
      JOIN products p     ON p.product_id = oi.product_id
      GROUP BY o.order_id) AS order_totals;
```

| orders | average_order_value | biggest_order |
|---|---|---|
| 12 | 355.0 | 450 |

*1 row*

A derived table **must have an alias** in most databases (here `order_totals`). You cannot average `SUM(...)` directly in one level, because SQL does not allow an aggregate inside another aggregate.

## 16.8 Subquery or join?

Many questions can be solved either way. Customers who ordered coffee, as a join:

```sql
SELECT DISTINCT c.name
FROM customers c
JOIN orders o       ON o.customer_id = c.customer_id
JOIN order_items oi ON oi.order_id   = o.order_id
JOIN products p     ON p.product_id  = oi.product_id
WHERE p.category = 'Coffee'
ORDER BY c.name;
```

| name |
|---|
| Aisha Khan |
| Dev Patel |
| Ravi Menon |
| Sara Lee |
| Tara Das |

*5 rows*

Same answer as section 16.4. Prefer joins when you need columns from both tables; prefer `EXISTS` / `IN` when you only need to *test* for a match and want to avoid duplicate rows. Modern optimisers often turn one form into the other, so choose for clarity first.

## 16.9 Common mistakes

- **NOT IN with a NULL in the subquery** returns nothing: use `NOT EXISTS`.
- **A scalar subquery that returns several rows.**
- **Forgetting the alias** on a derived table.
- **Unqualified column names in a correlated subquery,** so the inner table shadows the outer one. Qualify with aliases.
- **Using a correlated subquery where a join or window function would be simpler and faster.**
- **Deep nesting.** More than two levels is a sign to switch to CTEs (next chapter).

## 16.10 Interview corner

> **INTERVIEW: Q1. What is a correlated subquery?** A subquery that references columns from the outer query, so it is evaluated once per outer row rather than once overall.

> **INTERVIEW: Q2. IN versus EXISTS: when would you use each?** IN compares a value to a list from the subquery; EXISTS tests whether any row exists and can stop early. EXISTS is safer with NULLs (especially NOT EXISTS) and often faster for large inner results.

> **INTERVIEW: Q3. How do you find employees who earn more than their department average?** A correlated subquery comparing salary with the average for the same department, or a window function: AVG(salary) OVER (PARTITION BY dept).

> **INTERVIEW: Q4. Why does a derived table need an alias?** Most databases require every table expression in FROM to have a name so columns can be referenced unambiguously.

## 16.11 Mini-lab

1. List products priced above the average price of their own **category**.
2. List staff earning more than the **average salary of all staff**.
3. List customers who have **not** left any feedback (use NOT EXISTS).
4. Show the highest order total and the order that produced it.
5. For each outlet show how many staff earn more than 28000, using a subquery in FROM.

### Answer key

```sql
SELECT p.name, p.category, p.price
FROM products p
WHERE p.price > (SELECT AVG(price) FROM products WHERE category = p.category)
ORDER BY p.category, p.name;
```

| name | category | price |
|---|---|---|
| Butter Croissant | Bakery | 130 |
| Cappuccino | Coffee | 160 |
| Cold Brew | Coffee | 190 |
| Green Tea | Tea | 100 |

*4 rows*

```sql
SELECT name, salary
FROM staff
WHERE salary > (SELECT AVG(salary) FROM staff)
ORDER BY salary DESC;
```

| name | salary |
|---|---|
| Kavya Iyer | 120000 |
| Nikhil Joshi | 65000 |
| Farah Ali | 62000 |

*3 rows*

```sql
SELECT c.name
FROM customers c
WHERE NOT EXISTS (SELECT 1
                  FROM orders o
                  JOIN feedback f ON f.order_id = o.order_id
                  WHERE o.customer_id = c.customer_id);
```

| name |
|---|
| Tara Das |
| Kabir Rao |

*2 rows*

```sql
SELECT t.order_id, t.total
FROM (SELECT o.order_id, SUM(oi.quantity * p.price) AS total
      FROM orders o
      JOIN order_items oi ON oi.order_id = o.order_id
      JOIN products p ON p.product_id = oi.product_id
      GROUP BY o.order_id) t
WHERE t.total = (SELECT MAX(total)
                 FROM (SELECT SUM(oi.quantity * p.price) AS total
                       FROM order_items oi
                       JOIN products p ON p.product_id = oi.product_id
                       GROUP BY oi.order_id));
```

| order_id | total |
|---|---|
| 111 | 450 |

*1 row*

```sql
SELECT outlet, COUNT(*) AS well_paid
FROM (SELECT outlet, salary FROM staff WHERE salary > 28000) AS above
GROUP BY outlet
ORDER BY outlet;
```

| outlet | well_paid |
|---|---|
| HQ | 1 |
| Mumbai | 3 |
| Pune | 3 |

*3 rows*

> **TIP: Exercise 4** Notice how heavy that answer is. The next chapter, CTEs, lets you name the “order totals” step once and reuse it.

## 16.12 Recap

- A subquery is a `SELECT` inside parentheses; the inner result feeds the outer query.
- Scalar (one value), list (`IN`), derived table (`FROM`) and per-row (`SELECT`) forms.
- `EXISTS` / `NOT EXISTS` test for matches and are safe with NULLs.
- Correlated subqueries refer to the outer row; use them with care on big tables.
- Derived tables need aliases; they let you aggregate an aggregate.
- Deeply nested subqueries are better written as CTEs.

**Up next, Chapter 17:** Common Table Expressions.


---

# Chapter 17: Common Table Expressions (CTEs)

meta: Advanced | 15 min | Part 3 | Naming query steps so SQL reads top to bottom

## 17.1 Why CTEs

> **STORY: Back at the café** In the last chapter we needed “order totals” twice, and the query turned into nested brackets. A **common table expression** (CTE) gives a subquery a name, defined at the top with `WITH`, so you can read the query like a recipe: step one, step two, final answer.

```sql
WITH order_totals AS (
    SELECT o.order_id,
           o.customer_id,
           SUM(oi.quantity * p.price) AS total
    FROM orders o
    JOIN order_items oi ON oi.order_id  = o.order_id
    JOIN products p     ON p.product_id = oi.product_id
    GROUP BY o.order_id, o.customer_id
)
SELECT order_id, customer_id, total
FROM order_totals
ORDER BY total DESC
LIMIT 3;
```

| order_id | customer_id | total |
|---|---|---|
| 111 | 1 | 450 |
| 101 | 1 | 430 |
| 104 | 3 | 400 |

*3 rows*

`order_totals` exists only for this one statement. It behaves like a temporary table you can select from.

## 17.2 Reusing a CTE

The big advantage over a subquery: name it once, use it as often as you like. Orders above the average order value:

```sql
WITH order_totals AS (
    SELECT o.order_id, SUM(oi.quantity * p.price) AS total
    FROM orders o
    JOIN order_items oi ON oi.order_id  = o.order_id
    JOIN products p     ON p.product_id = oi.product_id
    GROUP BY o.order_id
)
SELECT order_id, total
FROM order_totals
WHERE total > (SELECT AVG(total) FROM order_totals)
ORDER BY total DESC;
```

| order_id | total |
|---|---|
| 111 | 450 |
| 101 | 430 |
| 104 | 400 |
| 112 | 390 |
| 109 | 380 |
| 103 | 370 |
| 107 | 360 |

*7 rows*

## 17.3 Chaining several CTEs

Separate CTEs with commas; later ones can use earlier ones. Each customer’s share of total revenue, in three steps:

```sql
WITH order_totals AS (
    SELECT o.order_id, o.customer_id, SUM(oi.quantity * p.price) AS total
    FROM orders o
    JOIN order_items oi ON oi.order_id  = o.order_id
    JOIN products p     ON p.product_id = oi.product_id
    GROUP BY o.order_id, o.customer_id
),
customer_revenue AS (
    SELECT customer_id, SUM(total) AS revenue
    FROM order_totals
    GROUP BY customer_id
),
overall AS (
    SELECT SUM(revenue) AS grand_total FROM customer_revenue
)
SELECT c.name,
       cr.revenue,
       ROUND(100.0 * cr.revenue / o.grand_total, 1) AS percent_of_revenue
FROM customer_revenue cr
JOIN customers c ON c.customer_id = cr.customer_id
CROSS JOIN overall o
ORDER BY cr.revenue DESC;
```

| name | revenue | percent_of_revenue |
|---|---|---|
| Aisha Khan | 1600 | 37.6 |
| Sara Lee | 670 | 15.7 |
| Ravi Menon | 630 | 14.8 |
| Tara Das | 390 | 9.2 |
| Meera Nair | 360 | 8.5 |
| Dev Patel | 340 | 8.0 |
| Omar Sheikh | 270 | 6.3 |

*7 rows*

Read it from the top: totals per order, then revenue per customer, then the grand total, then the final report. Each step can be tested on its own by temporarily selecting from it.

## 17.4 CTE, subquery, temp table or view?

| Tool | Lives for | Reusable in the same query? | Best for |
|---|---|---|---|
| Subquery | one place in one query | no | a quick one-off test |
| CTE | one statement | yes | readable multi-step logic |
| Temp table | your session | yes, across statements | big intermediate results you reuse |
| View | permanently (a saved query) | yes, by anyone | shared definitions (Chapter 19) |

> **NOTE: Not a performance feature** A CTE is mainly about readability. Some databases inline it like a subquery; others may compute it once and store the result (PostgreSQL before version 12 always did; you can control it with `MATERIALIZED` / `NOT MATERIALIZED`). Do not assume a CTE is faster or slower: measure.

## 17.5 Recursive CTEs

A **recursive** CTE refers to itself. It starts with a base query, then repeatedly joins the previous round’s rows to the table until no new rows appear. It is how SQL walks hierarchies (org charts, categories, folders) and generates series.

### Walking an org chart

Start at the owner (no manager), then repeatedly add everyone who reports to someone already included:

```sql
WITH RECURSIVE chain(staff_id, name, depth, path) AS (
    SELECT staff_id, name, 0, name
    FROM staff
    WHERE manager_id IS NULL
  UNION ALL
    SELECT s.staff_id, s.name, c.depth + 1, c.path || ' > ' || s.name
    FROM staff s
    JOIN chain c ON s.manager_id = c.staff_id
)
SELECT SUBSTR('        ', 1, depth * 2) || name AS org_chart,
       depth,
       path
FROM chain
ORDER BY path;
```

| org_chart | depth | path |
|---|---|---|
| Kavya Iyer | 0 | Kavya Iyer |
|   Farah Ali | 1 | Kavya Iyer > Farah Ali |
|     Arjun Mehta | 2 | Kavya Iyer > Farah Ali > Arjun Mehta |
|     Lata Pillai | 2 | Kavya Iyer > Farah Ali > Lata Pillai |
|     Zoya Khan | 2 | Kavya Iyer > Farah Ali > Zoya Khan |
|   Nikhil Joshi | 1 | Kavya Iyer > Nikhil Joshi |
|     Isha Verma | 2 | Kavya Iyer > Nikhil Joshi > Isha Verma |
|     Neha Kulkarni | 2 | Kavya Iyer > Nikhil Joshi > Neha Kulkarni |
|     Rohan Gupta | 2 | Kavya Iyer > Nikhil Joshi > Rohan Gupta |
|     Sameer Bhat | 2 | Kavya Iyer > Nikhil Joshi > Sameer Bhat |

*10 rows*

The base query is the owner (depth 0). Each pass adds the next layer down (depth 1: managers, depth 2: their teams). Sorting on `path` keeps each team under its manager.

### Generating a series of dates

Recursive CTEs can create rows from nothing, which is perfect for filling gaps. Orders per day for 1 to 9 April, including days with no orders at all:

```sql
WITH RECURSIVE days(d) AS (
    SELECT '2026-04-01'
  UNION ALL
    SELECT date(d, '+1 day') FROM days WHERE d < '2026-04-09'
)
SELECT days.d AS day,
       COUNT(o.order_id) AS orders
FROM days
LEFT JOIN orders o ON o.order_date = days.d
GROUP BY days.d
ORDER BY days.d;
```

| day | orders |
|---|---|
| 2026-04-01 | 2 |
| 2026-04-02 | 2 |
| 2026-04-03 | 1 |
| 2026-04-04 | 2 |
| 2026-04-05 | 2 |
| 2026-04-06 | 2 |
| 2026-04-07 | 1 |
| 2026-04-08 | 0 |
| 2026-04-09 | 0 |

*9 rows*

Without the generated calendar, 8 and 9 April would be missing from a plain `GROUP BY order_date`, and the chart would hide the quiet days.

> **WARN: Always give it a stopping point** A recursive CTE with no end condition runs forever (or until the database stops it). Here the `WHERE d < '2026-04-09'` guards the loop. Databases also offer a safety limit, such as `MAXRECURSION` in SQL Server.

> **DIALECT: RECURSIVE keyword** PostgreSQL, MySQL 8+ and SQLite require `WITH RECURSIVE`. SQL Server and Oracle write plain `WITH` and detect the recursion. Very old MySQL (before 8.0) has no CTEs at all.

## 17.6 CTEs for cleaning and readability

Pull a messy expression into a CTE once, then use clean column names:

```sql
WITH contacts AS (
    SELECT customer_id,
           LOWER(email) AS email,
           SUBSTR(LOWER(email), INSTR(email, '@') + 1) AS domain
    FROM customer_contacts
    WHERE email IS NOT NULL
)
SELECT domain, COUNT(*) AS customers
FROM contacts
GROUP BY domain
ORDER BY customers DESC, domain;
```

| domain | customers |
|---|---|
| gmail.com | 4 |
| company.in | 1 |
| outlook.com | 1 |
| yahoo.com | 1 |

*4 rows*

## 17.7 Common mistakes

- **Expecting a CTE to persist.** It disappears after the statement.
- **Forgetting the comma** between CTEs (only one `WITH`).
- **A recursive CTE with no stopping condition,** or one that never converges.
- **Assuming a CTE is automatically cached or faster.**
- **Referencing a CTE defined later.** Order matters: a CTE can only use earlier ones (or itself, if recursive).
- **Using `UNION` instead of `UNION ALL` in recursion** when you do not need de-duplication: it is slower.

## 17.8 Interview corner

> **INTERVIEW: Q1. What is a CTE and why use one?** A named temporary result defined with WITH, valid for one statement. It makes complex queries readable, lets you reuse a result within the query, and enables recursion.

> **INTERVIEW: Q2. CTE versus subquery versus temp table?** A subquery is inline and unnamed; a CTE is named and reusable within one statement; a temp table is physically stored for the session and can be indexed and reused across statements.

> **INTERVIEW: Q3. What are the parts of a recursive CTE?** An anchor (base) query, a recursive member that references the CTE itself, UNION ALL between them, and a termination condition (no new rows, or an explicit limit).

> **INTERVIEW: Q4. How would you list all employees under a given manager, at any depth?** A recursive CTE that starts at the manager and repeatedly joins staff.manager_id to the previous level’s staff_id.

## 17.9 Mini-lab

1. With a CTE, list the 3 customers with the highest revenue.
2. With a CTE, list products whose total units sold exceeds the average units sold per product.
3. Use a recursive CTE to produce the numbers 1 to 5.
4. List everyone in Nikhil Joshi’s reporting line (himself and his team) with a recursive CTE.
5. Show daily revenue for 1 to 9 April, with 0 for days without sales.

### Answer key

```sql
WITH revenue AS (
    SELECT o.customer_id, SUM(oi.quantity * p.price) AS total
    FROM orders o
    JOIN order_items oi ON oi.order_id = o.order_id
    JOIN products p ON p.product_id = oi.product_id
    GROUP BY o.customer_id
)
SELECT c.name, r.total
FROM revenue r
JOIN customers c ON c.customer_id = r.customer_id
ORDER BY r.total DESC
LIMIT 3;
```

| name | total |
|---|---|
| Aisha Khan | 1600 |
| Sara Lee | 670 |
| Ravi Menon | 630 |

*3 rows*

```sql
WITH units AS (
    SELECT p.name, SUM(oi.quantity) AS sold
    FROM order_items oi
    JOIN products p ON p.product_id = oi.product_id
    GROUP BY p.name
)
SELECT name, sold
FROM units
WHERE sold > (SELECT AVG(sold) FROM units)
ORDER BY sold DESC;
```

| name | sold |
|---|---|
| Cappuccino | 7 |
| Blueberry Muffin | 6 |
| Butter Croissant | 4 |
| Espresso | 4 |

*4 rows*

```sql
WITH RECURSIVE n(x) AS (
    SELECT 1
  UNION ALL
    SELECT x + 1 FROM n WHERE x < 5
)
SELECT x FROM n;
```

| x |
|---|
| 1 |
| 2 |
| 3 |
| 4 |
| 5 |

*5 rows*

```sql
WITH RECURSIVE team(staff_id, name, depth) AS (
    SELECT staff_id, name, 0 FROM staff WHERE name = 'Nikhil Joshi'
  UNION ALL
    SELECT s.staff_id, s.name, t.depth + 1
    FROM staff s
    JOIN team t ON s.manager_id = t.staff_id
)
SELECT name, depth FROM team ORDER BY depth, name;
```

| name | depth |
|---|---|
| Nikhil Joshi | 0 |
| Isha Verma | 1 |
| Neha Kulkarni | 1 |
| Rohan Gupta | 1 |
| Sameer Bhat | 1 |

*5 rows*

```sql
WITH RECURSIVE days(d) AS (
    SELECT '2026-04-01'
  UNION ALL
    SELECT date(d, '+1 day') FROM days WHERE d < '2026-04-09'
),
daily AS (
    SELECT o.order_date AS d, SUM(oi.quantity * p.price) AS revenue
    FROM orders o
    JOIN order_items oi ON oi.order_id = o.order_id
    JOIN products p ON p.product_id = oi.product_id
    GROUP BY o.order_date
)
SELECT days.d, COALESCE(daily.revenue, 0) AS revenue
FROM days
LEFT JOIN daily ON daily.d = days.d
ORDER BY days.d;
```

| d | revenue |
|---|---|
| 2026-04-01 | 680 |
| 2026-04-02 | 770 |
| 2026-04-03 | 340 |
| 2026-04-04 | 710 |
| 2026-04-05 | 650 |
| 2026-04-06 | 720 |
| 2026-04-07 | 390 |
| 2026-04-08 | 0 |
| 2026-04-09 | 0 |

*9 rows*

## 17.10 Recap

- `WITH name AS (...)` names a query step; later steps and the final query can use it.
- Chain several CTEs with commas; each can use the ones before it.
- A CTE lives for one statement; it is about readability, not guaranteed speed.
- Recursive CTEs (anchor + `UNION ALL` + recursive member) walk hierarchies and generate series.
- Always include a stopping condition in recursion.

**Up next, Chapter 18:** Window functions.


---

# Chapter 18: Window Functions

meta: Advanced | 25 min | Part 3 | Calculations across related rows without collapsing them

## 18.1 The problem GROUP BY cannot solve

> **STORY: Back at the café** Kavya wants each staff member’s salary **next to** the average for their outlet, and a ranking within the outlet. `GROUP BY` would collapse each outlet into one row and lose the individuals. A **window function** calculates across a set of related rows but keeps every row.

```sql
SELECT name,
       outlet,
       salary,
       AVG(salary) OVER (PARTITION BY outlet) AS outlet_average
FROM staff
ORDER BY outlet, salary DESC;
```

| name | outlet | salary | outlet_average |
|---|---|---|---|
| Kavya Iyer | HQ | 120000 | 120000.0 |
| Farah Ali | Mumbai | 62000 | 36500.0 |
| Lata Pillai | Mumbai | 31000 | 36500.0 |
| Zoya Khan | Mumbai | 29000 | 36500.0 |
| Arjun Mehta | Mumbai | 24000 | 36500.0 |
| Nikhil Joshi | Pune | 65000 | 35800.0 |
| Sameer Bhat | Pune | 32000 | 35800.0 |
| Isha Verma | Pune | 30000 | 35800.0 |
| Rohan Gupta | Pune | 28000 | 35800.0 |
| Neha Kulkarni | Pune | 24000 | 35800.0 |

*10 rows*

Every person is still there. The `OVER (...)` clause defines the **window**: the rows the function looks at. `PARTITION BY outlet` splits the rows into one window per outlet, like `GROUP BY`, but without merging them.

## 18.2 Anatomy of OVER

```sql
function(...) OVER (
    PARTITION BY  columns   -- which rows belong together (optional)
    ORDER BY      columns   -- order inside the window (needed for ranking, running totals)
    ROWS/RANGE    frame     -- which rows around the current one (optional)
)
```

- Leave out `PARTITION BY` and the whole result is one window.
- Leave out `ORDER BY` and the window has no defined order.

## 18.3 Ranking: ROW_NUMBER, RANK, DENSE_RANK

Three functions number rows within a window. They differ only in how they treat **ties**. Two cashiers earn the same Rs.24,000, and here we rank from the lowest salary up, so the tie sits at the start and the numbers after it show the difference:

```sql
SELECT name,
       salary,
       ROW_NUMBER() OVER (ORDER BY salary) AS row_number,
       RANK()       OVER (ORDER BY salary) AS rank,
       DENSE_RANK() OVER (ORDER BY salary) AS dense_rank
FROM staff
ORDER BY salary, name;
```

| name | salary | row_number | rank | dense_rank |
|---|---|---|---|---|
| Arjun Mehta | 24000 | 1 | 1 | 1 |
| Neha Kulkarni | 24000 | 2 | 1 | 1 |
| Rohan Gupta | 28000 | 3 | 3 | 2 |
| Zoya Khan | 29000 | 4 | 4 | 3 |
| Isha Verma | 30000 | 5 | 5 | 4 |
| Lata Pillai | 31000 | 6 | 6 | 5 |
| Sameer Bhat | 32000 | 7 | 7 | 6 |
| Farah Ali | 62000 | 8 | 8 | 7 |
| Nikhil Joshi | 65000 | 9 | 9 | 8 |
| Kavya Iyer | 120000 | 10 | 10 | 9 |

*10 rows*

| Function | Tie behaviour |
|---|---|
| `ROW_NUMBER` | always unique (ties broken arbitrarily unless you add a tie-breaker) |
| `RANK` | ties share a rank, then the next rank **skips** (1, 2, 2, 4) |
| `DENSE_RANK` | ties share a rank, **no gaps** (1, 2, 2, 3) |

### Top N per group

The classic use: the highest-paid person in each outlet. Number the rows within each outlet, then keep number 1. A window function cannot go in `WHERE`, so wrap it in a subquery or CTE:

```sql
SELECT name, outlet, salary
FROM staff
WHERE ROW_NUMBER() OVER (PARTITION BY outlet ORDER BY salary DESC) = 1;
```

*Error: misuse of window function ROW_NUMBER()*

```sql
SELECT name, outlet, salary
FROM (SELECT name, outlet, salary,
             ROW_NUMBER() OVER (PARTITION BY outlet ORDER BY salary DESC) AS rn
      FROM staff) ranked
WHERE rn = 1
ORDER BY outlet;
```

| name | outlet | salary |
|---|---|---|
| Kavya Iyer | HQ | 120000 |
| Farah Ali | Mumbai | 62000 |
| Nikhil Joshi | Pune | 65000 |

*3 rows*

> **TIP: Window functions run late** They are evaluated after `WHERE`, `GROUP BY` and `HAVING`, just before `SELECT` finishes. That is why you cannot filter on them directly and need a subquery or CTE.

## 18.4 Aggregates as window functions

Any aggregate (`SUM`, `AVG`, `COUNT`, `MIN`, `MAX`) can be a window function. A **share of total**, per person and per outlet:

```sql
SELECT name,
       outlet,
       salary,
       ROUND(100.0 * salary / SUM(salary) OVER (), 1)                  AS pct_of_company,
       ROUND(100.0 * salary / SUM(salary) OVER (PARTITION BY outlet), 1) AS pct_of_outlet
FROM staff
ORDER BY outlet, salary DESC;
```

| name | outlet | salary | pct_of_company | pct_of_outlet |
|---|---|---|---|---|
| Kavya Iyer | HQ | 120000 | 27.0 | 100.0 |
| Farah Ali | Mumbai | 62000 | 13.9 | 42.5 |
| Lata Pillai | Mumbai | 31000 | 7.0 | 21.2 |
| Zoya Khan | Mumbai | 29000 | 6.5 | 19.9 |
| Arjun Mehta | Mumbai | 24000 | 5.4 | 16.4 |
| Nikhil Joshi | Pune | 65000 | 14.6 | 36.3 |
| Sameer Bhat | Pune | 32000 | 7.2 | 17.9 |
| Isha Verma | Pune | 30000 | 6.7 | 16.8 |
| Rohan Gupta | Pune | 28000 | 6.3 | 15.6 |
| Neha Kulkarni | Pune | 24000 | 5.4 | 13.4 |

*10 rows*

`OVER ()` with nothing inside means “the whole result as one window”.

## 18.5 Running totals

Add `ORDER BY` inside `OVER` and an aggregate becomes **cumulative**: each row sees the rows up to itself. Revenue for 2025, month by month, with a running total:

```sql
SELECT month,
       revenue,
       SUM(revenue) OVER (ORDER BY month) AS running_total
FROM monthly_sales
WHERE month >= '2025-01'
ORDER BY month;
```

| month | revenue | running_total |
|---|---|---|
| 2025-01 | 90000 | 90000 |
| 2025-02 | 86000 | 176000 |
| 2025-03 | 94000 | 270000 |
| 2025-04 | 97000 | 367000 |
| 2025-05 | 103000 | 470000 |
| 2025-06 | 99000 | 569000 |
| 2025-07 | 96000 | 665000 |
| 2025-08 | 101000 | 766000 |
| 2025-09 | 106000 | 872000 |
| 2025-10 | 111000 | 983000 |
| 2025-11 | 117000 | 1100000 |
| 2025-12 | 132000 | 1232000 |

*12 rows*

## 18.6 Moving averages and frames

A **frame** narrows the window to a sliding set of rows around the current row. A three-month moving average smooths out noise:

```sql
SELECT month,
       revenue,
       ROUND(AVG(revenue) OVER (
             ORDER BY month
             ROWS BETWEEN 2 PRECEDING AND CURRENT ROW), 0) AS moving_avg_3m
FROM monthly_sales
WHERE month >= '2025-01'
ORDER BY month;
```

| month | revenue | moving_avg_3m |
|---|---|---|
| 2025-01 | 90000 | 90000.0 |
| 2025-02 | 86000 | 88000.0 |
| 2025-03 | 94000 | 90000.0 |
| 2025-04 | 97000 | 92333.0 |
| 2025-05 | 103000 | 98000.0 |
| 2025-06 | 99000 | 99667.0 |
| 2025-07 | 96000 | 99333.0 |
| 2025-08 | 101000 | 98667.0 |
| 2025-09 | 106000 | 101000.0 |
| 2025-10 | 111000 | 106000.0 |
| 2025-11 | 117000 | 111333.0 |
| 2025-12 | 132000 | 120000.0 |

*12 rows*

`ROWS BETWEEN 2 PRECEDING AND CURRENT ROW` means “this row and the two before it”. The first two months average over fewer rows, because earlier rows do not exist inside this result.

> **WARN: The default frame** When you add `ORDER BY` to a window and give no frame, the default is `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`: from the start to the current row, **including rows tied on the sort value**. For running totals, state `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` explicitly when ties are possible. And with `LAST_VALUE`, the default frame stops at the current row, so it returns the current value; extend the frame to `UNBOUNDED FOLLOWING`.

## 18.7 Looking at neighbours: LAG and LEAD

`LAG(col, n)` reads the value from n rows **before**; `LEAD(col, n)` from n rows **after**. Month-over-month change:

```sql
SELECT month,
       revenue,
       LAG(revenue) OVER (ORDER BY month)                               AS previous_month,
       revenue - LAG(revenue) OVER (ORDER BY month)                     AS change
FROM monthly_sales
WHERE month >= '2025-09'
ORDER BY month;
```

| month | revenue | previous_month | change |
|---|---|---|---|
| 2025-09 | 106000 | NULL | NULL |
| 2025-10 | 111000 | 106000 | 5000 |
| 2025-11 | 117000 | 111000 | 6000 |
| 2025-12 | 132000 | 117000 | 15000 |

*4 rows*

Year-over-year growth compares a month with the same month **twelve rows earlier**:

```sql
SELECT month,
       revenue,
       LAG(revenue, 12) OVER (ORDER BY month) AS same_month_last_year,
       ROUND(100.0 * (revenue - LAG(revenue, 12) OVER (ORDER BY month))
             / LAG(revenue, 12) OVER (ORDER BY month), 1) AS yoy_percent
FROM monthly_sales
ORDER BY month DESC
LIMIT 4;
```

| month | revenue | same_month_last_year | yoy_percent |
|---|---|---|---|
| 2025-12 | 132000 | 118000 | 11.9 |
| 2025-11 | 117000 | 104000 | 12.5 |
| 2025-10 | 111000 | 99000 | 12.1 |
| 2025-09 | 106000 | 95000 | 11.6 |

*4 rows*

The first row of a window has no previous row, so `LAG` returns NULL. You can supply a default as the third argument: `LAG(revenue, 1, 0)`.

## 18.8 Buckets and first/last values

`NTILE(n)` splits ordered rows into n roughly equal buckets (quartiles, deciles, ...):

```sql
SELECT name, salary,
       NTILE(4) OVER (ORDER BY salary) AS salary_quartile
FROM staff
ORDER BY salary, name;
```

| name | salary | salary_quartile |
|---|---|---|
| Arjun Mehta | 24000 | 1 |
| Neha Kulkarni | 24000 | 1 |
| Rohan Gupta | 28000 | 1 |
| Zoya Khan | 29000 | 2 |
| Isha Verma | 30000 | 2 |
| Lata Pillai | 31000 | 2 |
| Sameer Bhat | 32000 | 3 |
| Farah Ali | 62000 | 3 |
| Nikhil Joshi | 65000 | 4 |
| Kavya Iyer | 120000 | 4 |

*10 rows*

`FIRST_VALUE` returns the first row of the window. Compare each person with the best-paid person in their outlet:

```sql
SELECT name, outlet, salary,
       FIRST_VALUE(name) OVER (PARTITION BY outlet ORDER BY salary DESC) AS top_earner
FROM staff
ORDER BY outlet, salary DESC;
```

| name | outlet | salary | top_earner |
|---|---|---|---|
| Kavya Iyer | HQ | 120000 | Kavya Iyer |
| Farah Ali | Mumbai | 62000 | Farah Ali |
| Lata Pillai | Mumbai | 31000 | Farah Ali |
| Zoya Khan | Mumbai | 29000 | Farah Ali |
| Arjun Mehta | Mumbai | 24000 | Farah Ali |
| Nikhil Joshi | Pune | 65000 | Nikhil Joshi |
| Sameer Bhat | Pune | 32000 | Nikhil Joshi |
| Isha Verma | Pune | 30000 | Nikhil Joshi |
| Rohan Gupta | Pune | 28000 | Nikhil Joshi |
| Neha Kulkarni | Pune | 24000 | Nikhil Joshi |

*10 rows*

## 18.9 Window functions versus GROUP BY

|  | GROUP BY | Window function |
|---|---|---|
| Rows returned | one per group | one per original row |
| Detail columns | lost | kept |
| Use for | summaries | rankings, running totals, comparisons with a group |

You can combine them: aggregate with `GROUP BY` first (in a CTE), then use a window function on the aggregated result, such as ranking categories by revenue.

## 18.10 Common mistakes

- **Using a window function in WHERE.** Wrap it in a subquery or CTE.
- **Forgetting the tie-breaker** in `ROW_NUMBER`, so results change between runs.
- **Mixing up RANK and DENSE_RANK** when answering “Nth highest”.
- **Assuming an ORDER BY inside OVER sorts the final output.** It does not; add a normal `ORDER BY`.
- **Ignoring the default frame** for running totals and `LAST_VALUE`.
- **Dividing by a `LAG` that is NULL or zero** without protection.

## 18.11 Interview corner

> **INTERVIEW: Q1. What is the difference between ROW_NUMBER, RANK and DENSE_RANK?** ROW_NUMBER gives every row a unique number. RANK gives tied rows the same number and skips the following numbers. DENSE_RANK gives tied rows the same number without gaps.

> **INTERVIEW: Q2. How do window functions differ from GROUP BY?** GROUP BY collapses rows into one per group. Window functions compute across a set of rows but return a value for every row.

> **INTERVIEW: Q3. How do you get the Nth highest salary per department?** Use DENSE_RANK() OVER (PARTITION BY dept ORDER BY salary DESC) in a subquery or CTE and filter WHERE rank = N.

> **INTERVIEW: Q4. How would you compute a running total?** SUM(x) OVER (ORDER BY date), optionally with ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW.

> **INTERVIEW: Q5. How do you compute month-over-month growth?** Use LAG(value) OVER (ORDER BY month) and compare with the current value: (current - previous) / previous.

> **INTERVIEW: Q6. Why can’t you use a window function in WHERE?** Window functions are evaluated after WHERE, GROUP BY and HAVING. Filter on them in an outer query or CTE.

## 18.12 Mini-lab

1. Rank all products by price within their category (most expensive first).
2. Show each staff member’s salary and the **difference** from the average salary of their outlet.
3. For 2025, show each month’s revenue and its **share of the year’s total**.
4. For each order total (use a CTE), show the running total of revenue ordered by `order_id`.
5. Show the second highest salary in each outlet that has at least two staff.

### Answer key

```sql
SELECT category, name, price,
       RANK() OVER (PARTITION BY category ORDER BY price DESC) AS price_rank
FROM products
ORDER BY category, price_rank;
```

| category | name | price | price_rank |
|---|---|---|---|
| Bakery | Butter Croissant | 130 | 1 |
| Bakery | Blueberry Muffin | 110 | 2 |
| Coffee | Cold Brew | 190 | 1 |
| Coffee | Cappuccino | 160 | 2 |
| Coffee | Espresso | 120 | 3 |
| Food | Veg Sandwich | 180 | 1 |
| Tea | Green Tea | 100 | 1 |
| Tea | Masala Chai | 90 | 2 |

*8 rows*

```sql
SELECT name, outlet, salary,
       salary - ROUND(AVG(salary) OVER (PARTITION BY outlet)) AS versus_outlet_average
FROM staff
ORDER BY outlet, salary DESC;
```

| name | outlet | salary | versus_outlet_average |
|---|---|---|---|
| Kavya Iyer | HQ | 120000 | 0.0 |
| Farah Ali | Mumbai | 62000 | 25500.0 |
| Lata Pillai | Mumbai | 31000 | -5500.0 |
| Zoya Khan | Mumbai | 29000 | -7500.0 |
| Arjun Mehta | Mumbai | 24000 | -12500.0 |
| Nikhil Joshi | Pune | 65000 | 29200.0 |
| Sameer Bhat | Pune | 32000 | -3800.0 |
| Isha Verma | Pune | 30000 | -5800.0 |
| Rohan Gupta | Pune | 28000 | -7800.0 |
| Neha Kulkarni | Pune | 24000 | -11800.0 |

*10 rows*

```sql
SELECT month, revenue,
       ROUND(100.0 * revenue / SUM(revenue) OVER (), 1) AS percent_of_2025
FROM monthly_sales
WHERE month >= '2025-01'
ORDER BY month;
```

| month | revenue | percent_of_2025 |
|---|---|---|
| 2025-01 | 90000 | 7.3 |
| 2025-02 | 86000 | 7.0 |
| 2025-03 | 94000 | 7.6 |
| 2025-04 | 97000 | 7.9 |
| 2025-05 | 103000 | 8.4 |
| 2025-06 | 99000 | 8.0 |
| 2025-07 | 96000 | 7.8 |
| 2025-08 | 101000 | 8.2 |
| 2025-09 | 106000 | 8.6 |
| 2025-10 | 111000 | 9.0 |
| 2025-11 | 117000 | 9.5 |
| 2025-12 | 132000 | 10.7 |

*12 rows*

```sql
WITH order_totals AS (
    SELECT o.order_id, SUM(oi.quantity * p.price) AS total
    FROM orders o
    JOIN order_items oi ON oi.order_id = o.order_id
    JOIN products p ON p.product_id = oi.product_id
    GROUP BY o.order_id
)
SELECT order_id, total,
       SUM(total) OVER (ORDER BY order_id) AS running_revenue
FROM order_totals
ORDER BY order_id;
```

| order_id | total | running_revenue |
|---|---|---|
| 101 | 430 | 430 |
| 102 | 250 | 680 |
| 103 | 370 | 1050 |
| 104 | 400 | 1450 |
| 105 | 340 | 1790 |
| 106 | 350 | 2140 |
| 107 | 360 | 2500 |
| 108 | 270 | 2770 |
| 109 | 380 | 3150 |
| 110 | 270 | 3420 |
| 111 | 450 | 3870 |
| 112 | 390 | 4260 |

*12 rows*

```sql
SELECT name, outlet, salary
FROM (SELECT name, outlet, salary,
             DENSE_RANK() OVER (PARTITION BY outlet ORDER BY salary DESC) AS r
      FROM staff) t
WHERE r = 2
ORDER BY outlet;
```

| name | outlet | salary |
|---|---|---|
| Lata Pillai | Mumbai | 31000 |
| Sameer Bhat | Pune | 32000 |

*2 rows*

## 18.13 Recap

- A window function calculates across related rows **without collapsing them**.
- `OVER (PARTITION BY ... ORDER BY ... frame)` defines the window.
- Ranking: ROW_NUMBER (unique), RANK (gaps), DENSE_RANK (no gaps).
- Aggregates with `OVER` give shares of total, running totals and moving averages.
- `LAG` / `LEAD` look at neighbouring rows: month-over-month and year-over-year comparisons.
- Filter on window results with a subquery or CTE, never in WHERE.
- Mind frames: defaults can surprise you with ties and `LAST_VALUE`.

**Up next, Chapter 19:** Views.


---

# Chapter 19: Views

meta: Advanced | 10 min | Part 3 | Saving a query under a name

## 19.1 What a view is

> **STORY: Back at the café** Every report Kavya asks for starts with the same four-table join to compute “order totals”. Her analyst retypes it every time, and sometimes gets it slightly different. A **view** is a saved query with a name. You select from it like a table, but it stores no data of its own: each time you use it, the database runs the saved query.

```sql
CREATE VIEW order_totals AS
SELECT o.order_id,
       o.customer_id,
       o.order_date,
       SUM(oi.quantity * p.price) AS total
FROM orders o
JOIN order_items oi ON oi.order_id  = o.order_id
JOIN products p     ON p.product_id = oi.product_id
GROUP BY o.order_id, o.customer_id, o.order_date;
```

*OK*

Now the join lives in one place, and anyone can use it:

```sql
SELECT *
FROM order_totals
WHERE total >= 380
ORDER BY total DESC;
```

| order_id | customer_id | order_date | total |
|---|---|---|---|
| 111 | 1 | 2026-04-06 | 450 |
| 101 | 1 | 2026-04-01 | 430 |
| 104 | 3 | 2026-04-02 | 400 |
| 112 | 7 | 2026-04-07 | 390 |
| 109 | 2 | 2026-04-05 | 380 |

*5 rows*

## 19.2 Views are always up to date

Because a view runs its query every time, it always reflects the current data. Add a new order and the view shows it immediately:

```sql
INSERT INTO orders VALUES (113, 8, '2026-04-08');
INSERT INTO order_items VALUES (113, 1, 3);
SELECT * FROM order_totals WHERE order_id = 113;
```

| order_id | customer_id | order_date | total |
|---|---|---|---|
| 113 | 8 | 2026-04-08 | 360 |

*1 row*

Three espressos at Rs.120 gives Rs.360. Nobody had to refresh anything.

## 19.3 Why use views

- **Reuse.** Write a complex join or calculation once; everyone shares the same definition.
- **Simplicity.** Analysts query one friendly object instead of four tables.
- **Security.** Expose only the columns and rows people should see.
- **Stability.** If the underlying tables change, update the view and the reports keep working.

### Views as a security layer

The staff table holds salaries. A view can publish the harmless columns only:

```sql
CREATE VIEW staff_directory AS
SELECT staff_id, name, role, outlet
FROM staff;
```

*OK*

```sql
SELECT * FROM staff_directory ORDER BY staff_id LIMIT 4;
```

| staff_id | name | role | outlet |
|---|---|---|---|
| 1 | Kavya Iyer | Owner | HQ |
| 2 | Nikhil Joshi | Manager | Pune |
| 3 | Farah Ali | Manager | Mumbai |
| 4 | Rohan Gupta | Barista | Pune |

*4 rows*

Salary is simply not there. In a full database server you would then `GRANT SELECT ON staff_directory` to the team and give them **no** access to the `staff` table itself.

```sql
-- PostgreSQL / MySQL / SQL Server style (not run here)
GRANT  SELECT ON staff_directory TO analysts;
REVOKE SELECT ON staff           FROM analysts;
```

## 19.4 Views built on views

A view can select from another view. Big orders, defined on top of `order_totals`:

```sql
CREATE VIEW big_orders AS
SELECT order_id, customer_id, total
FROM order_totals
WHERE total >= 380;
```

*OK*

```sql
SELECT * FROM big_orders ORDER BY total DESC;
```

| order_id | customer_id | total |
|---|---|---|
| 111 | 1 | 450 |
| 101 | 1 | 430 |
| 104 | 3 | 400 |
| 112 | 7 | 390 |
| 109 | 2 | 380 |

*5 rows*

Keep layers shallow. Every layer adds work for the database, and deeply nested views are hard to debug and sometimes slow.

## 19.5 Managing views

List the views in the database (SQLite keeps them in a catalogue table; other systems use `INFORMATION_SCHEMA.VIEWS`):

```sql
SELECT name, type
FROM sqlite_master
WHERE type = 'view'
ORDER BY name;
```

| name | type |
|---|---|
| big_orders | view |
| order_totals | view |
| staff_directory | view |

*3 rows*

Remove one with `DROP VIEW`:

```sql
DROP VIEW big_orders;
```

*OK*

> **DIALECT: Changing a view** PostgreSQL, MySQL and Oracle accept `CREATE OR REPLACE VIEW name AS ...`. SQL Server uses `CREATE OR ALTER VIEW` (2016 SP1 and later). SQLite has neither: `DROP VIEW IF EXISTS name;` then `CREATE VIEW`.

## 19.6 Can you change data through a view?

Sometimes. A simple view over one table may be **updatable** in PostgreSQL, MySQL and SQL Server. A view with joins, `GROUP BY`, `DISTINCT` or aggregates generally is not. In SQLite, views are read-only:

```sql
INSERT INTO staff_directory (staff_id, name, role, outlet)
VALUES (99, 'Test Person', 'Barista', 'Pune');
```

*Error: cannot modify staff_directory because it is a view*

Treat views as **read** tools. Write to the underlying tables.

## 19.7 Materialized views

An ordinary view recomputes every time. A **materialized view** stores the result like a table and is refreshed on demand or on a schedule. That makes heavy reports fast, at the cost of being slightly out of date between refreshes.

```sql
-- PostgreSQL (not run here)
CREATE MATERIALIZED VIEW daily_revenue AS
SELECT order_date, SUM(total) AS revenue
FROM order_totals
GROUP BY order_date;

REFRESH MATERIALIZED VIEW daily_revenue;
```

| Feature | View | Materialized view | Table |
|---|---|---|---|
| Stores data | no | yes | yes |
| Always current | yes | only after refresh | n/a |
| Speed for heavy queries | recomputed each time | fast | fast |
| Available in | all databases | PostgreSQL, Oracle, SQL Server (indexed views), others | all |

> **DIALECT: SQLite and MySQL** SQLite and MySQL have no native materialized views. The usual substitute is a summary table that a scheduled job rebuilds.

## 19.8 Common mistakes

- **Treating a view as a stored copy.** It is a stored query; heavy views stay heavy.
- **Piling views on views** until nobody can tell where a number comes from.
- **Using `SELECT *` inside a view.** In some databases the column list is fixed when the view is created, so new columns do not appear (or break things). List columns explicitly.
- **Forgetting that dropping a table breaks its views.**
- **Assuming views make data secure by themselves.** The permission setup (revoking access to base tables) is what protects it.

## 19.9 Interview corner

> **INTERVIEW: Q1. What is a view?** A named, stored SELECT query. It holds no data of its own; selecting from it runs the underlying query against the current data.

> **INTERVIEW: Q2. What is the difference between a view and a table?** A table stores data. A view stores only a query definition, so it always reflects current table data and uses no storage for the result.

> **INTERVIEW: Q3. What is a materialized view?** A view whose result is physically stored and refreshed periodically, trading freshness for speed.

> **INTERVIEW: Q4. Can you INSERT or UPDATE through a view?** Only for simple, single-table views in some databases. Views with joins, aggregates or DISTINCT are generally read-only.

> **INTERVIEW: Q5. Why use views for security?** They expose a restricted set of columns and rows while the base tables stay inaccessible to the user.

## 19.10 Mini-lab

1. Create a view `customer_revenue` with each customer’s name and total revenue.
2. Query it for customers with revenue above Rs.1,000.
3. Create a view `pune_staff` for staff at the Pune outlet (without salary).
4. Show that `pune_staff` reflects a new hire (insert one row into `staff`).
5. Drop both new views.

### Answer key

```sql
CREATE VIEW customer_revenue AS
SELECT c.customer_id, c.name, SUM(oi.quantity * p.price) AS revenue
FROM customers c
JOIN orders o       ON o.customer_id = c.customer_id
JOIN order_items oi ON oi.order_id   = o.order_id
JOIN products p     ON p.product_id  = oi.product_id
GROUP BY c.customer_id, c.name;
```

*OK*

```sql
SELECT name, revenue
FROM customer_revenue
WHERE revenue > 1000
ORDER BY revenue DESC;
```

| name | revenue |
|---|---|
| Aisha Khan | 1600 |

*1 row*

```sql
CREATE VIEW pune_staff AS
SELECT staff_id, name, role
FROM staff
WHERE outlet = 'Pune';
```

*OK*

```sql
INSERT INTO staff VALUES (11, 'Anaya Roy', 'Barista', 'Pune', 2, 27000, '2026-04-01');
SELECT * FROM pune_staff ORDER BY staff_id;
```

| staff_id | name | role |
|---|---|---|
| 2 | Nikhil Joshi | Manager |
| 4 | Rohan Gupta | Barista |
| 5 | Isha Verma | Barista |
| 8 | Neha Kulkarni | Cashier |
| 9 | Sameer Bhat | Baker |
| 11 | Anaya Roy | Barista |

*6 rows*

```sql
DROP VIEW customer_revenue;
DROP VIEW pune_staff;
```

*OK*

## 19.11 Recap

- A view is a saved query with a name; it stores no data and is always current.
- Use views to reuse logic, simplify access and restrict what people can see.
- Views can be layered, but keep layers shallow.
- Most views are read-only; write to the base tables.
- Materialized views store results for speed and need refreshing.
- Syntax for replacing a view differs by database.

**Up next, Chapter 20:** Stored procedures.


---

# Chapter 20: Stored Procedures

meta: Advanced | 15 min | Part 3 | Logic that lives inside the database

## 20.1 What is a stored procedure?

> **STORY: Back at the café** Placing an order takes several steps: create the order row, add the items, check stock, update loyalty points. If every app (website, phone, till) repeats those steps, they will eventually drift apart. A **stored procedure** keeps that logic inside the database as a named, reusable routine that every app calls the same way.

A stored procedure is a saved program written in the database’s procedural language. It can take parameters, run several statements, use variables, loops and conditions, and (optionally) return results.

> **DIALECT: Not in SQLite** SQLite has no stored procedures. The examples that show procedures in this chapter are therefore **not run**; they use PostgreSQL, MySQL and SQL Server syntax. Where SQLite can show the same idea (triggers), the examples **are** run.

## 20.2 One idea, three dialects

The same procedure, “add an order with one item”, in each system:

```sql
-- PostgreSQL (version 11+)
CREATE PROCEDURE add_order(p_customer INT, p_product INT, p_qty INT)
LANGUAGE plpgsql
AS $$
DECLARE new_id INT;
BEGIN
    INSERT INTO orders (customer_id, order_date)
    VALUES (p_customer, CURRENT_DATE)
    RETURNING order_id INTO new_id;

    INSERT INTO order_items (order_id, product_id, quantity)
    VALUES (new_id, p_product, p_qty);
END;
$$;

CALL add_order(1, 2, 2);
```

```sql
-- MySQL
DELIMITER //
CREATE PROCEDURE add_order(IN p_customer INT, IN p_product INT, IN p_qty INT)
BEGIN
    INSERT INTO orders (customer_id, order_date) VALUES (p_customer, CURDATE());
    INSERT INTO order_items (order_id, product_id, quantity)
    VALUES (LAST_INSERT_ID(), p_product, p_qty);
END //
DELIMITER ;

CALL add_order(1, 2, 2);
```

```sql
-- SQL Server (T-SQL)
CREATE PROCEDURE add_order @customer INT, @product INT, @qty INT
AS
BEGIN
    DECLARE @new_id INT;
    INSERT INTO orders (customer_id, order_date) VALUES (@customer, CAST(GETDATE() AS DATE));
    SET @new_id = SCOPE_IDENTITY();
    INSERT INTO order_items (order_id, product_id, quantity) VALUES (@new_id, @product, @qty);
END;

EXEC add_order @customer = 1, @product = 2, @qty = 2;
```

Differences to notice: how parameters are declared (`p_customer INT` versus `@customer INT`), how the last inserted ID is obtained, and how you call it (`CALL` versus `EXEC`). The ideas (parameters, several statements as one unit) are identical.

## 20.3 Procedures, functions and triggers

| Object | Returns | Called | Typical use |
|---|---|---|---|
| Stored procedure | optional result sets / output parameters | explicitly (`CALL`, `EXEC`) | multi-step business actions |
| Function (UDF) | a value or a table | inside a query (`SELECT my_fn(x)`) | reusable calculations |
| Trigger | nothing | **automatically** when data changes | auditing, enforcing rules |

## 20.4 Triggers you can run: SQLite

A **trigger** is code attached to a table that fires automatically on `INSERT`, `UPDATE` or `DELETE`. It is the part of this chapter SQLite supports, so we can run it. Goal: keep an automatic **history of price changes**.

```sql
CREATE TABLE price_log (
    product_id INTEGER,
    old_price  INTEGER,
    new_price  INTEGER
);
```

*OK*

```sql
CREATE TRIGGER log_price_change
AFTER UPDATE OF price ON products
FOR EACH ROW
WHEN OLD.price <> NEW.price
BEGIN
    INSERT INTO price_log VALUES (NEW.product_id, OLD.price, NEW.price);
END;
```

*OK*

Now change a price in the ordinary way. The trigger logs it without anyone asking:

```sql
UPDATE products SET price = 125 WHERE product_id = 1;
SELECT * FROM price_log;
```

| product_id | old_price | new_price |
|---|---|---|
| 1 | 120 | 125 |

*1 row*

`OLD` is the row before the change; `NEW` is the row after. Our application code never mentioned `price_log`, yet the history is complete.

### A trigger that protects data

A `BEFORE` trigger can reject bad changes:

```sql
CREATE TRIGGER no_negative_price
BEFORE UPDATE ON products
WHEN NEW.price < 0
BEGIN
    SELECT RAISE(ABORT, 'price cannot be negative');
END;
```

*OK*

```sql
UPDATE products SET price = -10 WHERE product_id = 2;
```

*Error: price cannot be negative*

> **DIALECT: Trigger syntax** PostgreSQL triggers call a separate trigger function; MySQL and SQL Server write the body inline but use different syntax (SQL Server has `inserted` and `deleted` pseudo-tables instead of `NEW` and `OLD`, and fires once per statement, not per row). The idea is the same everywhere.

## 20.5 Parameters and safety: stop SQL injection

Stored procedures take **parameters**, which are treated as values, never as SQL text. That is also how applications should call *any* query. The dangerous way builds SQL by gluing user input into a string:

```sql
# UNSAFE: the user's text becomes part of the SQL
query = "SELECT * FROM customers WHERE city = '" + city_input + "'"
# If city_input is   ' OR '1'='1   the filter disappears.
```

The safe way sends the query and the value separately (a **parameterised** or **prepared** query):

```sql
# SAFE: the value can never change the structure of the query
query = "SELECT * FROM customers WHERE city = ?"
run(query, [city_input])
```

Calling a stored procedure with parameters is safe in the same way, as long as the procedure itself does not build SQL strings from its inputs.

## 20.6 Pros and cons

| Advantages | Disadvantages |
|---|---|
| One shared copy of business logic | Logic hidden in the database: harder to version, test and review than application code |
| Fewer round trips between app and database | Tied to one vendor’s procedural language (portability) |
| Permissions: grant `EXECUTE` without table access | Can be hard to debug and monitor |
| Precompiled plans in some systems | Scaling logic means scaling the database, which is often the most expensive tier |

Many teams use procedures for data-heavy batch work (nightly loads, reconciliations) and keep general business logic in the application. Both views are defensible; know the trade-offs.

## 20.7 Common mistakes

- **Building SQL strings from inputs inside a procedure** (dynamic SQL), which brings back injection risk.
- **Triggers that cause hidden side effects,** surprising people who only wrote a simple `UPDATE`.
- **Triggers that trigger other triggers,** creating loops.
- **Putting everything in the database** without version control or tests.
- **Ignoring error handling and transactions** inside procedures (next chapter).

## 20.8 Interview corner

> **INTERVIEW: Q1. What is a stored procedure and why use one?** A named, precompiled routine stored in the database that runs one or more statements with parameters. It centralises logic, reduces network round trips, and lets you grant execute permission without exposing tables.

> **INTERVIEW: Q2. Procedure versus function?** A function returns a value (or table) and can be used inside a query; a procedure is called on its own, can change data, and may return result sets or output parameters.

> **INTERVIEW: Q3. What is a trigger?** Code that runs automatically in response to INSERT, UPDATE or DELETE on a table, often for auditing or enforcing rules.

> **INTERVIEW: Q4. How do you prevent SQL injection?** Use parameterised queries or prepared statements instead of concatenating input into SQL, validate input, and grant least-privilege permissions.

> **INTERVIEW: Q5. Disadvantages of stored procedures?** Harder to version-control and test, vendor-specific syntax, logic hidden from application developers, and database scaling costs.

## 20.9 Mini-lab

1. Write (on paper) a procedure `raise_salary(staff_id, percent)` and say which statements it needs.
2. Create a trigger that logs every **new** customer into a table `signup_log(customer_id, joined_on)`.
3. Insert a customer and show the log.
4. Create a trigger that blocks inserting an order with a date before `2026-01-01`.
5. Try to insert such an order and observe the error.

### Answer key

> **NOTE: Exercise 1** `raise_salary(p_staff_id, p_percent)` needs one statement: `UPDATE staff SET salary = salary * (100 + p_percent) / 100 WHERE staff_id = p_staff_id;`, ideally wrapped in a transaction with a check that the percentage is sensible (for example not above 20).

```sql
CREATE TABLE signup_log (customer_id INTEGER, joined_on DATE);
CREATE TRIGGER log_signup
AFTER INSERT ON customers
BEGIN
    INSERT INTO signup_log VALUES (NEW.customer_id, NEW.joined_on);
END;
```

*OK*

```sql
INSERT INTO customers VALUES (9, 'Isla Dsouza', 'Pune', '2026-04-08');
SELECT * FROM signup_log;
```

| customer_id | joined_on |
|---|---|
| 9 | 2026-04-08 |

*1 row*

```sql
CREATE TRIGGER block_old_orders
BEFORE INSERT ON orders
WHEN NEW.order_date < '2026-01-01'
BEGIN
    SELECT RAISE(ABORT, 'orders before 2026 are not allowed');
END;
```

*OK*

```sql
INSERT INTO orders VALUES (200, 1, '2025-12-31');
```

*Error: orders before 2026 are not allowed*

## 20.10 Recap

- A stored procedure is a named, reusable routine inside the database; syntax varies by vendor.
- Functions return values for use in queries; procedures perform actions; triggers fire automatically.
- Triggers are ideal for auditing and rule enforcement, but their side effects can surprise people.
- Pass inputs as parameters, never by gluing text into SQL, to prevent SQL injection.
- Weigh the pros (shared logic, fewer round trips, permissions) against the cons (testing, portability, hidden logic).

**Up next, Chapter 21:** Indexes.


---

# Chapter 21: Indexes

meta: Advanced | 17 min | Part 3 | Making lookups fast without scanning everything

## 21.1 The book-index idea

> **STORY: Back at the café** With eight customers, any query is instant. Imagine the café grows to eight million. To find every customer in Pune, the database would have to read **every row**. An **index** is a separate, sorted lookup structure, like the index at the back of a book: instead of reading every page to find “espresso”, you look it up alphabetically and jump straight to the right pages.

Without an index the database does a **full table scan** (read everything). With one it can do an **index seek** (jump to the matching rows). Most indexes are stored as **B-trees**, balanced tree structures that find a value in a handful of steps even among millions of rows.

## 21.2 Seeing the difference with EXPLAIN

Databases can tell you how they plan to run a query. In SQLite the command is `EXPLAIN QUERY PLAN` (other systems use `EXPLAIN`). Read the `detail` column. (The exact wording and the step numbers can differ slightly between SQLite versions.)

```sql
EXPLAIN QUERY PLAN
SELECT * FROM customers WHERE city = 'Pune';
```

| id | parent | notused | detail |
|---|---|---|---|
| 2 | 0 | 0 | SCAN customers |

*1 row*

`SCAN customers` means: read every row and check the city. Now create an index on `city` and ask again:

```sql
CREATE INDEX idx_customers_city ON customers(city);
```

*OK*

```sql
EXPLAIN QUERY PLAN
SELECT * FROM customers WHERE city = 'Pune';
```

| id | parent | notused | detail |
|---|---|---|---|
| 3 | 0 | 0 | SEARCH customers USING INDEX idx_customers_city (city=?) |

*1 row*

The plan now says `SEARCH ... USING INDEX idx_customers_city`: the database jumps to the Pune entries instead of scanning. On eight rows you would never notice; on eight million, this is the difference between milliseconds and seconds.

> **NOTE: Primary keys are indexed already** Every primary key gets an index automatically. Looking up `WHERE customer_id = 3` is already a seek.

```sql
EXPLAIN QUERY PLAN
SELECT * FROM customers WHERE customer_id = 3;
```

| id | parent | notused | detail |
|---|---|---|---|
| 2 | 0 | 0 | SEARCH customers USING INTEGER PRIMARY KEY (rowid=?) |

*1 row*

## 21.3 Unique indexes

A `UNIQUE` index speeds up lookups **and** rejects duplicates. Emails should be unique:

```sql
CREATE UNIQUE INDEX idx_contacts_email ON customer_contacts(email);
```

*OK*

```sql
INSERT INTO customer_contacts VALUES (9, 'aisha.khan@gmail.com', NULL);
```

*Error: UNIQUE constraint failed: customer_contacts.email*

> **DIALECT: Unique and NULL** SQLite, PostgreSQL and MySQL allow many NULLs in a unique column (NULL means unknown, so two NULLs are not “equal”). SQL Server allows only **one** NULL in a unique index unless you add a filter.

## 21.4 Composite indexes and column order

An index can cover several columns. **Order matters**: the index is sorted by the first column, then by the second within it, like a phone book sorted by last name and then first name. You can use it efficiently for the leading columns, but not to look up by the second column alone.

```sql
CREATE INDEX idx_orders_customer_date ON orders(customer_id, order_date);
```

*OK*

Filtering on both columns, or the first alone, can use it:

```sql
EXPLAIN QUERY PLAN
SELECT * FROM orders WHERE customer_id = 1 AND order_date >= '2026-04-02';
```

| id | parent | notused | detail |
|---|---|---|---|
| 2 | 0 | 0 | SEARCH orders USING COVERING INDEX idx_orders_customer_date (customer_id=? AND order_date>?) |

*1 row*

Filtering only on the **second** column cannot:

```sql
EXPLAIN QUERY PLAN
SELECT * FROM orders WHERE order_date >= '2026-04-02';
```

| id | parent | notused | detail |
|---|---|---|---|
| 2 | 0 | 0 | SCAN orders |

*1 row*

> **TIP: The leftmost-prefix rule** An index on (A, B, C) helps queries that filter on A, on A and B, or on A, B and C. It does not help queries that filter only on B or C. Put the column you filter on most often (and with equality) first.

## 21.5 Covering indexes

If an index contains **every column a query needs**, the database never touches the table at all. That is a covering index.

```sql
CREATE INDEX idx_items_order_product_qty ON order_items(order_id, product_id, quantity);
```

*OK*

```sql
EXPLAIN QUERY PLAN
SELECT product_id, quantity FROM order_items WHERE order_id = 101;
```

| id | parent | notused | detail |
|---|---|---|---|
| 2 | 0 | 0 | SEARCH order_items USING COVERING INDEX idx_items_order_product_qty (order_id=?) |

*1 row*

The word `COVERING` in the plan tells you the table itself was not needed.

## 21.6 When an index will not be used

An index on `city` is sorted by the exact stored value. If you wrap the column in a function, the database cannot use that sort order:

```sql
EXPLAIN QUERY PLAN
SELECT * FROM customers WHERE LOWER(city) = 'pune';
```

| id | parent | notused | detail |
|---|---|---|---|
| 2 | 0 | 0 | SCAN customers |

*1 row*

Back to a scan, despite the index. Fixes: store clean data, compare the column directly, or create an **expression index** on exactly what you filter by:

```sql
CREATE INDEX idx_customers_city_lower ON customers(LOWER(city));
```

*OK*

```sql
EXPLAIN QUERY PLAN
SELECT * FROM customers WHERE LOWER(city) = 'pune';
```

| id | parent | notused | detail |
|---|---|---|---|
| 3 | 0 | 0 | SEARCH customers USING INDEX idx_customers_city_lower (<expr>=?) |

*1 row*

More reasons an index may be ignored:

- A **leading wildcard**: `LIKE '%une'` cannot use a normal index. Even `LIKE 'Pu%'` needs the right setup: in SQLite the index must be built with `COLLATE NOCASE`, and in PostgreSQL with `text_pattern_ops` (unless the database uses the C collation).
- A **function or calculation on the column**: `WHERE price * 2 > 300`.
- **Type mismatch**, such as comparing a text column with a number.
- A **low-selectivity** column: an index on a column with only a few distinct values (like `category` or a yes/no flag) rarely helps, because the matching rows are a large share of the table, and scanning is just as cheap.
- The table is tiny, so the optimiser prefers a scan.

## 21.7 The cost of indexes

Indexes are not free:

- **Writes get slower.** Every `INSERT`, `UPDATE` and `DELETE` must also update each index on the table.
- **Storage.** Each index is another structure on disk and in memory.
- **Maintenance.** Too many indexes confuse planning and bloat the database.

List what exists:

```sql
SELECT name, tbl_name
FROM sqlite_master
WHERE type = 'index' AND name NOT LIKE 'sqlite_%'
ORDER BY tbl_name, name;
```

| name | tbl_name |
|---|---|
| idx_contacts_email | customer_contacts |
| idx_customers_city | customers |
| idx_customers_city_lower | customers |
| idx_items_order_product_qty | order_items |
| idx_orders_customer_date | orders |

*5 rows*

Remove one you no longer need:

```sql
DROP INDEX idx_customers_city_lower;
```

*OK*

## 21.8 What to index

Index the columns that appear in:

1. **`WHERE`** filters you run often,
2. **`JOIN ... ON`** conditions (foreign keys are classic candidates),
3. **`ORDER BY`** and **`GROUP BY`** on big result sets.

Do **not** index everything. Read the slow query’s plan first, add the index it needs, then check the plan again.

> **DIALECT: Index types by database** PostgreSQL offers B-tree (default), hash, GIN (arrays, JSON, full text), GiST and BRIN (huge ordered tables). MySQL’s InnoDB stores the table itself in primary-key order, and SQL Server does so by default (a **clustered** index); other indexes are **non-clustered** and point to it. PostgreSQL tables are unordered heaps, and `CREATE INDEX CONCURRENTLY` builds an index without blocking writes.

## 21.9 Common mistakes

- **Indexing every column “just in case”.**
- **Wrong column order** in a composite index.
- **Wrapping the indexed column in a function** (`LOWER`, `YEAR`, arithmetic).
- **Leading wildcards** in `LIKE` on big tables.
- **Indexing low-selectivity columns** such as a yes/no flag.
- **Never checking the plan.** Do not guess; look.
- **Forgetting that indexes need maintenance** and do not help tiny tables.

## 21.10 Interview corner

> **INTERVIEW: Q1. What is an index and how does it speed up queries?** A separate sorted structure (usually a B-tree) that lets the database find rows by value without scanning the whole table.

> **INTERVIEW: Q2. What are the downsides of indexes?** They use storage and slow down INSERT, UPDATE and DELETE because every index must be updated.

> **INTERVIEW: Q3. Clustered versus non-clustered index?** A clustered index defines the physical order of the table’s rows (one per table, usually the primary key). A non-clustered index is a separate structure that points back to the rows.

> **INTERVIEW: Q4. Why might an index not be used?** A function on the column, a leading wildcard, a type mismatch, low selectivity, a tiny table, or a composite index whose leading column is not filtered.

> **INTERVIEW: Q5. What is a covering index?** An index containing all the columns a query needs, so the table is never read.

> **INTERVIEW: Q6. Does column order matter in a composite index?** Yes. It supports efficient lookups on its leftmost columns in order, like a phone book sorted by last name then first name.

## 21.11 Mini-lab

1. Create an index to speed up joins from `order_items` to `products`, and check the plan for `WHERE product_id = 2`.
2. Check whether `WHERE order_id = 105` on `orders` uses an index already.
3. Create a unique index on `products(name)` and try to insert a duplicate name.
4. Check the plan for `WHERE salary > 30000` on `staff`, add an index, check again.
5. Why would an index on `products(category)` probably not be worth it here?

### Answer key

```sql
CREATE INDEX idx_items_product ON order_items(product_id);
EXPLAIN QUERY PLAN
SELECT * FROM order_items WHERE product_id = 2;
```

| id | parent | notused | detail |
|---|---|---|---|
| 3 | 0 | 0 | SEARCH order_items USING INDEX idx_items_product (product_id=?) |

*1 row*

```sql
EXPLAIN QUERY PLAN
SELECT * FROM orders WHERE order_id = 105;
```

| id | parent | notused | detail |
|---|---|---|---|
| 2 | 0 | 0 | SEARCH orders USING INTEGER PRIMARY KEY (rowid=?) |

*1 row*

```sql
CREATE UNIQUE INDEX idx_products_name ON products(name);
```

*OK*

```sql
INSERT INTO products VALUES (9, 'Espresso', 'Coffee', 125);
```

*Error: UNIQUE constraint failed: products.name*

```sql
EXPLAIN QUERY PLAN
SELECT * FROM staff WHERE salary > 30000;
```

| id | parent | notused | detail |
|---|---|---|---|
| 2 | 0 | 0 | SCAN staff |

*1 row*

```sql
CREATE INDEX idx_staff_salary ON staff(salary);
EXPLAIN QUERY PLAN
SELECT * FROM staff WHERE salary > 30000;
```

| id | parent | notused | detail |
|---|---|---|---|
| 3 | 0 | 0 | SEARCH staff USING INDEX idx_staff_salary (salary>?) |

*1 row*

> **TIP: Exercise 5** `category` has only four distinct values across eight rows, so each value matches a large share of the table. A scan is about as cheap, and the index would still slow every write.

## 21.12 Recap

- An index is a sorted lookup structure (usually a B-tree) that avoids full table scans.
- Use `EXPLAIN` to see scans versus seeks; read the plan before and after.
- Unique indexes also enforce uniqueness.
- Composite indexes follow the leftmost-prefix rule; covering indexes avoid touching the table.
- Functions on the column, leading wildcards and low-selectivity columns defeat indexes.
- Indexes cost storage and write speed: index what you filter, join and sort on, and no more.

**Up next, Chapter 22:** Query optimization.


---

# Chapter 22: Query Optimization

meta: Advanced | 22 min | Part 3 | Finding and fixing slow queries

## 22.1 Optimization is a method, not a trick

> **STORY: Back at the café** After two years the café’s order table has grown to hundreds of thousands of rows and Kavya’s monthly report takes minutes. The fix is rarely clever SQL: it is a **method**. Measure, read the plan, find the expensive step, fix that one thing, measure again.

The golden rule: **never optimise by guessing.** Intuition about what is slow is wrong surprisingly often.

## 22.2 Meet a larger table

Eight customers are too few to see anything. Let us generate **200,000 orders** with a recursive CTE (Chapter 17):

```sql
CREATE TABLE big_orders AS
WITH RECURSIVE n(i) AS (
    SELECT 1
  UNION ALL
    SELECT i + 1 FROM n WHERE i < 200000
)
SELECT i                                              AS order_id,
       (i % 5000) + 1                                 AS customer_id,
       date('2025-01-01', '+' || (i % 365) || ' days') AS order_date,
       (i % 900) + 100                                AS amount
FROM n;
```

*OK*

```sql
SELECT COUNT(*) AS rows_in_table,
       COUNT(DISTINCT customer_id) AS customers,
       MIN(order_date) AS first_day,
       MAX(order_date) AS last_day
FROM big_orders;
```

| rows_in_table | customers | first_day | last_day |
|---|---|---|---|
| 200000 | 5000 | 2025-01-01 | 2025-12-31 |

*1 row*

## 22.3 Step one: read the plan

```sql
EXPLAIN QUERY PLAN
SELECT SUM(amount) FROM big_orders WHERE customer_id = 42;
```

| id | parent | notused | detail |
|---|---|---|---|
| 3 | 0 | 0 | SCAN big_orders |

*1 row*

`SCAN big_orders` means all 200,000 rows were read to find the 40 that belong to customer 42. Add an index on the filter column and compare:

```sql
CREATE INDEX idx_big_customer ON big_orders(customer_id);
```

*OK*

```sql
EXPLAIN QUERY PLAN
SELECT SUM(amount) FROM big_orders WHERE customer_id = 42;
```

| id | parent | notused | detail |
|---|---|---|---|
| 4 | 0 | 0 | SEARCH big_orders USING INDEX idx_big_customer (customer_id=?) |

*1 row*

Now the database seeks directly to customer 42’s rows. Same answer, a tiny fraction of the work.

```sql
SELECT COUNT(*) AS orders, SUM(amount) AS total
FROM big_orders
WHERE customer_id = 42;
```

| orders | total |
|---|---|
| 40 | 21240 |

*1 row*

## 22.4 Make predicates sargable

A predicate is **sargable** (“search ARGument able”) when the database can use an index to evaluate it. The rule from Chapter 21: do not wrap the indexed column in a function. To select all of 2025, compare two ways, after indexing the date:

```sql
CREATE INDEX idx_big_date ON big_orders(order_date);
```

*OK*

Wrapped in a function, the database cannot *seek* in the index. At best it scans the index from end to end (`SCAN`):

```sql
EXPLAIN QUERY PLAN
SELECT COUNT(*) FROM big_orders WHERE strftime('%Y', order_date) = '2025';
```

| id | parent | notused | detail |
|---|---|---|---|
| 3 | 0 | 0 | SCAN big_orders USING COVERING INDEX idx_big_date |

*1 row*

Written as a **range on the raw column**, it can:

```sql
EXPLAIN QUERY PLAN
SELECT COUNT(*) FROM big_orders
WHERE order_date >= '2025-01-01' AND order_date < '2026-01-01';
```

| id | parent | notused | detail |
|---|---|---|---|
| 3 | 0 | 0 | SEARCH big_orders USING COVERING INDEX idx_big_date (order_date>? AND order_date<?) |

*1 row*

The same idea applies to arithmetic: `WHERE amount * 2 > 500` should be `WHERE amount > 250`.

## 22.5 Fetch less

- **Select only the columns you need.** `SELECT *` forces the database to read and ship every column and can defeat covering indexes.
- **Filter early.** Put restrictive conditions in `WHERE` so fewer rows reach joins and grouping.
- **Limit the result** when you only show a page of rows.
- **Aggregate before you join** when you can: summarising 200,000 rows first, then joining the summary, is far cheaper than joining first.

```sql
WITH per_customer AS (
    SELECT customer_id, SUM(amount) AS spent
    FROM big_orders
    GROUP BY customer_id
)
SELECT c.name, p.spent
FROM per_customer p
JOIN customers c ON c.customer_id = p.customer_id
ORDER BY p.spent DESC
LIMIT 3;
```

| name | spent |
|---|---|
| Kabir Rao | 19880 |
| Tara Das | 19840 |
| Aisha Khan | 19800 |

*3 rows*

## 22.6 Index your joins

Joins on unindexed columns force the database to scan or build temporary lookup structures. Check the plan for a join between our small `customers` table and the large `big_orders`:

```sql
EXPLAIN QUERY PLAN
SELECT c.name, COUNT(*) AS orders
FROM customers c
JOIN big_orders b ON b.customer_id = c.customer_id
GROUP BY c.customer_id;
```

| id | parent | notused | detail |
|---|---|---|---|
| 7 | 0 | 0 | SCAN b USING COVERING INDEX idx_big_customer |
| 9 | 0 | 0 | SEARCH c USING INTEGER PRIMARY KEY (rowid=?) |
| 12 | 0 | 0 | USE TEMP B-TREE FOR GROUP BY |

*3 rows*

Here the query needs every row of `big_orders` (to count orders per customer), so the plan reads the narrow covering index on `customer_id`, which is cheaper than the full table, and looks each customer up through its primary key. Had we asked for just one customer, the index would turn the big-table side into a seek. Always index the columns you join on.

## 22.7 Habits that quietly hurt

| Habit | Why it hurts | Better |
|---|---|---|
| `SELECT *` | reads and transfers unused columns | list columns |
| `DISTINCT` to hide duplicates | forces sort or hash on everything | fix the join |
| `OR` across different columns | often defeats indexes | `UNION ALL` of two indexed queries |
| `NOT IN (subquery)` | slow and NULL-unsafe | `NOT EXISTS` |
| Large `OFFSET` | reads and discards skipped rows | keyset pagination |
| Functions on indexed columns | index unusable | range on the raw column |
| Row-by-row queries in app loops (“N+1”) | thousands of round trips | one set-based query or a join |
| Implicit type conversion | index may be skipped | compare matching types |

## 22.8 Reading plans in your database

| Database | How to see the plan |
|---|---|
| SQLite | `EXPLAIN QUERY PLAN ...` |
| PostgreSQL | `EXPLAIN` (estimates) or `EXPLAIN (ANALYZE, BUFFERS)` (actually runs it and shows real times) |
| MySQL | `EXPLAIN` or `EXPLAIN ANALYZE` (8.0.18+) |
| SQL Server | graphical Estimated / Actual Execution Plan; `SET STATISTICS IO, TIME ON` |
| Oracle | `EXPLAIN PLAN FOR ...` then `DBMS_XPLAN.DISPLAY` |

Words you will meet: **Seq Scan / Table Scan** (read everything), **Index Seek / Index Scan** (use an index), and join strategies: **nested loop** (good for small outer sets with an indexed inner), **hash join** (good for large unsorted sets), **merge join** (good for sorted inputs).

> **WARN: Statistics matter** The planner chooses a plan from statistics about your data (row counts, value distribution). Stale statistics lead to poor plans. Refresh them with `ANALYZE` (SQLite, PostgreSQL), `ANALYZE TABLE` (MySQL) or `UPDATE STATISTICS` (SQL Server) after big data changes.

## 22.9 A repeatable method

1. **Reproduce** the slow query with realistic data volume.
2. **Measure** the baseline (time, rows read).
3. **Read the plan:** find the scan, the big sort, the wrong join.
4. **Change one thing:** an index, a rewritten predicate, an early filter.
5. **Measure again.** Keep the change only if it helped.
6. **Check writes** if you added an index.

## 22.10 Common mistakes

- **Optimising without measuring.**
- **Adding indexes blindly,** then paying for them on every write.
- **Testing on tiny data,** where every plan looks fine.
- **Changing several things at once,** so you cannot tell what worked.
- **Ignoring the application:** a fast query run 10,000 times per page load is still a slow page.
- **Premature optimisation:** readable and correct first, fast where it matters.

## 22.11 Interview corner

> **INTERVIEW: Q1. A query is slow. How do you approach it?** Look at the execution plan for scans, large sorts and bad join choices; check indexes on filter and join columns; make predicates sargable; reduce the rows and columns processed; check statistics; then measure again after each change.

> **INTERVIEW: Q2. What does sargable mean?** A predicate written so the database can use an index, i.e. the indexed column is compared directly, not wrapped in a function or arithmetic.

> **INTERVIEW: Q3. Why can SELECT * be slow?** It reads and transfers every column, prevents covering-index use, and makes the query fragile when the schema changes.

> **INTERVIEW: Q4. EXISTS versus IN versus JOIN for performance?** Modern optimisers often produce similar plans; EXISTS can short-circuit and is NULL-safe; test with the real plan.

> **INTERVIEW: Q5. What is the N+1 query problem?** Running one query to fetch a list, then one more query per item, instead of a single join or batched query.

> **INTERVIEW: Q6. How would you speed up deep pagination?** Replace large OFFSET with keyset pagination (WHERE id > last_seen ORDER BY id LIMIT n).

## 22.12 Mini-lab

1. Show the plan for finding all `big_orders` with `amount > 990`. Add an index and compare.
2. Rewrite `WHERE amount * 2 > 1900` so it can use that index.
3. Count orders in March 2025 using a sargable date range.
4. How many distinct customer IDs in `big_orders` have no matching row in `customers`? (Use NOT EXISTS: this is a data-quality check for orphaned IDs.)
5. Show the plan for `ORDER BY amount DESC LIMIT 5`. Does the index help?

### Answer key

```sql
EXPLAIN QUERY PLAN
SELECT * FROM big_orders WHERE amount > 990;
```

| id | parent | notused | detail |
|---|---|---|---|
| 2 | 0 | 0 | SCAN big_orders |

*1 row*

```sql
CREATE INDEX idx_big_amount ON big_orders(amount);
EXPLAIN QUERY PLAN
SELECT * FROM big_orders WHERE amount > 990;
```

| id | parent | notused | detail |
|---|---|---|---|
| 3 | 0 | 0 | SEARCH big_orders USING INDEX idx_big_amount (amount>?) |

*1 row*

```sql
SELECT COUNT(*) AS big_ones
FROM big_orders
WHERE amount > 950;
```

| big_ones |
|---|
| 10878 |

*1 row*

```sql
SELECT COUNT(*) AS march_orders
FROM big_orders
WHERE order_date >= '2025-03-01' AND order_date < '2025-04-01';
```

| march_orders |
|---|
| 16988 |

*1 row*

```sql
SELECT COUNT(DISTINCT b.customer_id) AS orphaned_customer_ids
FROM big_orders b
WHERE NOT EXISTS (SELECT 1 FROM customers c WHERE c.customer_id = b.customer_id);
```

| orphaned_customer_ids |
|---|
| 4992 |

*1 row*

```sql
EXPLAIN QUERY PLAN
SELECT * FROM big_orders ORDER BY amount DESC LIMIT 5;
```

| id | parent | notused | detail |
|---|---|---|---|
| 5 | 0 | 0 | SCAN big_orders USING INDEX idx_big_amount |

*1 row*

> **TIP: Exercises 2 and 5** `amount * 2 > 1900` is the same as `amount > 950`, and the raw-column form is what an index can serve. In exercise 5 the index already stores amounts in order, so the database can read the five largest from the end instead of sorting 200,000 rows.

## 22.13 Recap

- Optimise with a method: measure, read the plan, change one thing, measure again.
- Full scans on big tables are the usual culprit; indexes on filter and join columns fix many of them.
- Keep predicates sargable: compare raw columns, use ranges for dates.
- Fetch fewer rows and columns; filter and aggregate early.
- Avoid DISTINCT-as-a-bandage, NOT IN, big OFFSETs and N+1 queries.
- Statistics and realistic data volumes matter.

**Up next, Chapter 23:** Transactions.


---

# Chapter 23: Transactions: COMMIT & ROLLBACK

meta: Advanced | 12 min | Part 3 | Making groups of changes all-or-nothing

## 23.1 The all-or-nothing problem

> **STORY: Back at the café** Placing an order needs two inserts: a row in `orders` and rows in `order_items`. If the first succeeds and the app crashes before the second, the database holds an order with no items: a silent corruption. A **transaction** groups statements into one unit of work that either **fully happens** (`COMMIT`) or **does not happen at all** (`ROLLBACK`).

By default most databases run each statement as its own tiny transaction (called **autocommit**). To group several statements, you start a transaction explicitly.

## 23.2 BEGIN, COMMIT and ROLLBACK

| Command | Meaning |
|---|---|
| `BEGIN` | start a transaction |
| `COMMIT` | make every change since BEGIN permanent |
| `ROLLBACK` | undo every change since BEGIN |

### Rolling back

Suppose Kavya tries a Rs.10 coffee price rise and wants to check the numbers before committing:

```sql
BEGIN;
UPDATE products SET price = price + 10 WHERE category = 'Coffee';
SELECT name, price FROM products WHERE category = 'Coffee' ORDER BY name;
```

| name | price |
|---|---|
| Cappuccino | 170 |
| Cold Brew | 200 |
| Espresso | 130 |

*3 rows*

Inside the transaction we see the new prices. Nothing is permanent yet. Changing her mind:

```sql
ROLLBACK;
SELECT name, price FROM products WHERE category = 'Coffee' ORDER BY name;
```

| name | price |
|---|---|
| Cappuccino | 160 |
| Cold Brew | 190 |
| Espresso | 120 |

*3 rows*

The prices are back to normal, as if the update never happened.

### Committing

Now a real order, written as one unit:

```sql
BEGIN;
INSERT INTO orders VALUES (120, 2, '2026-04-08');
INSERT INTO order_items VALUES (120, 2, 1);
INSERT INTO order_items VALUES (120, 6, 2);
COMMIT;
```

*OK*

```sql
SELECT o.order_id, p.name, oi.quantity
FROM orders o
JOIN order_items oi ON oi.order_id = o.order_id
JOIN products p ON p.product_id = oi.product_id
WHERE o.order_id = 120
ORDER BY p.name;
```

| order_id | name | quantity |
|---|---|---|
| 120 | Blueberry Muffin | 2 |
| 120 | Cappuccino | 1 |

*2 rows*

Either all three rows exist or none do. Other users never see a half-finished order.

## 23.3 When something goes wrong halfway

The point of a transaction is to protect you from failures. Start an order, then hit an error:

```sql
BEGIN;
INSERT INTO orders VALUES (121, 3, '2026-04-09');
```

*OK* (1 rows affected)

The next statement tries to reuse an existing order number, so the database refuses it:

```sql
INSERT INTO orders VALUES (101, 1, '2026-04-09');
```

*Error: UNIQUE constraint failed: orders.order_id*

Now the application must decide. The safe move is to roll everything back:

```sql
ROLLBACK;
SELECT COUNT(*) AS half_finished_orders
FROM orders
WHERE order_id = 121;
```

| half_finished_orders |
|---|
| 0 |

*1 row*

Zero: the first insert was undone too, even though *it* had succeeded.

> **WARN: Errors do not always roll back for you** In many databases a failed statement inside a transaction does **not** undo the whole transaction (SQLite, MySQL) or leaves it in an aborted state until you roll back (PostgreSQL). Your code must handle errors and issue `ROLLBACK` explicitly.

## 23.4 Savepoints: partial rollback

A **savepoint** marks a spot inside a transaction you can roll back to, without abandoning everything:

```sql
BEGIN;
INSERT INTO feedback VALUES (10, 112, 5, 'Perfect chai');
SAVEPOINT before_risky_part;
INSERT INTO feedback VALUES (11, 112, 1, 'Typo, ignore this');
ROLLBACK TO before_risky_part;
COMMIT;
SELECT feedback_id, rating, comment FROM feedback WHERE feedback_id >= 10;
```

| feedback_id | rating | comment |
|---|---|---|
| 10 | 5 | Perfect chai |

*1 row*

Feedback 10 was kept; feedback 11 was undone.

## 23.5 How different databases start transactions

| System | Start | Autocommit by default? | Notes |
|---|---|---|---|
| SQLite | `BEGIN` | yes | DDL is transactional |
| PostgreSQL | `BEGIN` / `START TRANSACTION` | yes | DDL is transactional (can roll back `CREATE TABLE`) |
| MySQL (InnoDB) | `START TRANSACTION` / `BEGIN` | yes | DDL commits implicitly (cannot be rolled back) |
| SQL Server | `BEGIN TRANSACTION` | yes | DDL is transactional; use `TRY ... CATCH` for errors |
| Oracle | starts implicitly | no: an explicit `COMMIT` is needed | DDL commits implicitly |

> **WARN: Oracle is different** In Oracle a transaction begins with your first change and stays open until you `COMMIT` or `ROLLBACK`. Closing a session without committing discards your work.

## 23.6 Transactions and many users

When many people use the database at once, transactions also protect them from each other. A classic mistake, the **lost update**: two staff each read a stock of 10, each subtract 1 in their own application, and each write back 9. One sale vanished. The fix is to let the **database** do the arithmetic in one statement (`UPDATE stock SET qty = qty - 1 WHERE ...`) and to use locking or the right isolation level when decisions depend on what you read (next chapter).

Two practical rules:

1. **Keep transactions short.** Open late, commit early. While a transaction is open it may hold **locks** that make others wait.
2. **Do not wait for a human inside a transaction.** Never open a transaction, show a “confirm?” dialog and wait for a click.

If two transactions each wait for the other’s locks, the result is a **deadlock**: the database detects it and cancels one of them with an error. Applications should be ready to retry.

## 23.7 Common mistakes

- **Forgetting to COMMIT or ROLLBACK,** leaving locks held and changes invisible to others.
- **Long transactions** that hold locks and block other users.
- **Assuming autocommit is off** (or on) without checking your tool or driver.
- **Ignoring errors** instead of rolling back.
- **Doing read-then-write in application code** (lost updates) instead of a single atomic statement.
- **Expecting DDL to roll back** in MySQL or Oracle.

## 23.8 Interview corner

> **INTERVIEW: Q1. What is a transaction?** A sequence of operations treated as a single unit of work: either all of its changes are applied (COMMIT) or none are (ROLLBACK).

> **INTERVIEW: Q2. What is the difference between COMMIT and ROLLBACK?** COMMIT makes the transaction’s changes permanent and visible to others; ROLLBACK discards them.

> **INTERVIEW: Q3. What is a savepoint?** A named point inside a transaction to which you can roll back without undoing the entire transaction.

> **INTERVIEW: Q4. What is a deadlock and how do you handle it?** Two transactions each hold a lock the other needs. The database aborts one as the victim; the application retries. Prevent by accessing tables in a consistent order and keeping transactions short.

> **INTERVIEW: Q5. What is autocommit?** A mode where each statement is automatically committed as its own transaction. Explicit BEGIN/START TRANSACTION turns it off until COMMIT or ROLLBACK.

## 23.9 Mini-lab

1. In a transaction, delete all feedback rows with no rating, check the count, then roll back and check again.
2. Insert a new customer and an order for them in one committed transaction.
3. Start a transaction, update a salary, create a savepoint, update another salary, roll back to the savepoint, commit, and show which update remained.
4. Explain (in a sentence) why `UPDATE stock SET qty = qty - 1` is safer than reading qty in your app and writing back the result.

### Answer key

```sql
BEGIN;
DELETE FROM feedback WHERE rating IS NULL;
SELECT COUNT(*) AS rows_after_delete FROM feedback;
```

| rows_after_delete |
|---|
| 8 |

*1 row*

```sql
ROLLBACK;
SELECT COUNT(*) AS rows_after_rollback FROM feedback;
```

| rows_after_rollback |
|---|
| 10 |

*1 row*

> **NOTE: Why 10 rows, not 9?** The savepoint example in section 23.4 added one feedback row, and the examples in a chapter run in order on the same sample database.

```sql
BEGIN;
INSERT INTO customers VALUES (9, 'Isla Dsouza', 'Pune', '2026-04-08');
INSERT INTO orders VALUES (130, 9, '2026-04-08');
COMMIT;
SELECT c.name, o.order_id FROM customers c JOIN orders o ON o.customer_id = c.customer_id WHERE c.customer_id = 9;
```

| name | order_id |
|---|---|
| Isla Dsouza | 130 |

*1 row*

```sql
BEGIN;
UPDATE staff SET salary = salary + 1000 WHERE staff_id = 4;
SAVEPOINT sp;
UPDATE staff SET salary = salary + 1000 WHERE staff_id = 5;
ROLLBACK TO sp;
COMMIT;
SELECT staff_id, salary FROM staff WHERE staff_id IN (4, 5) ORDER BY staff_id;
```

| staff_id | salary |
|---|---|
| 4 | 29000 |
| 5 | 30000 |

*2 rows*

> **TIP: Exercise 4** The single `UPDATE` reads and writes inside the database under a lock, so two simultaneous sales cannot both start from the same stale number. Reading in the app and writing back leaves a gap in which another user can change the value.

## 23.10 Recap

- A transaction groups statements into one all-or-nothing unit: `BEGIN` ... `COMMIT` or `ROLLBACK`.
- Autocommit treats each statement as its own transaction; start one explicitly to group statements.
- Savepoints allow partial rollback.
- Handle errors and roll back; keep transactions short; never wait for a human inside one.
- Let the database do read-modify-write in a single atomic statement.
- Syntax and DDL behaviour differ by database.

**Up next, Chapter 24:** ACID properties.


---

# Chapter 24: ACID Properties

meta: Advanced | 12 min | Part 3 | The four guarantees behind reliable databases

## 24.1 Four promises

> **STORY: Back at the café** Kavya moves 12 espressos’ worth of stock from the Pune outlet to Mumbai. If the system crashes halfway, stock must not vanish or appear from nowhere. **ACID** names the four guarantees that make transactions trustworthy.

| Letter | Property | One-line meaning |
|---|---|---|
| **A** | Atomicity | all of a transaction happens, or none of it |
| **C** | Consistency | a transaction moves the database from one valid state to another |
| **I** | Isolation | concurrent transactions do not interfere with each other |
| **D** | Durability | once committed, a change survives crashes and power cuts |

## 24.2 Setting up an example

A small stock table with a rule: quantity can never go below zero.

```sql
CREATE TABLE outlet_stock (
    outlet     TEXT,
    product_id INTEGER,
    qty        INTEGER CHECK (qty >= 0),
    PRIMARY KEY (outlet, product_id)
);
INSERT INTO outlet_stock VALUES ('Pune', 1, 10), ('Mumbai', 1, 4);
SELECT * FROM outlet_stock ORDER BY outlet;
```

| outlet | product_id | qty |
|---|---|---|
| Mumbai | 1 | 4 |
| Pune | 1 | 10 |

*2 rows*

## 24.3 Atomicity

A transfer is two updates: take from one outlet, give to the other. Atomicity says they succeed or fail **together**. A good transfer of 3 units:

```sql
BEGIN;
UPDATE outlet_stock SET qty = qty - 3 WHERE outlet = 'Pune'   AND product_id = 1;
UPDATE outlet_stock SET qty = qty + 3 WHERE outlet = 'Mumbai' AND product_id = 1;
COMMIT;
SELECT * FROM outlet_stock ORDER BY outlet;
```

| outlet | product_id | qty |
|---|---|---|
| Mumbai | 1 | 7 |
| Pune | 1 | 7 |

*2 rows*

Total stock is still 14. Now a transfer that cannot work: Pune has only 7 left, and we try to move 12.

```sql
BEGIN;
```

*OK*

```sql
UPDATE outlet_stock SET qty = qty - 12 WHERE outlet = 'Pune' AND product_id = 1;
```

*Error: CHECK constraint failed: qty >= 0*

The first update was rejected, so we roll back instead of running the second half:

```sql
ROLLBACK;
SELECT * FROM outlet_stock ORDER BY outlet;
```

| outlet | product_id | qty |
|---|---|---|
| Mumbai | 1 | 7 |
| Pune | 1 | 7 |

*2 rows*

Nothing changed: no stock disappeared and none was created.

## 24.4 Consistency

Consistency means every committed state obeys the **rules** of the database: data types, `NOT NULL`, `UNIQUE`, `CHECK` constraints and foreign keys. The database refuses transactions that would break them. We just saw a `CHECK` rule protect the stock. Two more:

```sql
INSERT INTO customers (customer_id, city) VALUES (50, 'Pune');
```

*Error: NOT NULL constraint failed: customers.name*

A customer must have a name (`NOT NULL`). Foreign keys keep relationships valid: an order must point at a real customer. (SQLite checks foreign keys only when you switch them on.)

```sql
PRAGMA foreign_keys = ON;
```

*OK*

```sql
INSERT INTO orders VALUES (300, 999, '2026-04-08');
```

*Error: FOREIGN KEY constraint failed*

> **NOTE: Consistency is partly your job** The database enforces the rules you declare. If you never declare a `CHECK` or a foreign key, the database cannot protect you. Business rules (such as “a loyalty discount applies only once”) that are not expressed as constraints must be enforced by your code or procedures.

## 24.5 Isolation

Many users work at once. **Isolation** decides how much each transaction can see of the others’ unfinished work. Without it, three problems appear:

| Anomaly | What happens |
|---|---|
| **Dirty read** | you read data another transaction has changed but not yet committed (and may roll back) |
| **Non-repeatable read** | you read a row twice in one transaction and get different values because someone committed a change in between |
| **Phantom read** | you run the same query twice and a new row appears (someone inserted a matching row) |

Databases offer **isolation levels**, trading safety for speed:

| Level | Dirty read | Non-repeatable read | Phantom read |
|---|---|---|---|
| READ UNCOMMITTED | possible | possible | possible |
| READ COMMITTED | prevented | possible | possible |
| REPEATABLE READ | prevented | prevented | possible (in the standard) |
| SERIALIZABLE | prevented | prevented | prevented |

> **DIALECT: Defaults differ** PostgreSQL, SQL Server and Oracle default to **READ COMMITTED**. MySQL’s InnoDB defaults to **REPEATABLE READ**. SQLite effectively runs transactions one writer at a time (serializable). PostgreSQL’s REPEATABLE READ also prevents phantoms. Set a level with `SET TRANSACTION ISOLATION LEVEL ...` (syntax varies).

A concrete timeline for a non-repeatable read, at READ COMMITTED:

```sql
Time   Session A (reporting)              Session B (till)
 1     BEGIN
 2     SELECT price WHERE id=1  -> 120
 3                                         UPDATE price = 125 ; COMMIT
 4     SELECT price WHERE id=1  -> 125     (same transaction, different answer)
 5     COMMIT
```

A report that reads the same number twice and sees two values is hard to trust. REPEATABLE READ would have shown 120 both times.

Stronger isolation costs more: more locking, or more retries when conflicts are detected. Pick the weakest level that your business rule tolerates.

## 24.6 Durability

Once `COMMIT` returns, the change must survive a crash, a power cut or a restart. Databases achieve this with a **write-ahead log** (also called a redo or transaction log): before changing the data files, they append a description of the change to a log and force it to stable storage. After a crash, the database replays the log to recover committed work and discards unfinished work.

Durability also depends on the environment: disks that lie about flushing, or settings that trade safety for speed (for example turning off synchronous commit), weaken it. Backups and replication protect against loss of the whole machine, which a log alone cannot.

## 24.7 ACID and NoSQL

Many NoSQL systems relax some ACID properties to scale across many machines, offering **eventual consistency** instead (sometimes summarised as **BASE**: basically available, soft state, eventually consistent). The right choice depends on the data: bank balances and stock counts need ACID; a “likes” counter or a log feed may tolerate a short delay. Many modern NoSQL databases now also offer transactions for limited scopes.

## 24.8 Common mistakes

- **Assuming consistency without declaring constraints.**
- **Using too weak an isolation level** for money or stock logic, then chasing rare, impossible-to-reproduce bugs.
- **Using the strongest level everywhere,** causing needless blocking and retries.
- **Thinking COMMIT guarantees the data on the other side of a cache or replica** is updated instantly (replicas can lag).
- **Treating a rolled-back transaction as if it had partially happened.**

## 24.9 Interview corner

> **INTERVIEW: Q1. Explain ACID.** Atomicity: all or nothing. Consistency: transactions keep the database valid under its rules. Isolation: concurrent transactions do not see each other’s intermediate states. Durability: committed changes survive failures.

> **INTERVIEW: Q2. Give an example of atomicity.** A bank transfer: debit one account and credit another. If the credit fails, the debit is rolled back.

> **INTERVIEW: Q3. What are dirty, non-repeatable and phantom reads?** Reading uncommitted data; re-reading a row and seeing a changed value; re-running a query and seeing new rows.

> **INTERVIEW: Q4. What are the isolation levels?** READ UNCOMMITTED, READ COMMITTED, REPEATABLE READ and SERIALIZABLE, from weakest to strongest, trading concurrency for protection against anomalies.

> **INTERVIEW: Q5. How does a database provide durability?** By writing changes to a write-ahead log on stable storage before acknowledging a commit, and replaying the log during recovery.

> **INTERVIEW: Q6. ACID versus BASE?** ACID favours correctness and strong guarantees (typical of relational databases); BASE favours availability and scale with eventual consistency (typical of some NoSQL systems).

## 24.10 Mini-lab

1. Which ACID property does each statement describe? (a) a power cut does not lose last night’s orders; (b) two cashiers selling the last muffin do not both succeed; (c) an order cannot reference a missing customer; (d) a failed second insert undoes the first.
2. Add a `CHECK` so `price` in `products` can never be negative, by creating a new table `products_checked` with that rule, and show a failing insert.
3. Transfer 2 units from Mumbai to Pune in one transaction and show the totals.
4. Which isolation level would you choose for a nightly sales report that must see a stable snapshot? Why?

### Answer key

> **NOTE: Exercise 1** (a) Durability. (b) Isolation. (c) Consistency (a foreign key). (d) Atomicity.

```sql
CREATE TABLE products_checked (
    product_id INTEGER PRIMARY KEY,
    name       TEXT NOT NULL,
    price      INTEGER CHECK (price >= 0)
);
```

*OK*

```sql
INSERT INTO products_checked VALUES (1, 'Test item', -5);
```

*Error: CHECK constraint failed: price >= 0*

```sql
BEGIN;
UPDATE outlet_stock SET qty = qty - 2 WHERE outlet = 'Mumbai' AND product_id = 1;
UPDATE outlet_stock SET qty = qty + 2 WHERE outlet = 'Pune'   AND product_id = 1;
COMMIT;
SELECT outlet, qty, (SELECT SUM(qty) FROM outlet_stock) AS total_units
FROM outlet_stock
ORDER BY outlet;
```

| outlet | qty | total_units |
|---|---|---|
| Mumbai | 5 | 14 |
| Pune | 9 | 14 |

*2 rows*

> **TIP: Exercise 4** REPEATABLE READ (or SNAPSHOT / SERIALIZABLE where available), so every query in the report sees the same consistent snapshot of the data even while the till keeps writing. READ COMMITTED could show totals that disagree between two queries.


---

# Part 4: SQL for Analytics

meta: Expert | 2 chapters | Part 4 | From patterns to decisions

Part 4 applies everything to analytics: streaks, funnels, sessions, cohorts, baskets, segments and experiments, then to realistic business scenarios where the real skill is turning a vague question into a trustworthy number.


---

# Chapter 25: Advanced Analytics SQL

meta: Expert | 30 min | Part 4 | Streaks, funnels, sessions, cohorts, baskets, segments and experiments

## 25.1 Analytics patterns you will meet again and again

> **STORY: Back at the café** The café now has an ordering app, and Kavya’s questions have changed. How many days in a row do customers open the app? Where do people drop out between browsing and paying? Which items are bought together? Did the new menu layout actually improve sales? Each question maps to a classic **analytics pattern**. Learn the pattern once and you can solve dozens of variations.

This chapter uses two tables from the sample database: `logins` (which day each user opened the app) and `app_events` (what each user did, with timestamps). Everything builds on joins, CTEs and window functions from earlier chapters.

## 25.2 Gaps and islands: streaks of consecutive days

**The problem:** find each user’s runs of consecutive login days. A run is an “island”; the missing days between runs are “gaps”.

**The trick:** number each user’s logins in date order (`ROW_NUMBER`). On consecutive days, the date and the row number rise together, so *date minus row number* stays **constant** within a streak and jumps at every gap. That constant labels the island.

```sql
WITH numbered AS (
    SELECT user_id, login_date,
           ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY login_date) AS rn
    FROM logins
),
islands AS (
    SELECT user_id, login_date,
           date(login_date, '-' || rn || ' days') AS island_key
    FROM numbered
)
SELECT user_id,
       MIN(login_date) AS streak_start,
       MAX(login_date) AS streak_end,
       COUNT(*)        AS days_in_streak
FROM islands
GROUP BY user_id, island_key
ORDER BY user_id, streak_start;
```

| user_id | streak_start | streak_end | days_in_streak |
|---|---|---|---|
| 1 | 2026-04-01 | 2026-04-03 | 3 |
| 1 | 2026-04-05 | 2026-04-06 | 2 |
| 1 | 2026-04-09 | 2026-04-09 | 1 |
| 2 | 2026-04-01 | 2026-04-01 | 1 |
| 2 | 2026-04-03 | 2026-04-07 | 5 |
| 3 | 2026-04-02 | 2026-04-02 | 1 |

*6 rows*

Add one more level to keep only each user’s **longest** streak:

```sql
WITH numbered AS (
    SELECT user_id, login_date,
           ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY login_date) AS rn
    FROM logins
),
streaks AS (
    SELECT user_id, MIN(login_date) AS streak_start, COUNT(*) AS days
    FROM (SELECT user_id, login_date,
                 date(login_date, '-' || rn || ' days') AS island_key
          FROM numbered)
    GROUP BY user_id, island_key
)
SELECT user_id, MAX(days) AS longest_streak
FROM streaks
GROUP BY user_id
ORDER BY user_id;
```

| user_id | longest_streak |
|---|---|
| 1 | 3 |
| 2 | 5 |
| 3 | 1 |

*3 rows*

> **DIALECT: Date arithmetic** In PostgreSQL write `login_date - (rn * INTERVAL '1 day')` or `login_date - rn::int`. In SQL Server use `DATEADD(day, -rn, login_date)`. In MySQL use `DATE_SUB(login_date, INTERVAL rn DAY)`. The logic is identical.

## 25.3 Funnel analysis

**The problem:** at which step do users drop out? Count the **distinct users** who reached each step, then compare each step with the first and with the previous one.

```sql
WITH steps AS (
    SELECT event,
           COUNT(DISTINCT user_id) AS users,
           CASE event WHEN 'view' THEN 1 WHEN 'add_to_cart' THEN 2
                      WHEN 'checkout' THEN 3 ELSE 4 END AS step
    FROM app_events
    GROUP BY event
)
SELECT step, event, users,
       ROUND(100.0 * users / FIRST_VALUE(users) OVER (ORDER BY step), 1) AS pct_of_start,
       ROUND(100.0 * users / LAG(users) OVER (ORDER BY step), 1)         AS pct_of_previous_step
FROM steps
ORDER BY step;
```

| step | event | users | pct_of_start | pct_of_previous_step |
|---|---|---|---|---|
| 1 | view | 10 | 100.0 | NULL |
| 2 | add_to_cart | 7 | 70.0 | 70.0 |
| 3 | checkout | 5 | 50.0 | 71.4 |
| 4 | purchase | 3 | 30.0 | 60.0 |

*4 rows*

Read the funnel as a story: of the users who **viewed** an item, 70% added something to the cart, 50% of all viewers reached checkout, and 30% paid. The step with the weakest “percent of previous” is where to investigate first.

How long do buyers take from first view to purchase?

```sql
SELECT user_id,
       CAST(ROUND((julianday(MAX(CASE WHEN event = 'purchase' THEN event_time END))
                 - julianday(MIN(CASE WHEN event = 'view'     THEN event_time END))) * 1440) AS INTEGER) AS minutes_to_buy
FROM app_events
GROUP BY user_id
HAVING SUM(CASE WHEN event = 'purchase' THEN 1 ELSE 0 END) > 0
ORDER BY user_id;
```

| user_id | minutes_to_buy |
|---|---|
| 1 | 12 |
| 2 | 25 |
| 3 | 18 |

*3 rows*

> **WARN: Strict versus loose funnels** This funnel counts users who *ever* did each step. A strict funnel also requires the steps to happen **in order** and within a time window. Decide which one the business means before you report a number.

## 25.4 Sessionization

**The problem:** raw events have timestamps but no “visit” concept. Define a **session** as a run of events where no two events are more than 30 minutes apart. A new session starts whenever the gap from the previous event exceeds 30 minutes.

First, give user 1 a second visit in the evening:

```sql
INSERT INTO app_events VALUES
  (1, 'view',     '2026-04-01 18:00'),
  (1, 'purchase', '2026-04-01 18:05');
```

*OK* (2 rows affected)

**The trick:** flag each event that *starts* a session (no previous event, or a gap over 30 minutes), then take a running `SUM` of those flags to number the sessions.

```sql
WITH flagged AS (
    SELECT user_id, event, event_time,
           CASE
             WHEN LAG(event_time) OVER (PARTITION BY user_id ORDER BY event_time) IS NULL
               OR (julianday(event_time)
                   - julianday(LAG(event_time) OVER (PARTITION BY user_id ORDER BY event_time))) * 1440 > 30
             THEN 1 ELSE 0
           END AS starts_session
    FROM app_events
),
numbered AS (
    SELECT *, SUM(starts_session) OVER (PARTITION BY user_id ORDER BY event_time) AS session_no
    FROM flagged
)
SELECT user_id, session_no,
       MIN(event_time) AS session_start,
       MAX(event_time) AS session_end,
       COUNT(*)        AS events
FROM numbered
GROUP BY user_id, session_no
ORDER BY user_id, session_no
LIMIT 5;
```

| user_id | session_no | session_start | session_end | events |
|---|---|---|---|---|
| 1 | 1 | 2026-04-01 10:00 | 2026-04-01 10:12 | 4 |
| 1 | 2 | 2026-04-01 18:00 | 2026-04-01 18:05 | 2 |
| 2 | 1 | 2026-04-01 11:30 | 2026-04-01 11:55 | 4 |
| 3 | 1 | 2026-04-02 09:15 | 2026-04-02 09:33 | 4 |
| 4 | 1 | 2026-04-02 14:00 | 2026-04-02 14:25 | 3 |

*5 rows*

User 1 now has two sessions: a four-event morning visit and a two-event evening visit.

## 25.5 Cohort retention

**The problem:** of the people who first showed up on a given day (the **cohort**), what share came back on later days? Define each user’s cohort as their first login day, then measure activity by “days since first login”.

```sql
WITH first_login AS (
    SELECT user_id, MIN(login_date) AS cohort_day
    FROM logins
    GROUP BY user_id
)
SELECT f.cohort_day,
       COUNT(DISTINCT f.user_id) AS cohort_size,
       COUNT(DISTINCT CASE WHEN l.login_date = date(f.cohort_day, '+1 day') THEN f.user_id END) AS back_on_day_1,
       ROUND(100.0 * COUNT(DISTINCT CASE WHEN l.login_date = date(f.cohort_day, '+1 day') THEN f.user_id END)
             / COUNT(DISTINCT f.user_id), 1) AS day_1_retention_pct
FROM first_login f
JOIN logins l ON l.user_id = f.user_id
GROUP BY f.cohort_day
ORDER BY f.cohort_day;
```

| cohort_day | cohort_size | back_on_day_1 | day_1_retention_pct |
|---|---|---|---|
| 2026-04-01 | 2 | 1 | 50.0 |
| 2026-04-02 | 1 | 0 | 0.0 |

*2 rows*

Generalise to every day offset to build a **retention table**: active users by days since first login.

```sql
WITH first_login AS (
    SELECT user_id, MIN(login_date) AS cohort_day
    FROM logins
    GROUP BY user_id
)
SELECT CAST(julianday(l.login_date) - julianday(f.cohort_day) AS INTEGER) AS days_since_first,
       COUNT(DISTINCT l.user_id) AS active_users
FROM logins l
JOIN first_login f ON f.user_id = l.user_id
GROUP BY days_since_first
ORDER BY days_since_first;
```

| days_since_first | active_users |
|---|---|
| 0 | 3 |
| 1 | 1 |
| 2 | 2 |
| 3 | 1 |
| 4 | 2 |
| 5 | 2 |
| 6 | 1 |
| 8 | 1 |

*8 rows*

With real data this table, pivoted by cohort, is the familiar retention triangle. A day-1 and day-7 number per cohort is the most common headline metric.

## 25.6 Market basket: what is bought together?

**The problem:** find pairs of products that appear in the same order. **The trick:** self-join `order_items` on the same `order_id`, and use `a.product_id < b.product_id` so each pair appears once and nothing pairs with itself.

```sql
SELECT p1.name AS item_a,
       p2.name AS item_b,
       COUNT(*) AS orders_together,
       ROUND(100.0 * COUNT(*) / (SELECT COUNT(*) FROM orders), 1) AS support_pct
FROM order_items a
JOIN order_items b ON b.order_id = a.order_id AND a.product_id < b.product_id
JOIN products p1   ON p1.product_id = a.product_id
JOIN products p2   ON p2.product_id = b.product_id
GROUP BY p1.name, p2.name
ORDER BY orders_together DESC, item_a, item_b
LIMIT 5;
```

| item_a | item_b | orders_together | support_pct |
|---|---|---|---|
| Cappuccino | Blueberry Muffin | 3 | 25.0 |
| Espresso | Blueberry Muffin | 2 | 16.7 |
| Cappuccino | Butter Croissant | 1 | 8.3 |
| Cappuccino | Veg Sandwich | 1 | 8.3 |
| Cold Brew | Veg Sandwich | 1 | 8.3 |

*5 rows*

*Support* is the share of all orders containing the pair. Use the result for combo menus and shelf placement.

## 25.7 RFM customer segmentation

**RFM** scores each customer on **R**ecency (days since last order), **F**requency (number of orders) and **M**onetary value (total spend). Use `NTILE` to bucket each measure into three score bands, then label segments. “Today” is fixed at 7 April 2026.

```sql
WITH rfm AS (
    SELECT c.name,
           CAST(julianday('2026-04-07') - julianday(MAX(o.order_date)) AS INTEGER) AS recency_days,
           COUNT(DISTINCT o.order_id)  AS frequency,
           SUM(oi.quantity * p.price)  AS monetary
    FROM customers c
    JOIN orders o       ON o.customer_id = c.customer_id
    JOIN order_items oi ON oi.order_id   = o.order_id
    JOIN products p     ON p.product_id  = oi.product_id
    GROUP BY c.customer_id, c.name
),
scored AS (
    SELECT *,
           NTILE(3) OVER (ORDER BY recency_days DESC) AS r,
           NTILE(3) OVER (ORDER BY frequency)         AS f,
           NTILE(3) OVER (ORDER BY monetary)          AS m
    FROM rfm
)
SELECT name, recency_days, frequency, monetary, r, f, m,
       CASE WHEN r + f + m >= 8 THEN 'Champion'
            WHEN r + f + m >= 6 THEN 'Loyal'
            WHEN r = 1          THEN 'At risk'
            ELSE 'Developing' END AS segment
FROM scored
ORDER BY monetary DESC;
```

| name | recency_days | frequency | monetary | r | f | m | segment |
|---|---|---|---|---|---|---|---|
| Aisha Khan | 1 | 4 | 1600 | 3 | 3 | 3 | Champion |
| Sara Lee | 2 | 2 | 670 | 2 | 3 | 3 | Champion |
| Ravi Menon | 2 | 2 | 630 | 1 | 2 | 2 | At risk |
| Tara Das | 0 | 1 | 390 | 3 | 2 | 2 | Loyal |
| Meera Nair | 3 | 1 | 360 | 1 | 1 | 1 | At risk |
| Dev Patel | 4 | 1 | 340 | 1 | 1 | 1 | At risk |
| Omar Sheikh | 1 | 1 | 270 | 2 | 1 | 1 | Developing |

*7 rows*

Recency is sorted **descending** so that the most recently active customers get the highest score (3). `NTILE` breaks ties arbitrarily, so with small samples treat the segments as a starting point, not a verdict.

## 25.8 Experiments: did the change work? (A/B test)

Suppose the app showed layout **A** to half the users and layout **B** to the other half. We generate 400 test users deterministically, so every reader gets the same numbers:

```sql
CREATE TABLE ab_test AS
WITH RECURSIVE n(i) AS (
    SELECT 1 UNION ALL SELECT i + 1 FROM n WHERE i < 400
)
SELECT i AS user_id,
       CASE WHEN i % 2 = 0 THEN 'A' ELSE 'B' END AS variant,
       CASE WHEN i % 2 = 0 THEN ((i * 37) % 100 < 30)
            ELSE                ((i * 37) % 100 < 38) END AS converted
FROM n;
```

*OK*

```sql
SELECT variant,
       COUNT(*)                                AS users,
       SUM(converted)                          AS conversions,
       ROUND(100.0 * SUM(converted) / COUNT(*), 1) AS conversion_pct
FROM ab_test
GROUP BY variant;
```

| variant | users | conversions | conversion_pct |
|---|---|---|---|
| A | 200 | 60 | 30.0 |
| B | 200 | 76 | 38.0 |

*2 rows*

B converts at 38% against A’s 30%: an eight-point **lift**. Is it real, or luck? A two-proportion z-test compares the gap with the noise you would expect. The test statistic is *z = (pB - pA) / sqrt(p(1-p)(1/nA + 1/nB))* where *p* is the pooled conversion rate. At the 5% level (two-sided) the result is significant when |z| exceeds 1.96, equivalently when **z squared exceeds 3.84**. We compute z squared so no square root is needed:

```sql
WITH s AS (
    SELECT variant, COUNT(*) AS n, SUM(converted) * 1.0 / COUNT(*) AS p
    FROM ab_test GROUP BY variant
),
a AS (SELECT n AS n_a, p AS p_a FROM s WHERE variant = 'A'),
b AS (SELECT n AS n_b, p AS p_b FROM s WHERE variant = 'B'),
pooled AS (SELECT SUM(converted) * 1.0 / COUNT(*) AS p FROM ab_test)
SELECT ROUND(p_b - p_a, 3) AS lift,
       ROUND((p_b - p_a) * (p_b - p_a) / (p * (1 - p) * (1.0 / n_a + 1.0 / n_b)), 2) AS z_squared,
       CASE WHEN (p_b - p_a) * (p_b - p_a) / (p * (1 - p) * (1.0 / n_a + 1.0 / n_b)) > 3.84
            THEN 'significant at 5%' ELSE 'not significant at 5%' END AS verdict
FROM a, b, pooled;
```

| lift | z_squared | verdict |
|---|---|---|
| 0.08 | 2.85 | not significant at 5% |

*1 row*

Despite an eight-point lift, **the result is not significant**: with only 200 users per variant, a gap this size can easily arise by chance. The honest conclusion is “promising, collect more data”, not “B wins”. Plan sample size **before** the test, and do not stop the moment the numbers look good (peeking inflates false positives).

> **WARN: SQL computes, you decide** SQL gives you the counts and the statistic. Choosing the metric, the sample size, the test duration and what counts as a meaningful lift are analytical decisions made before you write the query.

## 25.9 Median and percentiles without MEDIAN()

Most databases lack a portable `MEDIAN`. Use window functions: number the rows, then average the middle one or two. The owner’s salary pulls the **average** up, so the median describes a typical employee better:

```sql
WITH ranked AS (
    SELECT salary,
           ROW_NUMBER() OVER (ORDER BY salary) AS rn,
           COUNT(*)     OVER ()                AS cnt
    FROM staff
)
SELECT AVG(salary) AS median_salary,
       (SELECT AVG(salary) FROM staff) AS mean_salary
FROM ranked
WHERE rn IN ((cnt + 1) / 2, (cnt + 2) / 2);
```

| median_salary | mean_salary |
|---|---|
| 30500.0 | 44500.0 |

*1 row*

For an odd count the two positions are equal and you get the middle value; for an even count they are the two middle values, averaged.

> **DIALECT: Built-in medians** PostgreSQL and Oracle have `PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY salary)`; SQL Server has `PERCENTILE_CONT ... OVER`; MySQL has no built-in median (use the window approach).

## 25.10 Unpivoting: wide to long

Reports often arrive **wide** (one column per quarter) while analysis wants **long** (one row per quarter). `UNION ALL` stacks the columns into rows:

```sql
WITH wide AS (
    SELECT 'Coffee' AS category, 10 AS q1, 12 AS q2, 9 AS q3, 15 AS q4
    UNION ALL
    SELECT 'Tea', 4, 5, 6, 5
)
SELECT category, 'Q1' AS quarter, q1 AS sales FROM wide
UNION ALL SELECT category, 'Q2', q2 FROM wide
UNION ALL SELECT category, 'Q3', q3 FROM wide
UNION ALL SELECT category, 'Q4', q4 FROM wide
ORDER BY category, quarter;
```

| category | quarter | sales |
|---|---|---|
| Coffee | Q1 | 10 |
| Coffee | Q2 | 12 |
| Coffee | Q3 | 9 |
| Coffee | Q4 | 15 |
| Tea | Q1 | 4 |
| Tea | Q2 | 5 |
| Tea | Q3 | 6 |
| Tea | Q4 | 5 |

*8 rows*

The reverse direction (long to wide) is the conditional-aggregation pivot from Chapter 11.

> **DIALECT: UNPIVOT** SQL Server and Oracle offer an `UNPIVOT` operator; PostgreSQL can use `CROSS JOIN LATERAL (VALUES ...)`. `UNION ALL` works everywhere.

## 25.11 Common mistakes

- **Counting events instead of users** in funnels and retention (use `COUNT(DISTINCT user_id)`).
- **Mixing time zones or cut-off dates** between cohorts.
- **Joining sessions or events to orders without watching for fan-out.**
- **Declaring an A/B winner without a significance check,** or stopping early when the numbers look good.
- **Over-reading small samples,** including RFM segments built on a handful of customers.
- **Using `ROW_NUMBER` ties carelessly** in gaps-and-islands: dates must be unique per user (use `DISTINCT` first if not).

## 25.12 Interview corner

> **INTERVIEW: Q1. How do you find consecutive login streaks?** Gaps and islands: ROW_NUMBER per user ordered by date, subtract it from the date to get a constant key per streak, then GROUP BY user and key with MIN, MAX and COUNT.

> **INTERVIEW: Q2. How would you compute a conversion funnel?** Count distinct users at each ordered step, then compare each count with the first step and the previous step, optionally enforcing order and time windows.

> **INTERVIEW: Q3. How do you sessionize events?** Use LAG to find the time since the previous event, flag a new session when the gap exceeds a threshold, and take a running SUM of the flags as the session number.

> **INTERVIEW: Q4. How do you calculate retention?** Define cohorts by first activity date, then count distinct users from each cohort active N days later, divided by cohort size.

> **INTERVIEW: Q5. How do you find products frequently bought together?** Self-join the order items table on order id with a.product_id < b.product_id, group by the pair and count.

> **INTERVIEW: Q6. How do you compute a median in SQL?** Number rows with ROW_NUMBER, count them with COUNT(*) OVER (), and average the row(s) at (cnt+1)/2 and (cnt+2)/2, or use PERCENTILE_CONT where available.

## 25.13 Mini-lab

1. List each user’s **number of distinct login days** and their first and last login.
2. What percentage of `app_events` users reached `checkout` but never `purchase`?
3. Which product pair appears together in the **most** orders (name both)?
4. For `ab_test`, what is the overall conversion rate, and how many users are in each variant?
5. Show the **median** product price.

### Answer key

```sql
SELECT user_id,
       COUNT(DISTINCT login_date) AS login_days,
       MIN(login_date)            AS first_login,
       MAX(login_date)            AS last_login
FROM logins
GROUP BY user_id
ORDER BY user_id;
```

| user_id | login_days | first_login | last_login |
|---|---|---|---|
| 1 | 6 | 2026-04-01 | 2026-04-09 |
| 2 | 6 | 2026-04-01 | 2026-04-07 |
| 3 | 1 | 2026-04-02 | 2026-04-02 |

*3 rows*

```sql
SELECT ROUND(100.0 * COUNT(DISTINCT CASE WHEN a.event = 'checkout'
                 AND NOT EXISTS (SELECT 1 FROM app_events p
                                 WHERE p.user_id = a.user_id AND p.event = 'purchase')
                 THEN a.user_id END)
       / COUNT(DISTINCT a.user_id), 1) AS pct_abandoned_at_checkout
FROM app_events a;
```

| pct_abandoned_at_checkout |
|---|
| 20.0 |

*1 row*

```sql
SELECT p1.name AS item_a, p2.name AS item_b, COUNT(*) AS orders_together
FROM order_items a
JOIN order_items b ON b.order_id = a.order_id AND a.product_id < b.product_id
JOIN products p1 ON p1.product_id = a.product_id
JOIN products p2 ON p2.product_id = b.product_id
GROUP BY p1.name, p2.name
ORDER BY orders_together DESC, item_a, item_b
LIMIT 1;
```

| item_a | item_b | orders_together |
|---|---|---|
| Cappuccino | Blueberry Muffin | 3 |

*1 row*

```sql
SELECT variant, COUNT(*) AS users,
       (SELECT ROUND(100.0 * SUM(converted) / COUNT(*), 1) FROM ab_test) AS overall_pct
FROM ab_test
GROUP BY variant;
```

| variant | users | overall_pct |
|---|---|---|
| A | 200 | 34.0 |
| B | 200 | 34.0 |

*2 rows*

```sql
WITH ranked AS (
    SELECT price, ROW_NUMBER() OVER (ORDER BY price) AS rn, COUNT(*) OVER () AS cnt
    FROM products
)
SELECT AVG(price) AS median_price
FROM ranked
WHERE rn IN ((cnt + 1) / 2, (cnt + 2) / 2);
```

| median_price |
|---|
| 125.0 |

*1 row*

## 25.14 Recap

- **Gaps and islands:** date minus `ROW_NUMBER` labels each streak.
- **Funnels:** distinct users per ordered step; compare with start and previous step.
- **Sessionization:** `LAG` for gaps, flag session starts, running `SUM` for session numbers.
- **Retention:** cohort by first activity, count distinct users active N days later.
- **Market basket:** self-join on order with `a.id < b.id`.
- **RFM:** `NTILE` scores on recency, frequency and monetary value.
- **A/B tests:** compare rates, but check significance and sample size.
- **Median:** `ROW_NUMBER` plus the middle row(s); **unpivot:** `UNION ALL`.

**Up next, Chapter 26:** Real business SQL scenarios.


---

# Chapter 26: Real Business SQL Scenarios

meta: Expert | 30 min | Part 4 | From a vague business question to a trustworthy number

## 26.1 SQL is the easy part

> **STORY: Back at the café** Kavya does not say “write me a LEFT JOIN with a window function.” She says “How are we doing?” Turning a fuzzy request into a correct, checkable query is the real skill of a data analyst. This chapter walks through five realistic scenarios, each following the same workflow.

### The five-question workflow

1. **What decision will this number support?** (This sets the level of detail and the definition of terms.)
2. **What is the grain?** One row per what: per order, per customer, per day, per product?
3. **Which tables hold the pieces,** and how do they join without multiplying rows?
4. **What could go wrong?** NULLs, duplicates, missing days, double counting, time zones.
5. **How will I check it?** Tie totals back to a known figure.

Most wrong numbers in business come from a wrong **grain** or an unchecked **join**, not from syntax errors.

## 26.2 Scenario 1: the daily KPI table

**Request:** “Give me a daily dashboard: orders, units, revenue, average order value, and new customers, for 1 to 7 April.”

**Grain:** one row per day. **Plan:** total each order first (one row per order), then summarise per day, then attach new-customer counts. Aggregating orders *before* the join to customers avoids fan-out.

```sql
WITH order_totals AS (
    SELECT o.order_id, o.order_date,
           SUM(oi.quantity)           AS units,
           SUM(oi.quantity * p.price) AS revenue
    FROM orders o
    JOIN order_items oi ON oi.order_id  = o.order_id
    JOIN products p     ON p.product_id = oi.product_id
    GROUP BY o.order_id, o.order_date
),
daily AS (
    SELECT order_date,
           COUNT(*)     AS orders,
           SUM(units)   AS units,
           SUM(revenue) AS revenue
    FROM order_totals
    GROUP BY order_date
),
signups AS (
    SELECT joined_on AS day, COUNT(*) AS new_customers
    FROM customers
    GROUP BY joined_on
)
SELECT d.order_date AS day,
       d.orders,
       d.units,
       d.revenue,
       ROUND(1.0 * d.revenue / d.orders, 1) AS avg_order_value,
       COALESCE(s.new_customers, 0)         AS new_customers
FROM daily d
LEFT JOIN signups s ON s.day = d.order_date
ORDER BY d.order_date;
```

| day | orders | units | revenue | avg_order_value | new_customers |
|---|---|---|---|---|---|
| 2026-04-01 | 2 | 5 | 680 | 340.0 | 0 |
| 2026-04-02 | 2 | 6 | 770 | 385.0 | 0 |
| 2026-04-03 | 1 | 2 | 340 | 340.0 | 0 |
| 2026-04-04 | 2 | 6 | 710 | 355.0 | 0 |
| 2026-04-05 | 2 | 4 | 650 | 325.0 | 1 |
| 2026-04-06 | 2 | 5 | 720 | 360.0 | 0 |
| 2026-04-07 | 1 | 3 | 390 | 390.0 | 0 |

*7 rows*

**Check it:** the daily revenue must add up to the overall total.

```sql
SELECT (SELECT SUM(oi.quantity * p.price)
        FROM order_items oi JOIN products p ON p.product_id = oi.product_id) AS overall_revenue;
```

| overall_revenue |
|---|
| 4260 |

*1 row*

The seven daily revenues (680, 770, 340, 710, 650, 720 and 390) add to the same figure. If they did not, a join would be dropping or duplicating rows.

## 26.3 Scenario 2: the customer scorecard

**Request:** “For each customer: when they started ordering, how often they order, how much they spend, and how many days pass between orders.”

**Grain:** one row per customer. The gap between orders needs the previous order date per customer, a job for `LAG`.

```sql
WITH order_totals AS (
    SELECT o.order_id, o.customer_id, o.order_date,
           SUM(oi.quantity * p.price) AS total
    FROM orders o
    JOIN order_items oi ON oi.order_id  = o.order_id
    JOIN products p     ON p.product_id = oi.product_id
    GROUP BY o.order_id, o.customer_id, o.order_date
),
with_gaps AS (
    SELECT *,
           julianday(order_date)
             - julianday(LAG(order_date) OVER (PARTITION BY customer_id ORDER BY order_date)) AS days_since_prev
    FROM order_totals
)
SELECT c.name,
       MIN(w.order_date)             AS first_order,
       MAX(w.order_date)             AS last_order,
       COUNT(*)                      AS orders,
       SUM(w.total)                  AS revenue,
       ROUND(AVG(w.days_since_prev), 1) AS avg_days_between_orders
FROM with_gaps w
JOIN customers c ON c.customer_id = w.customer_id
GROUP BY c.customer_id, c.name
ORDER BY revenue DESC;
```

| name | first_order | last_order | orders | revenue | avg_days_between_orders |
|---|---|---|---|---|---|
| Aisha Khan | 2026-04-01 | 2026-04-06 | 4 | 1600 | 1.7 |
| Sara Lee | 2026-04-02 | 2026-04-05 | 2 | 670 | 3.0 |
| Ravi Menon | 2026-04-01 | 2026-04-05 | 2 | 630 | 4.0 |
| Tara Das | 2026-04-07 | 2026-04-07 | 1 | 390 | NULL |
| Meera Nair | 2026-04-04 | 2026-04-04 | 1 | 360 | NULL |
| Dev Patel | 2026-04-03 | 2026-04-03 | 1 | 340 | NULL |
| Omar Sheikh | 2026-04-06 | 2026-04-06 | 1 | 270 | NULL |

*7 rows*

Customers with a single order show `NULL` for the gap: there is no second order to measure against, and `AVG` skips NULLs. That is the correct behaviour; do not replace it with 0.

## 26.4 Scenario 3: menu engineering

**Request:** “Which products should we promote, rework or drop?” A classic restaurant framework compares each item’s **popularity** (units sold) with its **contribution** (revenue), against the menu average.

|  | Revenue above average | Revenue below average |
|---|---|---|
| **Units above average** | Star | Workhorse |
| **Units below average** | Puzzle | Dog |

```sql
WITH product_sales AS (
    SELECT p.name,
           SUM(oi.quantity)           AS units,
           SUM(oi.quantity * p.price) AS revenue
    FROM products p
    LEFT JOIN order_items oi ON oi.product_id = p.product_id
    GROUP BY p.product_id, p.name
),
benchmarked AS (
    SELECT *,
           AVG(units)   OVER () AS avg_units,
           AVG(revenue) OVER () AS avg_revenue
    FROM product_sales
)
SELECT name, units, revenue,
       CASE WHEN units >= avg_units AND revenue >= avg_revenue THEN 'Star'
            WHEN units >= avg_units                            THEN 'Workhorse'
            WHEN revenue >= avg_revenue                        THEN 'Puzzle'
            ELSE 'Dog' END AS category
FROM benchmarked
ORDER BY revenue DESC;
```

| name | units | revenue | category |
|---|---|---|---|
| Cappuccino | 7 | 1120 | Star |
| Blueberry Muffin | 6 | 660 | Star |
| Cold Brew | 3 | 570 | Puzzle |
| Veg Sandwich | 3 | 540 | Puzzle |
| Butter Croissant | 4 | 520 | Workhorse |
| Espresso | 4 | 480 | Workhorse |
| Masala Chai | 3 | 270 | Dog |
| Green Tea | 1 | 100 | Dog |

*8 rows*

Note the `LEFT JOIN` from `products`: a product that never sold must still appear (with NULL units) so it is not silently excluded from the analysis.

> **WARN: Revenue is not profit** Without ingredient costs this matrix ranks by revenue, not margin. Say so in the report. The framework works best with a margin column; the SQL is the same with `revenue - cost`.

## 26.5 Scenario 4: a data quality audit

**Request:** “Before we trust any of these reports, check the data.” Each check is a query that should return **zero** failing rows. Stack them into one report with `UNION ALL`:

```sql
SELECT 'order lines pointing at unknown products' AS check_name, COUNT(*) AS failing_rows
FROM order_items oi LEFT JOIN products p ON p.product_id = oi.product_id
WHERE p.product_id IS NULL
UNION ALL
SELECT 'orders with no items', COUNT(*)
FROM orders o LEFT JOIN order_items oi ON oi.order_id = o.order_id
WHERE oi.order_id IS NULL
UNION ALL
SELECT 'non-positive quantities', COUNT(*)
FROM order_items WHERE quantity <= 0
UNION ALL
SELECT 'duplicate emails (ignoring case)', COUNT(*)
FROM (SELECT LOWER(email) FROM customer_contacts
      WHERE email IS NOT NULL GROUP BY LOWER(email) HAVING COUNT(*) > 1)
UNION ALL
SELECT 'orders placed before the customer joined', COUNT(*)
FROM orders o JOIN customers c ON c.customer_id = o.customer_id
WHERE o.order_date < c.joined_on
UNION ALL
SELECT 'customers with no email on file', COUNT(*)
FROM customer_contacts WHERE email IS NULL;
```

| check_name | failing_rows |
|---|---|
| order lines pointing at unknown products | 0 |
| orders with no items | 0 |
| non-positive quantities | 0 |
| duplicate emails (ignoring case) | 0 |
| orders placed before the customer joined | 0 |
| customers with no email on file | 1 |

*6 rows*

Five checks pass; one customer has no email. Some failures are **bugs** (fix the data), others are **facts** (a missing email is simply missing). Decide which is which, and report both. Run the audit again whenever new data loads.

A **completeness** profile shows how much of each column is filled in:

```sql
SELECT COUNT(*)                                          AS contacts,
       ROUND(100.0 * COUNT(email) / COUNT(*), 1)         AS email_filled_pct,
       ROUND(100.0 * COUNT(phone) / COUNT(*), 1)         AS phone_filled_pct
FROM customer_contacts;
```

| contacts | email_filled_pct | phone_filled_pct |
|---|---|---|
| 8 | 87.5 | 62.5 |

*1 row*

## 26.6 Scenario 5: the month-end report

**Request:** “For the last six months of 2025 show revenue, change from the previous month, change from the same month last year, a 3-month average, and the year-to-date total.”

The classic trap: filter **after** the window functions. If you filter to the last six months first, `LAG(revenue, 12)` has no earlier rows to look at and returns NULL. Compute on the full history inside a CTE, then filter in the outer query.

```sql
WITH metrics AS (
    SELECT month,
           revenue,
           LAG(revenue, 1)  OVER (ORDER BY month) AS prev_month,
           LAG(revenue, 12) OVER (ORDER BY month) AS same_month_last_year,
           AVG(revenue) OVER (ORDER BY month ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) AS avg_3m,
           SUM(revenue) OVER (PARTITION BY SUBSTR(month, 1, 4) ORDER BY month)         AS ytd
    FROM monthly_sales
)
SELECT month,
       revenue,
       ROUND(100.0 * (revenue - prev_month) / prev_month, 1)                 AS mom_pct,
       ROUND(100.0 * (revenue - same_month_last_year) / same_month_last_year, 1) AS yoy_pct,
       ROUND(avg_3m, 0)                                                      AS avg_3m,
       ytd
FROM metrics
WHERE month >= '2025-07'
ORDER BY month;
```

| month | revenue | mom_pct | yoy_pct | avg_3m | ytd |
|---|---|---|---|---|---|
| 2025-07 | 96000 | -3.0 | 10.3 | 99333.0 | 665000 |
| 2025-08 | 101000 | 5.2 | 11.0 | 98667.0 | 766000 |
| 2025-09 | 106000 | 5.0 | 11.6 | 101000.0 | 872000 |
| 2025-10 | 111000 | 4.7 | 12.1 | 106000.0 | 983000 |
| 2025-11 | 117000 | 5.4 | 12.5 | 111333.0 | 1100000 |
| 2025-12 | 132000 | 12.8 | 11.9 | 120000.0 | 1232000 |

*6 rows*

Compare with the broken version, where the filter runs first:

```sql
SELECT month,
       revenue,
       LAG(revenue, 12) OVER (ORDER BY month) AS same_month_last_year
FROM monthly_sales
WHERE month >= '2025-07'
ORDER BY month
LIMIT 3;
```

| month | revenue | same_month_last_year |
|---|---|---|
| 2025-07 | 96000 | NULL |
| 2025-08 | 101000 | NULL |
| 2025-09 | 106000 | NULL |

*3 rows*

Every comparison is NULL because the 2024 rows were filtered away before `LAG` could see them.

## 26.7 Presenting the result

A number without context is not an answer. For each report:

1. **Lead with the finding** in one sentence (“December revenue was Rs.132,000, up 11.9% on last December”).
2. **State the definition** (“revenue = quantity times list price, before discounts”).
3. **State the scope and date range,** including the “as of” date.
4. **Mention the caveats** you found in the audit (one customer without an email, no cost data).
5. **Suggest a next step** the number supports.

Save the query next to the result so someone can rerun it. Parameterise dates instead of hard-coding them where you can.

## 26.8 Common mistakes

- **Starting to write SQL before agreeing the definition** (“active customer”, “revenue”, “week”).
- **Wrong grain,** so counts are multiplied by a join.
- **Filtering before window functions** that need history.
- **Inner joining away rows** you wanted to keep (products that never sold, days with no orders).
- **Not reconciling to a known total.**
- **Hard-coding dates and magic numbers** without saying so.
- **Reporting without caveats.**

## 26.9 Interview corner

> **INTERVIEW: Q1. Revenue in the report does not match finance. How do you investigate?** Compare definitions first (gross or net, refunds, tax, time zone, date field). Then reconcile at a coarse level (total, then month, then day), find the first level where numbers diverge, and look for join fan-out, missing rows and filters.

> **INTERVIEW: Q2. How do you check a query is correct?** Reconcile totals with an independent source, test on a small subset you can verify by hand, check row counts before and after joins, and look at edge cases (NULLs, ties, empty groups).

> **INTERVIEW: Q3. How do you handle days with no data in a time-series report?** Generate a calendar (recursive CTE or calendar table) and LEFT JOIN the data onto it, using COALESCE for zeros.

> **INTERVIEW: Q4. Walk me through building a customer scorecard.** Define the grain (one row per customer), aggregate orders first to avoid fan-out, use LAG for gaps between orders, join to the customer table last, and verify totals.

## 26.10 Mini-lab

1. Build a **weekday report**: orders and revenue per day of the week (hint: `strftime('%w', ...)`).
2. For each outlet, show payroll and head-count, plus its share of total payroll.
3. List the **top 2 products by revenue within each category** (ROW_NUMBER).
4. Write an audit check that finds feedback rows whose `order_id` does not exist in `orders`.
5. Using `monthly_sales`, show the best month of each year.

### Answer key

```sql
SELECT strftime('%w', o.order_date) AS weekday_no,
       COUNT(DISTINCT o.order_id)   AS orders,
       SUM(oi.quantity * p.price)   AS revenue
FROM orders o
JOIN order_items oi ON oi.order_id  = o.order_id
JOIN products p     ON p.product_id = oi.product_id
GROUP BY strftime('%w', o.order_date)
ORDER BY weekday_no;
```

| weekday_no | orders | revenue |
|---|---|---|
| 0 | 2 | 650 |
| 1 | 2 | 720 |
| 2 | 1 | 390 |
| 3 | 2 | 680 |
| 4 | 2 | 770 |
| 5 | 1 | 340 |
| 6 | 2 | 710 |

*7 rows*

```sql
SELECT outlet,
       COUNT(*)    AS headcount,
       SUM(salary) AS payroll,
       ROUND(100.0 * SUM(salary) / (SELECT SUM(salary) FROM staff), 1) AS pct_of_payroll
FROM staff
GROUP BY outlet
ORDER BY payroll DESC;
```

| outlet | headcount | payroll | pct_of_payroll |
|---|---|---|---|
| Pune | 5 | 179000 | 40.2 |
| Mumbai | 4 | 146000 | 32.8 |
| HQ | 1 | 120000 | 27.0 |

*3 rows*

```sql
WITH rev AS (
    SELECT p.category, p.name, SUM(oi.quantity * p.price) AS revenue
    FROM order_items oi
    JOIN products p ON p.product_id = oi.product_id
    GROUP BY p.category, p.name
),
ranked AS (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY category ORDER BY revenue DESC) AS rn
    FROM rev
)
SELECT category, name, revenue
FROM ranked
WHERE rn <= 2
ORDER BY category, revenue DESC;
```

| category | name | revenue |
|---|---|---|
| Bakery | Blueberry Muffin | 660 |
| Bakery | Butter Croissant | 520 |
| Coffee | Cappuccino | 1120 |
| Coffee | Cold Brew | 570 |
| Food | Veg Sandwich | 540 |
| Tea | Masala Chai | 270 |
| Tea | Green Tea | 100 |

*7 rows*

```sql
SELECT COUNT(*) AS orphaned_feedback
FROM feedback f
LEFT JOIN orders o ON o.order_id = f.order_id
WHERE o.order_id IS NULL;
```

| orphaned_feedback |
|---|
| 0 |

*1 row*

```sql
SELECT month, revenue
FROM (SELECT month, revenue,
             ROW_NUMBER() OVER (PARTITION BY SUBSTR(month, 1, 4) ORDER BY revenue DESC) AS rn
      FROM monthly_sales)
WHERE rn = 1
ORDER BY month;
```

| month | revenue |
|---|---|
| 2024-12 | 118000 |
| 2025-12 | 132000 |

*2 rows*

## 26.11 Recap

- Start with the decision, the definition and the **grain** before writing SQL.
- Aggregate to the right level **before** joining; keep LEFT JOINs where missing rows matter.
- Filter after window functions that need history.
- Reconcile every number to a known total; build repeatable data-quality checks.
- Report the finding, the definition, the scope, the caveats and a next step.

**Up next, Chapter 27:** SQL interview preparation.


---

# Part 5: Case Studies

meta: Practice | 10 cases | Part 5 | Real business problems, full schema, solution and insight

##  How to read a case study

A SQL **question** tests whether your query runs. A **case study** tests whether you can own a decision. Each case in this part follows the same shape, so you always know where you are:

1. **Business problem:** who needs what, and why it matters.
2. **Dataset and schema:** the tables, with the data we use (rebuilt so every figure in the write-up can be reproduced).
3. **Explore first:** look at the data before you aggregate it.
4. **Solution:** the query, run for real, with its output.
5. **Explanation:** the query step by step.
6. **So what?:** the business insight, in plain language.
7. **Interview lens:** the follow-up questions an interviewer asks next, with the points a strong answer covers.
8. **Go deeper:** one extension query, so you practise beyond the reference solution.

##  The six habits that solve any case study

1. **Restate the grain.** One output row equals one what? Write it down first; every GROUP BY and join must serve that grain.
2. **Explore before you aggregate.** Eyeball each table: NULL join keys, orphan keys, date coverage. Ten minutes here saves an hour of debugging.
3. **Hand-trace one entity end to end.** Compute one row’s answer by hand, then demand that your query agrees. Trust the trace, not the query.
4. **Build incrementally and validate each CTE.** Run each CTE alone and reconcile counts before stacking the next one.
5. **Pressure-test boundaries and empties.** Probe cutoffs, zero-activity entities, ties and empty results.
6. **Recommend, do not just report.** End with a decision, an owner and what would change your mind. No recommendation, no case study.

> **TIP: Dialect** The reference solutions use SQLite syntax (`STRFTIME`, `JULIANDAY`), the same engine as the sqlint.com playground. Chapters 12 to 14 list the equivalents in PostgreSQL, MySQL and SQL Server.

##  The ten cases

| Group | Cases |
|---|---|
| A. Revenue and sales | 1 Monthly revenue, 2 Quota attainment, 3 Sales commission |
| B. Customers and retention | 4 RFM segmentation, 5 Cohort retention |
| C. Product and marketing | 6 Conversion funnel, 7 Multi-touch attribution |
| D. Operations and supply chain | 8 Stockout prediction |
| E. Risk, finance and people | 9 Fraud velocity, 10 Recursive org hierarchy |


---

# Case Study 1: Monthly Revenue Report

meta: Beginner | 20 min | Group A: Revenue and sales | Company context: Google finance team

## 1.1 Business problem

Google’s finance team is assembling the **quarterly board deck** and needs a month-by-month revenue trend that can survive executive questions. For each calendar month they want **total revenue**, **transaction count** and **average transaction value**, plus the smallest and largest ticket for context.

There are two goals. First, spot **seasonal patterns**. Second, **flag anomalies** before the numbers reach leadership: a month whose revenue moved opposite to its transaction count deserves a footnote, not a surprise question from the board.

With only a handful of transactions per month, discipline matters more than technique. Report observed facts, separate **volume effects** (fewer deals) from **value effects** (smaller deals), and refuse to narrate trends the sample cannot support.

> **NOTE: Grain** One output row per calendar month.

## 1.2 Dataset and schema

One table of transactions. (The 12 rows below are rebuilt to match the figures published with this case.)

```sql
CREATE TABLE transactions (
  transaction_id     INTEGER PRIMARY KEY,
  transaction_amount DECIMAL(10,2),
  transaction_date   DATE
);
INSERT INTO transactions VALUES
 (1,  45000, '2024-01-05'), (2,  50000, '2024-01-15'), (3,  55000, '2024-01-28'),
 (4,  52000, '2024-02-03'), (5,  55000, '2024-02-11'), (6,  57000, '2024-02-19'), (7, 61000, '2024-02-26'),
 (8,  72000, '2024-03-06'), (9,  75000, '2024-03-14'), (10, 78000, '2024-03-27'),
 (11, 85000, '2024-04-09'), (12, 90000, '2024-04-21');
```

*OK* (12 rows affected)

## 1.3 Explore before you aggregate

```sql
SELECT COUNT(*)              AS transactions,
       MIN(transaction_date) AS first_day,
       MAX(transaction_date) AS last_day,
       SUM(transaction_amount) AS total
FROM transactions;
```

| transactions | first_day | last_day | total |
|---|---|---|---|
| 12 | 2024-01-05 | 2024-04-21 | 775000 |

*1 row*

Twelve transactions across four months, and no NULL amounts. The sample is tiny, so every conclusion must be modest.

## 1.4 Solution

```sql
SELECT
  STRFTIME('%Y-%m', transaction_date)       AS month,
  COUNT(transaction_id)                     AS transaction_count,
  ROUND(SUM(transaction_amount), 2)         AS total_revenue,
  ROUND(AVG(transaction_amount), 2)         AS average_transaction_value,
  MIN(transaction_amount)                   AS min_transaction,
  MAX(transaction_amount)                   AS max_transaction
FROM transactions
GROUP BY STRFTIME('%Y-%m', transaction_date)
ORDER BY month ASC;
```

| month | transaction_count | total_revenue | average_transaction_value | min_transaction | max_transaction |
|---|---|---|---|---|---|
| 2024-01 | 3 | 150000.0 | 50000.0 | 45000 | 55000 |
| 2024-02 | 4 | 225000.0 | 56250.0 | 52000 | 61000 |
| 2024-03 | 3 | 225000.0 | 75000.0 | 72000 | 78000 |
| 2024-04 | 2 | 175000.0 | 87500.0 | 85000 | 90000 |

*4 rows*

## 1.5 Explanation

1. `STRFTIME('%Y-%m', transaction_date)` turns each date into its year-month (for example `2024-01`), which defines the groups.
2. `COUNT` counts transactions per month; `SUM` gives total revenue; `AVG` gives the average ticket.
3. `MIN` and `MAX` show the smallest and largest ticket each month, a quick view of **dispersion**.
4. `GROUP BY` the same expression aggregates the rows by month.
5. `ORDER BY month` keeps the months in chronological order, which makes the trend readable.

> **DIALECT: Month grouping** PostgreSQL: `DATE_TRUNC('month', transaction_date)`. MySQL: `DATE_FORMAT(transaction_date, '%Y-%m')`. SQL Server: `FORMAT(transaction_date, 'yyyy-MM')` or `EOMONTH`.

## 1.6 So what? The business insight

Revenue grew **50%** from January (Rs.1.5 lakh) to February and March (Rs.2.25 lakh each). April’s dip to Rs.1.75 lakh is a **volume shortfall** (only two transactions), not a pricing problem: the average ticket rose every single month, from Rs.50,000 to Rs.87,500. Investigate April **pipeline coverage**, not discounting.

## 1.7 Interview lens: on this exact case

> **INTERVIEW: April dips to Rs.1.75L on just 2 transactions. Anomaly worth escalating, or noise?** Separate volume from value. The average ticket rose every month, so the dip is pipeline coverage, not pricing. Escalate it as a pipeline question and attach that evidence.

> **INTERVIEW: You have 12 transactions in total and the board deck goes out tomorrow. What do you refuse to claim?** Small-sample discipline: no seasonality calls and no trendlines from four points. Present the months as observed facts and ask for year-over-year and pipeline data before narrating a story.

> **INTERVIEW: If finance asks whether growth is sustainable, which single cut of the data answers best?** Decompose growth into ticket size versus transaction count. The engine here is bigger deals, fewer of them, so sustainability depends on whether ticket growth repeats.

> **INTERVIEW: The min-to-max spread tightens every month while averages climb. What does that imply?** Converging tickets at rising values suggest a shift toward larger, more standardised deals. It is a strategic claim, so verify it with sales before the board hears it.

> **INTERVIEW: February has the most transactions (4), yet March matches its revenue on 3. Which month was more efficient, and why does it matter?** Revenue per transaction separates sales productivity from headcount luck. March did more with less, and that belongs in the deck.

> **INTERVIEW: There is no cost column. What do you demand before presenting growth as success?** Margins. Rising revenue on exploding acquisition cost is failure in disguise; refuse vanity metrics.

## 1.8 Go deeper: volume effect versus value effect

The interview answers above rest on one idea: a revenue change is **volume** (more or fewer deals) plus **value** (bigger or smaller deals). SQL can split it exactly:

```sql
WITH m AS (
  SELECT STRFTIME('%Y-%m', transaction_date) AS month,
         COUNT(*) AS n,
         SUM(transaction_amount) AS revenue,
         AVG(transaction_amount) AS avg_ticket
  FROM transactions
  GROUP BY STRFTIME('%Y-%m', transaction_date)
),
chg AS (
  SELECT month, n, revenue, avg_ticket,
         LAG(n)          OVER (ORDER BY month) AS prev_n,
         LAG(revenue)    OVER (ORDER BY month) AS prev_revenue,
         LAG(avg_ticket) OVER (ORDER BY month) AS prev_avg
  FROM m
)
SELECT month,
       revenue - prev_revenue                    AS revenue_change,
       ROUND((n - prev_n) * prev_avg, 0)         AS volume_effect,
       ROUND(n * (avg_ticket - prev_avg), 0)     AS value_effect
FROM chg
WHERE prev_n IS NOT NULL
ORDER BY month;
```

| month | revenue_change | volume_effect | value_effect |
|---|---|---|---|
| 2024-02 | 75000 | 50000.0 | 25000.0 |
| 2024-03 | 0 | -56250.0 | 56250.0 |
| 2024-04 | -50000 | -75000.0 | 25000.0 |

*3 rows*

For April: revenue fell Rs.50,000. Losing one transaction cost Rs.75,000 (volume effect), while the bigger average ticket added back Rs.25,000 (value effect). The two effects always add up to the total change, which makes this a reliable footnote for the deck.

## 1.9 Practice

1. Add a column with the **percentage change in revenue** from the previous month.
2. Which month had the highest **revenue per transaction**, and is that the same month as the highest revenue?
3. Write the check an interviewer would want: do the monthly totals add up to the grand total?

### Answer key

```sql
WITH m AS (
  SELECT STRFTIME('%Y-%m', transaction_date) AS month, SUM(transaction_amount) AS revenue
  FROM transactions GROUP BY STRFTIME('%Y-%m', transaction_date)
)
SELECT month, revenue,
       ROUND(100.0 * (revenue - LAG(revenue) OVER (ORDER BY month)) / LAG(revenue) OVER (ORDER BY month), 1) AS pct_change
FROM m
ORDER BY month;
```

| month | revenue | pct_change |
|---|---|---|
| 2024-01 | 150000 | NULL |
| 2024-02 | 225000 | 50.0 |
| 2024-03 | 225000 | 0.0 |
| 2024-04 | 175000 | -22.2 |

*4 rows*

```sql
SELECT STRFTIME('%Y-%m', transaction_date) AS month,
       ROUND(AVG(transaction_amount), 0) AS revenue_per_transaction
FROM transactions
GROUP BY STRFTIME('%Y-%m', transaction_date)
ORDER BY revenue_per_transaction DESC
LIMIT 1;
```

| month | revenue_per_transaction |
|---|---|
| 2024-04 | 87500.0 |

*1 row*

```sql
SELECT (SELECT SUM(transaction_amount) FROM transactions) AS grand_total,
       (SELECT SUM(revenue) FROM (SELECT SUM(transaction_amount) AS revenue
                                  FROM transactions
                                  GROUP BY STRFTIME('%Y-%m', transaction_date))) AS sum_of_months;
```

| grand_total | sum_of_months |
|---|---|
| 775000 | 775000 |

*1 row*

> **TIP: Exercise 2** April has the highest average ticket (Rs.87,500) but not the highest revenue. That mismatch is exactly the volume-versus-value story of this case.

## 1.10 Recap

- Group by an expression that turns dates into months, then report count, total, average and range.
- Always separate **volume** from **value** before explaining a change.
- With few rows, report facts and refuse to claim trends.
- Reconcile the grouped totals to the grand total.


---

# Case Study 2: Sales Quota Attainment

meta: Intermediate | 30 min | Group A: Revenue and sales | Company context: HubSpot sales leadership

## 2.1 Business problem

It is the March review, and HubSpot’s sales leadership needs an honest read on **five reps against identical Rs.5 lakh monthly quotas**: who exceeded, who is on track, who needs a coaching plan, and the uncomfortable question of whether the quotas themselves are fair.

Per rep the query computes **deals closed**, **actual revenue** (won deals in March only), **quota attainment %** and **amount versus quota**. It then adds a **performance rank** (a window function ordering reps by attainment) and a **status**: *Exceeding-Quota* (120% or more), *On-Track* (100% or more), *Below-Target* (75% or more) or *At-Risk*. Ranks 1 and 2 earn **Top-Performer**; ranks 4 and 5 get **Needs-Coaching**.

Read the labels sceptically. A rep can rank #2 and be called a Top-Performer while **missing quota at 90%**: the rank flatters, but the business feels the shortfall. And 36% attainment in one territory may indict the **territory or the quota**, not the rep. Diagnose before coaching.

> **NOTE: Grain** One output row per sales rep, for one month (March 2024).

## 2.2 Dataset and schema

```sql
CREATE TABLE sales_reps (
  rep_id        INTEGER PRIMARY KEY,
  rep_name      TEXT,
  territory     TEXT,
  monthly_quota DECIMAL(10,2)
);
CREATE TABLE deals (
  deal_id         INTEGER PRIMARY KEY,
  rep_id          INTEGER,
  deal_amount     DECIMAL(10,2),
  deal_close_date DATE,
  deal_stage      TEXT,
  FOREIGN KEY (rep_id) REFERENCES sales_reps(rep_id)
);
INSERT INTO sales_reps VALUES
 (1, 'Priya Sharma', 'South',   500000),
 (2, 'Neha Patel',   'West',    500000),
 (3, 'Rajesh Kumar', 'North',   500000),
 (4, 'Anita Das',    'East',    500000),
 (5, 'Vikram Singh', 'Central', 500000);
INSERT INTO deals VALUES
 (1,  1, 200000, '2024-03-04', 'Won'),  (2,  1, 150000, '2024-03-12', 'Won'),  (3,  1, 150000, '2024-03-26', 'Won'),
 (4,  1,  90000, '2024-03-22', 'Lost'),
 (5,  2, 225000, '2024-03-08', 'Won'),  (6,  2, 225000, '2024-03-19', 'Won'),  (7, 2, 300000, '2024-03-29', 'Open'),
 (8,  3, 105000, '2024-03-05', 'Won'),  (9,  3, 105000, '2024-03-13', 'Won'),  (10, 3, 105000, '2024-03-21', 'Won'), (11, 3, 105000, '2024-03-28', 'Won'),
 (12, 3, 120000, '2024-04-03', 'Won'),
 (13, 4, 100000, '2024-03-10', 'Won'),  (14, 4,  85000, '2024-03-24', 'Won'),
 (15, 5,  90000, '2024-03-07', 'Won'),  (16, 5,  90000, '2024-03-25', 'Won'),  (17, 5, 140000, '2024-02-20', 'Won');
```

*OK* (17 rows affected)

## 2.3 Explore before you aggregate

Stages and months matter here, because the solution must keep only **Won** deals **closed in March**:

```sql
SELECT STRFTIME('%Y-%m', deal_close_date) AS month,
       deal_stage,
       COUNT(*)         AS deals,
       SUM(deal_amount) AS amount
FROM deals
GROUP BY STRFTIME('%Y-%m', deal_close_date), deal_stage
ORDER BY month, deal_stage;
```

| month | deal_stage | deals | amount |
|---|---|---|---|
| 2024-02 | Won | 1 | 140000 |
| 2024-03 | Lost | 1 | 90000 |
| 2024-03 | Open | 1 | 300000 |
| 2024-03 | Won | 13 | 1735000 |
| 2024-04 | Won | 1 | 120000 |

*5 rows*

Seventeen deals: some Lost, one Open, and rows from February and April that must **not** count toward March attainment.

## 2.4 The reference solution, and two problems in it

First, the query as published (it builds monthly figures per rep, ranks them, and labels them):

```sql
WITH monthly_sales AS (
  SELECT sr.rep_id, sr.rep_name, sr.territory, sr.monthly_quota,
         COUNT(DISTINCT d.deal_id) AS deals_closed,
         ROUND(SUM(CASE WHEN d.deal_stage = 'Won' THEN d.deal_amount ELSE 0 END), 2) AS actual_revenue,
         ROUND(SUM(CASE WHEN d.deal_stage = 'Won' THEN d.deal_amount ELSE 0 END) / sr.monthly_quota * 100, 1) AS quota_achievement_pct
  FROM sales_reps sr
  LEFT JOIN deals d ON sr.rep_id = d.rep_id
                   AND STRFTIME('%Y-%m', d.deal_close_date) = '2024-03'
  GROUP BY sr.rep_id, sr.rep_name, sr.territory, sr.monthly_quota
),
performance_ranking AS (
  SELECT *,
         ROUND(actual_revenue - monthly_quota, 2) AS amount_vs_quota,
         RANK() OVER (ORDER BY quota_achievement_pct DESC) AS performance_rank,
         CASE WHEN quota_achievement_pct >= 120 THEN 'Exceeding-Quota'
              WHEN quota_achievement_pct >= 100 THEN 'On-Track'
              WHEN quota_achievement_pct >= 75  THEN 'Below-Target'
              ELSE 'At-Risk' END AS performance_status
  FROM monthly_sales
)
SELECT rep_name, territory, deals_closed, actual_revenue, quota_achievement_pct,
       amount_vs_quota, performance_rank, performance_status,
       CASE WHEN performance_rank <= 2 THEN 'Top-Performer'
            WHEN performance_rank >= 4 THEN 'Needs-Coaching'
            ELSE 'Consistent' END AS coaching_recommendation
FROM performance_ranking
ORDER BY performance_rank;
```

| rep_name | territory | deals_closed | actual_revenue | quota_achievement_pct | amount_vs_quota | performance_rank | performance_status | coaching_recommendation |
|---|---|---|---|---|---|---|---|---|
| Priya Sharma | South | 4 | 500000.0 | 100.0 | 0.0 | 1 | On-Track | Top-Performer |
| Neha Patel | West | 3 | 450000.0 | 0.0 | -50000.0 | 2 | At-Risk | Top-Performer |
| Rajesh Kumar | North | 4 | 420000.0 | 0.0 | -80000.0 | 2 | At-Risk | Top-Performer |
| Anita Das | East | 2 | 185000.0 | 0.0 | -315000.0 | 2 | At-Risk | Top-Performer |
| Vikram Singh | Central | 2 | 180000.0 | 0.0 | -320000.0 | 2 | At-Risk | Top-Performer |

*5 rows*

Look at the output. Two things are wrong.

1. **Integer division.** Our rows hold whole-rupee amounts, so `SUM(...) / monthly_quota * 100` divides two integers. SQLite truncates the result: 450,000 / 500,000 becomes `0`, and every rep below quota shows **0%**. (On data stored with paise the same query happens to work, which is how this bug survives review: it bites only when amounts are whole numbers.) The fix is the same as in Case Study 3: multiply by `100.0` first.
2. **Wrong deal count.** `COUNT(DISTINCT d.deal_id)` counts **every** March deal, including Lost and Open ones. Priya shows 4 “deals closed” but won three (the fourth was lost), and Neha shows 3 although she won two (one is still open). Count only Won deals.

The ranks are also nonsense as a result: with every shortfall flattened to 0%, four reps tie for second place.

## 2.5 The corrected solution

```sql
WITH monthly_sales AS (
  SELECT sr.rep_id, sr.rep_name, sr.territory, sr.monthly_quota,
         COUNT(DISTINCT CASE WHEN d.deal_stage = 'Won' THEN d.deal_id END)        AS deals_won,
         COALESCE(SUM(CASE WHEN d.deal_stage = 'Won' THEN d.deal_amount END), 0)  AS actual_revenue
  FROM sales_reps sr
  LEFT JOIN deals d ON sr.rep_id = d.rep_id
                   AND STRFTIME('%Y-%m', d.deal_close_date) = '2024-03'
  GROUP BY sr.rep_id, sr.rep_name, sr.territory, sr.monthly_quota
),
performance_ranking AS (
  SELECT *,
         ROUND(100.0 * actual_revenue / monthly_quota, 1) AS quota_achievement_pct,
         ROUND(actual_revenue - monthly_quota, 2)         AS amount_vs_quota,
         RANK() OVER (ORDER BY actual_revenue * 1.0 / monthly_quota DESC) AS performance_rank
  FROM monthly_sales
)
SELECT rep_name, territory, deals_won, actual_revenue, quota_achievement_pct,
       amount_vs_quota, performance_rank,
       CASE WHEN quota_achievement_pct >= 120 THEN 'Exceeding-Quota'
            WHEN quota_achievement_pct >= 100 THEN 'On-Track'
            WHEN quota_achievement_pct >= 75  THEN 'Below-Target'
            ELSE 'At-Risk' END AS performance_status,
       CASE WHEN performance_rank <= 2 THEN 'Top-Performer'
            WHEN performance_rank >= 4 THEN 'Needs-Coaching'
            ELSE 'Consistent' END AS coaching_recommendation
FROM performance_ranking
ORDER BY performance_rank;
```

| rep_name | territory | deals_won | actual_revenue | quota_achievement_pct | amount_vs_quota | performance_rank | performance_status | coaching_recommendation |
|---|---|---|---|---|---|---|---|---|
| Priya Sharma | South | 3 | 500000 | 100.0 | 0.0 | 1 | On-Track | Top-Performer |
| Neha Patel | West | 2 | 450000 | 90.0 | -50000.0 | 2 | Below-Target | Top-Performer |
| Rajesh Kumar | North | 4 | 420000 | 84.0 | -80000.0 | 3 | Below-Target | Consistent |
| Anita Das | East | 2 | 185000 | 37.0 | -315000.0 | 4 | At-Risk | Needs-Coaching |
| Vikram Singh | Central | 2 | 180000 | 36.0 | -320000.0 | 5 | At-Risk | Needs-Coaching |

*5 rows*

## 2.6 Explanation

1. **Filter inside the join.** The March condition is in the `ON` clause of the LEFT JOIN, so a rep with no March deals would still appear (with zero). Putting it in `WHERE` would remove them (Chapter 15).
2. **Won only, for revenue and for counting.** The `CASE` inside `SUM` and `COUNT` ignores Lost and Open deals. `COALESCE` turns “no won deals” into 0 rather than NULL.
3. **Attainment** is `100.0 * actual / quota`: the decimal literal forces decimal division.
4. **Rank** uses `RANK() OVER (ORDER BY attainment DESC)`; ties would share a rank and skip the next (Chapter 18).
5. **Two CASE ladders** produce the performance status (by thresholds, highest first) and the coaching label (by rank).

> **WARN: Check what a metric counts** Whenever a column is called “closed”, “completed” or “active”, verify which rows the counter really includes. The revenue was right all along; only the deal count and the percentage were wrong, and both errors were invisible without looking at the output.

## 2.7 So what? The business insight

Only **one of five** reps hit quota in March: **Priya Sharma** (South, 100%) takes rank 1, with **Neha Patel** (West, 90%) right behind. Both are the Top-Performers to learn from, although Neha still missed plan. The **Central and East** territories sit at 36% and 37% attainment (over Rs.3 lakh short each) and need coaching plans now. **North** is at 84%, one more strong deal away from quota.

## 2.8 Interview lens: on this exact case

> **INTERVIEW: Neha Patel misses quota at 90% yet ranks #2 Top-Performer. Is she a top performer or a quota miss?** Rank versus absolute: the label flatters by rank while the business feels the Rs.50,000 shortfall. Report both, and question a system where number two still misses plan.

> **INTERVIEW: Central and East sit at 36 to 37%. Coaching plans, or is coaching the wrong prescription?** Diagnose before coaching. Pipeline coverage, territory potential and deal slippage distinguish a skill gap from a territory or quota-setting problem.

> **INTERVIEW: Every territory carries the identical Rs.5 lakh quota. Is that fair?** Equal quotas across unequal territories manufacture underperformance. Argue for potential-based quotas using pipeline and historical yield.

> **INTERVIEW: Rajesh closed the most deals (4) yet ranks third at 84%, because his average deal trails Priya’s. Activity problem or deal-size problem?** Decompose attainment into volume times size. Rajesh needs bigger deals, not more calls, so his coaching (enterprise selling, qualification) differs from a rep who needs pipeline generation.

> **INTERVIEW: Neha’s two deals average Rs.2.25 lakh: classic whale hunting. What breaks if everyone copies her?** Portfolio risk. Two-deal months have massive variance; one slip turns 90% into 45%. The team needs a mix of whales and steady farmers, not five Nehas.

> **INTERVIEW: Propose one alternative to attainment percentage that would change the rankings, and defend when yours is fairer.** Attainment per pipeline rupee rewards efficiency; quota per territory potential rewards fairness. Each flips the leaderboard, and choosing is a statement about what sales should optimise.

## 2.9 Go deeper

### Fix the deal count, and decompose attainment

Attainment is **deals won times average deal size**, divided by quota. Seeing both factors tells you what kind of coaching each rep needs:

```sql
WITH march AS (
  SELECT r.rep_id, r.rep_name, r.monthly_quota,
         COUNT(CASE WHEN d.deal_stage = 'Won' THEN 1 END)              AS deals_won,
         COALESCE(SUM(CASE WHEN d.deal_stage = 'Won' THEN d.deal_amount END), 0) AS revenue
  FROM sales_reps r
  LEFT JOIN deals d ON d.rep_id = r.rep_id
                   AND d.deal_close_date >= '2024-03-01' AND d.deal_close_date < '2024-04-01'
  GROUP BY r.rep_id, r.rep_name, r.monthly_quota
)
SELECT rep_name, deals_won,
       ROUND(1.0 * revenue / deals_won, 0)           AS avg_deal_size,
       ROUND(100.0 * revenue / monthly_quota, 1)     AS attainment_pct,
       CAST(1.0 * monthly_quota * deals_won / revenue + 0.999 AS INTEGER) AS deals_needed_for_quota
FROM march
ORDER BY attainment_pct DESC;
```

| rep_name | deals_won | avg_deal_size | attainment_pct | deals_needed_for_quota |
|---|---|---|---|---|
| Priya Sharma | 3 | 166667.0 | 100.0 | 3 |
| Neha Patel | 2 | 225000.0 | 90.0 | 3 |
| Rajesh Kumar | 4 | 105000.0 | 84.0 | 5 |
| Anita Das | 2 | 92500.0 | 37.0 | 6 |
| Vikram Singh | 2 | 90000.0 | 36.0 | 6 |

*5 rows*

The last column says how many deals at the rep’s **current average size** would have reached quota. Note the date filter is written as a half-open range, the safe pattern from Chapter 14.

### How fragile is a whale-driven month?

What would each rep’s attainment be if their single **largest** won deal had slipped to next month?

```sql
WITH won AS (
  SELECT rep_id, deal_amount
  FROM deals
  WHERE deal_stage = 'Won' AND deal_close_date >= '2024-03-01' AND deal_close_date < '2024-04-01'
)
SELECT r.rep_name,
       ROUND(100.0 * SUM(w.deal_amount) / r.monthly_quota, 1)                       AS attainment_pct,
       ROUND(100.0 * (SUM(w.deal_amount) - MAX(w.deal_amount)) / r.monthly_quota, 1) AS if_biggest_deal_slips
FROM sales_reps r
JOIN won w ON w.rep_id = r.rep_id
GROUP BY r.rep_id, r.rep_name, r.monthly_quota
ORDER BY attainment_pct DESC;
```

| rep_name | attainment_pct | if_biggest_deal_slips |
|---|---|---|
| Priya Sharma | 100.0 | 60.0 |
| Neha Patel | 90.0 | 45.0 |
| Rajesh Kumar | 84.0 | 63.0 |
| Anita Das | 37.0 | 17.0 |
| Vikram Singh | 36.0 | 18.0 |

*5 rows*

Neha falls from 90% to 45% because half her revenue sits in one deal; Rajesh, with four equal deals, loses only a quarter.

## 2.10 Practice

1. What is the **team-level attainment** (total won revenue divided by total quota)?
2. How many reps are at or above 75% of quota?
3. Which rep has the largest value of **Open** deals still in the pipeline?

### Answer key

```sql
SELECT ROUND(100.0 * SUM(CASE WHEN d.deal_stage = 'Won' AND d.deal_close_date >= '2024-03-01' AND d.deal_close_date < '2024-04-01'
                              THEN d.deal_amount ELSE 0 END)
       / (SELECT SUM(monthly_quota) FROM sales_reps), 1) AS team_attainment_pct
FROM deals d;
```

| team_attainment_pct |
|---|
| 69.4 |

*1 row*

```sql
SELECT COUNT(*) AS reps_at_75_plus
FROM (SELECT r.rep_id,
             100.0 * COALESCE(SUM(CASE WHEN d.deal_stage = 'Won' THEN d.deal_amount END), 0) / r.monthly_quota AS pct
      FROM sales_reps r
      LEFT JOIN deals d ON d.rep_id = r.rep_id AND d.deal_close_date >= '2024-03-01' AND d.deal_close_date < '2024-04-01'
      GROUP BY r.rep_id, r.monthly_quota)
WHERE pct >= 75;
```

| reps_at_75_plus |
|---|
| 3 |

*1 row*

```sql
SELECT r.rep_name, SUM(d.deal_amount) AS open_pipeline
FROM sales_reps r
JOIN deals d ON d.rep_id = r.rep_id
WHERE d.deal_stage = 'Open'
GROUP BY r.rep_id, r.rep_name
ORDER BY open_pipeline DESC
LIMIT 1;
```

| rep_name | open_pipeline |
|---|---|
| Neha Patel | 300000 |

*1 row*

> **TIP: Exercise 3** Neha’s Rs.3 lakh open deal could lift her past quota if it closes: the pipeline view gives a more hopeful (and more honest) picture than attainment alone.

## 2.11 Recap

- Put the period filter in the `ON` clause of the LEFT JOIN so reps with no deals still appear.
- Sum only Won deals for revenue, and **count only Won deals** too.
- `RANK()` orders reps, but rank without the absolute gap flatters; show both.
- Attainment equals deals times average size over quota: decompose it before prescribing coaching.
- Stress-test: a month built on one whale deal is fragile.


---

# Case Study 3: Sales Commission Calculation

meta: Beginner | 20 min | Group A: Revenue and sales | Company context: Microsoft payroll and sales operations

## 3.1 Business problem

Payroll needs March commissions for five salespeople under a **tiered plan**. Total sales up to Rs.1 lakh earn **5%**, Rs.1 lakh up to Rs.1.5 lakh earn **6%**, Rs.1.5 lakh up to Rs.2 lakh earn **8%**, and Rs.2 lakh or more earns **10%**. The rate applies to the **entire** total once a threshold is crossed: a **cliff**, not a marginal slab.

Per employee the query returns **sale count**, **total sales amount**, the **commission amount** and the **tier label**, richest first. The output doubles as a plan audit: how concentrated are the rewards, does the base tier motivate or demoralise the bottom, and where do the thresholds create perverse incentives, such as **timing games** (holding a December mega-deal for January) and **deal-splitting** across tier boundaries?

A correct query that cannot discuss gaming and fairness answers the payroll question while missing the business one.

> **NOTE: Grain** One output row per employee.

## 3.2 Dataset and schema

```sql
CREATE TABLE employees (
  employee_id   INTEGER PRIMARY KEY,
  employee_name TEXT,
  department    TEXT
);
CREATE TABLE employee_sales (
  sale_id     INTEGER PRIMARY KEY,
  employee_id INTEGER,
  sale_amount DECIMAL(10,2),
  sale_date   DATE,
  FOREIGN KEY (employee_id) REFERENCES employees(employee_id)
);
INSERT INTO employees VALUES
 (1, 'Anjali Verma',  'Sales'), (2, 'Suresh Nair', 'Sales'), (3, 'Arjun Mehta', 'Sales'),
 (4, 'Ramesh Iyer',   'Sales'), (5, 'Divya Kapoor', 'Sales');
INSERT INTO employee_sales VALUES
 (1,  1, 80000, '2024-03-04'), (2,  1, 70000, '2024-03-13'), (3,  1, 60000, '2024-03-27'),
 (4,  2, 100000, '2024-03-06'), (5,  2, 90000, '2024-03-22'),
 (6,  3, 75000, '2024-03-08'), (7,  3, 65000, '2024-03-19'),
 (8,  4, 45000, '2024-03-05'), (9,  4, 40000, '2024-03-15'), (10, 4, 40000, '2024-03-28'),
 (11, 5, 30000, '2024-03-11'), (12, 5, 25000, '2024-03-25');
```

*OK* (12 rows affected)

## 3.3 Explore before you aggregate

```sql
SELECT COUNT(*) AS sale_rows,
       COUNT(DISTINCT employee_id) AS employees_with_sales,
       MIN(sale_date) AS first_sale,
       MAX(sale_date) AS last_sale,
       SUM(sale_amount) AS total_sales
FROM employee_sales;
```

| sale_rows | employees_with_sales | first_sale | last_sale | total_sales |
|---|---|---|---|---|
| 12 | 5 | 2024-03-04 | 2024-03-28 | 720000 |

*1 row*

Twelve sales across five employees, all in March, so no date filter is needed for this data. (We will break that assumption in “Go deeper”.)

## 3.4 Solution

```sql
SELECT
  e.employee_id,
  e.employee_name,
  e.department,
  COUNT(es.sale_id)                 AS total_sales_count,
  ROUND(SUM(es.sale_amount), 2)     AS total_sales_amount,
  CASE
    WHEN SUM(es.sale_amount) >= 200000 THEN ROUND(SUM(es.sale_amount) * 0.10, 2)
    WHEN SUM(es.sale_amount) >= 150000 THEN ROUND(SUM(es.sale_amount) * 0.08, 2)
    WHEN SUM(es.sale_amount) >= 100000 THEN ROUND(SUM(es.sale_amount) * 0.06, 2)
    ELSE ROUND(SUM(es.sale_amount) * 0.05, 2)
  END AS commission_amount,
  CASE
    WHEN SUM(es.sale_amount) >= 200000 THEN '10%'
    WHEN SUM(es.sale_amount) >= 150000 THEN '8%'
    WHEN SUM(es.sale_amount) >= 100000 THEN '6%'
    ELSE '5%'
  END AS commission_tier
FROM employees e
LEFT JOIN employee_sales es ON e.employee_id = es.employee_id
GROUP BY e.employee_id, e.employee_name, e.department
ORDER BY total_sales_amount DESC;
```

| employee_id | employee_name | department | total_sales_count | total_sales_amount | commission_amount | commission_tier |
|---|---|---|---|---|---|---|
| 1 | Anjali Verma | Sales | 3 | 210000.0 | 21000.0 | 10% |
| 2 | Suresh Nair | Sales | 2 | 190000.0 | 15200.0 | 8% |
| 3 | Arjun Mehta | Sales | 2 | 140000.0 | 8400.0 | 6% |
| 4 | Ramesh Iyer | Sales | 3 | 125000.0 | 7500.0 | 6% |
| 5 | Divya Kapoor | Sales | 2 | 55000.0 | 2750.0 | 5% |

*5 rows*

## 3.5 Explanation

1. Select the employee columns and aggregate their sales: `COUNT` for activity and `SUM` for the total.
2. A `CASE` ladder picks the tier from the **total**, testing the **highest threshold first** so the first true branch is the right one (Chapter 11).
3. The same thresholds appear twice, once for the amount and once for the label: this duplication is a maintenance risk (see “Go deeper” for a cleaner design).
4. A `LEFT JOIN` keeps employees who made no sales; they would show a NULL total and fall into the base tier branch.
5. `GROUP BY` the employee columns gives one row per person; `ORDER BY` total amount lists the richest first.

> **WARN: Thresholds are inclusive** `>= 100000` means exactly Rs.1,00,000 earns the **6%** rate on the whole total. State this in the plan document; a payroll dispute usually lives at a boundary.

## 3.6 So what? The business insight

March commission payroll totals **Rs.54,850**, led by **Anjali Verma** (Rs.2.1 lakh of sales, top 10% tier, Rs.21,000 payout). The top two reps take roughly **two thirds** of the pool, while **Divya Kapoor** trails at the 5% base tier (Rs.55,000 of sales). The tier thresholds are doing their job of concentrating rewards on quota-busters, at the price of starving the bottom.

## 3.7 Interview lens: on this exact case

> **INTERVIEW: Ramesh closed 3 sales, as many as the leader, but earns a third of her commission. Fair?** Activity versus output. The plan rewards revenue concentration over deal count. Defend or attack that choice, and name who it motivates versus who it demoralises (Divya at the 5% base).

> **INTERVIEW: What stops a rep from holding a December mega-deal for January, or splitting one deal into pieces across tiers?** Gaming the plan: accelerators invite timing games and thresholds invite deal-splitting. Propose guards (booking rules, audit flags, decelerators) alongside the payout maths.

> **INTERVIEW: The top two reps take about two thirds of the pool. Is that concentration a feature or a bug?** Plan philosophy. Steep tiers retain stars but starve the middle; argue from what the business needs this year (retaining top talent versus broad-based motivation).

> **INTERVIEW: Suresh earns more (Rs.15,200) on 2 sales than Ramesh (Rs.7,500) on 3. The plan pays for size, not effort. What behaviour does that breed?** Reps chase elephants and neglect mice. Small-deal coverage rots, and the long tail of customers feels it first.

> **INTERVIEW: Arjun (Rs.1.4L, 2 sales) and Ramesh (Rs.1.25L, 3 sales) share the 6% tier, yet Arjun was more efficient. Should efficiency earn anything?** The plan is blind to cost of sale (calls, travel, time). A per-deal efficiency kicker would reward Arjun-style selling without touching the tier structure.

> **INTERVIEW: Divya sits at Rs.55K, below the first meaningful tier. Draw versus a higher base rate: how do you keep her without overpaying failure?** A recoverable draw protects new reps while preserving hunger. A flat 5% on crumbs guarantees either attrition or complacency, so pick your poison explicitly.

## 3.8 Go deeper

### Keep the tiers in a table, not in two CASE ladders

Business rules change; code should not. Put the plan in a **tier table** and join to it, so the thresholds live in exactly one place:

```sql
CREATE TABLE commission_tiers (min_sales INTEGER, rate REAL, label TEXT);
INSERT INTO commission_tiers VALUES (0, 0.05, '5%'), (100000, 0.06, '6%'), (150000, 0.08, '8%'), (200000, 0.10, '10%');
```

*OK* (4 rows affected)

```sql
WITH totals AS (
  SELECT e.employee_name, COUNT(es.sale_id) AS sales, COALESCE(SUM(es.sale_amount), 0) AS total
  FROM employees e
  LEFT JOIN employee_sales es ON es.employee_id = e.employee_id
  GROUP BY e.employee_id, e.employee_name
)
SELECT t.employee_name, t.sales, t.total, c.label AS tier,
       ROUND(t.total * c.rate, 2) AS commission
FROM totals t
JOIN commission_tiers c
  ON c.min_sales = (SELECT MAX(min_sales) FROM commission_tiers WHERE min_sales <= t.total)
ORDER BY t.total DESC;
```

| employee_name | sales | total | tier | commission |
|---|---|---|---|---|
| Anjali Verma | 3 | 210000 | 10% | 21000.0 |
| Suresh Nair | 2 | 190000 | 8% | 15200.0 |
| Arjun Mehta | 2 | 140000 | 6% | 8400.0 |
| Ramesh Iyer | 3 | 125000 | 6% | 7500.0 |
| Divya Kapoor | 2 | 55000 | 5% | 2750.0 |

*5 rows*

Changing a rate or adding a tier is now a one-row data change, with no query rewrite. The subquery picks the **highest threshold the total has reached**.

### Which employees are close to the next tier?

A cliff plan creates a strong pull just below each threshold. How much would Arjun earn for a little more selling?

```sql
WITH totals AS (
  SELECT e.employee_name, SUM(es.sale_amount) AS total
  FROM employees e JOIN employee_sales es ON es.employee_id = e.employee_id
  GROUP BY e.employee_id, e.employee_name
),
cur AS (
  SELECT t.employee_name, t.total,
         (SELECT rate FROM commission_tiers WHERE min_sales <= t.total ORDER BY min_sales DESC LIMIT 1) AS rate,
         (SELECT MIN(min_sales) FROM commission_tiers WHERE min_sales > t.total) AS next_threshold,
         (SELECT rate FROM commission_tiers WHERE min_sales > t.total ORDER BY min_sales LIMIT 1) AS next_rate
  FROM totals t
)
SELECT employee_name, total,
       next_threshold - total                                     AS sales_gap,
       ROUND(total * rate, 0)                                     AS commission_now,
       ROUND(next_threshold * next_rate, 0)                       AS commission_at_next_tier,
       ROUND(100.0 * (next_threshold * next_rate - total * rate) / (next_threshold - total), 0) AS pct_paid_on_the_extra_sales
FROM cur
WHERE next_threshold IS NOT NULL
ORDER BY sales_gap;
```

| employee_name | total | sales_gap | commission_now | commission_at_next_tier | pct_paid_on_the_extra_sales |
|---|---|---|---|---|---|
| Suresh Nair | 190000 | 10000 | 15200.0 | 20000.0 | 48.0 |
| Arjun Mehta | 140000 | 10000 | 8400.0 | 12000.0 | 36.0 |
| Ramesh Iyer | 125000 | 25000 | 7500.0 | 12000.0 | 18.0 |
| Divya Kapoor | 55000 | 45000 | 2750.0 | 6000.0 | 7.0 |

*4 rows*

Arjun is Rs.10,000 short of the 8% tier. Crossing it lifts his commission from Rs.8,400 to Rs.12,000, a Rs.3,600 raise for Rs.10,000 of extra sales: a **36% effective payout** on those rupees, against a headline rate of 6 to 8%. This is why reps hold deals back or push them across the line at month end.

### What would a marginal (slab) plan cost?

In a marginal plan each rate applies only to the rupees **inside** its band, so there is no cliff:

```sql
WITH totals AS (
  SELECT e.employee_name, SUM(es.sale_amount) AS total
  FROM employees e JOIN employee_sales es ON es.employee_id = e.employee_id
  GROUP BY e.employee_id, e.employee_name
)
SELECT employee_name, total,
       CASE WHEN total >= 200000 THEN total * 0.10
            WHEN total >= 150000 THEN total * 0.08
            WHEN total >= 100000 THEN total * 0.06
            ELSE total * 0.05 END AS cliff_commission,
       0.05 * MIN(total, 100000)
     + 0.06 * MAX(MIN(total, 150000) - 100000, 0)
     + 0.08 * MAX(MIN(total, 200000) - 150000, 0)
     + 0.10 * MAX(total - 200000, 0)  AS slab_commission
FROM totals
ORDER BY total DESC;
```

| employee_name | total | cliff_commission | slab_commission |
|---|---|---|---|
| Anjali Verma | 210000 | 21000.0 | 13000.0 |
| Suresh Nair | 190000 | 15200.0 | 11200.0 |
| Arjun Mehta | 140000 | 8400.0 | 7400.0 |
| Ramesh Iyer | 125000 | 7500.0 | 6500.0 |
| Divya Kapoor | 55000 | 2750.0 | 2750.0 |

*5 rows*

The slab plan pays noticeably less in total (Rs.40,850 against Rs.54,850) and removes the incentive to game thresholds. That saving is exactly what the cliff buys in motivation, which is why plan design is a business decision, not just a query.

### The query has no date filter

The reference solution sums **every** sale ever made. Add a February sale and watch an out-of-period deal leak into March’s payroll:

```sql
INSERT INTO employee_sales VALUES (13, 5, 60000, '2024-02-20');
SELECT e.employee_name,
       SUM(es.sale_amount) AS all_time_total,
       SUM(CASE WHEN es.sale_date >= '2024-03-01' AND es.sale_date < '2024-04-01' THEN es.sale_amount ELSE 0 END) AS march_total
FROM employees e
JOIN employee_sales es ON es.employee_id = e.employee_id
WHERE e.employee_name = 'Divya Kapoor'
GROUP BY e.employee_id, e.employee_name;
```

| employee_name | all_time_total | march_total |
|---|---|---|
| Divya Kapoor | 115000 | 55000 |

*1 row*

Divya’s all-time total (Rs.1.15 lakh) would push her into the 6% tier, yet her March total is still Rs.55,000. A payroll query must always carry its period filter.

## 3.9 Practice

1. What share of the commission pool does each employee receive (use the tier table and a window function)? Use March sales only.
2. What is the **average commission per sale** for each employee?
3. If every March sale were 10% larger, who would move up a tier?

### Answer key

```sql
WITH totals AS (
  SELECT e.employee_name, SUM(es.sale_amount) AS total
  FROM employees e JOIN employee_sales es ON es.employee_id = e.employee_id
  WHERE es.sale_date >= '2024-03-01' AND es.sale_date < '2024-04-01'
  GROUP BY e.employee_id, e.employee_name
),
pay AS (
  SELECT t.employee_name, t.total * c.rate AS commission
  FROM totals t
  JOIN commission_tiers c ON c.min_sales = (SELECT MAX(min_sales) FROM commission_tiers WHERE min_sales <= t.total)
)
SELECT employee_name, ROUND(commission, 0) AS commission,
       ROUND(100.0 * commission / SUM(commission) OVER (), 1) AS share_of_pool_pct
FROM pay
ORDER BY commission DESC;
```

| employee_name | commission | share_of_pool_pct |
|---|---|---|
| Anjali Verma | 21000.0 | 38.3 |
| Suresh Nair | 15200.0 | 27.7 |
| Arjun Mehta | 8400.0 | 15.3 |
| Ramesh Iyer | 7500.0 | 13.7 |
| Divya Kapoor | 2750.0 | 5.0 |

*5 rows*

```sql
SELECT e.employee_name,
       COUNT(*) AS sales,
       ROUND(AVG(es.sale_amount), 0) AS avg_sale
FROM employees e
JOIN employee_sales es ON es.employee_id = e.employee_id
WHERE es.sale_date >= '2024-03-01' AND es.sale_date < '2024-04-01'
GROUP BY e.employee_id, e.employee_name
ORDER BY avg_sale DESC;
```

| employee_name | sales | avg_sale |
|---|---|---|
| Suresh Nair | 2 | 95000.0 |
| Anjali Verma | 3 | 70000.0 |
| Arjun Mehta | 2 | 70000.0 |
| Ramesh Iyer | 3 | 41667.0 |
| Divya Kapoor | 2 | 27500.0 |

*5 rows*

```sql
WITH totals AS (
  SELECT e.employee_name, SUM(es.sale_amount) AS total
  FROM employees e JOIN employee_sales es ON es.employee_id = e.employee_id
  WHERE es.sale_date >= '2024-03-01' AND es.sale_date < '2024-04-01'
  GROUP BY e.employee_id, e.employee_name
)
SELECT employee_name, total,
       (SELECT label FROM commission_tiers WHERE min_sales <= total ORDER BY min_sales DESC LIMIT 1)        AS tier_now,
       (SELECT label FROM commission_tiers WHERE min_sales <= total * 1.1 ORDER BY min_sales DESC LIMIT 1)  AS tier_if_10pct_more
FROM totals
ORDER BY total DESC;
```

| employee_name | total | tier_now | tier_if_10pct_more |
|---|---|---|---|
| Anjali Verma | 210000 | 10% | 10% |
| Suresh Nair | 190000 | 8% | 10% |
| Arjun Mehta | 140000 | 6% | 8% |
| Ramesh Iyer | 125000 | 6% | 6% |
| Divya Kapoor | 55000 | 5% | 5% |

*5 rows*

> **TIP: Exercise 3** A 10% rise in every sale lifts Suresh from 8% to 10% and Arjun from 6% to 8%, while the others stay put. A small change in sales produces a jump in pay: the cliff effect in action.

## 3.10 Recap

- A tiered plan is a `CASE` on the **total**, highest threshold first. State whether boundaries are inclusive.
- Keep tiers in a **table** and join to it, instead of repeating the numbers in code.
- Cliff plans create gaming incentives near thresholds; slab (marginal) plans do not, and cost less.
- Always filter to the pay period: an unbounded `SUM` leaks old sales into the payout.
- Audit the plan itself: concentration, the bottom tier, and the effective payout near a boundary.


---

# Case Study 4: Customer Segmentation with RFM

meta: Intermediate | 30 min | Group B: Customers and retention | Company context: Stripe lifecycle marketing

## 4.1 Business problem

Stripe’s lifecycle team needs every customer filed into an actionable segment, not by gut feel but with the classic **RFM** model: **R**ecency (days since the last purchase: are they still warm?), **F**requency (transaction count: habit or one-off?) and **M**onetary (total spent: how much do they matter?).

Each axis scores **1 to 3** (recency of 30 days or less scores 3; frequency of 4 or more scores 3; spend of Rs.10,000 or more scores 3). The scores add up to a **combined score out of 9** and map to segments: **Champions** (3/3/3, the perfect customer), **Loyal-Customers**, **Potential-Loyalists**, **At-Risk** (gone quiet but bought repeatedly), **Lost** and **Need-Engagement**.

The segments are call lists, not labels: Champions get early access, At-Risk gets win-back, Potential-Loyalists get a nudge toward a second order. Press on the model’s conveniences, too. Equal weights are arbitrary (should a rupee equal a day?), and when no customer scores a perfect 9, the **nearest-Champion** analysis (who is one order away?) is where the money is.

> **NOTE: Grain** One output row per customer, as of a fixed date (31 March 2024).

## 4.2 Dataset and schema

```sql
CREATE TABLE customers (
  customer_id   INTEGER PRIMARY KEY,
  customer_name TEXT,
  signup_date   DATE
);
CREATE TABLE transactions (
  transaction_id     INTEGER PRIMARY KEY,
  customer_id        INTEGER,
  transaction_date   DATE,
  transaction_amount DECIMAL(10,2),
  FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);
INSERT INTO customers VALUES
 (1, 'Acme Corp',        '2023-06-01'), (2, 'TechStart',    '2023-07-10'),
 (3, 'Digital Labs',     '2023-08-15'), (4, 'Global Solutions', '2023-05-20'),
 (5, 'DataHub',          '2023-09-12'), (6, 'CloudFirst',   '2024-03-01'),
 (7, 'OldCo',            '2023-02-01'), (8, 'NewSignup Ltd','2024-03-29');
INSERT INTO transactions VALUES
 (1,  1, '2024-03-20', 5000), (2,  1, '2024-03-05', 4200), (3,  1, '2024-02-12', 3500),
 (4,  2, '2024-02-28', 3000), (5,  2, '2024-02-10', 2800), (6,  2, '2024-01-22', 2600), (7, 2, '2024-01-05', 2400),
 (8,  3, '2024-03-17', 7000), (9,  3, '2024-03-03', 4500),
 (10, 4, '2023-12-10', 3200), (11, 4, '2023-11-14', 3000),
 (12, 5, '2024-03-05', 1200), (13, 5, '2024-02-18', 1000), (14, 5, '2024-01-30', 900),
 (15, 6, '2024-03-22', 4500),
 (16, 7, '2023-09-01', 800);
```

*OK* (16 rows affected)

## 4.3 Explore before you aggregate

Check coverage and look for customers with no transactions at all:

```sql
SELECT COUNT(DISTINCT c.customer_id) AS customers,
       COUNT(DISTINCT t.customer_id) AS customers_with_transactions,
       MIN(t.transaction_date) AS first_txn,
       MAX(t.transaction_date) AS last_txn
FROM customers c
LEFT JOIN transactions t ON t.customer_id = c.customer_id;
```

| customers | customers_with_transactions | first_txn | last_txn |
|---|---|---|---|
| 8 | 7 | 2023-09-01 | 2024-03-22 |

*1 row*

Eight customers, but only seven have bought anything. One (NewSignup Ltd) has no transactions. Keep an eye on that row: the LEFT JOIN keeps it, and the scoring rules must decide what to do with a customer who has no “last purchase”.

## 4.4 Solution

```sql
WITH customer_metrics AS (
  SELECT c.customer_id, c.customer_name,
         MAX(t.transaction_date) AS last_transaction_date,
         ROUND((julianday('2024-03-31') - julianday(MAX(t.transaction_date))) / 1.0, 0) AS recency_days,
         COUNT(DISTINCT t.transaction_id) AS frequency_count,
         ROUND(SUM(t.transaction_amount), 2) AS monetary_value
  FROM customers c
  LEFT JOIN transactions t ON c.customer_id = t.customer_id
  GROUP BY c.customer_id, c.customer_name
),
rfm_scores AS (
  SELECT *,
         CASE WHEN recency_days <= 30 THEN 3 WHEN recency_days <= 90 THEN 2 ELSE 1 END AS recency_score,
         CASE WHEN frequency_count >= 4 THEN 3 WHEN frequency_count >= 2 THEN 2 ELSE 1 END AS frequency_score,
         CASE WHEN monetary_value >= 10000 THEN 3 WHEN monetary_value >= 5000 THEN 2 ELSE 1 END AS monetary_score
  FROM customer_metrics
)
SELECT customer_name, recency_days, frequency_count, monetary_value,
       recency_score, frequency_score, monetary_score,
       recency_score + frequency_score + monetary_score AS combined_rfm_score,
       CASE WHEN recency_score = 3 AND frequency_score = 3 AND monetary_score = 3 THEN 'Champions'
            WHEN recency_score >= 2 AND frequency_score >= 2 AND monetary_score >= 2 THEN 'Loyal-Customers'
            WHEN recency_score >= 2 AND frequency_score < 2                          THEN 'Potential-Loyalists'
            WHEN recency_score = 1  AND frequency_score >= 2                         THEN 'At-Risk'
            WHEN recency_score = 1  AND frequency_score = 1                          THEN 'Lost'
            ELSE 'Need-Engagement' END AS customer_segment
FROM rfm_scores
ORDER BY combined_rfm_score DESC, monetary_value DESC;
```

| customer_name | recency_days | frequency_count | monetary_value | recency_score | frequency_score | monetary_score | combined_rfm_score | customer_segment |
|---|---|---|---|---|---|---|---|---|
| Acme Corp | 11.0 | 3 | 12700.0 | 3 | 2 | 3 | 8 | Loyal-Customers |
| Digital Labs | 14.0 | 2 | 11500.0 | 3 | 2 | 3 | 8 | Loyal-Customers |
| TechStart | 32.0 | 4 | 10800.0 | 2 | 3 | 3 | 8 | Loyal-Customers |
| DataHub | 26.0 | 3 | 3100.0 | 3 | 2 | 1 | 6 | Need-Engagement |
| Global Solutions | 112.0 | 2 | 6200.0 | 1 | 2 | 2 | 5 | At-Risk |
| CloudFirst | 9.0 | 1 | 4500.0 | 3 | 1 | 1 | 5 | Potential-Loyalists |
| OldCo | 212.0 | 1 | 800.0 | 1 | 1 | 1 | 3 | Lost |
| NewSignup Ltd | NULL | 0 | NULL | 1 | 1 | 1 | 3 | Lost |

*8 rows*

## 4.5 Explanation

1. **Metrics CTE:** per customer, `MAX(date)` gives the last purchase, `julianday` subtraction gives recency in days from the fixed “as of” date, `COUNT(DISTINCT transaction_id)` gives frequency and `SUM` gives monetary value.
2. **Scores CTE:** three `CASE` ladders turn raw numbers into 1 to 3 scores using fixed thresholds.
3. **Combined score:** the sum of the three scores, from 3 to 9.
4. **Segment CASE:** conditions run from the most exclusive (all 3s) to the catch-all (`ELSE`). Order matters, because the first true branch wins (Chapter 11).
5. **Order by** combined score, then money, so the list reads like a priority queue.

> **WARN: The NULL customer** NewSignup Ltd has no transactions, so recency is NULL, and `NULL <= 30` is not true, so the `CASE` falls to `ELSE 1`. The customer is scored 1/1/1 and labelled **Lost**, although they signed up two days ago. A model should treat “never purchased” as its own state (for example **New-No-Purchase**), not as the worst customer. Always ask what your CASE does with NULL.

## 4.6 So what? The business insight

**No Champions exist yet.** The three Loyal-Customers (Acme Corp, TechStart and Digital Labs, all scoring 8) are one strong, recent order away from it. Act now on **Global Solutions** (112 days dormant, At-Risk), grow **DataHub**’s tiny Rs.3,100 basket despite its frequent buying, and convert **CloudFirst**’s recent single purchase into a second order.

## 4.7 Interview lens: on this exact case

> **INTERVIEW: Nobody scores Champion (3/3/3). Which customer is one order away, and what exactly is that order?** Nearest-segment analysis: Acme (8) needs frequency, TechStart (8) needs recency. Name the concrete next purchase that promotes each, which turns segments into call lists.

> **INTERVIEW: Global Solutions went 112 days silent after 2 buys. What offer wins them back, and what proves it worked?** A time-bound incentive tied to their past basket size, measured by reactivation rate and second-order rate, not email open rates.

> **INTERVIEW: Recency, Frequency and Monetary weigh equally here. Should a rupee count the same as a day?** Equal weights are a convenience, not a truth. Argue for overweighting recency (it predicts churn) or monetary value (it is revenue), depending on the business goal.

> **INTERVIEW: DataHub buys often (3 transactions) and recently (26 days) but tiny (Rs.3,100 total). Need-Engagement, or a mis-scored minnow needing a different play?** Frequency says nurture, money says ignore. The resolution is basket-building (bundles, free-delivery thresholds) rather than engagement emails, which the label alone would misprescribe.

> **INTERVIEW: TechStart’s recency is 32 days, two days past the 30-day cutoff, with the highest frequency. One line of threshold, one lost point. Fair?** Cliff effects in scoring: two days flips R from 3 to 2 and the combined score from 9 to 8. Argue for continuous recency or grace bands where cliffs decide budgets.

> **INTERVIEW: Acme (Rs.12.7K) and Digital Labs (Rs.11.5K) tie at 8, and the budget covers one Champions nudge. Who gets it?** Tie-break under scarcity: Acme’s edge is recency depth, Digital’s is velocity (two buys in 14 days). Choose by trajectory (who is accelerating?) and defend the criterion.

## 4.8 Go deeper

### Nearest-Champion analysis

For each customer, compute exactly what is missing from a perfect score:

```sql
WITH m AS (
  SELECT c.customer_name,
         CAST(julianday('2024-03-31') - julianday(MAX(t.transaction_date)) AS INTEGER) AS recency_days,
         COUNT(t.transaction_id) AS frequency,
         COALESCE(SUM(t.transaction_amount), 0) AS monetary
  FROM customers c
  LEFT JOIN transactions t ON t.customer_id = c.customer_id
  GROUP BY c.customer_id, c.customer_name
)
SELECT customer_name,
       CASE WHEN recency_days IS NULL THEN 'never bought'
            WHEN recency_days <= 30 THEN 'ok'
            ELSE 'buy again now (' || (recency_days - 30) || ' days past the cutoff)' END AS recency_gap,
       MAX(4 - frequency, 0)                   AS orders_needed_for_F3,
       MAX(10000 - monetary, 0)                AS spend_needed_for_M3
FROM m
ORDER BY orders_needed_for_F3 + (spend_needed_for_M3 > 0) , customer_name;
```

| customer_name | recency_gap | orders_needed_for_F3 | spend_needed_for_M3 |
|---|---|---|---|
| TechStart | buy again now (2 days past the cutoff) | 0 | 0 |
| Acme Corp | ok | 1 | 0 |
| DataHub | ok | 1 | 6900 |
| Digital Labs | ok | 2 | 0 |
| Global Solutions | buy again now (82 days past the cutoff) | 2 | 3800 |
| CloudFirst | ok | 3 | 5500 |
| OldCo | buy again now (182 days past the cutoff) | 3 | 9200 |
| NewSignup Ltd | never bought | 4 | 10000 |

*8 rows*

Read it as a work list: TechStart needs only a recent order (it is 2 days past the recency cutoff) to become a Champion. Acme needs one more order and Rs.0 more spend.

### Scoring with quintiles instead of fixed cut-offs

Fixed thresholds are arbitrary and cliff-prone. An alternative ranks customers against each other with `NTILE`, so scores adapt to the data (Chapter 18). With few customers, quintiles are rough, so treat this as a demonstration:

```sql
WITH m AS (
  SELECT c.customer_name,
         julianday('2024-03-31') - julianday(MAX(t.transaction_date)) AS recency_days,
         COUNT(*) AS frequency,
         SUM(t.transaction_amount) AS monetary
  FROM customers c JOIN transactions t ON t.customer_id = c.customer_id
  GROUP BY c.customer_id, c.customer_name
)
SELECT customer_name,
       NTILE(3) OVER (ORDER BY recency_days DESC) AS r,
       NTILE(3) OVER (ORDER BY frequency)         AS f,
       NTILE(3) OVER (ORDER BY monetary)          AS m
FROM m
ORDER BY r + f + m DESC, customer_name;
```

| customer_name | r | f | m |
|---|---|---|---|
| Acme Corp | 3 | 3 | 3 |
| Digital Labs | 2 | 2 | 3 |
| TechStart | 1 | 3 | 2 |
| CloudFirst | 3 | 1 | 1 |
| DataHub | 2 | 2 | 1 |
| Global Solutions | 1 | 1 | 2 |
| OldCo | 1 | 1 | 1 |

*7 rows*

Relative scoring avoids hand-picked cliffs but changes whenever the customer base changes, so scores are not comparable from one month to the next. That trade-off is a good interview talking point.

## 4.9 Practice

1. How many customers fall into each segment (use the solution as a CTE)?
2. What share of total revenue comes from the Loyal-Customers segment?
3. List customers who bought **recently (30 days) but only once**.

### Answer key

```sql
WITH m AS (
  SELECT c.customer_id,
         julianday('2024-03-31') - julianday(MAX(t.transaction_date)) AS rec,
         COUNT(t.transaction_id) AS f, COALESCE(SUM(t.transaction_amount), 0) AS mon
  FROM customers c LEFT JOIN transactions t ON t.customer_id = c.customer_id
  GROUP BY c.customer_id
),
s AS (
  SELECT customer_id,
         CASE WHEN rec <= 30 THEN 3 WHEN rec <= 90 THEN 2 ELSE 1 END AS r,
         CASE WHEN f >= 4 THEN 3 WHEN f >= 2 THEN 2 ELSE 1 END AS fs,
         CASE WHEN mon >= 10000 THEN 3 WHEN mon >= 5000 THEN 2 ELSE 1 END AS ms
  FROM m
)
SELECT CASE WHEN r = 3 AND fs = 3 AND ms = 3 THEN 'Champions'
            WHEN r >= 2 AND fs >= 2 AND ms >= 2 THEN 'Loyal-Customers'
            WHEN r >= 2 AND fs < 2 THEN 'Potential-Loyalists'
            WHEN r = 1 AND fs >= 2 THEN 'At-Risk'
            WHEN r = 1 AND fs = 1 THEN 'Lost'
            ELSE 'Need-Engagement' END AS segment,
       COUNT(*) AS customers
FROM s
GROUP BY 1
ORDER BY customers DESC, segment;
```

| segment | customers |
|---|---|
| Loyal-Customers | 3 |
| Lost | 2 |
| At-Risk | 1 |
| Need-Engagement | 1 |
| Potential-Loyalists | 1 |

*5 rows*

```sql
SELECT ROUND(100.0 * SUM(CASE WHEN t.customer_id IN (1, 2, 3) THEN t.transaction_amount ELSE 0 END)
       / SUM(t.transaction_amount), 1) AS loyal_share_of_revenue_pct
FROM transactions t;
```

| loyal_share_of_revenue_pct |
|---|
| 70.6 |

*1 row*

```sql
SELECT c.customer_name
FROM customers c
JOIN transactions t ON t.customer_id = c.customer_id
GROUP BY c.customer_id, c.customer_name
HAVING COUNT(*) = 1 AND julianday('2024-03-31') - julianday(MAX(t.transaction_date)) <= 30;
```

| customer_name |
|---|
| CloudFirst |

*1 row*

> **TIP: Exercise 2** The three Loyal customers (IDs 1 to 3) produce about 70% of all revenue. Segments are only useful if you check how much money each one carries.

## 4.10 Recap

- RFM scores recency, frequency and monetary value, then combines them into segments.
- Use a **fixed “as of” date** so results are repeatable.
- Decide explicitly what a customer with **no transactions** is (NULL handling in the CASE).
- Fixed thresholds create cliff effects; quintiles adapt but are not comparable over time.
- Turn segments into actions: the nearest-Champion analysis tells you exactly which order promotes whom.


---

# Case Study 5: Subscription Cohort Retention

meta: Expert | 40 min | Group B: Customers and retention | Company context: Netflix growth analytics

## 5.1 Business problem

Netflix’s growth team needs the one table that tells the truth about retention: a **cohort grid**. Each row is a signup month (a **cohort**: everyone who joined in January 2024, say), each column is **months since signup** (month 0, 1, 2, 3 and so on), and each cell is the **percentage of that cohort still active** that many months later.

The build has three moves. Assign every subscriber a cohort month from the signup date. Convert each active month into a **month number** (event month minus cohort month; the date arithmetic is the technical heart). Then divide retained subscribers by cohort size in each cell. Read **down** a column for onboarding health, and **across** a row for a cohort’s decay curve.

Interpretation rules matter more than the SQL. **Month-one churn of 25 to 33% is the headline**: fix onboarding before anything else. Young cohorts are **censored** (the newest has a single data point): describe their start, refuse to project their curve. And never quote one blended retention percentage; the cohort grid exists precisely because blending lies.

> **NOTE: Grain** One output row per cohort per month number.

## 5.2 Dataset and schema

`subscribers` holds one row per person. `subscription_events` holds one `active_month` row for each calendar month a subscriber was billed and active. (Data runs through April 2024.)

```sql
CREATE TABLE subscribers (
  subscriber_id INTEGER PRIMARY KEY,
  signup_date   DATE,
  plan_type     TEXT,
  country       TEXT
);
CREATE TABLE subscription_events (
  event_id      INTEGER PRIMARY KEY,
  subscriber_id INTEGER,
  event_type    TEXT,   -- 'active_month': one row per calendar month the subscriber was active
  event_month   DATE,   -- first day of the month
  FOREIGN KEY (subscriber_id) REFERENCES subscribers(subscriber_id)
);
INSERT INTO subscribers VALUES
 (1,  '2024-01-05', 'Premium',  'India'), (2,  '2024-01-12', 'Standard', 'India'),
 (3,  '2024-01-20', 'Standard', 'US'),    (10, '2024-01-28', 'Basic',    'India'),
 (4,  '2024-02-03', 'Premium',  'US'),    (5,  '2024-02-14', 'Standard', 'India'),
 (6,  '2024-02-22', 'Basic',    'UK'),
 (7,  '2024-03-02', 'Premium',  'India'), (8,  '2024-03-11', 'Standard', 'UK'),
 (9,  '2024-03-25', 'Basic',    'India'),
 (11, '2024-04-04', 'Standard', 'US'),    (12, '2024-04-09', 'Basic',    'India');
INSERT INTO subscription_events (subscriber_id, event_type, event_month) VALUES
 (1, 'active_month', '2024-01-01'), (1, 'active_month', '2024-02-01'), (1, 'active_month', '2024-03-01'), (1, 'active_month', '2024-04-01'),
 (2, 'active_month', '2024-01-01'), (2, 'active_month', '2024-02-01'), (2, 'active_month', '2024-03-01'),
 (3, 'active_month', '2024-01-01'), (3, 'active_month', '2024-02-01'),
 (10,'active_month', '2024-01-01'),
 (4, 'active_month', '2024-02-01'), (4, 'active_month', '2024-03-01'), (4, 'active_month', '2024-04-01'),
 (5, 'active_month', '2024-02-01'), (5, 'active_month', '2024-03-01'),
 (6, 'active_month', '2024-02-01'),
 (7, 'active_month', '2024-03-01'), (7, 'active_month', '2024-04-01'),
 (8, 'active_month', '2024-03-01'), (8, 'active_month', '2024-04-01'),
 (9, 'active_month', '2024-03-01'),
 (11,'active_month', '2024-04-01'), (12,'active_month', '2024-04-01');
```

*OK* (23 rows affected)

## 5.3 Explore before you aggregate

How many people joined each month, and how many active-month rows do we have?

```sql
SELECT strftime('%Y-%m', s.signup_date) AS cohort,
       COUNT(DISTINCT s.subscriber_id)  AS subscribers,
       COUNT(e.event_id)                AS active_month_rows
FROM subscribers s
LEFT JOIN subscription_events e ON e.subscriber_id = s.subscriber_id
GROUP BY strftime('%Y-%m', s.signup_date)
ORDER BY cohort;
```

| cohort | subscribers | active_month_rows |
|---|---|---|
| 2024-01 | 4 | 10 |
| 2024-02 | 3 | 6 |
| 2024-03 | 3 | 5 |
| 2024-04 | 2 | 2 |

*4 rows*

Four cohorts of 4, 3, 3 and 2 subscribers. These are tiny, so every percentage below moves in big steps (one person is 25 to 50 points). Hold that thought.

## 5.4 Solution

```sql
WITH cohorts AS (
  SELECT subscriber_id, strftime('%Y-%m-01', signup_date) AS cohort_month
  FROM subscribers
),
activity AS (
  SELECT a.subscriber_id, c.cohort_month, a.event_month,
         (CAST(strftime('%Y', a.event_month) AS INTEGER) - CAST(strftime('%Y', c.cohort_month) AS INTEGER)) * 12
       + (CAST(strftime('%m', a.event_month) AS INTEGER) - CAST(strftime('%m', c.cohort_month) AS INTEGER)) AS month_number
  FROM subscription_events a
  JOIN cohorts c ON c.subscriber_id = a.subscriber_id
  WHERE a.event_type = 'active_month'
),
cohort_sizes AS (
  SELECT cohort_month, COUNT(*) AS cohort_size FROM cohorts GROUP BY cohort_month
),
retention AS (
  SELECT cohort_month, month_number, COUNT(DISTINCT subscriber_id) AS retained_subscribers
  FROM activity
  GROUP BY cohort_month, month_number
)
SELECT strftime('%Y-%m', r.cohort_month) AS cohort_month,
       cs.cohort_size,
       r.month_number,
       r.retained_subscribers,
       ROUND(100.0 * r.retained_subscribers / cs.cohort_size, 1) AS retention_rate_pct
FROM retention r
JOIN cohort_sizes cs ON cs.cohort_month = r.cohort_month
ORDER BY r.cohort_month, r.month_number;
```

| cohort_month | cohort_size | month_number | retained_subscribers | retention_rate_pct |
|---|---|---|---|---|
| 2024-01 | 4 | 0 | 4 | 100.0 |
| 2024-01 | 4 | 1 | 3 | 75.0 |
| 2024-01 | 4 | 2 | 2 | 50.0 |
| 2024-01 | 4 | 3 | 1 | 25.0 |
| 2024-02 | 3 | 0 | 3 | 100.0 |
| 2024-02 | 3 | 1 | 2 | 66.7 |
| 2024-02 | 3 | 2 | 1 | 33.3 |
| 2024-03 | 3 | 0 | 3 | 100.0 |
| 2024-03 | 3 | 1 | 2 | 66.7 |
| 2024-04 | 2 | 0 | 2 | 100.0 |

*10 rows*

## 5.5 Explanation

1. **`cohorts`:** `strftime('%Y-%m-01', signup_date)` snaps each signup date to the first day of its month, so everyone who joined in January shares one cohort key.
2. **`activity`:** each active month is joined back to the subscriber’s cohort, and `month_number` is `(year difference) * 12 + (month difference)`. Doing the arithmetic on year and month parts, instead of subtracting dates, avoids the “months have different lengths” problem.
3. **`cohort_sizes`:** the denominator, the number of subscribers who started in each month.
4. **`retention`:** the number of **distinct** subscribers active at each month number within each cohort. (`DISTINCT` guards against duplicate event rows.)
5. **Final select:** retained divided by cohort size, times `100.0` (decimal division), gives the retention percentage. Read the output as the classic cohort triangle.

> **WARN: What the output does not say** A cell that is **missing** could mean “everybody churned” (a true 0%) or “that month has not happened yet” (censored). The query returns neither: no row at all. The first “Go deeper” below builds a full grid that tells the two apart.

## 5.6 So what? The business insight

The leak is **month one**: every cohort that can be observed loses a quarter to a third of its subscribers within a month, and the January cohort halves again by month two (50%) on its way to 25% by month three. Fix **first-month onboarding and activation** first: later-month retention compounds from whoever survives month one.

## 5.7 Interview lens: on this exact case

> **INTERVIEW: Every cohort loses 25 to 33% in month one. Onboarding failure or wrong audience? How do you separate the two?** Segment month-one churn by plan and country before prescribing. Concentrated churn means a product or expectation mismatch; diffuse churn means acquisition quality.

> **INTERVIEW: The newest cohort has a single data point. What can you claim about it, and what can you not?** Censoring discipline: young cohorts cannot speak to long-run retention. Present them as “starts like the rest” and refuse to extrapolate their curve.

> **INTERVIEW: January sits at 25% by month three. Sketch month six and defend your number.** Extrapolation under uncertainty: flattening versus continued decay assumptions, confidence bands that widen with time, and naming the one metric (the month-one save rate) that moves the whole curve most.

> **INTERVIEW: February’s month-one retention (66.7%) trails January’s (75%). Worse onboarding, or noise from three versus four subscribers?** Significance humility at tiny n: one subscriber flips February by 33 points. Report the gap with its fragility attached and demand bigger cohorts before declaring a trend.

> **INTERVIEW: The data carries plan and country per subscriber, all unused. What single cut would you run next, and what would it decide?** Month-one churn by plan tier tests whether price or value perception drives early exits. The answer splits the fix between pricing or packaging and onboarding.

> **INTERVIEW: Subscriber 10 (Basic, January) churned after month zero, the fastest exit in the data. What hypothesis does one row generate?** An anecdote is a hypothesis generator, not evidence. Instant churn on the Basic plan suggests trial-to-paid friction at the low end, worth a targeted exit survey, never a conclusion.

## 5.8 Go deeper

### Build the full grid: tell “churned” from “not yet observed”

Generate every cohort-by-month cell, and mark cells whose month lies after the data window (April 2024) as **not yet observed**:

```sql
WITH cohorts AS (
  SELECT subscriber_id, strftime('%Y-%m-01', signup_date) AS cohort_month FROM subscribers
),
sizes AS (SELECT cohort_month, COUNT(*) AS n FROM cohorts GROUP BY cohort_month),
months(m) AS (SELECT 0 UNION ALL SELECT 1 UNION ALL SELECT 2 UNION ALL SELECT 3),
act AS (
  SELECT c.cohort_month,
         (CAST(strftime('%Y', e.event_month) AS INTEGER) - CAST(strftime('%Y', c.cohort_month) AS INTEGER)) * 12
       + (CAST(strftime('%m', e.event_month) AS INTEGER) - CAST(strftime('%m', c.cohort_month) AS INTEGER)) AS m,
         COUNT(DISTINCT e.subscriber_id) AS retained
  FROM cohorts c JOIN subscription_events e ON e.subscriber_id = c.subscriber_id
  GROUP BY c.cohort_month, 2
)
SELECT strftime('%Y-%m', s.cohort_month) AS cohort, s.n AS size, mo.m AS month_number,
       CASE WHEN (CAST(strftime('%Y', '2024-04-01') AS INTEGER) - CAST(strftime('%Y', s.cohort_month) AS INTEGER)) * 12
               + (CAST(strftime('%m', '2024-04-01') AS INTEGER) - CAST(strftime('%m', s.cohort_month) AS INTEGER)) < mo.m
            THEN 'not yet observed'
            ELSE ROUND(100.0 * COALESCE(a.retained, 0) / s.n, 1) || '%' END AS retention
FROM sizes s
CROSS JOIN months mo
LEFT JOIN act a ON a.cohort_month = s.cohort_month AND a.m = mo.m
WHERE s.cohort_month <= '2024-02-01'
ORDER BY s.cohort_month, mo.m;
```

| cohort | size | month_number | retention |
|---|---|---|---|
| 2024-01 | 4 | 0 | 100.0% |
| 2024-01 | 4 | 1 | 75.0% |
| 2024-01 | 4 | 2 | 50.0% |
| 2024-01 | 4 | 3 | 25.0% |
| 2024-02 | 3 | 0 | 100.0% |
| 2024-02 | 3 | 1 | 66.7% |
| 2024-02 | 3 | 2 | 33.3% |
| 2024-02 | 3 | 3 | not yet observed |

*8 rows*

(Only January and February cohorts are shown, to keep the grid short.) February at month three is **not yet observed**, while a cohort that really lost everyone would show `0.0%`.

### The classic wide triangle

Pivot month numbers into columns with conditional aggregation (Chapter 11), so each cohort reads as one row:

```sql
WITH cohorts AS (
  SELECT subscriber_id, strftime('%Y-%m', signup_date) AS cohort FROM subscribers
),
act AS (
  SELECT c.cohort, c.subscriber_id,
         (CAST(strftime('%Y', e.event_month) AS INTEGER) - CAST(substr(c.cohort, 1, 4) AS INTEGER)) * 12
       + (CAST(strftime('%m', e.event_month) AS INTEGER) - CAST(substr(c.cohort, 6, 2) AS INTEGER)) AS m
  FROM cohorts c JOIN subscription_events e ON e.subscriber_id = c.subscriber_id
)
SELECT a.cohort,
       (SELECT COUNT(*) FROM cohorts c WHERE c.cohort = a.cohort) AS size,
       ROUND(100.0 * COUNT(DISTINCT CASE WHEN m = 0 THEN subscriber_id END) / (SELECT COUNT(*) FROM cohorts c WHERE c.cohort = a.cohort), 0) AS m0,
       ROUND(100.0 * COUNT(DISTINCT CASE WHEN m = 1 THEN subscriber_id END) / (SELECT COUNT(*) FROM cohorts c WHERE c.cohort = a.cohort), 0) AS m1,
       ROUND(100.0 * COUNT(DISTINCT CASE WHEN m = 2 THEN subscriber_id END) / (SELECT COUNT(*) FROM cohorts c WHERE c.cohort = a.cohort), 0) AS m2,
       ROUND(100.0 * COUNT(DISTINCT CASE WHEN m = 3 THEN subscriber_id END) / (SELECT COUNT(*) FROM cohorts c WHERE c.cohort = a.cohort), 0) AS m3
FROM act a
GROUP BY a.cohort
ORDER BY a.cohort;
```

| cohort | size | m0 | m1 | m2 | m3 |
|---|---|---|---|---|---|
| 2024-01 | 4 | 100.0 | 75.0 | 50.0 | 25.0 |
| 2024-02 | 3 | 100.0 | 67.0 | 33.0 | 0.0 |
| 2024-03 | 3 | 100.0 | 67.0 | 0.0 | 0.0 |
| 2024-04 | 2 | 100.0 | 0.0 | 0.0 | 0.0 |

*4 rows*

A cell showing `0` here may be real churn or a month that has not happened yet; the censored-grid query above is the way to tell them apart.

### Segment month-one churn by plan

The interviewer’s “what single cut next?” question, answered:

```sql
WITH month1 AS (
  SELECT s.subscriber_id, s.plan_type,
         MAX(CASE WHEN e.event_month = date(s.signup_date, 'start of month', '+1 month') THEN 1 ELSE 0 END) AS active_in_month_1
  FROM subscribers s
  LEFT JOIN subscription_events e ON e.subscriber_id = s.subscriber_id
  WHERE s.signup_date < '2024-04-01'    -- only people with a full month-1 window observed (data runs to April)
  GROUP BY s.subscriber_id, s.plan_type
)
SELECT plan_type,
       COUNT(*)               AS subscribers,
       SUM(active_in_month_1) AS retained_in_month_1,
       ROUND(100.0 * (COUNT(*) - SUM(active_in_month_1)) / COUNT(*), 1) AS month_1_churn_pct
FROM month1
GROUP BY plan_type
ORDER BY month_1_churn_pct DESC;
```

| plan_type | subscribers | retained_in_month_1 | month_1_churn_pct |
|---|---|---|---|
| Basic | 3 | 0 | 100.0 |
| Standard | 4 | 4 | 0.0 |
| Premium | 3 | 3 | 0.0 |

*3 rows*

Every Basic subscriber left after the first month, while Premium and Standard lost none. With only three Basic subscribers this is a **lead**, not a proof, but it tells the team exactly where to look: the Basic trial-to-paid journey.

## 5.9 Practice

1. What is the **pooled** month-one retention across all cohorts with a month-one window (total retained divided by total subscribers)?
2. Which cohort has the best month-two retention among those that have reached month two?
3. How many subscribers were active in each calendar month (a plain monthly active count)?

### Answer key

```sql
WITH base AS (
  SELECT s.subscriber_id,
         MAX(CASE WHEN e.event_month = date(s.signup_date, 'start of month', '+1 month') THEN 1 ELSE 0 END) AS m1
  FROM subscribers s
  LEFT JOIN subscription_events e ON e.subscriber_id = s.subscriber_id
  WHERE s.signup_date < '2024-04-01'
  GROUP BY s.subscriber_id
)
SELECT COUNT(*) AS subscribers, SUM(m1) AS retained, ROUND(100.0 * SUM(m1) / COUNT(*), 1) AS pooled_month_1_retention_pct
FROM base;
```

| subscribers | retained | pooled_month_1_retention_pct |
|---|---|---|
| 10 | 7 | 70.0 |

*1 row*

```sql
SELECT strftime('%Y-%m', s.signup_date) AS cohort,
       COUNT(DISTINCT s.subscriber_id) AS size,
       COUNT(DISTINCT CASE WHEN e.event_month = date(s.signup_date, 'start of month', '+2 months') THEN s.subscriber_id END) AS active_in_month_2,
       ROUND(100.0 * COUNT(DISTINCT CASE WHEN e.event_month = date(s.signup_date, 'start of month', '+2 months') THEN s.subscriber_id END)
             / COUNT(DISTINCT s.subscriber_id), 1) AS m2_pct
FROM subscribers s
LEFT JOIN subscription_events e ON e.subscriber_id = s.subscriber_id
WHERE s.signup_date < '2024-03-01'
GROUP BY strftime('%Y-%m', s.signup_date)
ORDER BY m2_pct DESC;
```

| cohort | size | active_in_month_2 | m2_pct |
|---|---|---|---|
| 2024-01 | 4 | 2 | 50.0 |
| 2024-02 | 3 | 1 | 33.3 |

*2 rows*

```sql
SELECT strftime('%Y-%m', event_month) AS month,
       COUNT(DISTINCT subscriber_id) AS active_subscribers
FROM subscription_events
GROUP BY strftime('%Y-%m', event_month)
ORDER BY month;
```

| month | active_subscribers |
|---|---|
| 2024-01 | 4 |
| 2024-02 | 6 |
| 2024-03 | 7 |
| 2024-04 | 6 |

*4 rows*

> **TIP: Exercise 1** Blending three cohorts into one percentage hides which cohort changed. Use it only as a headline, with the grid beside it.

## 5.10 Recap

- Assign each subscriber a **cohort month**, compute **month number** from year and month parts, and divide by cohort size.
- Read columns for onboarding health and rows for decay curves; never quote a blended figure alone.
- A missing cell is ambiguous: build a **full grid** and mark unobserved cells as censored, not 0%.
- Tiny cohorts make percentages jump; report the sample size beside every rate.
- Segment month-one churn by plan and country to decide where the fix belongs.


---

# Case Study 6: Website Conversion Funnel

meta: Intermediate | 30 min | Group C: Product and marketing | Company context: Hotjar growth team

## 6.1 Business problem

Hotjar’s growth team needs to know **where the website funnel leaks**. The journey runs **Landing, Signup, Trial-Start, Trial-Completed, Paid-Conversion**, and somewhere between the first visit and the paid plan most users vanish.

The analysis collapses raw events into **one row per user** (did they ever reach each stage?), then reports **users at each stage** plus **step-to-step conversion rates** and the **end-to-end rate** (paid divided by landed). The stage with the steepest relative drop is the bottleneck, and it dictates whether the fix is onboarding, the trial experience or pricing.

Two subtleties separate strong answers. First, **identity**: a user who lands twice from different sources must count once, with an explicit source-credit rule. Second, **sample size**: six users reveal the method, not the truth. The write-up should say what you would check at six million events (instrumentation, stage definitions, source splits) instead of over-claiming.

> **NOTE: Grain** Collapse to one row per user first; the final output is one row per funnel stage.

## 6.2 Dataset and schema

```sql
CREATE TABLE funnel_events (
  event_id        INTEGER PRIMARY KEY,
  user_id         INTEGER,
  event_type      TEXT,
  event_date      DATE,
  campaign_source TEXT
);
INSERT INTO funnel_events (user_id, event_type, event_date, campaign_source) VALUES
 (1001, 'Landing',         '2024-03-01', 'Organic'),
 (1001, 'Signup',          '2024-03-01', 'Organic'),
 (1001, 'Trial-Start',     '2024-03-02', 'Organic'),
 (1001, 'Trial-Completed', '2024-03-09', 'Organic'),
 (1001, 'Paid-Conversion', '2024-03-10', 'Organic'),
 (1002, 'Landing',         '2024-03-02', 'Paid-Search'),
 (1002, 'Signup',          '2024-03-02', 'Paid-Search'),
 (1003, 'Landing',         '2024-03-03', 'Organic'),
 (1003, 'Signup',          '2024-03-03', 'Organic'),
 (1003, 'Trial-Start',     '2024-03-04', 'Organic'),
 (1004, 'Landing',         '2024-03-04', 'Social'),
 (1004, 'Signup',          '2024-03-04', 'Social'),
 (1004, 'Trial-Start',     '2024-03-05', 'Social'),
 (1005, 'Landing',         '2024-03-05', 'Paid-Search'),
 (1005, 'Signup',          '2024-03-05', 'Paid-Search'),
 (1006, 'Landing',         '2024-03-05', 'Organic'),
 (1006, 'Landing',         '2024-03-06', 'Social'),
 (1006, 'Signup',          '2024-03-06', 'Social'),
 (1006, 'Trial-Start',     '2024-03-07', 'Social'),
 (1006, 'Trial-Completed', '2024-03-14', 'Social');
```

*OK* (20 rows affected)

## 6.3 Explore before you aggregate

Count events and distinct users per stage. Differences between the two reveal duplicate events:

```sql
SELECT event_type,
       COUNT(*)                AS events,
       COUNT(DISTINCT user_id) AS users
FROM funnel_events
GROUP BY event_type
ORDER BY CASE event_type WHEN 'Landing' THEN 1 WHEN 'Signup' THEN 2 WHEN 'Trial-Start' THEN 3
                         WHEN 'Trial-Completed' THEN 4 ELSE 5 END;
```

| event_type | events | users |
|---|---|---|
| Landing | 7 | 6 |
| Signup | 6 | 6 |
| Trial-Start | 4 | 4 |
| Trial-Completed | 2 | 2 |
| Paid-Conversion | 1 | 1 |

*5 rows*

**Landing has 7 events but only 6 users:** one user (1006) landed twice, from two sources. Counting rows instead of distinct users would inflate the top of the funnel and quietly shrink every conversion rate.

## 6.4 Solution

```sql
WITH funnel_stages AS (
  SELECT user_id,
         MAX(CASE WHEN event_type = 'Landing'         THEN 1 ELSE 0 END) AS landed,
         MAX(CASE WHEN event_type = 'Signup'          THEN 1 ELSE 0 END) AS signed_up,
         MAX(CASE WHEN event_type = 'Trial-Start'     THEN 1 ELSE 0 END) AS trial_started,
         MAX(CASE WHEN event_type = 'Trial-Completed' THEN 1 ELSE 0 END) AS trial_completed,
         MAX(CASE WHEN event_type = 'Paid-Conversion' THEN 1 ELSE 0 END) AS converted_paid
  FROM funnel_events
  GROUP BY user_id
),
stage_summary AS (
  SELECT COUNT(DISTINCT user_id) AS total_landed,
         COUNT(DISTINCT CASE WHEN signed_up = 1       THEN user_id END) AS total_signups,
         COUNT(DISTINCT CASE WHEN trial_started = 1   THEN user_id END) AS total_trial_starts,
         COUNT(DISTINCT CASE WHEN trial_completed = 1 THEN user_id END) AS total_trial_completed,
         COUNT(DISTINCT CASE WHEN converted_paid = 1  THEN user_id END) AS total_paid_conversions
  FROM funnel_stages
),
conversion_rates AS (
  SELECT *,
         ROUND(1.0 * total_signups          / NULLIF(total_landed, 0)          * 100, 2) AS landing_to_signup_rate,
         ROUND(1.0 * total_trial_starts     / NULLIF(total_signups, 0)         * 100, 2) AS signup_to_trial_rate,
         ROUND(1.0 * total_trial_completed  / NULLIF(total_trial_starts, 0)    * 100, 2) AS trial_completion_rate,
         ROUND(1.0 * total_paid_conversions / NULLIF(total_trial_completed, 0) * 100, 2) AS trial_to_paid_rate,
         ROUND(1.0 * total_paid_conversions / NULLIF(total_landed, 0)          * 100, 2) AS end_to_end_conversion_rate
  FROM stage_summary
)
SELECT 'Landing' AS funnel_stage, total_landed AS users_at_stage, NULL AS conversion_rate_pct, 'Entry point' AS stage_description FROM conversion_rates
UNION ALL SELECT 'Signup',          total_signups,          landing_to_signup_rate, 'Signup form completion'   FROM conversion_rates
UNION ALL SELECT 'Trial-Start',     total_trial_starts,     signup_to_trial_rate,   'Activated trial'          FROM conversion_rates
UNION ALL SELECT 'Trial-Completed', total_trial_completed,  trial_completion_rate,  'Finished 7-day trial'     FROM conversion_rates
UNION ALL SELECT 'Paid-Conversion', total_paid_conversions, trial_to_paid_rate,     'Subscribed to a paid plan' FROM conversion_rates;
```

| funnel_stage | users_at_stage | conversion_rate_pct | stage_description |
|---|---|---|---|
| Landing | 6 | NULL | Entry point |
| Signup | 6 | 100.0 | Signup form completion |
| Trial-Start | 4 | 66.67 | Activated trial |
| Trial-Completed | 2 | 50.0 | Finished 7-day trial |
| Paid-Conversion | 1 | 50.0 | Subscribed to a paid plan |

*5 rows*

## 6.5 Explanation

1. **`funnel_stages`:** conditional aggregation, `MAX(CASE WHEN event_type = ... THEN 1 ELSE 0 END)` per stage, collapses the event log to **one row per user** with a 0/1 flag for each stage they ever reached. A user who lands twice still gets a single `landed = 1`.
2. **`stage_summary`:** counts the distinct users at each stage.
3. **`conversion_rates`:** each rate divides a stage by the stage before it (`NULLIF` protects against zero denominators); the last divides paid by landed for the end-to-end rate. Multiplying `1.0 *` first forces decimal division.
4. **Reshape with `UNION ALL`:** the five stage rows stack into one tidy table, one row per stage, in funnel order.

> **WARN: “Ever reached” is not “reached in order”** This funnel flags a stage if the user **ever** did it. A user with a Trial-Start but no Signup event (a tracking gap) would still be counted. A strict funnel also checks that the dates are in order. Decide which definition the business wants and say so.

## 6.6 So what? The business insight

End-to-end conversion is **16.7%** (1 paid customer from 6 landings) and the biggest leak is **signup to trial**: a third of signups never activate. Fix activation first (onboarding, trial-start nudges), then trial completion (50%), since the trial-to-paid close rate is comparatively healthy.

## 6.7 Interview lens: on this exact case

> **INTERVIEW: Signup-to-trial drops from 100% to 66.7%. Onboarding failure or low-intent signups? How do you tell from the data?** Segment the leak: split activation by campaign source (Organic, Paid-Search, Social) to separate intent quality from product friction before prescribing a fix.

> **INTERVIEW: User 1006 lands twice from different sources, then converts. Which source gets credit for the signup?** Identity and dedupe: define one-user-one-journey rules (first source, last source, or multi-touch) up front, because funnel maths silently depends on the attribution choice.

> **INTERVIEW: This is 6 users. Tomorrow it is 6 million events a day. What breaks in your approach?** Scale thinking: event instrumentation and sessionization replace hand-traced funnels; stage definitions must be versioned, backfilled and guarded against instrumentation drift.

> **INTERVIEW: User 1006 lands twice, Organic first and Social second, then converts down the Social path. Which source owns that signup?** First touch credits discovery (Organic), last touch credits conversion (Social). The funnel total stays 1 either way, but channel ROI flips, so the rule must come before the report.

> **INTERVIEW: Trial-to-paid reads 50% (1 of 2), but 1001 converted a day after finishing the trial while 1006 finished on 14 March with no conversion yet. Same thing?** Censoring: 1006 may simply need more days. Conversion rates need a fixed follow-up window (for example 14 days after trial) or recent completers unfairly inflate the denominator.

> **INTERVIEW: Paid-Search drove 2 signups and zero trials; Organic drove 3 landings and the only paid conversion. Verdict on paid spend?** Source quality with humility: n = 6 forbids budget verdicts, but the directional signal (paid signups stall at activation) tells you exactly what to validate at scale: signup-to-trial by source.

## 6.8 Go deeper

### Segment the leak by source (last touch)

Credit each user to the source of their **most recent** Landing, then compute the signup-to-trial rate by source:

```sql
WITH last_touch AS (
  SELECT user_id, campaign_source
  FROM (SELECT user_id, campaign_source,
               ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY event_date DESC, event_id DESC) AS rn
        FROM funnel_events WHERE event_type = 'Landing')
  WHERE rn = 1
),
flags AS (
  SELECT user_id,
         MAX(event_type = 'Signup')          AS signed_up,
         MAX(event_type = 'Trial-Start')     AS trial_started,
         MAX(event_type = 'Paid-Conversion') AS paid
  FROM funnel_events GROUP BY user_id
)
SELECT t.campaign_source,
       COUNT(*)                AS users,
       SUM(f.signed_up)        AS signups,
       SUM(f.trial_started)    AS trials,
       SUM(f.paid)             AS paid,
       ROUND(100.0 * SUM(f.trial_started) / SUM(f.signed_up), 1) AS signup_to_trial_pct
FROM last_touch t JOIN flags f ON f.user_id = t.user_id
GROUP BY t.campaign_source
ORDER BY signup_to_trial_pct DESC, t.campaign_source;
```

| campaign_source | users | signups | trials | paid | signup_to_trial_pct |
|---|---|---|---|---|---|
| Organic | 2 | 2 | 2 | 1 | 100.0 |
| Social | 2 | 2 | 2 | 0 | 100.0 |
| Paid-Search | 2 | 2 | 0 | 0 | 0.0 |

*3 rows*

Paid-Search signups never start a trial (0%), while Organic and Social signups all do: the leak is concentrated in one acquisition channel, which points to **intent quality**, not a broken trial page. With six users, treat it as a hypothesis to validate.

### First touch versus last touch

User 1006 is the test case. Compare who gets credit for the **paid conversion** under each rule:

```sql
WITH touches AS (
  SELECT user_id, campaign_source,
         ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY event_date, event_id)      AS first_rn,
         ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY event_date DESC, event_id DESC) AS last_rn
  FROM funnel_events WHERE event_type = 'Landing'
),
paid AS (SELECT DISTINCT user_id FROM funnel_events WHERE event_type = 'Paid-Conversion')
SELECT 'first touch' AS rule, t.campaign_source AS credited_source, COUNT(*) AS landed_users,
       SUM(CASE WHEN p.user_id IS NOT NULL THEN 1 ELSE 0 END) AS paid_users
FROM touches t LEFT JOIN paid p ON p.user_id = t.user_id
WHERE t.first_rn = 1
GROUP BY t.campaign_source
UNION ALL
SELECT 'last touch', t.campaign_source, COUNT(*),
       SUM(CASE WHEN p.user_id IS NOT NULL THEN 1 ELSE 0 END)
FROM touches t LEFT JOIN paid p ON p.user_id = t.user_id
WHERE t.last_rn = 1
GROUP BY t.campaign_source
ORDER BY rule, credited_source;
```

| rule | credited_source | landed_users | paid_users |
|---|---|---|---|
| first touch | Organic | 3 | 1 |
| first touch | Paid-Search | 2 | 0 |
| first touch | Social | 1 | 0 |
| last touch | Organic | 2 | 1 |
| last touch | Paid-Search | 2 | 0 |
| last touch | Social | 2 | 0 |

*6 rows*

Here the only paid customer (1001) is Organic under both rules, so the rule does not change the paid count. But 1006 moves from **Organic** (first touch) to **Social** (last touch), changing each channel’s landed-user count and every ratio built on it. Pick the rule before you report.

### Trial-to-paid with a follow-up window

On 15 March, only 1001 has had time to convert. Compute how long each trial completer has been observable:

```sql
SELECT user_id,
       MIN(CASE WHEN event_type = 'Trial-Completed' THEN event_date END) AS completed_on,
       CAST(julianday('2024-03-15') - julianday(MIN(CASE WHEN event_type = 'Trial-Completed' THEN event_date END)) AS INTEGER) AS days_observed,
       MAX(event_type = 'Paid-Conversion') AS has_paid,
       CASE WHEN julianday('2024-03-15') - julianday(MIN(CASE WHEN event_type = 'Trial-Completed' THEN event_date END)) >= 14
            THEN 'mature' ELSE 'still maturing' END AS follow_up_status
FROM funnel_events
GROUP BY user_id
HAVING MAX(event_type = 'Trial-Completed') = 1
ORDER BY user_id;
```

| user_id | completed_on | days_observed | has_paid | follow_up_status |
|---|---|---|---|---|
| 1001 | 2024-03-09 | 6 | 1 | still maturing |
| 1006 | 2024-03-14 | 1 | 0 | still maturing |

*2 rows*

As of 15 March neither completer has the full 14-day follow-up window, so “1 of 2 = 50%” is a **provisional** rate. A mature trial-to-paid figure needs a cohort cut-off, such as only counting trials completed at least 14 days ago.

## 6.9 Practice

1. How many users are **lost** at each step (absolute drop, not a percentage)?
2. Which steps have the **steepest relative drop** (lowest percentage of the previous step)?
3. How many days did user 1001 take from Landing to Paid-Conversion?

### Answer key

```sql
WITH stage AS (
  SELECT event_type, COUNT(DISTINCT user_id) AS users,
         CASE event_type WHEN 'Landing' THEN 1 WHEN 'Signup' THEN 2 WHEN 'Trial-Start' THEN 3
                         WHEN 'Trial-Completed' THEN 4 ELSE 5 END AS step
  FROM funnel_events GROUP BY event_type
)
SELECT event_type, users,
       LAG(users) OVER (ORDER BY step) - users AS users_lost_from_previous_step
FROM stage
ORDER BY step;
```

| event_type | users | users_lost_from_previous_step |
|---|---|---|
| Landing | 6 | NULL |
| Signup | 6 | 0 |
| Trial-Start | 4 | 2 |
| Trial-Completed | 2 | 2 |
| Paid-Conversion | 1 | 1 |

*5 rows*

```sql
WITH stage AS (
  SELECT event_type, COUNT(DISTINCT user_id) AS users,
         CASE event_type WHEN 'Landing' THEN 1 WHEN 'Signup' THEN 2 WHEN 'Trial-Start' THEN 3
                         WHEN 'Trial-Completed' THEN 4 ELSE 5 END AS step
  FROM funnel_events GROUP BY event_type
),
rates AS (
  SELECT event_type, ROUND(100.0 * users / LAG(users) OVER (ORDER BY step), 1) AS pct_of_previous
  FROM stage
)
SELECT event_type, pct_of_previous
FROM rates
WHERE pct_of_previous IS NOT NULL
ORDER BY pct_of_previous, event_type;
```

| event_type | pct_of_previous |
|---|---|
| Paid-Conversion | 50.0 |
| Trial-Completed | 50.0 |
| Trial-Start | 66.7 |
| Signup | 100.0 |

*4 rows*

```sql
SELECT CAST(julianday(MAX(CASE WHEN event_type = 'Paid-Conversion' THEN event_date END))
          - julianday(MIN(CASE WHEN event_type = 'Landing' THEN event_date END)) AS INTEGER) AS days_to_paid
FROM funnel_events
WHERE user_id = 1001;
```

| days_to_paid |
|---|
| 9 |

*1 row*

> **TIP: Exercise 2** Trial completion and trial-to-paid tie at 50% for the steepest relative drop, while signup-to-trial loses the most people in absolute terms (two, at 66.7%). Absolute and relative drops can point at different steps; report both.

## 6.10 Recap

- Collapse events to **one row per user** with `MAX(CASE WHEN ...)` flags, then count distinct users per stage.
- Count **distinct users**, not events: a double landing must not inflate the top of the funnel.
- Step-to-step rates find the bottleneck; the end-to-end rate gives the headline.
- Decide the attribution rule (first or last touch) **before** reporting by channel.
- Rates built on recent completers are provisional: use a fixed follow-up window.
- State what you would check at scale: instrumentation, stage definitions, source splits.


---

# Case Study 7: Multi-Touch Revenue Attribution

meta: Advanced | 40 min | Group C: Product and marketing | Company context: Duolingo growth and finance

## 7.1 Business problem

Duolingo’s growth team is arguing with finance over **which marketing channels deserve credit for subscription revenue**. The current **last-click** model hands 100% of the credit to the final touch (usually Email), even when the user discovered the app through a Paid Search ad weeks earlier. Discovery channels look worthless and closing channels look heroic, and budget follows the distortion.

The fix is **multi-touch attribution**, computed two ways for comparison. **Linear** splits each subscription’s revenue *evenly across every touch* in that customer’s journey. **Position-Based 40-20-40** gives **40% to the first touch** (discovery), **40% to the last** (conversion) and splits the remaining **20% across the middle touches**, encoding the belief that openings and closes matter most.

Each channel then gets **conversions influenced**, **total attributed revenue** and **share of revenue per model**. Expect the models to disagree: that disagreement *is* the finding. The recommendation must hold under every lens, above all the fate of **Paid Search**, the smallest channel under both models yet the journey-starter finance wants to cut.

> **NOTE: Grain** One output row per channel per attribution model.

## 7.2 Dataset and schema

```sql
CREATE TABLE customer_journey (
  journey_id         INTEGER PRIMARY KEY,
  customer_id        INTEGER,
  touchpoint_channel TEXT,
  touchpoint_date    DATE,
  touchpoint_type    TEXT      -- 'first', 'middle' or 'last'
);
CREATE TABLE subscriptions (
  subscription_id    INTEGER PRIMARY KEY,
  customer_id        INTEGER,
  subscription_date  DATE,
  subscription_value DECIMAL(10,2),
  subscription_type  TEXT
);
INSERT INTO customer_journey (customer_id, touchpoint_channel, touchpoint_date, touchpoint_type) VALUES
 (201, 'Paid Search', '2024-01-02', 'first'),  (201, 'Organic', '2024-01-10', 'middle'), (201, 'Email', '2024-01-22', 'last'),
 (202, 'Social',      '2024-01-05', 'first'),  (202, 'Organic', '2024-01-11', 'middle'), (202, 'Organic', '2024-01-16', 'middle'), (202, 'Email', '2024-01-25', 'last'),
 (203, 'Referral',    '2024-02-01', 'first'),  (203, 'Organic', '2024-02-08', 'middle'), (203, 'Referral', '2024-02-15', 'last'),
 (204, 'Organic',     '2024-02-10', 'first'),  (204, 'Social',  '2024-02-14', 'middle'), (204, 'Email', '2024-02-20', 'last'),
 (205, 'Organic',     '2024-03-01', 'first'),  (205, 'Organic', '2024-03-12', 'last');
INSERT INTO subscriptions VALUES
 (1, 201, '2024-01-24', 499, 'Annual'),
 (2, 202, '2024-01-28', 499, 'Annual'),
 (3, 203, '2024-02-17', 599, 'Annual-Plus'),
 (4, 204, '2024-02-22', 299, 'Quarterly'),
 (5, 205, '2024-03-14', 149, 'Monthly');
```

*OK* (5 rows affected)

## 7.3 Explore before you aggregate

How long are the journeys, and how long do they take?

```sql
SELECT s.customer_id, s.subscription_type, s.subscription_value,
       COUNT(j.journey_id) AS touches,
       COUNT(DISTINCT j.touchpoint_channel) AS channels,
       CAST(julianday(s.subscription_date) - julianday(MIN(j.touchpoint_date)) AS INTEGER) AS days_to_convert
FROM subscriptions s
JOIN customer_journey j ON j.customer_id = s.customer_id AND j.touchpoint_date < s.subscription_date
GROUP BY s.customer_id, s.subscription_type, s.subscription_value
ORDER BY s.customer_id;
```

| customer_id | subscription_type | subscription_value | touches | channels | days_to_convert |
|---|---|---|---|---|---|
| 201 | Annual | 499 | 3 | 3 | 22 |
| 202 | Annual | 499 | 4 | 3 | 23 |
| 203 | Annual-Plus | 599 | 3 | 2 | 16 |
| 204 | Quarterly | 299 | 3 | 3 | 12 |
| 205 | Monthly | 149 | 2 | 1 | 13 |

*5 rows*

Five subscriptions with journeys of 2 to 4 touches. Customer 205 converts in 13 days on a Rs.149 monthly plan; customer 201 takes 22 days for a Rs.499 annual plan. Total revenue to distribute: Rs.2,045.

## 7.4 Solution

```sql
WITH multi_touch_linear AS (
  SELECT s.customer_id, cj.touchpoint_channel, s.subscription_value,
         COUNT(*) OVER (PARTITION BY s.customer_id) AS channel_count,
         ROUND(s.subscription_value / COUNT(*) OVER (PARTITION BY s.customer_id), 2) AS attributed_revenue
  FROM subscriptions s
  LEFT JOIN customer_journey cj ON s.customer_id = cj.customer_id AND cj.touchpoint_date < s.subscription_date
  WHERE cj.journey_id IS NOT NULL
),
multi_touch_position_based AS (
  SELECT s.customer_id, cj.touchpoint_channel, cj.touchpoint_type, s.subscription_value,
         CASE WHEN cj.touchpoint_type = 'first'  THEN ROUND(s.subscription_value * 0.40, 2)
              WHEN cj.touchpoint_type = 'last'   THEN ROUND(s.subscription_value * 0.40, 2)
              WHEN cj.touchpoint_type = 'middle' THEN ROUND(s.subscription_value * 0.20
                   / COUNT(*) OVER (PARTITION BY s.customer_id, cj.touchpoint_type), 2)
              ELSE 0 END AS attributed_revenue
  FROM subscriptions s
  LEFT JOIN customer_journey cj ON s.customer_id = cj.customer_id AND cj.touchpoint_date < s.subscription_date
  WHERE cj.journey_id IS NOT NULL
),
channel_summary_linear AS (
  SELECT touchpoint_channel, 'Linear' AS model,
         COUNT(DISTINCT customer_id) AS conversions,
         ROUND(SUM(attributed_revenue), 2) AS total_attributed_revenue,
         ROUND(AVG(attributed_revenue), 2) AS avg_per_conversion
  FROM multi_touch_linear
  WHERE touchpoint_channel IS NOT NULL
  GROUP BY touchpoint_channel
),
channel_summary_position AS (
  SELECT touchpoint_channel, 'Position-Based-40-20-40' AS model,
         COUNT(DISTINCT customer_id) AS conversions,
         ROUND(SUM(attributed_revenue), 2) AS total_attributed_revenue,
         ROUND(AVG(attributed_revenue), 2) AS avg_per_conversion
  FROM multi_touch_position_based
  WHERE touchpoint_channel IS NOT NULL
  GROUP BY touchpoint_channel
)
SELECT touchpoint_channel, model, conversions, total_attributed_revenue, avg_per_conversion,
       ROUND(total_attributed_revenue / SUM(total_attributed_revenue) OVER (PARTITION BY model) * 100, 2) AS revenue_percentage
FROM (SELECT * FROM channel_summary_linear UNION ALL SELECT * FROM channel_summary_position)
ORDER BY model, total_attributed_revenue DESC;
```

| touchpoint_channel | model | conversions | total_attributed_revenue | avg_per_conversion | revenue_percentage |
|---|---|---|---|---|---|
| Organic | Linear | 5 | 860.0 | 122.86 | 42.24 |
| Referral | Linear | 1 | 398.0 | 199.0 | 19.55 |
| Email | Linear | 3 | 389.0 | 129.67 | 19.11 |
| Social | Linear | 2 | 223.0 | 111.5 | 10.95 |
| Paid Search | Linear | 1 | 166.0 | 166.0 | 8.15 |
| Organic | Position-Based-40-20-40 | 5 | 558.2 | 79.74 | 27.7 |
| Email | Position-Based-40-20-40 | 3 | 518.8 | 172.93 | 25.74 |
| Referral | Position-Based-40-20-40 | 1 | 479.2 | 239.6 | 23.78 |
| Social | Position-Based-40-20-40 | 2 | 259.4 | 129.7 | 12.87 |
| Paid Search | Position-Based-40-20-40 | 1 | 199.6 | 199.6 | 9.9 |

*10 rows*

## 7.5 Explanation

1. **Linear CTE:** join each subscription to every touch that happened **before** the subscription date (`touchpoint_date < subscription_date`), count the touches per customer with `COUNT(*) OVER (PARTITION BY customer_id)`, and give each touch an equal share, `value / touches`.
2. **Position-based CTE:** the same join, but a `CASE` on the touch type assigns 40% to the first touch, 40% to the last, and the remaining 20% divided among the middle touches. The middle split uses a window count partitioned by customer **and** touch type.
3. **Channel summaries:** group each model by channel: **conversions influenced** (`COUNT(DISTINCT customer_id)`), total attributed revenue and an average.
4. **Final select:** stack the two models with `UNION ALL`, then compute each channel’s share of its model’s total with a windowed `SUM ... OVER (PARTITION BY model)`.
5. **A reconciliation you must run:** each model must distribute exactly the revenue that exists (Rs.2,045 here). If a model’s totals do not add up, a join dropped or duplicated touches.

> **WARN: The “avg_per_conversion” label is a trap** `AVG(attributed_revenue)` averages **touchpoint rows**, not conversions. A channel that appears twice in one journey (Referral opens and closes customer 203) is averaged over two rows of Rs.239.60, which equals one 40% share, not the Rs.479.20 it actually earned from that conversion. Name this column “average per touch” or divide total revenue by conversions.

## 7.6 So what? The business insight

Under **last-click** Email takes **63%** of the revenue (it closed three of the five subscriptions), but multi-touch tells a different story. **Organic leads Linear** (about 42%), and Email’s share falls to **19% (Linear) and 25% (Position-Based)**. **Referral** earns 23% under Position-Based from a single conversion and has the best average per touch (Rs.239.60). **Paid Search is the smallest channel under both models** (8% and 10%), yet it opened a Rs.499 annual subscription. Shift budget toward the discovery channels that start the journeys Email merely closes, and do not cut Paid Search on these numbers.

## 7.7 Interview lens: on this exact case

> **INTERVIEW: Linear says Organic, Position-Based says Organic and Email, last-click says Email. Which number goes to finance?** There is no single truth. Present the range across models, explain what each assumes about buyer behaviour, and recommend budget shifts that hold under all of them instead of picking a favourite.

> **INTERVIEW: Paid Search is the smallest channel under both models and finance wants it cut. Your call?** Defend discovery: Paid Search starts journeys that Email closes. Cutting the smallest-attributed channel starves the top of the funnel, so show first-touch share before agreeing to any cut.

> **INTERVIEW: Customer 205 converts after just 2 Organic touches while 202 needs 4 touches across channels. Does journey length break linear attribution?** Dilution awareness: linear credit shrinks per touch as journeys lengthen, punishing long considered journeys. That is why position-based exists, and when to prefer each.

> **INTERVIEW: Customer 205 converts in 13 days on a Rs.149 monthly plan; 201 takes 22 days for Rs.499. Do faster journeys buy cheaper plans? What follows for spend?** Journey-length economics: if quick converters buy small and slow journeys buy big, cutting upper-funnel spend to chase efficiency also kills annual-plan pipeline. Segment value by journey shape before reallocating.

> **INTERVIEW: Referral posts the best average per touch (Rs.239.60) on a single conversion. Would you scale spend on n = 1?** The best average on the thinnest base is the most dangerous number in the table. Demand replication (more referral conversions) before scaling a one-observation story.

> **INTERVIEW: Email appears as both middle and last touch in the same journeys. Does linear’s even split misprice the assist versus the close?** Role-aware credit: a channel that assists and closes in one journey deserves role-split thinking, which is the argument position-based makes. Compare the Email rows across models.

## 7.8 Go deeper

### All four models side by side

Last-click and first-click are the simplest baselines. Compute every model in one table so the budget conversation has the whole range in front of it:

```sql
WITH j AS (
  SELECT s.customer_id, s.subscription_value AS v, c.touchpoint_channel AS channel, c.touchpoint_type AS t,
         COUNT(*) OVER (PARTITION BY s.customer_id) AS n,
         SUM(c.touchpoint_type = 'middle') OVER (PARTITION BY s.customer_id) AS n_mid
  FROM subscriptions s
  JOIN customer_journey c ON c.customer_id = s.customer_id AND c.touchpoint_date < s.subscription_date
),
credit AS (
  SELECT channel,
         CASE WHEN t = 'last'  THEN v ELSE 0 END                AS last_click,
         CASE WHEN t = 'first' THEN v ELSE 0 END                AS first_click,
         v * 1.0 / n                                            AS linear,
         CASE t WHEN 'first' THEN 0.4 * v WHEN 'last' THEN 0.4 * v ELSE 0.2 * v / n_mid END AS position_based
  FROM j
)
SELECT channel,
       ROUND(SUM(last_click), 0)     AS last_click,
       ROUND(SUM(first_click), 0)    AS first_click,
       ROUND(SUM(linear), 0)         AS linear,
       ROUND(SUM(position_based), 0) AS position_based
FROM credit
GROUP BY channel
ORDER BY linear DESC;
```

| channel | last_click | first_click | linear | position_based |
|---|---|---|---|---|
| Organic | 149.0 | 448.0 | 864.0 | 558.0 |
| Referral | 599.0 | 599.0 | 399.0 | 479.0 |
| Email | 1297.0 | 0.0 | 391.0 | 519.0 |
| Social | 0.0 | 499.0 | 224.0 | 259.0 |
| Paid Search | 0.0 | 499.0 | 166.0 | 200.0 |

*5 rows*

Read across each row. **Paid Search** earns Rs.0 in last-click but Rs.499 in first-click: finance’s cut looks right under one model and disastrous under another. **Email** earns Rs.1,297 in last-click and Rs.391 in linear. The row-wise range is the honest answer.

### Do not trust the label: derive the touch order

The data arrived with `first`, `middle` and `last` pre-labelled. In real data you rebuild them from the dates. Check they agree, and note the tie-break you must decide on (two touches on the same day):

```sql
WITH ranked AS (
  SELECT journey_id, customer_id, touchpoint_channel, touchpoint_type,
         ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY touchpoint_date, journey_id)      AS pos_asc,
         ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY touchpoint_date DESC, journey_id DESC) AS pos_desc
  FROM customer_journey
)
SELECT COUNT(*) AS touches,
       SUM(CASE WHEN touchpoint_type = CASE WHEN pos_asc = 1 THEN 'first' WHEN pos_desc = 1 THEN 'last' ELSE 'middle' END
                THEN 1 ELSE 0 END) AS labels_that_match
FROM ranked;
```

| touches | labels_that_match |
|---|---|
| 15 | 15 |

*1 row*

All labels match the derived order, so the pre-labelled column is safe here. Always include a deterministic tie-breaker (`journey_id`) in the `ORDER BY`, or the “first” touch may change between runs.

### A custom model: weight recent touches more

Neither model rewards recency smoothly. A simple time-decay weight gives each touch `1 / (1 + days before conversion)`, normalised within the journey:

```sql
WITH t AS (
  SELECT s.customer_id, s.subscription_value AS v, c.touchpoint_channel AS channel,
         1.0 / (1 + julianday(s.subscription_date) - julianday(c.touchpoint_date)) AS w
  FROM subscriptions s
  JOIN customer_journey c ON c.customer_id = s.customer_id AND c.touchpoint_date < s.subscription_date
),
norm AS (
  SELECT channel, v * w / SUM(w) OVER (PARTITION BY customer_id) AS credit FROM t
)
SELECT channel, ROUND(SUM(credit), 0) AS time_decay_revenue,
       ROUND(100.0 * SUM(credit) / (SELECT SUM(subscription_value) FROM subscriptions), 1) AS share_pct
FROM norm
GROUP BY channel
ORDER BY time_decay_revenue DESC;
```

| channel | time_decay_revenue | share_pct |
|---|---|---|
| Email | 860.0 | 42.1 |
| Organic | 546.0 | 26.7 |
| Referral | 477.0 | 23.3 |
| Social | 113.0 | 5.5 |
| Paid Search | 49.0 | 2.4 |

*5 rows*

Under time decay the closing channels gain and the early ones fade. Any weighting is a **belief** about how buyers behave, so state it openly and compare it with the other models rather than presenting it as measurement.

## 7.9 Practice

1. How many distinct **customers** did each channel touch (conversions influenced)?
2. What is the average number of **days from first touch to subscription** per plan type?
3. Which customers have the **same channel more than once** in their journey?

### Answer key

```sql
SELECT touchpoint_channel, COUNT(DISTINCT customer_id) AS customers_touched
FROM customer_journey
GROUP BY touchpoint_channel
ORDER BY customers_touched DESC, touchpoint_channel;
```

| touchpoint_channel | customers_touched |
|---|---|
| Organic | 5 |
| Email | 3 |
| Social | 2 |
| Paid Search | 1 |
| Referral | 1 |

*5 rows*

```sql
SELECT s.subscription_type,
       ROUND(AVG(julianday(s.subscription_date) - julianday(f.first_touch)), 1) AS avg_days_to_convert
FROM subscriptions s
JOIN (SELECT customer_id, MIN(touchpoint_date) AS first_touch FROM customer_journey GROUP BY customer_id) f
  ON f.customer_id = s.customer_id
GROUP BY s.subscription_type
ORDER BY avg_days_to_convert DESC;
```

| subscription_type | avg_days_to_convert |
|---|---|
| Annual | 22.5 |
| Annual-Plus | 16.0 |
| Monthly | 13.0 |
| Quarterly | 12.0 |

*4 rows*

```sql
SELECT customer_id, touchpoint_channel, COUNT(*) AS touches
FROM customer_journey
GROUP BY customer_id, touchpoint_channel
HAVING COUNT(*) > 1
ORDER BY customer_id;
```

| customer_id | touchpoint_channel | touches |
|---|---|---|
| 202 | Organic | 2 |
| 203 | Referral | 2 |
| 205 | Organic | 2 |

*3 rows*

> **TIP: Exercise 3** Repeated channels are where “conversions influenced” (distinct customers) and “touches” (rows) diverge. Decide which one a report means before you label a column.

## 7.10 Recap

- **Linear** gives each touch an equal share; **Position-Based** gives 40% to the first, 40% to the last and 20% to the middle touches.
- Join touches **before** the conversion date, and reconcile each model’s total to the revenue that exists.
- Averaging over touchpoint rows is not “average per conversion”: check what a column really averages.
- Compare **all** models (including first-click and last-click) side by side; the range is the finding.
- Derive first/middle/last from the dates with a deterministic tie-breaker; do not trust pre-labelled data.
- A single conversion is not a trend: demand replication before scaling a channel.


---

# Case Study 8: Stockout Risk Prediction

meta: Advanced | 40 min | Group D: Operations and supply chain | Company context: Flipkart supply chain

## 8.1 Business problem

Flipkart’s supply chain team keeps getting **blindsided by stockouts on trending products right before sale events**: empty shelves that cost revenue and seller trust at the worst possible moment. They need an early-warning query, not another post-mortem.

The logic runs in three layers. First, **sales velocity**: each product’s *average daily units sold*, estimated from recent history. Second, **lead-time consumption**: velocity times the supplier’s **lead time in days** (the gap between placing a purchase order and the stock arriving), which is how much will sell out *while waiting for the restock*. Third, the verdict: current stock minus that consumption gives **projected stock at receipt**, and dividing stock by velocity gives **days of supply remaining**.

Each product lands in a risk bucket (**CRITICAL**, **HIGH**, **MEDIUM** or **LOW**) mapped to an action procurement can execute directly: **REPLENISH_IMMEDIATELY**, **REPLENISH_WITHIN_7_DAYS** or **MONITOR**. The output is a purchase-order list, not a report.

> **NOTE: Grain** One output row per product, as of a fixed date (10 March 2024).

## 8.2 Dataset and schema

```sql
CREATE TABLE products (
  product_id         INTEGER PRIMARY KEY,
  product_name       TEXT,
  current_stock      INTEGER,
  warehouse_location TEXT
);
CREATE TABLE sales (
  sale_id    INTEGER PRIMARY KEY,
  product_id INTEGER,
  units_sold INTEGER,
  sale_date  DATE,
  FOREIGN KEY (product_id) REFERENCES products(product_id)
);
CREATE TABLE suppliers (
  product_id       INTEGER PRIMARY KEY,
  lead_time_days   INTEGER,
  reorder_quantity INTEGER,
  FOREIGN KEY (product_id) REFERENCES products(product_id)
);
INSERT INTO products VALUES
 (1, 'Wireless Earbuds',  63, 'Bengaluru'), (2, 'USB-C Cable',   80, 'Bengaluru'),
 (3, 'Laptop Stand',      29, 'Hyderabad'), (4, 'Phone Case',   340, 'Delhi'),
 (5, 'Screen Protector', 200, 'Delhi'),     (6, 'Power Bank',   120, 'Hyderabad'),
 (7, 'Selfie Stick',      65, 'Bengaluru');
INSERT INTO suppliers VALUES
 (1, 5, 100), (2, 6, 150), (3, 21, 50), (4, 7, 200), (5, 5, 500), (6, 7, 150), (7, 3, 80);
INSERT INTO sales (product_id, units_sold, sale_date) VALUES
 (1, 14, '2024-03-06'), (1, 16, '2024-03-07'), (1, 17, '2024-03-08'), (1, 16, '2024-03-09'),
 (2, 19, '2024-03-06'), (2, 20, '2024-03-07'), (2, 21, '2024-03-08'), (2, 20, '2024-03-09'),
 (3,  7, '2024-03-06'), (3,  7, '2024-03-07'), (3,  8, '2024-03-08'), (3,  7, '2024-03-09'),
 (4, 11, '2024-03-06'), (4, 12, '2024-03-07'), (4, 13, '2024-03-08'), (4, 12, '2024-03-09'),
 (4, 40, '2023-12-01'),
 (5,  1, '2024-03-06'), (5,  2, '2024-03-07'), (5,  1, '2024-03-08'), (5,  2, '2024-03-09'),
 (6,  9, '2024-03-06'), (6, 10, '2024-03-07'), (6, 11, '2024-03-08'), (6, 10, '2024-03-09'),
 (7,  9, '2024-03-06'), (7, 10, '2024-03-07'), (7, 11, '2024-03-08'), (7, 10, '2024-03-09');
```

*OK* (29 rows affected)

## 8.3 Explore before you aggregate

How much sales history does each product really have inside the 30-day window?

```sql
SELECT p.product_name,
       COUNT(s.sale_id)               AS sale_rows_in_window,
       COUNT(DISTINCT s.sale_date)    AS distinct_days,
       MIN(s.sale_date)               AS first_day,
       MAX(s.sale_date)               AS last_day
FROM products p
LEFT JOIN sales s ON s.product_id = p.product_id
                 AND s.sale_date >= DATE('2024-03-10', '-30 days')
GROUP BY p.product_id, p.product_name
ORDER BY p.product_id;
```

| product_name | sale_rows_in_window | distinct_days | first_day | last_day |
|---|---|---|---|---|
| Wireless Earbuds | 4 | 4 | 2024-03-06 | 2024-03-09 |
| USB-C Cable | 4 | 4 | 2024-03-06 | 2024-03-09 |
| Laptop Stand | 4 | 4 | 2024-03-06 | 2024-03-09 |
| Phone Case | 4 | 4 | 2024-03-06 | 2024-03-09 |
| Screen Protector | 4 | 4 | 2024-03-06 | 2024-03-09 |
| Power Bank | 4 | 4 | 2024-03-06 | 2024-03-09 |
| Selfie Stick | 4 | 4 | 2024-03-06 | 2024-03-09 |

*7 rows*

Every product has exactly **four days** of history (6 to 9 March), although lead times run from 3 to 21 days. Keep that mismatch in mind. (Phone Case also has one old December sale, which the window correctly leaves out.)

## 8.4 Solution

```sql
WITH daily_sales AS (
  SELECT product_id,
         SUM(units_sold)             AS total_sales,
         COUNT(DISTINCT sale_date)   AS sale_days,
         AVG(units_sold)             AS avg_daily_sales
  FROM sales
  WHERE sale_date >= DATE('2024-03-10', '-30 days')
  GROUP BY product_id
),
sales_velocity AS (
  SELECT p.product_id, p.product_name, p.current_stock, s.lead_time_days, s.reorder_quantity,
         ds.avg_daily_sales,
         ROUND(ds.avg_daily_sales * s.lead_time_days, 2)                 AS consumption_during_lead_time,
         ROUND(p.current_stock - (ds.avg_daily_sales * s.lead_time_days), 2) AS projected_stock_at_receipt,
         CASE WHEN p.current_stock <= (ds.avg_daily_sales * s.lead_time_days * 1.5) THEN 'CRITICAL'
              WHEN p.current_stock <= (ds.avg_daily_sales * s.lead_time_days * 2)   THEN 'HIGH'
              WHEN p.current_stock <= (ds.avg_daily_sales * 7)                      THEN 'MEDIUM'
              ELSE 'LOW' END AS stockout_risk,
         ROUND(p.current_stock / NULLIF(ds.avg_daily_sales, 0), 0) AS days_of_supply
  FROM products p
  LEFT JOIN daily_sales ds ON p.product_id = ds.product_id
  INNER JOIN suppliers s   ON p.product_id = s.product_id
)
SELECT product_id, product_name, current_stock, lead_time_days, reorder_quantity,
       ROUND(avg_daily_sales, 2) AS avg_daily_sales,
       consumption_during_lead_time, projected_stock_at_receipt, stockout_risk, days_of_supply,
       CASE WHEN stockout_risk IN ('CRITICAL', 'HIGH') THEN 'REPLENISH_IMMEDIATELY'
            WHEN stockout_risk = 'MEDIUM'              THEN 'REPLENISH_WITHIN_7_DAYS'
            ELSE 'MONITOR' END AS action_required
FROM sales_velocity
ORDER BY stockout_risk DESC, days_of_supply ASC;
```

| product_id | product_name | current_stock | lead_time_days | reorder_quantity | avg_daily_sales | consumption_during_lead_time | projected_stock_at_receipt | stockout_risk | days_of_supply | action_required |
|---|---|---|---|---|---|---|---|---|---|---|
| 7 | Selfie Stick | 65 | 3 | 80 | 10.0 | 30.0 | 35.0 | MEDIUM | 7.0 | REPLENISH_WITHIN_7_DAYS |
| 4 | Phone Case | 340 | 7 | 200 | 12.0 | 84.0 | 256.0 | LOW | 28.0 | MONITOR |
| 5 | Screen Protector | 200 | 5 | 500 | 1.5 | 7.5 | 192.5 | LOW | 133.0 | MONITOR |
| 6 | Power Bank | 120 | 7 | 150 | 10.0 | 70.0 | 50.0 | HIGH | 12.0 | REPLENISH_IMMEDIATELY |
| 1 | Wireless Earbuds | 63 | 5 | 100 | 15.75 | 78.75 | -15.75 | CRITICAL | 4.0 | REPLENISH_IMMEDIATELY |
| 2 | USB-C Cable | 80 | 6 | 150 | 20.0 | 120.0 | -40.0 | CRITICAL | 4.0 | REPLENISH_IMMEDIATELY |
| 3 | Laptop Stand | 29 | 21 | 50 | 7.25 | 152.25 | -123.25 | CRITICAL | 4.0 | REPLENISH_IMMEDIATELY |

*7 rows*

## 8.5 Explanation

1. **`daily_sales`:** restrict to the last 30 days and compute each product’s average units per sale row. Because there is **one row per product per day**, that average equals average daily sales. (If a product could have several rows a day, you would have to sum by day first: see “Go deeper”.)
2. **`sales_velocity`:** join products, velocity and suppliers. Lead-time consumption is `velocity * lead_time_days`; projected stock at receipt is current stock minus that consumption; days of supply is `stock / velocity`, with `NULLIF` guarding against a zero velocity.
3. **Risk bucket:** a `CASE` ladder. CRITICAL when current stock is at most 1.5 times the lead-time consumption, HIGH up to 2 times, MEDIUM when stock is under a week’s sales, otherwise LOW.
4. **Action:** CRITICAL and HIGH are replenished immediately, MEDIUM within seven days, the rest monitored.

> **WARN: The sort order is wrong** `ORDER BY stockout_risk DESC` sorts the **words** alphabetically, in reverse: `MEDIUM`, `LOW`, `HIGH`, `CRITICAL`. Look at the output: the most urgent products appear **last** and the safest near the top. A purchase-order list must sort by a numeric severity rank, not by the label text. The fix is in “Go deeper”.

## 8.6 So what? The business insight

Three SKUs need purchase orders today: **Wireless Earbuds**, **USB-C Cable** and **Laptop Stand** each hold about **four days of supply** while their lead times run 5, 6 and 21 days, so the projected stock at receipt is negative for all three. **Laptop Stand** is the worst (a 21-day lead time and about 123 units short). **Power Bank** is HIGH risk and **Selfie Stick** is MEDIUM. **Phone Case** and **Screen Protector** are safe to monitor.

## 8.7 Interview lens: on this exact case

> **INTERVIEW: Laptop Stand has a 21-day lead time and is over 120 units short. Do you expedite freight or accept the stockout?** Cost-of-stockout versus cost-of-expedite reasoning: estimate lost margin per stockout day against air-freight premiums, and name the cheaper pain.

> **INTERVIEW: Velocity here rests on four days of sales history. What breaks the week a sale event starts?** Window critique: short windows overreact to spikes and miss seasonality. Blend recent velocity with event uplifts or longer baselines.

> **INTERVIEW: Projected stock goes negative. Is a negative number meaningful or a modelling smell?** Negatives correctly signal “already late”, but the real question is days of supply. Floor projections at zero for procurement and act on the days figure.

> **INTERVIEW: The reorder quantities sit next to the projected shortfalls. Do the POs actually cover the gap?** Check the fix, not just the flag: compare the reorder quantity with lead-time consumption plus a buffer. A REPLENISH flag with an undersized PO just schedules the next stockout.

> **INTERVIEW: Screen Protector holds over 130 days of supply with a 500-unit reorder incoming. Is there an overstock problem hiding behind the stockout story?** Both tails matter: cash locked in 200 units of a slow mover plus 500 more inbound is working-capital waste. Trim its PO while expediting the critical three.

> **INTERVIEW: All sales history spans four days, yet lead times run 3 to 21 days. The forecast window is shorter than the commitment window. How fragile is that?** Velocity from four days extrapolated over 21-day lead times amplifies noise. Ask for longer history or safety-stock multipliers before betting POs on it.

## 8.8 Go deeper

### Sort by severity, floor the projection, and check the PO

Rank the risk labels numerically, floor the projected stock at zero, and compare each reorder quantity with what is actually needed: the lead-time consumption plus a 7-day safety buffer, minus the stock on hand.

```sql
WITH v AS (
  SELECT p.product_name, p.current_stock, s.lead_time_days, s.reorder_quantity,
         AVG(d.units) AS velocity
  FROM products p
  JOIN suppliers s ON s.product_id = p.product_id
  LEFT JOIN (SELECT product_id, sale_date, SUM(units_sold) AS units
             FROM sales
             WHERE sale_date >= DATE('2024-03-10', '-30 days')
             GROUP BY product_id, sale_date) d ON d.product_id = p.product_id
  GROUP BY p.product_id, p.product_name, p.current_stock, s.lead_time_days, s.reorder_quantity
),
r AS (
  SELECT *,
         velocity * lead_time_days AS lead_consumption,
         CASE WHEN current_stock <= velocity * lead_time_days * 1.5 THEN 1
              WHEN current_stock <= velocity * lead_time_days * 2   THEN 2
              WHEN current_stock <= velocity * 7                    THEN 3
              ELSE 4 END AS risk_rank
  FROM v
)
SELECT product_name,
       CASE risk_rank WHEN 1 THEN 'CRITICAL' WHEN 2 THEN 'HIGH' WHEN 3 THEN 'MEDIUM' ELSE 'LOW' END AS risk,
       MAX(ROUND(current_stock - lead_consumption, 0), 0)                  AS projected_stock_floored,
       ROUND(current_stock / velocity, 1)                                  AS days_of_supply,
       CAST(ROUND(lead_consumption + 7 * velocity - current_stock) AS INTEGER) AS units_needed,
       reorder_quantity,
       CASE WHEN lead_consumption + 7 * velocity - current_stock > reorder_quantity THEN 'PO too small'
            WHEN lead_consumption + 7 * velocity - current_stock < 0 AND reorder_quantity > 0 THEN 'overstock risk'
            ELSE 'PO ok' END AS po_check
FROM r
ORDER BY risk_rank, days_of_supply;
```

| product_name | risk | projected_stock_floored | days_of_supply | units_needed | reorder_quantity | po_check |
|---|---|---|---|---|---|---|
| Wireless Earbuds | CRITICAL | 0 | 4.0 | 126 | 100 | PO too small |
| USB-C Cable | CRITICAL | 0 | 4.0 | 180 | 150 | PO too small |
| Laptop Stand | CRITICAL | 0 | 4.0 | 174 | 50 | PO too small |
| Power Bank | HIGH | 50.0 | 12.0 | 20 | 150 | PO ok |
| Selfie Stick | MEDIUM | 35.0 | 6.5 | 35 | 80 | PO ok |
| Phone Case | LOW | 256.0 | 28.3 | -172 | 200 | overstock risk |
| Screen Protector | LOW | 193.0 | 133.3 | -182 | 500 | overstock risk |

*7 rows*

Now the list reads in the right order, and the three CRITICAL items are all flagged **PO too small** (the Laptop Stand PO covers only a fraction of the gap). The two slow movers show an **overstock risk**: the 500-unit Screen Protector order is far beyond what the shelf needs.

### A product with no history is not “LOW”

New products have no sales, so velocity is NULL and every comparison in the `CASE` is unknown, which falls to `ELSE 'LOW'`, even when the shelf is **empty**:

```sql
INSERT INTO products VALUES (8, 'Smart Plug', 0, 'Delhi');
INSERT INTO suppliers VALUES (8, 10, 100);
SELECT p.product_name, p.current_stock, ds.avg_daily_sales,
       CASE WHEN p.current_stock <= (ds.avg_daily_sales * s.lead_time_days * 1.5) THEN 'CRITICAL'
            WHEN p.current_stock <= (ds.avg_daily_sales * 7) THEN 'MEDIUM'
            ELSE 'LOW' END AS naive_risk,
       CASE WHEN p.current_stock = 0 THEN 'OUT OF STOCK'
            WHEN ds.avg_daily_sales IS NULL THEN 'NO HISTORY'
            ELSE 'has velocity' END AS honest_status
FROM products p
JOIN suppliers s ON s.product_id = p.product_id
LEFT JOIN (SELECT product_id, AVG(units_sold) AS avg_daily_sales FROM sales
           WHERE sale_date >= DATE('2024-03-10', '-30 days') GROUP BY product_id) ds ON ds.product_id = p.product_id
WHERE p.product_id = 8;
```

| product_name | current_stock | avg_daily_sales | naive_risk | honest_status |
|---|---|---|---|---|
| Smart Plug | 0 | NULL | LOW | OUT OF STOCK |

*1 row*

An empty shelf labelled LOW with the action MONITOR is exactly the failure the whole system exists to prevent. Test `current_stock = 0` and `velocity IS NULL` **before** the thresholds.

### Stress-test the velocity: what if a sale event doubles demand?

With only four days of history, ask how quickly each product runs out if demand rises to 1.5, 2 and 3 times normal:

```sql
WITH v AS (
  SELECT p.product_name, p.current_stock, AVG(s.units_sold) AS velocity
  FROM products p JOIN sales s ON s.product_id = p.product_id
  WHERE s.sale_date >= DATE('2024-03-10', '-30 days')
  GROUP BY p.product_id, p.product_name, p.current_stock
)
SELECT product_name, current_stock,
       ROUND(current_stock / velocity, 1)        AS days_normal,
       ROUND(current_stock / (velocity * 1.5), 1) AS days_at_1_5x,
       ROUND(current_stock / (velocity * 2), 1)   AS days_at_2x,
       ROUND(current_stock / (velocity * 3), 1)   AS days_at_3x
FROM v
ORDER BY days_normal;
```

| product_name | current_stock | days_normal | days_at_1_5x | days_at_2x | days_at_3x |
|---|---|---|---|---|---|
| Wireless Earbuds | 63 | 4.0 | 2.7 | 2.0 | 1.3 |
| USB-C Cable | 80 | 4.0 | 2.7 | 2.0 | 1.3 |
| Laptop Stand | 29 | 4.0 | 2.7 | 2.0 | 1.3 |
| Selfie Stick | 65 | 6.5 | 4.3 | 3.3 | 2.2 |
| Power Bank | 120 | 12.0 | 8.0 | 6.0 | 4.0 |
| Phone Case | 340 | 28.3 | 18.9 | 14.2 | 9.4 |
| Screen Protector | 200 | 133.3 | 88.9 | 66.7 | 44.4 |

*7 rows*

Compare each product’s runway with its lead time. The Selfie Stick (3-day lead time) is fine at normal demand but runs out inside its lead time at three times normal demand: the MEDIUM item is the one a sale event turns critical.

## 8.9 Practice

1. Which products will have **negative projected stock** when their restock arrives?
2. What is the **total reorder quantity** compared with the total lead-time consumption of the CRITICAL products?
3. List products with **more than 60 days** of supply.

### Answer key

```sql
SELECT p.product_name,
       ROUND(p.current_stock - AVG(s.units_sold) * su.lead_time_days, 1) AS projected_stock
FROM products p
JOIN suppliers su ON su.product_id = p.product_id
JOIN sales s ON s.product_id = p.product_id AND s.sale_date >= DATE('2024-03-10', '-30 days')
GROUP BY p.product_id, p.product_name, p.current_stock, su.lead_time_days
HAVING p.current_stock - AVG(s.units_sold) * su.lead_time_days < 0
ORDER BY projected_stock;
```

| product_name | projected_stock |
|---|---|
| Laptop Stand | -123.3 |
| USB-C Cable | -40.0 |
| Wireless Earbuds | -15.8 |

*3 rows*

```sql
WITH v AS (
  SELECT p.product_id, p.current_stock, su.lead_time_days, su.reorder_quantity, AVG(s.units_sold) AS velocity
  FROM products p
  JOIN suppliers su ON su.product_id = p.product_id
  JOIN sales s ON s.product_id = p.product_id AND s.sale_date >= DATE('2024-03-10', '-30 days')
  GROUP BY p.product_id, p.current_stock, su.lead_time_days, su.reorder_quantity
)
SELECT SUM(reorder_quantity) AS reorder_units,
       ROUND(SUM(velocity * lead_time_days), 0) AS lead_time_consumption
FROM v
WHERE current_stock <= velocity * lead_time_days * 1.5;
```

| reorder_units | lead_time_consumption |
|---|---|
| 300 | 351.0 |

*1 row*

```sql
SELECT p.product_name, ROUND(p.current_stock / AVG(s.units_sold), 0) AS days_of_supply
FROM products p
JOIN sales s ON s.product_id = p.product_id AND s.sale_date >= DATE('2024-03-10', '-30 days')
GROUP BY p.product_id, p.product_name, p.current_stock
HAVING p.current_stock / AVG(s.units_sold) > 60;
```

| product_name | days_of_supply |
|---|---|
| Screen Protector | 133.0 |

*1 row*

> **TIP: Exercise 2** For the CRITICAL products the planned reorders total 300 units against roughly 350 units that will sell during the lead times alone, before any safety stock. The POs are too small even before you count the stock already on the shelf.

## 8.10 Recap

- Velocity times lead time is what will sell while you wait; compare it with current stock.
- **Sort labels by a numeric rank**, never alphabetically: `DESC` on `'CRITICAL'` puts it last.
- Test **empty stock and missing history** before the thresholds, or a `NULL` falls through to LOW.
- Check the PO quantity against the gap, not just the flag; watch overstock as well as stockouts.
- Four days of history cannot support a 21-day commitment: stress-test the velocity.


---

# Case Study 9: Fraud Detection with Velocity Rules

meta: Advanced | 40 min | Group E: Risk, finance and people | Company context: Razorpay risk team

## 9.1 Business problem

Razorpay’s risk team needs an automated first line of defence against **card-testing bursts and runaway spend**: too many small rapid-fire transactions (a fraudster probing a stolen card) or an abnormal hourly total should freeze the card *before* the money moves, not after the chargeback.

The screen works on **velocity**: for every transaction, count peer transactions by the same user in the trailing **10 minutes** and sum amounts over the trailing **60 minutes**, then flag **HIGH_FREQUENCY** (5 or more in 10 minutes) or **HIGH_VOLUME** (over Rs.5 lakh in an hour) as **FLAGGED**, with an **UNUSUAL_AMOUNT** indicator (over 2.5 times the global average) recorded for context. The output is the review queue.

Then comes the uncomfortable part: on this dataset the screen fires on **nothing**. A clean sheet can mean a clean book or blind rules, and the data suggests the latter: the busiest burst peaks at 3 transactions in 10 minutes against a rule of 5. Say it plainly, propose a tighter threshold, and note the dead logic (the amount indicator can never trigger a flag as written).

> **NOTE: Grain** One output row per flagged transaction (and, in the intermediate step, one row per transaction).

## 9.2 Dataset and schema

```sql
CREATE TABLE transactions (
  transaction_id        INTEGER PRIMARY KEY,
  user_id               INTEGER,
  card_id               INTEGER,
  amount                DECIMAL(10,2),
  transaction_timestamp DATETIME,
  merchant_category     TEXT
);
INSERT INTO transactions (user_id, card_id, amount, transaction_timestamp, merchant_category) VALUES
 (101, 5001, 2100, '2024-03-15 14:00:00', 'Retail'),  (101, 5001, 1800, '2024-03-15 14:03:00', 'Grocery'),
 (101, 5001, 2500, '2024-03-15 14:07:00', 'Fuel'),    (101, 5001, 2000, '2024-03-15 14:10:00', 'Online'),
 (101, 5001, 2300, '2024-03-15 14:14:00', 'Retail'),  (101, 5001, 2600, '2024-03-15 14:18:00', 'Online'),
 (102, 5002, 3200, '2024-03-15 09:30:00', 'Grocery'), (102, 5002, 1500, '2024-03-15 15:45:00', 'Fuel'),
 (103, 5003, 4500, '2024-03-15 09:00:00', 'Retail'),  (103, 5003, 4800, '2024-03-15 10:00:00', 'Retail'),
 (103, 5003, 4900, '2024-03-15 10:30:00', 'Online'),  (103, 5003, 4800, '2024-03-15 11:00:00', 'Online'),
 (104, 5004, 1200, '2024-03-15 11:30:00', 'Grocery'), (104, 5004, 48000, '2024-03-15 16:00:00', 'Electronics'),
 (105, 5005, 2000, '2024-03-15 20:00:00', 'Cafe'),    (105, 5005, 2100, '2024-03-15 20:03:00', 'Cafe');
```

*OK* (16 rows affected)

## 9.3 Explore before you aggregate

Before writing rules, look at the data the rules will run over:

```sql
SELECT user_id,
       COUNT(*)                          AS txns,
       COUNT(DISTINCT card_id)           AS cards,
       COUNT(DISTINCT merchant_category) AS categories,
       SUM(amount)                       AS total_spent,
       MAX(amount)                       AS biggest,
       MIN(transaction_timestamp)        AS first_txn,
       MAX(transaction_timestamp)        AS last_txn
FROM transactions
GROUP BY user_id
ORDER BY user_id;
```

| user_id | txns | cards | categories | total_spent | biggest | first_txn | last_txn |
|---|---|---|---|---|---|---|---|
| 101 | 6 | 1 | 4 | 13300 | 2600 | 2024-03-15 14:00:00 | 2024-03-15 14:18:00 |
| 102 | 2 | 1 | 2 | 4700 | 3200 | 2024-03-15 09:30:00 | 2024-03-15 15:45:00 |
| 103 | 4 | 1 | 2 | 19000 | 4900 | 2024-03-15 09:00:00 | 2024-03-15 11:00:00 |
| 104 | 2 | 1 | 2 | 49200 | 48000 | 2024-03-15 11:30:00 | 2024-03-15 16:00:00 |
| 105 | 2 | 1 | 1 | 4100 | 2100 | 2024-03-15 20:00:00 | 2024-03-15 20:03:00 |

*5 rows*

Sixteen transactions from five users, each user holding exactly one card. User 101 stands out immediately: six transactions in 18 minutes across four categories. User 104 has one large Rs.48,000 purchase.

## 9.4 Solution

```sql
WITH transaction_windows AS (
  SELECT t1.user_id, t1.card_id, t1.transaction_timestamp, t1.amount,
         (SELECT COUNT(*) FROM transactions t2
           WHERE t2.user_id = t1.user_id
             AND t2.transaction_timestamp <= t1.transaction_timestamp
             AND t2.transaction_timestamp >  datetime(t1.transaction_timestamp, '-10 minutes')) AS txn_count_10min,
         (SELECT SUM(t2.amount) FROM transactions t2
           WHERE t2.user_id = t1.user_id
             AND t2.transaction_timestamp <= t1.transaction_timestamp
             AND t2.transaction_timestamp >  datetime(t1.transaction_timestamp, '-60 minutes')) AS amount_sum_60min,
         ROW_NUMBER() OVER (PARTITION BY t1.user_id ORDER BY t1.transaction_timestamp) AS txn_sequence
  FROM transactions t1
),
velocity_flags AS (
  SELECT user_id, card_id, transaction_timestamp, amount, txn_count_10min, amount_sum_60min,
         CASE WHEN txn_count_10min >= 5 THEN 'HIGH_FREQUENCY'
              WHEN amount_sum_60min > 500000 THEN 'HIGH_VOLUME'
              WHEN amount > (SELECT AVG(amount) * 2.5 FROM transactions) THEN 'UNUSUAL_AMOUNT'
              ELSE 'NORMAL' END AS risk_indicator,
         CASE WHEN txn_count_10min >= 5 OR amount_sum_60min > 500000 THEN 'FLAGGED' ELSE 'CLEAN' END AS fraud_flag
  FROM transaction_windows
)
SELECT user_id, card_id, transaction_timestamp, amount, txn_count_10min, amount_sum_60min, risk_indicator, fraud_flag
FROM velocity_flags
WHERE fraud_flag = 'FLAGGED'
ORDER BY user_id, transaction_timestamp;
```

| user_id | card_id | transaction_timestamp | amount | txn_count_10min | amount_sum_60min | risk_indicator | fraud_flag |
|---|---|---|---|---|---|---|---|

*0 rows*

Nothing comes back. Before blaming the data, look at the **unfiltered** velocity figures, which are what the rules see:

```sql
WITH w AS (
  SELECT t1.user_id, t1.transaction_timestamp AS ts, t1.amount,
         (SELECT COUNT(*) FROM transactions t2
           WHERE t2.user_id = t1.user_id AND t2.transaction_timestamp <= t1.transaction_timestamp
             AND t2.transaction_timestamp > datetime(t1.transaction_timestamp, '-10 minutes')) AS txn_count_10min,
         (SELECT SUM(t2.amount) FROM transactions t2
           WHERE t2.user_id = t1.user_id AND t2.transaction_timestamp <= t1.transaction_timestamp
             AND t2.transaction_timestamp > datetime(t1.transaction_timestamp, '-60 minutes')) AS amount_sum_60min
  FROM transactions t1
)
SELECT user_id, MAX(txn_count_10min) AS peak_count_10min, MAX(amount_sum_60min) AS peak_amount_60min
FROM w
GROUP BY user_id
ORDER BY peak_count_10min DESC, user_id;
```

| user_id | peak_count_10min | peak_amount_60min |
|---|---|---|
| 101 | 3 | 13300 |
| 105 | 2 | 4100 |
| 102 | 1 | 3200 |
| 103 | 1 | 9700 |
| 104 | 1 | 48000 |

*5 rows*

User 101 peaks at **3 transactions in 10 minutes** against a threshold of 5, and the highest hourly spend (also user 101) is Rs.13,300 against a Rs.5,00,000 bar.

## 9.5 Explanation

1. **Correlated subqueries as a rolling window:** for each transaction `t1`, the first subquery counts the same user’s transactions in the trailing ten minutes (at or before `t1`, and strictly after ten minutes earlier). The second sums amounts over the trailing sixty minutes. The transaction counts itself, so a lone transaction has a count of 1.
2. **`velocity_flags`:** a `CASE` assigns the **risk indicator** in priority order (frequency, volume, then unusual amount), while a separate `CASE` sets `fraud_flag` to FLAGGED only when the frequency or volume rule fires.
3. **Final filter:** keep the FLAGGED rows only, the review queue.
4. **A note on the `ROW_NUMBER` column:** `txn_sequence` is computed but never used. Dead columns, like dead rules, are a code smell worth deleting or explaining.

> **WARN: The amount indicator is decorative** Look at the `fraud_flag` expression: it checks only frequency and volume. `UNUSUAL_AMOUNT` can appear in `risk_indicator`, but it can never make a transaction FLAGGED. User 104’s Rs.48,000 purchase, 8 times the typical ticket, is therefore reported as clean. Either wire the amount rule into the flag, or delete it and say why.

## 9.6 So what? The business insight

**A clean sheet is not a clean bill of health.** No transaction breaches the velocity rules, but the busiest burst (**user 101: 6 transactions in 18 minutes**) peaks at 3 in 10 minutes against a rule of 5, and the peak hourly spend (Rs.13,300) sits far below the Rs.5 lakh bar. Tighten the frequency rule toward **3 in 10 minutes** (and decide what to do with large single amounts), or this screen will keep catching nothing.

## 9.7 Interview lens: on this exact case

> **INTERVIEW: Your screen flags zero transactions. Clean book, or blind rules? How do you tell the difference?** Backtesting discipline: replay the rules against historical confirmed fraud. A screen that has never fired has unknown recall, and unknown recall is not safety.

> **INTERVIEW: UNUSUAL_AMOUNT is computed but can never trigger a flag: dead logic sitting in production. What now?** A code reader’s eye: the flag condition only checks frequency and volume, so the amount signal is decorative. Either wire it into the flag or delete it, and say which.

> **INTERVIEW: User 101 fires 6 transactions in 18 minutes. Block the card, step up authentication, or watch?** Action design under uncertainty: weigh the false-positive cost (an angry good customer) against fraud loss. Step-up authentication on burst patterns is the calibrated middle most risk teams pick.

> **INTERVIEW: User 103 transacts at 09:00, 10:00, 10:30 and 11:00, a steady cadence totalling Rs.19,000. Human shopping or a bot script? Your velocity rules say clean.** Cadence as a signal: regularly spaced transactions evade count-and-sum rules entirely. Regularity detection (variance of inter-transaction gaps) catches what velocity misses.

> **INTERVIEW: User 101 hits Retail, Grocery, Fuel and Online within 18 minutes. Does cross-merchant spread strengthen or weaken the fraud hypothesis?** Behavioural reading: legitimate errands cluster by category and geography, while a card-testing script sprays categories to find what authorises. Merchant diversity deserves its own feature.

> **INTERVIEW: Each user here owns exactly one card. What breaks in your flags the day cards are shared (family plans, corporate cards)?** Entity-resolution fragility: velocity keyed on `user_id` misattributes shared-card bursts. Design the flag on `card_id` with user-level rollups, and state the false-positive cost of getting it wrong.

## 9.8 Go deeper

### Backtest the thresholds against labelled fraud

Suppose the fraud analysts have confirmed that user 101’s last three transactions (14:10, 14:14 and 14:18) were fraudulent. With labels you can measure each threshold’s **recall** (how much fraud it catches) and **precision** (how many flags are real):

```sql
CREATE TABLE confirmed_fraud AS
SELECT transaction_id FROM transactions
WHERE user_id = 101 AND transaction_timestamp >= '2024-03-15 14:10:00';
```

*OK*

```sql
WITH w AS (
  SELECT t1.transaction_id,
         (SELECT COUNT(*) FROM transactions t2
           WHERE t2.user_id = t1.user_id AND t2.transaction_timestamp <= t1.transaction_timestamp
             AND t2.transaction_timestamp > datetime(t1.transaction_timestamp, '-10 minutes')) AS c10
  FROM transactions t1
),
thresholds(n) AS (VALUES (2), (3), (4), (5))
SELECT t.n AS min_txns_in_10_min,
       SUM(w.c10 >= t.n)                                                  AS flagged,
       SUM(w.c10 >= t.n AND w.transaction_id IN (SELECT transaction_id FROM confirmed_fraud)) AS true_positives,
       SUM(w.c10 >= t.n AND w.transaction_id NOT IN (SELECT transaction_id FROM confirmed_fraud)) AS false_positives,
       ROUND(100.0 * SUM(w.c10 >= t.n AND w.transaction_id IN (SELECT transaction_id FROM confirmed_fraud))
             / (SELECT COUNT(*) FROM confirmed_fraud), 0) AS recall_pct
FROM w CROSS JOIN thresholds t
GROUP BY t.n
ORDER BY t.n DESC;
```

| min_txns_in_10_min | flagged | true_positives | false_positives | recall_pct |
|---|---|---|---|---|
| 5 | 0 | 0 | 0 | 0.0 |
| 4 | 0 | 0 | 0 | 0.0 |
| 3 | 4 | 3 | 1 | 100.0 |
| 2 | 6 | 3 | 3 | 100.0 |

*4 rows*

At 5 or 4 the screen catches nothing (0% recall). At **3** it catches all three confirmed transactions (100% recall), and it flags one more: the 14:07 purchase, which the analysts did not label. That is probably a labelling gap (the burst had already started), but on the data as labelled it counts as a false positive. At **2** the screen flags six transactions: the same three, plus user 101’s earlier purchases at 14:03 and 14:07 and user 105’s second coffee three minutes after the first, which is an honest customer. A threshold trades one kind of error for the other, and a backtest is how you choose it. (Three labelled transactions is a toy; the method is what matters.)

### Replace the correlated subqueries with a window function

The reference query rescans the table for every transaction. A **range window** over the timestamp does the same job in one pass. SQLite supports numeric `RANGE` offsets, so we order by `julianday()` and express ten minutes as a fraction of a day:

```sql
WITH w AS (
  SELECT user_id, transaction_id, transaction_timestamp,
         COUNT(*) OVER (PARTITION BY user_id ORDER BY julianday(transaction_timestamp)
                        RANGE BETWEEN (9.999 / 1440.0) PRECEDING AND CURRENT ROW) AS c10_window
  FROM transactions
),
s AS (
  SELECT t1.transaction_id,
         (SELECT COUNT(*) FROM transactions t2
           WHERE t2.user_id = t1.user_id AND t2.transaction_timestamp <= t1.transaction_timestamp
             AND t2.transaction_timestamp > datetime(t1.transaction_timestamp, '-10 minutes')) AS c10_subquery
  FROM transactions t1
)
SELECT COUNT(*) AS transactions,
       SUM(w.c10_window <> s.c10_subquery) AS disagreements
FROM w JOIN s ON s.transaction_id = w.transaction_id;
```

| transactions | disagreements |
|---|---|
| 16 | 0 |

*1 row*

Zero disagreements: the two methods agree. The window version scales far better on large tables. We used 9.999 minutes rather than 10 so a transaction exactly ten minutes earlier stays **outside** the window, matching the strict `>` in the original.

> **DIALECT: Interval windows** PostgreSQL writes this as `RANGE BETWEEN INTERVAL '10 minutes' PRECEDING AND CURRENT ROW`, and MySQL 8.0+ accepts the same idea with the unit unquoted (`INTERVAL 10 MINUTE PRECEDING`). SQL Server does not support interval-based range frames; use a self join or a correlated subquery there.

### Regularity and merchant spread as extra signals

Count-and-sum rules ignore **how** transactions are spaced and **where**. Two extra features per user: the spread of gaps between transactions, and the number of distinct categories within an hour:

```sql
WITH g AS (
  SELECT user_id,
         (julianday(transaction_timestamp)
            - julianday(LAG(transaction_timestamp) OVER (PARTITION BY user_id ORDER BY transaction_timestamp))) * 1440 AS gap_min
  FROM transactions
)
SELECT user_id,
       COUNT(gap_min)                               AS gaps,
       ROUND(AVG(gap_min), 1)                       AS avg_gap_min,
       ROUND(SQRT(AVG(gap_min * gap_min) - AVG(gap_min) * AVG(gap_min)), 1) AS gap_std_min
FROM g
WHERE gap_min IS NOT NULL
GROUP BY user_id
HAVING COUNT(gap_min) >= 3
ORDER BY gap_std_min;
```

| user_id | gaps | avg_gap_min | gap_std_min |
|---|---|---|---|
| 101 | 5 | 3.6 | 0.5 |
| 103 | 3 | 40.0 | 14.1 |

*2 rows*

User 101’s gaps are very regular (3 to 4 minutes, a standard deviation under a minute) while spanning four categories, which is a classic scripted-probe shape. A metronomic cadence with low variance is a bot-like signal that velocity counts alone cannot see. These features feed a scoring model; they are not rules by themselves.

## 9.9 Practice

1. What is the **maximum number of transactions in any 10-minute window** for each user?
2. Which transactions are larger than **2.5 times the average of that user’s other transactions** (a per-user baseline)?
3. How many **distinct merchant categories** did each user hit in their busiest hour? (Show users with three or more categories in one hour.)

### Answer key

```sql
WITH w AS (
  SELECT t1.user_id,
         (SELECT COUNT(*) FROM transactions t2
           WHERE t2.user_id = t1.user_id AND t2.transaction_timestamp <= t1.transaction_timestamp
             AND t2.transaction_timestamp > datetime(t1.transaction_timestamp, '-10 minutes')) AS c10
  FROM transactions t1
)
SELECT user_id, MAX(c10) AS max_in_10_min FROM w GROUP BY user_id ORDER BY max_in_10_min DESC, user_id;
```

| user_id | max_in_10_min |
|---|---|
| 101 | 3 |
| 105 | 2 |
| 102 | 1 |
| 103 | 1 |
| 104 | 1 |

*5 rows*

```sql
SELECT t.user_id, t.transaction_timestamp, t.amount,
       ROUND((SELECT AVG(o.amount) FROM transactions o
              WHERE o.user_id = t.user_id AND o.transaction_id <> t.transaction_id), 0) AS average_of_their_other_transactions
FROM transactions t
WHERE t.amount > 2.5 * (SELECT AVG(o.amount) FROM transactions o
                        WHERE o.user_id = t.user_id AND o.transaction_id <> t.transaction_id)
ORDER BY t.user_id;
```

| user_id | transaction_timestamp | amount | average_of_their_other_transactions |
|---|---|---|---|
| 104 | 2024-03-15 16:00:00 | 48000 | 1200.0 |

*1 row*

```sql
WITH w AS (
  SELECT t1.user_id,
         (SELECT COUNT(DISTINCT t2.merchant_category) FROM transactions t2
           WHERE t2.user_id = t1.user_id AND t2.transaction_timestamp <= t1.transaction_timestamp
             AND t2.transaction_timestamp > datetime(t1.transaction_timestamp, '-60 minutes')) AS categories_in_hour
  FROM transactions t1
)
SELECT user_id, MAX(categories_in_hour) AS max_categories_in_an_hour
FROM w
GROUP BY user_id
HAVING MAX(categories_in_hour) >= 3
ORDER BY user_id;
```

| user_id | max_categories_in_an_hour |
|---|---|
| 101 | 4 |

*1 row*

> **TIP: Exercise 2** User 104’s Rs.48,000 purchase stands out against that user’s **other** transactions (about Rs.1,200). Comparing it with the user’s plain average would hide it, because the large purchase inflates its own baseline: that is why the baseline excludes the transaction being tested.

## 9.10 Recap

- Velocity features: a **trailing count** (10 minutes) and a **trailing sum** (60 minutes) per user, computed with correlated subqueries or a range window.
- A rule that never fires has **unknown recall**: backtest against labelled fraud and pick the threshold from precision and recall.
- Check for **dead logic**: an indicator that cannot influence the flag is decoration.
- Count-and-sum rules miss regular cadence and category spraying: add gap variance and merchant diversity as features.
- Key the screen on the right entity (card versus user) and state the false-positive cost.


---

# Case Study 10: Org Chart Rollups with Recursive Queries

meta: Expert | 45 min | Group E: Risk, finance and people | Company context: Meta people analytics

## 10.1 Business problem

People analytics needs the full picture of a 20-person organisation stored as a **self-referencing table**: each employee points at their manager, and the CEO points at NULL. For **every manager** they want **direct reports**, **total downstream headcount**, **org depth below them** and the **salary cost** of everyone beneath them.

The engine is a **recursive CTE**: a query that repeatedly joins employees to its own output, walking one level deeper per iteration, producing every (manager, report, depth) triple, which is then aggregated per manager. Each leader also gets a **span-of-control profile**: *Individual Contributor* (no reports), **Wide & Flat** (many directs, shallow), **Narrow & Deep** (few directs, deep chains) or **Balanced**.

The verdict follows from the shape. A four-level chain hanging off spans of one to two directs concentrates 19 heads and Rs.32.47 lakh of monthly salary under one executive, and decision latency compounds down long chains. Recommend widening the Director layer or flattening a level, and note the skew (most people are individual contributors) before proposing any ratio-based cut.

> **NOTE: Grain** One output row per employee (manager or not).

## 10.2 Dataset and schema

A single self-referencing table. (The rows are rebuilt to reproduce the published headcounts and costs: 19 heads and Rs.32.47 lakh under the CEO, 13 heads and Rs.20.74 lakh under Priya, 4 heads and Rs.5.53 lakh under Marcus. Salaries are monthly, in rupees.)

```sql
CREATE TABLE employees (
  employee_id   INTEGER PRIMARY KEY,
  employee_name TEXT,
  manager_id    INTEGER,
  department    TEXT,
  title         TEXT,
  salary        NUMERIC(12,2)
);
INSERT INTO employees VALUES
 (1,  'Reid Chen',    NULL, 'Executive',   'CEO',                700000),
 (2,  'Priya Nair',   1,    'Engineering', 'VP Engineering',     360000),
 (3,  'Marcus Lee',   1,    'Sales',       'VP Sales',           260000),
 (4,  'Dev Anand',    2,    'Engineering', 'Director',           300000),
 (5,  'Lena Ford',    2,    'Engineering', 'Director Platform',  190000),
 (6,  'Tom Walker',   4,    'Engineering', 'Engineering Manager',210000),
 (7,  'Raj Patel',    4,    'Engineering', 'Engineering Manager',205000),
 (8,  'Zoe Mathew',   4,    'Engineering', 'Staff Engineer',      95000),
 (9,  'Aman Verma',   6,    'Engineering', 'Engineer',           150000),
 (10, 'Bina Shah',    6,    'Engineering', 'Engineer',           140000),
 (11, 'Chirag Jain',  6,    'Engineering', 'Engineer',           135000),
 (12, 'Divya Rao',    7,    'Engineering', 'Engineer',           130000),
 (13, 'Esha Nair',    7,    'Engineering', 'Engineer',           125000),
 (14, 'Farhan Khan',  7,    'Engineering', 'Engineer',           127000),
 (15, 'Gita Menon',   5,    'Engineering', 'Engineer',           140000),
 (16, 'Hari Om',      5,    'Engineering', 'Engineer',           127000),
 (17, 'Anita Rao',    3,    'Sales',       'Sales Manager',      160000),
 (18, 'Imran Ali',    17,   'Sales',       'Account Executive',  100000),
 (19, 'Jaya Pillai',  17,   'Sales',       'Account Executive',   98000),
 (20, 'Dan Fernandes',3,    'Sales',       'Senior AE',          195000);
```

*OK* (20 rows affected)

## 10.3 Explore before you aggregate

Check the structure the recursion depends on: exactly one root, and every manager ID must exist:

```sql
SELECT COUNT(*)                                          AS employees,
       SUM(manager_id IS NULL)                           AS roots,
       SUM(manager_id IS NOT NULL
           AND manager_id NOT IN (SELECT employee_id FROM employees)) AS orphans,
       COUNT(DISTINCT manager_id)                        AS distinct_managers
FROM employees;
```

| employees | roots | orphans | distinct_managers |
|---|---|---|---|
| 20 | 1 | 0 | 8 |

*1 row*

Twenty employees, one root (the CEO), no orphans, and eight people who manage at least one other person. That means twelve individual contributors, and an average span of control of 19 reports over 8 managers, about 2.4.

## 10.4 Solution

```sql
WITH RECURSIVE org_chain AS (
  SELECT employee_id AS manager_id, employee_id AS report_id, 0 AS depth
  FROM employees
  UNION ALL
  SELECT oc.manager_id, e.employee_id AS report_id, oc.depth + 1
  FROM org_chain oc
  JOIN employees e ON e.manager_id = oc.report_id
),
rollup AS (
  SELECT oc.manager_id,
         COUNT(*) FILTER (WHERE depth = 1)  AS direct_reports,
         COUNT(*) FILTER (WHERE depth >= 1) AS total_reports,
         MAX(depth)                         AS max_depth_below,
         SUM(e.salary) FILTER (WHERE depth >= 1) AS total_reports_salary_cost
  FROM org_chain oc
  JOIN employees e ON e.employee_id = oc.report_id
  GROUP BY oc.manager_id
)
SELECT m.employee_id, m.employee_name, m.title,
       COALESCE(r.direct_reports, 0)            AS direct_reports,
       COALESCE(r.total_reports, 0)             AS total_org_size,
       COALESCE(r.max_depth_below, 0)           AS org_depth_below,
       COALESCE(r.total_reports_salary_cost, 0) AS total_reports_salary_cost,
       CASE WHEN COALESCE(r.total_reports, 0) = 0 THEN 'Individual Contributor'
            WHEN r.direct_reports >= 4 AND r.max_depth_below <= 1 THEN 'Wide & Flat'
            WHEN r.direct_reports <= 2 AND r.max_depth_below >= 2 THEN 'Narrow & Deep'
            ELSE 'Balanced' END AS span_of_control_profile
FROM employees m
LEFT JOIN rollup r ON r.manager_id = m.employee_id
ORDER BY total_org_size DESC, m.employee_id
LIMIT 9;
```

| employee_id | employee_name | title | direct_reports | total_org_size | org_depth_below | total_reports_salary_cost | span_of_control_profile |
|---|---|---|---|---|---|---|---|
| 1 | Reid Chen | CEO | 2 | 19 | 4 | 3247000 | Narrow & Deep |
| 2 | Priya Nair | VP Engineering | 2 | 13 | 3 | 2074000 | Narrow & Deep |
| 4 | Dev Anand | Director | 3 | 9 | 2 | 1317000 | Balanced |
| 3 | Marcus Lee | VP Sales | 2 | 4 | 2 | 553000 | Narrow & Deep |
| 6 | Tom Walker | Engineering Manager | 3 | 3 | 1 | 425000 | Balanced |
| 7 | Raj Patel | Engineering Manager | 3 | 3 | 1 | 382000 | Balanced |
| 5 | Lena Ford | Director Platform | 2 | 2 | 1 | 267000 | Balanced |
| 17 | Anita Rao | Sales Manager | 2 | 2 | 1 | 198000 | Balanced |
| 8 | Zoe Mathew | Staff Engineer | 0 | 0 | 0 | 0 | Individual Contributor |

*9 rows*

(The output is limited to the nine largest organisations; the remaining eleven employees are all individual contributors with zero reports.)

## 10.5 Explanation

1. **Anchor:** every employee starts as their own manager at **depth 0** (`manager_id = report_id`). This is the trick that makes every person a root of their own subtree, so one recursion serves all managers at once.
2. **Recursive step:** join the current chain’s reports to the employees who report to them, adding one to the depth. Each pass descends one level, and the recursion stops when no new rows appear.
3. **`rollup`:** aggregate per manager with `FILTER`. Depth 1 gives direct reports; depth 1 or more gives the total downstream headcount; `MAX(depth)` gives the depth below; the salary sum over depth 1 or more gives the subtree cost. Depth 0 (the manager’s own row) is excluded from every figure.
4. **Final select:** `LEFT JOIN` so individual contributors still appear (their figures become 0 through `COALESCE`), then classify the span-of-control profile from direct reports against depth.

> **DIALECT: FILTER** `COUNT(*) FILTER (WHERE ...)` works in SQLite (3.30+) and PostgreSQL. MySQL and SQL Server need `SUM(CASE WHEN ... THEN 1 ELSE 0 END)` instead (Chapter 11). Recursive CTE syntax also differs slightly (`WITH RECURSIVE` versus plain `WITH`).

## 10.6 So what? The business insight

The company runs **Narrow & Deep at the top**: a four-level chain hangs off spans of just two directs (**Reid Chen** carries all 19 heads at Rs.32.47 lakh of monthly salary cost, **Priya Nair** 13). Widen the Director layer or flatten a level, and note that twelve of the twenty people (60%) are individual contributors with zero reports, so management load is concentrated in eight managers, not shared.

## 10.7 Interview lens: on this exact case

> **INTERVIEW: Reid carries 19 heads across 4 levels at Rs.32.47 lakh of cost. What breaks first in a Narrow & Deep chain?** Span-of-control mechanics: decision latency compounds down long chains and each layer taxes information fidelity. Widen the Director layer or flatten a level, and name the trade-off.

> **INTERVIEW: Twelve of twenty people are ICs with zero reports. Is management overhead concentrated or shared?** Read the distribution: management load sits with eight managers over twelve ICs, so cuts or growth must target specific layers (the deep Engineering chain versus lean Sales) rather than across-the-board ratios.

> **INTERVIEW: Priya’s Engineering org (13 heads, Rs.20.74 lakh) dwarfs Marcus’s Sales org (4 heads). What question does that raise?** Cost-centre curiosity: engineering-heavy ratios are normal pre-scale, but the follow-up is output per rupee. Headcount rollups only matter against what each org ships.

> **INTERVIEW: Tom Walker and Raj Patel each carry 3 directs, both profiled Balanced. Make the Director promotion case for one of them. Which, and why?** Span as promotion evidence: sustained three-wide management with delivery is the classic Director signal. Compare subtree costs (Rs.4.25 lakh versus Rs.3.82 lakh) and name the extra quarter of evidence you would want.

> **INTERVIEW: Marcus Lee’s whole Sales org is 4 heads at Rs.5.53 lakh against Engineering’s 13. Is Sales understaffed, or is Engineering bloated?** Ratio without revenue is gossip: headcount mix means nothing until divided by what each org ships. Ask for revenue per head before endorsing hiring or cuts.

> **INTERVIEW: Lena Ford (2 directs, Rs.2.67 lakh subtree) versus Tom Walker (3 directs, Rs.4.25 lakh): same level, different load. How do you calibrate manager scope fairly?** Load calibration: headcount, depth and subtree cost together triangulate real managerial burden. Performance systems that ignore scope punish managers handed bigger teams.

## 10.8 Go deeper

### Draw the org chart

An **indented tree** is the output executives expect. Build a path as you recurse, sort on it, and indent by depth:

```sql
WITH RECURSIVE tree(employee_id, employee_name, title, depth, path) AS (
  SELECT employee_id, employee_name, title, 0, printf('%03d', employee_id)
  FROM employees WHERE manager_id IS NULL
  UNION ALL
  SELECT e.employee_id, e.employee_name, e.title, t.depth + 1, t.path || '/' || printf('%03d', e.employee_id)
  FROM employees e JOIN tree t ON e.manager_id = t.employee_id
)
SELECT SUBSTR('            ', 1, depth * 3) || employee_name AS org_chart, title, depth
FROM tree
ORDER BY path
LIMIT 12;
```

| org_chart | title | depth |
|---|---|---|
| Reid Chen | CEO | 0 |
|    Priya Nair | VP Engineering | 1 |
|       Dev Anand | Director | 2 |
|          Tom Walker | Engineering Manager | 3 |
|             Aman Verma | Engineer | 4 |
|             Bina Shah | Engineer | 4 |
|             Chirag Jain | Engineer | 4 |
|          Raj Patel | Engineering Manager | 3 |
|             Divya Rao | Engineer | 4 |
|             Esha Nair | Engineer | 4 |
|             Farhan Khan | Engineer | 4 |
|          Zoe Mathew | Staff Engineer | 3 |

*12 rows*

Zero-padding the IDs in the path (`printf('%03d', ...)`) keeps the sort order correct: without it, `10` would sort before `2`.

### Layers and span of control

Count people per layer below the CEO and the average span of the managers on each:

```sql
WITH RECURSIVE layers(employee_id, layer) AS (
  SELECT employee_id, 0 FROM employees WHERE manager_id IS NULL
  UNION ALL
  SELECT e.employee_id, l.layer + 1 FROM employees e JOIN layers l ON e.manager_id = l.employee_id
)
SELECT l.layer,
       COUNT(*) AS people,
       SUM(CASE WHEN EXISTS (SELECT 1 FROM employees r WHERE r.manager_id = l.employee_id) THEN 1 ELSE 0 END) AS managers_in_layer
FROM layers l
GROUP BY l.layer
ORDER BY l.layer;
```

| layer | people | managers_in_layer |
|---|---|---|
| 0 | 1 | 1 |
| 1 | 2 | 2 |
| 2 | 4 | 3 |
| 3 | 7 | 2 |
| 4 | 6 | 0 |

*5 rows*

There are five layers for twenty people. A 20-person company rarely needs five layers; a flatter structure (CEO, VPs, managers, individual contributors) would speed decisions at the cost of wider spans. Layers are where the “Narrow & Deep” finding becomes concrete.

### Protect the recursion from bad data: cycles and orphans

A recursive query follows `manager_id` links. If the data contains a **cycle** (A manages B, B manages A), the recursion never ends. Real HR tables contain bad links. Test a copy of the table with a deliberate cycle and detect it by tracking the path of visited employees:

```sql
CREATE TABLE employees_bad AS SELECT * FROM employees;
UPDATE employees_bad SET manager_id = 20 WHERE employee_id = 1;
```

*OK* (1 rows affected)

```sql
WITH RECURSIVE walk(start_id, current_id, path, is_cycle) AS (
  SELECT employee_id, manager_id, ',' || employee_id || ',', 0
  FROM employees_bad WHERE manager_id IS NOT NULL
  UNION ALL
  SELECT w.start_id, e.manager_id,
         w.path || e.employee_id || ',',
         CASE WHEN instr(w.path, ',' || e.employee_id || ',') > 0 THEN 1 ELSE 0 END
  FROM walk w
  JOIN employees_bad e ON e.employee_id = w.current_id
  WHERE w.is_cycle = 0 AND e.manager_id IS NOT NULL
)
SELECT COUNT(DISTINCT start_id) AS employees_whose_chain_loops
FROM walk
WHERE is_cycle = 1;
```

| employees_whose_chain_loops |
|---|
| 20 |

*1 row*

The path guard (`instr(path, ',' || id || ',')`) stops the walk the moment an employee is revisited, and flags every person whose upward chain runs into the loop. Here the loop sits at the top (Reid reports to Dan, Dan to Marcus, Marcus to Reid), so **all twenty** employees are flagged: a cycle poisons everyone beneath it. A simpler safety net is a depth cap in the recursive member (`WHERE depth < 20`), which terminates any recursion but does not tell you **why**.

Next, find orphans (a manager ID that points nowhere) and extra roots, which break the “one CEO” assumption:

```sql
INSERT INTO employees_bad VALUES (21, 'Ghost Report', 99, 'Sales', 'Analyst', 90000);
SELECT e.employee_id, e.employee_name, e.manager_id AS missing_manager_id
FROM employees_bad e
LEFT JOIN employees_bad m ON m.employee_id = e.manager_id
WHERE e.manager_id IS NOT NULL AND m.employee_id IS NULL;
```

| employee_id | employee_name | missing_manager_id |
|---|---|---|
| 21 | Ghost Report | 99 |

*1 row*

Run checks like these before trusting any hierarchy rollup: one root, no orphans, no cycles.

### Share of payroll by leader

Which VP organisation carries the cost? Combine the recursion with a percentage:

```sql
WITH RECURSIVE sub(vp_id, report_id) AS (
  SELECT employee_id, employee_id FROM employees WHERE manager_id = 1
  UNION ALL
  SELECT s.vp_id, e.employee_id FROM employees e JOIN sub s ON e.manager_id = s.report_id
)
SELECT v.employee_name AS vp,
       COUNT(*)        AS heads_including_vp,
       SUM(e.salary)   AS monthly_cost,
       ROUND(100.0 * SUM(e.salary) / (SELECT SUM(salary) FROM employees), 1) AS pct_of_company_payroll
FROM sub s
JOIN employees v ON v.employee_id = s.vp_id
JOIN employees e ON e.employee_id = s.report_id
GROUP BY v.employee_id, v.employee_name
ORDER BY monthly_cost DESC;
```

| vp | heads_including_vp | monthly_cost | pct_of_company_payroll |
|---|---|---|---|
| Priya Nair | 14 | 2434000 | 61.7 |
| Marcus Lee | 5 | 813000 | 20.6 |

*2 rows*

Engineering (Priya’s organisation) is about 62% of the company’s monthly payroll and Sales (Marcus’s) about 21%; the CEO’s own salary makes up the remaining 18%. Pair that mix with revenue before deciding which side is over-weight.

## 10.9 Practice

1. Who are **Dev Anand’s direct reports**?
2. List the **chain of command upward** from Dan Fernandes to the CEO.
3. How many employees sit at **depth 3 or more** below the CEO?

### Answer key

```sql
SELECT employee_name, title FROM employees WHERE manager_id = 4 ORDER BY employee_id;
```

| employee_name | title |
|---|---|
| Tom Walker | Engineering Manager |
| Raj Patel | Engineering Manager |
| Zoe Mathew | Staff Engineer |

*3 rows*

```sql
WITH RECURSIVE up(employee_id, employee_name, manager_id, steps) AS (
  SELECT employee_id, employee_name, manager_id, 0 FROM employees WHERE employee_name = 'Dan Fernandes'
  UNION ALL
  SELECT e.employee_id, e.employee_name, e.manager_id, u.steps + 1
  FROM employees e JOIN up u ON e.employee_id = u.manager_id
)
SELECT steps, employee_name FROM up ORDER BY steps;
```

| steps | employee_name |
|---|---|
| 0 | Dan Fernandes |
| 1 | Marcus Lee |
| 2 | Reid Chen |

*3 rows*

```sql
WITH RECURSIVE layers(employee_id, layer) AS (
  SELECT employee_id, 0 FROM employees WHERE manager_id IS NULL
  UNION ALL
  SELECT e.employee_id, l.layer + 1 FROM employees e JOIN layers l ON e.manager_id = l.employee_id
)
SELECT COUNT(*) AS employees_at_depth_3_or_more FROM layers WHERE layer >= 3;
```

| employees_at_depth_3_or_more |
|---|
| 13 |

*1 row*

> **TIP: Exercise 2** The upward walk has the same shape as the downward one, with the join reversed (`e.employee_id = u.manager_id`). Master both directions and nearly every hierarchy question becomes a variation.

## 10.10 Recap

- A self-referencing table plus a **recursive CTE** (anchor, `UNION ALL`, recursive member) walks a hierarchy to any depth.
- Starting every employee as their own root (depth 0) lets one recursion produce rollups for every manager at once.
- Aggregate with `FILTER` (or `CASE`) to separate direct reports, total headcount, depth and cost.
- Build a **path** to print an indented chart, and to **detect cycles**; validate roots, orphans and cycles before trusting any rollup.
- Interpret the shape: narrow and deep chains slow decisions; compare headcount with what each org ships.


---

# Part 6: Interview Playbook

meta: Expert | Part 6 | Getting hired | Method, patterns, theory and practice

The final part packages the book into interview preparation: a method for any question, a catalogue of patterns, worked problems, theory answers and a study plan.


---

# Chapter 27: SQL Interview Preparation

meta: Expert | 30 min | Part 6 | Patterns, method, theory and practice for the interview room

## 27.1 What a SQL interview really tests

> **STORY: Back at the café** Kavya is hiring an analyst. She does not care whether the candidate memorised syntax. She cares whether they can take a fuzzy question, break it into steps, write a correct query, and **notice when the answer looks wrong**. That is exactly what interviewers look for.

Most interviews mix five kinds of questions:

| Kind | Example | What they check |
|---|---|---|
| Fundamentals | “WHERE vs HAVING?” | do you understand the language |
| Query writing | “Nth highest salary” | can you translate a request into SQL |
| Analytics patterns | “retention”, “running total” | window functions, CTEs, date logic |
| Design and performance | “normalize this”, “why is it slow?” | schema thinking, indexes, plans |
| Reasoning | “this number looks wrong, why?” | debugging data and joins |

## 27.2 A six-step method for any SQL question

1. **Clarify.** Restate the question. Ask about ties, NULLs, duplicates, date ranges, and what “active” or “revenue” means.
2. **Find the grain and the tables.** “One row per what?” Sketch the join keys.
3. **Plan in words** before you type: “first total each order, then rank customers, then keep the top three.”
4. **Write the simplest correct version,** often with CTEs so each step is readable.
5. **Test on tiny data** and edge cases: empty groups, ties, NULLs, a customer with one order.
6. **Discuss performance and alternatives,** if time allows: indexes, a window function instead of a self-join.

> **TIP: Think aloud** An interviewer cannot score thinking they cannot hear. Say your assumptions out loud, and if you get stuck, say what you would check next. A half-finished query with a clear plan beats silence.

## 27.3 The pattern catalogue

Most “hard” SQL questions are one of these patterns in disguise.

| Pattern | Typical prompt | Technique | Chapter |
|---|---|---|---|
| Nth highest | “second highest salary” | `DENSE_RANK`, or `DISTINCT` + `LIMIT OFFSET` | 5, 18 |
| Top N per group | “best seller per category” | `ROW_NUMBER() OVER (PARTITION BY ...)` | 18 |
| Duplicates | “find / delete duplicate rows” | `GROUP BY ... HAVING COUNT(*) > 1`, `ROW_NUMBER` | 10, 18 |
| Missing rows | “customers who never ordered” | `LEFT JOIN ... IS NULL`, `NOT EXISTS` | 15, 16 |
| Running total | “cumulative revenue” | `SUM() OVER (ORDER BY ...)` | 18 |
| Period comparison | “month over month, year over year” | `LAG` | 18 |
| Consecutive events | “users active 3 days in a row” | gaps and islands, `LAG` | 25 |
| Funnel / retention | “conversion by step”, “day-7 return” | distinct users, cohorts | 25 |
| Hierarchies | “all reports of a manager” | self join, recursive CTE | 15, 17 |
| Pivot | “one column per category” | `SUM(CASE WHEN ...)` | 11 |
| Percent of total | “share of revenue” | `SUM() OVER ()` | 18 |
| Median / percentile | “median order value” | `ROW_NUMBER` + middle rows | 25 |

## 27.4 Worked problems

All problems use the Brew & Bite database, so you can rerun them in the playground.

### Problem 1: the third highest distinct salary

Two cashiers share the lowest salary, so “third highest” must mean the third highest **distinct** value. `DENSE_RANK` handles ties correctly:

```sql
SELECT DISTINCT salary
FROM (SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS r
      FROM staff)
WHERE r = 3;
```

| salary |
|---|
| 62000 |

*1 row*

The older, window-free way: sort the distinct values and skip two.

```sql
SELECT DISTINCT salary
FROM staff
ORDER BY salary DESC
LIMIT 1 OFFSET 2;
```

| salary |
|---|
| 62000 |

*1 row*

> **NOTE: Say this out loud** “If there are fewer than three distinct salaries, the LIMIT version returns no rows and the window version also returns no rows. I would confirm with the interviewer whether they want NULL instead.” Mentioning that edge case scores points.

### Problem 2: staff who manage nobody

Self join and anti-join: people whose ID never appears as someone else’s `manager_id`.

```sql
SELECT s.name, s.role
FROM staff s
LEFT JOIN staff r ON r.manager_id = s.staff_id
WHERE r.staff_id IS NULL
ORDER BY s.staff_id;
```

| name | role |
|---|---|
| Rohan Gupta | Barista |
| Isha Verma | Barista |
| Zoya Khan | Barista |
| Arjun Mehta | Cashier |
| Neha Kulkarni | Cashier |
| Sameer Bhat | Baker |
| Lata Pillai | Baker |

*7 rows*

### Problem 3: customers who ordered on consecutive days

Collapse to one row per customer per day, look at the previous day with `LAG`, and test whether the gap is exactly one day.

```sql
WITH days AS (
    SELECT DISTINCT customer_id, order_date FROM orders
),
gaps AS (
    SELECT customer_id, order_date,
           julianday(order_date)
             - julianday(LAG(order_date) OVER (PARTITION BY customer_id ORDER BY order_date)) AS gap
    FROM days
)
SELECT DISTINCT customer_id
FROM gaps
WHERE gap = 1;
```

| customer_id |
|---|
| 1 |

*1 row*

### Problem 4: each customer’s second order

```sql
SELECT c.name, t.order_id AS second_order, t.order_date
FROM (SELECT order_id, customer_id, order_date,
             ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY order_date, order_id) AS n
      FROM orders) t
JOIN customers c ON c.customer_id = t.customer_id
WHERE t.n = 2
ORDER BY c.name;
```

| name | second_order | order_date |
|---|---|---|
| Aisha Khan | 103 | 2026-04-02 |
| Ravi Menon | 109 | 2026-04-05 |
| Sara Lee | 108 | 2026-04-05 |

*3 rows*

The extra `order_id` in the `ORDER BY` is a **tie-breaker**, so the “second” order is well defined when two orders share a date.

### Problem 5: percent of total by category

```sql
SELECT p.category,
       SUM(oi.quantity * p.price) AS revenue,
       ROUND(100.0 * SUM(oi.quantity * p.price)
             / SUM(SUM(oi.quantity * p.price)) OVER (), 1) AS pct_of_total
FROM order_items oi
JOIN products p ON p.product_id = oi.product_id
GROUP BY p.category
ORDER BY revenue DESC;
```

| category | revenue | pct_of_total |
|---|---|---|
| Coffee | 2170 | 50.9 |
| Bakery | 1180 | 27.7 |
| Food | 540 | 12.7 |
| Tea | 370 | 8.7 |

*4 rows*

An aggregate **inside** a window function (`SUM(SUM(...)) OVER ()`) sums the per-category totals. It is compact and an interviewer favourite.

### Problem 6: find and remove duplicates

Build a small table with duplicate emails (differing only by case), identify the extras, then delete them, keeping the lowest ID.

```sql
CREATE TABLE contact_import (id INTEGER, email TEXT);
INSERT INTO contact_import VALUES
  (1, 'a@x.com'), (2, 'A@x.com'), (3, 'b@x.com'), (4, 'b@x.com'), (5, 'c@x.com');
SELECT id, email
FROM (SELECT id, email,
             ROW_NUMBER() OVER (PARTITION BY LOWER(email) ORDER BY id) AS n
      FROM contact_import)
WHERE n > 1;
```

| id | email |
|---|---|
| 2 | A@x.com |
| 4 | b@x.com |

*2 rows*

Rows 2 and 4 are the extras. Delete them (always run the `SELECT` first, as above):

```sql
DELETE FROM contact_import
WHERE id IN (SELECT id
             FROM (SELECT id,
                          ROW_NUMBER() OVER (PARTITION BY LOWER(email) ORDER BY id) AS n
                   FROM contact_import)
             WHERE n > 1);
SELECT * FROM contact_import ORDER BY id;
```

| id | email |
|---|---|
| 1 | a@x.com |
| 3 | b@x.com |
| 5 | c@x.com |

*3 rows*

### Problem 7: how many products make up 80% of revenue? (Pareto)

```sql
WITH rev AS (
    SELECT p.name, SUM(oi.quantity * p.price) AS revenue
    FROM order_items oi JOIN products p ON p.product_id = oi.product_id
    GROUP BY p.name
)
SELECT name, revenue,
       ROUND(100.0 * SUM(revenue) OVER (ORDER BY revenue DESC, name)
             / SUM(revenue) OVER (), 1) AS cumulative_pct
FROM rev
ORDER BY revenue DESC, name;
```

| name | revenue | cumulative_pct |
|---|---|---|
| Cappuccino | 1120 | 26.3 |
| Blueberry Muffin | 660 | 41.8 |
| Cold Brew | 570 | 55.2 |
| Veg Sandwich | 540 | 67.8 |
| Butter Croissant | 520 | 80.0 |
| Espresso | 480 | 91.3 |
| Masala Chai | 270 | 97.7 |
| Green Tea | 100 | 100.0 |

*8 rows*

The cumulative column reaches 80% at the fifth product: five of the eight items produce four fifths of the revenue.

## 27.5 What is wrong with this query?

Interviewers love to hand you a broken query. Learn to scan for the usual suspects.

| Query | What is wrong | Fix |
|---|---|---|
| `WHERE rating = NULL` | NULL never equals anything | `WHERE rating IS NULL` |
| `WHERE city = 'Pune' OR city = 'Mumbai' AND age > 30` | AND binds before OR | add parentheses |
| `SELECT city, name, COUNT(*) FROM customers GROUP BY city` | `name` is neither grouped nor aggregated | group by `name` or aggregate it |
| `WHERE COUNT(*) > 1` | aggregate in WHERE | `HAVING COUNT(*) > 1` |
| `FROM a JOIN b` (no ON) | accidental cross join | add the join condition |
| `LEFT JOIN b ... WHERE b.col = 5` | WHERE removes the NULL-extended rows: now an inner join | move the condition into `ON` |
| `WHERE id NOT IN (SELECT x FROM t)` where `x` may be NULL | returns no rows if any NULL | `NOT EXISTS` |
| `SELECT SUM(a) / COUNT(*)` on integers | integer division truncates | `AVG(a)` or multiply by `1.0` |
| `WHERE LOWER(email) = 'x'` on an indexed column | function defeats the index | functional index or clean data |
| `LIMIT 1` without `ORDER BY` | arbitrary row | add `ORDER BY` |
| `COUNT(*)` after a one-to-many join | fan-out inflates the count | `COUNT(DISTINCT id)` or aggregate first |
| `BETWEEN '2026-04-01' AND '2026-04-30'` on a timestamp | misses the last day’s times | `>= start AND < next day` |

## 27.6 Theory rapid-fire

Be ready to answer each of these in one or two sentences.

| Question | Short answer |
|---|---|
| DELETE vs TRUNCATE vs DROP? | DELETE removes chosen rows (WHERE allowed, fully logged, triggers fire). TRUNCATE empties the whole table quickly. DROP removes the table itself. |
| UNION vs UNION ALL? | UNION removes duplicate rows (extra sort or hash); UNION ALL keeps everything and is faster. |
| WHERE vs HAVING? | WHERE filters rows before grouping; HAVING filters groups after aggregation. |
| Primary key vs unique constraint? | One primary key per table, never NULL. Many unique constraints are allowed, and they permit NULLs (database dependent). |
| Natural vs surrogate key? | A natural key comes from the data (email); a surrogate is an artificial ID (auto-number). Surrogates are stable and compact. |
| CHAR vs VARCHAR? | CHAR is fixed length (padded); VARCHAR is variable length. |
| INNER vs LEFT JOIN? | INNER keeps matches only; LEFT keeps all left rows with NULLs for missing matches. |
| Clustered vs non-clustered index? | Clustered defines physical row order (one per table); non-clustered is a separate structure pointing to rows. |
| What is normalization? | Organising tables to reduce redundancy and update anomalies (see 27.7). |
| When denormalize? | For read-heavy reporting where joins are costly, accepting duplicated data and extra update work. |
| EXISTS vs IN? | EXISTS tests for any match and can stop early; it is NULL-safe. IN compares against a list. |
| RANK vs DENSE_RANK vs ROW_NUMBER? | RANK leaves gaps after ties; DENSE_RANK does not; ROW_NUMBER is always unique. |
| CTE vs subquery vs temp table vs view? | Inline unnamed vs named per-statement vs stored per-session vs saved query. |
| COUNT(*) vs COUNT(col)? | All rows vs non-NULL values of the column. |
| Name the constraints. | NOT NULL, UNIQUE, PRIMARY KEY, FOREIGN KEY, CHECK, DEFAULT. |
| ON DELETE CASCADE? | Deleting a parent row automatically deletes its child rows (alternatives: RESTRICT, SET NULL). |
| What are ACID properties? | Atomicity, Consistency, Isolation, Durability. |
| Isolation levels? | Read uncommitted, read committed, repeatable read, serializable. |
| What is a deadlock? | Two transactions wait on each other’s locks; one is cancelled and should be retried. |
| Procedure vs function vs trigger? | Called routine for actions; returns a value for use in queries; fires automatically on data change. |
| Preventing SQL injection? | Parameterised queries, least privilege, input validation. |
| OLTP vs OLAP? | OLTP: many small transactions on normalised tables. OLAP: analytical queries over large, often denormalised or columnar data. |
| Star vs snowflake schema? | Star: one fact table with flat dimension tables. Snowflake: dimensions further normalised. |
| What is a Cartesian product? | Every row of one table paired with every row of another (a join with no condition). |
| What is a self join? | A table joined to itself using aliases (hierarchies, pairs). |
| Window function vs GROUP BY? | Window keeps every row and adds a calculation; GROUP BY collapses rows. |
| How do you speed up a slow query? | Read the plan, add or fix indexes, make predicates sargable, reduce rows and columns, check statistics. |
| SQL vs NoSQL? | Relational tables with a fixed schema and joins versus flexible models (document, key-value, graph) that favour scale-out. |

## 27.7 Normalization in five minutes

Imagine Kavya’s first order sheet, one row per order line, with repeated customer and product details:

| order_id | customer_name | customer_city | products (a list) | product_prices |
|---|---|---|---|---|
| 101 | Aisha Khan | Pune | Cappuccino, Muffin | 160, 110 |

- **First normal form (1NF):** every cell holds **one** value, and there are no repeating groups. Split the product list so each product gets its own row.
- **Second normal form (2NF):** in a table whose key is (order_id, product_id), no column should depend on **part** of that key. The product’s name and price depend on `product_id` alone, so they move to a `products` table.
- **Third normal form (3NF):** no column should depend on another **non-key** column. The customer’s city depends on the customer, not on the order, so customers get their own table, and orders keep only `customer_id`.

The result is exactly the four-table design from Chapter 1. A short memory aid: *every non-key column depends on the key, the whole key, and nothing but the key.*

**Denormalization** deliberately breaks these rules, for example by storing `customer_city` on every order, to avoid joins in reporting queries. It speeds up reads and makes updates riskier (change a city in one place and forget another). Data warehouses do this on purpose; transactional systems usually do not.

## 27.8 Interview-day playbook

- **Read the schema before the question.** Know which columns are keys and which can be NULL.
- **Restate the question.** “So, one row per customer, with their most recent order?”
- **Ask about ties and NULLs.** It shows experience.
- **Build in layers.** Write the inner step, run it, then wrap it.
- **Check with a tiny example** by hand.
- **Name your join type on purpose** (“LEFT JOIN because I need customers with no orders”).
- **Be honest about syntax.** “In PostgreSQL I would use DATE_TRUNC; in SQLite it is strftime.” Dialect fluency is fine; pretending is not.
- **If stuck,** solve a simpler version first, then extend it.
- **End with a sanity check:** “the totals should add to the overall figure.”

## 27.9 A four-week study plan

| Week | Focus | Practice |
|---|---|---|
| 1 | Chapters 2 to 7: SELECT, WHERE, ORDER BY, LIMIT, DISTINCT, NULL | 5 easy questions a day on sqlint.com |
| 2 | Chapters 8 to 15: aggregates, GROUP BY, HAVING, CASE, dates, JOINs | one multi-table join problem a day; do the case studies |
| 3 | Chapters 16 to 21: subqueries, CTEs, window functions, indexes | one “top N per group” and one “running total” variant a day |
| 4 | Chapters 25 to 27 plus mock interviews | two timed problems a day; explain answers out loud |

Study in **short, daily sessions**: forty-five focused minutes beat one weekend marathon. After every problem, ask: *which pattern from section 27.3 was this?*

## 27.10 Practice set

Try each problem in the playground before reading the answers.

1. Show the **second most expensive** product, handling ties correctly.
2. List customers who ordered **before 5 April but not since**.
3. For each category, show the **top-selling product by units** (ties: pick the alphabetically first).
4. List staff who earn **more than the company median salary**.
5. List orders that contain **both** a Coffee and a Bakery item.

### Answer key

```sql
SELECT name, price
FROM (SELECT name, price, DENSE_RANK() OVER (ORDER BY price DESC) AS r FROM products)
WHERE r = 2;
```

| name | price |
|---|---|
| Veg Sandwich | 180 |

*1 row*

```sql
SELECT c.name
FROM customers c
WHERE EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id AND o.order_date < '2026-04-05')
  AND NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id AND o.order_date >= '2026-04-05')
ORDER BY c.name;
```

| name |
|---|
| Dev Patel |
| Meera Nair |

*2 rows*

```sql
WITH sold AS (
    SELECT p.category, p.name, SUM(oi.quantity) AS units
    FROM order_items oi JOIN products p ON p.product_id = oi.product_id
    GROUP BY p.category, p.name
),
ranked AS (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY category ORDER BY units DESC, name) AS rn
    FROM sold
)
SELECT category, name, units
FROM ranked
WHERE rn = 1
ORDER BY category;
```

| category | name | units |
|---|---|---|
| Bakery | Blueberry Muffin | 6 |
| Coffee | Cappuccino | 7 |
| Food | Veg Sandwich | 3 |
| Tea | Masala Chai | 3 |

*4 rows*

```sql
WITH ranked AS (
    SELECT salary, ROW_NUMBER() OVER (ORDER BY salary) AS rn, COUNT(*) OVER () AS cnt
    FROM staff
),
med AS (
    SELECT AVG(salary) AS median_salary
    FROM ranked
    WHERE rn IN ((cnt + 1) / 2, (cnt + 2) / 2)
)
SELECT s.name, s.salary
FROM staff s, med
WHERE s.salary > med.median_salary
ORDER BY s.salary DESC;
```

| name | salary |
|---|---|
| Kavya Iyer | 120000 |
| Nikhil Joshi | 65000 |
| Farah Ali | 62000 |
| Sameer Bhat | 32000 |
| Lata Pillai | 31000 |

*5 rows*

```sql
SELECT oi.order_id
FROM order_items oi
JOIN products p ON p.product_id = oi.product_id
GROUP BY oi.order_id
HAVING SUM(CASE WHEN p.category = 'Coffee' THEN 1 ELSE 0 END) > 0
   AND SUM(CASE WHEN p.category = 'Bakery' THEN 1 ELSE 0 END) > 0
ORDER BY oi.order_id;
```

| order_id |
|---|
| 101 |
| 102 |
| 106 |
| 108 |
| 111 |
| 112 |

*6 rows*

## 27.11 Recap

- Interviews test fundamentals, query translation, analytics patterns, design and debugging.
- Use the six-step method: clarify, grain, plan, simple version, test, discuss.
- Most hard questions are a pattern from the catalogue in disguise.
- Know the standard bugs (NULL comparisons, AND/OR precedence, fan-out, NOT IN, filters in LEFT JOINs).
- Memorise concise theory answers, and explain normalization with an example.
- Practise daily, out loud, and always sanity-check your result.

**Next:** the case studies in Part 5 apply everything in this book to realistic business problems.


---

# Appendix A: The SQL Cheat Sheet

meta: Reference | Quick lookup | Appendices | Syntax you will reach for every day

Examples use the Brew & Bite tables. Differences between databases are noted where they matter.

##  A.1 Querying

| Task | Syntax |
|---|---|
| All columns | `SELECT * FROM products;` |
| Chosen columns with alias | `SELECT name AS item, price FROM products;` |
| Filter rows | `SELECT * FROM products WHERE price > 150;` |
| Sort | `SELECT * FROM products ORDER BY price DESC, name;` |
| Limit rows | `SELECT * FROM products LIMIT 3 OFFSET 3;` (SQL Server: `TOP 3` or `OFFSET ... FETCH`) |
| Unique values | `SELECT DISTINCT city FROM customers;` |
| Combine conditions | `WHERE (a = 1 OR b = 2) AND c > 3` |
| List and range | `WHERE city IN ('Pune', 'Mumbai')` and `WHERE price BETWEEN 100 AND 130` |
| Pattern | `WHERE name LIKE 'S%'` (% any run, _ one character) |
| NULL tests | `WHERE phone IS NULL` and `WHERE phone IS NOT NULL` |

##  A.2 Aggregation

| Task | Syntax |
|---|---|
| Count rows, non-NULL values, unique values | `COUNT(*)`, `COUNT(col)`, `COUNT(DISTINCT col)` |
| Total, average, extremes | `SUM(x)`, `AVG(x)`, `MIN(x)`, `MAX(x)` |
| Group | `SELECT city, COUNT(*) FROM customers GROUP BY city;` |
| Filter groups | `GROUP BY city HAVING COUNT(*) >= 2` |
| Conditional count | `SUM(CASE WHEN rating >= 4 THEN 1 ELSE 0 END)` |
| Text list per group | SQLite `GROUP_CONCAT(name, ', ')`; MySQL `GROUP_CONCAT(name SEPARATOR ', ')`; PostgreSQL and SQL Server `STRING_AGG(name, ', ')` |

##  A.3 Joins and sets

| Task | Syntax |
|---|---|
| Matching rows only | `FROM a JOIN b ON b.a_id = a.id` |
| Keep all left rows | `FROM a LEFT JOIN b ON b.a_id = a.id` |
| Rows with no match | `LEFT JOIN b ... WHERE b.id IS NULL` |
| Every combination | `FROM a CROSS JOIN b` |
| Self join | `FROM staff e LEFT JOIN staff m ON m.staff_id = e.manager_id` |
| Stack results (keep duplicates) | `SELECT ... UNION ALL SELECT ...` |
| Stack results (remove duplicates) | `SELECT ... UNION SELECT ...` |
| Rows in both, rows only in the first | `INTERSECT`, `EXCEPT` (Oracle: `MINUS`; MySQL from 8.0.31) |

##  A.4 Subqueries, CTEs and windows

| Task | Syntax |
|---|---|
| Scalar subquery | `WHERE price > (SELECT AVG(price) FROM products)` |
| Exists test | `WHERE EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id)` |
| Named step | `WITH totals AS (SELECT ...) SELECT * FROM totals;` |
| Recursive CTE | `WITH RECURSIVE t(n) AS (SELECT 1 UNION ALL SELECT n + 1 FROM t WHERE n < 5) SELECT * FROM t;` |
| Rank within group | `ROW_NUMBER() OVER (PARTITION BY outlet ORDER BY salary DESC)` |
| Ties share rank (gaps, no gaps) | `RANK()`, `DENSE_RANK()` |
| Running total | `SUM(x) OVER (ORDER BY month)` |
| Moving average | `AVG(x) OVER (ORDER BY month ROWS BETWEEN 2 PRECEDING AND CURRENT ROW)` |
| Previous row / same month last year | `LAG(x)`, `LAG(x, 12)` |
| Buckets | `NTILE(4) OVER (ORDER BY salary)` |
| Share of total | `100.0 * x / SUM(x) OVER ()` |

##  A.5 Text, numbers and dates

| Task | SQLite | Other databases |
|---|---|---|
| Change case, length, trim | `UPPER`, `LOWER`, `LENGTH`, `TRIM` | SQL Server: `LEN` |
| Cut text, find position | `SUBSTR(s, 1, 3)`, `INSTR(s, '@')` | `SUBSTRING`, `POSITION`, `CHARINDEX` |
| Replace text | `REPLACE(s, '-', '')` | same |
| Join text | the double-bar operator | `CONCAT(a, b)` |
| Replace NULL | `COALESCE(x, 0)` | same (also `IFNULL`, `ISNULL`, `NVL`) |
| Avoid divide by zero | `x / NULLIF(y, 0)` | same |
| Round | `ROUND(x, 2)` | same |
| Add days | `date(d, '+7 days')` | `DATE_ADD`, `DATEADD`, `d + INTERVAL` |
| Day difference | `julianday(a) - julianday(b)` | `DATEDIFF`, `a - b` |
| Year or month | `strftime('%Y', d)`, `strftime('%m', d)` | `EXTRACT`, `YEAR()`, `MONTH()` |
| Start of month | `date(d, 'start of month')` | `DATE_TRUNC`, `DATETRUNC` |
| Conditional value | `CASE WHEN x > 0 THEN 'pos' ELSE 'other' END` | same |

##  A.6 Defining and changing data

| Task | Syntax |
|---|---|
| Create table | `CREATE TABLE t (id INTEGER PRIMARY KEY, name TEXT NOT NULL);` |
| Insert | `INSERT INTO t VALUES (1, 'x');` |
| Update (always with WHERE) | `UPDATE t SET name = 'y' WHERE id = 1;` |
| Delete (always with WHERE) | `DELETE FROM t WHERE id = 1;` |
| Add a column | `ALTER TABLE t ADD COLUMN note TEXT;` |
| Drop table | `DROP TABLE t;` |
| Create view | `CREATE VIEW v AS SELECT ...;` |
| Create index | `CREATE INDEX idx_t_name ON t(name);` |
| Transaction | `BEGIN; ... COMMIT;` or `ROLLBACK;` |
| See the plan | SQLite `EXPLAIN QUERY PLAN ...`; others `EXPLAIN ...` |

##  A.7 Logical order of a query

FROM and JOIN, WHERE, GROUP BY, HAVING, window functions, SELECT, DISTINCT, ORDER BY, LIMIT. This explains why WHERE cannot use aggregates or SELECT aliases (standard SQL) and why window results must be filtered in an outer query.

##  A.8 The ten most common bugs

1. `= NULL` instead of `IS NULL`.
2. AND and OR mixed without parentheses.
3. Aggregates in WHERE instead of HAVING.
4. A non-grouped column in a grouped SELECT.
5. A missing ON condition (accidental cross join).
6. A right-table filter in WHERE after a LEFT JOIN.
7. COUNT after a one-to-many join (fan-out).
8. NOT IN with NULLs in the list or subquery.
9. Integer division truncating a ratio (`1.0 *` or `100.0 *` first).
10. BETWEEN on timestamps that misses the last day.


---

# Appendix B: Setup Scripts

meta: Reference | Copy and paste | Appendices | The sample databases used in this book

Paste these scripts into the free playground at sqlint.com/sql-practice (free-play mode) and press Run. Chapters 1 to 27 use the Brew & Bite database. The case studies create their own small tables inside each case, so they need no setup.

##  B.1 Core tables: customers, products, orders, order_items

```sql
CREATE TABLE customers (
  customer_id INTEGER PRIMARY KEY,
  name        TEXT NOT NULL,
  city        TEXT,
  joined_on   DATE
);
CREATE TABLE products (
  product_id  INTEGER PRIMARY KEY,
  name        TEXT NOT NULL,
  category    TEXT,
  price       INTEGER
);
CREATE TABLE orders (
  order_id    INTEGER PRIMARY KEY,
  customer_id INTEGER REFERENCES customers(customer_id),
  order_date  DATE
);
CREATE TABLE order_items (
  order_id    INTEGER REFERENCES orders(order_id),
  product_id  INTEGER REFERENCES products(product_id),
  quantity    INTEGER
);
```

```sql
INSERT INTO customers VALUES
 (1,'Aisha Khan','Pune','2026-01-12'),
 (2,'Ravi Menon','Mumbai','2026-01-20'),
 (3,'Sara Lee','Pune','2026-02-03'),
 (4,'Dev Patel','Bengaluru','2026-02-14'),
 (5,'Meera Nair','Mumbai','2026-03-01'),
 (6,'Omar Sheikh','Delhi','2026-03-09'),
 (7,'Tara Das','Pune','2026-03-22'),
 (8,'Kabir Rao','Bengaluru','2026-04-05');
INSERT INTO products VALUES
 (1,'Espresso','Coffee',120),
 (2,'Cappuccino','Coffee',160),
 (3,'Cold Brew','Coffee',190),
 (4,'Masala Chai','Tea',90),
 (5,'Green Tea','Tea',100),
 (6,'Blueberry Muffin','Bakery',110),
 (7,'Butter Croissant','Bakery',130),
 (8,'Veg Sandwich','Food',180);
INSERT INTO orders VALUES
 (101,1,'2026-04-01'),(102,2,'2026-04-01'),(103,1,'2026-04-02'),
 (104,3,'2026-04-02'),(105,4,'2026-04-03'),(106,1,'2026-04-04'),
 (107,5,'2026-04-04'),(108,3,'2026-04-05'),(109,2,'2026-04-05'),
 (110,6,'2026-04-06'),(111,1,'2026-04-06'),(112,7,'2026-04-07');
INSERT INTO order_items VALUES
 (101,2,2),(101,6,1),
 (102,1,1),(102,7,1),
 (103,3,1),(103,8,1),
 (104,4,2),(104,6,2),
 (105,2,1),(105,8,1),
 (106,1,2),(106,6,1),
 (107,5,1),(107,7,2),
 (108,2,1),(108,6,1),
 (109,3,2),
 (110,4,1),(110,8,1),
 (111,2,2),(111,7,1),
 (112,1,1),(112,2,1),(112,6,1);
```

##  B.2 Extra tables used from Chapter 4 onwards

```sql
CREATE TABLE staff (
  staff_id   INTEGER PRIMARY KEY,
  name       TEXT NOT NULL,
  role       TEXT,
  outlet     TEXT,
  manager_id INTEGER REFERENCES staff(staff_id),
  salary     INTEGER,
  hired_on   DATE
);
CREATE TABLE customer_contacts (
  customer_id INTEGER PRIMARY KEY REFERENCES customers(customer_id),
  email       TEXT,
  phone       TEXT
);
CREATE TABLE feedback (
  feedback_id INTEGER PRIMARY KEY,
  order_id    INTEGER REFERENCES orders(order_id),
  rating      INTEGER,
  comment     TEXT
);
CREATE TABLE monthly_sales (
  month   TEXT PRIMARY KEY,
  revenue INTEGER
);
CREATE TABLE app_events (
  user_id    INTEGER,
  event      TEXT,
  event_time TEXT
);
CREATE TABLE logins (
  user_id    INTEGER,
  login_date DATE
);
```

```sql
INSERT INTO staff VALUES
 (1,'Kavya Iyer','Owner','HQ',NULL,120000,'2023-06-01'),
 (2,'Nikhil Joshi','Manager','Pune',1,65000,'2023-09-15'),
 (3,'Farah Ali','Manager','Mumbai',1,62000,'2023-11-01'),
 (4,'Rohan Gupta','Barista','Pune',2,28000,'2024-02-10'),
 (5,'Isha Verma','Barista','Pune',2,30000,'2024-05-20'),
 (6,'Zoya Khan','Barista','Mumbai',3,29000,'2024-03-05'),
 (7,'Arjun Mehta','Cashier','Mumbai',3,24000,'2025-01-12'),
 (8,'Neha Kulkarni','Cashier','Pune',2,24000,'2025-02-03'),
 (9,'Sameer Bhat','Baker','Pune',2,32000,'2024-08-19'),
 (10,'Lata Pillai','Baker','Mumbai',3,31000,'2025-04-08');
```

```sql
INSERT INTO customer_contacts VALUES
 (1,'aisha.khan@gmail.com','98200-11111'),
 (2,'Ravi.Menon@Outlook.com',NULL),
 (3,'sara.lee@gmail.com','98200-33333'),
 (4,'dev.patel@company.in',NULL),
 (5,'meera.nair@gmail.com','98200-55555'),
 (6,NULL,'98200-66666'),
 (7,'tara.das@yahoo.com',NULL),
 (8,'kabir.rao@gmail.com','98200-88888');
```

```sql
INSERT INTO feedback VALUES
 (1,101,5,'Loved the cappuccino'),
 (2,102,4,NULL),
 (3,103,NULL,'Sandwich was cold'),
 (4,104,3,'Slow service'),
 (5,105,5,'Great ambience'),
 (6,107,NULL,NULL),
 (7,108,4,'Muffin was fresh'),
 (8,110,2,'Chai too sweet'),
 (9,111,5,NULL);
```

```sql
INSERT INTO monthly_sales VALUES
 ('2024-01',82000),
 ('2024-02',79000),
 ('2024-03',85000),
 ('2024-04',88000),
 ('2024-05',92000),
 ('2024-06',90000),
 ('2024-07',87000),
 ('2024-08',91000),
 ('2024-09',95000),
 ('2024-10',99000),
 ('2024-11',104000),
 ('2024-12',118000),
 ('2025-01',90000),
 ('2025-02',86000),
 ('2025-03',94000),
 ('2025-04',97000),
 ('2025-05',103000),
 ('2025-06',99000),
 ('2025-07',96000),
 ('2025-08',101000),
 ('2025-09',106000),
 ('2025-10',111000),
 ('2025-11',117000),
 ('2025-12',132000);
```

```sql
INSERT INTO app_events VALUES
 (1,'view','2026-04-01 10:00'),
 (1,'add_to_cart','2026-04-01 10:04'),
 (1,'checkout','2026-04-01 10:09'),
 (1,'purchase','2026-04-01 10:12'),
 (2,'view','2026-04-01 11:30'),
 (2,'add_to_cart','2026-04-01 11:35'),
 (2,'checkout','2026-04-01 11:50'),
 (2,'purchase','2026-04-01 11:55'),
 (3,'view','2026-04-02 09:15'),
 (3,'add_to_cart','2026-04-02 09:20'),
 (3,'checkout','2026-04-02 09:31'),
 (3,'purchase','2026-04-02 09:33'),
 (4,'view','2026-04-02 14:00'),
 (4,'add_to_cart','2026-04-02 14:10'),
 (4,'checkout','2026-04-02 14:25'),
 (5,'view','2026-04-03 08:45'),
 (5,'add_to_cart','2026-04-03 08:50'),
 (5,'checkout','2026-04-03 09:20'),
 (6,'view','2026-04-03 19:00'),
 (6,'add_to_cart','2026-04-03 19:05'),
 (7,'view','2026-04-04 12:00'),
 (7,'add_to_cart','2026-04-04 12:02'),
 (8,'view','2026-04-04 16:40'),
 (9,'view','2026-04-05 10:10'),
 (10,'view','2026-04-05 21:30');
```

```sql
INSERT INTO logins VALUES
 (1,'2026-04-01'),(1,'2026-04-02'),(1,'2026-04-03'),(1,'2026-04-05'),(1,'2026-04-06'),(1,'2026-04-09'),
 (2,'2026-04-01'),(2,'2026-04-03'),(2,'2026-04-04'),(2,'2026-04-05'),(2,'2026-04-06'),(2,'2026-04-07'),
 (3,'2026-04-02');
```

> **NOTE: Resetting** Each chapter’s examples assume a fresh copy of these tables. If you change data while experimenting, re-run the scripts (dropping the tables first) to get back to the state the book shows.


---

# Appendix C: Glossary

meta: Reference | 60 terms | Appendices | SQL and database vocabulary in one line each

| Term | Meaning |
|---|---|
| ACID | Atomicity, Consistency, Isolation, Durability: the guarantees of reliable transactions |
| Aggregate function | A function (COUNT, SUM, AVG, MIN, MAX) that turns many rows into one value |
| Alias | A temporary name for a column or table in a query |
| Anti-join | Finding rows with no match, with LEFT JOIN plus IS NULL or NOT EXISTS |
| Atomicity | All of a transaction happens or none of it does |
| B-tree | The balanced tree structure behind most indexes |
| CASE | SQL’s if-then-else expression |
| Cohort | A group of users who started in the same period |
| Column | One named, typed attribute of a table |
| COALESCE | Returns the first non-NULL argument |
| COMMIT | Makes a transaction’s changes permanent |
| Composite index | An index over several columns |
| Constraint | A rule enforced by the database (NOT NULL, UNIQUE, PRIMARY KEY, FOREIGN KEY, CHECK) |
| Correlated subquery | A subquery that refers to the outer query’s row |
| Covering index | An index that contains every column a query needs |
| CTE | Common table expression: a named query step defined with WITH |
| Cross join | Every combination of rows from two tables |
| Cursor | A pointer that steps through query results row by row |
| Database | An organised collection of data |
| DBMS | The software that stores data and runs queries |
| DDL, DML, DQL, DCL, TCL | Command families: define, modify, query, control access, control transactions |
| Deadlock | Two transactions each waiting for the other’s locks |
| Declarative | Describing what result you want, not how to compute it |
| Denormalization | Deliberately duplicating data to speed up reads |
| Dialect | A database system’s own variant of SQL |
| Dirty read | Reading another transaction’s uncommitted data |
| Durability | Committed changes survive crashes |
| Fan-out | Row multiplication caused by joining to a one-to-many table |
| Foreign key | A column that references another table’s primary key |
| Frame | The sliding set of rows a window function looks at |
| Grain | What one row of a result represents |
| Index | A sorted lookup structure that avoids full table scans |
| Isolation level | How much concurrent transactions can see of each other |
| Join | Combining rows from tables using a matching condition |
| Lead time | Time between ordering stock and receiving it |
| Materialized view | A view whose result is stored and refreshed |
| Normalization | Organising tables to remove redundancy (1NF, 2NF, 3NF) |
| NULL | A marker for unknown or missing, not zero or blank |
| OLAP, OLTP | Analytical workloads versus many small transactional ones |
| Orphan | A row whose foreign key points to a missing parent |
| Partition | A group of rows a window function treats together |
| Primary key | A column (or columns) that uniquely identifies each row |
| Query plan | The database’s chosen strategy for running a query |
| Recursive CTE | A CTE that refers to itself, used for hierarchies and series |
| Referential integrity | Every foreign key points to an existing row |
| Relational model | Data organised in tables connected by keys |
| RFM | Recency, frequency, monetary value: a customer segmentation method |
| Rollback | Undoes a transaction’s changes |
| Row | One record in a table |
| Sargable | Written so an index can be used |
| Savepoint | A named point inside a transaction to roll back to |
| Schema | The blueprint of a database |
| Self join | A table joined to itself |
| Sessionization | Grouping events into sessions by inactivity gaps |
| SLA | Service-level agreement: a response or resolution deadline |
| Subquery | A SELECT inside another query |
| Surrogate key | An artificial identifier, such as an auto-number |
| Transaction | A group of statements treated as one unit of work |
| Trigger | Code that runs automatically when data changes |
| Vintage | Loans or customers grouped by the month they started |
| View | A saved query with a name |
| Window function | A calculation across related rows that keeps every row |


---

# Appendix D: Where to Practise Next

meta: Reference | Links | Appendices | Keep going after the book

Reading is the start; SQL is learned by running queries. These free resources on sqlint.com continue where the book stops.

##  D.1 Practise

| Resource | What you get |
|---|---|
| sqlint.com/sql-practice | A free playground that runs in your browser: write, run and experiment with any SQL |
| sqlint.com/questions | Business-style SQL practice questions with a built-in editor and answers |
| sqlint.com/question-of-the-day | One new question every day: a habit builder |
| sqlint.com/sql-puzzles | Story-driven puzzles that reward careful thinking over memorised syntax |
| sqlint.com/case-studies | The ten business case studies of Part 5, with live data |

##  D.2 Learn and reference

| Resource | What you get |
|---|---|
| sqlint.com/learn-sql | The 27-topic roadmap that this book follows |
| sqlint.com/articles | Deep dives on window functions, joins, indexes, interview patterns and more |
| sqlint.com/free-sql-cheat-sheet-pdf | A printable cheat sheet |
| sqlint.com/download | Downloadable resources |

##  D.3 A simple routine

1. **Daily (15 minutes):** the question of the day.
2. **Twice a week (45 minutes):** one case study. Write your own query before reading the solution.
3. **Weekly:** pick one pattern from the Chapter 27 catalogue and solve three variations of it.
4. **Monthly:** redo an old case study from scratch, without notes.

> **TIP: Explain your answers out loud** In interviews the explanation is half the score. After every problem, say in two sentences what the query does and why it is correct.
