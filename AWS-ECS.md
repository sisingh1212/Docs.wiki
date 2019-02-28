Highly **scalable and high performance** **CONTAINER MANAGEMENT SERVICE** which supports docker  on a **managed cluster of EC2 instances**.  

Eliminates the need of you to install, operate and scale your won cluster management infrastructure.  

With simple API calls, you can launch and stop container-enabled applications, query the complete state of your cluster, and access many familiar features like security groups, Elastic Load Balancing, EBS volumes and IAM roles.   

use Amazon ECS to **schedule** the **placement of containers** **across your cluster** based on your **resource needs and availability requirements**.   
also integrate your own scheduler or third-party schedulers to meet business or application specific requirements  

Amazon ECS lets you schedule long-running applications, services, and batch processes using Docker containers.    

Simple APIs let you integrate and use your own schedulers or connect Amazon ECS into your existing software delivery process.  


***

Elastic beanstalk versus ECS  
Amazon ECS directly if you want more fine-grained control for custom application architectures.  

Elastic Beanstalk will automatically handle all the details such as provisioning an Amazon ECS cluster, balancing load, auto-scaling, monitoring, and placing your containers across your cluster. Elastic Beanstalk is ideal if you want to leverage the benefits of containers but just want the simplicity of deploying applications from development to production by uploading a container image.  

AWS Lambda is an event-driven task compute service.  

***

Task definition:  

Tasks allow you to define a set of containers that:
* you would like to be placed together (or part of the same placement decision), 
* their properties, and how they may be linked.   

Tasks include all the information that Amazon ECS needs to make the placement decision. To launch a single container, your Task Definition should only include one container definition.  

The Amazon ECS Service scheduler can manage long-running applications and services  

The Service scheduler helps you maintain application availability and allows you to scale your containers up or down to meet your application's capacity requirements.   

The Service scheduler allows you to distribute traffic across your containers using Elastic Load Balancing.   

 Amazon ECS will automatically register and deregister your containers from the associated load balancer.  

You can scale your application up and down by changing the number of containers you want the service to run. You can update your application by changing its definition or using a new image.   

It is possible to associate a **service on Amazon ECS** to an **Application Load Balancer (ALB)** (dynamic port mapping)for the Elastic Load Balancing (ELB) service. The **ALB supports** a **target group** that contains a **set of instance ports**. You can specify a **dynamic port in the ECS task definition** which gives the container an unused port when it is scheduled on the EC2 instance. The ECS scheduler will automatically add the task to the Application Load Balancer’s target group using this port.  

Q: Does Amazon ECS support batch jobs?

Yes. You can use Amazon ECS Run task to run one or more tasks once. Run task starts the task on an instance that meets the task’s requirements including CPU, memory and ports.  

Q: How can I configure my container instances to pull from Amazon Elastic Container Registry?

Amazon ECR is integrated with Amazon ECS allowing you to easily store, run, and manage container images for applications running on Amazon ECS. All you need to do is specify the Amazon ECR repository in your Task Definition and attach the AmazonEC2ContainerServiceforEC2Role to your instances. Then Amazon ECS will retrieve the appropriate images for your applications.  

With Fargate, the concept of server provisioning, cluster management, and orchestration completely goes away.   

Amazon ECS uses containers provisioned by Fargate to automatically scale, load balance, and manage scheduling of your containers for availability, providing an easier way to build and operate containerized applications.  

Customers who **require greater control of their EC2 instances** to support **compliance and governance** requirements or **broader customization option**s can choose to use **ECS without Fargate** to launch EC2 instances.  

Q: How does Amazon ECS isolate containers belonging to different customers?

Amazon ECS schedules containers for execution on customer-controlled Amazon EC2 instances or with AWS Fargate and builds on the same isolation controls and compliance that are available for EC2 customers. Your compute instances are located in a Virtual Private Cloud (VPC) with an IP range that you specify. You decide which instances are exposed to the Internet and which remain private.

    Your EC2 instances use an IAM role to access the ECS service.
    Your ECS tasks use an IAM role to access services and resources.
    Security Groups and networks ACLs allow you to control inbound and outbound network access to and from your instances.
    You can connect your existing IT infrastructure to resources in your VPC using industry-standard encrypted IPsec VPN connections.
    You can provision your EC2 resources as Dedicated Instances. Dedicated Instances are Amazon EC2 Instances that run on hardware dedicated to a single customer for additional isolation.  

Q: Can I apply additional security configuration and isolation frameworks to my container instances?

Yes. As an Amazon EC2 customer, you have root access to the operating system of your container instances, enabling you to take ownership of the operating system’s security settings as well as load and configure additional software components for security capabilities such as monitoring, patch management, log management and host intrusion detection.  

Yes. Customers can configure their container instances to access a private Docker image registry within a VPC or a registry that’s accessible outside a VPC  

