# SQL, NoSQL, and Scale: How DynamoDB scales where relational databases don't

## RDBMS
Relational databases are a wonderful piece of technology. They’re relatively easy to pick up, which has made them the first database to learn for new developers. They work for a wide variety of use cases and thus are the default choice for most applications. And relational databases have SQL, a flexible query syntax that makes it easy to handle new access patterns or to handle both OLTP(online transaction processing) and OLAP(online analytics processing) patterns in a single database.

But there’s one big problem with relational databases: performance is like a black box. There are a ton of factors that impact how quickly your queries will return.

* In these early stages, the query returns quite quickly and all is well.

* But what happens as your dataset scales? what happens in case of complex queries are written ? Let say we have both a JOIN and a GROUP BY statement in our query. As the size of your tables grow, these operations will get slower and slower.

* Relational database performance is also affected by other queries that are running at the same time. 

The performance of your relational database is subject to a number of factors — table size, index size, concurrent queries — that are difficult to test accurately ahead of time. Even if you have a pretty good idea of the number of requests per second you’ll need to support, it’s tricky to convert that into the proper instance size (# of CPUs + RAM) that can handle those requests.

It’s this **```unpredictability```** that can be maddening with a relational database.

### There are three big problems with relational databases that make it difficult to scale:

* **The poor time complexity characteristics of SQL joins**

In a SQL join operation, your relational database is combining results from two or more different tables. Not only are you reading quite a bit more data but you’re also comparing the values in one to the other to determine which values should be returned. These CPU-intensive operations will work fine during testing or while your data is small. As your data grows, you’ll slowly start to see CPU usage rise and query performance fall.

* **The difficulty in horizontally scaling**
The second problem with RDBMS is that they’re difficult to horizontally scale.

There are two ways to scale a database:

1. _`Vertical scaling`_, by increasing the CPU or RAM of your existing database machine(s), or
2. _`Horizontal scaling`_, by adding additional machines into your database cluster, each of which handles a subset of the total data
However, you will eventually hit the limits of vertical scaling and you will have to go for horizontal scaling. This is tricky with a relational database, as there’s often not a clear way to split up the data. You’ll often want to store all results from a given table on the same machine so that you can correctly handle uniqueness and other requirements.

If you split tables across different machines, now your SQL joins require a network request in addition to the CPU computation.

Horizontal scaling works best when you can shard the data in a way that a single request can be handled by a single machine. Jumping around multiple boxes and making network requests between them will result in slower performance.

* **The unbounded nature of queries**

The third problem with RDBMS is that, by default, SQL queries are unbounded. There’s no inherent limit to the amount of data you can scan in a single request to your database, which also means there’s no inherent limit to how a single bad query can gobble up your resources and lock up your database.

## DynamoDB

One major change in software development over the past twenty years is the idea of **```shift-left testing```**. Shift-left testing refers to thinking about testing earlier in the software development lifecycle rather than waiting until the end.

DynamoDB, uses a shift-left model of scalability. It forces you to think about designing your data model up front in a way that will scale.
With DynamoDB, there’s no black box as to how your database will scale:
* How fast will my query return when the scale is 100X as large? The same — single-digit milliseconds
* How will my query impact other queries in the database? It won’t — queries are bounded in their resource impact

### How NoSQL like DynamoDB databases handle these relational problems
Unsurprisingly, No-SQL databases essentially the inverse of the problems listed above by RDBMS:

* **DynamoDB does not allow joins**
To get rid of SQL joins, NoSQL needs to handle the three benefits of joins:

1. _`Flexible data access`_
NoSQL databases avoid the need for flexibility in your data access by requiring you to do planning up front. How will you read your data? How will you write your data? When working with a NoSQL database, you need to consider these questions thoroughly before designing your data model.

2. _`Data integrity`_
The second tradeoff of NoSQL databases is that data integrity is now an application-level concern. While JOINs would allow you for a ‘write once, refer many’ pattern for referenced items, you may need to denormalize and duplicate data in your NoSQL database. For pieces of data that are unchanging — birth dates, order dates, sensor readings — this duplication is no problem. For data that does change, like display names or listed prices, you may find yourself updating multiple records in the event of a change

3. _`Storage efficiency`_
Finally, NoSQL databases are less storage efficient than their relational counterparts, but it’s mostly not a concern. When RDBMS were designed, storage was at more of a premium than compute. This is no longer the case — storage prices have dropped to the floor while Moore’s Law is slowing down. Compute is the most valuable resource in your systems, so it makes sense to optimize for compute over storage.

* **DynamoDB forces you to segment your data, allowing for easier horizontal scaling**

To avoid this problem, NoSQL databases require you to split up your data into smaller segments and perform all queries within one of these segments. This is common across all NoSQL databases. In DynamoDB and Cassandra, it’s called a partition key. In MongoDB, it’s called a shard key.

* **DynamoDB puts explicit bounds on your queries**

DynamoDB is basically a distributed hash table where the value of each key is a B-tree. Finding the value of the hash table is a quick operation, and sequentially traversing a B-tree is an efficient operation. However, if you have a large item collection, it could take a while to read and return the items. Imagine running a Query operation that matched all items in an item collection that was 10GB in total. That’s a lot of I/O, both on the disk and the network, to handle that much data.

Because of this, DynamoDB imposes a 1MB limit on Query and Scan, the two ‘fetch many’ read operations in DynamoDB. If your operation has additional results after 1MB, DynamoDB will return a LastEvaluatedKey property that you can use to handle pagination on the client side.

### Where you might see performance problems with DynamoDB as you scale

https://www.alexdebrie.com/posts/dynamodb-no-bad-queries/#sql-joins-have-bad-time-complexity

# Resources 
https://www.allthingsdistributed.com/2017/10/a-decade-of-dynamo.html

https://www.alexdebrie.com/posts/dynamodb-no-bad-queries/#sql-joins-have-bad-time-complexity

https://blog.dbi-services.com/the-myth-of-nosql-vs-rdbms-joins-dont-scale/