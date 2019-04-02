# EC2
* Provided developers the tools to build failure resilient applications and isolate themselves from common failure scenarios.
***
### EC2
The minimum charge for per-second billing is now one minute rather than one hour, which will likely result in us paying less for compute instances going forward.  
Per second billing applies to **linux RI, Spot and On demand , EMR and  AWS Batch**
Dedicated Per Region Fee is billed on an hourly basis.

***
Launch configuration:
AMI
Instance type
User data
Block device mapping
SG
Key pairs
***

### Options

* **On Demand** - Allows you to pay a fixed rate by the hour(or second) with no commitment.
For users who want low cost and flexibility of EC2 without up-front payment or long term commitment.  
Applications with short term, spiky, unpredictable workloads that cannot be interrupted.  
Applications being developed or tested on EC2 for first time.  

* **Reserved** - Provides you with a capacity reservation, and offer a significant discount on the hourly charge for an instance. 1 A year or 3-year terms.  
Applications with steady state or predictable usage.  
Applications that require reserved capacity.
Users can make up -front payments to re-use their total computing costs even further . 

**Standard RI** - (upto 75 % off on demands) .   
**Convertible RIs**(upto 54 % off  on-demand) feature the capability to change the attributed of RIs as long as exchange results in creation of RIs of equal or greater value.  
**Scheduled RIs**- available to launch within the time window you reserve.This option allows you to match your capacity reservation to a **predictable recurring**   
* **Spot** - Enables you to bid whatever price you want for an instance capacity, providing for even greater savings if your applications have flexible start and end times.  
Applications that have flexible start and end times  
Applications that are only feasible at very low  compute prices.  
**Users with urgent need of large amount of additional compute capacity**

* **Dedicated hosts** - Physical EC2 servers dedicated for your use. Enabled you to reduce costs by allowing you to use your **existing server-bound software licenses**.  
Useful for regulatory requirements that may support multi-tenant virtualization
Great for licensing which does not support multi-tenancy or cloud deployment
Can be purchased on demand
Can be purchased as a reservation for up to 70% off the on-demand price

| Instance type  | Usage |
| ------------- | ------------- |
| F| FPGA  |
| I  | IOPS  |
| G  | Graphics  |
| H  | High disk throughput  |
| T  | Think cheap general purpose (T2 micro)  |
| D  | Density  |
| R  | RAM  |
| M  | Main choice of general purpose apps  |
| C  | Compute|
| P  | Graphics(pics) |
| X  | Extreme memory  |

### EBS - Elastic block storage - allows you to create storage volums and attach them to a EC2 instances, once attached you can create a file system on top of these volumes , run databases or use them as block device.
EBS - automatically replicated to protect you from the failure of a single components.



***


### EC2

* If you wish to run more than 20 On-Demand instances, complete the Amazon EC2 instance request form.

* If you have a running instance using an Amazon EBS boot partition, you can also use the ****StopInstances API call to release the compute resources but preserve the data on the boot partition.**** You can use the StartInstances API when you are ready to restart the associated instance with the Amazon EBS boot partition.



* Local instance store and Elastic block store - Option to store your data in Elastic block store or local instance store; Data on EBS will will persist independently from the lifetime of the instance; the local instance store only persists during the life of the instance. some customers use this option to run large websites where each instance is a clone to handle web traffic. some customers use this option to run large websites where each instance is a clone to handle web traffic.



* Amazon EC2 is used jointly with Amazon S3 for instances with root devices backed by local instance storage. 

* When you stop an instance, we shut it down but don't charge hourly usage for a stopped instance, or data transfer fees, but we do charge for the storage for any Amazon EBS volumes. 

* Each instance is charged for its data in and data out at corresponding Data Transfer rates. Therefore, if data is transferred between these two instances, it is charged at "Data Transfer Out from EC2 to Another AWS Region" for the first instance and at "Data Transfer In from Another AWS Region" for the second instance. Please refer to this page for detailed data transfer. 	



### Amazon EC2 instances are grouped into:

