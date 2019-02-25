



If you can balance the load of traffic inbound from the Internet, you don’t need EIPs. You can place instances behind Elastic Load Balancing.

For outbound (to the Internet) access, for example to fetch software updates or to access data on AWS public services, such as Amazon S3, you can use a NAT instance to provide masquerading for outgoing connections. No EIPs are required.

With AWS Direct Connect(only provides link, no security), you can establish a connection to your Amazon VPC using private peering with AWS over dedicated links, without using the Internet. You can opt to not use IPSec (provides security- encryption)in this case, subject to your data protection requirements.

https://d1.awsstatic.com/whitepapers/Security/AWS_Security_Best_Practices.pdf

AWS provides a global secure infrastructure and foundation compute, storage, networking and database  services, as well as higher level services.



AWS provides a range of security services  and features that AWS customers can use to secure their assets. 



AWS customers are responsible for protecting the confidentiality, integrity, and availability of their data in the cloud



Shared security model for infrastructure services  like EC2- 



AWS Is responsible for Facilities, physical security, network infrastructure,  Virtualization infrastructure

Customer is responsible for AMIs, OS,  Applications, Data in transit, data in rest,  Data stores, Credentials, Policies and configuration







Components of AWS secure global infrastructure

## IAM



IAM service is one component of the AWS secure global infrastructure.  

With IAM, you can centrally manage users, security credentials such as passwords, access keys, and permissions policies that control 

which AWS services and resources users can access



Access key == access key id and secret access key

AM users 

can be a person, service, or application that needs access to your AWS  resources through the management console, CLI, or directly via APIs.



You can create fine-grained permissions to resources under your AWS account, apply them to  groups you create, and then assign users to those groups.



IAM groups are collections of IAM users in one AWS account. 

You can provide each IAM group with permissions  to access AWS  resources by assigning one or more IAM policies. All policies assigned to an IAM  group are inherited by the IAM users who are members of the group.



You can create IAM groups on a functional, organizational, or geographic basis,or by project, or on any other basis where IAM users need to access similar AWS resources to do 

their jobs. 



IAM roles and temporary security credentials address these use cases. 



IAM roles and temporary security credentials address these use cases. An IAM  role lets you define a set of permissions to access the resources that a user or  service needs, but the permissions are not attached to a specific IAM user or  group. Instead, IAM users, mobile and EC2 -based applications, or AWS services  (like Amazon EC2) can programmatically assume a role. Assuming the role  returns temporary security credentials that the user or application can use to  make for programmatic requests to AWS. 



cross-account access.



Identity federation - 

Identify broker that sits between your corporate users and AWS resources to  manage authentication and authorization  process without a need to create  all your users as IAM users in AWS

User  accesses identity broker application, IBA authenticates  user against corporate identity store, identity broker application has permissions to access AWS security token service to request temporary security credentials.



### Securing data in rest as well as transit



You provide resource authorization using resource  policies or capability policies

Resource policy - In this model the policy is attached directly to the resource and describes 

who can do what with the resource.



Capability - Capability policies define what capabilities 

(actions) the user is allowed or denied to perform. 

They can override resource-based policies permissions by explicitly denying them.



An  individual user’s effective permissions is the union of a resources policies  and the capability permissions granted directly or through group membership





leverage server-side encryption with AWS key management and storage capabilities.



Hardware security models (save keys)







### Regions , AZs and endpoints



Regions - manage network latency and regulatory compliance

AZ designed for fault isolation



For example, Amazon RDS provides  RDS security groups, and Amazon EMR allows you to manage firewall rules  through Amazon EC2 security groups for Amazon EMR instances.





security groups: They provide stateful firewalls forAmazon EC2 instances at the hypervisor level. You can apply multiple security groups to a single instance, and to a single ENI.



VPC Flow Logs provides further visibility as it enables you to capture  information about the IP traffic going to and from network interfaces in  your VPC



Amazon VPC provides not only isolation from other customers in the private  cloud, it provides layer 3 (Network Layer IP routing) isolation from the Internet  as well. 