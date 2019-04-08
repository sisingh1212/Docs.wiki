https://aws.amazon.com/ecs/resources/#Demo_videos  

Highly **scalable and high performance** **CONTAINER MANAGEMENT SERVICE** which supports docker  on a **managed cluster of EC2 instances**.

***
ECS agent and ECS config file
Use ECS ready AMI(which still needs config file)  
ECS config file - /etc/ecs/ecs.config  
1. ECS_Cluster - to which cluster it belongs
1.ECS_ENgine_Auth_Data - Private repository
1. ECS_aVailable_Logging Driver - data needs to be send to cloudwatch
1. ECS_ENABLR_TASK_IAM_Role  

***  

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

The **Service scheduler** helps you **maintain application availability** and allows you to scale your containers up or down to meet your application's capacity requirements.   

The Service scheduler allows you to distribute traffic across your containers using Elastic Load Balancing.   

 Amazon ECS will automatically register and deregister your containers from the associated load balancer.  

You can scale your application up and down by changing the number of containers you want the service to run. You can update your application by changing its definition or using a new image.   

It is possible to associate a **service on Amazon ECS** to an **Application Load Balancer (ALB)** (dynamic port mapping)for the Elastic Load Balancing (ELB) service. The **ALB supports** a **target group** that contains a **set of instance ports**. You can specify a **dynamic port in the ECS task definition** which gives the container an unused port when it is scheduled on the EC2 instance. The ECS scheduler will automatically add the task to the Application Load Balancer’s target group using this port.  

Q: Does Amazon ECS support batch jobs?

Yes. You can use Amazon ECS Run task to run one or more tasks once. Run task starts the task on an instance that meets the task’s requirements including CPU, memory and ports.  

Q: How can I configure my container instances to pull from Amazon Elastic Container Registry?

Amazon ECR is integrated with Amazon ECS allowing you to easily store, run, and manage container images for applications running on Amazon ECS. All you need to do is specify the Amazon ECR repository in your Task Definition and attach the AmazonEC2ContainerServiceforEC2Role to your instances. Then Amazon ECS will retrieve the appropriate images for your applications.  

With Fargate, the concept of server provisioning, cluster management, and orchestration completely goes away.   

Amazon ECS uses containers provisioned by Fargate to **automatically scale**, **load balance**, and **manage scheduling** of your containers for availability, providing an easier way to build and operate containerized applications.  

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
* A Docker container is a standardized unit of software development, containing everything that your software application needs to run: **code, runtime, system tools, system libraries** , etc.  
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
When you run your tasks and services with the Fargate launch type, you package your application in containers, specify the CPU and memory requirements, define networking and IAM policies, and launch the application.   

Fargate task definitions require that you specify CPU and memory at the task level.   

Fargate task definitions only support the awslogs log driver for the log configuration.  

Clusters can contain tasks using both the Fargate and EC2 launch types.   

When a task reaches its scheduled retirement date, it is stopped or terminated by AWS. If the task is part of a service, then the task is automatically stopped and the service scheduler starts a new one to replace it. If you are using standalone tasks, then you receive notification of the task retirement.  

### Amazon ECS cluster:  

* Logical grouping of task or services.
* If you are running tasks or services that use the EC2 launch type, a cluster is also a grouping of container instances.  
* When you first use Amazon ECS, a default cluster is created for you, but you can create multiple clusters in an account to keep your resources separate.   

Clusters are:
* Region specific
* Clusters can contain tasks using both  Fargate and EC2 launch types.  
* For tasks using the EC2 launch type, clusters can contain multiple different container instance types, but each container instance may only be part of one cluster at a time.   
* create custom IAM policies for your clusters to allow or restrict user access to specific clusters.  


If you do not launch your container instance with the proper IAM permissions, your Amazon ECS agent does not connect to your cluster.  

Clusters with Fargate tasks can be scaled using Service Auto Scaling.   

### ECS container instance:  
An Amazon ECS container instance is an Amazon EC2 instance that is running the Amazon ECS container agent and has been registered into a cluster. When you run tasks with Amazon ECS, your tasks using the EC2 launch type are placed on your active container instances.   

Container instance concepts:
* Must be running ECS container agent  to register into one of the clusters.  
* If you are using an Amazon ECS-optimized AMI, the agent is already installed.  
* Because the Amazon ECS container agent makes calls to Amazon ECS on your behalf, you must launch container instances with an IAM role that authenticates to your account and provides the required resource permissions.   

