# Security token service

The AWS Security Token Service (STS) is a web service that **enables** you to **request temporary, limited-privilege credentials** for AWS Identity and Access Management **(IAM) users** or for users that you authenticate (**federated users**).  
The SDKs provide a convenient way to create programmatic access to STS.  

By using information collected by CloudTrail, you can determine **what requests** were successfully made to STS, **who made the request**, **when it was made,** and so on  

Following actions are supported:  

**AssumeRole** - returns set of temporary security credntials to access AWS resource you might not have normall access to.  
temporary credentials consist of an access key ID, a secret access key, and a security token.  

**you use AssumeRole for cross-account access or federation**  

**You cannot use AWS account root user credentials to call AssumeRole**.  
the temporary security credentials created by AssumeRole last **for one hour**.

You can provide a value from 900 seconds (15 minutes) up to the maximum session duration setting for the role. This setting can have a value from 1 hour to 12 hours. 

**To assume a role**, your AWS account must be **trusted by the role**. The **trust relationship** is defined in the **role's trust policy** when the role **is created**. That **trust policy states** which **accounts are allowed** to **delegate access** to this account's role.  

### AssumeRolewith SAML  
Returns a set of temporary security credentials for users who have been authenticated via a SAML authentication response.   

**tying an enterprise identity store** or **directory** to **role-based AWS access** without user-specific credentials or configuration.  

Applications can use these temporary security credentials to sign calls to AWS services.  

The temporary security credentials created by AssumeRoleWithSAML can be used to make API calls to any AWS service with the following exception: you cannot call the STS service's GetFederationToken or GetSessionToken API operations  

IAM permissions policy to this operation. If you pass a policy to this operation, the resulting temporary credentials have the permissions of the assumed role and the policy that you pass.   


Before your application can call AssumeRoleWithSAML, you must configure your SAML identity provider (IdP) to issue the claims required by AWS. Additionally, you must use AWS Identity and Access Management (IAM) to create a SAML provider entity in your AWS account that represents your identity provider. You must also create an IAM role that specifies this SAML provider in its trust policy.   

Before you r appplication can call assumeRolewithSAML:
* Create a SAML identity provider (IDp)  
* Create a SAML provider entity in your account using IAM
* Create a role policy which specifies this SAMl provider in its trust policy   

Calling AssumeRoleWithSAML can result in an entry in your AWS CloudTrail logs.   


The AssumeRoleWithSAML API operation returns a set of temporary security credentials for federated users who are authenticated by your organization's existing identity system. The users must also use SAML 2.0 (Security Assertion Markup Language) to pass authentication and authorization information to AWS. This API operation is useful in organizations that have integrated their identity systems (such as Windows Active Directory or OpenLDAP) with software that can produce SAML assertions. Such an integration provides information about user identity and permissions   

This is an unsigned call, which means that the app does not need to have access to any AWS security credentials in order to make the call. 


### AssumeRoleWithWebIdentity  (unsigned call)
Returns a set of temporary security credentials for users who have been authenticated in a mobile or web application with a web identity provider. 
Example providers include Amazon Cognito, Login with Amazon, Facebook, Google, or any OpenID Connect-compatible identity provider.   

For mobile applications, we recommend that you use Amazon Cognito.  

Instead, the identity of the caller is validated by using a token from the web identity provider.   

Before your application can call AssumeRoleWithWebIdentity, you must have an **identity token from a supported identity provider** and **create a role that the application can assume**. The role that your application assumes must trust the identity provider that is associated with the identity token. In other words, **the identity provider must be specified in the role's trust policy**. 

When you call AssumeRoleWithWebIdentity, AWS verifies the authenticity of the token. For example, depending on the provider, AWS might make a call to the provider and include the token that the app has passed. Assuming that the identity provider validates the token, AWS returns the following information to you:

    A set of temporary security credentials. These consist of an access key ID, a secret access key, and a session token.

    The role ID and the ARN of the assumed role.

    A SubjectFromWebIdentityToken value that contains the unique user ID.

When you have the temporary security credentials, you can use them to make AWS API calls.  



GetCallerIdentity - Returns details about the IAM identity whose credentials are used to call the API.   

GetFederationToken - Returns a set of temporary security credentials (consisting of an access key ID, a secret access key, and a security token) for a federated user.  

 A typical use is in a proxy application that gets temporary security credentials on behalf of distributed applications inside a corporate network. You must call the GetFederationToken operation using the long-term security credentials of an IAM user.  

GetSessionToekn - Returns a set of temporary credentials for an AWS account or IAM user. The credentials consist of an access key ID, a secret access key, and a security token. Typically, you use GetSessionToken if you want to use MFA to protect programmatic calls to specific AWS API operations like Amazon EC2 StopInstances. MFA-enabled IAM users would need to call GetSessionToken and submit an MFA code that is associated with their MFA device.

Determine whether a request is allowed or  denied in an account:

Deny evaluation  >> AWS Org Service control policies >> Resource based policy >> IAM permission boundaries  >> Session policy >> Identity based policy >> Error  

### ExternalID:
At times, you need to give a third party access to your AWS resources (delegate access). One important aspect of this scenario is the External ID,   

