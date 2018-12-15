# CDN - Content delivery network is a system of **distributed servers (network)** that delivers webpages and other content to an user based on  the **geographic locations** of the users,  **the origin of the webpage and  a content delivery server.** . 

* Edge location - This is the location where content will be cached
* Origin - Origin of all files which CDN is going to distribute - S3 buck, EC@ iinstance, Elastic laod balancer or Route53  
* Distribution - Name of the CDN collection of edge locations. 
Used for :
1. Web distribution -  Typically used for websites
1. RTMP - Used for  streaming  videos

### Facts:
* Edge locations are not only read only, you can write into them too
* Objects are cached for the life of the TTL
* You can clear cached objects but you will be charged