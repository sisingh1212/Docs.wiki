### Fully managed cloud systems https://www.youtube.com/watch?v=4FQvJ2q6_oA 

File system options:
1. Amazon EFS - Fully managed  cloud native FileSystem  for linux based applns
2. Amazon FSx for win file server - Fully managed  win file servers  for buisness applns.  
3. Amazon ESx for lustre - Lustre file system for compute intensive workloads

### Properties - Petabyte file system
Simple,  Elastic - no need to provision stores increases and decreases based on the file u add or delete   
Data is replicated  within and across  multiple AZs  

### Various modes of access:
1. Through your EC2 instance  
2. VIa AWS direct connect from your on premise servers  
3. VIa AWS VPN connection  from your on premise servers 
4. Via intra VPC peering  
5. Via inter VPC peering  
6. via AWS transit gateway  
7. access EFS file system across account using the new shared VPC  \\\


### Limit
1. 1000  file systems per account  
2.  400 mount targets per VPC  

### Performance modes

**General purpose** - 
* Recommended for majority of workloads
* Lowest latency per file operation but limited to 7000 IOPS   
**Max I/O**
* Recommended for scale out workloads  / data heavy
* Slightly high  latency per file operation but unlimited  IOPS 

### Throughput  modes:
**Bursting throughput**
* Depends on size of the fie systems and increases with scales up o f fule system 
* default 
* Variable throughput demands 

**Provisioned throughput**
* Set the throughput independent of file system size
* You know the throughput required
* higher throughput vs storage ratio  
* Separate throughput charge  

### Provisioned throughput mode specialties:
1. Provisioned throughput independent of data stored  
2.  Increase as often as you want
3. Switch or decrease once every 24 hours  

### Amazon EFS infrequent access
Automated lifecycle management  

### Security model
*  Control network traffic using SG and NACLs
* Control file and directory access using POSIX permissions
*  Control administrative access 
*  Encrypt data at rest(using KMS) and in transit (SSl or improved TLS)

***

When using EFS with on prem server , the server should be linux