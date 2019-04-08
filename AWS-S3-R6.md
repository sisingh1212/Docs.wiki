# S3 Simple storage service   
***

S3 access logging both source and target bucket same rgion same account 
***
***
Secure , durable, highly scalable object storage.  
Simple web service to retrieve any amount of data from anywhere in the world.  
S3  is a global resource, **not dependent on regions ** 

****S3 Storage Classes can be configured at the object level**** and a single bucket can contain objects stored across S3 Standard, S3 Intelligent-Tiering, S3 Standard-IA, and S3 One Zone-IA  
* Object storage - you save data files, pdfs , media files, **cant install oS, applications, DBs**  
* Block storage - allows you to format the block and then partition it with the file system of your choice.
***
If an instance is not able to connect to S3 even if all settings are correct, u need to specify the region explicitely(if instance region is not us-east-1)
***
### Basics:
* S3 object based -  allows uploading files
* Files can be from **0 Bytes to 5 TB**
Individual Amazon S3 objects can range in size from a minimum of 0 bytes to a maximum of 5 terabytes. The largest object that can be uploaded in a single PUT is 5 gigabytes. For objects larger than 100 megabytes, customers should consider using the **Multipart Upload capability**.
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
*  data with **unknown access patterns** or **changing access patterns** that are difficult to learn.
* The S3 Intelligent-Tiering storage class is designed to optimize costs by automatically moving data to the most cost-effective access tier, **without performance impact or operational overhead**. 
* It works by storing objects in two access tiers: **one tier that is optimized for frequent access** and another **lower-cost tier that is optimized for infrequent access**. 
*  For a small **monthly monitoring and automation fee per object**, Amazon S3 monitors access patterns of the objects in S3 Intelligent-Tiering, and moves the ones that have not been accessed for 30 consecutive days to the infrequent access tier. If an object in the infrequent access tier is accessed, it is automatically moved back to the frequent access tier. 
* S3 Intelligent-Tiering has no minimum billable object size, **but objects smaller than 128KB are not eligible for auto-tiering** and will always be stored at the frequent access tier rate.

### S3 IA
* Data which is **accessed infrequnetly** but required **rapid access** when needed.
* Low per GB storage price and retrieval fee
* S3 Standard-IA ideal for **long-term storage, backups, and as a data store for disaster recovery files**. 
* S3 Standard-IA is designed for larger objects and has a **minimum object storage charge of 128KB**. Objects smaller than 128KB in size will incur storage charges as if the object were 128KB.

### S3 IA One zone
*  Data which is accessed infrequently but required rapid access when needed.
* S3 One Zone-IA stores data in a single AZ and costs 20% less than S3 Standard-IA. 
* S3 One Zone-IA is ideal for customers who want a lower-cost option for infrequently accessed data but ****do not require the availability and resilience of S3 Standard or S3 Standard-IA****. 
*  good choice for storing **secondary backup copies of on-premises data** or easily **re-creatable data.** 
*  also use it as cost-effective storage for data that is **replicated from another AWS Region using S3 Cross-Region Replication.**

* As with S3 Standard-Infrequent Access, **if you delete a S3 One Zone-IA object within 30 days of creating it, you will incur an early delete charge**. For example, if you PUT an object and then delete it 10 days later, you are still charged for 30 days of storage.

**S3 Restore Speed Upgrade** is an override of an in-progress restore to a faster restore tier if access to the data becomes urgent.&nbsp; You can use S3 Restore Speed Upgrade by issuing another restore request to the same object with a new “tier” job parameter. When issuing an S3 Restore Speed Upgrade, you must choose a faster restore speed than the in-progress restore. 


### Data consistency model for S3
* Read after write consistency for PUTS of new objects(**RAW PUT NEW**)
* Eventual consistency for overwrite PUTs and Deletes( can take some time to propagate)(**ECOPD**)

### S3 is simple key-value store
* S3 is object based.Objects consists of the following:
* Key - name of object
* Value - Data( bytes)
* Version Id(important for versioning)
* Metadata( data about data)
* Subresources
1. ACLs
2. Torrent

