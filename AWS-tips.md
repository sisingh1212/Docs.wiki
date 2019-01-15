https://cloudacademy.com/blog/page/4/ and acloudguru blogs are rich in information
https://acloud.guru/forums/aws-certified-solutions-architect-associate/discussion/-KSDNs4nfg5ikp6yBN9l/exam_feedback
and jayendra patil blog - http://jayendrapatil.com/aws-storage-gateway/
I passed the exam a week ago. I just want to mention that there were a lot of questions on these topics: DynamoDB, Lambda, S3 and STS. I was surprised by how many out of the 65 questions were on those mentioned topics. To prepare for the exam, I took the following courses in Udemy: (1) acloud guru csaa course (2) Jon Bonso practice tests - I got his sampler version for free and because the sampler was good, I bought the full version with 6 sets of practice tests. Ryan's videos and Jon Bonso's practice tests were my two main resources and the reasons why I passed the exam on my first try. I also read a lot of whitepapers and watched Youtube videos. The Jon Bonso practice tests helped me a lot in terms of simulating the exam environment. My suggestion is for everyone to do a lot of readings and practice tests. Good luck!http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EBSEncryption.html

/32 subnet is valid - generally yes but in AWS there are 5 IPs reserved in any subnet by default so you can not create a subnet less then /28 https://aws.amazon.com/vpc/faqs/ Q. Is there a limit on how large or small a subnet can be? The minimum size of a subnet is a /28 (or 14 IP addresses.) for IPv4. Subnets cannot be larger than the VPC in which they are created. For IPv6, the subnet size is fixed to be a /64. Only one IPv6 CIDR block can be allocated to a subnet.

The allowed block size is between a /28 netmask and /16 netmask.

https://vceguide.com/which-of-the-following-are-use-cases-for-amazon-dynamodb/

b/c while snapshot of an AWS EBS is taking place, that data is accessible
***

DATA AT REST ENCRYPTION

Org policy or industry or govt resolution requires to encrypt data at rest 

completely automated AWS encryption solutions to manual, client-side options.
S3 uses a concept called envelope encryption to protect data at rest. 
Components for encryption:

1. Data to encrypt
2. Method to encrypt using encryption algorithm
3. Encryption keys to be used


You control  the encryption method and entire KMI
You control encryption method and AWS controls the KMI
AWS controls KKMI as well as encryption method

S3:

1. Server side encryption- Set API flag or set a flag in AWS management console(permissions default encryption) to have all data encrypted when they are stored in bucket
    1. Each object is encrypted with unique data key and each data key is encrypted using  periodically rotated master key  by Amazon S3
    2. Uses 256-bit Advanced Encryption Standard (AES) keys for both object and master keys


By default, the Amazon S3 console, the AWS CLI version 1.11.108 and later, and all AWS SDKs released after May 2016 use Signature Version 4 signed requests sent to Amazon S3 over an SSL connection.
2. SSE using customer provided keys : Use customer provided encrypted key to encamp the data, after encryption the data key is destroyed
3. SSE using KMS - Define AWS KMS Master key to  encrypt unique object key (date key)  that will ultimately encrypt your object 
    1. When object is uploaded a request is sent to KMS to create object key
    2. KMS generates the object key and encrypt it with master key you specified earlier
    3. KMS returns encrypted object key and plain text object key  to Amazon S3
    4. S3 encrypts your object with plaintext object key, and stored the  encrypted object with object key (deletes the plain text object key in the process.
4. SSE KMS decryption process:
    1. To retrieve the encrypted object:
        1. S3 sends encrypted object key to KMS 
        2. LMS decrypted the encrypted object key using Master key  and retunes plaintext object key
        3. With plaintext object key , S3 decrypts the encrypted object
EBS:

Choose to encrypt using KMS Master key  which will encrypt unique volume key  and will ultimately encrypt the EBS volume

1. EC2 sends authenticated request to AWS KMS to create a  volume key.
2. AWS KMS generates a volume key encrypts it with KMS Master key and send the encrypted volume key and plaintext volume key to EC2
3. Plaintext volume key is stored in  memory to encrypt and decrepit  all data going in and out of attached EBS volume.

AMAzon Gaclier:
Before written to disk data is always automatically encrypted using AES-256 

AWS Storage Gateway:
Transfers your data using SSL and stores data encrypted at rest
In S3 or Glacier using their respective server side encryption scheme

Amazon EMR :

S3DistCp  is amazon EMR feature that moves large amount of data from S3 to HDFS and vice-versa as well as between S3 buckets
S3DistCp supports the ability to request S3 to use SSE  when it writes data to S3 bucket


https://d1.awsstatic.com/whitepapers/AWS_Securing_Data_at_Rest_with_Encryption.pdf
https://aws.amazon.com/security/security-resources/


 


