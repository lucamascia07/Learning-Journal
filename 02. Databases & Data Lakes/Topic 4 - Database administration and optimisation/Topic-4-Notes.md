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

### Learning Summary

This topic covered the importance of maintaining database performance, reliability, security and availability. Key areas included data profiling, database archiving, query optimisation, indexing, recovery methods and preventing database outages.



