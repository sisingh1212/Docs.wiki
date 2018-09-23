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

1. Stored on SSD storage
2. Spread across 3 geo distinct data centers.

**Eventual Consistent Reads** - Consistency across all copies of data usually reached within a second. Repeating a read after a short time should return the updated data.(**Best Read performance**)  
**Strongly consistent reads** - Returns a result that reflects all writes that received a successful response prior to the read.  

# DynamoDB pricing
* Provisioned throughput Capacity.
* Write throughout capacity - every 10 units.  
* Read throughput capacity - every 50 units.  









