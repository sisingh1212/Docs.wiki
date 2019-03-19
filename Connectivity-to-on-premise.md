[YT link](https://www.youtube.com/watch?v=LNYY3bMSiHM)

Connectivity options
![](https://github.com/sisingh1212/Docs/blob/master/Screen%20Shot%202019-03-19%20at%206.06.52%20PM.png)


### Transit gateway - multi account support, same region

A transit gateway enables you to attach VPCs and VPN connections in the same Region and route traffic between them  
VPN consolidation and peering for 1000 of vpcs. 
Hub and spoke network designs
Transit gateway hub
can have multiple route tables
AWS Transit Gateway **doesn’t support routing between Amazon VPCs with overlapping CIDRs**.  
when you want  a vpn connection to multiple vpcs
![](https://github.com/sisingh1212/Docs/blob/master/trasitgateway.png). 

There are 2 ways where routes get propagated in the AWS Transit Gateway: 

* Routes propagated to/from on-premises networks: When you connect VPN, routes will propagate between the AWS Transit Gateway and your on-premises router using Border Gateway Protocol (BGP).
* Routes Propagated to/from Amazon VPCs: When you attach an Amazon VPC to an AWS Transit Gateway or resize an attached Amazon VPC, the Amazon VPC Classless Inter-Domain Routing (CIDR) will propagate into the AWS Transit Gateway route table using internal APIs (not BGP). CIDR is a method for allocating IP addresses and IP routing to slow the growth of routing tables on routers across the Internet, and to help slow the rapid exhaustion of IPv4 addresses. Routes in the AWS Transit Gateway route table will not be propagated to the Amazon VPC’s route table. Amazon VPC owner need to create static route to send Traffic to the AWS Transit Gateway.

Connecting non VPC public services using Transit gateway via vpn on direct connect


***

Direct connect gateway only allows  HYBRID connections, no 2 vpcs
If you want two VPC to connect with each other TRANSIT gateway or native vpc peering.  

