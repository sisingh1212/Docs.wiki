The Postgres, MySQL, MSSQL, **and many other RDBMS sweet spot is up to 1TB of data involved in analytics**. If this size is exceeded, you may experience degraded performance.  

Amazon Redshift, Google BigQuery, Snowflake, and Hadoop-based solutions support a dataset size up to multiple petabytes in an optimal manner.  

 that if you know what the data is, IE it’s structured into fields, then it’s probably unusual that there’s a case for EMR. If you have a bunch of JSON or XML, well then EMR.

I use Redshift for what it does best which is mainstream data warehousing of structured data for a broad query space serving downstream self-service BI.

f you need an always on cluster, sometimes, Redshift could be a good alternative even to EMR

Redshift Spectrum, which allowed customers to query s3 files directly through Redshift and combine the results with their data already in Redshift.

Redshift proper is a database, so it only supports structured data. However, AWS also allows you to use Redshift Spectrum, which allows easy querying of unstructured files within s3 from within Redshift.

Using this service you can quickly perform data-intensive tasks for applications such as web indexing, data mining, log file analysis, machine learning, financial analysis, scientific simulation, and bioinformatics research.

EMR - web data log machine SSB(web indexing, data mining, log file analysis, machine laearning, scienctific simulation, bioinformatics research )

Amazon EMR launches all nodes for a given cluster in the same Amazon EC2 Availability Zone