* If any of the containers associated with your tasks require external connectivity, you can map their network ports to ports on the host Amazon ECS container instance so they are reachable from the internet. Your container instance security group must allow inbound access to the ports you want to expose.   

Container instances need external network access to communicate with the Amazon ECS service endpoint, so if your container instances do not have public IP addresses, then they must use network address translation (NAT) to provide this access.   

Because each container instance has unique state information that is stored locally on the container instance and within Amazon ECS  
You should not deregister an instance from one cluster and re-register it into another. To relocate container instance resources, we recommend that you terminate container instances from one cluster and launch new container instances with the latest Amazon ECS-optimized Amazon Linux 2 AMI in the new cluster.   

You cannot stop a container instance and change its instance type. Instead, we recommend that you terminate the container instance and launch a new container instance with the desired instance size and the latest Amazon ECS-optimized Amazon Linux 2 AMI in your desired cluster.   

***
Container instance life cycle:
* When the Amazon **ECS container agent registers** an instance into **your cluster**, the container instance reports its **status as ACTIVE** and its agent **connection status as TRUE**.  
* This container instance can accept run task requests.   
* If you stop (not terminate) an Amazon ECS container instance, the status remains ACTIVE, but the agent connection status transitions to FALSE within a few minutes. Any tasks that were running on the container instance stop. If you start the container instance again, the container agent reconnects with the Amazon ECS service, and you are able to run tasks on the instance again.   

* If you change the status of a container instance to DRAINING, new tasks are not placed on the container instance. Any service tasks running on the container instance are removed, if possible, so that you can perform system updates.   
* If you deregister or terminate a container instance, the container instance status changes to INACTIVE immediately, and the container instance is no longer reported when you list your container instances. However, you can still describe the container instance for one hour following termination. After one hour, the instance description is no longer available.   

ecsInstanceRole

An initialization and nanny process to run and monitor the Amazon ECS agent. The Amazon ECS-optimized AMIs use the ecs-init RPM to manage the agent.  

If your container instance was not launched using an Amazon ECS-optimized AMI, you can install the Amazon ECS container agent manually  

***

### Logging:
You can configure your container instances to send log information to CloudWatch Logs.   
* you must create an IAM policy to allow your container instances to use the CloudWatch Logs APIs, and then you must attach that policy to ecsInstanceRole.   
* After you have added the ECS-CloudWatchLogs policy to your ecsInstanceRole, you can install the CloudWatch Logs agent on your container instances.  

There are times when you might need to remove a container instance from a cluster; for example, to perform system updates, update the Docker daemon, or scale down the cluster size. Container instance draining enables you to remove a container instance from a cluster without impacting tasks in your cluster.  

When you set a container instance to DRAINING, Amazon ECS prevents new tasks from being scheduled for placement on the container instance.  

ttach the AmazonEC2RoleforSSM managed policy to your container instance role so that instances launched with this role can use Run Command.  

When you are finished with a container instance, you can deregister it from your cluster.   If you have tasks running on the container instance when you deregister it, these tasks remain running until you terminate the instance or the tasks stop through some other means. 

Any containers in orphaned service tasks that are registered with a Classic Load Balancer or an Application Load Balancer target group are deregistered. They begin connection draining according to the settings on the load balancer or target group. 

If you terminate a running container instance with a connected Amazon ECS container agent, the agent automatically deregisters the instance from your cluster. Stopped container instances or instances with disconnected agents are not automatically deregistered when terminated.   

**The Amazon ECS container agent is only supported on Amazon EC2 instances**.   
The Amazon ECS container agent is included in the Amazon ECS-optimized AMIs, but you can also install it on any Amazon EC2 instance that supports the Amazon ECS specification.   


The Amazon ECS container agent is installed on the AWS managed infrastructure used for tasks using the Fargate launch type.  

The Amazon ECS container agent can authenticate with private registries, including Docker Hub, using basic authentication. When you enable private registry authentication, you can use private Docker images in your task definitions. This feature is only supported by tasks using the EC2 launch type.   

Another method of enabling private registry authentication uses AWS Secrets Manager to store your private registry credentials securely and then reference them in your container definition. This allows your tasks to use images from private repositories. This method supports tasks using either the EC2 or Fargate launch types.  

cat $ECS_CONTAINER_METADATA_FILE  

Container metadata Metadata - This feature is disabled by default.  

To view container instance metadata - curl -s http://localhost:51678/v1/metadata | python -mjson.tool  

You can configure your Amazon ECS container instances to use an HTTP proxy for both the Amazon ECS container agent and the Docker daemon. This is useful if your container instances do not have external network access through an Amazon VPC internet gateway, NAT gateway, or instance.   

