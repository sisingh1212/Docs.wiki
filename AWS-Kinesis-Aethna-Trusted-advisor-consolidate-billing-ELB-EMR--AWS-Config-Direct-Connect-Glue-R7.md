# Kinesis
### Makes it easy to load and analyse streaming data, and also providing the ability for you to build your own custom applications for your business needs

### Kinesis Stream 
- default 24 hours can be stored 7 days - stored in shards, sent to EC2 instances(data consumers)- sharrds into agragatin/algorithm sent to store.
Amazon Kinesis Streams enables you to **build custom, real time applications using popular stream processing frameworks** and **load streaming data into any data store**. You can **configure hundreds of thousands of data producers to continuously put data into a Kinesis stream**, for example, data from **website clickstreams**, **application logs**, **IoT sensors**, and **social media feeds**. Within less than a second, the data will be available for your application to read and process from the stream.

While you can use Kinesis Streams to solve a variety of streaming data problems, a common use is the **real time aggregation or analysis of data followed by loading the aggregate data into a data warehouse or map reduce cluster**.  

It is possible to load data into Streams using a number of methods, including HTTPS, the Kinesis Producer Library, the Kinesis Client Library, and the Kinesis Agent.  

By default, data is available in a stream for 24 hours, but can be made available for up to 168 hours (7 days) for an additional charge.  

Firehose will automatically scale to meet demand, which is in contrast to Kinesis Streams, for which you must manually provision enough capacity to meet anticipated needs.

KPL - Kinesis Producer library  

**maximum execution time for a single Lambda function 15 mminutes**


### Kinesis firehose- 
Analytics is optional.no data retentions - either analysed or sent to S3 then to redshift.  

easiest way to load streaming data into AWS. It can capture, transform, and load   streaming data into S3, Amazon Redshift, Amazon Elasticsearch Service, and Splunk,  enabling near real-time analytics with existing business intelligence tools and dashboards you’re already using today. It enables you to quickly implement an ELT approach, and gain benefits from streaming data quickly    

Capture, trasform and load data in Kinesis  data analytics, S3, Redshift and elasticsearch   
It can also batch, compress and encrypt data before storing saving storage space and increasing security  

U can send data using, SDks, API- **putRecord and putRecordBatch**  
Amazon kinesis agent 

To enable streaming data transformations, **Kinesis Firehose uses an AWS Lambda function** that you create to transform your data    



### Kinesis analytics - SQL to stream and firehouse and store in S3, Redshift etc
With Kinesis Analytics, you can process and analyze streaming data using SQL.  
The service enables you to quickly author and run powerful SQL code against streaming sources to perform time series analytics, feed real time dashboards and create real time metrics. 

An application is the primary resource in Kinesis Analytics that you can create in your account. Kinesis Analytics applications continuously read and process streaming data in real time.  

Analytics can reference a file from S3 for comparison etc 

As mentioned earlier, Kinesis Analytics outputs its results to either Kinesis Streams or Kinesis Firehose(S3, Reshift, Elasticsearch).  

kinesis quick overview - https://www.youtube.com/watch?v=jKPlGznbfZ0
***

***

### Athena

Some Amazon services are integrated with CloudTrail but do not log directly to the CloudTrail API activity history. I recently bumped into two such services: Amazon Key Management Service (KMS) and Simple Notification Services (SNS).

Amazon Athena is an **interactive query service** that allows you to **issue standard SQL commands** to analyze data on S3. As implied within the SQL name itself, the data m**ust be structured**. It requires a defined schema. Fortunately, **Amazon has a defined schema for CloudTrail logs that are stored in S3**.



********************************************

### Kinesis firehose

Amazon Kinesis Firehose is simple to use, and the process of analyzing massive volumes of streaming data requires only five easy steps:  

Capture and submit streaming data to Amazon Kinesis Firehose.  
Amazon Kinesis Firehose loads streaming data to Amazon S3.
Analyze streaming data using any BI tools of your choice.
???
Profit!
 Amazon Kinesis Firehose **synchronously replicates data across three facilities in an AWS Region**, providing high availability and durability for the data as it is transported to various destinations.



**Delivery Stream**: Users submit the data to Amazon Kinesis Firehose by creating a Delivery Stream.

**Records**: A Record is the data that user submits to the delivery stream. Record can be up to **1000KB** each.

