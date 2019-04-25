blogs are rich in information:  
* https://cloudacademy.com/blog/page/4/  
* acloudguru blogs   
* https://acloud.guru/forums/aws-certified-solutions-architect-associate/discussion/-KSDNs4nfg5ikp6yBN9l/exam_feedback  
* jayendra patil blog - http://jayendrapatil.com/aws-storage-gateway  

***
___I passed the exam a week ago. I just want to mention that there were a lot of questions on these topics: DynamoDB, Lambda, S3 and STS. I was surprised by how many out of the 65 questions were on those mentioned topics. To prepare for the exam, I took the following courses in Udemy: (1) acloud guru csaa course (2) Jon Bonso practice tests - I got his sampler version for free and because the sampler was good, I bought the full version with 6 sets of practice tests. Ryan's videos and Jon Bonso's practice tests were my two main resources and the reasons why I passed the exam on my first try. I also read a lot of whitepapers and watched Youtube videos. The Jon Bonso practice tests helped me a lot in terms of simulating the exam environment. My suggestion is for everyone to do a lot of readings and practice tests. Good luck!http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EBSEncryption.html___
***
### Subnet size and AWS subnect max and mini
/32 subnet is valid - generally yes but **in AWS there are 5 IPs reserved in any subnet by default** so you can not create a subnet less then /28 https://aws.amazon.com/vpc/faqs/   

Q. Is there a limit on how large or small a subnet can be?   
* The minimum size of a subnet is a /28 (or 14 IP addresses.) for IPv4. 
* **Subnets cannot be larger than the VPC** in which they are created. 
* For IPv6, the subnet size is fixed to be a /64. Only one IPv6 CIDR block can be allocated to a subnet.
* The allowed block size is between a **/28 netmask** and **/16 netmask**.

https://vceguide.com/which-of-the-following-are-use-cases-for-amazon-dynamodb/

**b/c while snapshot of an AWS EBS is taking place, that data is still accessible**
***

###  DATA AT REST ENCRYPTION

**Org policy** or **industry or govt resolution** requires to **encrypt data at rest** 

completely automated AWS encryption solutions to manual, client-side options.
S3 uses a concept called envelope encryption to protect data at rest. 
Components for encryption:

1. Data to encrypt
2. Method to encrypt using encryption algorithm
3. Encryption keys to be used


* You control  the encryption method and entire KMI  
* You control encryption method and AWS controls the KMI  
* AWS controls KKMI as well as encryption method  

S3:

1. Server side encryption- Set API flag or set a flag in AWS management console(permissions default encryption) to have all data encrypted when they are stored in bucket
    1. Each object is encrypted with unique data key and each data key is encrypted using  periodically rotated master key  by Amazon S3
    2. Uses 256-bit Advanced Encryption Standard (AES) keys for both object and master keys


By default, the Amazon S3 console, the AWS CLI version 1.11.108 and later, and all AWS SDKs released after May 2016 use **Signature Version 4 signed requests** sent to Amazon S3 over an SSL connection.  


