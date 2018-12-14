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

#Elastic cache
Webservice which makes it easy to deploy, operate, and scale an in-memory cache in the cloud.

Support 2 open-source in-memory caching engines:
* Memcached
* Redis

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

# DynamoDB - fast and flexible NoSQL DB service for all applications that need consistent, single digit millisecond latency at any scale.  
* Fully managed, supports both document and key-value data models.
* Due to flexible Data model and reliable performance its great fit for mobile, web, gaming and many other applications  
* DynamoDB offers encryption at rest.  
* You can create on-demand backups as well as enable point-in-time recovery for your Amazon DynamoDB tables.  
* DynamoDB uses eventually consistent reads, unless you specify otherwise.  
1. Stored on SSD storage
2. Spread across 3 geo distinct data centers.

**Eventual Consistent Reads** (default)- Consistency across all copies of data usually reached within a second. Repeating a read after a short time should return the updated data.(**Best Read performance**)  
**Strongly consistent reads** - Returns a result that reflects all writes that received a successful response prior to the read.  

# DynamoDB pricing
* Provisioned throughput Capacity.
* Write throughout capacity - every 10 units.  
* Read throughput capacity - every 50 units. 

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
* **Pricing** - 
* Compute Node hours
* Baskup
* Data tranfer within VPC

* **Security**
1. Encrypted in transit using SSL
2. Encrypted at rest using AES-256 encryption
3. By default RS takes care of key management
Manage your keyusing AWS KMS or hardware key management  

**Availability**
* Only 1 AZ
* Restore snapshots to new AZ in event of an outage.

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














