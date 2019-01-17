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

**Synchrounously replicates data to three distinct locations/facilities in a region.**



When reading data from DynamoDB, users can specify whether they want the read to be eventually consistent (Default)or strongly consistent:



**Eventually consistent reads (the default)** – The eventual consistency option maximizes your read throughput. However, an eventually consistent read might not reflect the results of a recently completed write. All copies of data usually reach consistency within a second. Repeating a read after a short time should return the updated data.

**Strongly consistent reads** — In addition to eventual consistency, DynamoDB also gives you the flexibility and control to request a strongly consistent read if your application, or an element of your application, requires it. A strongly consistent read returns a result that reflects all writes that received a successful response before the read.





DynamoDB supports GET/PUT operations by using a user-defined primary key. 

DynamoDB also provides **flexible querying** by letting you query on **nonprimary key attributes** using **global secondary indexes** and **local secondary indexes**.


A primary key can be either a **single-attribute partition key** or a **composite partition-sort key**. A single-attribute partition key could be, for example, UserID. Such a single attribute partition key would allow you to quickly read and write data for an item associated with a given user ID.

DynamoDB indexes a composite partition-sort key as a partition key element and a sort key element. This multipart key maintains a hierarchy between the first and second element values.



### Charges

Each DynamoDB table has provisioned read-throughput and write-throughput associated with it. Y

lso, DynamoDB charges for data storage as well as the standard internet data transfer fees.

‘However, if you want to exceed throughput rates of 10,000 write capacity units or 10,000 read capacity units for an individual table, you must first contact Amazon. ‘


The smallest provisioned throughput you can request is 1 write capacity unit and 1 read capacity unit for both auto scaling and manual throughput provisioning. 



***

If you store sensitive or confidential data in Amazon DynamoDB, you might want to encrypt that data as close as possible to its origin so your data is protected throughout its lifecycle.

You can use the **DynamoDB Encryption Client** to protect your table data **before you send it to DynamoDB**. Encrypting your sensitive data in transit and at rest helps assure that your plaintext data isn’t available to any third party, including AWS.

You don’t need to be a cryptography expert to use the DynamoDB Encryption Client. The encryption and signing elements are designed to work with your existing DynamoDB applications. After you create and configure the required components, the DynamoDB Encryption Client transparently encrypts and signs your table items when you call PutItem and verifies and decrypts them when you call GetItem.

You can create your own custom components, or use the basic implementations that are included in the library. We’ve made sure that the classes that we provide implement strong and secure cryptography.

You can use the DynamoDB Encryption Client with AWS Key Management Service (AWS KMS) or AWS CloudHSM, but the library doesn’t require AWS or any AWS service.

The DynamoDB Encryption Client is now available in Python, as well as Java. All supported language implementations are interoperable. For example, you can encrypt table data with the Python library and decrypt it with the Java library.

***

tables, items, and attributes are the core components that you work with.  
DynamoDB uses :   
**primary keys** to **uniquely identify each item in a table** and 
**secondary indexes** to provide more **querying flexibility**.   

DynamoDB Streams to capture data modification events in DynamoDB tables.  

Two read/write capacity modes for processing reads and writes on your tables:
On demand mode - charged for read and write your application performson your table sin respect or read  request units and write request units.  
You can switch between read/write capacity modes once every 24 hours.  
On-demand is currently not supported by AWS Data Pipeline, the DynamoDB import/export tool, and AWS Glue.   


**read request unit** represents **one strongly consistent read request**, or **two eventually consistent read requests**, for an **item up to 4 KB in size**.  

If you choose provisioned mode, you specify the number of reads and writes per second that you require for your application.  
If your application reads or writes larger items (up to the DynamoDB maximum item size of 400 KB), it will consume more capacity units.  

To calculate eventual consistency :  

Approach 2 (using acloudguru formulae)

(size of read rounded to nearest 4 KB chunk / 4KB) X no. of items

= (8 / 4) X 10 = 20

If eventual consistency, divide by 2 = 20 /2 = 10 RCUs

Note: When the size of read is larger than 4, formulae is easier.

https://buddytutor.com/blog/dynamodb-throughput-provisioning-concepts-and-examples  



