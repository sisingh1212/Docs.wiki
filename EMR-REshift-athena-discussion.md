![pic](https://github.com/sisingh1212/Docs/blob/master/Screen%20Shot%202019-03-06%20at%202.25.58%20PM.png)
https://www.slideshare.net/AmazonWebServices/day-4-big-data-on-aws-redshift-emr-the-internet-of-things
The Postgres, MySQL, MSSQL, **and many other RDBMS sweet spot is up to 1TB of data involved in analytics**. If this size is exceeded, you may experience degraded performance.  

Amazon Redshift, Google BigQuery, Snowflake, and Hadoop-based solutions support a dataset size up to multiple petabytes in an optimal manner.  

 that if you know what the data is, IE it’s structured into fields, then it’s probably unusual that there’s a case for EMR. If you have a bunch of JSON or XML, well then EMR.

I use Redshift for what it does best which is mainstream data warehousing of structured data for a broad query space serving downstream self-service BI.

f you need an always on cluster, sometimes, Redshift could be a good alternative even to EMR

Redshift Spectrum, which allowed customers to query s3 files directly through Redshift and combine the results with their data already in Redshift.

Redshift proper is a database, so it only supports structured data. However, AWS also allows you to use Redshift Spectrum, which allows easy querying of unstructured files within s3 from within Redshift.

Using this service you can quickly perform data-intensive tasks for applications such as web indexing, data mining, log file analysis, machine learning, financial analysis, scientific simulation, and bioinformatics research.
https://docs.aws.amazon.com/aws-technical-content/latest/aws-overview/analytics.html  

When should you use Redshift?
It is recommended to use Amazon Redshift on large sets of structured data. It is scalable enough that even if new nodes are added to the cluster, it can be easily accommodated with few configuration changes. Because it contains a number of replicas, even if any node is down, it interacts with other nodes and rebuilds the drive. Redshift can be integrated with Tableau, Informatica, Microstrategy, Pentaho, SAS, and other BI Tools. It can be used for log analysis, clickstream events, and real-time data sets.
***
EMR - Managed  hadoop framework, process and analyze vast amounts of data.  

web data log machine SSB(web indexing, data mining, log file analysis, machine laearning, scienctific simulation, bioinformatics research )

Amazon EMR launches all nodes for a given cluster in the same Amazon EC2 Availability Zone

Elastic search - Logan, full, application, click , scale security (log analytics, full-text search, application monitoring, and clickstream analytics, with enterprise-grade availability, scalability, and security.)  

***
 Amazon  Kinesis  Data firehouse
Reliably  load  streaming data  into data store and analytics tool Capture, trasform and  load  streaming data in to S3,  Redshift and  Elsatic saerch 

Automatically scales, it can also betc (batch, encrypt, compress and transform) before loading.  

You can also configure your delivery stream to automatically convert the incoming data to columnar formats like Apache Parquet and Apache ORC, before the data is delivered to Amazon S3, for cost-effective storage and analytics.  
***

Amazon Kinesis Data Streams
Amazon Kinesis Data Streams (KDS) is a **massively scalable and durable real-time data streaming service**. KDS can continuously **capture gigabytes of data** per second from hundreds of thousands of sources such as website clickstreams, database event streams, financial transactions, social media feeds, IT logs, and location-tracking events. The data collected is available in milliseconds to enable real-time analytics use cases such as real-time dashboards, real-time anomaly detection, dynamic pricing, and more.
Kinesis streams - website clickstream put in to database events to get financial trxs and feed it to socail media, see logs and track locations

***

Data pipeline - used to automate  movement and trasformation of data
With AWS Data Pipeline, you can define data-driven workflows, so that tasks can be dependent on the successful completion of previous tasks. You define the parameters of your data transformations and AWS Data Pipeline enforces the logic that you've set up.  
pipeline definition, pipeline scedule and task runner

***
Amazon Athena should be used to run ad-hoc queries on Amazon S3 data sets using ANSI SQL. It can process structured, unstructured, and semi-structured data formats. It can also have data integration with BI tools or SQL clients using JDBC, or with QuickSight for easy visualizations

***

Athena vs redshift - https://blog.panoply.io/an-amazonian-battle-comparing-athena-and-redshift

*** 
EMR vs redshift
You are correct that both Amazon EMR and Amazon Redshift are clustered systems that can scale-out to offer more computing power. However, there are some very distinct differences between the two services.

Amazon EMR provides Apache Hadoop and applications that run on Hadoop. It is a very flexible system that can read and process unstructured data and is typically used for processing Big Data. However, learning Hadoop and related technologies can be quite difficult. ("With great power comes great responsibility!")

Amazon Redshift is a petabyte-scale data warehouse that is accessed via SQL. Data must be loaded into Redshift before being queried, which often requires some for of transformation ("ETL").

So which one to choose?

If you want to use SQL and you have structured data (eg CSV files), then Redshift is the simplest solution.
If you want to process unstructured data (eg in strange formats rather than structured CSV files), Amazon EMR can provide a Hadoop system that is very capable.
Sometimes people use both -- use Hadoop to transform data, then use Redshift for querying the data.
If Amazon Redshift can fit your needs, then use it rather than Hadoop. Redshift is simpler to use because it presents itself as a standard SQL database that you can get going in a few minutes. All the cluster stuff is behind-the-scenes and you don't have to know much to use it.

If you need more flexible capabilities and you don't mind getting low-level and technical, then Hadoop on Amazon EMR will offer you more capabilities.