### Parameters to define in task definition
ICL mein DON LOG CON COMMAND VOl ROle
I- Which docker image to run for each continaer in the task    
C - CPU and memory for each task or for each container within the task  
L -  Launch type to use  
DON - **DO**cker **N**etworking mode to use
LOG - Logging configuration to use  
CON - If the task should continue if the  continae rfinished r fails  
COmmand - command the conatiner shouod run   when it is started  
Vol - data volumes that should be used with containers  
ROle - IAM role that your task should use  


n your services, you can associate containers with Elastic Load Balancing load balancers.  

The Docker networking mode to use for the containers in the task. The valid values are **none, bridge, awsvpc, and host**. The default Docker network mode is **bridge**.

The host and awsvpc network modes offer the highest networking performance for containers because they use the Amazon EC2 network stack instead of the virtualized network stack provided by the bridge mode.   

With the host and awsvpc network modes, **exposed container ports are mapped directly to the corresponding host port (for the host network mode) or the attached elastic network interface port **(for the awsvpc network mode), so **you cannot take advantage** of **dynamic host port mappings**.  

Docker for Windows uses a different network mode (known as NAT) than Docker for Linux.  

The Amazon ECS container agent only monitors and reports on the health checks specified in the task definition. Amazon ECS does not monitor Docker health checks that are embedded in a container image and not specified in the container definition. Health check parameters that are specified in a container definition override any Docker health checks that exist in the container image.  

Fargate tasks only support nonpersistent storage volumes.  
For EC2 tasks, use data volumes in the following common examples:

    To provide persistent data volumes for use with a container

    To define an empty, nonpersistent data volume and mount it on multiple containers

    To share defined data volumes at different locations on different containers on the same container instance

    To provide a data volume to your task that is managed by a third-party volume driver

  
The lifecycle of the volume can be tied to either a specific task or to the lifecycle of a specific container instance.  

**Fargate task storage**   
When provisioned, each Fargate task receives the following storage. Task storage is ephemeral. After a Fargate task stops, the storage is deleted.

1. 10 GB of Docker layer storage
1. An additional 4 GB for volume mounts. This can be mounted and shared among containers using the volumes, mountPoints and volumesFrom parameters in the task definition. 

**Docker volumes** - When using Docker volumes, **the built-in local driver** or a **third-party volume driver** can be used.  

If a third-party driver is used, it should be installed on the container instance before the task is launched. Docker volumes are managed by Docker and a directory is created in /var/lib/docker/volumes on the container instance that contains the volume data.   

Docker volumes are only supported when using the EC2 launch type. Windows containers only support the use of the local driver.  

**Bind volumes**With bind mounts, a file or directory on the host machine is mounted into a container. Bind mount host volumes are supported when using either the EC2 or Fargate launch types.  

AWSVPC -  When you use the awsvpc network mode in your task definitions, every task that is launched from that task definition gets its own elastic network interface, a primary private IP address, and an internal DNS hostname.   

Task networking also provides greater security for your containers by allowing you to use security groups and network monitoring tools at a more granular level within ECS tasks.  

 Because each task gets its own elastic network interface, you can also take advantage of other Amazon EC2 networking features like VPC Flow Logs so that you can monitor traffic to and from your tasks.   

Additionally, containers that belong to the same task can communicate over the localhost interface.   

### AWS Logs logdriver
configure the containers in your tasks to send log information to CloudWatch Logs.   
If you are using the Fargate launch type for your tasks, this allows you to view the logs from your containers. If you are using the EC2 launch type, this enables you to view different logs from your containers in one convenient location, and it prevents your container logs from taking up disk space on your container instances.   

The awslogs log driver can send log streams to existing log groups in CloudWatch Logs, but it cannot create log groups.  

Private registry authentication for tasks using AWS Secrets Manager enables you to store your credentials securely and then reference them in your container definition.   

Amazon ECS enables you to inject sensitive data into your containers by storing your sensitive data in either AWS Secrets Manager secrets or AWS Systems Manager Parameter Store parameters and then referencing them in your container definition.   

For tasks that use the Fargate launch type, the only supported method is referencing an Systems Manager Parameter Store parameter.

If the Systems Manager Parameter Store parameter exists in the same Region as the task you are launching, then you can use either the full ARN or name of the parameter. If the parameter exists in a different Region, then the full ARN must be specified. 

To update a task definition, create a task definition revision. If the task definition is used in a service, you must update that service to use the updated task definition.   

