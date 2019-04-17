Region is a geographical area, having 2 or more availibility zone
AWS Endpoint  used for caching content, cloud front, CDN around 150 Edge locations


19 regions, 57 availability zones,   

IAM features:https://www.youtube.com/watch?v=YQsK4MtsELU
Centralized control of AWS account
Shared access to AWS account
Granular permission
Identity federation
MFA
Allows you to set up your password policy
PCI DSS compliant
Provides temporary access to users/services if a need be
Integrates with different AWS services


***
### Security identity and compliance  

https://account_number.signin.aws.amazon.com/console
Very Nice video IAM - https://www.youtube.com/watch?v=YQsK4MtsELU  
***

Role - Secure way to grant access to entities you trust.
* IAM users in another account
* Application which needs AWS resources
* An AWS service that needs to act on respouceson your account
*  Users from corporate directory who use identity federation with SAML

***
 New Users have no permissions when they are first created


***

### Within account policies
![](https://github.com/sisingh1212/Docs/blob/master/Screen%20Shot%202019-03-22%20at%205.14.06%20PM.png)

***

Across account policies
![](https://github.com/sisingh1212/Docs/blob/master/Screen%20Shot%202019-03-22%20at%205.18.54%20PM.png)
***

### IAM
An IAM role is an IAM entity that defines a set of permissions for making AWS service requests. I
By default, IAM users don't have permission to create or modify Amazon EC2 resources  

Multiple IAM roles to single instance  - **NO**
Single IAM role to multiple instance -  **YES**  


IAM roles are not associated with a specific user or group. Instead, trusted entities assume roles, such as IAM users, applications, or AWS services such as EC2.  

Amazon EC2 uses an instance profile as a container for an IAM role.   

IAM roles allow you to delegate access with defined permissions to trusted entities without having to share long-term access keys. 

You create a role in a way similar to how you create a user—name the role and attach a policy to it. 

ou can create an IAM role and attach it to an instance during or after launch.  

detach an IAM role from a running or stopped instance.   



You assume an IAM role by calling the AWS Security Token Service (STS) AssumeRole APIs (in other words, AssumeRole, AssumeRoleWithWebIdentity, and AssumeRoleWithSAML). These APIs return a set of temporary security credentials that applications can then use to sign requests to AWS service APIs.





An IAM user has permanent long-term credentials and is used to directly interact with AWS services. An IAM role does not have any credentials and cannot make direct requests to AWS services. IAM roles are meant to be assumed by authorized entities, such as IAM users, applications, or an AWS service such as EC2.



We cant add IAM role to IAM group

Indline policies

User policy size cannot exceed 2,048 characters.
Role policy size cannot exceed 10,240 characters.
Group policy size cannot exceed 5,120 characters.
Managed policies:

You can add up to 10 managed policies to a user, role, or group. The size of each managed policy cannot exceed 6,144 characters.



You are limited to 1,000 IAM roles under your AWS account. If you need more roles, submit the IAM limit increase request form with your use case, and we will consider your request.



IAM roles for EC2 instances simplifies management and deployment of AWS access keys to EC2 instances. 



Although a role is usually assigned to an EC2 instance when you launch it, a role can also be assigned to an EC2 instance that is already running.



You can also change the permissions on the IAM role associated with a running instance, and the updated permissions take effect almost immediately.Yes. You can add an IAM role as an additional parameter in an Auto Scaling launch configuration and create an Auto Scaling group with that launch configuration. All EC2 instances launched in an Auto Scaling group that is associated with an IAM role are launched with the role as an input parameter.



Take auto scaling launch configuration, add the role as an additional parameter,  All EC2 instances launched in an Auto Scaling group that is associated with an IAM role are launched with the role as an input parameter. 





No. You can only associate one IAM role with an EC2 instance at this time. 



Yes. IAM roles for EC2 instances also work in Amazon Virtual Private Cloud (VPC), with spot and reserved instances.





A service-linked role is a type of role that links to an AWS service (also known as a linked service) such that only the linked service can assume the role. Using these roles, you can delegate permissions to AWS services to create and manage AWS resources on your behalf.



 If you no longer want an AWS service to perform actions on your behalf, you can delete its service-linked role. 



IAM policies are evaluated together with the service’s resource-based policies. When a policy of any type grants access (without explicitly denying it), the action is allowed. 



Managed policies can only be attached to IAM users, groups, or roles. You cannot use them as resource-based policies.



Yes. Using IAM roles, IAM users and federated users can access resources in another AWS account via the AWS Management Console, the AWS CLI, or the APIs.



policy simulator is a tool to help you understand, test, and validate the effects of your access control policies.



URL for new user - https://My_AWS_Account_ID.signin.aws.amazon.com/console/





Q: What are temporary security credentials? 

Temporary security credentials consist of the AWS access key ID, secret access key, and security token. Temporary security credentials are valid for a **specified duration and for a specific set of permissions**. Temporary security credentials are sometimes simply referred to as tokens. Tokens can be requested for **IAM users or for federated users** you manage in your own corporate directory. 



You can call the **GetFederationToken**, **AssumeRole**, **AssumeRoleWithSAML**, or **AssumeRoleWithWebIdentity** STS APIs.



IAM users can request temporary security credentials for their own use by calling **the AWS STS GetSessionToken API**. The **default** expiration for these temporary credentials is **12 hours**; the minimum is **15 minutes**, and the **maximum is 36 hours**.



**Temporary credential requests **cant be revoked**  prior to its  expiration**

**Cant reactivate or extend the expiration of temporary security credentials**





AWS Identity and Access Management (IAM) supports identity federation for delegated access to the AWS Management Console or AWS APIs. With identity federation, external identities are granted secure access to resources in your AWS account without having to create IAM users. These external identities can come from your corporate identity provider (such as Microsoft Active Directory or from the AWS Directory Service) or from a web identity provider





request temporary security credentials for your federated user using an AssumeRole API, you can optionally include an access policy with the request. 



Depending on the API used to create the temporary security credentials, you can specify a session limit between 15 minutes and 36 hours (for GetFederationToken and GetSessionToken) and between 15 minutes and 12 hours (for AssumeRole* APIs), during which time the federated user can access the console.

***

### Federated users:

**Federated access** simply allows **external entities** to temporarily **connect and access AWS resources** without requiring an **existing IAM user account**. Unlike the restriction with IAM users(**5000**), **there are no limits on the number of federated users you can have.**

**Enterprise/web**  Identity Federation .  



The Security Token Service (STS) is an AWS web service that allows you to gain temporary security credentials for federated users via IAM benefiting from existing access roles and policies. 



### The AWS Trusted Advisor 





The AWS Trusted Advisor is like having your own AWS specialist constantly looking over your shoulder ensuring you are keeping an eye on your infrastructure for **optimal performance, security and best practices**. 

From here it can displays checks for up to **47 different elements** across **4 different areas**:

Cost optimization. 
Security. 
Fault Tolerance. 
Performance Improvement. 
**COPISEFATO**
***


https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_saml.html
With **identity provider(IdP)** you  Can  can manage your **user identities outside of AWS** no need of creating IAM users in the AWS account, This is useful if your organization** already has its own identity system**, such as a **corporate user directory**. 

You use IdP, **you create IAM identity provider entity** to **establish a trust relationship between  your aWS account** and entity.  IAM supports IdP compatible with SAML, Open ID.

Instead, build your app so that it requests temporary AWS security credentials dynamically when needed using web identity federation.   

**With web identity federation**, you don't need to create **custom sign-in code ** or **manage your own user identities**. Instead, users of your app can sign in using a **well-known external identity provider (IdP)**, such as Login with Amazon, Facebook, Google, or any other OpenID Connect (OIDC)-compatible IdP. They can receive an authentication token, and then exchange that token for temporary security credentials in AWS that map to an IAM role with permissions to use the resources in your AWS account.   

**Amazon Cognito because it acts as an identity broker and does much of the federation work for you**. For mobile apps.

In the app's code, Adele calls the sign-in interface for the IdP that she configured previously. The IdP handles all the details of letting the user sign in, and the app gets an OAuth access token or OIDC ID token from the provider. Adele's app can trade this authentication information for a set of temporary security credentials that consist of an AWS access key ID, a secret access key, and a session token. The app can then use these credentials to access web services offered by AWS. The app is limited to the permissions that are defined in the role that it assumes. 