**Data Producers**: In Amazon Kinesis parlance, producers are the entities those generate streaming data. A web server can be a producer that emits log data, or a twitter stream, which submits data about a particular trend etc. The producer list can go to anything that fits your requirement such as click stream, a log shipper like Logstash and so on.

**Buffer Size and Buffer Interval**: Amazon Kinesis Firehose buffers incoming streaming data to a certain size or for a certain period of time before delivering to destinations. Buffer Size is in MBs and Buffer Interval is in seconds.  Amazon Kinesis Firehose buffers incoming data before delivering it to your S3 bucket. You can configure buffer size (**1 to 128 MBs**) or buffer interval (**60 to 900 seconds**), and the one the condition is satisfied the system triggers the data delivery to your S3 bucket. In circumstances where data delivery to destination is falling behind data writing to delivery stream, Firehose raises buffer size dynamically to catch up and make sure that all data is delivered to the destination.

Amazon Kinesis Agents: Amazon Kinesis Agent is a pre-built Java application for the linux-based servers (only Amazon and RHEL the time writing this blog), that monitors files such as log files and continuously collect and send data to your delivery stream.



Amazon Kinesis makes it easy to collect, process, and analyze real-time, streaming data so you can get timely insights and react quickly to new information. 



***

### Trusted advisor
* An online resource to reduce cost, increase performance and improve security by optimizing  your AWS environment
* real time guidance to help you provision your resources following AWS best practices.
* AWS Trusted Advisor analyzes your AWS environment and provides best practice recommendations in five categories:
(CoSFPi)
1. Cost optimization
1. Performance
1. Security
1. Fault tolerance
1. Service limits

Available to all AWS users:
****Security****
S3 -  Bucket Permissions,   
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
* ELB publishes **data points** about load balancers and back-end servers
* ELB reports metric only when requests are flowing through the Load balancer(duration is 60 seconds, metric is not sent if no request flows in or out)

### Metrics available:
* Healthyhostcount, unhealthy host count
* Requestcount - No of requests completed or connections made
* Latency - TIme elapsed  after the request leaves the load balancer  until headers of the response are received
* Surgequeue length -  No of requests pending routing
1.  Load balancer queues a request if its unable to  establish connection with a healthy instance;  max size is 1024 , additional request are rejected if queue  is full.
* Spillover count - total number of requests rejects  due to surge queue length
* ELB 400, 500, backend 200, 300, 400, 500

### ELB access logs
* Capture detailed logs about requests sent to the load balancer
* Each log contains -  Time the request was received;  Client IP address; latencies;  request paths and server responses.
* ELB captures the log and stores it in S3 buckets
* Access logging is  disabled by default and can be enabled without extra charges.
***
### Classic load balancers  
Using classic load balancers instead of application load balancers:
* Supports EC2 classic instances
* Support for TCP and SSL listeners  
* Support for sticky sessions using application-generated cookies  

If a load balancer is in a VPC with ClassicLink enabled, its instances can be linked EC2-Classic instances. If a load balancer is in EC2-Classic, its instances must be in EC2-Classic.

***
### Cloudtrail
* captures  all calls  to ELB API  made by or on behalf of  your AWS account
* Stores information in log files stored in S3
* Logs collected by CloudTrail can be used to monitor the activity of your load balancers and determine what API call was made, what source IP address was used, who made the call, when it was made, and so on

***
BEST COMPARISON: https://aws.amazon.com/elasticloadbalancing/features/#compare
ELB

TCP/SSL Protocol - You can enable Proxy Protocol, which adds a header with the connection information of the client, such as the source IP address, destination IP address, and port numbers.  

HTTP: Elastic Load Balancing supports X-Forwarded-For headers. Because load balancers intercept traffic between clients and servers, your server access logs contain only the IP address of the load balancer. To see the IP address of the client, use the X-Forwarded-For request header. 

HTTPS: A sticky session binds a user's session to a specific back-end instance. This ensures that all requests coming from the user during the session are sent to the same back-end instance. 

allows the incoming traffic to be distributed automatically across multiple healthy EC2 instances.

 single point of contact to the client

 increases the application availability by allowing addition or removal of multiple EC2 instances across one or more availability zones, 

With Application Load Balancers, cross-zone load balancing is always enabled.  
With Network Load Balancers, cross-zone load balancing is disabled by default.

ELB benefits:

    Fault tolerant;actively monitoring
    Abstracts out the complexity of managing maintaining and scaling load balancers

    offers integration with Auto Scaling, which ensures enough back-end capacity available to meet varying traffic levels

