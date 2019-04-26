Read - http://jayendrapatil.com/aws-cloudfront/  
# CDN - Content delivery network is a system of **distributed servers (network)** that delivers webpages and other content to an user based on  the **geographic locations** of the users,  **the origin of the webpage and  a content delivery server.** . 

* Edge location - This is the location where content will be cached
* Origin - Origin of all files which CDN is going to distribute - **SECHEL** - S3 buck, EC2 instance, Elastic laod balancer or Route53  
* Distribution - Name of the CDN collection of edge locations. 
Used for :
1. Web distribution -  Typically used for websites
1. RTMP - Used for  streaming  videos

### Facts:
* Edge locations are not only read only, you can write into them too
* Objects are cached for the life of the TTL
* You can clear cached objects but you will be charged

Important: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/QueryStringParameters.html  
### Cloudfront:

Yes. You do not need to make any changes to your CloudFront distributions; this feature is enabled by default for all new and existing CloudFront distributions. 

Yes, the Geo Restriction feature lets you specify a list of countries in which your users can access your content. 

Alternatively, you can specify the countries in which your users cannot access your content. I

By default, if no **cache control header** is set, each edge location checks for an updated version of your file whenever it receives a request more than 24 hours after the previous time it checked the origin for changes to that file. This is called the “expiration period.” You can set this expiration period as short as 0 seconds, or as long as you’d like, by setting the **cache control headers on your files in your origin**.



multiple options for removing a file from the edge locations:

* You can simply delete the file from your origin and as content in the edge locations reaches the expiration period defined in each object’s HTTP header,
* you can use the **Invalidation API** to remove the object from all Amazon CloudFront edge locations(which will be charged)


Amazon CloudFront currently supports **GET, HEAD, POST, PUT, PATCH, DELETE and OPTIONS** requests.





Amazon CloudFront does not cache the responses to POST, PUT, DELETE, and PATCH requests – these requests are proxied back to the origin server. You may enable caching for the responses to OPTIONS requests.



**HTTP/2 is automatically enabled for all new CloudFront distributions**.