need to create an IAM role for your task, using the 'Amazon EC2 Container Service Task Role’ service role and attaching a policy with the required permissions. When you create a new task definition or a task definition revision you can then specify a role by selecting it form the ’Task Role’ drop-down or using the ‘taskRoleArn’ filed in the JSON format.  

 Monthly Uptime Percentage of at least 99.99% for Amazon ECS.  

***

### User guide:
Amazon ECS can be used to create a consistent deployment and build experience, manage, and scale batch and Extract-Transform-Load (ETL) workloads, and build sophisticated application architectures on a microservices model.  

* Amazon ECS is regional service.  
* You can create AMAzon clusters  within new and existing  VPC.  
* you can define task definitions and services that specify which Docker container images to run across your clusters.   
* Container images are stored in and pulled from container registries, which may exist within or outside of your AWS infrastructure.   
* A Docker container is a standardized unit of software development, containing everything that your software application needs to run: code, runtime, system tools, system libraries, etc.  
* ontainers are created from a read-only template called an image.

Images are typically built from a Dockerfile, a plain text file that specifies all of the components that are included in the container. These images are then stored in a registry from which they can be downloaded and run on your cluster. For more information about container technology,  

### Task definition:
The task definition is a text file, in JSON format, that describes one or more containers, up to a maximum of ten, that form your application. It can be thought of as a blueprint for your application.  

Task definition parameter example:
* which launch type to use, 
* which ports should be opened for your application, 
* and what data volumes should be used with the containers in the task.  

Tasks and sceduling:
**A task** is instantiation of task definition   within a cluster 
Each task that uses the Fargate launch type has it's own isolation boundary and does not share the underlying kernel, CPU resources, memory resources, or elastic network interface with another task.   

The **Amazon ECS task scheduler** is responsible for placing tasks within your cluster.
When you run tasks using Amazon ECS, you place them on a cluster, which is a logical grouping of resources.   

**When using the Fargate launch type with tasks within your cluster, Amazon ECS manages your cluster resources. When using the EC2 launch type, then your clusters are a group of container instances you manage.**  

An Amazon ECS container instance is an Amazon EC2 instance that is running the Amazon ECS container agent.   

The ECS container agent runs on each infrastructure resource within an Amazon ECS cluster. It sends information about the resource's current running tasks and resource utilization to Amazon ECS, and starts and stops tasks whenever it receives a request from Amazon ECS. 

ECS related services:
*  AWS IAM - can be used to control access to  container instance level using iAM roles and  tas level using IAM task roles.  
* Amazon EC2 auto scaling
1. Auto Scaling is a web service that enables you to automatically scale out or in your tasks based on user-defined policies, health status checks, and schedules.
2. You can use Auto Scaling with a Fargate task within a service to scale in response to a number of metrics or with an EC2 task to scale the container instances within your cluster.   

* ELB - Elastic Load Balancing automatically distributes incoming application traffic across the tasks in your Amazon ECS service.  
* You can use Elastic Load Balancing to create an endpoint that balances traffic across services in a cluster.  
* ECR - Amazon ECR is a managed AWS Docker registry service that is secure, scalable, and reliable. Amazon ECR supports private Docker repositories with resource-based permissions using IAM so that specific users or tasks can access repositories and images.   
* AWS Cloud formation - AWS CloudFormation gives developers and systems administrators an easy way to create and manage a collection of related AWS resources, provisioning and updating them in an orderly and predictable fashion. You can define clusters, task definitions, and services as entities in an AWS CloudFormation script.   


In addition to using the AWS CLI to access Amazon ECS resources, you can use the Amazon ECS CLI, which provides high-level commands to simplify creating, updating, and monitoring clusters and tasks from a local development environment using Docker Compose.   

For tasks using the EC2 launch type, you can create an IAM role that allows the agent to know which account it should register your container instances with. When you launch a container instance with the Amazon ECS-optimized AMI provided by Amazon using this role, the agent automatically registers the container instance into your default cluster.  

The Amazon ECS container agent also makes calls to the Amazon EC2 and Elastic Load Balancing APIs on your behalf, so container instances can be registered and deregistered with load balancers.  

 This requirement applies to any Amazon ECS service that you plan to use with a load balancer. This role is referred to as the Amazon ECS service scheduler IAM role.   

For tasks using the Fargate launch type, you can create an IAM role that allows the agent to pull container images from Amazon ECR or to use the awslogs log driver, which is currently the only supported logging option for this launch type. This role is referred to as the Amazon ECS task execution IAM role.  

If your account supports Amazon EC2 Classic in a region, then you do not have a default VPC in that region.   

Amazon ECS container instances do not require any inbound ports to be open. However, you might want to add an SSH rule so you can log into the container instance and examine the tasks with Docker commands. You can also add rules for HTTP and HTTPS if you want your container instance to host a task that runs a web server. Container instances do require external network access to communicate with the Amazon ECS service endpoint. Complete the following steps to add these optional security group rules.  

One of the  following should be true:
Your user has administrator access.
Your user has the IAM permissions to create a service role. 
A user with administrator access has manually created the task execution role so that it is available on the account to be used.   

**Fargate task definitions require that the network mode is set to awsvpc**
