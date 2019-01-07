Amazon DynamoDB is ideal for existing or new applications that need a flexible NoSQL database with low read and write latencies, and the ability to scale storage and throughput up or down as needed without code changes or downtime.
Use cases require a highly available and scalable database because downtime or performance degradation has an immediate negative impact on an organization’s business, for e g. mobile apps, gaming, digital ad serving, live voting and audience interaction for live events, sensor networks, log ingestion, access control for web-based content, metadata storage for Amazon S3 objects, e-commerce shopping carts, and web session management

# DynamoDB - fast and flexible NoSQL DB service for all applications that need consistent, single digit millisecond latency at any scale.  
* Fully managed, supports both document and key-value data models.
* Due to flexible Data model and reliable performance its great fit for mobile, web, gaming and many other applications  
* DynamoDB offers encryption at rest.  
* You can create on-demand backups as well as enable point-in-time recovery for your Amazon DynamoDB tables.  
* DynamoDB uses eventually consistent reads, unless you specify otherwise.  
1. Stored on SSD storage
2. Spread across 3 geo distinct data centers.

**Eventual Consistent Reads** (default)- Consistency across all copies of data usually reached within a second. Repeating a read after a short time should return the updated data.(**Best Read performance**)  
**Strongly consistent reads** - Returns a result that reflects all writes that received a successful response prior to the read.  

# DynamoDB pricing
* Provisioned throughput Capacity.
* Write throughout capacity - every 10 units.  
* Read throughput capacity - every 50 units. 



***

### DynamoDB

Fast and flexible non relational database for any scale


DynamoDB:

Automatically  scales throughout capacity to meet workload demands

Partitions and repartitions your data  as your table size grows

Synchrounously replicates data to three distinct locations/facilities in a region.



When reading data from DynamoDB, users can specify whether they want the read to be eventually consistent (Default)or strongly consistent:



    Eventually consistent reads (the default) – The eventual consistency option maximizes your read throughput. However, an eventually consistent read might not reflect the results of a recently completed write. All copies of data usually reach consistency within a second. Repeating a read after a short time should return the updated data.
    Strongly consistent reads — In addition to eventual consistency, DynamoDB also gives you the flexibility and control to request a strongly consistent read if your application, or an element of your application, requires it. A strongly consistent read returns a result that reflects all writes that received a successful response before the read.





DynamoDB supports GET/PUT operations by using a user-defined primary key. 

DynamoDB also provides flexible querying by letting you query on nonprimary key attributes using global secondary indexes and local secondary indexes.


A primary key can be either a single-attribute partition key or a composite partition-sort key. A single-attribute partition key could be, for example, UserID. Such a single attribute partition key would allow you to quickly read and write data for an item associated with a given user ID.

DynamoDB indexes a composite partition-sort key as a partition key element and a sort key element. This multipart key maintains a hierarchy between the first and second element values.



### Charges

Each DynamoDB table has provisioned read-throughput and write-throughput associated with it. Y

lso, DynamoDB charges for data storage as well as the standard internet data transfer fees.

‘However, if you want to exceed throughput rates of 10,000 write capacity units or 10,000 read capacity units for an individual table, you must first contact Amazon. ‘


The smallest provisioned throughput you can request is 1 write capacity unit and 1 read capacity unit for both auto scaling and manual throughput provisioning. 
