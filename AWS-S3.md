# S3 Simple storage service

Secure , durable, highly scalable object storage. Simple web service to retrieve any amountof data from anywhere in the world.
S3  is aglobal resource, not dependent on regions
****S3 Storage Classes can be configured at the object level**** and a single bucket can contain objects stored across S3 Standard, S3 Intelligent-Tiering, S3 Standard-IA, and S3 One Zone-IA
Object storage - you save data files, pdfs , media files, cant install oS, applications, DBs
Block storage - allows you to format the block and then partition it with the file system of your choice.

### Basics:
* S3 object based -  allows uploading files
* Files can be from **0 Bytes to 5 TB**
Individual Amazon S3 objects can range in size from a minimum of 0 bytes to a maximum of 5 terabytes. The largest object that can be uploaded in a single PUT is 5 gigabytes. For objects larger than 100 megabytes, customers should consider using the Multipart Upload capability.
* Low latency and high throughput.
* Files stored in buckets(folders in side a buckets)
* Each bucket has a Universal namespace, unique  DNS.
* S3 URL - ****https://s3-eu-west-1.amazonaws.com/bucket_name****
* Static website hosting URL - ****http://name.s3-website-us-east-1.amazonaws.com****
* when upload file, you should receive http 200 code , if upload is successful
* Build for 99.99 availability for the S3 platform
* Amazon guarantees **99.9 availability**(SLA)
* Amazon guarantees **11 9 durability** for S3 info
* Tiered storage aviable
* Versionsing/Encryptions
* Securte your data using ACLs(individual files) and Buckets policies.

 ****S3 Storage Classes which store data in a minimum of three Availability Zones (AZs), except S3 IA one zone****
Durability availibility
S3 Standard - 11-4
S3 Intelligent tiering - 11-3
S3 IA - 11-3
S3 IA One zone - 11-99.5



### Amazon S3 Intelligent-Tiering (S3 Intelligent-Tiering) — NEW
*  data with unknown access patterns or changing access patterns that are difficult to learn.
* The S3 Intelligent-Tiering storage class is designed to optimize costs by automatically moving data to the most cost-effective access tier, without performance impact or operational overhead. 
* It works by storing objects in two access tiers: one tier that is optimized for frequent access and another lower-cost tier that is optimized for infrequent access. 
*  For a small monthly monitoring and automation fee per object, Amazon S3 monitors access patterns of the objects in S3 Intelligent-Tiering, and moves the ones that have not been accessed for 30 consecutive days to the infrequent access tier. If an object in the infrequent access tier is accessed, it is automatically moved back to the frequent access tier. 
* S3 Intelligent-Tiering has no minimum billable object size, but objects smaller than 128KB are not eligible for auto-tiering and will always be stored at the frequent access tier rate.

### S3 IA
* Data which is accessed infrequnetly but required rapid access when needed.
* Low per GB storage price and retrieval fee
* S3 Standard-IA ideal for long-term storage, backups, and as a data store for disaster recovery files. 
*S3 Standard-IA is designed for larger objects and has a minimum object storage charge of 128KB. Objects smaller than 128KB in size will incur storage charges as if the object were 128KB.

### S3 IA One zone
*  Data which is accessed infrequnetly but required rapid access when needed.
* S3 One Zone-IA stores data in a single AZ and costs 20% less than S3 Standard-IA. 
* S3 One Zone-IA is ideal for customers who want a lower-cost option for infrequently accessed data but ****do not require the availability and resilience of S3 Standard or S3 Standard-IA****. 
*  good choice for storing secondary backup copies of on-premises data or easily re-creatable data. 
*  also use it as cost-effective storage for data that is replicated from another AWS Region using S3 Cross-Region Replication.

* As with S3 Standard-Infrequent Access, if you delete a S3 One Zone-IA object within 30 days of creating it, you will incur an early delete charge. For example, if you PUT an object and then delete it 10 days later, you are still charged for 30 days of storage.

S3 Restore Speed Upgrade is an override of an in-progress restore to a faster restore tier if access to the data becomes urgent.&nbsp; You can use S3 Restore Speed Upgrade by issuing another restore request to the same object with a new “tier” job parameter. When issuing an S3 Restore Speed Upgrade, you must choose a faster restore speed than the in-progress restore. 


### Data consistency model for S3
* Read after write consistency for PUTS of new objects
* Eventual consistency for overwrite PUTs and Deletes( can take some time to propagate)

### S3 is simeple key-value store
* S3 is object based.Objects consists of the folowing:
* Key - name of object
* Value - Data( bytes)
* Version Id(important for versioning)
* Metadata( data about data)
* Subresources
1. ACLs
2. Torrent


Storage tiered classes  

