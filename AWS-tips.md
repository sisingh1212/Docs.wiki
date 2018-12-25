https://cloudacademy.com/blog/page/4/ and acloudguru blogs are rich in information
https://acloud.guru/forums/aws-certified-solutions-architect-associate/discussion/-KSDNs4nfg5ikp6yBN9l/exam_feedback
and jayendra patil blog - http://jayendrapatil.com/aws-storage-gateway/
I passed the exam a week ago. I just want to mention that there were a lot of questions on these topics: DynamoDB, Lambda, S3 and STS. I was surprised by how many out of the 65 questions were on those mentioned topics. To prepare for the exam, I took the following courses in Udemy: (1) acloud guru csaa course (2) Jon Bonso practice tests - I got his sampler version for free and because the sampler was good, I bought the full version with 6 sets of practice tests. Ryan's videos and Jon Bonso's practice tests were my two main resources and the reasons why I passed the exam on my first try. I also read a lot of whitepapers and watched Youtube videos. The Jon Bonso practice tests helped me a lot in terms of simulating the exam environment. My suggestion is for everyone to do a lot of readings and practice tests. Good luck!http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EBSEncryption.html

/32 subnet is valid - generally yes but in AWS there are 5 IPs reserved in any subnet by default so you can not create a subnet less then /28 https://aws.amazon.com/vpc/faqs/ Q. Is there a limit on how large or small a subnet can be? The minimum size of a subnet is a /28 (or 14 IP addresses.) for IPv4. Subnets cannot be larger than the VPC in which they are created. For IPv6, the subnet size is fixed to be a /64. Only one IPv6 CIDR block can be allocated to a subnet.

The allowed block size is between a /28 netmask and /16 netmask.

https://vceguide.com/which-of-the-following-are-use-cases-for-amazon-dynamodb/

b/c while snapshot of an AWS EBS is taking place, that data is accessible

 


