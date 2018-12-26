# Kinesis
### Makes it easy to load and analyse streaming data, and also providing the ability for you to build your own custom applications for your business needs

### Kinesis Stream 
- default 24 hours can be stored 7 days - stored in shards, sent to EC2 instances(data consumers)- sharrds into agragatin/algorithm sent to store.



### Kinesis firehose- 
Analytics is optional.no data retentions - either analysed or sent to S3 then to redshift.

### Kinesis analytics - SQL to stream and firehouse and store in S3, Redshift etc
***

***

### Athena

Some Amazon services are integrated with CloudTrail but do not log directly to the CloudTrail API activity history. I recently bumped into two such services: Amazon Key Management Service (KMS) and Simple Notification Services (SNS).

Amazon Athena is an interactive query service that allows you to issue standard SQL commands to analyze data on S3. As implied within the SQL name itself, the data must be structured. It requires a defined schema. Fortunately, Amazon has a defined schema for CloudTrail logs that are stored in S3.



********************************************

### Kinesis firehose

Amazon Kinesis Firehose is simple to use, and the process of analyzing massive volumes of streaming data requires only five easy steps:

Capture and submit streaming data to Amazon Kinesis Firehose.
Amazon Kinesis Firehose loads streaming data to Amazon S3.
Analyze streaming data using any BI tools of your choice.
???
Profit!
 Amazon Kinesis Firehose synchronously replicates data across three facilities in an AWS Region, providing high availability and durability for the data as it is transported to various destinations.



Delivery Stream: Users submit the data to Amazon Kinesis Firehose by creating a Delivery Stream.

Records: A Record is the data that user submits to the delivery stream. Record can be up to 1000KB each.

Data Producers: In Amazon Kinesis parlance, producers are the entities those generate streaming data. A web server can be a producer that emits log data, or a twitter stream, which submits data about a particular trend etc. The producer list can go to anything that fits your requirement such as click stream, a log shipper like Logstash and so on.

Buffer Size and Buffer Interval: Amazon Kinesis Firehose buffers incoming streaming data to a certain size or for a certain period of time before delivering to destinations. Buffer Size is in MBs and Buffer Interval is in seconds.  Amazon Kinesis Firehose buffers incoming data before delivering it to your S3 bucket. You can configure buffer size (1 to 128 MBs) or buffer interval (60 to 900 seconds), and the one the condition is satisfied the system triggers the data delivery to your S3 bucket. In circumstances where data delivery to destination is falling behind data writing to delivery stream, Firehose raises buffer size dynamically to catch up and make sure that all data is delivered to the destination.

Amazon Kinesis Agents: Amazon Kinesis Agent is a pre-built Java application for the linux-based servers (only Amazon and RHEL the time writing this blog), that monitors files such as log files and continuously collect and send data to your delivery stream.



Amazon Kinesis makes it easy to collect, process, and analyze real-time, streaming data so you can get timely insights and react quickly to new information. 



***

### Trusted advisor
* An online resource to reduce cost, increase performance and improve security by optimizing  your AWS environment
* real time guidance to help you provision your resources following AWS best practices.
* AWS Trusted Advisor analyzes your AWS environment and provides best practice recommendations in five categories:
1. Cost optimization
1. Performance
1. Security
1. Fault tolerance
1. Service limits

Available to all AWS users:
****Security****
S3 Bucket Permissions, 
Security Groups - Specific Ports Unrestricted, 
IAM Use 
MFA on Root Account
EBS Public Snapshots
RDS Public Snapshots
Service Limits

***
### Consolidate billing
Consolidated billing enables consolidating payments from multiple AWS accounts (Linked Accounts) within the organization to a single account by designating it to be the Payer Account.
* Strictlyt accounting and billing feature
* Payer account cannot access data belonging to the linked account owners
However, access to the Payer account users can be granted through Cross Account Access roles

### Process 
* Owner of the paying account simply needs to send a request to the account owner from the Consolidated Billing page.
* If the linked account owner accepts the request, the linked account becomes part of the consolidated bill.
* Process cannot be initated from the linked account

Consolidated billing works best with Resource tagging, as tags are included in the detailed billing report, which enables cost to be analyzed and decomposed across multiple dimensions and aggregation levels.

### Consolidated billling benefits
* One bill
* Easy tracking
* Usage and volume discounts
1. For billing purposes, AWS treats all the accounts on the consolidated bill as if they were one account.
2. AWS combines the usage from all accounts to determine which volume pricing tiers to apply, giving you a lower overall price whenever possible
* Free tier 


EC2 Reserved Instances
*All Linked accounts on a consolidated bill can receive the hourly cost benefit of EC2 Reserved Instances purchased by any other account
* Linked accounts receive the cost benefit from other’s Reserved Instances only if instances are launched in the same Availability Zone where the Reserved Instances were purchased
* Capacity reservation only applies to the product platform, instance type, and Availability Zone specified in the purchase
For e.g., Bob and Susan each have an account on Bob’s consolidated bill. Susan has 5 Reserved Instances of the same type, and Bob has none. During one particular hour, Susan uses 3 instances and Bob uses 6, for a total of 9 instances used on Bob’s consolidated bill. AWS will bill 5 as Reserved Instances, and the remaining 4 as normal instances.

***

### ELB

### ELB Monitoring
* ELB publishes data points about load balancers and back-end servers
* ELB reports etric only when requsts are flowing through the Load balancer(duration is 60 seconds, metric is not sent if no request flows in or out)

### Metrics available:
* Healthyhostcount, unhealthy host count
* Requestcount - No of requests completed or connections made
* Latency - TIme elapsed  after the request leaves the load balancer  until headers of the response are recived
* Surgequeue length -  No of requests pending routing
1.  Load balancer queues a request if its unable to  establish connection with a healthy instance;  max size is 1024 , additional request are rehected if queue  is full
* Spillover count - total number of requests rejects  due to surge queue leangth
* ELB 400, 500, backend 200, 300, 400, 500

### ELB access logs
* Capture detailed logs about requests sent to the load balancer
* Each log contains -  time the request was received;  Client IP address; latencies;  request paths and server responses.
* ELB captures the log and stores it in S3 buckets
* Access logging is  disabled by default and can be enabled without extra charges.

### Cloudtrail
* captures  all calls  to ELB API  made by or on behalf of  your AWS account
* Stores information in log files stored in S3
* Logs collected by CloudTrail can be used to monitor the activity of your load balancers and determine what API call was made, what source IP address was used, who made the call, when it was made, and so on

***
 

