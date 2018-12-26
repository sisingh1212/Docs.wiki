Amazon DynamoDB is ideal for existing or new applications that need a flexible NoSQL database with low read and write latencies, and the ability to scale storage and throughput up or down as needed without code changes or downtime.
Use cases require a highly available and scalable database because downtime or performance degradation has an immediate negative impact on an organization’s business, for e g. mobile apps, gaming, digital ad serving, live voting and audience interaction for live events, sensor networks, log ingestion, access control for web-based content, metadata storage for Amazon S3 objects, e-commerce shopping carts, and web session management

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
