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