### Scheduling  
Each task that uses the Fargate launch type has its own isolation boundary and does not share the underlying kernel, CPU resources, memory resources, or elastic network interface with another task. 

Amazon ECS provides:  
* **a service scheduler** (for long-running tasks(stateless services and application ) and applications),

The service scheduler optionally also makes sure that tasks are registered against an Elastic Load Balancing load balancer.  

You can update your services that are maintained by the service scheduler, such as deploying a new task definition, or changing the running number of desired tasks.   


1.  two service scheduler strategies available:Replica:The replica scheduling strategy places and maintains the desired number of tasks across your cluster. By default, the service scheduler spreads tasks across Availability Zones. You can use task placement strategies and constraints to customize task placement decisions  

Daemon : The daemon scheduling strategy deploys exactly one task on each active container instance that meets all of the task placement constraints that you specify in your cluster.   

When using this strategy, there is no need to specify a desired number of tasks, a task placement strategy, or use Service Auto Scaling policies.  

Fargate tasks do not support the DAEMON scheduling strategy.   


 
* **the ability to run tasks manually** (for batch jobs or single run tasks) - processes such as batch jobs that perform work and then stop.   
* Running task like  cron type scedule - tasks to run at set intervals in your cluster, such as a backup operation or a log scan, you can use the Amazon ECS console to create a CloudWatch Events rule that runs one or more tasks in your cluster at specified times.   

* Custom schedulers(only compatible with EC2 launch type): Amazon ECS allows you to create your own schedulers that meet the needs of your business, or to leverage third party schedulers. Blox is an open-source project that gives you more control over how your containerized applications run on Amazon ECS.     

### ECS task placement:  
A task placement strategy : is an algorithm for selecting instances for task placement or tasks for termination.Pinback, randoom and spread    

A task placement constraint is a rule that is considered during task placement.Distinctinstance or memberof   

Task placement strategies are a best effort. Amazon ECS still attempts to place tasks even when the most optimal placement option is unavailable. However, task placement constraints are binding, and they can prevent task placement.   


Cluster queries are expressions that enable you to group objects. For example, you can group container instances by attributes such as Availability Zone, instance type, or custom metadata.   

### Services

Amazon ECS allows you to run and maintain a specified number of instances of a task definition simultaneously in an Amazon ECS cluster. This is called a service. If any of your tasks should fail or stop for any reason, the Amazon ECS service scheduler launches another instance of your task definition to replace it and maintain the desired count of tasks in the service depending on the scheduling strategy used.

In addition to maintaining the desired count of tasks in your service, you can optionally run your service behind a load balancer. The load balancer distributes traffic across the tasks that are associated with the service. 

The daemon service scheduler does not support the use of Classic Load Balancers.  

* with Amazon ECS placing tasks on your cluster for you. 

### ECS deployment types:Determines the deployment strategy   

* Rolling update  - 
1. COntrolled by ECS
1. This involves the service scheduler replacing the current running version of the container with the latest version.  
1. The number of tasks Amazon ECS adds or removes from the service during a rolling update is controlled by the deployment configuration.
1. A deployment configuration consists of the minimum and maximum number of tasks allowed during a service deployment.   

* Blue green deployment with CodeDeploy:
1. The blue/green deployment type uses the blue/green deployment model controlled by CodeDeploy.
1. This deployment type allows you to verify a new deployment of a service before sending production traffic to it.   

The service must be configured to use either an Application Load Balancer or Network Load Balancer. Classic Load Balancers are not supported.  



The following are components of CodeDeploy that Amazon ECS uses when a service uses the blue/green deployment type: 
* CodeDeploy application:A collection of CodeDeploy resources. This consists of one or more deployment groups. 
* CodeDeploy deployment group

CodeDeploy deployment configuration:how CodeDeploy routes production traffic to your replacement task set during a deployment. The only supported value at this time is CodeDeployDefault.AllAtOnce, which means all traffic is routed from the original task set to the replacement task set at the same time.  

Revision: A revision is the CodeDeploy application specification file (AppSpec file). In the AppSpec file, you specify the full ARN of the task definition and the container and port of your replacement task set where traffic is to be routed when a new deployment is created.   




* Blue green deployment with code deploy:
Blue/Green Deployment Considerations