engineered to not be a single point of failure

EC2-VPC - Load balancers in VPC support IPV4 addresses only.
EC2-Classic - Load balancers in EC2 -Classic supports IPv4 as well as IPv6 addresses.  

Load balancers in EC2-Classic are always Internet-facing load balancers.   

[Nondefault VPC] If you use the AWS CLI or API create a load balancer in a nondefault VPC, but you don't specify a security group, your load balancer is automatically associated with the default security group for the VPC.

[Default VPC] If you use the AWS CLI or API to create a load balancer in your default VPC, you can't choose an existing security group for your load balancer. Instead, Elastic Load Balancing provides a security group with rules to allow all traffic on the ports specified for the load balancer. Elastic Load Balancing creates only one such security group per AWS account, with a name of the form default_elb  

When you add an Availability Zone to your load balancer, Elastic Load Balancing creates a load balancer node in the Availability Zone. Load balancer nodes accept traffic from clients and forward requests to the healthy registered instances in one or more Availability Zones.   

TCP/SSL(layer 4) - With this configuration; you do not receive cookies for session stickiness and x forwared headers..   


HTTP - HTTP load balancer parses headers in the request, and terminates the connection before sending the request to back end instances  

For every registered and healthy instance behind an HTTP/HTTPS load balancer, Elastic Load Balancing opens and maintains one or more TCP connections  

Because load balancers intercept traffic between clients and servers, your server access logs contain only the IP address of the load balancer. To see the IP address of the client, use the X-Forwarded-For request header.  

HTTPS: 

Note that a certificate provided by AWS Certificate Manager (ACM) contains an RSA public key. Therefore, you must include a cipher suite that uses RSA in your security policy if you use a certificate provided by ACM; otherwise, the TLS connection fails.   

By default, Elastic Load Balancing provides a security group for load balancers in EC2-Classic.

  

The AWS Management Console does not support enabling Proxy Protocol.  

Metrics for cloudwatch(namespaces):
BackendConnectionErrors  
Healthyhostcount  
HttpCode_Backend+2xx,3xx,4xx,5xx  
HTTPCode_ELB_4XX, 5XX
Latency   
RequestCount
SpillOverCount  
SurgeQueueLenght  
Unhealthyhostcount  


Dimenstions of mertric
AZ
LB name  
***

Elastic Load Balancing provides access logs that capture detailed information about requests sent to your load balancer.   

Access logging is an optional feature of Elastic Load Balancing that is disabled by default.   
access logs that capture detailed information about requests sent to your load balancer. Each log contains information such as the **time the request was received, the client's IP address, latencies, request paths, and server responses**. You can use these access logs to analyze traffic patterns and to troubleshoot issues.    

### Application Load Balancer

Target type can be - instance, IP or Lambda function  
Operates at application layer, layer 7 

allows defining routing rules based on content across multiple services or containers running on one or more EC2 instances.
If a target group contains only unhealthy registered targets, the load balancer nodes route requests across its unhealthy targets.  

You cannot register the IP addresses of another Application Load Balancer in the same VPC. If the other Application Load Balancer is in a peered VPC, you can register its IP addresses.   



### Application load balancer benefits:

* Supports path based routing:Support for Path-based routing,  where listener rules can be configured to forward requests based on the URL in the request. This enables structuring application as smaller services, and route requests to the correct service based on the content of the URL.

* Support for routing requests to multiple services on a single EC2 instance by registering the instance using multiple ports.
    
* Support for containerized applications. EC2 Container Service (ECS) can select an unused port when scheduling a task and register the task with a target group using this port, enabling efficient use of the clusters.

* Support for monitoring the health of each service independently, as health checks are defined at the target group level and many CloudWatch metrics are reported at the target group level. 


ALB : These supported CIDR blocks enable you to register the following with a target group: ClassicLink instances, instances in a peered VPC, AWS resources that are addressable by IP address and port (for example, databases), and on-premises resources linked to AWS through AWS Direct Connect or a VPN connection. 

Lambda functions as target:

Limits

    The maximum size of the request body that you can send to a Lambda function is 1 MB. For related size limits, see HTTP Header Limits.

    The maximum size of the response JSON that the Lambda function can send is 1 MB.

    WebSockets are not supported. Upgrade requests are rejected with an HTTP 400 code.

