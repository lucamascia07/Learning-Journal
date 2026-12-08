# Topic 5 - NoSQL Fundamentals

## What is NoSQL?
- Refers to non-relational databases that store and retrieve data differently than traditional relational databases.
- Offers flexible schemas and scales well for large amounts of data and higher user loads.
- Often used to handle modern data challenges and large volumes of distributed data.
- Also means "Not Only SQL".

## SQL vs NoSQL
- SQL: Relational databases using structured schemas, tables, rows and columns. Relationships are created using foreign keys.
- NoSQL: Non-relational databases that store data in different structures rather than traditional tables.
- SQL databases use predefined schemas, whereas NoSQL databases have flexible or schema-less structures.

## Main types of NoSQL databases
- Key-value: Stores data as keys and values. Example: Redis.
- Document-based: Stores data as documents, often using JSON/BSON. Example: MongoDB.
- Column-based: Stores data in rows and columns, but rows don't need to have the same columns. Examples: Cassandra and HBase.
- Graph-based: Stores data as nodes and relationships. Example: Neo4j.

## NoSQL use cases
- Redis: In-memory database, extremely fast reading and writing. Commonly used for caching and session storage.
- Column-based: Suitable for large volumes of data, data warehousing and analytics.
- Graph-based: Useful for complex relationships, such as social networks and recommendations.
- Document-based: Useful when schemas are unclear or change frequently, and when searching for individual records.

## MongoDB
- A document-based NoSQL database.
- Stores data as documents using BSON (Binary JSON).
- Documents are grouped into collections.
- Each document must have a unique `_id`.
- Documents can have flexible structures and do not need to follow a fixed schema.
- Maximum document size is 16MB (larger documents can use GridFS).

## MongoDB terminology
- Database = Database
- Table = Collection
- Row = Document
- Column = Field
- Index = Index

## MongoDB queries
- `find()` retrieves documents matching a query.
- `find_one()` returns a single matching document.
- `sort()` sorts query results.
- `distinct()` returns unique values.
- `skip()` and `limit()` control which results are returned.
- Find queries return a cursor, which can be iterated over.

## Potential drawbacks of NoSQL
- Joins and merging data between tables can be difficult.
- Data is often denormalised, meaning attributes and values may be repeated.
- Repeated data can require more storage space.
- Flexible schemas can make data harder to understand.
- Generally less efficient for repetitive tasks like reporting.

## Data pipelines
- Automate data movement and transformation processes.
- Move structured and unstructured data from source to destination.
- Extract, process/transform, analyse/model and present data.

## Benefits of data pipelines
- Automation and efficiency.
- Data consistency.
- Data quality and reliability.
- Scalability.
- Real-time insights.

## High-quality data pipelines
- Resilient: Can handle routine failures.
- Idempotent: Produces consistent output when rerun.
- Scalable: Can handle large datasets and higher workloads.
