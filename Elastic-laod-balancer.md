https://www.youtube.com/watch?v=VIgAT7vjol8.

https://aws.amazon.com/elasticloadbalancing/features/#Details_for_Elastic_Load_Balancing_Products  

Distributes application traffic to multiple targets - EC2 instances, IP addresses and containers. 
![elbs](https://github.com/sisingh1212/Docs/blob/master/elbs.png)

|Application|Network|Classic|
|-----------|-------|-------|
|Operating at request level|connection level - suitable for high throughput/millions of request|both layer 7 and layer 4 (not feautur e rich)|
|HTTPS/HTTPs|TCP|both http/s and TCP|
|Terminates yr connections|Assign static IP- Elastic IP-whitelist firewall||
|Feature rich load balancer|Preservation of the source IP||
|Content based - path based or host-name based|Connection based load balancing||
|Well suited for container appls|Static IP support and applications with long running connections||
|Web sockets - full duplex communication|||
|HTTP/2 support- page load must faster|||
|API delete protection|removes need of proxy protocol||
|Performace improvement for streaming applications|||
|API delete protection|||
|supports both IPv4 and IPv6|||


***
Load balancer >> Listener(port and protocol) >> Target groups  
Virtual grouping of targets(EC2, IP and containers),lambda function as targets in a a target group should be homogeneous  
Health check is configured on target groups, associate autoscaling to target grp and scale target groups individually.  
Target can be associated with different target groups.
Rules - conditions and actions 
***

IP as a target:EC2 IP, ECS IP, on-Prem IP or classic Link IP, inside VPC
***

Application load balancer allows  redirection - HTTP > HTTPS; HTTP> HTTP, HTTPS> HTTPS
Fixed response - based on rule
Slow start
perfect forward secrecy
WAF
SNI - Server name indication- Multiple TLS secured application each with its own TLS certificate. Bind multiple  certitificate with a singl elistener - RSA and ECDSA support. 

***

Network loadbalancer - 

Along with application health check , there is network healthchekcs
It has flow logs instead of access logs 

![](https://github.com/sisingh1212/Docs/blob/master/differents.png)

***
Elastic Load Balancing supports the following protocols:

HTTP

HTTPS (secure HTTP)

TCP

SSL (secure TCP)  


