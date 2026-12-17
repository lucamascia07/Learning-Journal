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

## Practical Exercise – Creating a Star Schema Using PostgreSQL

### 1. Creating the Database Tables

<img width="1911" height="701" alt="image" src="https://github.com/user-attachments/assets/26eb165e-cc6e-4460-8a11-2bc5495f31d4" />

<img width="536" height="382" alt="image" src="https://github.com/user-attachments/assets/57b1dda7-1f4f-4dcd-b168-e8c38100d28f" />

### 2. Inserting the Sample Data

<img width="641" height="679" alt="image" src="https://github.com/user-attachments/assets/237aef1c-9d9a-4ba6-941f-05f3597b7ffc" />

<img width="533" height="347" alt="image" src="https://github.com/user-attachments/assets/56545b93-9a3d-4436-b685-1de81484e84b" />

### 3. Creating the SQL View

<img width="1902" height="696" alt="image" src="https://github.com/user-attachments/assets/753b1fd5-3d87-47ff-b4d6-ba3d3d3c71ca" />

### 4. Creating the Order Quantity Validation Function and Trigger

<img width="697" height="625" alt="image" src="https://github.com/user-attachments/assets/0c774650-73f4-4a2a-9ee3-0285258434a0" />

### 5. Testing the Trigger

<img width="458" height="607" alt="image" src="https://github.com/user-attachments/assets/ecdc229b-5c7d-48b0-9882-9d358e6094dc" />

Failed as expected

### 6. Testing INNER JOIN – Blue Item Orders

<img width="1583" height="803" alt="image" src="https://github.com/user-attachments/assets/33e5931e-b767-45f6-a370-382d61d76406" />

Laptop order shown correctly

### 7. Testing LEFT JOIN – Employees and Orders

<img width="1584" height="770" alt="image" src="https://github.com/user-attachments/assets/e3c5b032-dc3d-4c10-80ac-e11370e47018" />

Correctly shows customers with their orders

### 8. Testing RIGHT JOIN – Customers and Orders

<img width="1583" height="774" alt="image" src="https://github.com/user-attachments/assets/e50e64b0-5ce9-4ea2-97d5-cc56cf1e560f" />

Can see both customers and their matching orders

## 9. Normalisation – Review and Improvements

Normalisation is the process of organising data into separate, related tables to reduce unnecessary duplication and improve data consistency.

In this assignment, the database uses a star schema, with the `orders` fact table connected to five dimension tables.

### Existing Normalisation

The database already separates several types of information:

- Customer details are stored in the `customer` table rather than repeated in every order.
- Item details are stored in the `items` table.
- Employee details are stored in the `employee` table.
- Warehouse information is stored in the `warehouse` table.
- Date and quarter information is stored in the `date_quarter` table.

The `orders` table uses foreign keys to reference these tables. This reduces duplication and means that information can be updated in one place.

### Potential Improvements

Although the database is already structured to reduce duplication, there are potential improvements:

- The `date_quarter` table could include additional date attributes, such as the full date, month name and financial year, to support more detailed reporting.
- The warehouse manager's details could be stored in a separate employee relationship rather than as a text field if managers need to be linked to employee records.
- Customer addresses could be separated into individual fields, such as street, city and postcode, to make filtering and reporting easier.
- Additional validation could be introduced for fields such as phone numbers and dates.

### Conclusion

The database demonstrates normalisation by separating customers, items, employees and warehouses into individual tables and connecting them through foreign keys.

This reduces unnecessary duplication, improves consistency and makes the database easier to maintain. Further improvements could make the data more structured and support more advanced reporting.









