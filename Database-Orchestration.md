**Overview:**
- Database Replication
- Sharding & Consistent Hashing

**Database Replication:** Database replication can be used in many database management systems, usually with a master/slave relationship between the original (master) and the copies (slaves). All write goes to master and reads are directed to slave. Most applications require a much higher ratio of reads to writes; thus, the number of slave databases in a system is usually larger than the number of master databases.

![Database Replication](https://user-images.githubusercontent.com/59416083/209549692-0922fd3b-56ed-4c82-b700-0c9a9b228410.svg)

Advantages of database replication:
- Better performance: It allows more queries to be processed in parallel due to more number of database servers available for operation.
- Reliability: If one of your database servers is destroyed by a natural disaster, data is still preserved.
- High availability: Application remains in operation even if one of the database is offline as we can access data stored in another database server.

**Sharding & Consistent Hashing:** As the amount of data grows, it becomes practically impossible to store all of it in one database server because of the limitations of vertical scaling. In order to solve these problems, the most logical approach would be to divide the dataset into smaller datasets and distribute across. This process of splitting the dataset horizontally (or along the rows) is known as sharding the dataset. This however, requires a way to allocate a server for each of the data rows. A straight forward approach would as below:
1. Allocate each of the database server an index between 0 to N-1 (N = number of database servers)
2. For any data, find the server using this algorithm: "server index = hash(sharding key) % N"

_Sharding key (also known as a partition key) consists of one or more columns that determine how data is distributed._

This approach works well when the size of the server pool is fixed, and the data distribution is even. However, problems arise when new servers are added, or existing servers are removed. In this case most of the data needs to be redistributed (as N changed). This problem is handled by consistent hashing.

Consistent hashing is a technique which helps distribute a huge dataset to multiple servers such that the movement of data is minimum when the numbers of servers in the cluster change (i.e. when servers are added or removed). This is very important in large scale distributed system design where server failures are fairly common in data centres. Algorithm for consistent hashing is as below:
1. Create a circular number ring from 0 to M-1 (M = hash space range).
2. Hash the database server-id and allocate it a spot on the circular number ring.
3. Hash the sharding key for any data row, and find its spot on circular number ring. Move in clockwise direction until you find the first database server. Store this data on that server.

It is worth noting that in consistent hashing, the data allocation/fetching to/from server is independent of number of servers, and thus change in number of servers does not impact all the keys. Below diagram illustrate the redistribution when a new server s4 is added:

![consistent hashing](https://user-images.githubusercontent.com/59416083/209561694-1769b6a9-ba1a-48e3-8692-0c6d7db0e7fc.svg)

This approach works well but may have below problem:
- placement of different servers on ring may not be evenly placed
- if some of the keys are highly used (celebrity problem), we would have hot-spots and thus uneven load on some servers. 

To solve above issues, we can make slight adjustment in above logic, and instead of placing real servers on the ring, we use virtual nodes. We can large number of virtual nodes evenly placed on the ring, and we can have a separate mapping between these virtual nodes and real servers. If we hit the celebrity problem, we re-distribute some of the virtual node to adjust the distribution.
