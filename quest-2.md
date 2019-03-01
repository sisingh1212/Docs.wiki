permissions ECS, task definition  
You have been tasked with building an ECS cluster using the EC2 launch type and need to ensure container instances can connect to the cluster. A colleague informed you that you must ensure the ECS container agent is installed on your EC2 instances. You have selected to use the Amazon ECS-optimized AMI.  

seup trust relationship to extend authntication from on premise msad to aws cloud  

perfect forward secrecy: Perfect Forward Secrecy is a feature that provides **additional safeguards** against the **eavesdropping of encrypted data**, through the use of a **unique random session key**. This prevents the decoding of captured data, even if the secret long-term key is compromised. 

Server Order Preference lets you configure the load balancer to enforce cipher ordering, providing more control over the level of security used by clients to connect with your load balancer.  

The new Predefined Security Policy simplifies the configuration of your load balancer by providing a recommended cipher suite that adheres to AWS security best practices. The policy includes the latest security protocols (TLS 1.1 and 1.2), enables Server Order Preference, and offers high security ciphers such as those used for Elliptic Curve signatures and key exchanges.

rpo in db  

ques 15 review  

api gateway , burst capacity

Your organization is deploying a multi-language website on the AWS Cloud. The website uses CloudFront as the front-end and the language is specified in the HTTP request:

·       http://d12345678aabbcc0.cloudfront.net/main.html?language=en

·       http://d12345678aabbcc0.cloudfront.net/main.html?language=sp

·       http://d12345678aabbcc0.cloudfront.net/main.html?language=fr

You need to configure CloudFront to deliver the cached content. What method can be used? answer below:
You can configure CloudFront do one of the following:

* Don't forward query strings to the origin at all. If you don't forward query strings, CloudFront doesn't cache based on query string parameters.

* Forward query strings to the origin, and cache based on all parameters in the query string.

* Forward query strings to the origin, and cache based on specified parameters in the query string.
* CloudFront to forward query strings to your origin   
* For **RTMP distributions**, you **cannot configure CloudFront** to **forward query string parameters** to your **origin**. If you have an **RTMP distribution**, before CloudFront forwards a request to the origin server, it **removes any query string parameters**. [more info](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/QueryStringParameters.html)

**_Singed URL_**  
A signed URL includes additional information, for example, an expiration date and time, that gives you more control over access to your content. This additional information appears in a policy statement, which is based on either a canned policy or a custom policy. When you create a signed URL, you write a policy statement in JSON format that specifies the restrictions on the signed URL, for example, how long the URL is valid.   
* Reuse policy statement for multiple files  
* Specify date and time users  can begin to access  you content  
* SPecify date and time, user can no longer access your content.  
* IP address or range of IP address for users who can access your content  
* signed uRL consists for base-64 encoded version , which results in longer URL  

**How signed URL works**
* CloudFront distribution, specify one or more trusted signers, which are the AWS accounts that you want to have permission to create signed URLs  
* ou develop your application to determine whether a user should have access to your content and to create signed URLs for the files or parts of your application that you want to restrict access to.   

*  user requests a file for which you want to require signed URLs.  
Your application verifies that the user is entitled to access the file: they've signed in, they've paid for access to the content, or they've met some other requirement for access.  
Your application creates and returns a signed URL to the user.  
The signed URL allows the user to download or stream the content.  

* CloudFront uses the public key to validate the signature and confirm that the URL hasn't been tampered with. If the signature is invalid, the request is rejected.  

When Does CloudFront Check the Expiration Date and Time in a Signed URL  
* Web:at the time of the HTTP request- If a client begins to download a large file immediately before the expiration time, the download should complete even if the expiration time passes during the download. If the TCP connection drops and the client tries to restart the download after the expiration time passes, the download will fail.

If a client uses Range GETs to get a file in smaller pieces, any GET request that occurs after the expiration time passes will fail.

* RTMP : CloudFront checks the expiration time in a signed URL at the start of a play event.
If a client starts to play a media file before the expiration time passes, CloudFront allows the entire media file to play. However, depending on the media player, pausing and restarting might trigger another play event. Skipping to another position in the media file will trigger another play event. If the subsequent play event occurs after the expiration time passes, CloudFront won't serve the media file.

**_Signed cookies_**
CloudFront signed cookies allow you to control who can access your content when you don't want to change your current URLs or when you want to provide access to multiple restricted files, for example, all of the files in the subscribers' area of a website.   

you write a policy statement in JSON format that specifies the restrictions on the signed URL, for example, how long the URL is valid.   
* Reuse policy statement for multiple files  
* Specify date and time users  can begin to access  you content  
* SPecify date and time, user can no longer access your content.  
* IP address or range of IP address for users who can access your content  
* signed uRL consists for base-64 encoded version , which results in longer URL  
How signed cookies work:
* In your CloudFront distribution, you specify one or more trusted signers, which are the AWS accounts that you want to have permission to create signed URLs and signed cookies.  
* You develop your application to determine whether a user should have access to your content and, if so, to send three Set-Cookie headers to the viewer.  [signed cookies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-signed-cookies.html) 

Use signed URLs in the following cases:

You want to use an RTMP distribution. Signed cookies aren't supported for RTMP distributions.

You want to restrict access to individual files, for example, an installation download for your application.

Your users are using a client (for example, a custom HTTP client) that doesn't support cookies.

Use signed cookies in the following cases:

You want to provide access to multiple restricted files, for example, all of the files for a video in HLS format or all of the files in the subscribers' area of website.

You don't want to change your current URLs.

If you are not currently using signed URLs and if your URLs contain any of the following query string parameters, you cannot use either signed URLs or signed cookies:

Expires

Policy

Signature

Key-Pair-Id

CloudFront assumes that URLs that contain any of those query string parameters are signed URLs and therefore won't look at signed cookies.

  



query string parameter, singned url, signed cookies,   44\


can memcached andr edis be mixec 

delete protection, or instnce protection  


what is  x forwarede for 

q 53, 54  