VERY NICE - https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-user_externalid.html  

* You are owner and proviing access to another account
* Other account  provides you with External Id and account id
*  In your account , you create a role (**permission policy and trust policy**) and specify the external id in your trust policy, also you assign the permissions to the particular account.
* You get a ARN for this role you created in the above step, you pass on the ARN to the external user/account.
* THey can call assumeRole:STS using ARna nd external id to get access to  your resources..  


https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp_request.html

You can also call GetFederationToken using the security credentials of an AWS account root user, but we do not recommend it. Instead, we recommend that you create an IAM user for the purpose of the proxy application. 
Grants users limited and temporary access to AWS resources.

Sources:
* Federation - ( AD) uses
1. SAML
2. Grants temp access based off users AD creds Does not needs to be ijn IAM
3. SSO allows users to log into AWS console without assigning IAM creds.
* Federation with mobile apps
1. Use FBok, amazon, google or other openID providers to login
* Cross account access
1. Lets users from one AWS account access resources in another 



### Federation - combining or joining list of users in one domain(IAM) with list if users in aother dimain( AD.Facebook)


### Identity broker - service that allows you to take an identity from point A and join it( federate it) to point B


Signing Requests

To sign a request, you first calculate a hash (digest) of the request. Then you use the hash value, some other information from the request, and your secret access key to calculate another hash known as the signature. Then you add the signature to the request in one of the following ways:

    Using the HTTP Authorization header.

    Adding a query string value to the request. Because the signature is part of the URL in this case, this type of URL is called a presigned URL.

Signature Versions

AWS supports two signature versions: Signature Version 4 and Signature Version 2. You should use Signature Version 4. 


QUERY API  
### Endpoints:
IAM and AWS STS each have a single global endpoint:

    (IAM) https://iam.amazonaws.com

    (AWS STS) https://sts.amazonaws.com

AWS STS also supports sending requests to regional endpoints in addition to the global endpoint.  

AWS STS also supports sending requests to regional endpoints in addition to the global endpoint. Before you can use AWS STS in a region, you must first activate STS in that region for your AWS account  



### Identity store - service like AD, 

### Identities

***

By default, the AWS Security Token Service (AWS STS) is available as a global service, and all AWS STS requests go to a single endpoint at https://sts.amazonaws.com.  

***

MUST read 0 assumerole and getfederationtoken difference
***
When you activate a region for an account, you enable the STS endpoints in that region to issue temporary credentials for users and roles in that account when a request is made to an endpoint in the region. The credentials are still recognized and usable globally. It is not the account of the caller, but the account from which temporary credentials are requested that must activate the region.  

https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp_request.html

***
https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp_request.html  

|AssumeRole|AssumeRoleWithWebIdentity|AssumeRoleWithSAML|GetFederationToken|The GetSessionToken|
|-----------|-------------------------|-----------------|-------------------|------------------|
|Cross-Account Delegation and Federation Through a Custom Identity Broker|Federation Through a Web-based Identity Provider|Federation Through an Enterprise Identity Provider Compatible with SAML 2.0|Federation Through a Custom Identity Broker|Temporary Credentials for Users in Untrusted Environments|
|The AssumeRole API operation is useful for allowing existing IAM users to access AWS resources that they don't already have access to, such as resources in another AWS account|The AssumeRoleWithWebIdentity API operation returns a set of temporary security credentials for federated users who are authenticated through a public identity provider|The GetFederationToken API operation returns a set of temporary security credentials for federated users. This API differs from AssumeRole in that the default expiration period is substantially longer (12 hours instead of one hour).|dd|The GetSessionToken API operation returns a set of temporary security credentials to an existing IAM user. Because the credentials are temporary, they provide enhanced security when you have an IAM user who accesses your resources through a less secure environment, such as a mobile device or web browser. |
| It is also useful as a means to temporarily gain privileged access—for example, to provide multi-factor authentication (MFA). You must call this API using existing IAM user credentials.|||The GetFederationToken call returns temporary security credentials that consist of the security token, access key, secret key, and expiration. You can use GetFederationToken if you want to manage permissions inside your organization (for example, using the proxy application to assign permissions). To view a sample application that uses GetFederationToken|
|Use the DurationSeconds parameter to specify the duration of the role session from 900 seconds (15 minutes) up to the maximum session duration setting for the role. | 900 seconds (15 minutes) up to the maximum session duration setting for the role.|900 seconds (15 minutes) up to the maximum session duration setting for the role|The resulting credentials are valid for the specified duration, between 900 seconds (15 minutes) to 129,600 seconds (36 hours).|By default, temporary security credentials for an IAM user are valid for a maximum of 12 hours. But you can request a duration as short as 15 minutes or as long as 36 hours using the DurationSeconds parameter.|
| If you do not pass this parameter, the temporary credentials expire in one hour. |A call to AssumeRoleWithWebIdentity is not signed (encrypted)|This is an unsigned call| The GetFederationToken call returns temporary security credentials that consist of the security token, access key, secret key, and expiration. You can use GetFederationToken if you want to manage permissions inside your organization (for example, using the proxy application to assign permissions). To view a sample application that uses GetFederationToken| 
||||