| Storage Tier  | Availaibily |Durability|Misc|
| ------------- | ------------- |----------------|-------------|
| S3 Standard  | 99.99(4)  | 99.999999999(11)|Stored redundantly across multiple devices in multiple facilities, designed to sustain the loss of 2 facilities concurrently|
| S3 IA(infrequently accesses  |   | .      |Data that is accesses less frequently, but required rapid access when needd. Lower fee , but you are charged retrieval fee|
|------|------|--------|
|S3 One zone - IA|||Lower cost option for infrequently acess data but do not required the multiple AZ data resilience(data easier recreatable)|
|------|------|------|
|Glacier|||Very cheap - used for archival only, Expedited, Standard, or Bulk - std time for retrival is 3-5 hrs|

![Classes](https://github.com/sisingh1212/Docs/blob/master/AWS.png)

### Charges
* Storage - Average storage used throughout the month.(object data + Matadata)
* Network transferred in and network transferred out
In - amount of data sent to your Amazon S3 buckets. 
Out - data is read from any of your buckets from a location outside of the given Amazon S3 Region.

Data Transfer Out pricing rate tiers take into account your aggregate Data Transfer Out from a given region to the Internet across Amazon EC2, Amazon S3, Amazon RDS, Amazon SimpleDB, Amazon SQS, Amazon SNS and Amazon VPC. These tiers do not apply to Data Transfer Out from Amazon S3 in one AWS Region to another AWS Region.


* Requests - (PUT. GET. DELETE)
* Storage management pricing
* Data transfer Pricing()
* NO Data Transfer charge for data transferred within an ****Amazon S3 Region via a COPY request****. 
* YES Data Transfer charge for data transferred via a COPY request between AWS Regions.
* NO  Data Transfer charge for data transferred between Amazon EC2 and Amazon S3 within the same region.

* Data retrieval only for S3 IA, S3 IA one soze and glacier only

****
Data Returned by S3 Select	$0.0007 per GB
Data Scanned by S3 Select	$0.002 per GB
PUT, COPY, POST, or LIST Requests	$0.005 per 1,000 requests
GET, SELECT and all other Requests	$0.0004 per 1,000 requests
Transfer accelaration- fast and easy uses amazon cloudfrons globally distributed edge lcations
****
### Cross region replication 
* Versioning shoud be enabled on both the buckets( from either region)
* Only new objects or  updated bucckets, not the existing buckets
* Delete markers are not replicated
* We can change the storge class while initiating a replication
### Lifecycle management
can have versionaing on or off for LCM
* can be applied to current as well as previous version 
* Can be used to permanently delete  the object
* Trasition to standard IA storage class (after 30 days of object creation)
*  Trasition to glacier(after 30 days in IA)
* A transition request is charged per object when an object becomes eligible for transition according to the Lifecycle rule.

### Versioning
* Default buckets and objects are not public
* Properties > Versioning (enable or suspend)
* Versions - hide or show
* Hide - shows current version, if you delete the object from hide , theobject will disappeaar, however, it would be in Show section with a delete marker
* Show -
**Default transition period is 30 days**  
** default time to expiration of 365 days.**
**"S3 Standard-Infrequent Access and S3 One Zone-Infrequent Access storage have a minimum billable object size of 128KB. Smaller objects may be stored but will be charged for 128KB of storage."**  

### Security  and encryption
* Newly created buckets aor **Private**
* Access control using 
1. Bucket policy
2. ACL - individual object
S3 buckets can be configured to  to create access logs  which logs all requests made to S3 bucket.
* controlling access to Amazon S3 resources: 
* Identity and Access Management (IAM) policies,
* bucket policies- With bucket policies, customers can define rules which apply broadly across all requests to their Amazon S3 resources, such as granting write privileges to a subset of Amazon S3 resources. Customers can also restrict access based on an aspect of the request, such as HTTP referrer and IP address. 
*Access Control Lists (ACLs)- With ACLs, customers can grant specific permissions (i.e. READ, WRITE, FULL_CONTROL) to specific users for an individual bucket or object.
* Query String Authentication:With Query String Authentication, customers can create a URL to an Amazon S3 object which is only valid for a limited time 
*

* **Encryption** - TLS/SSL(HTTPS)
* AT Rest
1. Server  side encryption  - S3 managed keys  - SSE-S3
2.  AWS Key manage,ent  Service, managed keys - SSE - KMS
3. SSE with customer provded keys - SSE - C
Client side encryption 
encrypt data using SSE-S3, SSE-C, SSE-KMS, or a client library such as the Amazon S3 Encryption Client. 

An Amazon VPC Endpoint for Amazon S3 is a logical entity within a VPC that allows connectivity only to S3. The VPC Endpoint routes requests to S3 and routes responses back to the VPC.  
### UI of a S3 bucket:  
* Overview - 
* Properties - versioning, server access logging, Static website hosting, object level logging, default encryption
(adv settings - Tags, transfer acceleration, events, requestor pays)
* Permission - Public access settings, ACL, Bucket policy, CORS configuration
* Management - Lifecycle,replication, Analytics, Metrics, inventory

### Bucket characteristics:
* When we create a bucket - objects and buckets are not public
* To make public:(****Block public access settings can be applied on account level as well****)

Edit Public access settings
Uncheck Manage public ACLs
Uncheck Manage Public Bucket policy

Once file gets uploaded, go to actions > make public

# SNOWBALL  
Snowball
Snowball edge
Snowmobile

Snowball is Petabyte scale data transport solution that uses secure appliances to transfer large amount of data into and out of AWS.80 TB all regions
Snowball edge- storage + compute - 100 TB - can cluster togather to form a local storage tier  for  large local datasets or to support local workloads in remote or offline locations
Snowmobile - Exabyte data transfer used to move an extremely large amount of data into AWS
100 PB per snowmobile - video library, image repo, or complete data center.


**Your IAM policies bump up against the size limit (up to 2 kb for users, 5 kb for groups, and 10 kb for roles). S3 supports bucket policies of up 20 kb.**

Cached volumes can range from 1 GiB to 32 TiB in size and must be rounded to the nearest GiB. Each gateway configured for cached volumes can support up to 32 volumes for a total maximum storage volume of 1,024 TiB (1 PiB). 

Static website hosting URL - http://name.s3-website-us-east-1.amazonawn.com
We can use S3 to host statis websites(movie preview for example)
### Transfer acceleration  
http://name.s3-acceleration.amazonaws.com

***

### S3

Amazon S3 provides a number of encryption mechanisms to secure and protect your data when at rest, giving you the flexibility to select the most appropriate way of managing your keys.
These include:

Server-Side encryption with S3 managed keys (SSE-S3)
Server-Side encryption with KMS Managed keys (SSE-KMS)
Server-Side encryption with customer managed keys (SSE-C)
Client-Side encryption with customer managed keys (CSE-C)
Client-Side encryption with KMS Managed keys (CSE-KMS)


S3 Bucket Policies allow you to set conditions with the Policy, for example allowing specific IP subnets to access the Bucket and perhaps restricting a specific IP address. 

An explicit deny within the policy will always take precedence over an ‘allow’. Access of least privilege will always over-rule where conflicts between policies exist. 

granting access to specific objects through the use of Access Control Lists (ACLs), allowing a more finely grained access approach than a Bucket Policy. 



This will generate an additional line for a new Grantee. The Grantee options are as follows:
o Everyone – This will allow access to this object by anyone, and that doesn’t just mean any AWS users, but anyone with access to the Internet
o Authenticated AWS Users – This option will only allow IAM users or other AWS Accounts to access the object via a signed request
o Log Delivery – This allows logs to be written to the Bucket when it is being used to store server access logs
o Me – This relates to your current IAM AWS User Account


To ensure that no-one can access your Origin Bucket unless they are going via your CDN then you can create an Origin Access Identity (OAI) and associate that with your CloudFront Distribution. 





***

Amazon Macie is an AI-powered security service that helps you prevent data loss by automatically discovering, classifying, and protecting sensitive data stored in Amazon S3. Amazon Macie uses machine learning to recognize sensitive data such as personally identifiable information (PII) or intellectual property, assigns a business value, and provides visibility into where this data is stored and how it is being used in your organization. Amazon Macie continuously monitors data access activity for anomalies and delivers alerts when it detects risk of unauthorized access or inadvertent data leaks.  

Amazon Athena is an interactive query service that makes it easy to analyze data in Amazon S3 using standard SQL queries. Athena is serverless, so there is no infrastructure to setup or manage, and you can start analyzing data immediately. You don’t even need to load your data into Athena, it works directly with data stored in any S3 storage class. To get started, just log into the Athena Management Console, define your schema, and start querying. Amazon Athena uses Presto with full standard SQL support and works with a variety of standard data formats, including CSV, JSON, ORC, Apache Parquet and Avro. 

Amazon Redshift Spectrum is a feature of Amazon Redshift that enables you to run queries against exabytes of unstructured data in Amazon S3 with no loading or ETL required. When you issue a query, it goes to the Amazon Redshift SQL endpoint, which generates and optimizes a query plan. Amazon Redshift determines what data is local and what is in Amazon S3, generates a plan to minimize the amount of Amazon S3 data that needs to be read, requests Redshift Spectrum workers out of a shared resource pool to read and process data from Amazon S3.

Amazon S3 Object Lock is a new Amazon S3 feature that blocks object version deletion during a customer-defined retention period so that you can enforce retention policies as an added layer of data protection or for regulatory compliance. 