![SSE](https://github.com/sisingh1212/Docs/blob/master/SSE.JPG)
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
* Buckets **must be** Two regions , can be of same or doffferent account  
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

Controlling access to Amazon S3 resources: 
* **Identity and Access Management** (IAM) policies,
* **bucket policies**- With bucket policies, customers can define rules which apply broadly across all requests to their Amazon S3 resources, such as granting write privileges to a subset of Amazon S3 resources. Customers can also restrict access based on an aspect of the request, such as HTTP referrer and IP address.   
* **Access Control Lists (ACLs)**- With ACLs, customers can grant specific permissions (i.e. READ, WRITE, FULL_CONTROL) to specific users for an individual bucket or object.
* **Query String Authentication**: With Query String Authentication, customers can create a URL to an Amazon S3 object which is only valid for a limited time 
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
* To make public:(****Block public access settings can be applied on account level as well****). 

All objects and buckets by default are private. **The presigned URLs are useful** if you want your user/customer to be able to upload a specific object to your bucket, but you don't require them to have AWS security credentials or permissions.   default expiry is 1 hour
Edit Public access settings
Uncheck Manage public ACLs
Uncheck Manage Public Bucket policy

Once file gets uploaded, go to actions > make public

# SNOWBALL  
Snowball
Snowball edge
Snowmobile

Snowball is Petabyte scale data transport solution that uses secure appliances to transfer large amount of data into and out of AWS.80 TB all regions.   
Snowball edge- storage + compute - 100 TB - can cluster togather to form a local storage tier  for  large local datasets or to support local workloads in remote or offline locations.   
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
There are three major costs associated with S3:

Storage cost: charged per GB / month. ~ $0.03 / GB / month, charged hourly
API cost for operation of files: ~$0.005 / 10000 read requests, write requests are 10 times more expensive
Data transfer outside of AWS region: ~$0.02 / GB to different AWS region, ~$0.06 / GB to the internet.


***

Amazon Macie is an AI-powered security service that helps you prevent data loss by automatically discovering, classifying, and protecting sensitive data stored in Amazon S3. Amazon Macie uses machine learning to recognize sensitive data such as personally identifiable information (PII) or intellectual property, assigns a business value, and provides visibility into where this data is stored and how it is being used in your organization. Amazon Macie continuously monitors data access activity for anomalies and delivers alerts when it detects risk of unauthorized access or inadvertent data leaks.  

Amazon Athena is an **interactive query service** that makes it **easy to analyze data in Amazon S3** using **standard SQL queries**. Athena is serverless, so there is no infrastructure to setup or manage, and you can start analyzing data immediately. You don’t even need to load your data into Athena, it works directly with data stored in any S3 storage class. To get started, just log into the Athena Management Console, define your schema, and start querying. Amazon Athena uses Presto with full standard SQL support and works with a variety of standard data formats, including CSV, JSON, ORC, Apache Parquet and Avro. 

Amazon Redshift Spectrum is a feature of Amazon Redshift that enables you to **run queries against exabytes of unstructured data** in Amazon S3 with no loading or ETL required. When you issue a query, it goes to the Amazon Redshift SQL endpoint, which generates and optimizes a query plan. Amazon Redshift determines what data is local and what is in Amazon S3, generates a plan to minimize the amount of Amazon S3 data that needs to be read, requests Redshift Spectrum workers out of a shared resource pool to read and process data from Amazon S3.

Amazon S3 Object Lock is a new Amazon S3 feature that blocks object version deletion during a customer-defined retention period so that you can enforce retention policies as an added layer of data protection or for regulatory compliance. 

***

# AWS Storage whitepaper

Managing access in S3


When granting permission, you decide who is getting the permission,  on which AWS S3 resources and what actions  is he/she allowed on those resources


S3 Bucket sub resources:


Lifecycle

Website - Website configuration information in case of static website

Versioning

Policy and acl

CORS - Cross origin resource sharing - Supports configuring your bucket to allow cross-origin requests 
options(Access control request headers) , get put  methods should be allowedorigins
Logging-


S3 object subresources

Acl

Restore



By default all S3 resources are private

Only resource owner can access the resources

Resource owner ==AWS account that creates the resource


AWS account you use to create buckets and objects own the resources

If you create a user in your account, you become parent owner and if the user you create upload  an object parent owner  own the object


A bucket owner can  grant  cross account  permission to another AWS account (or other users in that account) to upload the object s

The AWS account that uploads the object owns the object 

The bucket owner does not have permission on the objects that other account  owns, with following exceptions:


The bucket owner pays the bill, he can deny access to object or delete an object irrespective of who owns it

The bucket owner can archive any objects or restore archived objects regardless of who owns them. Archival refers to the storage class used to store the objects.


ACL - XML

Bucket policy(IAM format is JSON too) - JSON



Amazon S3 evaluates all the relevant access policies, user policies, and resource-based policies (bucket policy, bucket ACL, object ACL)


To perform a specific operation on a resource, an IAM user needs permission from both the parent AWS account to which it belongs and the AWS account that owns the resource.If the requester is an IAM user, Amazon S3 must determine if the parent AWS account to which the user belongs has granted the user necessary permission to perform the operation. In addition, if the request is for a bucket operation, such as a request to list the bucket content, Amazon S3 must verify that the bucket owner has granted permission for the requester to perform the operation.



* If the request is for an operation on an object that the bucket owner does not own, in addition to making sure the requester has permissions from the object owner, Amazon S3 must also check the bucket policy to ensure the bucket owner has not set explicit deny on the object.  
Note
A bucket owner (who pays the bill) can explicitly deny access to objects in the bucket regardless of who owns it. The bucket owner can also delete any object in the bucket  

A user must have permission from the parent account to perform the operation.  

This step applies only if the request is made by a user in an AWS account. If the request is made using root credentials of an AWS account, Amazon S3 skips this step.  




**Bucket context** – In the bucket context, Amazon S3 evaluates policies owned by the AWS account that owns the bucket.
If the request is for a bucket operation, the requester must have permission from the bucket owner. If the request is for an object, Amazon S3 evaluates all the policies owned by the bucket owner to check if the bucket owner has not explicitly denied access to the object. If there is an explicit deny set, Amazon S3 does not authorize the request.  

**Object context** – If the request is for an object, Amazon S3 evaluates the subset of policies owned by the object owner.
* https://docs.aws.amazon.com/AmazonS3/latest/dev/access-control-auth-workflow-bucket-operation.html
* https://docs.aws.amazon.com/AmazonS3/latest/dev/access-control-auth-workflow-object-operation.html
  
**User context** – If the requester is an IAM user, the user must have permission from the parent AWS account to which it belongs. In this step, Amazon S3 evaluates a subset of policies owned by the parent account (also referred as the context authority). This subset of policies includes the user policy that the parent attaches to the user. If the parent also owns the resource in the request (bucket, object), Amazon S3 evaluates the corresponding resource policies (bucket policy, bucket ACL, and object ACL) at the same time.
    Note
    If the parent AWS account owns the resource (bucket or object), it can grant resource permissions to its IAM user by using either the user policy or the resource policy.

**Bucket context** – In this context, Amazon S3 evaluates policies owned by the AWS account that owns the bucket.
    If the AWS account that owns the object in the request is not same as the bucket owner, in the bucket context Amazon S3 checks the policies if the bucket owner has explicitly denied access to the object. If there is an explicit deny set on the object, Amazon S3 does not authorize the request.
    Object context – The requester must have permissions from the object owner to perform a specific object operation. In this step, Amazon S3 evaluates the object ACL.
    Note
    If bucket and object owners are the same, access to the object can be granted in the bucket policy, which is evaluated at the bucket context. If the owners are different, the object owners must use an object ACL to grant permissions. If the AWS account that owns the object is also the parent account to which the IAM user belongs, it can configure object permissions in a user policy, which is evaluated at the user context. 

Account A can also directly grant a user in Account B permissions using a bucket policy. But the user will still need permission from the parent account, Account B, to which the user belongs, even if Account B does not have permissions from Account A. As long as the user has permission from both the resource owner and the parent account, the user will be able to access the resource.

***

Amazon EFS supports **highly parallelized workloads** and is designed to meet the performance needs of **big data and analytics, media processing, content management, web serving, and home directories**.   

EFS - There are two different performance modes available for Amazon EFS: **General Purpose and Max I/O**.  

**General Purpose performance mode** is the default mode and is appropriate for most file systems.

If overall Amazon EFS workload will exceed 7,000 file operations per second per file system, we recommend the files system use Max I/O performance mode. 
    

Amazon EFS is optimized to **burst at high-throughput levels for short periods of time**
There are three levels of access control to consider when planning your EFS file system security: 
IAM permissions for API calls;  
security groups for EC2 instances and mount targets;   
and Network File System-level users, groups, and permissions.
only pay for the amount of storage you put into your file system.There are no charges for bandwidth or requests, 

***
### S3
Amazon S3 provides a number of encryption mechanisms to secure and protect your data when at rest, giving you the flexibility to select the most appropriate way of managing your keys. These include:
1. Server-Side encryption with S3 managed keys (SSE-S3)
2. Server-Side encryption with KMS Managed keys (SSE-KMS)
3. Server-Side encryption with customer managed keys (SSE-C)
4. Client-Side encryption with customer managed keys (CSE-C)
5. Client-Side encryption with KMS Managed keys (CSE-KMS)

S3 Bucket Policies allow you to set conditions with the Policy, for example allowing specific IP subnets to access the Bucket and perhaps restricting a specific IP address. 
An explicit deny within the policy will always take precedence over an ‘allow’. Access of least privilege will always over-rule where conflicts between policies exist. 
granting access to specific objects through the use of Access Control Lists (ACLs), allowing a more finely grained access approach than a Bucket Policy. 

### ACLS permissions(if you want to to have fine grained control on a bucket use ACLs)  
* This will generate an additional line for a new Grantee. The Grantee options are as follows:   
**Everyone** – This will allow access to this object by anyone, and that doesn’t just mean any AWS users, but anyone with access to the Internet .  
* **Authenticated AWS Users** – This option will only allow IAM users or other AWS Accounts to access the object via a signed request   
* **Log Delivery** – This allows logs to be written to the Bucket when it is being used to store server access logs

 o Me – This relates to your current IAM AWS User Account

To ensure that no-one can access your Origin Bucket unless they are going via your CDN then you can create an Origin Access Identity (OAI) and associate that with your CloudFront Distribution. 


*************************************************************


***

Here are some common use cases of S3:

At a very basic level, S3 can be a host for a company’s documents and files and mapped as a file server. These files can be encrypted with Amazon Key Management Service (KMS) keys.
S3 can be be used to host a static website’s contents. Its contents can be cached using CloudFront content delivery network.
S3 is a popular choice for storing log files. This includes:
Log files from native AWS services like CloudTrail, Lambda or CloudWatch
Log files from application and third-party tools
It’s used as a backup service by some AWS services to store snapshots, or database backups.
It can be used a source or destination for data movement. For example, Amazon Redshift can import from and export data to S3. Amazon Elastic MapReduce can use S3 as EMR File System (EMRFS). Other use cases can include S3 as part of an enterprise data lake.
Particular types of data stored in S3 can be directly queried from analytics applications like Amazon Athena with Structured Query Language (SQL).

***

Bucket and Object S3
https://docs.aws.amazon.com/AmazonS3/latest/dev/access-control-auth-workflow-bucket-operation.html

https://www.trek10.com/blog/aws-s3-permissions/


all Amazon S3 resources—buckets, objects, and related subresources (for example, lifecycleconfiguration and website configuration)—are private  
Only resource owner, the AWS account that created it  can access the resource.  
Resource owner can optionally grant permissions  to  others by writing an access policy  

Access policies:(who has access to what). 
**Resource based policy**  - Access policy you attach with your resources (Bucket and object )  
**User policies** - Access policy you attach to your user accounts

**Bucket sub resources** - Lifecycle, website, versioning,  logging , CORS, policy and acls  
**Object subresources** - acls, restore(restore from Glacier)

Scenario 1:Resources owner creates one user and one bucket, now if the newly created user creates one object in the bucket the object belongs to Resources owner
Scenario 2: Bucket owner can grant cross account permission to another user to upload an object. The account that creates the object is the owner of the object and the Resource owner is not the owner of the object; however the resource owner can:
1. Deny or delete the object 
2. Archive or restore the object



ACL - Each bucket and object has a ACL associated with it. An ACL is a list of grants  identifying grantee and  permission granted.
Use ACls to provide read write  permissions to other AWS account - S3-specific XML schema


Both bucket and object ACLs use the same XML schema.



Bucket policy -  to grant other AWS account or IAM users access to bucket and objects in it . Objects permissions apply to he object that the bucket owner creates
Bucket policies supplement and in some cases replace ACLs based policies

Bucket policy JSON file

User polices - You can use  AIM  to manage access to  amazon S3 resources. **IAM can be used to create user, groups and roles and attaching access policies to them granting them access to AWS resources**

You **cannot grant anonymous permissions** in an IAM user policy, because the policy is attached to a **IAM AWS Account user**. 
To perform a specific operation on a resource, an IAM user needs permission from both the parent AWS account to which it belongs and the AWS account that owns the resource.
An object ACL is the only way to manage access to objects not owned by the bucket owner

***
https://cloudacademy.com/blog/amazon-s3-security-master-bucket-polices-acls/
Bucket policy

VS SEPARC

**Policies can implement very complex rules and permissions**, **ACLs are simplistic**(they have ALLOW(ACLs only allow) but no DENY). 

you implement both ACLs and policies. The end permission set will be the **least privilege union of both**.


When a bucket policy is applied the permissions assigned apply to all objects within the Bucket.
Again similarly to IAM Policies, S3 Bucket Policies allow you to set conditions with the Policy, for example allowing specific IP subnets to access the Bucket and perhaps restricting a specific IP address. The example below shows how to implement such conditions.

{“id””fffff,  
“version”:”67656776”,   
“statement”:[  
{  
“Sid”:7657657678,  
“Effect”:”Allow”  
“Action”:[  
“S3:DeleteObject”,  
“S3:PutObjdt”  
],  
“Principal” :”*”,  
Resource:”arn:aws:s3:::cloud-academy”  
Condition:{  
{“IPadress”:”18.11.22.11”},  
{“NotIP address:”12.12.11.22””}  
}
]
}


* This will generate an additional line for a new Grantee. The Grantee options are as follows: o Everyone – This will allow access to this object by anyone, and that doesn’t just mean any AWS users, but anyone with access to the Internet o Authenticated AWS Users – This option will only allow IAM users or other AWS Accounts to access the object via a signed request o Log Delivery – This allows logs to be written to the Bucket when it is being used to store server access logs o Me – This relates to your current IAM AWS User Account
* Select the appropriate Grantee and apply the permissions required using the tick boxes and then click ‘Save’
* Your Bucket ACL has now been updated


 You will notice that even with the appropriate permissions, an IAM user will not be able to navigate to an S3 object URL because clicking the URL does not apply the IAM user’s permissions. The user could, of course, download an object through the GUI or an access key and the API. For an S3 URL to provide access to a user, a pre-signed URL must be generated with the CLI (or an SDK), or the object must be made public.

Bucket policies allow users to easily grant cross-account access without having to create roles using the “Principal” IAM element. 

User-based policies are frequently used to control access within the AWS ecosystem.
Staying true to the ideology of least privilege, access is only granted if no explicit deny exists and an explicit allow exists.

g IAM policies is probably the best way to go for managing permissions for authenticated users. If non-authenticated users need access you can then manage this using a bucket policy.


Use IAM policies if:
* You need to control access to AWS services other than S3. IAM policies will be easier to manage since you can centrally manage all of your permissions in IAM, instead of spreading them between IAM and S3.
*  You have numerous S3 buckets each with different permissions requirements. IAM policies will be easier to manage since you don’t have to define a large number of S3 bucket policies and can instead rely on fewer, more detailed IAM policies.
* You prefer to keep access control policies in the IAM environment.
Use S3 bucket policies if:
* You want a simple way to grant cross-account access to your S3 environment, without using IAM roles.
* Your IAM policies bump up against the size limit (up to 2 kb for users, 5 kb for groups, and 10 kb for roles). S3 supports bucket policies of up 20 kb.
* You prefer to keep access control policies in the S3 environment.
If you’re still unsure of which to use, consider which audit question is most important to you:
* If you’re more interested in “What can this user do in AWS?” then IAM policies are probably the way to go. You can easily answer this by looking up an IAM user and then examining their IAM policies to see what rights they have.
* If you’re more interested in “Who can access this S3 bucket?” then S3 bucket policies will likely suit you better. You can easily answer this by looking up a bucket and examining the bucket policy.

***
### Glacier:
Glacier supports the following basic archive operations: upload, download, and delete. Downloading an archive is an asynchronous operation.

You can replicate data objects, buckets from one regios to another regions, across accounts any storage class 

Glacier - https://www.youtube.com/watch?v=rHeTn9pHNKo  second part



‘



