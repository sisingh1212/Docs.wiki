AWS Directory Service provides multiple ways to use **Amazon Cloud Directory** and **Microsoft Active Directory (AD) with other AWS services**.
***
**AWS Directory Service** provides multiple directory choices for customers who want to use existing Microsoft AD or Lightweight Directory Access Protocol (LDAP)–aware applications in the cloud.  

Select AWS Directory Service for Microsoft Active Directory (Standard Edition or Enterprise Edition) if you **need an actual Microsoft Active Directory in the AWS Cloud that supports Active Directory–aware workloads**, or AWS applications and services such as **Amazon WorkSpaces and Amazon QuickSight,** or you need LDAP support for Linux applications.

* It enables you to migrate a broad range of Active Directory–aware applications to the AWS Cloud
* It also supports AWS managed applications and services including Amazon WorkSpaces, Amazon WorkDocs, Amazon QuickSight, Amazon Chime, Amazon Connect, and **Amazon Relational Database Service for Microsoft SQL Server**.  

* AWS Managed Microsoft AD also supports f**ederated use cases** using Active Directory credentials.  

* Because Active Directory is an LDAP directory, you can also **use AWS Managed Microsoft AD for Linux Secure Shell (SSH) authentication** and for other **LDAP-enabled applications**. 

**Standard Edition**: 5000 users
**Enterprise**: Enterprise applications

AWS Managed Microsoft AD is your best choice if you need actual Active Directory features to support AWS applications or Windows workloads, including Amazon Relational Database Service for Microsoft SQL Server. It's also best if you want a standalone AD in the AWS Cloud that **supports Office 365** or you need an **LDAP directory to support your Linux applications**. 



***
https://aws.amazon.com/blogs/security/how-to-connect-your-on-premises-active-directory-to-aws-using-ad-connector/
Use AD Connector if you only need to **allow your on-premises users to log in to AWS applications and services with their Active Directory credentials**.   
You can also use AD Connector to **join Amazon EC2 instances to your existing Active Directory domain**. 

 With AD Connector , you can simply add one service account to your Active Directory. AD Connector also eliminates the need of directory synchronization or the cost and complexity of hosting a federation infrastructure.  

When users log in to the AWS applications, AD Connector forwards sign-in requests to your on-premises Active Directory domain controllers for authentication.  

AD Connector also allows your users to access the AWS Management Console and manage AWS resources by logging in with their existing Active Directory credentials. **AD Connector is not compatible with RDS SQL Server. **

When AD Connector is configured, the trust allows you to:

* Sign in to AWS applications such as Amazon WorkSpaces, Amazon WorkDocs, and Amazon WorkMail by using your Active Directory credentials.
* Seamlessly join Windows instances to your Active Directory domain either through the Amazon EC2 launch wizard or programmatically through the EC2 Simple System Manager (SSM) API.
* Provide federated sign-in to the AWS Management Console by mapping Active Directory identities to AWS Identity and Access Management (IAM) roles.  



This helps you consistently enforce your security policies, such as password expiration, password history, and account lockouts, whether users are accessing resources on premises or in the AWS Cloud. 

As such, in order to use AD Connector you would need to have a VPN connection or Direct Connect to provide connectivity back to your data center.   
https://theithollow.com/2018/04/23/aws-directory-service-ad-connector/  

**AD Connector is your best choice when you want to use your existing on-premises directory with compatible AWS services.**
***

Use Simple AD if you need a **low-scale, low-cost directory with basic Active Directory compatibility** that supports Samba 4–compatible applications, or you need LDAP compatibility for LDAP-aware applications.   
Simple AD only supports internal, un-encrypted traffic over port 389.  



Simple AD is a Microsoft Active Directory–compatible directory from AWS Directory Service that is powered by Samba 4 
Simple AD supports basic Active Directory features such as **user accounts**, **group memberships**, **joining a Linux domain or Windows based EC2 instances**, **Kerberos-based SSO** , and **group policies**. AWS provides monitoring, daily snap-shots, and recovery as part of the service.   

This service still allows you to **use Kerberos authentication** and manage users and computers as well as provide DNS services. 

Simple AD is a standalone directory in the cloud, where you create and manage user identities and manage access to applications. 

You can also sign in to the AWS Management Console with Simple AD user accounts and to manage AWS resources. 

