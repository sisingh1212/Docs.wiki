# S3 Simple storage service

Secure , durable, highly scalable object storage. Simple web service to retrieve any amountof data from anywhere in the world.

Object storage - you save data files, pdfs , media files, cant install oS, applications, DBs
Block storage - allows you to format the block and then partition it with the file system of your choice.

### Basics:
* S3 object based -  allows uploading files
* Files can be from **0 Bytes to 5 TB**
Individual Amazon S3 objects can range in size from a minimum of 0 bytes to a maximum of 5 terabytes. The largest object that can be uploaded in a single PUT is 5 gigabytes. For objects larger than 100 megabytes, customers should consider using the Multipart Upload capability.

* Files stored in buckets(folders in side a buckets)
* Each bucket has a Universal namespace, unique  DNS.
* https://s3-eu-west-1.amazonaws.com/bucket_name.
* when upload file, you should receive http 200 code , if upload is successful


### Data consistency model for S3
* Read after write consistency for PUTS of new objects
* Eventual consistency for overwrite PUTs and Deletes( can take some time to propagate)

### S3 is simeple key-value store
* S3 is object based.Objects consists of the folowing:
* Key - name of object
* Value - Data( bytes)
* Version Id(important for versioning)
* Metadata( data about data)
* Subresources
1. ACLs
2. Torrent



