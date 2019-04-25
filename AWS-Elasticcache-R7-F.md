### Elastic cache



Caching frequently-used data is one of the most important performance optimizations you can make in your applications.

Retrieve data from in memory cache than from db

Memcached or Redis



**Memcached** is a simple-to-use ****in-memory key/value store**** that can be used to **store arbitrary types** of data.

You can partition your cluster into shards and support parallelized operations for very high performance throughput. 

A **single Memcached cluster** can contain up to **20 nodes**.   
**Redis clusters are always made up of a single node**; however, multiple clusters can be grouped into a **Redis replication group**.



**new Memcached cluster always starts empty, while a Redis cluster can be initialized from a backup.**

*** 



Redis is a flexible ****in-memory data structure store**** that can be used as a **cache, database, or even as a message broker**.

Unlike Memcached, Redis supports the **ability to persist the in-memory data onto disk**.

This allows you to create snapshots that back up your data and then recover or replicate from the backups. 

Redis clusters also can support up to **five read replicas to offload read requests**. 





Amazon ElastiCache allows developers to easily deploy and manage cache environments (distributed)running either Memcached or Redis



With the Redis engine, Amazon ElastiCache makes it easy to set up read replicas and fail over from the primary to a replica in the event of a problem.







Redis A ****replication group consists of up to six clusters****, with five of them designated as read replicas.



	

It’s important to keep in mind that replication between the clusters is performed asynchronously and there will be a small delay before data is available on all cluster nodes.



Access to your Amazon ElastiCache cluster is controlled primarily by **restricting inbound network access to your cluster**. Inbound network traffic is restricted through the **use of security groups**. Each security group defines one or more inbound rules that restrict the source traffic. When deployed inside of a Virtual Private Cloud (VPC), each **node will be issued a private IP address within one or more subnets that you select**. Individual nodes can never be accessed from the Internet or from Amazon EC2 instances outside the VPC. You can further restrict network ingress at the subnet level by modifying the network Access Control Lists (ACLs).



**Update the configuration file with the endpoint for the Amazon ElastiCache cluster** to redirect traffic fro old in house memcache to AWS memcaches


Amazon ElastiCache with Redis provides native functions that simplify the development of leaderboards.  
 With Memcached, it is more **difficult to sort and rank large datasets**.   
Amazon Redshift and Amazon S3 are not designed for high volumes of small reads and writes, typical of a mobile game.



When the clients are **configured to use AutoDiscovery**, they can discover new cache nodes as they are added or removed. 
After you create a cache cluster or replication group, you can upgrade to a newer engine version, but you cannot downgrade to an older engine version. If you want to use an older engine version, you must delete the existing cache cluster or replication group and create it again with the earlier engine version.  

***

### Memcached 
Simple model  
Need large nodes with multiple cores or thread  
ability to scale out and in
Need to cache objects such as database  
session store and caching   
### Redis
support multiple databases.  
Backup and restore  
automatic failover   
Redis to support high performance chat rooms, real-time comment streams, and server intercommunication.   

Real-time transactional and analytical processing use cases such as caching, chat/messaging, gaming leader-boards, geo-spatial,   machine learning, media streaming, queues, real-time analytics, and session store.  
(Refer usage - https://aws.amazon.com/elasticache/redis/)
 
persistence of your key store 
You need complex data types, such as strings, hashes, lists, sets, sorted sets, and bitmaps
sort or rank in-memory datasets.
 use Redis streams, a log data structure that allows producers to append new items in real time and also allows consumers to consume messages either in a blocking or non-blocking fashion.  

Read didgitalcloud training notes for revision