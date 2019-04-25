# Block storage-  
 OS interacts with device at byte level and transfers data fixed size block - AMAZ EBS  
# File storage -   
Ama Elastic file system - instead of byte level, now you are talking file system semantics(NFS)  
# Object storage -   
Amazon S3/Glacier - Application is actually talking with restful interface, http, to web service where you are storing objects, using API  


# AWS block storage offering - 
![EBS summary](https://github.com/sisingh1212/Docs/blob/master/image.png)
* Amaz EC2 instance store - local to instance, non-persistent data-- endures reboot, data not replicated by default but can be tweaked, no snapshot support, SSD and HDD offering  
* EBS SSD Backed volumes
* EBS HDD backed volumes

# EBS -     
Block storage as a service with api call u are able to configure set amount of volume block with certain performnce characteristics and attach to EC2 instances

Massive distributed systems    
Logical volume 

# EBS characteristics   
* EBS specific to a AZ -  Vol and instance must be in same AZ
* Volumes attach to one instance at a time
* Many volumes can attach to an instance
* separate boot volume from the data volume  
*  EBS (each block)volume is replicated within the same avilability zone.  
* paying for storage not for replicated data
* 99.999 SA
* 0.1% to .2 % AFR

# EBS snapshot
point in time b/ks of data on your volumes which are stored in S3( regional service) and hads a greated magnitude with 11 9 durability.  
Snapshot works -- first time u take a snapshot - copy every modified block on your volume to S3, any subsequent snapshots in same volume is going to be incremental  
deleting snapshots within that  volume sequence of snapshots, will only remove data which is exclusive to the snapshot.  
There is a limit of five pending snapshots for a single gp2, io1, or Magnetic volume, and one pending snapshot for a single st1 or sc1 volume.  

***
An encrypted snapshot cant be shared as public, and can be shared with other AWS accounts, but you have to share the CMK associated with the snapshot in KMS to other accounts
***
# what to do with snapshot
* Create AMI blueprint to launch more instances
* Create new volumes either in same/diff AZ and you can create new size of volumes
* Copy them to other regios, other accounts - common DR strategy to keep Golden images of key application to other regions for disaster recovery.  
* Share snapshots - internal accounts /publicly - example 
# EBS optimized  dedicated n/k Bandwidth  to EBS  
Enabled by default - c4, d2, , m4, p2 and x1  
can b enabled at instance launch or later
Not an option for top end of c3, r3, i2 8xl 's (10 Gbps instance types)

You can share an encrypted snapshot only with **specific AWS accounts**. For others to use your **shared, encrypted snapshot, you must also share the CMK key that was used to encrypt** it. Users with access to your encrypted snapshot **must create their own personal copy of it and then use that copy to restore the volume**. Your copy of a shared, encrypted snapshot can **also be re-encrypted with a different key**.

By modifying the permissions of a snapshot, you can **share it with the AWS accounts that you specify**. Users that **you have authorized can use the snapshots** you share as the basis for creating their own EBS volumes, while your original snapshot remains unaffected. If you choose, **you can make your UNENCRYPTED snapshots available publicly to all AWS users**. You **can't make** your **ENCRYPTED snapshots available publicly**.
### How to take snapshots:
* Pause and file writes. 
* if you cant pause writes, un-mount the volume  from within an instance,  issue snapshot command,  and then remount the  volume to  ensure  a consistent  and complete  snapshot.  
* You can remount and use your volume while the snapshot status is pending.  
* **Amazon EBS volume that serves as a root device, you should stop the instance before taking the snapshot**.  
*  the snapshot deletion process is designed so that you need to retain only the most recent snapshot in order to restore the volume.  
* Note that you can't delete a snapshot of the root device of an EBS volume used by a registered AMI. You must first deregister the AMI before you can delete the snapshot.   

* Each account can have up to 5 concurrent snapshot copy requests to a single destination Region.

* AWS prevents you from sharing snapshots that were encrypted with your default CMK. Snapshots that you intend to share must instead be encrypted with a custom CMK.   

* If you have access to a shared encrypted snapshot and you want to restore a volume from it, you must create a personal copy of the snapshot and then use that copy to restore the volume.   


# Encryption -   
its a check box -- boot and data volumes can be encrytped, u can attach encrypted and unencypted volumes to an instance, no performance impact, snapshots in also encrypted.  

Copying to new regions for un-encrypted and encrypted  snapshots with same CMK is always incremental, howeveer, if the encrypted snapshots has a different CMK, then it wont be incremental

# SSD(parallel)  and HDD (sequential)
#SSD
* gp2  - general purpose SSD
* io1   - Provisioned IOPS

#HDD 

st1 - Throughput optimized  
sc1 - cold HDD
*** 
### EBS

https://cloudacademy.com/blog/how-to-encrypt-an-ebs-volume-the-new-amazon-ebs-encryption/



While creating a EBS storage you can specify which kind f encryption is needed/needs to be done

While attaching an unencrypted volume to EC2 you can select to encrypt the volume to be attached



any snapshots created from these encrypted volumes (and any volumes created from these snapshots) will also be encrypted.





KMS uses ****Customer Master Keys (CMK) to create Data Encryption Keys (DEK),****

When a volume is defined as an encrypted volume, EBS sends a request to KMS asking for a Data Encryption Key. The DEK is generated AND encrypted by the Customer Master Key, which by default will be a unique, regional CMK provided by AWS unless otherwise specified. The encrypted DEK is then stored with the metadata on the EBS volume. which enables data encryption across EBS and a range of AWS services.







The data encryption process is driven from the EC2 instance, not the EBS volume, so your data will be encrypted when it is connected to an associated EC2 instance.

The DEK uses the AES-256 (Advanced Encryption Standard – 256 bit) algorithm to encrypt any data written. 



An existing unencrypted volume and the data it contains may not be encrypted.; for this create a point in time snapshot, copy this snapshot to a new encrypted snapshot > finally create a volume which would be implicitly encrypted



***
# Storage Whitepaper

### EBS 

Amazon EBS volumes are network-attached storage that persists independently from the running life of a single EC2 instance. 

EBS also provides the ability to create point-in-time snapshots of volumes, which are stored in Amazon S3. T

Sizes for EBS volumes range from ****1 GiB to 16 TiB****, depending on the volume type, and are allocated in 1 GiB increments
![SSD_HDD](https://github.com/sisingh1212/Docs/blob/master/SSD_HDD.png)

Amazon EBS is meant for data that changes relatively frequently and needs to persist beyond the life of EC2 instance.





. Amazon EBS is well-suited for use as the primary storage for a **database or file system** or for any application or instance (operating system) that requires direct access to raw block-level storage. 



These options are divided into two major categories: 


**solid-state drive (SSD)-backed** storage for **transactional workloads** such as **databases and boot volumes** (performance depends primarily on IOPS) and


**hard disk drive (HDD)**-backed storage for **throughput-intensive workloads** such as **big data, data warehouse, and log processing (performance depends primarily on MB/s)**.


If your data doesn’t change that often, Amazon S3 might represent a more cost-effective and scalable solution for storing this fixed information. Also, web content served out of Amazon EBS requires a web server running on Amazon EC2; in contrast, you can deliver web content directly out of Amazon S3 or from multiple EC2 instances using Amazon EFS.


SSD-backed storage volumes offer great price/performance characteristics for random small block workloads, such as transactional applications, whereas HDD-backed storage volumes offer the best price/performance characteristics for large block sequential workloads. 

Most of the latest generation EC2 instances (m4, c4, x1, and p2) are EBS-optimized by default.


Cassandra using General Purpose (SSD) volumes for data but Throughput Optimized (HDD) volumes for logs, or Hadoop using General Purpose (SSD) volumes for both data and logs. Alternatively, you can stripe your data across multiple similarly provisioned EBS volumes using RAID 0 (disk striping) or logical volume manager software, thus aggregating available IOPS, total volume throughput, and total volume size


EBS snapshots are incremental, point-in-time backups,


For application-consistent backups, we recommend briefly pausing any write operations to the volume, or unmounting the volume, while you issue the snapshot command. 


You can then safely continue to use the volume while the snapshot is pending completion.


All EBS volume types offer durable snapshot capabilities and are designed for 99.999 percent availability.


Because an EBS volume is created in a particular Availability Zone, the volume will be unavailable if the Availability Zone itself is unavailable. A snapshot of a volume, however, is available across all of the Availability Zones within a Region, and you can use a snapshot to create one or more new EBS volumes in any Availability Zone in the region. EBS snapshots can also be copied from one Region to another, and can easily be shared with other user accounts. Thus, EBS snapshots provide an easy-to-use disk clone or disk image mechanism for backup, sharing, and disaster recovery.


There is a maximum of **500EBS snapshots** per AWS account.




One of the known fallacies of EBS is that all the data of a single volume lives in a single Availability Zone. Thus it cannot withstand Availability zone failures. 



AWS says that there is a limit of **40 volumes for linux** and **26 or 16 for Windows** with this caveat for each.


After you create a volume, you can attach it to any EC2 instance in the same Availability Zone. 


Flexibility

EBS volumes **support live configuration changes** while in production. You can modify **volume type, volume size, and IOPS capacity** without service interruptions.


Logically it's only presented as one volume within the AZ. There is redundancy, and replication, but it's within the AZ. Just think of it as a clustered SAN.


Amazon EBS pricing has three components: **provisioned storage, I/O requests, and snapshot storage**. 



Amazon EBS General Purpose (SSD)gp2, Throughput Optimized (HDD)st1, and Cold (HDD)sc1 volumes are charged per GBmonth of provisioned storage. 


Amazon EBS Provisioned IOPS (SSD)io1 volumes are charged per GB-month of provisioned storage and **per provisioned IOPS-month**


For all volume types, Amazon EBS snapshots are charged per GB-month of data stored.


An **Amazon EBS snapshot copy** is charged for the data transferred between Regions and for the standard Amazon EBS snapshot charges in the destination Region.



Note that there is no charge for transferring information among the various AWS storage offerings (that is, an EC2 instance transferring information with Amazon EBS, Amazon S3, Amazon RDS, and so on) as long as the storage offerings are within the same AWS Region


Note that some instance types, such as the micro instances (t1, t2) and the Compute-optimized c4 instances, use EBS storage only with no instance storage provided. 


Performance specifications of the storage-optimized (i2) and densestorage (d2) i


EC2 local instance store volumes are ideal for temporary storage of information that is **continually changing, such as buffers, caches, scratch data, and other temporary content, or for data that is replicated across a fleet of instances**, such as a load-balanced pool of **web servers**.


For high I/O and high storage, use EC2 instance storage targeted to these use cases. High I/O instances (the i2 family) provide instance store volumes backed by SSD and are ideally suited for many high-performance database workloads. Example applications include NoSQL databases like Cassandra and MongoDB, clustered databases, and online transaction processing (OLTP) systems. High storage instances (the d2 family) support much higher storage density per EC2 instance and are ideally suited for applications that benefit from high sequential I/O performance across very large datasets. Example applications include data warehouses, Hadoop/MapReduce storage nodes, and parallel file systems.



Because the bandwidth of the disks is not limited by the network, aggregate sequential throughput for multiple instance volumes can be higher than for the same number of EBS volumes.

***
### EBS
https://cloudacademy.com/blog/how-to-encrypt-an-ebs-volume-the-new-amazon-ebs-encryption/

While creating a EBS storage you can specify which kind f encryption is needed/needs to be done
While attaching an unencrypted volume to EC2 you can select to encrypt the volume to be attached

any snapshots created from these encrypted volumes (and any volumes created from these snapshots) will also be encrypted.


KMS uses ****Customer Master Keys (CMK) to create Data Encryption Keys (DEK),****
When a volume is defined as an encrypted volume, EBS sends a request to KMS asking for a Data Encryption Key. The DEK is generated AND encrypted by the Customer Master Key, which by default will be a unique, regional CMK provided by AWS unless otherwise specified. The encrypted DEK is then stored with the metadata on the EBS volume. which enables data encryption across EBS and a range of AWS services.



The data encryption process is driven from the EC2 instance, not the EBS volume, so your data will be encrypted when it is connected to an associated EC2 instance.
The DEK uses the AES-256 (Advanced Encryption Standard – 256 bit) algorithm to encrypt any data written. 

An existing unencrypted volume and the data it contains may not be encrypted.; for this create a point in time snapshot, copy this snapshot to a new encrypted snapshot > finally create a volume which would be implicitly encrypted

********************************************************************************

***
You can also attach additional **EBS volumes to a running instance**; see Attaching an Amazon EBS Volume to an Instance. However, the only way to attach instance store volumes to an **instance is to use block device mapping to attach them as the instance is launched**  

After a block device is attached to an instance, it must be mounted by the operating system before you can access the storage device.



For the root volume, you can only modify the following: **volume size, volume type, and the Delete on Termination flag.**

There are various instance– and volume-related tasks you can do when an Amazon EBS-backed instance is in a stopped state. For example, you can **modify the properties of the instance, change its size, or update the kernel** it is using, or you can attach your root volume to a different running instance for debugging or any other purpose.  


When you modify an EBS volume, you can't decrease its size. Therefore, you must specify a snapshot whose size is equal to or greater than the size of the snapshot specified in the block device mapping of the AM

NVMe instance store volumes are not included in the block device mapping.  

The data sets are available in two possible formats: Amazon EBS snapshots or Amazon S3 buckets.   

You can also use Amazon EMR to analyze and work with public data sets.   
***
**Snapshots occur asynchronously;**
***

New EBS volumes receive their maximum performance the moment that they are available and do not require initialization (formerly known as pre-warming). However, storage blocks on volumes that were restored from snapshots must be initialized (pulled down from Amazon S3 and written to the volume) before you can access the block. This preliminary action takes time and can cause a significant increase in the latency of an I/O operation the first time each block is accessed. Performance is restored after the data is accessed once. 

***

Changing properties of stopped instance:
1. Using management console you can change - Instance Types, EBS optimized attributes and User data  
2. Cant use management console to change - Kernel, RAM disk and DoT - delete on termination 

***
y default, the DeleteOnTermination attribute for the root volume of an instance is set to true, but it is set to false for all other volume types.

To preserve the root volume when an instance is terminated, change the DeleteOnTermination attribute for the root volume to false.  

Change delete of termination while launching an instance using CLI or COnsole; however fto hange this attribute for running instance you need to use CLI   
ou can use the following modify-instance-attribute AWS CLI command to update the block device mapping of a running instance. Note that you do not need to stop the instance before changing this attribute.    

  ***

Instanceinitiatedshutdownbehaviour - can be change for stopped as well as runing instance 