your Amazon VPC to remote networks and users using the following VPN connectivity options.   

your VPC by attaching a **virtual private gateway to the VPC**, creating a **custom route table**, **updating your security group rules**, and creating an **AWS Site-to-Site VPN **(Site-to-Site VPN) connection.  

Site-to-Site VPN supports Internet Protocol security (IPsec) VPN connections.   

Site-to-Site VPN connection is either an AWS Classic VPN or an AWS VPN  

do not support IPv6 traffic through a Site-to-Site VPN connection  
https://docs.aws.amazon.com/vpn/latest/s2svpn/Examples.html 
**Components**:
Virtual private gateway 
* A virtual private gateway is the **VPN concentrator** on the **Amazon side** of the Site-to-Site VPN connection.  
* virtual private gateway, you can specify the private Autonomous System Number (ASN) for the Amazon side of the gateway.  
* 
Customer gateway:
* A customer gateway is a **physical device or software application** on **customer  side** of the Site-to-Site VPN connection. 
* **Site-to-Site VPN connection, you must create a customer gateway resource in AWS**  


If your VPN device supports Border Gateway Protocol (BGP), specify dynamic routing when you configure your Site-to-Site VPN connection. If your device does not support BGP, specify static routing.   

Route tables determine where network traffic is directed. In your route table, you must add a route for your remote network and specify the virtual private gateway as the target.    

Each Site-to-Site VPN connection **has two tunnels**, with each tunnel using a **unique virtual private gateway public IP address**.  

***

### VPN CloudHub   

If you have multiple AWS Site-to-Site VPN connections, you can provide secure communication between sites using the AWS VPN CloudHub.  

The VPN CloudHub operates on a simple hub-and-spoke model that you can use with or without a VPC.  

This enables your remote sites to communicate with each other, and not just with the VPC.   

Sites that use AWS Direct Connect connections to the virtual private gateway can also be part of the AWS VPN CloudHub. For example, your corporate headquarters in New York can have an AWS Direct Connect connection to the VPC and your branch offices can use Site-to-Site VPN connections to the VPC. The branch offices in Los Angeles and Miami can send and receive data with each other and with your corporate headquarters, all using the AWS VPN CloudHub.    

***

### AWS Client 
AWS Client VPN is a managed client-based VPN , enables you to securely access your AWS resources and resources in your on-premises network. 

With Client VPN, you can access your resources from any location using an OpenVPN-based VPN client  

**Components**:
Client VPN endpoint - The Client VPN endpoint is the resource that you create and conﬁgure to enable and manage client VPN sessions. It is the resource where all client VPN sessions are terminated.   

Target network - A target network is the network that you associate with a Client VPN endpoint. A subnet from a VPC is a target network.   

Route - Each Client VPN endpoint has a route table that describes the available destination network routes.  

Authorization rules  - An authorization rule restricts the users who can access a network.  

Clinet - The end user connecting to the Client VPN endpoint to establish a VPN session.  

***