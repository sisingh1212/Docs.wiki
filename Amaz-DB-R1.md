# Relational DB
* Microsoft SQL Server
* Oracle
* MySQL
* PostgreSQL
* Amazon Aurora - Massive performance and very good redundancy
* MariaDB

# Non Relational DB
**No SQL** - DB - DynamoDB  
Database > Collection(Table) > Document(ROW) > Key Value Pairs(Fields)

# Data warehousing
**Redshift** - OLAP  
Cognos, Jaspersoft, SQL Server, Oracle Hyperion - Used to pull very large and complex data
***

### Elastic cache
Webservice which makes it easy to deploy, operate, and scale an in-memory cache in the cloud.

Support 2 open-source in-memory caching engines:
* Memcached
* Redis
***
### RDS 
# Back Ups - Automated backups and DB snapshots  
* **Automated Backups** - Allows recover yr db to any point in the time within the **retention period**. Retention period - **1 to 35 days**. They take full daily snapshot and will also store transaction logs throughout the day.  
* When you do recovery, AWS will first choose the most recent daily backup, and then apply trnx logs relevant to that day.. This allows u to do a point in time recovery down to a second, within the retention period.
* Enabled by default, backup data is stored in S3, and you get free storage space equal to the size of your DB.
* Backups are taken within a defined window. During the backup window, storage I/O may be suspended while your data is being backup up and chances of elevated latency.  
**Snapshots**
* Done manually 
* They are stored even after you delete the original RDS instance unlike automated backups.

**Restore** - Restored version of DB will be new RDS instance with new DNS endpoint.

**Encryption** - Encryption of existing DB is not supported.  

**Multi-AZ**Used for DR not improving performance; synchronous   
  
Allows you to have an exact copy of your production db in another AZ. AWS handles the replication , so when the production db is written to , this write will automatically be synchronized to the stand by DB.  
In event of DB maintenance, DB instance failure or  AZ faiure, RDS will automatically failover to standby so db ops can resume quickly w/o admin intervention.  
SOMPAM - Multi AZ  

**Read replica** Performance   
 
5 RR in prod by default
90% of read traffic;   
RR allows you to have read only copy of your prod DB. Achived by asynchrounous replication from the primary RDS instance to read replica. Used for very heavy DB workloads.  
* Each read replica has its own DNS end point.  
* You can have read replicas that have multi -AZ 
* You can create read replicas of multi-AZ source dbs 
* RR can be promoted to be their own DBs- this breaks replication.
* RR ccan be set in another region.  
 
MPMA - RR  


# Redshift- Fast and powerful, fully managed, petabyte-scale data warehouse service in the cloud.
Data warehousing databases use different type of architecture both from a db perspective and infrastructure layer.  
Single node - 160 GB
Multi node -
* Leader node - managed client connections and receives queries
* Compute node( store data and perform queries and computations. upto 128 compute nodes.  

 **Columnar Data Storage**
* Instead of storing data as a series of row, RS organizes the data by column.
Row based systems are ideal for transaction processing, columns based systems are ideal for data warehousing and analytics, where queries often involve aggregates performed over large data sets.  
Since queries involved in the queries are processed and columnar data is stored sequentially on the storage media, column-based systems require far fewer I/Os, greatly improving query performance.  
**Advances compression**  - Columnar data stores can be compressed much more than row based data stores because similar data is stored sequentially on disk.  
* Employs multiple compression teqniques, often archives significant compression relative to traditional relational data stores.
* Does not requires indexes or materialized views and so uses lesss space that trad relationa databases systems.
* When lloading data into empty table, RS autimatically samples your data and selects the most appropriate compression scheme.  
* **MPP** - Massively parally processing - automatically distributes data and query load across all nodes.Easy to add nodes to data warehouse and enabes to maintain fast query performance as your data warehouse grows.  
***

* **Pricing** - 
* Compute Node hours
* Baskup
* Data tranfer within VPC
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

f you intend to keep your cluster running for a year or longer, you can save money by reserving compute nodes for a one-year or three-year period. 

### Snapshots are point in time backups of cluster, manual well as automated; stored  internally in S3

Amazon Redshift periodically takes incremental snapshots that track changes to the cluster since the previous snapshot.

Automated snapshots - Amazon Redshift periodically takes snapshots of that cluster, usually every eight hours or following every 5 GB per node of data changes, or whichever comes first. 

Automated snapshots are enabled by default when you create a cluster. 
These snapshots are deleted at the end of a retention period. 
Default retention period is one day  
To disable automated snapshots - set retention period to 1 day; once enabled all the current as well future snapshots are deleted.

Automated snapshots cannot be deleted manually . Are automatically deleted once :  
1. Retention period is  over.
1. Cluster is deleted.
1. Disbale aitomated snapshots  

automated snapshot for a longer period, you can create a copy of it as a manual snapshot. 

You can configure Amazon Redshift to automatically copy snapshots (automated or manual) for a cluster to another region.   

The default retention period for copied snapshots is seven days. 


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
### Redshift pricing

Amazon Redshift supports automated and manual snapshots of the data warehouse. These backups are stored in Amazon S3. Redshift doesn't charge for backup storage up to 100% of the provisioned storage of an active data warehouse cluster. Beyond this limit or if the Redshift cluster is terminated, backups will be billed at the standard Amazon S3 rate.

Your Amazon Redshift data warehouse cluster will remain available in the event of a drive failure however you may see a slight decline in performance for certain queries. In the event of a drive failure, Amazon Redshift will transparently use a replica of the data on that drive which is stored on other drives within that node. In addition, Amazon Redshift will attempt to move your data to a healthy drive or will replace your node if it is unable to do so. Single node clusters do not support data replication. In the event of a drive failure you will need to restore the cluster from snapshot on S3. We recommend using at least two nodes for production.

### Currently, Amazon Redshift only supports Single-AZ deployments. 

mazon Redshift replicates all your data within your data warehouse cluster when it is loaded and also continuously backs up your data to S3. Amazon Redshift always attempts to maintain at least three copies of your data (the original and replica on the compute nodes and a backup in Amazon S3). Redshift can also asynchronously replicate your snapshots to S3 in another region for disaster recovery.


***