2. SSE using customer provided keys : Use customer provided encrypted key to encamp the data, after encryption the data key is destroyed  
3. SSE using KMS - Define AWS KMS Master key to  encrypt unique object key (date key)  that will ultimately encrypt your object 
    1. When object is uploaded a request is sent to KMS to create object key
    2. KMS generates the object key and encrypt it with master key you specified earlier
    3. KMS returns encrypted object key and plain text object key  to Amazon S3
    4. S3 encrypts your object with plaintext object key, and stored the  encrypted object with object key (deletes the plain text object key in the process.
4. SSE KMS decryption process:
    1. To retrieve the encrypted object:
        1. S3 sends encrypted object key to KMS 
        2. LMS decrypted the encrypted object key using Master key  and retunes plaintext object key
        3. With plaintext object key , S3 decrypts the encrypted object  
EBS:

Choose to encrypt using KMS Master key  which will encrypt unique volume key  and will ultimately encrypt the EBS volume

1. EC2 sends authenticated request to AWS KMS to create a  volume key.
2. AWS KMS generates a volume key encrypts it with KMS Master key and send the encrypted volume key and plaintext volume key to EC2
3. Plaintext volume key is stored in  memory to encrypt and decrepit  all data going in and out of attached EBS volume.

Amazon Glacier:
Before writing to disk,  data is always automatically encrypted using AES-256 

AWS Storage Gateway:
Transfers your data using SSL and stores data encrypted at rest
In S3 or Glacier using their respective server side encryption scheme

Amazon EMR :

**S3DistCp  is amazon EMR feature** that moves large amount of data from S3 to HDFS and vice-versa as well as between S3 buckets
S3DistCp supports the ability to request S3 to use SSE  when it writes data to S3 bucket


https://d1.awsstatic.com/whitepapers/AWS_Securing_Data_at_Rest_with_Encryption.pdf
https://aws.amazon.com/security/security-resources/

***
User guide

VPC Cloudwatch - Done
ELB - Priority
EC2
S3
Elastic beanstalk - priority
Cloudtrail
Simple AD
SQS
SNS
Opswork
Storage gateway and S3 read - Priority

**************

### Cloudwatch  
Service intended to monitor AWS resources and the applications  you run on AWS.  
Use cloud watch to:
* Collect and track metrics
* Collect and monitor log files
* Set alarms and automatically react to changes in AWS resources

**Instance metadata - http://169.254.169.254/latest/meta-data/**

**********************
TIPS
**********************

**Default NACLs** - all inbound and outbound allowed  
**Défault SG** - allow inbound traffic from instance associated with  default SG, outbound all allowed

You can't delete a default security group. If you try to delete a default security group, you'll get the following error: Client.CannotDelete: the specified group: "sg-51530134" name: "default" cannot be deleted by a user.   


**New NACL** - everything denied  
**New SG** - Allows no inbound and allows all outbound traffic

Security groups are associated with Network interfaces  
Incoming traffic is allowed based on the private IP of the instance  
(No public IP or elastic IP)  

Security groups:
* Allows all inbound traffic from other instances associated with the default security group (the security group specifies itself as a source security group in its inbound rules) 
* Allows all outbound traffic from the instance. 

**Subnet must be associated with NACl and route tables**

** S3 **  

** ACLS are resource based access policies manage access permissions to buckets and objects

A bucket policy is a resource-based AWS Identity and Access Management (IAM) policy

CORS allows client web applications that are loaded in one domain to interact with resources in another domain.

S3 ACLs is a legacy access control mechanism that predates IAM.
Whenever an AWS principal issues a request to S3, the authorization decision depends on the union of all the IAM policies, S3 bucket policies, and S3 ACLs that apply
latency on S3 operations depends on key names since prefix similarities become a bottleneck at more than about 100 requests per second.   

***
ELB
*****
https://aws.amazon.com/elasticloadbalancing/features/#compare  
https://www.sumologic.com/blog/amazon-web-services/monitoring-aws-elb-cloudwatch/  

Best and concise:  
**TCP or UDP** - Network load balancer  
**HTTP/HTTPs** - HTTP and HTTPs  
* ALBs are priced per http request, Classic ELBs are priced by bandwidth consumption.  
* A Classic Load Balancer is used for simple load balancing of traffic across multiple EC2 instances.  
* An Application Load Balancer is more suited for Microservices based architecture or container-based architecture.  
*******
Redshift\EMR  
Redshift and Elastic Map Reduce (EMR). These services are ideal for AWS customers to store large volumes of structured, semi-structured or unstructured data and query them quickly.  

**Redshift** - large volume of structural and relational dataset
This can be an ideal solution for **processing and summarizing** **high-volume sales, clickstream **or other large datasets.  
https://www.sumologic.com/blog/amazon-web-services/migrating-aws-data-warehouses/  
Amazon Elastic MapReduce (EMR) is AWS’ managed Hadoop environment in the cloud.  
***

### EBS Root device volume
  
https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/RootDeviceStorage.html  

When creating an instance from AMI which has encrypted root volume  the resulting instance has encrypted root volume.
We can create  AMI from running instance(backed by EBS storage)   
We can create AMI with encrypted root volume from the following:
1. Copying an EMI with unencrypted root volume to AMI with encrypted root volume.
2. Copying an EMI with encrypted root  volume to AMI with encrypted root volume.
3. Creating an  EMI with encrypted snapshots.  
https://aws.amazon.com/blogs/aws/new-encrypted-ebs-boot-volumes/

**instance store-backed instances do not support the Stop action**  

**If an EBS volume is the root device of an instance, you must stop the instance before you can detach the volume.**  
Other EBS volume , unmount and detach   

Using the console, you can change the DeleteOnTermination attribute when you launch an instance. To change this attribute for a running instance, you must use the command line.


if you are unable to ping your instance, ensure that your **inbound security group rules allow ICMP traffic** for the **Echo Request message** from all sources
f you are unable to issue a ping command from your instance, ensure that your outbound security group rules allow ICMP traffic for the Echo Request message to all destinations, or to the host that you are attempting to ping.
  
### Sanpshots  
* Snapshots can be used to instantiate multiple new volumes, expand the size of a volume, or move volumes across Availability Zones.   
* Snapshots can be copied across regions  
* the size must be equal to or greater than the snapshot size.  

By default, the root device volume for an AMI backed by Amazon EBS is deleted when the instance terminates. To change the default behavior, set the DeleteOnTermination attribute to false using a block device mapping.

**Data on any instance store volumes persists only during the life of the instance.**
***  

** CLOUDFRONT **  
**OAI** - Origin access Identity - restrict access to S3 bucket when content is served via cloudfront
Create an Origin access identity user which will have access to S3 bucket and will  give requested file on request
* CloudFront can access files in the bucket on behalf of users who are requesting your files through CloudFront. 
* Users can't use Amazon S3 URLs to access your files.   

Custom origins include Amazon EC2, Amazon S3 buckets configured as website endpoints, Elastic Load Balancing, and your own HTTP web servers.  

By using CloudFront, we can set up additional access restrictions like **geo-restrictions, signed URLs, and signed cookies** to further constrain access to the content following different criteria.  
use CloudFront to deliver on-demand video or live streaming video using any HTTP origin.
Elemental MediaPackage.

custom origin, you can use **custom headers** to prevent users from bypassing CloudFront and requesting content directly from your origin.  
Viewer Protocol Policy and Origin Protocol Policy ensure that your custom headers are encrypted between the viewer and your origin.
**Field-level encryption** allows you to securely upload user-submitted sensitive information to your web servers. The sensitive information provided by your clients is encrypted at the edge closer to the user and remains encrypted throughout your entire application stack, ensuring that only applications that need the data—and have the credentials to decrypt it—are able to do so.

To use field-level encryption, you configure your CloudFront distribution to specify the set of fields in POST requests that you want to be encrypted, and the public key to use to encrypt them. You can encrypt up to 10 data fields in a request. (You can't encrypt all of the data in a request with field-level encryption; you must specify individual fields to encrypt.)
With custom origin you cant transfer RTMP and private content  

price for CloudFront data transfer is lower than the price for Amazon S3 data transfer.   

you can specify an :
Amazon S3 bucket or 
a MediaStore container,  
a MediaPackage channel,   

or a custom origin:    
such as an Amazon EC2 instance or your own HTTP web server.

***
S3 Bucket
*********

Bucket policies are limited to 20 KB in size.

VIS - Version, id, Statement  SEPARC -  SID, Effect, Priniciapal, Action, zresource, condition - Bucket policy  

By default, you can **create up to 100 buckets in each of your AWS accounts**.

https://docs.aws.amazon.com/general/latest/gr/aws_service_limits.html

**After you have created a bucket, you can't change its Region.**

requests from viewers and forwards them to your Amazon S3 origin:
DGHOPPP
* DELETE 
* GET 
* HEAD 
* OPTIONS 
* PATCH 
* POST 
* PUT 
CloudFront always caches responses to GET and HEAD requests. You can also configure CloudFront to cache responses to OPTIONS requests. CloudFront does not cache responses to requests that use the other methods.

***   
Cloud watch
********
 Amazon CloudWatch **does not aggregate data** across regions. 
Amazon CloudWatch uses Amazon SNS to send email

***
IAM
*******
* Delegate Access Across AWS Accounts Using IAM Roles.
* You share resources from one account to users in different account using cross account access
1. You have two accouters production and developers
1. You have to delegate access to developers account to access production bucket
1. Copy the account Arn 
1. Create a role in production and associate a policy which grants access to dev gap from devs account
1. Go to developers account and all an inline policy(for other account) to developers group allowing  access to prod bucket
1. Once done, login to dev account and switch roles



**************
API Gateway
**************
* Chat applications 
* Real-time dashboards such as stock tickers 
* Real-time alerts and notifications   

latency on S3 operations depends on key names since prefix similarities become a bottleneck at more than about 100 requests per second. 

***
### ELB
********
**USING ELBS with AUTO SCALING GROUP TO HANDLE INCREASED LOAD**
After you attach a load balancer to an existing auto scaling group it automatically registers the instances in the group and  and distributed traffic  incoming traffic to the instances:.  
Attach load balancer:  
Adding > added and >> in - service state  
After load balancer inters In-Service state only ELB can terminate  replace instances  
If connection draining is enabled ELB wait for in - flight requests  complete or for maximum timeout to expire  
Connection draining  not enabled on classic load balancer by default and needs to be enabled  
**ELB sends data about ELB and instances to cloud watch**.  
**Cloudwatch collects performance data of the instances and present it as metrics**  
After you attach a load balancer to your Auto Scaling group, you can **create scaling policies** that use **Elastic Load Balancing metrics** to scale your application automatically.

create a load balancer in the same region as the Auto Scaling group  
When you enable Auto Scaling group metrics, Auto Scaling sends sampled data to CloudWatch every minute.  


use the put-metric-alarm command to update each alarm. 

When you create the launch configuration using the AWS Management Console, on the Configure Details page, select Enable CloudWatch detailed monitoring. Other wise basic monitoring is enabled


If you attached one or more load balancers or target groups to your Auto Scaling group, **the group does not, by default, consider an instance unhealthy and replace **it if it fails the load balancer health checks.
However, **you can optionally configure the Auto Scaling group to use Elastic Load Balancing health checks**


**he EC2 status checks are the default health checks for Amazon EC2 Auto Scaling and do not require any special configuration**. 

When the alarm changes to the ALARM state and remains in that state for a number of periods, it invokes one or more actions. The actions can be a message sent to an Auto Scaling group to change the desired capacity of the group.

https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-add-elb-healthcheck.html
Amazon SNS can deliver notifications as **HTTP or HTTPS POST**, **email** (SMTP, either plaintext or in JSON format), or as a **message posted to an Amazon SQS queue**

***
AWS Config
*********

AWS Config is a service which provides the user with an inventory of AWS Resources in their account and a history of configuration changes to those resources



https://aws.amazon.com/security/security-resources/


***
EC2
*******
For Windows instances, the instance console output displays the last three system event log errors.
https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/terminating-instances.html#Using_ChangingInstanceInitiatedShutdownBehavior

After you attach an Amazon EBS volume to your instance, it is exposed as a block device. You can format the volume with any file system and then mount it. After you make the EBS volume available for use, you can access it in the same ways that you access any other volume. Any data written to this file system is written to the EBS volume and is transparent to applications using the device.

### Instance store   
You can specify the instance store volumes for your instance only when you launch an instance. You can't attach instance store volumes to an instance after you've launched it.


You can specify the instance store volumes for your instance only when you launch an instance.  
You can't attach instance store volumes to an instance after you've launched it.
After you launch an instance, the **instance store volumes are available to the instance**, but you can't access them until they are mounted. 
For Linux instances, the instance type determines which instance store volumes are mounted for you and which are available for you to mount yourself.   
For Windows instances, the EC2Config service mounts the instance store volumes for an instance. The block device driver for the instance assigns the actual volume name when mounting the volume, and the name assigned can be different than the name that Amazon EC2 recommends.
Many **instance store volumes are pre-formatted with the ext3 file system**. SSD-based instance store volumes that support TRIM instruction are not pre-formatted with any file system. However, you can format volumes with the file system of your choice after you launch your instance. For more information, see Instance Store Volume TRIM Support.   
For Windows instances, the EC2Config service reformats the instance store volumes with the NTFS file system.

 If the instance type you choose for your instance supports instance store volumes, you must add them to the block device mapping for the instance when you launch it. After you launch the instance, you must ensure that the instance** store volumes for your instance are formatted and mounted before you can use them**. 
**The root volume of an instance store-backed instance is mounted automatically.**

***
And there are plenty of cases where containers(ECS  fargate) make senses, most notably legacy apps, languages unsupported by Lambda, and long-running processes and in these cases we cannot use Lambda

Fargate: https://www.youtube.com/watch?v=CarajwQKKFs
Fargate is hosting - gives choice against EC2
Fargate - if you just want to configure with just task definition and default networking use fargate, cant exec to container /access underlying host .
Fargate - No classic LB,  NLB and ALB with target groups for IP
Fargate - No windows containers. 

EC2 - good if you need to customize. 

https://www.youtube.com/watch?v=4xqOoRPrnAw
**ECS**
* Scheduling and orchestration
* Has cluster manager and placement engine
***

[Very good]Various connections in AWS Connection Invent link - https://www.youtube.com/watch?v=LNYY3bMSiHM
***
In AWS you can use Cost Explorer to track your spend, and gain insights into exactly
where you spend. Using AWS Budgets, you can send notifications if your usage
or costs are not inline with your forecasts. You can use tagging on resources to
apply business and organization information to your usage and cost; this provides
additional insights to optimization from an organization perspective

***

Glacier:
Glacier provides a console, which you can use to create and delete vaults. However, all other interactions with Glacier require that you use the AWS Command Line Interface (AWS CLI) or write code. 

Amazon Simple Storage Service (Amazon S3) supports lifecycle configuration on an S3 bucket, which enables you to transition objects to the Amazon S3 GLACIER storage class for archival. When you transition Amazon S3 objects to the GLACIER storage class, Amazon S3 internally uses Glacier for durable storage at lower cost. Although the objects are stored in Glacier, they remain Amazon S3 objects that you manage in Amazon S3, and you cannot access them directly through Glacier.

Valuts: Region specific
Within a region valut name should be unique; an aws account can create same name valut in different regions.

Retrieving an archive and vault inventory (list of archives) are asynchronous operations in Glacier in which you first initiate a job, and then download the job output after Glacier completes the job.  

One SNS topic per vault in the notification configuration.  

Glacier provides operations for you to upload and delete archives. You cannot update an existing archive; you must delete the existing archive and upload a new archive. Note that each time you upload an archive, Glacier generates a new archive ID.   

Glacier also provides a console. You can use the console to create and delete vaults. However, all the archive and job operations require you to write code and make requests using either the REST API directly or the AWS SDK wrapper libraries.  

In general, retrieving your data from Glacier is a two-step process:

Initiate a retrieval job.

After the job completes, download the bytes of data.  

A vault is a container for storing archives. You can delete an Amazon S3 Glacier (Glacier) vault only if there are no archives in the vault as of the last inventory that Glacier computed and there have been no writes to the vault since the last inventory.  
***
AWS Step functions:
Build serverless visual workflow  to orchestrate your lambda functions   
Represent flow as JSOn state machine  
Feautures - Sequence, parallel, conditions, timeout, error handling  
Can integrate with EC2, ECS, on prem server and API Gateway   
Max execution time 1 year  

Use cases:
* Order fullfillment
* Data processing
* 

***
Simple workflow service  
* Coordinate work amongst applications  
* Code runs on EC2(not serverless)
* 1 year max runtime  
* activity step ad decision step  
* Human intervention step  
* Order fullfillement from web to warehourse to delivery  
**Step fucntions is recommended to be used for new applications, except:**
* IF you need external siglas to intervene in the process  
* If you need child processes that return values to parent processes  


***
Enable Private DNS - Enable DNS hostname(default VPC/instance its always enabled, for non default new VPC need to enable it explicitely), enable dns support(enabled by default)

If you use custom DNS domain names defined in a private hosted zone in Amazon Route 53, the enableDnsHostnames and enableDnsSupport attributes must be set to true.  


***
SQS FIFo has content based deduplication and grouping(only 1 worker is assigned)
***

***
RDS Read replica - Applications must update the connection string to leverage read replica(3 strings)
***
If an instance is  unhealthy, Autoscaling terminates the instance and launches a new instance; however, if ELB is also in the architecture- Auto scaling ensure sooth deregistering of instance , before terminating it (followed by launching of new instance).

If connection draiing is enabled - ELB will wait for connections to drain out before making it Out Of service 
***
NLB:If you have instances in a peered VPC/on premise , you must register them with your load balancer by IP address, not by instance ID

For auto scaling grp need instance ID

***
Amazon RDS also supports encrypting an **Oracle or SQL Server** DB instance with **Transparent Data Encryption (TDE)**. TDE can be used with encryption at rest, although using TDE and encryption at rest simultaneously might slightly affect the performance of your database. You must manage different keys for each encryption method. 

To manage the keys used for encrypting and decrypting your Amazon RDS resources, you use the AWS Key Management Service (AWS KMS).   

A Read Replica of an Amazon RDS encrypted instance is also encrypted using the same key as the master instance when both are in the same region. If the master and Read Replica are in different regions, you encrypt using the encryption key for that region.   

You can only enable encryption for an Amazon RDS DB instance when you create it, not after the DB instance is created.

However, because you can encrypt a copy of an unencrypted DB snapshot, you can effectively add encryption to an unencrypted DB instance. That is, you can create a snapshot of your DB instance, and then create an encrypted copy of that snapshot. You can then restore a DB instance from the encrypted snapshot, and thus you have an encrypted copy of your original DB instance.   

To copy an encrypted snapshot from one region to another, you must specify the KMS key identifier of the destination region.    
***
The difference between fault tolerance and high availability is that a **fault tolerant environment has no service interruption** but a **significantly higher cost**, while a **highly available environment** has a **minimal service interruption**. Many sites are willing to absorb a small amount of downtime with high availability rather than pay the much higher cost of providing fault tolerance.
***
Because CloudWatch Logs has an event size limitation of 256 KB, 
***
Alias record:
1. Cloudfront - name of alias record must be same to name of cloud front alernate domain name
2. S3 bucket - name of alias record must be same as name of S3 bucket (should be configure as statis website hosting bucket )  

Create an alias resource record set. With an alias resource record set, you don't pay for Route 53 queries.   

***
ECS COntainer agent disconnected:
Networking issues between agent and ECS  
Host issues or docker daemon not running
Lacks IAM permission to connect to ECS endpoint  
***
ECS log collector - docker logs + ECS container agent logs
***
Reserved - POP -IT T2 -   
Modify - NISA - Networking, instance size, AZ  
Convertible - F-OS-t- Family, OS(platform), Tenancy  
***
Sharing is only in one region, if you want to share in other regio , first copy the AMI in another region.
You **cannot directly** share an AMI that contains a snapshot of an **encrypted volume**. You can share your **encrypted snapshots** with other AWS accounts. This enables the other account to copy the snapshots to other regions, re-encrypt the snapshots, and create AMIs using the encrypted snapshots.  

Encrypted or product id AMIs - If an AMI has a product code, or contains a snapshot of an encrypted volume, you can't make it public. You must share the AMI with only specific AWS accounts.  

Copying a source AMI results in an identical but distinct target AMI with its own unique identifier. In the case of an Amazon EBS-backed AMI, each of its backing snapshots is, by default, copied to an identical but distinct target snapshot. (The one exception is when you choose to encrypt the snapshot.) You can change or deregister the source AMI with no effect on the target AMI. The reverse is also true.

There are no charges for copying an AMI. However, standard storage and data transfer rates apply.

AWS does not copy **launch permissions**, **user-defined tags**, or **Amazon S3 bucket permissions** from the source AMI to the new AMI. After the copy operation is complete, you can apply launch permissions, user-defined tags, and Amazon S3 bucket permissions to the new AMI.  

### Copying  AMI: - The owner must have  given read permission on the storage  that backs the AMI 

Copying encrypted AMI - Cant copy encrypted AMI, instead if  underlying snapshot and encrypted keys are shared , u can  copy the snapshot while  re-encryting the snapshot with yr own key , u can later register it with your own AMMI

Copying AMIs with billing product - Cant copy like normal APIs- you have to Launch EC2 instance in your account  using shared AMI create AMI form this instance 
***
**Amazon S3 default encryption**   
When you use **server-side encryption**, Amazon **S3 encrypts an object before saving it to disk** in its data centers and **decrypts it when you download the objects**. For more information about protecting data using server-side encryption and encryption key management   
(earlier we used to have bucket policy in place to reject any storage request which does not have aencyption inforamtion)
***
Kinesis:
**ProvisionedThroughputExceeded Exceptions**
• Happens when sending more data (exceeding MB/s or TPS for any shard)
• Make sure you don’t have a hot shard (such as your partition key is bad and too
much data goes to that partition)

• Solution:
• Retries with backoff
• Increase shards (scaling)
• Ensure your partition key is a good one
***
Section 16 udemy
