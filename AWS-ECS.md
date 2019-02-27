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



