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