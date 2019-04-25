# AWS storage gateway 
It is a service that connects an on-premise hybrid appliance with AWS based cloud storage infrastructure to provide seamless and secure integration between organisation IT env and AWS cloud based storage.

Exposes compatible iSCSI interface on the front end to easily integrate with existing backup applications and represents an other disk drive  

AWS Storage Gateway, by default, uploads data using SSL and provides data encryption at rest when stored in S3 or Glacier using AES-256 

This service enables you to securely storage data to AWS cloud for scalable and cost efffective storage.

https://tutorialsdojo.com/aws-cheat-sheet-aws-storage-gateway/   
* Software applicance is available for download as a VMI that you istall on a host in your datacenter.

* Supports VMWare ESXi or Microsoft Hyper V.

* First install software appliance (gateway), then associate it with your AWS account thourgh activation process, then you can use AWS management console to create the storage gateway option that is right for you.

Types(4) of storage gatways:
1. File gateway(NFS)
2. Volume gatways(iSCI)
* Stored 
* Cached
3. Tape gateway(VTL)

File Gateway(NFS)
Volume Gateway(iSCSI)
	Stored
	Cached
        Tape Gateway(VTL)

File gatway - Files are stored as objects in S3 buckets, accessed though NFS mount coins.
Ownership. Permissions and timestamps are durably storred in S3 in user-matadata of object associated with the file.

Once objects are transferred to S3, they can be managed as native S3 objects, and buckets policies such as versioning, CRR, and lifecycle management apply directly.
You can create up to 10 file shares per gateway.

The maximum size of an individual file is 5 TB, which is the maximum size of an individual object in S3. If you write a file larger than 5 TB, you will get a "file too large" error message and only the first 5 TB of the file will be uploaded.

File gateway will not use the accelerated endpoints even if your bucket is configured for S3 Transfer Acceleration.

Yes. Your bucket policies for versioning, lifecycle management, cross-region replication, and S3 event notification, apply directly to objects stored in your bucket through AWS Storage Gateway.
### Volume gateway - 
Volume gateway interface  presents your application with disk volumes, using iscsi block protocol.
Data written in this volumes can be asynchronously backed up as point in time snapshots of your volume and stored in the cloud as MAazon EBS snapshots
Each volume gateway can support up to 32 volumes. In cached mode, each volume can be up to 32 TB for a maximum of 1 PB of data per gateway (32 volumes, each 32 TB in size). In stored mode, each volume can be up to 16 TB for a maximum of 512 TB of data per gateway (32 volumes, each 16 TB in size).
Snapshots are incremental backups that capture only changed blocks. All snapshot storage is also compressed to minimize your storage charges.

**Stored volumes** - 
Let you store primary data locally, while asynchronously backing that data to  AWS.
Provide on-premise application  low latency access to their entire datasets, while providing durable, off-site backups.
Create storage volumes and mount them as iSCSI devices from your on premises application servers.
Data is asynchronously backed up on AWS S# in form of EBS snapshots ( 1 GB to 16 TB)

### Virtual tape volume 
A single tape gateway can have up to 1,500 virtual tapes in the VTL with a maximum aggregate capacity of 1 PB, 


There are 3 elements to how you will be billed for AWS Storage Gateway: Storage, requests, and data transfer. 

If a virtual tape is deleted within three months of being archived, you will be charged an early deletion fee. If the virtual tape has been stored for three months or longer there is no charge for deletion.

***

### EBS 

Amazon EBS volumes are network-attached storage that persists independently from the running life of a single EC2 instance. 

EBS also provides the ability to create point-in-time snapshots of volumes, which are stored in Amazon S3. T

Sizes for EBS volumes range from ****1 GiB to 16 TiB****, depending on the volume type, and are allocated in 1 GiB increments


Amazon EBS is meant for data that changes relatively frequently and needs to persist beyond the life of EC2 instance.





. Amazon EBS is well-suited for use as the primary storage for a database or file system, or for any application or instance (operating system) that requires direct access to raw block-level storage. 



These options are divided into two major categories: 


solid-state drive (SSD)-backed storage for transac

tional workloads such as databases and boot volumes (performance depends primarily on IOPS) and


hard disk drive (HDD)-backed storage for throughput-intensive workloads such as big data, data warehouse, and log processing (performance depends primarily on MB/s).


