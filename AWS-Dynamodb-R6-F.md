Amazon DynamoDB is ideal for existing or new applications that need a **flexible NoSQL database with low read and write latencies** ,  
and the **ability to scale storage and throughput up or down as needed** without **code changes or downtime**.
Use cases require a highly available and scalable database because downtime or performance degradation has an immediate negative impact on an organization’s business,  
for e g. **mobile apps, gaming, digital ad serving, live voting and audience interaction for live events, sensor networks, log ingestion, access control for web-based content, metadata storage for Amazon S3 objects, e-commerce shopping carts, and web session management**

### SUMMARY  - https://www.youtube.com/watch?v=KL-9auR9fes
Table > Items(like rows, max size 400 KBs) > Attribute(can have 1 attribute 2 attribute or 100 of attributes )
Main attribute(Mandatory) is partition keys which identifies the place where data is stored.(**determines data distribution**)  
Also another attribute is short key , sorts data on the disk(time time stamp)**Enables rich query capabilities**

Indexes:  
 **original Local secondary index** - just sorting the data in different way
limit 10 GB of data; LSI can only be created when table is made
limits number of sort keys created.    
**Global secondary index** -   
Alternate partition+ sort keys
Here attributes are completely re-arranged - 
Separate dynamodb table  in AWS(not seen by you), it has separate provisioned capacity (WCU and RCU) 
can be removed and add dynamically 


