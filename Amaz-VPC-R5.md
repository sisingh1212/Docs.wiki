Details
### VPC awesoem video - https://www.youtube.com/watch?v=fnxXNZdf6ew
2017 https://www.youtube.com/watch?v=Pj11NFXDbLY
VPC
https://www.quora.com/Can-anyone-explain-AWS-Certifications-details-like-syllabus-training-material-etc 
AWS certified solutions architect-Associate   
https://www.youtube.com/watch?v=n_xUYEKBeIU . 


http://jayendrapatil.com/ 
https://www.youtube.com/watch?v=Jqzw5Wxw9Lo   
AWS Blueprint - https://d0.awsstatic.com/training-and-certification/docs-sa-assoc/AWS_certified_solutions_architect_associate_blueprint.pdf . 
Top paying certifications - https://www.globalknowledge.com/us-en/content/articles/top-paying-certifications/ . 

https://www.quora.com/What-are-the-important-whitepapers-to-study-for-AWS-Certified-Solutions-Architect-Associate-certification-exam

Amazon VPC lets you ****provision a logically isolated section of the Amazon Web Services (AWS) cloud where you can launch AWS resources in a virtual network**** that you define.  
Custome defined virtual network within AWS cloud.  

Complete control over your Virtual networking environment including selection of IP address, subnets, routing tables and network gateways.You can also create hardware VPN between your corporate dc and  
* VPC  ****leverage multiple layers of security**** including security groups and network access control lists  

1 vPC > 1 Regio > multiple As
VPC is free, VPN connection si charged as well as NAT gateways'

****Gateway VPC endpoints**** are available only for AWS services including S3 and DynamoDB. These endpoints will add an entry to your route table you selected and route the traffic to the supported services through Amazon’s private network. 
Needs a route table - rule gets added to the route table u select while creating VPC endpoint 

****Interface VPC endpoints**** - Interface type endpoints provide private connectivity to services powered by PrivateLink, being AWS services, your own services or SaaS solutions, and supports connectivity over Direct Connect 
An interface endpoint is an **elastic network interface** with a **private IP address** that **serves as an entry point** for **traffic destined to a supported service**. Needs elastic IP as well as Security grps with private DNS enabled

An interface VPC endpoint (interface endpoint) enables you to connect to services powered by AWS PrivateLink. These services include some AWS services, services hosted by other AWS customers and partners in their own VPCs (referred to as endpoint services), and supported AWS Marketplace partner services. The owner of the service is the **service provider**, and you, as the **principal creating the interface endpoint**, are the service consumer.  
 
VPN connection-hours are billed for any time your VPN connections are in the "available" state.   


Data transfer charges are not incurred when accessing Amazon Web Services, such as Amazon S3, via your VPC’s Internet gateway.  
you access AWS resources via your VPN connection, you will incur Internet data transfer charges.  

### When traffic goes over internet  
* Two instances in a region - traffic stays with in amazon
* Two instacnes in a different region - traffic stays whithin azamaon if instances belong to inter region vpc peering peered vpcs
* Two instances in a different regions with no peerring, traffic may go out of amazon network  
Amazon VPC supports five (5) IP address ranges, one (1) primary and four (4) secondary for IPv4.   
Currently you can *create 200 subnets per VPC*. If you would like to create more, please submit a case at the support center.  
Min size of subnet is /28 - 14 IP addresses(IPv4)
for IPv6 size is fixed to /64  

Amazon reserves the first four (4) IP addresses and the last one (1) IP address of every subnet for IP networking purposes.   

Primary private IP addresses are retained for the instance's or interface's lifetime. Secondary private IP addresses can be assigned, unassigned, or moved between interfaces or instances at any time.

An IP address assigned to a running instance can ****only be used again****
 by another instance once that original running instance is in ****a “terminated” state.****
 
### EIPs
* EIP addresses will only be reachable from the Internet (not over the VPN connection)  
*  Each EIP address must be associated with a unique private IP address on the instance.  
*  EIP addresses should only be used on instances in subnets configured to route their traffic directly to the Internet gateway. EIPs cannot be used on instances in subnets configured to use a NAT gateway or a NAT instance to access the Internet.   
* Amazon vpcs dont support EIPs for IPv6  

