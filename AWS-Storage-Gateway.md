# AWS storage gateway 
It is a service that connects an on-premise hybrid appliance with AWS based cloud storage infrastructure to provide seamless and secure integration between organisation IT env and AWS cloud based storage.

This service enables you to securely storage data to AWS cloud for scalable and cost efffective storage.


* Software applicance is available for download as a VMI that you istall on a host in your datacenter.

* Supports VMWare ESXi or Microsoft Hyper V.

* First install software appliance (gateway), then associate it with your AWS account thourgh activation process, then you can use AWS management console to create the storage gateway option that is right for you.

Types(4) of storage gatways:
1. File gateway(NFS)
2. Volume gatways(iSCI)
* Stored 
* Cached
3. Tape gateway(VTL)

File Gateway(NFS)
Volume Gateway(iSCSI)
	Stored
	Cached
        Tape Gateway(VTL)

File gatway - Files are stored as objects in S3 buckets, accessed though NFS mount coins.
Ownership. Permissions and timestamps are durably storred in S3 in user-matadata of object associated with the file.

Once objects are transferred to S3, they can be managed as native S3 objects, and buckets policies such as versioning, CRR, and lifecycle management apply directly.
You can create up to 10 file shares per gateway.

The maximum size of an individual file is 5 TB, which is the maximum size of an individual object in S3. If you write a file larger than 5 TB, you will get a "file too large" error message and only the first 5 TB of the file will be uploaded.

File gateway will not use the accelerated endpoints even if your bucket is configured for S3 Transfer Acceleration.

Yes. Your bucket policies for versioning, lifecycle management, cross-region replication, and S3 event notification, apply directly to objects stored in your bucket through AWS Storage Gateway.
### Volume gateway - 
Volume gateway interface  presents your application with disk volumes, using iscsi block protocol.
Data written in this volumes can be asynchronously backed up as point in time snapshots of your volume and stored in the cloud as MAazon EBS snapshots
Each volume gateway can support up to 32 volumes. In cached mode, each volume can be up to 32 TB for a maximum of 1 PB of data per gateway (32 volumes, each 32 TB in size). In stored mode, each volume can be up to 16 TB for a maximum of 512 TB of data per gateway (32 volumes, each 16 TB in size).
Snapshots are incremental backups that capture only changed blocks. All snapshot storage is also compressed to minimize your storage charges.

**Stored volumes** - 
Let you store primary data locally, while asynchronously backing that data to  AWS.
Provide on-premise application  low latency access to their entire datasets, while providing durable, off-site backups.
Create storage volumes and mount them as iSCSI devices from your on premises application servers.
Data is asynchronously backed up on AWS S# in form of EBS snapshots ( 1 GB to 16 TB)

### Virtual tape volume 
A single tape gateway can have up to 1,500 virtual tapes in the VTL with a maximum aggregate capacity of 1 PB, 


There are 3 elements to how you will be billed for AWS Storage Gateway: Storage, requests, and data transfer. 

If a virtual tape is deleted within three months of being archived, you will be charged an early deletion fee. If the virtual tape has been stored for three months or longer there is no charge for deletion.