If your data doesn’t change that often, Amazon S3 might represent a more cost-effective and scalable solution for storing this fixed information. Also, web content served out of Amazon EBS requires a web server running on Amazon EC2; in contrast, you can deliver web content directly out of Amazon S3 or from multiple EC2 instances using Amazon EFS.


SSD-backed storage volumes offer great price/performance characteristics for random small block workloads, such as transactional applications, whereas HDD-backed storage volumes offer the best price/performance characteristics for large block sequential workloads. 

Most of the latest generation EC2 instances (m4, c4, x1, and p2) are EBS-optimized by default.


Cassandra using General Purpose (SSD) volumes for data but Throughput Optimized (HDD) volumes for logs, or Hadoop using General Purpose (SSD) volumes for both data and logs. Alternatively, you can stripe your data across multiple similarly provisioned EBS volumes using RAID 0 (disk striping) or logical volume manager software, thus aggregating available IOPS, total volume throughput, and total volume size


EBS snapshots are incremental, point-in-time backups,


For application-consistent backups, we recommend briefly pausing any write operations to the volume, or unmounting the volume, while you issue the snapshot command. 


You can then safely continue to use the volume while the snapshot is pending completion.


All EBS volume types offer durable snapshot capabilities and are designed for 99.999 percent availability.


Because an EBS volume is created in a particular Availability Zone, the volume will be unavailable if the Availability Zone itself is unavailable. A snapshot of a volume, however, is available across all of the Availability Zones within a Region, and you can use a snapshot to create one or more new EBS volumes in any Availability Zone in the region. EBS snapshots can also be copied from one Region to another, and can easily be shared with other user accounts. Thus, EBS snapshots provide an easy-to-use disk clone or disk image mechanism for backup, sharing, and disaster recovery.


There is a maximum of 500EBS snapshots per AWS account.




One of the known fallacies of EBS is that all the data of a single volume lives in a single Availability Zone. Thus it cannot withstand Availability zone failures. 



AWS says that there is a limit of 40 volumes for linux and 26 or 16 for Windows with this caveat for each.


After you create a volume, you can attach it to any EC2 instance in the same Availability Zone. 


Flexibility

EBS volumes support live configuration changes while in production. You can modify volume type, volume size, and IOPS capacity without service interruptions.


Logically it's only presented as one volume within the AZ. There is redundancy, and replication, but it's within the AZ. Just think of it as a clustered SAN.


Amazon EBS pricing has three components: provisioned storage, I/O requests, and snapshot storage. 



Amazon EBS General Purpose (SSD), Throughput Optimized (HDD), and Cold (HDD) volumes are charged per GBmonth of provisioned storage. 


Amazon EBS Provisioned IOPS (SSD) volumes are charged per GB-month of provisioned storage and per provisioned IOPS-month. 


For all volume types, Amazon EBS snapshots are charged per GB-month of data stored.


An Amazon EBS snapshot copy is charged for the data transferred between Regions and for the standard Amazon EBS snapshot charges in the destination Region.



Note that there is no charge for transferring information among the various AWS storage offerings (that is, an EC2 instance transferring information with Amazon EBS, Amazon S3, Amazon RDS, and so on) as long as the storage offerings are within the same AWS Region


Note that some instance types, such as the micro instances (t1, t2) and the Compute-optimized c4 instances, use EBS storage only with no instance storage provided. 


Performance specifications of the storage-optimized (i2) and densestorage (d2) i


EC2 local instance store volumes are ideal for temporary storage of information that is continually changing, such as buffers, caches, scratch data, and other temporary content, or for data that is replicated across a fleet of instances, such as a load-balanced pool of web servers.


For high I/O and high storage, use EC2 instance storage targeted to these use cases. High I/O instances (the i2 family) provide instance store volumes backed by SSD and are ideally suited for many high-performance database workloads. Example applications include NoSQL databases like Cassandra and MongoDB, clustered databases, and online transaction processing (OLTP) systems. High storage instances (the d2 family) support much higher storage density per EC2 instance and are ideally suited for applications that benefit from high sequential I/O performance across very large datasets. Example applications include data warehouses, Hadoop/MapReduce storage nodes, and parallel file systems.



Because the bandwidth of the disks is not limited by the network, aggregate sequential throughput for multiple instance volumes can be higher than for the same number of EBS volumes.