### Security   
Amazon EC2 security groups can be used to help secure instances within an Amazon VPC   
Security groups in a VPC enable you to specify both inbound and outbound network traffic that is allowed to or from each Amazon EC2 instance.  
Security rules always allows, if there is no security group listed that means all traffic is denied.   
* Security rules format:
1. Protocol TCP/UDP and ICMP
2. Port
3. Origin - Ip or subnet 

In addition to security groups, network traffic entering and exiting each subnet can be allowed or denied via network Access Control Lists (ACLs).   

network ACLs perform stateless filtering while security groups perform stateful filtering.  

Yes. Instances in one region can communicate with each other using Inter-Region VPC Peering, public IP addresses, NAT gateway, NAT instances, VPN Connections or Direct Connect connections.  

### You can use the Amazon VPC Flow Logs feature to monitor the network traffic in your VPC.  
* Additional layer of security. 
* Forensic data capture. 
* Logs every connection:
1. Who is connected or tried to connect and to whom. 
2. What ports are connected. 
3. Using what protocol. 
4. Starting at what time and ending at what time
5. Was the attemt allows or denied 
6. Was the data logged successfully.  
Output goes to cloud-watch logs
Subnet cant span availability zones
When you launch an Amazon EC2 instance, you must specify the subnet in which to launch the instance. The instance will be launched in the Availability Zone associated with the specified subnet.

You can run any number of Amazon EC2 instances within a VPC, initially limited to launching 20 instacnes at one itme  

You can use AMIs in Amazon VPC that are registered within the same region as your VPC.   

However, your instance reservation will be specific to Amazon VPC.

 ****Default VPCs are attached to the Internet**** and all ****instances launched in default subnets in the default VPC automatically receive public IP addresses****

### We can always attach detach Network interfaces while an instacne is in runing state

Network interfaces can only be attached to instances residing in the same Availability Zone /VPCs

### Inter region - inter account peering is possible 

No. “Edge to Edge routing” isn’t supported in Amazon VPC.  

Inter region vpc peering Traffic is encrypted using modern AEAD (Authenticated Encryption with Associated Data) algorithms. Key agreement and key management is handled by AWS.   

***


https://cloudacademy.com/blog/aws-network-acl-vpc-subnets-network-security/



A subnet is a distinct network segment with its own IP address range within the larger VPC CIDR 

Also, remember that AWS won’t let you create masks lower than /16 or higher than /28.

Splitting up your CIDR address space into subnets means that each subnet will have its own ACL and Routing Table.

You will have to decide whether each subnet should be public or private. A public subnet is defined by its connection (through a Routing Table) to an Internet Gateway (IGW) within your VPC . 



If you plan to implement VPC peering, you should be aware that the peered subnets must not use overlapping CIDR blocks!



keeping the number of instances within your public subnet(s) to a minimum, using Elastic Load Balancing and Autoscaling for increased availability while, at the same time, minimizing exposure. 



AWS Network ACLs are the network equivalent of the security groups we’ve seen attached to EC2 instances.



NACLs provide a ****rule-based tool**** for controlling network traffic ingress and egress at the ****protocol and subnet level.****  dont forget ephemeral ports



VPC’s ****default ACL which ‘Allows’ all traffic****  to flow into and out of the network.



AWS Network ACL rule base works much the same way as the rules within security groups. However, ACL rules include an additional field called ‘Rule #’, which allows you to number your rules. 



because ACL rules are read in ascending order, with each rule applied against matching packets regardless of whether a later rule might also match. 



asterisk (*) in the ‘Rule #’ column, rather than a number. This rule appears at the end of every rule base and can not be removed or edited. Its job is to act as an automatic fail-safe, to ensure that traffic that doesn’t match any of your custom ACL rules is dropped.



there will only be a default rule that will ‘Deny’ all traffic that’s either inbound or outbound (as opposed to a default AWS Network ACL which starts off fully open). 





ACLs be aware that there is a default limit of 20 inbound and 20 outbound rules per list. 





absolute maximum is 40, and network performance could be affected by any increase. There is also a top end limit of 200 ACLs per VPC.



***

Amazon Virtual Private Cloud (VPC) ClassicLink allows EC2 instances in the EC2-Classic platform to communicate with instances in a VPC using private IP addresses

### AWS Private link



