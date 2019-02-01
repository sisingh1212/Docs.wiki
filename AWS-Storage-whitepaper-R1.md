Managing access in S3

When granting permission, you decide who is getting the permission,  on which AWS S# resources and what actions  is he/she allowed on those resources

S3 Bucket sub resources:

Lifecycle
Website - Website configuration information in case of static website
Versioning
Policy and acl
CORS - Cross origin resource sharing - Supports configuring your bucket to allow cross-origin requests 
Logging-

S3 object subresources
Acl
Restore


By default all S3 resources are private
Only resource owner can access the resources
Resource owner ==AWS account that creates the resource

AWS account you use to create buckets and objects own the resources
If you create a user in your account, you become parent owner and if the user you create upload  an object parent owner  own the object

A bucket owner can  grant  cross account  permission to another AWS account (or other users in that account) to upload the object s
The AWS account that uploads the object owns the object 
The bucket owner does not have permission on the objects that other account  owns, with following exceptions:

The bucket owner pays the bill, he can deny access to object or delete an object irrespective of who owns it
The bucket owner can archive any objects or restore archived objects regardless of who owns them. Archival refers to the storage class used to store the objects.

ACL - XML
Bucket policy - JSON


Amazon S3 evaluates all the relevant access policies, user policies, and resource-based policies (bucket policy, bucket ACL, object ACL)

To perform a specific operation on a resource, an IAM user needs permission from both the parent AWS account to which it belongs and the AWS account that owns the resource.If the requester is an IAM user, Amazon S3 must determine if the parent AWS account to which the user belongs has granted the user necessary permission to perform the operation. In addition, if the request is for a bucket operation, such as a request to list the bucket content, Amazon S3 must verify that the bucket owner has granted permission for the requester to perform the operation.


* If the request is for an operation on an object that the bucket owner does not own, in addition to making sure the requester has permissions from the object owner, Amazon S3 must also check the bucket policy to ensure the bucket owner has not set explicit deny on the object. Note A bucket owner (who pays the bill) can explicitly deny access to objects in the bucket regardless of who owns it. The bucket owner can also delete any object in the bucket  
A user must have permission from the parent account to perform the operation.
This step applies only if the request is made by a user in an AWS account. If the request is made using root credentials of an AWS account, Amazon S3 skips this step.



* Bucket context – In the bucket context, Amazon S3 evaluates policies owned by the AWS account that owns the bucket. If the request is for a bucket operation, the requester must have permission from the bucket owner. If the request is for an object, Amazon S3 evaluates all the policies owned by the bucket owner to check if the bucket owner has not explicitly denied access to the object. If there is an explicit deny set, Amazon S3 does not authorize the request. 
* Object context – If the request is for an object, Amazon S3 evaluates the subset of policies owned by the object owner.
* 
* https://docs.aws.amazon.com/AmazonS3/latest/dev/access-control-auth-workflow-bucket-operation.html
* 
* https://docs.aws.amazon.com/AmazonS3/latest/dev/access-control-auth-workflow-object-operation.html
* 
* 
* 
* 
1. User context – If the requester is an IAM user, the user must have permission from the parent AWS account to which it belongs. In this step, Amazon S3 evaluates a subset of policies owned by the parent account (also referred as the context authority). This subset of policies includes the user policy that the parent attaches to the user. If the parent also owns the resource in the request (bucket, object), Amazon S3 evaluates the corresponding resource policies (bucket policy, bucket ACL, and object ACL) at the same time. Note If the parent AWS account owns the resource (bucket or object), it can grant resource permissions to its IAM user by using either the user policy or the resource policy.  
2. Bucket context – In this context, Amazon S3 evaluates policies owned by the AWS account that owns the bucket. If the AWS account that owns the object in the request is not same as the bucket owner, in the bucket context Amazon S3 checks the policies if the bucket owner has explicitly denied access to the object. If there is an explicit deny set on the object, Amazon S3 does not authorize the request. 
3. Object context – The requester must have permissions from the object owner to perform a specific object operation. In this step, Amazon S3 evaluates the object ACL. Note If bucket and object owners are the same, access to the object can be granted in the bucket policy, which is evaluated at the bucket context. If the owners are different, the object owners must use an object ACL to grant permissions. If the AWS account that owns the object is also the parent account to which the IAM user belongs, it can configure object permissions in a user policy, which is evaluated at the user context.   
Account A can also directly grant a user in Account B permissions using a bucket policy. But the user will still need permission from the parent account, Account B, to which the user belongs, even if Account B does not have permissions from Account A. As long as the user has permission from both the resource owner and the parent account, the user will be able to access the resource.
* 
* 
* 
* 
* Amazon EFS supports highly parallelized workloads and is designed to meet the performance needs of big data and analytics, media processing, content management, web serving, and home directories. 
* 
* 
* 
* EFS - There are two different performance modes available for Amazon EFS: General Purpose and Max I/O. 
* General Purpose performance mode is the default mode and is appropriate for most file systems.
* overall Amazon EFS workload will exceed 7,000 file operations per second per file system, we recommend the files system use Max I/O performance mode. 
* Amazon EFS is optimized to burst at high-throughput levels for short periods of time
* 
* There are three levels of access control to consider when planning your EFS file system security: IAM permissions for API calls; security groups for EC2 instances and mount targets; and Network File System-level users, groups, and permissions.
* 
* only pay for the amount of storage you put into your file system.There are no charges for bandwidth or requests, 
* 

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

There is a maximum of 500EBS snapshots per AWS account.



One of the known fallacies of EBS is that all the data of a single volume lives in a single Availability Zone. Thus it cannot withstand Availability zone failures. 


AWS says that there is a limit of 40 volumes for linux and 26 or 16 for Windows with this caveat for each.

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







