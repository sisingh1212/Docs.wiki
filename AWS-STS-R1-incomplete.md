# Security token service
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

### Identity store - service like AD, 

### Identities