The load balancer supports Lambda invocation for requests over both HTTP and HTTPS. The load balancer sends an event in JSON format. The load balancer adds the following headers to every request: X-Amzn-Trace-Id, X-Forwarded-For, X-Forwarded-Port, and X-Forwarded-Proto.   

If a target group contains only unhealthy targets, the load balancer routes requests to the unhealthy targets.   

****Cloudwatch****

Healthyhost count

Latency

Rejected connection count


Individual request - ****access logs**** - every request Delivered to S3 every 5 or 60 minutes


****Request tracing**** add customer reader



### Application load balancing features:

http://jayendrapatil.com/aws-elb-application-load-balancer/

https://medium.com/containers-on-aws/using-aws-application-load-balancer-and-network-load-balancer-with-ec2-container-service-d0cb0b1d5ae5


https://www.youtube.com/watch?v=qy7zNaDTYGQ

* Supports load balancing  of applications using HTTP, HTTPs, and HTTp/2(improved page load times from most of todays modern browsers)

* supports WebSockets and Secure WebSockets natively -  supporting full duplex communication channel over single TCP connections

* HTTP CONNECT method, which is not supported by Elastic Load Balancing. 
Supports  request tracing

* supports Sticky Sessions (Session Affinity) using load balancer generated cookies, to route requests from the same client to the same target
* Improved  performance for  real time  and streaming applications
* supports SSL termination, to decrypt the request on ALB before sending it to the underlying targets.
* Supports X- forwarded for features
* Scales automatically
* Provides high availability
* Integrates with ACM to  to provision and  bind SSL/TLS  certificate  to load balancer thereby making the entire  entire SLL offload process very easy 
* Supports IPv6
* Support requests tracking
* supports Request Tracking, where in a new custom identifier “X-Amzn-Trace-Id” HTTP header is injected on all requests to help track in the request flow across various services
* supports Security Groups to control the traffic allowed to and from the load balancer.
* provides Access Logs, to record all requests sent the load balancer, and store the logs in S3 for later analysis in compressed format
* provides Delete Protection, to prevent the ALB from accidental deletion

Cloud watch support 1 min granularity

* Metrics provided at load balancer and target group levels

* Elastic Load Balancing does not support registering instances launched using paid AMIs from Amazon DevPay.  
* integrates with CloudWatch to provide metrics such as request counts, error counts, error types, and request latency
* integrates with AWS WAF, a web application firewall that helps protect web applications from attacks by allowing rules configuration based on IP addresses, HTTP headers, and custom URI strings
* integrates with CloudTrail to receive a history of ALB API calls made on the AWS account

Your AWS account has the following limits related to Classic Load Balancers.

    Load balancers per region: 20 *

    Listeners per load balancer: 100

    Security groups per load balancer: 5

    Registered instances per load balancer: 1,000

    Subnets per Availability Zone per load balancer: 1

  

### Application  load balancers listeners

* Listener is a process that checks connections request   using configured port  or protocol
* Supports HTTP/HTTPS and 1- 65535 
* ALB SUPPORTS  SSL termination  doe HTTP listeners
* Each listener has a default rule - consists of priority,  Action (the and target group)and optional host condition and path condition

https://www.sumologic.com/blog/amazon-web-services/aws-elb-alb/
* ALB can have 10 rules per ALB

Use API


If end to end encryption is a requirement it would make more sense to use a level 4 network load balancer instead of a level 7 load balanceres, you would need to use a separate load balancer per service when utilizing NLB instead of ALB. Unfortunately this makes NLB a bit more expensive than a shared ALB for all services. 
 However, in certain scenarios, if there is a flash traffic spike expected or a load test cannot be configured to gradually increase traffic, recommended to contact AWS support to have the load balancer “pre-warmed”
Only one subnet per AZ can be attached to the ELB. Attaching a subnet with an AZ already attached replaces the existing subnet


    Each Subnet must have a CIDR block with at least a /27 bitmask and has at least 8 free IP addresses, which ELB uses to establish connections with the back-end instances.



### 

***
### EMR  

* Easily run and scale hadoop clusters. 

Hadoop uses a scalable distributed processing fo massive amount of data. 
HDFS. 
Processes structured, unstructured, or semi structured data. 



You should use Amazon EMR if you use custom code to process and analyze extremely large datasets with big data processing frameworks such as Apache Spark, Hadoop, Presto, or Hbase. Amazon EMR gives you full control over the configuration of your clusters and the software you install on them.