* ****General purpose**** :General Purpose Instances have ****memory to CPU ratios suitable for most general purpose applications**** and come with fixed performance (M5, M4) or burstable performance (T2);



* ****Compute optimized**** :Compute Optimized instances (C5, C5n, C4) have ****proportionally more CPU resources than memory (RAM)**** and are well suited for scale out compute-intensive applications and High Performance Computing (HPC) workloads; 



* ****Storage optimized**** :Storage Optimized Instances (H1, I3, D2) that provide very high, low latency, I/O capacity using SSD-based local instance storage for I/O-intensive applications, with D2 or H1, the dense-storage and HDD-storage instances, provide local high storage density and sequential I/O performance for data warehousing, Hadoop and other data-intensive applications. 



* ****Memory optimized**** :Memory Optimized Instances (X1e, X1, R5, R4) offer larger memory sizes for memory-intensive applications, including database and memory caching applications; 



* ****Accelerated computing****:Accelerating Computing instances (P3, P2, G3, F1) take advantage of the parallel processing capabilities of NVIDIA Tesla GPUs for high performance computing and machine/deep learning; 



* ****GPU Graphics instances****  (G3) offer high-performance 3D graphics capabilities for applications using OpenGL and DirectX; 

* ****F1 instances**** deliver Xilinx FPGA-based reconfigurable computing; 




***
* all accounts are limited to 5 Elastic IP addresses per region. I
* Customers are charged when my Elastic IP address is not associated with a running instance.
* By default, every instance comes with a private IP address and an internet routable public IP address. 
* The **private IP address **remains associated with the network interface when the **instance is stopped and restarted, and is released when the instance is terminated**. 
* **The public address is associated exclusively** with the instance until it is **stopped, terminated or replaced with an Elastic IP address**
* **Compute clusters, web crawling, and backend services** are all examples of applications that typically **do not require Elastic IP addresses**.
* Thus, an Elastic IP is a combination of a public IP address and a static IP address. It allows you to continue to advertise AWS instances within your AWS network infrastructure.  


****AWS Elastic Network Interface**** is simply a virtual interface that can be attached to an instance in a Virtual Private Cloud (VPC). Followings are the attributes of a network interface:

* A primary private IPv4 address
* One Elastic IP address (IPv4) per private IPv4 address
* One or more secondary private IPv4 addresses
* One public IPv4 address
* One or more security groups
* One or more IPv6 addresses
* A source/destination check flag
* A MAC address
* A description


***


****C5 instances are on Nitro hypervisor****
****The Nitro Hypervisor **** provides consistent performance and increased compute and memory resources for EC2 virtualized instances by removing host system software components. It allows AWS to offer larger instance sizes (like c5.18xlarge) that provide practically all of the resources from the server to customers. Previously, C3 and C4 instances each eliminated software components by moving VPC and EBS functionality to hardware designed and built by AWS. This hardware enables the Nitro Hypervisor to be very small and uninvolved in data processing tasks for networking and storage.
Yes. For example, instances running under the Nitro Hypervisor boot from EBS volumes using an NVMe interface. Instances running under Xen boot from an emulated IDE hard drive, and switch to the Xen paravirtualized block device drivers.


***

### EBS 
EBS provides four current generation volume types and are divided into two major categories: **SSD-backed storage** for transactional workloads(parallel) and HDD-backed storage for throughput intensive workloads(Sequential). 

SSD - transactional

HDD - throughput

### EBS types:
* General purpose SSD (GP2)- boot volumes
     1. Balances price and performance
     2. Ratio of 3 IOPS per GB with up to 10,000 IOPS and ability to burst up to 3000 IOPS for extended periods of time for volumes at 3334 GiB and above.
**IOPS Baseline**: 100-10,000(3 IOPS/GiB/sec)
**IOPS Burst** : 30 mins @3000
**Latency**: Single digit
**Performance consistency**: 99%

General Purpose SSD (gp2) volumes offer cost-effective storage that is ideal for a broad range of workloads. These volumes deliver single-digit millisecond latencies and the ability to burst to 3,000 IOPS for extended periods of time. Between a minimum of 100 IOPS (at 33.33 GiB and below) and a maximum of 10,000 IOPS (at 3,334 GiB and above), baseline performance scales linearly at 3 IOPS per GiB of volume size. A gp2 volume can range in size from 1 GiB to 16 TiB.


