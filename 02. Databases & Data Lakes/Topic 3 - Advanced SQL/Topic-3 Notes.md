# Topic 3 - Advanced SQL

## What is a EQUI join?
EQUI JOIN is a simple SQL join and uses the equal sign(=) as  the comparison operator for the condition

## What is a NON EQUI join?
NON EQUI JOIN  uses comparison operator other than the equal sign the operators uses  like >, <, >=, <= with the condition.

## What is a Inner Join?
Returns only matched rows from the participating tables and a match happened only at the key record of participating tables. The INNER JOIN selects all rows from both participating tables as long as there is a match between the columns. An SQL INNER JOIN is same as JOIN clause, combining rows from two or more tables.

## What is a Left Join?
The SQL LEFT JOIN, joins two tables and fetches rows based on a condition, which are matching in both the tables and the unmatched rows will also be available from the RIGHT table before the JOIN clause.

## What is a Right Join?
The SQL RIGHT JOIN, joins two tables and fetches rows based on a condition, which are matching in both the tables and the unmatched rows will also be available from the LEFT table written after the JOIN clause.

## What is a Cross Join?
The SQL CROSS JOIN produces a result set which is the number of rows in the first table multiplied by the number of rows in the second table, if no WHERE clause is used along with CROSS JOIN. This kind of result is called as Cartesian Product. If, WHERE clause is used with CROSS JOIN, it functions like an INNER JOIN.

## What is Union?
The UNION operator is used to combine the result-set of two or more SELECT statements. Every SELECT statement within UNION must have the same number of columns. The columns must also have similar data types and the columns in every SELECT statement must also be in the same order

## What is a Subquery?
In SQL a Subquery can be simply defined as a query within another query. In other words we can say that a Subquery is a query that is embedded in WHERE clause of another SQL query.
### Important rules for Subqueries: 
1. You can place the Subquery in a number of SQL clauses: WHERE FROM clause. clause, HAVING
2. Subqueries can be used with SELECT, UPDATE, INSERT, DELETE statements along with expression operator. It could be equality operator or comparison operator such as =, >, =, <= and Like operator. clause
3. The subquery generally executes first, and its output is used to complete the query condition for the main or outer query.
4. Subquery must be enclosed in parentheses.


## Understanding WHERE, GROUP BY and HAVING

These three SQL clauses work together but perform different jobs.

### Order of operation

**1. WHERE – Filters individual rows**
- Filters records before they are grouped.
- Used to specify conditions on individual columns.
- Example: `WHERE role = 'Engineer'`

⬇️

**2. GROUP BY – Groups rows together**
- Combines records that share the same value in a specified column.
- Commonly used with aggregate functions such as `COUNT

⬇️

**3. HAVING – Filters groups**

- Filters the results after the groups have been created.
- Particularly useful when filtering using aggregate functions.
- Example: HAVING COUNT(*) > 2

## What is a View
A **view** is a virtual table created from a saved SQL query. It displays data from existing tables without storing a separate copy of the data.

## What is an Index
An **index** is a data structure that helps SQL find records faster, improving query performance. However, indexes require additional storage and can slow down data modifications.

## What is a virtual view
Used in databases, Computed only on-demand – slow at runtime and always up to date

## What is a Materialized view 
Used in data warehouses, Precomputed offline – fast at runtime and may have stale (old) data

## Apply Tasks:

### M2T3 Activity - Joins, Grouping & Nesting

#### Questions:
1) Unpaid CONFIRMED bookings with customer email, fare, and outstanding amount.
<img width="1184" height="786" alt="image" src="https://github.com/user-attachments/assets/a9f1d8b1-5a60-47e5-891d-1ac4d876ecb9" />

2) Top 10 customers by lifetime revenue (sum of payments), showing counts & average fare.
  <img width="1118" height="714" alt="image" src="https://github.com/user-attachments/assets/91db8c62-f8cb-4e8a-8e54-bb0642fc8f37" />
 
3) For the last 14 days, produce a daily series of booked vs paid bookings (hint: recursive CTE to create dates).
<img width="1281" height="826" alt="image" src="https://github.com/user-attachments/assets/cc277b83-e676-45f7-9f7f-7deed41d4d95" />

4) Find airport pairs that had flights both ways on the same calendar day and rank by total flights that day.
  <img width="1277" height="832" alt="image" src="https://github.com/user-attachments/assets/1985c301-2274-4dfe-8481-165d9934b039" />

5) Show routes whose 30-day revenue fell below 1,000 after being above 5,000 in the preceding 30 days (two CTEs + join).
<img width="1252" height="837" alt="image" src="https://github.com/user-attachments/assets/16f6e933-5e66-49c5-b190-df571c3efa3e" />
Initially no rows returned due to sample data but I added one historical high-revenue booking to make question 5 return a meaningful result. 