With Amazon EMR you can run a wide variety of scale-out data processing tasks for applications such as machine learning, graph analytics, data transformation, streaming data, and virtually anything you can code.

***

### AWS Config
AWS Config is a service that lets you set certain configuration rules that you’d like your AWS resources to comply with, and it tracks whether the resources comply with those rules. Every time a resource is changed, Config records the change in an S3 bucket. It stores a snapshot of the system at a regular period of time set by you, and even records how one AWS resource relates to another. It stores a configuration history in S3, and presents an overview of your resources and their configurations in a dashboard.

CloudTrail is a logging service that records all API calls to any AWS service. It records details of the call like which user or application made the call, when it was made, and what IP address it was made from. AWS also has another logging service called CloudWatch Logs, but this reports application logs, unlike CloudTrail which reports on how AWS services are being used.

https://www.sumologic.com/blog/amazon-web-services/aws-config-vs-cloudtrail/

Though they often report on the same incidents, their perspective and approach is different. Config reports on **what has changed**, whereas CloudTrail reports on **who made the change, when, and from which location**

Config is focused on the configuration of your AWS resources and reports with detailed snapshots on how your resources have changed. CloudTrail focuses on the events, or API calls, that drive those changes. It focuses on the user, application, and activity performed on the system.

AWS Config vs. CloudTrail
January 15, 2018 | By Twain Taylor Amazon Web Services, DevOps
AWS is a vast universe with over 100 cloud services, all geared to provide you with the most robust, reliable, and cost-effective cloud computing experience. Many of these services are closely related, and almost seem to overlap. There are multiple database services, logging services, resource creation services, compute services, notification services and even multiple configuration and management tools.

In the configuration and management category, there are two major AWS tools that are similar, and can be easy to confuse if you are new to AWS. They are AWS Config and AWS CloudTrail.

If you’re an AWS veteran, you know that Config and CloudTrail are not actually the same thing. They’re different tools with different purposes. In this article, I explain what each tool does, and when to use it.

What is AWS Config?
AWS Config is a service that lets you set certain configuration rules that you’d like your AWS resources to comply with, and it tracks whether the resources comply with those rules. Every time a resource is changed, Config records the change in an S3 bucket. It stores a snapshot of the system at a regular period of time set by you, and even records how one AWS resource relates to another. It stores a configuration history in S3, and presents an overview of your resources and their configurations in a dashboard.

What is AWS CloudTrail?
CloudTrail is a logging service that records all API calls to any AWS service. It records details of the call like which user or application made the call, when it was made, and what IP address it was made from. AWS also has another logging service called CloudWatch Logs, but this reports application logs, unlike CloudTrail which reports on how AWS services are being used.

Where CloudTrail and Config Overlap
Config and CloudTrail have a lot in common. For starters, both are monitoring tools for your AWS resources. They both track changes and store a history of what happened to your resources in the recent past. They are both used for similar purposes—compliance and governance, auditing, security policies, and more. Essentially, if you notice something going wrong with your AWS resources, you’ll likely see it reflected in both Config and CloudTrail.

How CloudTrail and Config are Different
Though they often report on the same incidents, their perspective and approach is different. Config reports on what has changed, whereas CloudTrail reports on who made the change, when, and from which location. Config is focused on the configuration of your AWS resources and reports with detailed snapshots on how your resources have changed. CloudTrail focuses on the events, or API calls, that drive those changes. It focuses on the user, application, and activity performed on the system.

How they work together
Taking a different approach to the same incident, Config and CloudTrail work very well together. While Config is a great starting point to find out what happened to your AWS resources, you can get the full picture by digging into your CloudTrail logs, too. You can correlate changes in Config with events that took place at the same time as reported by CloudTrail.

