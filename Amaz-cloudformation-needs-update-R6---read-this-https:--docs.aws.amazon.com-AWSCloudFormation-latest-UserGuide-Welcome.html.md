## AWS Clouformation

Easy way to create and manage a colletion of AWS resources   
Allows orderly and predicatble provisioning and updating of resources   
Allows you to version control your AWS infra   
Deploy and update stacks using console, command line or API   
You only pay for the resorces you create   

Template-Driven Provisioning
***

### AWS  Cloudformation vs Elastic beanstalk

Elastic Beanstalk is intended to make developers' lives easier. CloudFormation is intended to make systems engineers' lives easier.

 It's simply a way to define all the resources needed for deployment in a huge JSON file. So a CloudFormation template might actually create two ElasticBeanstalk environments (production and staging), a couple of ElasticCache clusters, a DyanmoDB table, and then the proper DNS in Route53. I then upload this template to AWS, walk away, and 45 minutes later everything is ready and waiting. 
***

**Stack creation options: RPMCOM**
Resource(Mandatory)
P- Parameter - Dynamic input
M - Mapping
C - Conditional
O- Output
M - Matadata
***
### Cloudformation
AWS CloudFormation is a service that gives developers and businesses an easy way to create a collection of related AWS resources and provision them in an orderly and predictable fashion.


AWS CloudFormation automates and simplifies the task of repeatedly and predictably creating groups of related resources that power your applications. Creating and interconnecting all resources your application needs to run is now as simple as creating a single EC2 or RDS instance.


These services are designed to complement each other. AWS Elastic Beanstalk provides an environment to easily deploy and run applications in the cloud. It is integrated with developer tools and provides a one-stop experience for you to manage the lifecycle of your applications. AWS CloudFormation is a convenient provisioning mechanism for a broad range of AWS resources. It supports the infrastructure needs of many different types of applications such as existing enterprise applications, legacy applications, applications built using a variety of AWS resources and container-based solutions (including those built using AWS Elastic Beanstalk).
AWS CloudFormation supports Elastic Beanstalk application environments as one of the AWS resource types. This allows you, for example, to create and manage an AWS Elastic Beanstalk–hosted application along with an RDS database to store the application data. In addition to RDS instances, any other supported AWS resource can be added to the group as well.


AWS CloudFormation introduces two concepts: 
****The template**** -  a JSON or YAML-format, text-based file that describes all the AWS resources you need to deploy to run your application and 

****The stack**** - The set of AWS resources that are created and managed as a single unit when AWS CloudFormation instantiates a template.


AWS CloudFormation custom resources enable management of additional AWS and non-AWS resources.


Yes. AWS CloudFormation does not get in the way; you retain full control of all elements of your infrastructure. You can continue using all your existing AWS and third-party tools to manage your AWS resources.


Yes. CloudFormation supports creating VPCs, Subnets, Gateways, Route Tables and Network ACLs as well as creating resources such as Elastic IPs, Amazon EC2 Instances, EC2 Security Groups, Auto Scaling Groups, Elastic Load Balancers, Amazon RDS Database Instances and Amazon RDS Security Groups in a VPC.


Each AWS CloudFormation account is limited to a maximum of 200 stacks. 

*******

### Stacksets
![ss](https://github.com/sisingh1212/Docs/blob/master/stacksets.png)
***

https://iaasacademy.com/aws-certified-developer-associate-exam/amazon-cloudformation-exam-tips/
***
http://jayendrapatil.com/aws-cloudformation/

***

When you delete a stack the default action includes the deletion of resources that was launched with that stack. If you need to keep a resource even after deleting a stack, you can define a **DeletionPolicy attribute** for each resource that you retain.

*** 
Rollbacks are enabled by default so that if your deployment fails, CloudFormation will attempt a rollback.