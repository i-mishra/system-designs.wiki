### Q: How does database indexing optimize query performance?
Database indexing enhances query performance by creating searchable structures such as B-trees, hash indexes, and bitmap indexes. This speeds up data retrieval and balances the trade-off between read and write performance.

### Q: When designing scalable distributed systems, what are the key considerations?
Load Balancing
Horizontal Scalability
Caching Strategies
Asynchronous Communication
Microservices Architecture
Data Replication
Data Sharding
Fault Tolerance
Monitoring and Analytics

### Q: Essential considerations in designing a schema for a relational database
* Identify Requirements: identify entities, relationships, and attributes.
* Data Types: Choose appropriate data types to optimize storage
* Normalization vs. Denormalization: Strike a balance between normalization and denormalization based on the specific needs of your application
* Performance: performance implications of your schema design (e.g. indexing)
* Data Integrity: Enforce constraints using primary keys, foreign keys, unique constraints
* Scalability

### Q: What are the differences between sharding and partitioning?
While sharding and partitioning share the common goal of dividing a large database into smaller ones, they have different approaches to achieve this. When sharding a database, the data is distributed across multiple servers, resulting in new tables spread across these servers. On the other hand, partitioning involves splitting tables within the same database instance. Sharding is referred to as horizontal scaling, and it makes it easier to scale as you can increase the number of machines to handle user traffic as it increases. Partitioning splits based on the column value(s). All columns should be retained when partitioned – just different rows will be in different tables. It is also easier to manage data with partitioning, as all partitions are in one database instance.