* Provisioned IOPS SSD(I01) mission critical applications
     1. Designed for I/O intensive applications such as large relational or No SQL DBs
     2. Use if you need more than 10,000 IOPs
IOPS:100-20,000(Customer provisioned)
Throughput - 320 MS/s
Latency same
Performewncea consistency - 99.9%
1 GiB to 16 TiB.
30 IOPS/GiB

Magnetic storage volumes
* Throughput optimized HDD(ST1)(cannot be root volume) - big data, data warehouse, log processing
* Cold HDD(SC1)(not bootable) - File server, lowest cost store for infrequently access workload
* Magnetic (Standard)(bootable) Lowest cost and infrequently access data
IOPS- 100
Throughput - 40-90 MB/s
Latency - read 10-40 ms, write 2-10 ms
Best of infrequently access data
***



* Amazon EC2 Fleet is a new feature that simplifies the provisioning of Amazon EC2 capacity across different Amazon EC2 instance types, Availability Zones and across On-Demand, Amazon EC2 Reserved Instances (RI) and Amazon EC2 Spot purchase models.



* take advantage of the capacity reservation, then you should buy an RI in a specific Availability Zone.

**Reserved instances**: **POP-IT-T2** - Platform, Offering(convertible, standard, Any), Payment options, Inst, Type, Tenancy, Term  

_Not sure - PIAZTTo- Platform(linux), I - instance type, AZ- avail zone, T - Tenancy, T - term, O - offering_  

_modify yes - AZ, networking, instance size_  

* Yes, you can modify the Availability Zone of the RI, change the scope of the RI from Availability Zone to region (and vice-versa), change the network platform from EC2-VPC to EC2-Classic (and vice versa) or modify instance sizes within the same instance family (on the Linux/Unix platform).

* If you change the scope from Availability Zone to a region, you lose the capacity reservation benefit.

* If you change the scope from region to Availability Zone, you lose Availability Zone flexibility and instance size flexibility (if applicable). For more information, see 

* RI is associated **with a specific region**, which is fixed for the duration of the reservation's term.

* You can also exchange a Convertible Reserved Instance for another Convertible Reserved Instance with a different configuration, including instance family

* You can choose to have your Spot instances terminated, stopped or hibernated upon interruption. Stop and hibernate options are available for persistent Spot requests and Spot Fleets with the “maintain” option enabled. 



* you will not be able to re-start a stopped instance or resume a hibernated instance directly. Stop-start and hibernate-resume cycles are controlled by Amazon EC2. If an instance is stopped or hibernated by Spot, it will be restarted or resumed by Amazon EC2 when the capacity becomes available. 

* Spot Instances are a natural fit for compute pools that handle stateless workloads like Big Data / Distributed/HPC/Batch computing as the software framework is inherently fault tolerant.  
 
* You can’t stop and start an Amazon EBS-backed Spot Instance; only the Amazon EC2 Spot service can do this. The Amazon EC2 Spot service can interrupt an individual Spot Instance if capacity is no longer available, the Spot price exceeds your maximum price, or demand for Spot Instances increases. 


### Micro

Therefore, if you have a relatively low throughput application or web site with an occasional need to consume significant compute cycles, we recommend using Micro instances.

## Compute

The c4.8xlarge instance type provides the ability for an operating system to control processor C-states and P-states. 



**Accelerated Computing instances use hardware accelerators, **or co-processors, to perform some functions, such as floating-point number calculation and graphics processing, more efficiently than is possible in software running on CPUs. 

Amazon EC2 provides three types of Accelerated Computing instances – 

* GPU compute instances for machine learning and HPC, P3

* GPU graphics instances for graphics-intensive applications, and  G3

* FPGA programmable hardware compute instances for advanced scientific workloads.
* Amazon EC2 F1 is a compute instance with programmable hardware you can use for application acceleration. 	 	