![ddtable](https://github.com/sisingh1212/Docs/blob/master/Screen%20Shot%202019-02-05%20at%2012.44.13%20PM.png)

### Table creation options  
![table creation options](https://github.com/sisingh1212/Docs/blob/master/Screen%20Shot%202019-02-05%20at%201.16.52%20PM.png)

Each storage brings compute, storage and higher network bandwidth  
**Split for partition size**: Desired size of the partition is 10 GB, when the partition surpasses that limit,  we can split   
**Split for provisioned capacity**: 

Data is replicated in 3 AZs
# DynamoDB - fast and flexible NoSQL DB service for all applications that need **consistent, single digit millisecond latency** at any scale.  
* Fully managed, supports both **document** and **key-value** data models.
* Due to flexible Data model and reliable performance its great fit for mobile, web, gaming and many other applications  
* DynamoDB offers **encryption at rest**.  
* You can create **on-demand backups** as well as enable **point-in-time recovery** for your Amazon DynamoDB tables.  
* DynamoDB uses **eventually consistent reads**, unless you specify otherwise.  
1. Stored on SSD storage
2. Spread across 3 geo distinct data centers.

**Eventual Consistent Reads** (default)- Consistency across all copies of data usually reached within a second. Repeating a read after a short time should return the updated data.(**Best Read performance**)  
**Strongly consistent reads** - Returns a result that reflects all writes that received a successful response prior to the read.  

# DynamoDB pricing
* Provisioned throughput Capacity.
* Write throughout capacity - every 10 units.  
* Read throughput capacity - every 50 units. 

Provisioned capacity:  
Capacity if per second rounded up to next whole number  
Read capacity units- 
1 RCU returns 4 KB of data for strongly consistent read and double for eventual consistency read at same cost  
Write capacity units- Write 1 KB of data  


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

Also, DynamoDB charges for data storage as well as the standard internet data transfer fees.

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

**DynamoDB Streams** to capture data modification events in DynamoDB tables.  

**Two read/write capacity modes for processing** reads and writes on your tables:  
**On demand mode** - charged for read and write your application performs on your tables in respect of read  request units and write request units.  
You can switch between read/write capacity modes once every 24 hours.  
On-demand is currently not supported by AWS Data Pipeline, the DynamoDB import/export tool, and AWS Glue.     

  
**read request unit** represents **one strongly consistent read request**, or **two eventually consistent read requests**, for an **item up to 4 KB in size**.  

If you choose **provisioned mode**, you specify the number of reads and writes per second that you require for your application.  
If your application reads or writes larger items (up to the DynamoDB maximum item size of 400 KB), it will consume more capacity units.  

To calculate eventual consistency :  

Approach 2 (using acloudguru formulae)

(size of read rounded to nearest 4 KB chunk / 4KB) X no. of items

= (8 / 4) X 10 = 20

If eventual consistency, divide by 2 = 20 /2 = 10 RCUs

Note: When the size of read is larger than 4, formulae is easier.

https://buddytutor.com/blog/dynamodb-throughput-provisioning-concepts-and-examples  

***

**DynamoDB auto scaling actively** manages **throughput capacity for tables** and **global secondary indexes**. 

Reserved capacity is not available in on-demand mode. 
 
DynamoDB stores data in partitions. A partition is an allocation of storage for a table, backed by solid-state drives (SSDs) and automatically replicated across multiple Availability Zones within an AWS Region.  

Characteristic 	Relational Database Management System (RDBMS) 	Amazon DynamoDB
Optimal Workloads 	Ad hoc queries; data warehousing; OLAP (online analytical processing). 	Web-scale applications, including social networks, gaming, media sharing, and IoT (Internet of Things). 

This enables a table or a global secondary index to increase its provisioned read and write capacity to handle sudden increases in traffic, without throttling.  

**DynamoDB auto scaling** uses the **AWS Application Auto Scaling service** to dynamically adjust provisioned throughput capacity on your behalf, in response to actual traffic patterns.  

If you use the **AWS Management Console **to create a table or a global secondary index, **DynamoDB auto scaling is enabled by default**. You can modify your auto scaling settings at any time.   

Create scaling policy for table, or  global secondary index, and it specifies:
1. whether you want to scale read or write or both the capacities
1. min and max provisioning capacity of unit 
1. Target utilization.  

The following steps summarize the auto scaling process as shown in the previous diagram:

You create an Application Auto Scaling policy for your DynamoDB table.

DynamoDB publishes **consumed capacity metrics** to Amazon CloudWatch.

* If the table's consumed capacity **exceeds your target utilization** (or falls below the target) for a specific length of time, Amazon CloudWatch triggers an alarm. You can view the alarm on the AWS Management Console and receive notifications using Amazon Simple Notification Service (Amazon SNS).

* The CloudWatch alarm invokes Application Auto Scaling to evaluate your scaling policy.

* Application Auto Scaling issues an UpdateTable request to adjust your table's provisioned throughput.

* DynamoDB processes the UpdateTable request, dynamically increasing (or decreasing) the table's provisioned throughput capacity so that it approaches your target utilization.



DynamoDB auto scaling requires the presence of a service linked role (AWSServiceRoleForApplicationAutoScaling_DynamoDBTable) that performs auto scaling actions on your behalf. This role is created automatically for you. 
 

 Along with data, the following are also included (and can't be excluded) on the backups:

* Global secondary indexes (GSIs)

* Local secondary indexes (LSIs)

* Streams

* Provisioned read and write capacity

  

**Point-in-time recovery helps protect your Amazon DynamoDB tables from accidental write or delete operations.** With point in time recovery, you don't have to worry about creating, maintaining, or scheduling on-demand backups. For example, suppose that a test script writes accidentally to a production DynamoDB table. With point-in-time recovery, you can restore that table to any point in time during the last 35 days. DynamoDB maintains incremental backups of your table.   

Point in time recovery is not enabled by default and u need to enable it on each table explicitly 
**If you delete a table with point-in-time recovery enabled, a system backup is automatically created and is retained for 35 days (at no additional cost)**  

**Amazon DynamoDB global tables** provide a fully managed solution for deploying a multi-region, multi-master database, without having to build and maintain your own replication solution. **When you create a global table, you specify the AWS regions where you want the table to be available**.  

When you create a global table for the first time, DynamoDB automatically creates an IAM service-linked role for you. This role is named AWSServiceRoleForDynamoDBReplication, and it allows DynamoDB **to manage cross-region replication for global tables on your behalf**.  

**Amazon DynamoDB offers fully managed encryption at rest.**

### DynamoDB Accelerator  

Amazon DynamoDB is designed for scale and performance. In most cases, the DynamoDB response times can be measured in single-digit milliseconds. However, there are certain use cases that require **response times in microseconds**. For these use cases, **DynamoDB Accelerator (DAX) delivers fast response times for accessing eventually consistent data**

As an in-memory cache, DAX reduces the response times of eventually-consistent read workloads by an order of magnitude, from single-digit milliseconds to microseconds.   

DAX reduces operational and application complexity by providing a **managed service that is API-compatible with Amazon DynamoDB**, and thus requires only minimal functional changes to use with an existing application.   

For read-heavy or bursty workloads, DAX provides increased throughput and potential operational cost savings by reducing the need to over-provision read capacity units.  repeated reads for individual keys

DAX supports server-side encryption. With encryption at rest, the data persisted by DAX on disk will be encrypted.   

Some examples include **real-time bidding, social gaming, and trading applications** 

 For example, consider an e-commerce system that has a one-day sale on a popular product. During the sale, demand for that product (and its data in DynamoDB) would sharply increase, compared to all of the other products. To mitigate the impacts of a "hot" key and a non-uniform data distribution, you could offload the read activity to a DAX cache until the one-day sale is over.   

**Applications that are read-intensive, but are also cost-sensitive**.  

Applications that require repeated reads against a large set of data.  

**DAX is not ideal for**:

* Applications that require strongly consistent reads (or cannot tolerate eventually consistent reads).

* Applications that do not require microsecond response times for reads, or that do not need to offload repeated read activity from underlying tables.

* Applications that are write-intensive, or that do not perform much read activity.

* Applications that are already using a different caching solution with DynamoDB, and are using their own client-side logic for working with that caching solution.

A DAX cluster can **support up to ten nodes per cluster** (the primary node, plus a maximum of nine read replicas)  

**A DAX cluster in an AWS region can only interact with DynamoDB tables that are in the same region**.   

 The Amazon DynamoDB, CloudWatch, Trusted Advisor, and other AWS console dashboards provide an at-a-glance view of the state of your AWS environment.  

