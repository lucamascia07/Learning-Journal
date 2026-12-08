# Topic 4 - Database administration and optimisation

## Prepare E-Learning:
A third-party database monitoring solution SJP uses is splunk. Splunk is a third-party monitoring and analytics platform used to collect, search and analyse machine-generated data, such as system logs and application events. At St. James's Place, it is used to help monitor systems, identify errors and investigate issues. It allows technical teams to detect problems, analyse system activity and troubleshoot faults, helping maintain the reliability, performance and availability of data systems.

## Webinar Notes:

### Data Profiling

Data profiling is the process of analysing existing data to understand its structure, content and quality. It helps identify missing, inaccurate, duplicated and inconsistent data.

It can be used to:
- Identify data quality issues.
- Check whether data follows business rules.
- Identify relationships between tables.
- Improve the accuracy and reliability of data.

### Database Archiving

Database archiving is the process of moving data that is no longer regularly needed from operational databases into separate archive storage.

- Reduces the amount of inactive data stored in operational databases.
- Can improve database performance and reduce storage costs.
- Archived data can still be retrieved when required.
- Data retention requirements determine how long information must be kept.

### Query Profiling

Query profiling involves analysing how SQL queries execute to identify performance issues and inefficiencies.

It helps identify:
- Slow-running queries.
- Full table scans.
- Missing indexes.
- Queries using excessive CPU, memory or storage resources.

Examples of profiling tools include:
- MySQL – EXPLAIN.
- PostgreSQL – EXPLAIN ANALYZE.
- SQL Server – Query Execution Plans.

### Query Optimisation

Query optimisation involves improving SQL queries to make them execute faster and use fewer database resources.

Common techniques include:

- **Indexing** – Creating indexes on frequently searched or joined columns to speed up data retrieval.
- **Rewriting Queries** – Simplifying SQL queries and avoiding unnecessary operations.
- **Partitioning** – Splitting large tables into smaller sections to make querying more efficient.
- **Caching** – Temporarily storing frequently accessed data to reduce repeated database queries.
- **Configuration Tuning** – Adjusting database settings such as memory allocation to improve performance.

### Database Recovery

Database recovery is the process of restoring a database following data loss, corruption or system failure.

- **Simple Recovery Model** – Only allows recovery to the latest available backup.
- **Full Recovery Model** – Supports restoring a database to different points in time using transaction logs.
- **Point-in-Time Recovery (PITR)** – Allows a database to be restored to a specific point in time.

### AWS Database Snapshots

Amazon RDS snapshots capture the state of a database at a particular point in time and can be used to restore it if something goes wrong.

There are two main types:
- **Automated Snapshots** – Created automatically on a scheduled basis.
- **Manual Snapshots** – Created manually whenever a backup is required.

### Database Security

Database security involves protecting data from unauthorised access and ensuring only the correct people and applications have access.

Important practices include:
- Give users individual login credentials rather than sharing accounts.
- Keep administrator credentials confidential.
- Avoid using administrator accounts for everyday development.
- Ensure applications use dedicated accounts with appropriate permissions.

### Database Outages

A database outage occurs when a database or supporting infrastructure becomes unavailable.

Common causes include:
- Human error.
- Hardware failures.
- Overheating and power outages.
- Cyberattacks.

Human error was highlighted in the webinar as a leading cause of data centre outages.

Organisations should have recovery plans, regular backups and monitoring systems in place to minimise downtime and maintain business operations.


## Apply Tasks:

M2T4 - Views, Indexing, Window Functions and Explain
For this exercise I inserted my own data I got AI to generate as I did not see the flights.txt file until after completing. 

1) Top routes by recent revenue Return the top 10 routes (dep/arr IATA) by 30-day revenue. Use correct joins and pre-aggregate payments to avoid fan-out.
  <img width="1143" height="826" alt="image" src="https://github.com/user-attachments/assets/c1a8431e-6e0e-4aa0-a284-6f06cc61e07a" />