* Cluster Compute Instances combine high compute resources with a high-performance networking for High-Performance Compute (HPC) applications and other demanding network-bound applications. 
* When launched in a placement group, select EC2 instances can utilize up to 10 Gbps for single-flow traffic.
* general-purpose graphics processing units (GPUs)
* A cluster placement group is a logical entity that enables creating a cluster of instances by launching instances as part of a group. The cluster of instances then provides low latency connectivity between instances in the group. Cluster placement groups are created through the Amazon EC2 API or AWS Management Console.



* Yes. A stopped instance will be started as part of the cluster placement group it was in when it stopped. If capacity is not available for it to start within its cluster placement group, the start will fail.

* You can hibernate an instance to get your instance and applications up and running quickly, if they take long time to bootstrap (e.g. load memory caches). You can start instances, bring them to the desired state and hibernate them. These “pre-warmed” instances can then be resumed to reduce the time it takes for an instance to return to service. Hibernation retains memory state across Stop/Start cycles.

* Hibernation is currently not supported on Windows instances.  
* The instance root volume must be an Amazon EBS volume, not an instance store volume. (only hvm amis)
* When you hibernate a ClassicLink instance, it's unlinked from the VPC to which it was linked. You must link the instance to the VPC again after restarting it. 

* In the case of hibernate, your instance gets hibernated and the RAM data persisted. In the case of Stop, your instance gets shutdown and RAM is cleared.

* In both the cases, data from your EBS root volume and any attached EBS data volumes is persisted. Your private IP address remains the same, as does your elastic IP address (if applicable). The network layer behavior will be similar to that of EC2 Stop-Start workflow. **Stop and hibernate** are available for **Amazon EBS backed instances** only. Local instance storage is not persisted.
* Hibernation needs to be **enabled when you launch** the instance.
* As with the Stop feature, root device and attached device data are stored on the corresponding EBS volumes. Memory (RAM) contents are stored on the EBS root volume



* High Memory instances are EC2 bare metal instances, and do not run on a hypervisor. T

* non-volatile memory express (NVMe) SSD instance store

***

### Network load balancer

NLB doesn’t have to be “pre-warmed” before traffic arrives.

 It makes a single static IP address available per Availability Zone, and it operates at the connection level (Layer 4) to route inbound connections to AWS targets. 

Network Load Balancer is tightly integrated with other AWS managed services such as Auto Scaling, ECS (Amazon EC2 Container Service), and CloudFormation. 

An Auto Scaling group can contain Amazon EC2 instances from multiple Availability Zones within the same Region. However, an Auto Scaling **group can't contain instances from multiple Regions**.

It also supports static and elastic IP addresses and load balancing to multiple ports on the same instance.



Classic Load Balancer, Application Load Balancer, and Network Load Balancer. 

* If you need to support a **static** or **elastic IP address**: **Use Network Load Balancer ** 
* if you need control over your **SSL cipher**: **Use Classic Load Balancer**  
* If using **container services and/or ECS**: Use **Application Load Balancer** or **Network Load Balancer**  
* If you need to support **SSL offloading**: Use **Application Load Balancer** or **Classic Load Balancer**




Application Load Balancer is arguably the most protocol-oriented load balancing service. Because the service enforces the latest SSL/TLS ciphers and protocols, it is ideal for negotiating HTTP requests. Application Load Balancer also operates at the request level (layer 7), but provides more advanced routing capabilities than the Classic and Network Load Balancers. 



So, should I consider upgrading from Classic Load Balancer to the new Network Load Balancer? The answer should probably be yes if you:  

* Want to support **spiky and unpredictable TCP traffic without pre-warming**.  
* Need to support an **IP address or an IP target outside of the VPC**.  
* Want to support and monitor **multiple services running on ports on an EC2 instance**.  




Application Load Balancer

You are charged for each hour or partial hour that an Application Load Balancer is running and the number of Load Balancer Capacity Units (LCU) used per hour.
Network Load Balancer

You are charged for each hour or partial hour that a Network Load Balancer is running and the number of Load Balancer Capacity Units (LCU) used by Network Load Balancer per hour.
Classic Load Balancer