### Storage gatway


Gatway-cached volume : 

With gateway-cached volumes, you can use Amazon S3 to hold your primary data, while retaining some portion of it locally in a cache for frequently accessed data. 


You can create storage volumes up to 32 TiB,  and mount them as iSCSI devices from your on-premises application servers. Each gateway configured for gateway-cached volumes can support up to 20 volumes and total volume storage of 150 TiB. Data written to these volumes is stored in Amazon S3, with only a cache of recently written and recently read data stored locally on your on-premises storage hardware.



Gateway stored volume:Gateway-stored volumes store your primary data locally

You can create storage volumes up to 1 TiB in size and mount them as iSCSI devices from your on-premises application servers. Each gateway configured for gateway-stored volumes can support up to 12 volumes and total volume storage of 12 TiB. 


Data written to your gateway-stored volumes is stored on your on-premises storage hardware, and asynchronously backed up to Amazon S3 in the form of Amazon EBS snapshots.


A gateway-VTL allows you to perform offline data archiving by presenting your existing backup application with an iSCSI-based virtual tape library consisting of a virtual media changer and virtual tape drives. 



A gateway-VTL allows you to perform offline data archiving by presenting your existing backup application with an iSCSI-based virtual tape library consisting of a virtual media changer and virtual tape drives. 



you can size each virtual tape from 100 GiB to 2.5 TiB.




A VTL can hold up to 1,500 virtual tapes, with a maximum aggregate capacity of 150 TiB.





Once created, tapes are available for immediate access and are stored in Amazon S3.





Virtual tapes that you need to access frequently should be stored in a VTL. Data that you don't need to retrieve frequently can be archived to your virtual tape shelf (VTS), which is stored in Amazon Glacier, further reducing your storage costs.




These use cases include corporate file sharing, enabling existing on-premises backup applications to store primary backups on Amazon S3, disaster recovery, and mirroring data to cloud-based compute resources and then later archiving it to Amazon Glacier.



To further increase throughput and reduce your network costs, you can also use AWS Direct Connect to establish a dedicated network connection between your on-premises gateway and AWS


The AWS Storage Gateway encrypts all data in transit to and from AWS by using SSL. All volume and snapshot data stored in AWS using gateway-stored or gateway-cached volumes and all virtual tape data stored in AWS using a gatewayVTL is encrypted at rest using AES-256, a secure symmetric-key encryption standard using 256-bit encryption keys. Storage Gateway supports authentication between your gateway and iSCSI initiators by using Challenge-Handshake Authentication Protocol (CHAP).


With AWS Storage Gateway, you pay only for what you use. AWS Storage Gateway has the following pricing components: gateway usage (per gateway per month), snapshot storage usage (per GB per month), volume storage usage (per GB per month), virtual tape shelf storage (per GB per month), virtual tape library storage (per GB per month), retrieval from virtual tape shelf (per GB), and data transfer out (per GB per month). 



With Snowball, as with most other AWS services, you pay only for what you use. Snowball has three pricing components: service fee (per job), extra day charges as required (the first 10 days of onsite usage are free), and data transfer.




***


Storage gateway FAQS

your applications a file interface to seamlessly store files as objects in Amazon S3, and access them using industry standard file protocols.

(a) migrating on-premises file data to Amazon S3, while maintaining fast local access to recently accessed data,
(b) Backing up on-premises file data as objects in Amazon S3 (including Microsoft SQL Server and Oracle databases and logs), with the ability to use S3 capabilities such as lifecycle management, versioning and cross region replication, and, 
(c) Hybrid cloud workflows using data generated by on-premises applications for processing by AWS services such as machine learning, big data analytics or serverless functions.

Yes you can export a mix of NFS and SMB file shares on the same gateway

You can have multiple NFS clients accessing a single file gateway.

the data is stored locally first and then asynchronously uploaded to your S3 bucket.


Yes, you can use the gateway for cross-account access to buckets


Yes, when creating your file share you can enable access to Requester Pays S3 buckets.

You can run only file, cached volume, and tape gateways on an Amazon EC2 instance.

***

*****************
Storage Gateway
*****************
IFile Gateway file shares may be added against any global partition Amazon S3 bucket.

Currently, the hardware appliance supports running only one gateway at a time.






