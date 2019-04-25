# Relational DB
OLTP  
* Microsoft SQL Server
* Oracle
* MySQL
* PostgreSQL
* Amazon Aurora - Massive performance and very good redundancy
* MariaDB

***
**RDS charges**:
* Instance class  
* Instance hours  (one db having 2 instance for 1 hours== two Db with one instance each). 
* I/O cost  
* Data transfer cost  
* Storage cost(provisioned)
* Backup storage. 
***
# Non Relational DB
**No SQL** - DB - DynamoDB  
Database > Collection(Table) > Document(ROW) > Key Value Pairs(Fields)

# Data warehousing
**Redshift** - OLAP  
Cognos, Jaspersoft, SQL Server, Oracle Hyperion - Used to pull very large and complex data
***
computation and memory capacity of an DB instance is determined by its DB instance class, which can be selected as per the needs.  



***
### Elastic cache
Webservice which makes it easy to deploy, operate, and scale an in-memory cache in the cloud.

Support 2 open-source in-memory caching engines:
* Memcached
* Redis
***
### RDS 
# Back Ups - Automated backups and DB snapshots  
* **Automated Backups** - Allows recover yr db to any point in the time within the **retention period**. Retention period - **0 to 35 days**. They take full daily snapshot and will also store transaction logs throughout the day.
* retention period of 0 will disable auto m=bckups.  
* cli api - default retention period 1 day, console 7 days  
* When you do recovery, AWS will first choose the most recent daily backup, and then apply trnx logs relevant to that day.. This allows u to do a point in time recovery down to a second, within the retention period.
* Enabled by default, backup data is stored in S3, and you get free storage space equal to the size of your DB.
* Backups are taken within a defined window. During the backup window, storage I/O may be suspended(not for SQL, maria, oracle, PG) while your data is being backup up and chances of elevated latency.  
* Disabling automatic backups for a DB instance deletes all existing automated backups for the instance.   
**Snapshots**
* Done manually 
* They are stored even after you delete the original RDS instance unlike automated backups.

**Restore** - Restored version of DB will be new RDS instance with new DNS endpoint.

**Encryption** - Encryption of existing DB is not supported.  
For an Amazon RDS encrypted DB instance, all logs, backups, and snapshots are encrypted. A Read Replica of an Amazon RDS encrypted instance is also encrypted using the same key as the master instance when both are in the same region. If the master and Read Replica are in different regions, you encrypt using the encryption key for that region.  

You can only enable encryption for an Amazon RDS DB instance when you create it, not after the DB instance is created.

  

You can only enable encryption for an Amazon RDS DB instance when you create it, not after the DB instance is created.

However, because you can encrypt a copy of an unencrypted DB snapshot, you can effectively add encryption to an unencrypted DB instance. That is, you can create a snapshot of your DB instance, and then create an encrypted copy of that snapshot. You can then restore a DB instance from the encrypted snapshot, and thus you have an encrypted copy of your original DB instance.  

To copy an encrypted snapshot from one region to another, you must specify the KMS key identifier of the destination region. This is because KMS encryption keys are specific to the region that they are created in.  



**Multi-AZ**Used for DR not improving performance; synchronous   
  
Allows you to have an exact copy of your production db in another AZ. AWS handles the replication , so when the production db is written to , this write will automatically be synchronized to the stand by DB.  
In event of DB maintenance, DB instance failure or  AZ faiure, RDS will automatically failover to standby so db ops can resume quickly w/o admin intervention.  
SOMPAM - Multi AZ  

**Read replica** Performance   
 
5 RR in prod by default
90% of read traffic;   
RR allows you to have read only copy of your prod DB. Achived by **asynchrounous replication** from the primary RDS instance to read replica. Used for very heavy DB workloads.  
* Each read replica has its own DNS end point.  
* You can have read replicas that have multi -AZ 
* You can create read replicas of multi-AZ source dbs 
* RR can be promoted to be their own DBs- this breaks replication.
* RR ccan be set in another region.  
* RR  not supported for  MS SQL nd aurora
* RR of RR not supported for oracle, mssql, postgres and aurora
MPMA - RR  