You are charged for each hour or partial hour that a Classic Load Balancer is running and for each GB of data transferred through your load balancer.

***
AWS provides the root or system privileges only for a limited set of services, which includes
Elastic Cloud Compute (EC2). 
Elastic MapReduce (EMR). 
Elastic BeanStalk. 
Opswork. 

***
# IOPS extra info . 

Actually, IOPS means Input/Output PER SECOND. When you choose your EBS Type it has a baseline IOPS value, meaning that the quantity of operations per second is limited by the volume architecture.

With 3000 IOPS/Gib you have 3000 operations of input/output per second, with the capacity to transfer 1Gib. There are some techinal details here that I'm no the best one to tell you about block sizes and all. But this is a summary.

One thing you must understand is that the IOPS is not just a techical thing but also a comercial thing for Amazon. They sell the EBS with a limited IOPS (baseline), but if you need more IOPS you can pay an extra and create volumes with Provisioned IOPS (that can fo up to 20000).

About the burst, what I tell here is not exactly how it works, but can help you understand a little more that you undersand now. Some volumes can upgrade your IOPS for a brief periodo of time in case is needed without extra costs. This is a temporary burst, an normally with works for just a few minutes. It means that if receive a request for data that extends your defined IOPS, the service will provide with more of your defined for a brief period, to keep your service quality consistent. But if you need it for a long period will need to pay for it.

I think that this burst is based on some type of credits, like if you don't use your availabe IOPS for a time it generate some credits to be used in burst. But this last information must be confirmed with more experienced people.

How does this work? Well, as stated earlier, the gp2 volumes start with I/O credit that, if fully used, works out to 3000 IOPS for 30 minutes. The burst credit is always being replenished at the rate of 3 IOPS per GiB per second. Consider a daily ETL workload that uses a lot of I/O. For the daily job, gp2 can burst, and during downtime, burst credit can be replenished for the next day’s run. Now let’s consider a workload that never consumes more IOPS than the burst. Such a workload will continue to see very good IOPS as long as credits are replenished faster than they are consumed.

***

### Reserved instance:  

In addition, a Reserved Instance has a number of attributes that determine how it is applied to a running instance in your account: 
* Instance type: For example, m4.large. This is composed of the instance family (m4) and the instance size (large).  
* Scope: Whether the Reserved Instance applies to a Region or specific Availability Zone.  
* Tenancy: Whether your instance runs on shared (default) or single-tenant (dedicated) hardware. For more information, see Dedicated Instances.  
* Platform: The operating system; for example, Windows or Linux/Unix. For more information, see Choosing a Platform. 
* 
* 
*  
  

After you purchase a Reserved Instance, you cannot cancel your purchase. However, you may be able to modify, exchange, or sell your Reserved Instance if your needs change.   

Standard reserved instance: Some attributes can be modified -  instance size,  **cannot be exchanged**. Can be sold to reserved instance marketplace.

Convertible reserved instance - can be exchanged with another convertible instance  with new attributes -  **family, OS(platform), or tenancy , can be modified as well**

* **You can’t move regions to save money ** or **exchange a convertible RI for one of lesser value** (AWS will automatically assign a number of instances to ensure the total value is the same or higher than that of the exchanged Convertible Reserved Instance).
* You **can’t** exchange convertible RIs on an **All Upfront or Partial Upfront payment structures **for convertible RIs on a monthly payment structure; although you can exchange **All Upfront convertible RIs for Partial Upfront convertible RIs** and vice versa.
* You can´t change the instance size within a convertible RI on Windows OS (not supported) or on RedHat or SUSE Linux OS because of licensing differences, and some convertible reserved instance exchanges are not possible due to some instance types not being supported


If you change the scope from Availability Zone to Region, you lose the capacity reservation benefit. If you change the scope from Region to Availability Zone, you lose Availability Zone flexibility and instance size flexibility   

Cant change availability zone in the same region

There are no limits to how many times you perform an exchange, as long as the target Convertible Reserved Instance is of an equal or higher value than the Convertible Reserved Instances that you are exchanging.   