### Signed URL signed cookies and query string parameter
![](https://github.com/sisingh1212/Docs/blob/master/Screen%20Shot%202019-03-19%20at%2012.36.38%20PM.png)
signed URL - IP, start time, end time

WAF - Block and allow content based on based on characterirtics of HTTP request


**WebSocket is a real-time communication protocol** that provides **bidirectional communication between a client and a server over a long-held TCP connection**. By using a persistent open connection, the client and the server can send real-time data to each other without the client having to frequently reinitiate connections checking for new data to exchange. WebSocket connections are often used in **chat applications, collaboration platforms, multiplayer games, and financial trading **platforms. 


Many web applications collect sensitive data such as credit card numbers from users that is then processed by application services running on the origin infrastructure. All these web applications use **SSL/TLS encryption between the end user and CloudFront**, and **between CloudFront and your origin**. Now, your origin could have multiple micro-services that perform critical operations based on user input. 



With **field-level encryption**, CloudFront’s edge locations can encrypt the credit card data. F



**Server Name Indication (SNI) is an extension of the Transport Layer Security (TLS) protocol**. 



**Yes, Amazon CloudFront has an optional private content feature**. 



As an AWS customer, you get **AWS Shield Standard** at no additional cost. 





can integrate your CloudFront distribution with AWS WAF, a web application firewall that helps protect web applications from attacks by allowing you to configure rules based on IP addresses, HTTP headers, and custom URI strings. 



AWS WAF can block, allow, or monitor (count) web requests for your web application. 



Yes, Amazon CloudFront provides you with multiple options to deliver on-demand video content. 



For the current limit on the number of distributions that you can create for each AWS account



The maximum size of a **single file** that can be delivered through **Amazon CloudFront is 20 GB**. 



When you **create or modify** a CloudFront distribution, you can **enable access logging**. When enabled, this feature will automatically write detailed log information in a W3C e



Yes. Amazon CloudFront supports **cost allocation tagging**. 

Performance and security  enhancements:
* SSL session tickets
* OCSP Stapling
* Perfect forward secrecy

**Lambda@Edge** allows you to run **code at global AWS edge locations without provisioning or managing servers**, responding to end users at the lowest network latency. You just upload your Node.js code to AWS Lambda and configure your function to be triggered in response to Amazon CloudFront requests (i.e., when a viewer request lands, when a request is forwarded to or received back from the origin, and right before responding back to the end user). The code is then ready to execute at every AWS edge location when a request for content is received, and scales with the volume of requests across CloudFront edge locations.





Amazon CloudFront charges are based on actual usage of the service in four areas: 

**Data Transfer Out** - 

data transferred out from Amazon CloudFront edge locations,(GB)
****If you use an AWS origin (such as Amazon S3, Amazon EC2, and so on), effective December 1, 2014, we do not charge for AWS data transfer out to Amazon CloudFront. This applies to data transfer from all AWS Regions to all global CloudFront edge locations.****

the volume of data transferred out, measured in GB, from the Amazon CloudFront edge locations to your origin (both AWS origins and other origin servers). 
**HTTP/HTTPS Requests**, 

**Invalidation Requests**, and - You can request up to 1,000 paths each month from Amazon CloudFront at no additional charge. Beyond the first 1,000 paths, you will be charged per path listed in your invalidation requests.



 
***
When you want to deliver content to customer using your own domain and your own certificate:  
Dedicated IP Custom SSL certificates associated with a CloudFront distribution.
SNI Custom SSL Certificate

***



### Cloudfront

a CDN can:

**Offload traffic** served directly from the content provider’s origin infrastructure.  
Help manage denial-of-service attacks by absorbing some of the traffic.  
Offer higher availability, lower network latency, and lower packet loss.  
Sometimes reduce your hosting costs.  
Handle increased numbers of concurrent users.  


Amazon CloudFront, you can also:

Enable AWS WAF (Web Application Firewall) which can help secure your content.  
Engage in many e-commerce activities, since CloudFront is PCI DSS Compliant.  
Configure the default TTL & Max TTL values (to control how long CloudFront will hold items in cache).  
Invalidate Multiple Objects.  
Add signed cookies for private content.  
Add support for advanced SSL features: Perfect Forward Secrecy, OCSP Stapling, and Session Tickets.  
Use CloudFront as part of the AWS Free Usage Tier.  


***

### Cloudfront

You can configure Amazon CloudFront to create log files that contain detailed information about every user request that Amazon CloudFront receives. **These access logs** are available for both web and RTMP distributions.62 Additionally, Amazon CloudFront integrates with Amazon CloudWatch metrics so that you can monitor your website or application.63



Amazon CloudFront has two pricing components: regional data transfer out (per GB) and requests (per 10,000). As part of the Free Usage Tier, new AWS customers don’t get charged for 50 GB data transfer out and 2,000,000 HTTP and HTTPS requests each month for one year


Note that if you use an AWS service as the origin (for example, Amazon S3, Amazon EC2, Elastic Load Balancing, or others), data transferred from the origin to edge locations (i.e., Amazon CloudFront “origin fetches”) will be free of charge. For web distributions, data transfer out of Amazon CloudFront to your origin server will be billed at the “Regional Data Transfer Out of Origin” rates.


Perfect forward secrecy - used by cloudfront as well as ELB


![](https://github.com/sisingh1212/Docs/blob/master/Screen%20Shot%202019-03-19%20at%201.39.31%20PM.png)

Additional security features:
WAF - layer 7  
AWS sheiled advacned - layer 3,4  
AWS cerificate manager  
AWS config  
 AWS cloudwatch  

***

 If u are using Amazon **S3 bucket** configured as a **website endpoint**, you must set it up with **CloudFront as a custom origin** and you can't use the origin access identity feature . You can restrict access to content on a custom origin by using **custom headers**.  
Forwarding custom headers only applies to web distributions.  
You can configure CloudFront to include custom headers whenever it forwards a request to your origin. [document_link](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/forward-custom-headers.html#forward-custom-headers-restrict-access)  
 you can use custom headers to prevent users from bypassing CloudFront and requesting content directly from your origin.  

You can control user access to your private content in two ways, as shown in the following illustration:

* Restrict access to files in CloudFront edge caches

* Restrict access to files in your Amazon S3 bucket (unless you've configured it as a website endpoint)  

***

**Restricting Access to Files in CloudFront Edge Caches**
You can configure CloudFront to require that users access your files using either signed URLs or signed cookies. You then develop your application either to create and distribute signed URLs to authenticated users or to send Set-Cookie headers that set signed cookies on the viewers for authenticated users. (To give a few users long-term access to a limited number of files, you can also create signed URLs manually.)

When you create signed URLs or signed cookies to control access to your files, you can specify the following restrictions:

An ending date and time, after which the URL is no longer valid.

(Optional) The date and time that the URL becomes valid.

(Optional) The IP address or range of addresses of the computers that can be used to access your content.

One part of a signed URL or a signed cookie is hashed and signed using the private key from a public/private key pair. When someone uses a signed URL or signed cookie to access a file, CloudFront compares the signed and unsigned portions of the URL or cookie. If they don't match, CloudFront doesn't serve the file.

**Restricting Access to Files in Amazon S3 Buckets**
You can optionally secure the content in your Amazon S3 bucket so users can access it through CloudFront but cannot access it directly by using Amazon S3 URLs. This prevents anyone from bypassing CloudFront and using the Amazon S3 URL to get content that you want to restrict access to. This step isn't required to use signed URLs, but we recommend it. Be aware that this option is only available if you have not set up your Amazon S3 bucket as as website endpoint.
To require that users access your content through CloudFront URLs, you perform the following tasks:

Create a special CloudFront user called an origin access identity.

Give the origin access identity permission to read the files in your bucket.

Remove permission for anyone else to use Amazon S3 URLs to read the files.

***
### Query string parameters 
For RTMP distributions, you cannot configure CloudFront to forward query string parameters to your origin. If you have an RTMP distribution, before CloudFront forwards a request to the origin server, it removes any query string parameters. [Query string parameters](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/QueryStringParameters.html)

Amazon S3 and some HTTP servers do not process cookies. Do not configure CloudFront cache behaviors to forward cookies to an origin that doesn't process cookies, or you'll adversely affect cacheability and, therefore, performance   

***

The CloudFront **geo restriction** (blacklist or whitelist) feature lets you control distribution of your content at **the country leve**l for all files that you're distributing with a given web distribution. If you have geographic restrictions on where your content can be distributed and the restrictions don't follow country boundaries, or if you want to limit access to only some of the files that you're distributing through CloudFront, you can combine CloudFront with a **third-party geolocation** service. This can allow you to control access to your content based not only on country but also based on city, zip or postal code, or even latitude and longitude.
***
![domain](https://github.com/sisingh1212/Docs/blob/master/domains.png)

***
Good one - basics - https://www.youtube.com/watch?v=AAq-DDbFiIE