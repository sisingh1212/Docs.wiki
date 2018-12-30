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

# what to do with snapshot
* Create AMI blueprint to launch more instances
* Create new volumes either in same/diff AZ and you can create new size of volumes
* Copy them to other regios, other accounts - common DR strategy to keep Golden images of key application to other regions for disaster recovery.  
* Share snapshots - internal accounts /publicly - example 
# EBS optimized  dedicated n/k Bandwidth  to EBS  
Enabled by default - c4, d2, , m4, p2 and x1  
can b enabled at instance launch or later
Not an option for top end of c3, r3, i2 8xl 's (10 Gbps instance types)

# Encryption -   
its a chek box -- boot and data volumes can be encrytped, u can attach encrypted and unencypted volumes to an instance, no performance impact, snapshots in also encrypted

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