You cannot exchange a Convertible Reserved Instance for a Convertible Reserved Instance in a different Region.  


**Scheduled Reserved Instances** (Scheduled Instances) enable you to purchase capacity reservations that recur on a daily, weekly, or monthly basis, with a specified start time and duration, for a one-year term. You reserve the capacity in advance, so that you know it is available when you need it. You pay for the time that the instances are scheduled, even if you do not use them. 
Scheduled Instances are a good choice for workloads that do not run continuously, but do run on a regular schedule. For example, you can use Scheduled Instances for an application that runs during business hours or for batch processing that runs at the end of the week
***
If **root device == EBS**, change size of  the instance by **changing its instance type.**  
If **root device != EBS(instance store)**, change size of  the **instance by migrating to new instance **

### Compatibility of resizing instances:  
Virtualization  
Architecture  
Network  
Enhanced networking    
NVMs  
EMI  
 
### Resizing EBS backed instance:  
You **MUST STOP EBS backed instance** before resizing.  
When you stop and start an EBS backed instance:  
* Instacne is moved to new hardware; instance id never changes.  
* Public IPV4 address is released and moved instance gets new IPV4 public IP address.
* Instance retails private IPv4, IPv6 and Elastic IP address.  
* Suspend scaling processes of the group, or else auto scaling group will mark the  instance unhealthy and relaunch a new instance.  
* Ensure you plan a downtime.  

### Migrating an instance store backed instance:  
* Create an image of the existing instance, launch an instance using this image with the instance type you choose; to avoid interruption take any elastic IP address you have associated with your old instance and  associate it with new instance.  

The input Reserved Instances must be either Standard Reserved Instances or Convertible Reserved Instances, but not a combination of both.  

***
**READ more on Spot Fleet and update this **
***

An Amazon EC2 **Dedicated Host** is a **physical server** with **EC2 instance capacity fully dedicated** to your use. Dedicated Hosts allow you to use your **existing per-socket**, **per-core**, or **per-VM software licenses**, including Windows Server, Microsoft SQL Server, SUSE, Linux Enterprise Server, and so on.   

Amazon EC2 has features that help you maintain license compliance, such as **instance affinity** and **targeted placement**.   
Host and instance affinity  
Targeted instance placement.  

Dedicated hosts limitations and restrictions:  

* RHEL, SUSE n Win AMI(from AWS or AWS marketplace cannot be used as dedicated hosts).  
* Amazon EC2 instance recovery is not supported.  
* Up to **two On-Demand Dedicated Hosts per instance family, per region** can be allocated.   
* Instances running on **dedicated hosts has to be launched in VPC**.  
* Auto scaling and RDS instances aren't supported  
* Placement groups are not supported for Dedicated Hosts.   
  
In other words, you are charged for the entire Dedicated Host, and not the individual instances that you choose to run on it.  
**AWS Config to record configuration changes for Dedicated Hosts** 

Dedicated Instances that belong to AWS accounts that are linked to a single payer account are also physically isolated at the hardware level.   
When you launch an Amazon EBS-backed Dedicated Instance, the EBS volume doesn't run on single-tenant hardware.   
When the Capacity Reservation is active, you will be charged equivalent On-Demand rate whether you run the instances or not.    
**Regional RIs billing discounts apply to Capacity Reservations**.   
By default, **instances in a default subnet receive a public IPv4 address** and instances in a **non-default subnet do not**.  



Add Tags page, specify tags by providing key and value combinations. You can tag the instance, the volumes, or both. For Spot Instances, you can tag the Spot Instance during request only.   
  
 launch template - contains the configuration information to launch an instance.   
You are limited to creating **5,000 launch templates** per Region and **10,000 versions per launch template**.   

The following limitations apply to EC2 Fleet:

    EC2 Fleet is available only through the API or AWS CLI.

    You need to create a **separate EC2 Fleet** for each Region.

  
An EC2 Fleet is a group of On-Demand Instances and Spot Instances. 
To use hibernation, the root volume must be encrypted to ensure the protection of sensitive content that is in memory at the time of hibernation.  