There are several things to consider when using the blue/green deployment type:

    When an Amazon ECS service using the blue/green deployment type is initially created, an Amazon ECS task set is created.

    The service must be configured to use either an Application Load Balancer or Network Load Balancer. Classic Load Balancers are not supported. The following are the load balancer requirements:

        A production listener must be added to the load balancer, which is used to route production traffic.

        An optional test listener can be added to the load balancer, which is used to route test traffic. If you specify a test listener, CodeDeploy routes your test traffic to the replacement task set during a deployment.

        Both the production and test listeners must belong to the same load balancer.

        A target group must be defined for the load balancer. The target group routes traffic to the original task set in a service through the production listener.

    When an CodeDeploy application and deployment group are initially created, the following must be specified:

        Two target groups must be defined for the load balancer. One target group should be the initial target group defined for the load balancer when the Amazon ECS service was created. The second target group's only requirement is that it cannot be associated with a different load balancer than the one the service uses.

    When an CodeDeploy deployment has been created for an Amazon ECS service, CodeDeploy creates a replacement task set (or green task set) in the deployment. If a test listener was added to the load balancer, CodeDeploy routes your test traffic to the replacement task set. This is when any validation tests can be run. Then, CodeDeploy reroutes the production traffic from the original task set to the replacement task set according to the traffic rerouting settings for the deployment group.



### Service load balancing:
Your Amazon ECS service can optionally be configured to use Elastic Load Balancing to distribute traffic evenly across the tasks in your service.

Elastic Load Balancing supports the following types of load balancers: Application Load Balancers, Network Load Balancers, and Classic Load Balancers, and Amazon ECS services can use either type of load balancer.   

Application Load Balancers are used to route HTTP/HTTPS (or Layer 7) traffic. Network Load Balancers and Classic Load Balancers are used to route TCP (or Layer 4) traffic.   

Application Load Balancers offer several features that make them attractive for use with Amazon ECS services:

* Application Load Balancers allow containers to use **dynamic host port mapping **(so that **multiple tasks from the same service are allowed per container instance**).

* Application Load Balancers support **path-based routing** and **priority rules** (so that multiple services can use the same listener port on a single Application Load Balancer).  

We do not recommend connecting multiple services to the same Classic Load Balancer.   

 limit of one load balancer or target group per service.  

Services with tasks that use the awsvpc network mode (for example, those with the Fargate launch type) only support Application Load Balancers and Network Load Balancers. Classic Load Balancers are not supported. Also, when you create any target groups for these services, you must choose ip as the target type, not instance.   

Container health checks are not supported for tasks that are part of a service that is configured to use a Classic Load Balancer.   
Currently, Amazon ECS services can only specify a single load balancer or target group. If your service requires access to multiple load balanced ports (for example, port 80 and port 443 for an HTTP/HTTPS service), you must use a Classic Load Balancer with multiple listeners. To use an Application Load Balancer, separate the single HTTP/HTTPS service into two services, where each handles requests for different ports. Then, each service could use a different target group behind a single Application Load Balancer.   

When you associate a target group to an Amazon ECS service, Amazon ECS automatically registers and deregisters containers with your target group.  

READ LOAD BALANCERS AGAIN FOR ECS - https://docs.aws.amazon.com/AmazonECS/latest/developerguide/create-standard-load-balancer.html  

### Auto scaling 

Amazon ECS publishes CloudWatch metrics with your service’s average CPU and memory usage  

Amazon ECS Service Auto Scaling supports the following types of scaling policies:

    Target Tracking Scaling Policies—Increase or decrease  the number of tasks that your service runs based on a target value for a specific metric. This is similar to the way that your thermostat maintains the temperature of your home. You select temperature and the thermostat does the rest.

    Step Scaling Policies—Increase or decrease the number of tasks that your service runs based on a set of scaling adjustments, known as step adjustments, which vary based on the size of the alarm breach.

 

You can improve the security posture of your VPC by configuring Amazon ECS to use an interface VPC endpoint. Interface endpoints are powered by AWS PrivateLink, a technology that enables you to privately access Amazon ECS APIs by using private IP addresses. PrivateLink restricts all network traffic between your VPC and Amazon ECS to the Amazon network. You don't need an internet gateway, a NAT device, or a virtual private gateway.   

To allow your tasks to pull private images from Amazon ECR, you must create the interface VPC endpoints for Amazon ECR  

If your VPC doesn't have an internet gateway and your tasks use the awslogs log driver to send log information to CloudWatch Logs, you must create an interface VPC endpoint for CloudWatch Logs  

VPC endpoints currently don't support cross-Region requests.    

### Amazon ECR repository:

Amazon ECR is a managed AWS Docker registry service. 

Amazon ECS sends two types of events to CloudWatch Events: container instance events and task events.   
***

You can create a task IAM role for each task definition that needs permission to call AWS APIs. 