Allows customers to access services hosted on AWS in high available and scaleable manner, while keeping all the network traffic within AWS network

Also used for connecting consumer VPC to AWS service

Well, there are few small details one needs to be aware of: AWS PrivateLink only allows the consumer of the service to initiate request to the provider (unidirectional). If you need bi-directional connectivity, then maybe VPC peering is a better choice.  In addition, traffic to the PrivateLink is load balanced so it inherits many of the restrictions of the load balancers. For example, only TCP traffic is supported for the PrivateLink service.  
****Service user**** create interface type VPC endpoints for services that are powered by PrivateLink.

These service endpoints will appear as Elastic Network Interfaces (ENIs) with private IPs in your VPCs.

Once these endpoints are created, any traffic destined to these IPs will get privately routed to the corresponding AWS services.
![PL](https://github.com/sisingh1212/Docs/blob/master/Screen%20Shot%202019-03-19%20at%204.40.58%20PM.png)
* Eliminates the need of NAT, VPN, proxy devices, IGW  
* Can operate across VPCs that have overlapping IP spaces  
Endpoint services are **only available in the AWS Region** in which they are created  
AWS PrivateLink-powered service (referred to as an endpoint service)  

As a ****service owner**** , you can onboard your service to AWS PrivateLink by establishing a Network Load Balancer (NLB) to front your service

create a PrivateLink service to register with the NLB. 

As a proxy:
![Proxy ](https://github.com/sisingh1212/Docs/blob/master/VPCE_VPC_peering.png)

Amazon Elastic Compute Cloud (EC2), Elastic Load Balancing (ELB), Kinesis Streams, Service Catalog, EC2 Systems Manager, and Amazon SNS.  Support private link
Also, you can use private link to access services in AWS from on prem - from on prem connect to a vpc via direct connect or VPN and then create a VPC endpoint on the connectted voc, now from this vpc endpoint connect to NLS of the vpc which is acting as service provider - **when u dont need layer 3 access with onprem and AWS**
Private link and vpc peering can be used to connect service consumer and service provider in 2 different VPCs

You can have:

**Five Amazon VPCs** per AWS account per region  
**Two hundred subnets** per Amazon VPC  
Five Amazon VPC **Elastic IP addresses** per AWS account per region  
One Internet gateway per VPC  
Five virtual private gateways per AWS account per region  
Fifty customer gateways per AWS account per region  
Ten IPsec VPN Connections per virtual private gateway    


****Public Subnets**** - These subnets are used for resources that need to be connected to internet 

****Private Subnets**** -  These subnets are used buy resources that need not be connected to internet or which you want to protect from internet 
https://www.youtube.com/watch?annotation_id=annotation_1308360029&feature=iv&src_vid=fpxDGU2KdkA&v=CtxNhuGlsNg


****Internet Gateway****  IG is horizontally scaled, redundant , highly available component of VPC, it allows AWS resources under the VPC to connect to the internet 

****Route Tables**** RT contains set of rules, called routes which are used to determine where network traffic is directed 
Each subnet in your  vpc ****must be associated with a route table****; table controls routing for the subnet. 
A subnet can only be assocaited with one route table at a time, but the multiple subnets can be associated with the same route table. 

****NAT**** NAT devices enables instances in a private subnet to connect to the internet or other AWS services, but prevents the internet from initiating connections with the instances 
AWS provides 2 kind of NAT services - NAT gateway and NAT instance 
****NAT Gateway**** Must be launched in Public subnet 

****NAT instance 

****In nutshell - three kinds ==ds of services - No internet whatsoever, both way in and out - Internet gateway or NAT one way traffic 

****Security Groups**** ACts as a virtual firewall that controls the traffic for one or more instance. You add rules to each SG group that allow traffic to or from its associated instances. 
SG control what can and cannot access our instances that reside in the VPC.  
* By default SG all all outbound traffic
* Security groups are always permissive
* Security groups are stateful
* Modify rules at any time and rules are applied immediately 


****NACL**** Optional layer of security for VPC that acts as a firewall for controlling traffic in and out of one or more subnets. 
NACL is placed between route table and subnet   
u need to specify  Source IP, protocol, port   AND allow or deny

![NACLvsSG](https://github.com/sisingh1212/Docs/blob/master/NACL_SG.jpg) 

https://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/VPC_Security.html#VPC_Security_Comparison 

****NACL Rules****
* Each subnet in your VPC must be assocaited with an ACL
* Subnet associated with only one ACL, but one ACL can be assocaited with multiple subnets
* ACL consists of number rules which are evaluated in order, starting with the lowest
* ACLs are stateless; responses to allowed inbound traffic are subject to the rules for outbound traffic 

5 VPC /region
200 subnets per VPC
500 riutetables per vpc
500 SG per vpc
50 in/outboud per vpc 

SG >> Whitelist
NACLs >> Blacklist 



Advances security features 

New VPC - 

Specify range IPv4 addresses in form of Classless Inter domain routing - 10.0.0.0/16
1 VPV >> 1 CIDR block
Allowed block size - /16 netmask and /28 netmask
16 to 65536 IN address
Single IPv6 CIDR block with an exiting VPC
CIDR used a fixed prefix length of /56
cannot choosed the range of addresses
assigns block to your VPC from their pool of IPv6 IP adress

Subnet - Range of IP address for your VPC
Subnet must reside within one AZ
subnet cannnot span AZ
subnet first 4 and last IP address in each subnet CIDR block are not alloweds  to be used
Must be assocaited with a route table
Newly created subnets are automatically associated with the main route table


Internet Gateways

Horizontally scaled, redundant and HA VPC components
No availbility risks or BW constraints on your neytwork traffic imposed
Max 1 IGW /VPC


Network ACLs - act as a firewall for assocaited subnets
SEcuirty grp - Act as firewall for assocated EC@ instances

ACLS -  act as a firewall for associated subnets controllign both inbound and outboud traffic at subnet evel
Default ACl is created as part of your VPC
! Subnet is assocaited with 1 ACL

1 NACL should be assocation with 1 or more sunets
however 1 subnet is associated with only one NACL
NACL - Stateless
***

VPC add on

https://cloudacademy.com/blog/page/4/ and acloudguru blogs are rich in information
https://cloudacademy.com/blog/category/amazon-aws-2/page/43/
https://cloudacademy.com/blog/getting-started-with-site-reliability-engineering/


https://cloudacademy.com/blog/aws-network-acl-vpc-subnets-network-security/

A subnet is a distinct network segment with its own IP address range within the larger VPC CIDR 
Also, remember that AWS won’t let you create masks lower than /16 or higher than /28.
Splitting up your CIDR address space into subnets means that each subnet will have its own ACL and Routing Table.
You will have to decide whether each subnet should be public or private. A public subnet is defined by its connection (through a Routing Table) to an Internet Gateway (IGW) within your VPC . 

If you plan to implement VPC peering, you should be aware that the peered subnets must not use overlapping CIDR blocks!

keeping the number of instances within your public subnet(s) to a minimum, using Elastic Load Balancing and Autoscaling for increased availability while, at the same time, minimizing exposure. 

AWS Network ACLs are the network equivalent of the security groups we’ve seen attached to EC2 instances.

NACLs provide a ****rule-based tool**** for controlling network traffic ingress and egress at the ****protocol and subnet level.**** 

VPC’s ****default ACL which ‘Allows’ all traffic****  to flow into and out of the network.

AWS Network ACL rule base works much the same way as the rules within security groups. However, ACL rules include an additional field called ‘Rule #’, which allows you to number your rules. 

because ACL rules are read in ascending order, with each rule applied against matching packets regardless of whether a later rule might also match. 

asterisk (*) in the ‘Rule #’ column, rather than a number. This rule appears at the end of every rule base and can not be removed or edited. Its job is to act as an automatic fail-safe, to ensure that traffic that doesn’t match any of your custom ACL rules is dropped.

there will only be a default rule that will ‘Deny’ all traffic that’s either inbound or outbound (as opposed to a default AWS Network ACL which starts off fully open). 


ACLs be aware that there is a default limit of 20 inbound and 20 outbound rules per list. 


absolute maximum is 40, and network performance could be affected by any increase. There is also a top end limit of 200 ACLs per VPC.

***

******************************************************************************************************************************************************************************************************************************************************************************************************************
******************************************************************************************************************************************************************************************************************************************************************************************************************

AWS administration

Security and access management

Security is core requirement of any application(on-premise/cloud)
Fundamental service that protects your applications and data from a variety of cyber-attacks, security breaches, accidental or deliberate data deletions, theft and much more.

AWS infrastructure is certified against:
SOC1,2,3
HIPAA
ISO27001
FISMA, DIACAP and FedRAMP 

###IAM
Identifty and access amnagement - Web service to provide secure access control mechanisms for all AWS services.
Login to AWS management console > Security , Identity and compliance
Navigation pane on the left and main dashboard at the right
We can only assign 2 policies per group

### Amazon EC2 and Amazon Elastic Block store

EC2 - Primary web service that provides compute capacity in the cloud.

Compute refers to the computational power required to fulfill your workload

concept of launchin ginstance in AWS:
Amount of virtual h/w
Software loaded on the instance
the two dimensions of  the instance is controlled by instance type and AMI
Enhanced networking reduces the impact of virtualization on network performance by enabling a capability called Single Root I/O Virtualization (SR-IOV)


Bootstrapping
Providing Code to be run on the instance at launch


###ELB - Elastic block storage
While instance store economical way to fullfill appropriate workloads; there limited persistence make it ill suited for  many other workloads

For workloads requiring more durable block storage AWS provides ELB - Elastic Block store
https://www.druva.com/blog/object-storage-versus-block-storage-understanding-technology-differences/



###DB and AWS
In a pefect well architected system, the data base system will need to meet performance demands, availability needs and recoverability characteritics of a system





Name server that loads entire zone is authoritative  to that zone as route 53


Resolvers - client half of DNS client server system

Resolvers take applications request for data in DNS and transalte them into dns queries
Resolver then awaits for response
It may retranmits the query after timeout 
It may fallback to querying a different name serer or different nming service entirely

Reolution is a process by which resolvers and name servers co-operate to locate data stored in DNS


resource records
units of data stored in the DNS nsamespace
in DNS message theyh have binary formay
in zone data file textual format 


***
Amazon Virtual Private Cloud (VPC) ClassicLink allows EC2 instances in the EC2-Classic platform to communicate with instances in a VPC using private IP addresses

### AWS Private link



Allows customers to access services hosted on AWS in high available and scaleable manner, while keeping all the network traffic within AWS network



****Service user **** create interface type VPC endpoints for services that are powered by PrivateLink.

These service endpoints will appear as Elastic Network Interfaces (ENIs) with private IPs in your VPCs.

Once these endpoints are created, any traffic destined to these IPs will get privately routed to the corresponding AWS services.



As a ****service owner**** , you can onboard your service to AWS PrivateLink by establishing a Network Load Balancer (NLB) to front your service

create a PrivateLink service to register with the NLB. 



Amazon Elastic Compute Cloud (EC2), Elastic Load Balancing (ELB), Kinesis Streams, Service Catalog, EC2 Systems Manager, and Amazon SNS.  Support private link



You can have:

Five Amazon VPCs per AWS account per region
Two hundred subnets per Amazon VPC
Five Amazon VPC Elastic IP addresses per AWS account per region
One Internet gateway per VPC
Five virtual private gateways per AWS account per region
Fifty customer gateways per AWS account per region
Ten IPsec VPN Connections per virtual private gateway
***

***



AWS security groups (SGs) are associated with EC2 instances and provide security at the protocol and port access level. 

There are no ‘Deny’ rules. Rather, if there is no rule that explicitly permits a particular data packet, it will be dropped.

100 security groups per VPC. You can request that AWS increases the limit, but you may notice a network performance impact.



There is also a limit of 250 rules per network interface on your instances. With this in mind, you could create five security groups with 50 rules each, or ten security groups with 25 rules in each. As long as you stay below the overall limit of 250. Also, it’s worth noting that you can’t have more than sixteen security groups per network interface.



 	



***

List of services you should know.

Identity and access management -[AWS Identity and Access Management](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html) 

EC2 -[What Is Amazon EC2?](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html) 

EC2 container service-[What is Amazon EC2 Container Service?](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html) 

Lambda-[What Is AWS Lambda?](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) 

Elastic Bean stalk-[What Is AWS Elastic Beanstalk?](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/Welcome.html) 

Virtual private cloud-[What is Amazon VPC?](https://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/VPC_Introduction.html) 

S3 storage-[What Is Amazon S3?](https://docs.aws.amazon.com/AmazonS3/latest/dev/Welcome.html) 

Relational database service-[What Is Amazon Relational Database Service (Amazon RDS)?](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html) 

Dynamo DB-[What Is Amazon DynamoDB?](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html) 

Elasti Cache-[Step 1: Create an ElastiCache Redis Cluster](https://docs.aws.amazon.com/opsworks/latest/userguide/other-services-redis-cluster.html) 

Redshift-[Amazon Redshift – Data Warehouse Solution – AWS](https://aws.amazon.com/redshift/) 

Simple Mail service-[Amazon Simple Email Service (SES) - Cloud Email Sending Service](https://aws.amazon.com/ses/) 

Simple Queue service-[What is Amazon Simple Queue Service?](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html) 

Simple Notification service-[Amazon SNS — Pub/Sub Messaging and Mobile Notifications Service - AWS](https://aws.amazon.com/sns/) 

Simple workflow service-[Amazon Simple Workflow Service](https://docs.aws.amazon.com/amazonswf/latest/apireference/Welcome.html) 

Cloud watch-Amazon CloudWatch - [Cloud & Network Monitoring Services](https://aws.amazon.com/cloudwatch/) 

Cloud trail-[Logging Amazon CloudWatch API Calls in AWS CloudTrail](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/logging_cw_api_calls.html) 

Cloud formation-[AWS CloudFormation - Infrastructure as Code & AWS Resource Provisioning](https://aws.amazon.com/cloudformation/) 

Opswork-AWS OpsWorks – [Configuration Management](https://aws.amazon.com/opsworks/) 

Route 53-Managed Cloud DNS - [Domain Name System - Amazon Route 53 | AWS](https://aws.amazon.com/route53/) 

Cloud front-[What Is Amazon CloudFront?](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html) 

AWS Import/Export-[What Is AWS Import/Export?](https://docs.aws.amazon.com/AWSImportExport/latest/DG/whatisdisk.html) 

Storage Gateway-AWS Storage Gateway – [Hybrid Cloud Storage – Amazon Web Services (AWS)](https://aws.amazon.com/storagegateway/) 
Read each of these services FAQ from the below link. 
Informative video - https://www.youtube.com/watch?v=D6qB7MEFOe0 


***







 
























Revision- style - https://www.youtube.com/watch?v=LDSMIvUuFOE 






***

The IT infrastructure that AWS provides to its customers is designed and managed in alignment with security best practices and a variety of IT security standards
***

When you create a VPC, you must specify an IPv4 CIDR block (a range of private IPv4 addresses). You can optionally assign an IPv6 CIDR block to your VPC and subnets, and assign IPv6 addresses from that block to instances in your subnet.  

* Public IP adress is releases when:
* Instance is stopped or termiinated  
* When you associated elastic IP address to the instance  
* If the public IP address of your instance in a VPC has been released, it will not receive a new one if there is **more than one network interface attached to your instance**   
If your instance's public IP address is released while it has a **secondary private IP address that is associated with an Elastic IP address**, the instance does not receive a new public IP address. 

***
We do not support Elastic IP addresses for IPv6.  

The public IP addressing feature is only available during launch. However, whether you assign a public IP address to your instance during launch or not, you can associate an Elastic IP address with your instance after it's launched.   

It can be useful to assign multiple IP addresses to an instance in your VPC to do the following:

* Host multiple websites on a single server by using multiple SSL certificates on a single server and associating each certificate with a specific IP address.

* Operate network appliances, such as firewalls or load balancers, that have multiple IP addresses for each network interface.

* Redirect internal traffic to a standby instance in case your instance fails, by reassigning the secondary IP address to the standby instance.

  

Every instance in a VPC has a default network interface, called the primary network interface (eth0). **You cannot detach a primary network interface from an instance**.   

Attaching multiple network interfaces to an instance is useful when you want to:

* Create a management network.
* Use network and security appliances in your VPC.
* Create dual-homed instances with workloads/roles on distinct subnets.
* Create a low-budget, high-availability solution.

  

The Elastic Network Adapter (ENA) supports network speeds of up to 100 Gbps for supported instance  

The Elastic Fabric Adapter (EFA) provides all of the functionality of an ENA ENI plus hardware support for applications to communicate directly with the EFA ENI without involving the instance kernel (OS-bypass communication) using an extended programming interface.   

The Intel 82599 Virtual Function interface supports network speeds of up to 10 Gbps for supported instance types.   

***

### VPC peering
https://medium.com/devopslinks/deep-dive-into-aws-vpc-and-vpc-peering-3ea919bd367a 

VPC peering between:  
* 2 or more  VPCs in same account  
* 2 or more  VPCs between 3 accounts
* 2 or more VPCs in different regions  
AWS create peering connection by using existing infrastructure of the VPC   

**Hub and Spoke model **- If the hub goes down, all the communication will be terminated.  

**VPCs are configured as “full mesh**  - If you have more number of VPCs, then it’s difficult to manage them and their routing tables   

Communication over ClassicLink only works if both VPCs in the VPC peering connection are in the same region.   

### VPC peering - same region (https://aws.amazon.com/answers/networking/aws-single-region-multi-vpc-connectivity/) 
* high-level connectivity options for multiple VPCs within the same AWS Region using VPC peering or AWS Direct Connect connections.   

_**Partially meshes network (VPC peering)**_
* common strategy for customers who have a central VPC that contains shared resources.  
* hub-and-spoke formation. 
* This option is best suited for customers with the following use case/requirements:
1. They do not require full connectivity between all the VPcs.  
1. Central VPC to host shared resources- like central repo or AD. 
1. They require fewer than 125 peering connections per VPC. 
1. They have a business need to allow other AWS customers to connect to their VPC, such as a SaaS provider who wants to share resources with customers.
 
  
_**Fully Meshed VPC Peers**_ 
This option is best suited for customers with the following use case/requirements:

1. Their AWS resources are logically separated across different VPCs for each business or IT unit, but different departments might need to be able to route to any other group’s resources. For example, finance and accounting departments often require access to one another’s data.
1. They require fewer than 125 peering connections per VPC. (Consider using AWS Direct Connect, especially if you have an existing relationship with an AWS Direct Connect provider.)
1. There is no one centralized shared-services VPC to serve as a hub for hosting shared resources.


_**VPCs Connected with AWS Direct Connect**_

customers who need to connect a **high number of VPCs** to a **central VPC or to on-premises resources**, or who **already have** an **AWS Direct Connect connection** in place. 
ability to incorporate transitive routing into their network design. 

For example, if VPC A and VPC B are both connected to an on-premises network using AWS Direct Connect connections, then the two VPCs can be connected to each other via AWS Direct Connect.  

They need to create more than 125 connections per VPC.  

Transit VPC
This approach uses customer-managed Amazon Elastic Compute Cloud (Amazon EC2) VPN instances in a dedicated transit VPC with an Internet gateway. The EC2 instances initiate the VPN connections and route traffic between multiple VPCs and shared-services VPCs. The spoke VPCs can leverage VPC peering to circumvent the transit VPC, providing more scalable, direct access between VPCs.

This design requires the customer to deploy, configure, and manage EC2-based VPN appliances, which will result in additional EC2, and potentially third-party product and licensing charges. Therefore, it is best suited for customers who have already implemented a transit VPC and want to leverage it to manage more advanced connection types, such as inter-region connectivity, or multi-VPC connectivity to on-premises resources.

Note that this design will generate additional data transfer charges for traffic traversing the transit VPC: data is charged when it is sent from a spoke VPC to the transit VPC, and again from the transit VPC to the on-premises network or a different AWS Region.  


***

### VPC sharing
VPC sharing allows customers to **share subnets** with **other AWS accounts** within the **same AWS Organization**. 
***

https://medium.com/tensult/aws-transit-gateway-1c7bb1ef702b

https://medium.com/tensult/vpc-peering-26346a4c0b9c

https://medium.com/tensult/transit-vpc-7301ac57240a


Using peering connection you had to implement a full mesh topology with the AWS VPC’s to make communication between each other. In VPC Peering you can’t create or connect VPN connections with an on-premises network.

In Transit VPC concept you need to launch an AWS Marketplace VPN Appliance to the EC2 instance and connect all the network (VPC’s and on-premises) to the VPN Appliance using the VPN connection. 