Enable hibernation at launch: At launch, enable hibernation using the Amazon EC2 console or the AWS CLI. **You cannot enable hibernation on an existing instance (running or stopped)**.   

Limitations

The following actions are not supported for hibernation:

    Changing the instance type or size of a hibernated instance.

    Creating snapshots or AMIs from instances for which hibernation is enabled.

    Creating snapshots or AMIs from hibernated instances

By default, when you initiate a shutdown from an Amazon EBS-backed instance (using a command such as shutdown or poweroff), the instance stops (Note that halt does not issue a poweroff command and, if used, the instance will not terminate;  

With the instance still selected, choose Actions, Instance Settings, View/Change User Data. You can't change the user data if the instance is running, but you can view it.   

http://169.254.169.254/latest/dynamic/instance-identity/  

Amazon **Elastic Inference** (EI) is a resource you can attach to your Amazon EC2 instances to **accelerate your deep learning (DL) inference workloads**.   

Before you launch an instance with an Amazon EI accelerator, you must create an AWS PrivateLink endpoint service.  

**Aggregate statistics** are available for the instances that have **detailed monitoring enabled**. Instances that use **basic monitoring** are **not included **in the aggregates. In addition, **Amazon CloudWatch does not aggregate data across regions**

If you lose the private key for an EBS-backed instance, you can regain access to your instance. You must stop the instance, detach its root volume and attach it to another instance as a data volume, modify the authorized_keys file, move the volume back to the original instance, and restart the instance.  

***

### Security groups
Security groups are associated with **network interfaces**. Changing an instance's security groups changes the security groups associated with the **primary network interface (eth0). **

* By default, security groups allow all outbound traffic.  
* Security group rules are always permissive; you can't create rules that deny access.   
* Security groups are stateful — if you send a request from your instance, the response traffic for that request is allowed to flow in regardless of inbound security group rules. For VPC security groups, this also means that responses to allowed inbound traffic are allowed to flow out, regardless of outbound rules.   
* When you associate multiple security groups with an instance, the rules from each security group are effectively aggregated to create one set of rules.  

Each rule in a security group had the following:
* Protocol - UDP, ICMP, TCP  
* Port range - can specify single nnumber or range of numbers  
* ICMP type of code:  
* Source or destination   - IPS address, also security groups from same SG, different SG or difference SG for a peered VPC.  

 **Incoming traffic is allowed based on the private IP addresses of the instances that are associated with the source security group (and not the public IP or Elastic IP addresses).**

* If there is more than one rule for a specific port, we apply the most permissive rule. For example, if you have a rule that allows access to TCP port 22 (SSH) from IP address 203.0.113.1 and another rule that allows access to TCP port 22 from everyone, everyone has access to TCP port 22. 

ICMP traffic is always tracked, regardless of rules.  

If you remove the outbound rule from the security group, then all traffic to and from the instance is tracked, including traffic on port 80 (HTTP).   

* To ensure that traffic is immediately interrupted when you remove a security group rule, or to ensure that all inbound traffic is subject to firewall rules, you can use a network ACL for your subnet — network ACLs  

***
**Placement group** : You can launch or start instances in a placement group, which determines how instances are placed on underlying hardware.--- **Cluster, Partition, spread**.  
https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/placement-groups.html  
A **cluster placement group** is a **logical grouping of instances** within a **single Availability Zone**.   
Cluster placement groups are recommended for applications that benefit:   
* Low latency
* High network throughput
* if the majority of the network traffic is between the instances  
* A placement group can span peered VPCs in the same Region.  

|Cluster|Partitioned|Spread|
|----------|-------------|----------|
|Clusters in to low latency groups n a **single AZ** |Group of instances spread across partitions, instances in one partition does not share underlying hardware with instances in another partition|Each placed in distict underlying hardware|
|Can span peer VPC in same region|7 partitions per AZ, number of instances is limited by your account, **can span multiple AZ in a region**|Can span multiple AZ; 7 instance per AZ per group|
|non blocking, non oversubscribed, fully bi directions connectivity|Used for large distributed and replicated workloads, hadoop, hbase cassandra to avoid correlated failures|Critical instances that needs to be kept separate from each other, suitable for launching mized instances type and launching instances overtime|
||Offers visibility in partitions, only API/CLI||
|Can launch multiple instacne types but reduces liklihood that he required capacity would be available|max of 2 partitions for dedicated intances||

The chief benefit of a cluster placement group, **in addition to a 10 Gbps flow limit**, is **the non-blocking, non-oversubscribed, fully bi-sectional nature of the connectivity**. 

single Availability Zone that are placed into a partition placement group with three partitions, Partition 1, Partition 2, and Partition 3. Each partition comprises multiple instances. The instances in each partition do not share underlying hardware with the instances in the other partitions, limiting the impact of hardware failure to only one partition.   

Partition placement groups can be used to **spread deployment of large distributed and replicated workloads**, such as **HDFS, HBase, and Cassandra**, across distinct hardware to **reduce the likelihood of correlated failures**.   

A partition placement group can have a **maximum of seven partitions per Availability Zone**.   

Partition placement groups can also **span multiple Availability Zones in the same Region**.   

only available through the **API or AWS CLI**.   

***
### MTU - MAX transmission unit -
The maximum transmission unit (MTU) of a network connection is the size, in bytes, of the largest permissible packet that can be passed over the connection  

Some resources and features in your AWS account can be shared or accessed between EC2-Classic and a VPC, for example, through ClassicLink. For more information, see ClassicLink.   
***

### Classiclink  
ClassicLink allows you to link EC2-Classic instances to a VPC in your account, within the same region.  
https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/vpc-classiclink.html  

***

AWS provides a **free reporting tool called Cost Explorer** that enables you to analyze the cost and usage of your EC2 instances and the usage of your Reserved Instances. 
***

EC2Rescue for Linux is an easy-to-use, open-source tool that can be run on an Amazon EC2 Linux instance to **diagnose and troubleshoot common issues using its library of over 100 modules** A few generalized use cases for EC2Rescue for Linux include gathering syslog and package manager logs, collecting resource utilization data, and diagnosing/remediating known problematic kernel parameters and common OpenSSH issues.   

*** 
**Troubleshooting:**

* Check your security group rules. You need a security group rule that allows inbound traffic from your public IPv4 address on the proper port.  
* Check the route table for the subnet. You need a route that sends all traffic destined outside the VPC to the internet gateway for the VPC.  

* Check the network access control list (ACL) for the subnet. The network ACLs must allow inbound and outbound traffic from your local IP address on the proper port. The default network ACL allows all inbound and outbound traffic.   

* Check that your instance has a public IPv4 address. If not, you can associate an Elastic IP address with your instance.    
* The ping command is a type of ICMP traffic — if you are unable to ping your instance, ensure that your inbound security group rules allow ICMP traffic for the Echo Request message from all sources, or from the computer or instance from which you are issuing the command.   

https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/TroubleshootingInstances.html  
***

Capture screenshot of unreachanble instabce
Take console output of machine having issue starting  

***

Dedicated host:

* Physical EC2 server dedicated for your use
* Control over instance placement
* Gail visibility in to  number of sockets and cores installed on the host.

* You can use this to use your per socket and per core license including  Windows, MS SQL and SUSE servers

* Software assurance s is not required

***

If error is StatusCheckFailed_System then set action as recover the instance

If error is StatusCheckFailed_Instance then set action as reboot  the instance


***
### Enhanced networking:
* Uses single ROV(root I/O virtualization)
* Provides high I/O with reduced CPU usage; provides high bandwdth ,high PPS, and low inter instacne latencies. 
* Types:
1. ENA (100 GBPS)and Virtual function interface(10 GBps)(CDRIM- C3,4, D2,R3, I2, M4). 
**Enhanced networking is supported only for HVM instances. Enabling enhanced networking with a PV instance can make it unreachable.**

If you lose connectivity while enabling enhanced networking, the ixgbevf module might be incompatible with the kernel. Try installing the version of the ixgbevf module included with the distribution of Linux for your instance.

  