# Redshift- Fast and powerful, fully managed, petabyte-scale data warehouse service in the cloud.
https://www.allthingsdistributed.com/2013/02/amazon-redshift-resilience.html  
ata warehousing databases use different type of architecture both from a db perspective and infrastructure layer.  
**Single node** - 160 GB  
**Multi node** -
* Leader node - manages client connections and receives queries
* Compute node( store data and perform queries and computations. upto 200 compute nodes. (101 per cluster) 

 The **dense storage (DS)** node types are **storage optimized**. The **dense compute** (DC) node types are **compute optimized**.  
**You understand you data and want to make /run queries  , you know what data is, and you know the value to add  **
**Athena and Redhshift for old , retrospective data**
**Kinesis is for now, real time **
 

**Columnar Data Storage**
* Instead of storing data as a series of row, RS organizes the data by column.
Row based systems are ideal for transaction processing, columns based systems are ideal for data warehousing and analytics, where queries often involve aggregates performed over large data sets.  
Since queries involved in the queries are processed and columnar data is stored sequentially on the storage media, column-based systems require far fewer I/Os, greatly improving query performance.  
**Advances compression**  - Columnar data stores can be compressed much more than row based data stores because similar data is stored sequentially on disk.  
* Employs multiple compression teqniques, often archives significant compression relative to traditional relational data stores.
* **Does not requires indexes or materialized views** and so uses less space that traditional relational databases systems.
* When loading data into empty table, **RS automatically samples your data and selects the most appropriate compression scheme**.  
* **MPP** - **Massively parallel processing** - automatically distributes data and query load across all nodes.Easy to add nodes to data warehouse and enables to maintain fast query performance as your data warehouse grows.  
***

* **Pricing** - 
* Compute Node hours
* Backup
* Data transfer within VPC.
No charge for data transferred b/w Amazon redshift and s3 within the same region for backup, restore, load and unload  ops.
***

* **Security**
1. Encrypted in transit using SSL
2. Encrypted at rest using AES-256 encryption
3. By default RS takes care of key management
Manage your keyusing AWS KMS or hardware key management  

**Availability**
* Only 1 AZ
* Restore snapshots to new AZ in event of an outage.
Amazon redshift manages the work of :
Setting up
Operating
Scaling a datawarehouse

These task include - provisioning capacity, monitoring and backing up cluster, applying patched  and upgrades to redshift engine  
**You can add or remove compute nodes to the cluster without any interruption to the service.**

DC2 node types in a virtual private cloud (VPC). 

You can shut down your cluster if you want to stop it from running and incurring charges. When you shut it down, you can optionally create a final snapshot.   
Regardless of whether you shut down your cluster with a final manual snapshot, all automated snapshots associated with the cluster will be deleted after the cluster is shut down.  


If you intend to keep your cluster running for a year or longer, you can save money by reserving compute nodes for a one-year or three-year period. 

### Snapshots are point in time backups of cluster, manual well as automated; stored  internally in S3

Amazon Redshift periodically takes incremental snapshots that track changes to the cluster since the previous snapshot.

**Automated snapshots** - Amazon Redshift periodically takes snapshots of that cluster, usually every eight hours or following every 5 GB per node of data changes, or whichever comes first. 

Automated snapshots are **enabled by default** when you create a cluster. 
These snapshots are deleted at the end of a retention period. 
**Default retention period is one day**  
To disable automated snapshots - set retention period to 1 day; once enabled all the current as well future snapshots are deleted.

**Automated snapshots cannot be deleted manually** . Are automatically deleted once :  
1. Retention period is  over.
1. Cluster is deleted.
1. Disable automated snapshots  

automated snapshot for a longer period, you can create a copy of it as a manual snapshot. 

You can **configure Amazon Redshift** to automatically copy snapshots (automated or manual) **for a cluster to another region**    

The **default retention period** for **copied snapshots** is **seven days**. 


You can disable automatic snapshot copy for a cluster at any time. When you disable this feature, snapshots are no longer copied from the source region to the destination region.   

If you want to copy snapshots for AWS KMS-encrypted clusters to another region, you must create a grant for Amazon Redshift to use a AWS KMS customer master key (CMK) in the destination region. Then you must select that grant when you enable copying of snapshots in the source region.   

Snapshot contains:
Data from the databases running on the cluster
information about the cluster - node, node tye and master user name  

The cluster is restored in the same region and a random, system-chosen Availability Zone, unless you specify another Availability Zone in your request.  


When you restore a snapshot into a new cluster, the default security group and parameter group are used unless you specify different values.   

You can restore a single table from a snapshot instead of restoring an entire cluster.  

You can share an existing manual snapshot with other AWS customer accounts by authorizing access to the snapshot.   A manual snapshot is permanently owned by the AWS customer account under which it was created

Amazon Redshift creates one database when you provision a cluster.  
The leader node receives queries from client applications, parses the queries, and develops query execution plans. T  

The dense storage (DS) node types are storage optimized. The dense compute (DC) node types are compute optimized.   

Number of nodes are determined by:
Size of your dataset
desired query performance
If your data grows in small increments, choosing the ds2.xlarge node size allows you to scale in increments of 2 TB. If you typically see data growth in larger increments, a ds2.8xlarge node size might be a better choice. 
**You can resize the cluster as you intend**

AZ for higher availability. Amazon Redshift might not be available in all AZs within an AWS Region. 
Redshift is performing maintenance, it terminates any queries or other operations that are in progress. 

If you delete your cluster, the alarm associated with the cluster will not be deleted but it will not trigger.   

If you delete the original cluster, you are responsible for deleting any unwanted cluster snapshots.   

Amazon CloudWatch alarms and Amazon Simple Notification Service (Amazon SNS) event notifications are associated with the name of the cluster. If you rename the cluster, you need to update these accordingly.  

### Shutting down cluster:  
You can shut down your cluster if you want to stop it from running and incurring charges. When you shut it down, you can optionally create a final snapshot.

egardless of whether you shut down your cluster with a final manual snapshot, all automated snapshots associated with the cluster will be deleted after the cluster is shut down. A  

Any manual snapshots that are retained, including the optional final snapshot, are charged at the Amazon Simple Storage Service storage rate if you have no other clusters running when you shut down the cluster, or if you exceed the available free storage that is provided for your running Amazon Redshift clusters.  

Cluster Parameter Group  
If you want to enable encryption, choose whether you want to use AWS Key Management Service (AWS KMS) or a hardware security module (HSM), and then configure the related settings.  

Publicly Accessible is Yes. you get to choose to create or associate Elastic IPs  

### Amazon redshift enhanced VPC routing.  

Redshift forces all  COPY and UNLOAD traffic between your cluster and  data repositories through VPV.
If Enhanced VPC Routing is not enabled, Amazon Redshift routes traffic through the internet, including traffic to other services within the AWS network. 

Changes to the following options take effect only after the cluster is restarted:
* Cluster Identifier Amazon Redshift restarts the cluster automatically when you change Cluster Identifier.  
* Enhanced VPC Routing Amazon Redshift restarts the cluster automatically when you change Enhanced VPC Routing.  
* Cluster Parameter Group  


While the cluster is in the process of resizing, you cannot run any write or read/write queries on the cluster; you can run only read queries. 

While(only in  VPC) provisioning a cluster in VPC, you have to first create a **Cluster subnet group** which consists of VPC ids and subnets.
When you launch the cluster you provide   Cluster subnet group.

If you configure your **cluster to be publicly accessible, you can optionally select an elastic IP address (EIP)** to use for the external IP address. 

You can provide your own EIP or Redshift EIP(managed by Redshift). 
If you have a publicly accessible cluster in a VPC, and you want to connect to it by using the private IP address from within the VPC, you must set the following VPC parameters to true: 
* DNS resolution  
* DNS hostnames    
Cluster security group, default is empty(for Classic) for  VPC there is VPC security group

You cannot use the Amazon Redshift cluster security groups to grant inbound access to the cluster.   

A snapshot of a cluster in VPC can only be restored in a VPC, not outside the VPC.   

Amazon Redshift cluster, it is locked down by default so nobody has access to it.   
 
Keep in mind that while you can create up to 100 VPC security groups for a VPC, and you can associate a VPC security group with many clusters, you can only associate up to 5 VPC security groups with a given cluster.   

cannot delete a cluster subnet group that is used by a cluster.  

In Amazon Redshift, you associate a parameter group with each cluster that you create. The parameter group is a group of parameters that apply to all of the databases that you create in the cluster. These parameters configure database settings such as query timeout and datestyle.   

### database encryption:
In Amazon Redshift, you can enable database encryption for your clusters to help protect data at rest. When you enable encryption for a cluster, the data blocks and system metadata are encrypted for the cluster and its snapshots.    

Enable encryption when you launch the cluster or you can enable cluster on already launched cluster by using modify(automatically migrates your data to a new encrypted cluster.)    

**AWS KMS keys are specific to an AWS Region**. 
HSM encryption is not supported for DC2 node types.  

A service-linked role is a unique type of IAM role that is linked directly to Amazon Redshift. Service-linked roles are predefined by Amazon Redshift and include all the permissions that the service requires to call AWS services on behalf of your Amazon Redshift cluster.    

If a cluster security group is associated with one or more clusters, you cannot delete it.   

You can use the COPY command to load (or import) data into Amazon Redshift and the UNLOAD command to unload (or export) data from Amazon Redshift. When you use Amazon Redshift Spectrum, you use the CREATE EXTERNAL SCHEMA command to specify the location of an Amazon S3 bucket that contains your data.   

Amazon CloudWatch Metrics  - CPUUtilization, ReadIOPS, WriteIOPS 
Query/Load Performance Data — Query and load performance data are not published as Amazon CloudWatch metrics and can only be viewed in the Amazon Redshift console.  

Amazon Redshift uses the Amazon Simple Notification Service (Amazon SNS) to communicate notifications of Amazon Redshift events. 

Amazon Redshift logs information in the following log files:
* Connection log — logs authentication attempts, and connections and disconnections.  
* User log — logs information about changes to database user definitions.  
* User activity log — logs each query before it is run on the database.  

Audit logging is not enabled by default in Amazon Redshift.  











***

**Elasticache**
Caching improves application performance by storing critical pieces of data in memory for low latency access.
* Caches informaiton may incluede the result of I/O intensive DB queries  or result of computationally-intensive calculations.  
* Used in read heavy application , social media, sharing gaming, q&A appls.  

**Types**
* Memcached- Widely adopted memory object caching system. Elastic cache is protocol compliant with Memcached, so popular tools that you use today with existing Memcaches envs will work seamlessly with the service. (multi AZ not supported) 
* Redis - Open source in-memory key-value sotre that supports structures such as sorted sets and lists.Master slave replication is supported, so is Multi AZ which can be used to achieve cross AZ redundancy.  
# Aurora - Mysql compatible , rdb engine
* **Scaling** - Start with 10 GB, scales in 10 GB increments to 64 TB(auto scaling)
* Compute resources can scale up to 32vCPUs and 244 GB of memeory.
* 2 copy of your data is contained in each availbilyt zone, with min of 3 availbilty zones ,6 copies of your data.  
* transparently handle loss of up to 2 copies of data without affecting db write availivibty and up to 3 copiies without read availability.
* Storage is self healing. Data blocks and diska re scnaned and repaired automatically.

**Replicas**  
2 Types:
Aurora replicas( currently 15)
MySQL read replicas( currently 5)
***

Aurora

Scale-out distributed architecture

Storage volume is stripped across 100s of storage nodes distributed over 3 Dif availability zones

6 copies of data, 2 copies in each AZ

Aurora can:
Invike lambda from stored procedure/triggers
Load data from S3

Upto 15 promotable read replica across multiple AZ
Re-dp log replication leads to low replica lag
Reader end point with load balancing and to scaling

Zero downtime patching

***
### Redshift pricing

Amazon Redshift supports automated and manual snapshots of the data warehouse. These backups are stored in Amazon S3. Redshift doesn't charge for backup storage up to 100% of the provisioned storage of an active data warehouse cluster. Beyond this limit or if the Redshift cluster is terminated, backups will be billed at the standard Amazon S3 rate.

Your Amazon Redshift data warehouse cluster will remain available in the event of a drive failure however you may see a slight decline in performance for certain queries. In the event of a drive failure, Amazon Redshift will transparently use a replica of the data on that drive which is stored on other drives within that node. In addition, Amazon Redshift will attempt to move your data to a healthy drive or will replace your node if it is unable to do so. Single node clusters do not support data replication. In the event of a drive failure you will need to restore the cluster from snapshot on S3. We recommend using at least two nodes for production.

### Currently, Amazon Redshift only supports Single-AZ deployments. 

mazon Redshift replicates all your data within your data warehouse cluster when it is loaded and also continuously backs up your data to S3. Amazon Redshift always attempts to maintain at least three copies of your data (the original and replica on the compute nodes and a backup in Amazon S3). Redshift can also asynchronously replicate your snapshots to S3 in another region for disaster recovery.


***

AMazon Neptune - fully anaged graph database




https://www.youtube.com/watch?v=KWOSGVtHWqA - good one which DB to choose

***

Source of spectrum is well modelled datawarehousing data
Source of athena is something you dont knw
Redshift Spectrum is not an option without Redshift.  
Using Athena opens up an opportunity to create a full serverless data analytics stack.  

 If your data is optimized on S3 in the Apache Parquet format, then you are well positioned for Athena AND Spectrum.   



***
![rds](https://github.com/sisingh1212/Docs/blob/master/rds.JPG)


