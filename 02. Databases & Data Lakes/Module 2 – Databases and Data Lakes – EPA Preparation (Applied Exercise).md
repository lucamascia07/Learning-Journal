# Databases and Data Lakes – EPA Preparation (Applied Exercise) 

## SQL Recap – Databases and Data Lakes

## 1. Primary Keys

A primary key uniquely identifies each record (row) in a table.

- Every value must be unique.
- A primary key cannot contain NULL values.
- Each table has one primary key, which can consist of one or more columns.
- Example: `item_id` uniquely identifies each item.

```sql
item_id SERIAL PRIMARY KEY
```

## 2. Foreign Keys

A foreign key is a column that references a primary key in another table.

- Connects related tables together.
- Maintains referential integrity.
- Prevents records from referencing non-existent records in another table.
- In this assignment, the `orders` fact table references the dimension tables using foreign keys.

Example:

```sql
FOREIGN KEY (item_id) REFERENCES items(item_id)
```

This means an order can only reference an item that exists in the `items` table.

## 3. Constraints

Constraints are rules applied to columns or tables to control what data can be stored. They help maintain data quality and prevent invalid records.

### NOT NULL

Ensures a column must contain a value.

```sql
customer_name VARCHAR(255) NOT NULL
```

### UNIQUE

Ensures values in a column cannot be duplicated.

```sql
email VARCHAR(255) UNIQUE
```

### CHECK

Ensures values meet a specified condition.

```sql
item_color VARCHAR(50)
CHECK (item_color IN ('blue', 'brown', 'yellow', 'red'))
```

This restricts item colours to the four permitted values.

### SERIAL

A PostgreSQL data type that automatically generates an incrementing integer, commonly used for primary keys.

```sql
item_id SERIAL PRIMARY KEY
```

This means PostgreSQL generates an ID automatically when a new item is inserted.

## 4. Star Schema

A star schema is a database design commonly used in data warehousing and analytics.

It consists of:

- Fact table – stores measurable business events or transactions.
- Dimension tables – store descriptive information that provides context for those events.
- Foreign keys – connect the fact table to its dimension tables.

In this assignment:

- Fact table: `orders`
- Dimension tables: `items`, `warehouse`, `date_quarter`, `employee`, `customer`

This structure supports analytical queries by connecting business transactions to descriptive information.

## 5. Views

A view is a saved SQL query that can be accessed like a virtual table.

- Simplifies repeated queries.
- Can filter or combine information from multiple tables.
- Normally stores the query rather than a separate copy of the results.

Example:

```sql
CREATE VIEW blue_item_orders AS
SELECT o.*
FROM orders o
JOIN items i ON o.item_id = i.item_id
WHERE i.item_color = 'blue';
```

This view displays orders involving blue items.

## 6. Functions and Triggers

A function contains reusable SQL or procedural logic.

A trigger automatically executes a function when a specified database event occurs, such as inserting or updating a record.

In this assignment:

- A function checks whether an order quantity exceeds 1,000.
- A trigger runs that function before an order is inserted.
- If the quantity is too high, PostgreSQL raises an exception and rejects the insert.

This helps enforce business rules and maintain data quality.

## 7. SQL Joins

Joins combine information from multiple tables using related columns.

### INNER JOIN

Returns records where there is a match in both tables.

Example: finding orders involving blue items.

### LEFT JOIN

Returns every record from the left table, including records without a match in the right table.

Example: listing all employees, including those who have not processed an order.

### RIGHT JOIN

Returns every record from the right table, including records without a match in the left table.

Example: listing all orders, even if matching customer details are unavailable.

## 8. Normalisation

Normalisation is the process of organising database tables to reduce unnecessary duplication and improve data consistency.

Benefits include:

- Reduces duplicated data.
- Helps prevent inconsistent information.
- Improves data integrity.
- Makes databases easier to maintain.

For example, customer details should be stored in a separate `customer` table rather than repeatedly stored in every order. The `orders` table can reference the customer using a foreign key.

## 9. Data Quality and Integrity

Data quality means ensuring data is accurate, complete, consistent and suitable for its intended use.

Database features that support data quality include:

- Primary keys to identify records uniquely.
- Foreign keys to maintain relationships.
- NOT NULL constraints to prevent missing values.
- CHECK constraints to restrict invalid values.
- Triggers to enforce business rules automatically.

These features help prevent incorrect data from entering a database.