Simple AD does not support **multi-factor authentication (MFA), trust relationships, DNS dynamic update, schema extensions, communication over LDAPS, PowerShell AD cmdlets, or FSMO role transfer.** Simple AD is not compatible with RDS SQL Server.

Small can handle about 500 users or 2000 objects and Large supports up to 5000 users or 20,000 objects.  

You can use Simple AD as a standalone directory in the cloud to support Windows workloads that need basic AD features, compatible AWS applications, or to support Linux workloads that need LDAP service.   

https://theithollow.com/2018/04/16/aws-directory-service-simple-ad/

***
Use Amazon Cloud Directory if you need a **cloud-scale directory** to share and control access to **hierarchical data between your applications**

Amazon Cloud Directory is a cloud-native directory that can store hundreds of millions of application-specific objects with multiple relationships and schemas. Use Amazon Cloud Directory if you need a highly scalable **directory store for your application’s hierarchical data**.

Amazon Cloud Directory is a great choice when you need to build application directories such as **device registries, catalogs, social networks, organization structures, and network topologies**


***
Use Amazon Cognito if you develop **high-scale SaaS applications** and need a **scalable directory** to manage and authenticate your subscribers and **that works with social media identities.**   

Amazon Cognito is a user directory that adds sign-up and sign-in to your mobile app or web application using Amazon Cognito User Pools. 

You can also use Amazon Cognito when you need to create custom registration fields and store that metadata in your user directory. This fully managed service scales to support hundreds of millions of users. 

https://hackernoon.com/aws-cognito-user-pools-or-identity-pools-what-do-i-use-to-secure-my-api-1d69cfbe99e1

***
 configure a trust relationship between AWS Managed Microsoft AD in the AWS Cloud and your existing on-premises Microsoft Active Directory, providing users and groups with access to resources in either domain, using single sign-on (SSO).   

These include the ability to grant your users access to external cloud applications and allow your on-premises AD users to manage and have access to resources in the AWS Cloud.   

When you share your AWS Managed Microsoft AD directory with another AWS account, you can use the Amazon EC2 console or AWS System Manager (SSM) to seamlessly join your instances from any Amazon VPC within the account and AWS Region.  

You can seamlessly join an EC2 instance to your directory domain when the instance is launched using the Amazon EC2 Systems Manager.   This option is only available for Windows instances. Linux instances must be manually joined to the directory as explained in Manually Join a Linux Instance.   
https://docs.aws.amazon.com/directoryservice/latest/admin-guide/directory_simple_ad.html  

***
https://www.youtube.com/watch?v=AoHo47Hl2t0 
AD connector is a proxy, seamless domain join
Managed AD - use with RDS SQL server
Trust model

AWS Directory Service provides multiple ways to **use Microsoft Active Directory with other AWS services**. You can choose the directory service with the features you need at a cost that fits your budget:

* **AWS Directory Service for Microsoft Active Directory **is a feature-rich managed Microsoft Active Directory hosted on the AWS cloud. AWS Managed Microsoft AD is your best choice if you **have more than 5,000 users** and **need a trust relationship set up between an AWS hosted directory and your on-premises directories**.

* AD Connector simply connects your existing on-premises Active Directory to AWS. AD Connector is your best choice when you want to use your existing on-premises directory with AWS services.

* Simple AD is an inexpensive Active Directory–compatible service with the common directory features. In most cases, Simple AD is the least expensive option and your best choice if you have 5,000 or fewer users and don’t need the more advanced Microsoft Active Directory features.

You got on premises directory and users
Create managed directory in cloud

Create trust :
* Trusting AWS cloud AD
* Trusted - on premise

Allows on premise users to access could not vice versa 

Manage AD user is  used for  authorization
On premise AD for use administration and group management 

Forest trust (not included tree). 
Domain trust can go to the tree domain, or go directly to the child trust 
Mixed trust - go to root of forest and from there  create  domino trust to the tree 

**if you have AD in on premise physically, u might add an instance in vpc and have it replicate to  on premise directory  so if anything happens to direct connect or vpn connection fails, u can still use AD**

https://www.youtube.com/watch?v=AoHo47Hl2t0  
Log forwarding to cloud watch ****

Only one relationship can be set up between these two domains. If for example, you want to change the trust direction to one-way, you would first need to delete this existing trust relationship and create a new one.