2) Unpaid, non-cancelled bookings List booking_id, email, base_fare, total_paid, outstanding where status='CONFIRMED' and no full payment exists.
  <img width="1263" height="832" alt="image" src="https://github.com/user-attachments/assets/9cf63570-f846-460a-aa17-82430842f405" />

3) Monthly booking mix (pivot) For each month, show total, confirmed, pending, cancelled as columns.
<img width="1189" height="403" alt="image" src="https://github.com/user-attachments/assets/9f679eac-e3e0-438e-a3e9-82d40c2d0ba0" />

4) Windows: running revenue + recency gap
a. Running customer revenue ordered by paid_at.
<img width="1256" height="830" alt="image" src="https://github.com/user-attachments/assets/55820867-1748-4d2c-8b6a-9eec48e5f435" />

b. Days since previous booking per customer.
<img width="1238" height="821" alt="image" src="https://github.com/user-attachments/assets/25836763-d468-4dbe-af79-32f97b5d6863" />

5) Index + EXPLAIN improvement Pick any query you wrote (e.g., “customer totals last 90 days”).
a. Run EXPLAIN QUERY PLAN … and capture the plan.
<img width="1263" height="323" alt="image" src="https://github.com/user-attachments/assets/1ab9a259-aeb2-4a05-8509-21a2fa3ac158" />

b. Add one targeted index. 
CREATE INDEX IF NOT EXISTS idx_payment_paid_at_booking
ON payment(paid_at, booking_id);

c. Re-run and note the change (ideally SCAN → SEARCH USING INDEX, or removal of USING TEMP B-TREE
<img width="1257" height="340" alt="image" src="https://github.com/user-attachments/assets/30bc5f17-f696-4cb4-8dc6-75bc4899dba5" />

### Extension Task:

#### A – Payment quarantine trigger
<img width="454" height="411" alt="image" src="https://github.com/user-attachments/assets/1c7e8290-c580-4e1c-a09b-998153c93405" />

Disposable Test:
<img width="1205" height="253" alt="image" src="https://github.com/user-attachments/assets/54ff22d9-3810-492b-b112-25fc49805701" />

#### B – Incremental revenue table
Step 1 – Create and populate the monthly revenue table
<img width="492" height="278" alt="image" src="https://github.com/user-attachments/assets/6ec16b63-88e9-4996-9909-daf9c573b499" />

Step 2 – Create the insert and delete triggers
<img width="811" height="381" alt="image" src="https://github.com/user-attachments/assets/43a518f4-118f-4f0f-9a72-03c6f61d58ea" />

<img width="914" height="323" alt="image" src="https://github.com/user-attachments/assets/ab810323-4f16-4ffe-b19a-e11949bbe99c" />

Now insert a disposable payment:
<img width="995" height="61" alt="image" src="https://github.com/user-attachments/assets/cd5e9011-6ffd-4240-9a5b-b225e139c559" />

Current months revenue now increased by 10 gdp:
<img width="1269" height="205" alt="image" src="https://github.com/user-attachments/assets/b92eb381-2e34-46a7-a12a-678a8c23f0a7" />

#### C – Payment audit trail

Step 1 – Create the audit table
<img width="422" height="235" alt="image" src="https://github.com/user-attachments/assets/c7cdc73d-a51c-49fd-9dbb-7e00112330a5" />

Step 2 – Create the audit triggers
<img width="580" height="501" alt="image" src="https://github.com/user-attachments/assets/12e68dbd-a7de-4ac5-b7bb-a187c7d3a6e7" />

Step 3 - Test Audit Trigers:

Insert a disposable test payment: 
<img width="944" height="61" alt="image" src="https://github.com/user-attachments/assets/d35c8f48-b3eb-4963-9504-3a12b70153fc" />

I updated the payment amount then restored it and as expected there are two update rows with the previous ammounts:
<img width="1245" height="329" alt="image" src="https://github.com/user-attachments/assets/27ccf78e-cae5-4836-b21f-e2419c8bca1c" />
