Config merely watches and reports on instances of rules being violated. It doesn’t allow you to make changes to the resources from its console. You can integrate Config with IAM to set permissions for what a user can or cannot do within a resource. CloudTrail gives you more control in this regard. It integrates with CloudWatch Events to allow you to set automated rules-based responses to any event that occurs in your resources.
***
### Direct Connect
************
Direct connect - 
* Direct connect connection - **multiple account , VPC same regions, Public resources in multiple regions** - 
* Direct connect gateway - **multiple regions only Virtual interface to VGW of VPCs, but not multiple accounts**
*************
https://www.youtube.com/watch?v=DXFooR95BYc  and http://aws-de-media.s3.amazonaws.com/images/AWS_Summit_2018/June7/Coral/AWS%20Direct%20Connect%20Deep%20Dive.pdf  
![DC](https://github.com/sisingh1212/Docs/blob/master/Direct_connect.png)
AWS Direct Connect links your **internal network** to an **AWS Direct Connect location** over a **standard Ethernet fiber-optic cable**.
**One end of this ethernet fiber optic** cable  is connected to **customer router** and other to **direct connect location router**

Create a **virtual interface to enable access to AWS services**. A public virtual interface enables access to public services, such as Amazon S3. A private virtual interface enables access to your VPC. 

supports **both the IPv4 and IPv6**
AWS Direct Connect locations in public Regions or AWS GovCloud (US) can access public services in any other public Region (excluding China (Beijing))

AWS Direct Connect connections in public Regions or AWS GovCloud (US) can be configured to access a VPC in your account in any other public Region   

**Multiple AWS accounts can share  a Direct connection connection but not direct connection gateway**    

You can therefore use a **single AWS Direct Connect connection to build multi-Region services**.



  
All networking **traffic remains on the AWS global network backbone**, regardless of whether you access public AWS services or a VPC in another Region.

You can create a **Direct Connect gateway in any public Region**. Use it to connect your **AWS Direct Connect connection over a private virtual interface** to VPCs in **YOUR ACCOUNT** that are located in different Regions. 

![DC gateway](https://github.com/sisingh1212/Docs/blob/master/Direct%20connect%20gateway.png)
Alternatively, you can create a **public virtual interface** for your AWS Direct Connect connection and then establish a **VPN connection** to your VPC in the remote Region

Particularly for **enterprises that cannot use the public Internet to transfer data** for fear of compliance concerns, Direct Connect is a helpful workaround.

WS Direct Connect can be used as a replacement for a VPN connection over the public internet, to connect customer networks with AWS. The Direct Connect is likely to provide a more reliable level of performance however it is **significantly more expensive** as compared to a VPN.  
https://www.youtube.com/watch?v=LNYY3bMSiHM ALL THE CONNECTION OPTIONS EXPLAINED
SITE TO SITE VPN   
The hardware only VPN uses a hardware VPN device to connect the virtual private gateway on the AWS end to a customer VPN gateway on the customers end, via IPsec VPN tuneels.
Viertual interface mein BGP dena hi padta hai == ASN on customer side

If your servers are in a major data center but not in EC2, you might consider using **DirectConnect ports to get significantly higher bandwidth** (you pay per port). 
S3 Transfer Acceleration to get data into AWS faster simply by changing your API endpoints. 
 EMR, using Hadoop to parallelize the problem. For multipart uploads on a higher-bandwidth network, a reasonable part size is 25–50MB. 

.Config works well with CloudFormation to enable IT to create approved templates for every type of AWS resource. 

***

### Direct connect vs AWS VPN: 
AWS provides multipe options for you to connect to your (customer) dedicated infrastructure to AWS.

**AWS managed VPN** - 
* **Hardware IPsec VPN** that enables you to create encrypted conenction over the public internet netween AMazon VPC and private IT infrastructure  
* Extend your existing security and management policies to your VPCs as if they  were running in your own infrastructure  
* Best of businesses that are just getting tsared wth AWS
* Quick and easy setuo.
* HOWEVER, the VPN connectivity utilizes the public internet which can have unpredictable performance and despite being encrypted , can present security concerns.  
* < 4 GB per VPC
* 1 VPN connection - 2 tunnes
* bit cheaper  

AWS Direct connect :  
* Bypasses public internet and establishes a secure , dedicated connection from you rinfrastructure into AWS.  
* This connection occurs obver **1 GB to 10 GB ethernet fiber optic cable** and one endof the cable to your router and other end to AWS direct connect router.  
* AWS has established direct connect router in large colocation facilities across the globe.  
* With established connectivity via AWS Direct Connect, you can access your Amazon VPC and all AWS services.  
* Great for business seeking secure , ultra low latency connectivity into AWS.
* Provisioning **Direct connect take considerable time**
* **<1 GB, 1 GB and 10 GB** ports and **UPto 40 GB with Link aggregation group**
* 2 port connections to multipe VPCs
* 1 AWS router - redundant coinnectivity to 1 AWS region
* bit costly

https://www.c o r e s i te.com/resources/blog/january-2018/vpn-or-direct-connect-aws-compared

AWS Direct Connect locations in public Regions or AWS GovCloud (US) can access public services in any other public Region (excluding China(Beijing and Ningxia))  

On prem VPC  to AWS - Direct connect 
VPC1 AWS to VPC2 AWS - no direct connect 

AWS to AWS - VPC peering or Transit gateway. (MORE info on Trasit gateway - https://www.youtube.com/watch?v=yQGxPEGt_-w  Regional resource, connect VPCs and on premise to VPCs,  helps u avoid creating meshes VPCs, support multi account iside and outsid eyour org) 
Overlapping IP adress cannt connect to trasit gateway
Overlapping IP afress VPCs can be connected over trasit gateway. 

VPC connect4ed to direct connect gateay cannot be connecte dan other direct connect gateway   


In addition, AWS Direct Connect connections in public Regions or AWS GovCloud (US) can be configured to access a VPC **in your account(NO CROSS ACCOUNT)** in any other public Region (excluding China(Beijing and Ningxia).
You can therefore use a single AWS Direct Connect connection to build multi-Region services. 


You can use an AWS Direct Connect gateway to connect your AWS Direct Connect connection over a private virtual interface to one or more VPCs in your account that are located in the same or different Regions. You associate a Direct Connect gateway with the virtual private gateway for the VPC. Then, create a private virtual interface for your AWS Direct Connect connection to the Direct Connect gateway. You can attach multiple private virtual interfaces to your Direct Connect gateway.   

Direct connect gateway - only used for VPC attachment, no public connectivity  
Non inter VPC connecttions
Helps connect 10 VGWs(VPCs), all in same account  
You cannot create a public virtual interface to a Direct Connect gateway. 
you cannot access gateway vpc endpoints using direct connect gatway, however it allows interface vpc endpoints
  
Public virtual interface - allows connectivity of aws public services to direct connect across all aws regions.
 
Direct connect - Is used to connect in premise Data center to you r VPC using private virtual interface and YOURS as well as Public regions/resources using Public Virtual Interface.


Direct connect gateway on the other hand connects your direct connect  connection  over a Private  VIFs VPC as well as VPCs in other regions using  Private Virtual Interface(no use of public virtual interface)


***
### Amazon Cognito:  

Amazon Cognito provides **authentication, authorization, and user management** for your **web and mobile apps**. Your users can sign in **directly with a user name and password**, or through a **third party such as Facebook, Amazon, or Google**  

The two main components of Amazon Cognito are **user pools** and **identity pools**. User pools are **user directories that provide sign-up and sign-in options** for **your app users**. **Identity pools enable you to grant your users access to other AWS services**. You can use identity pools and user pools separately or together. 


***
***
https://www.youtube.com/watch?v=JsNR8uBVSiA  

AWS Glue - Serverless data catalog and ETL service  

* Automatically discovers data and stores schema  
* Data searchable and available for ETL  
* Generates customizabe code  
* Schdeules and run your ETL jobs  
* Serverless, flexible and build on open standards  

Data lake:  

* central repo that  allows you to store semi, un and structured data coming from relational sources at massive scale

*  Support variety of analytics tool tthat help you derive insigts from this data at low cost  

Steps to create data lake:

* Storage - amazon S3
* Moving data -  storage gateway, Direct conect , Snowmobile  / stream data Kinesis stream, firehose  
* Pre cleanse and catalog your data - 
Glue can help you take data from S3, process it a, also provides crawlers, 
View into your data lake, search and you can enrich the metadata nad add your cutime metadata in glue  data catalog  

Job bookmark - keep track of data that has already been processes by a previous run of ETL job  

Reuse glue ETL job


Triggers:

Schedule  
Job event - watch for certain evenst from jobs and then trigger downstream jobs
on -demand - AWS lambda  based on S3 notifications  

Jobmetrics are sent to clodwatch  

* Secure your data  

AWS glue allows cross account access  

* Share data for analytics  

![Glue](https://github.com/sisingh1212/Docs/blob/master/Glue.png)

AWS Glue is a fully-managed, pay-as-you-go, **extract, transform, and load (ETL) service** that automates the **time-consuming steps of data preparation for analytics**. AWS Glue automatically **discovers and profiles** your data via the Glue Data Catalog, **recommends and generates ETL code to transform** your source data into target schemas, and runs the **ETL jobs on a fully managed**, **scale-out Apache Spark environment** to load your data into its destination. It also allows you to setup, orchestrate, and monitor complex data flows.  

Language - Python or Scala