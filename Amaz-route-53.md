# Route 53  

Route 53 internet namespaces au, uk,com,gov  
Name server that loads entire zone is authoritative to that zone as route 53  
Resolvers - client half of DNS client server system  
Resolvers take applications request for data in DNS and transalte them into dns queries Resolver then awaits for response It may retranmits the query after timeout It may fallback to querying a different name serer or different nming service  
 entirely
Reolution is a process by which resolvers and name servers ooperate to locate dta stored in DNS  
resource records units of data stored in the DNS nsamespace in DNS message theyh have binary formay in zone data file textual format  

### Domain registrars - Its an authority that assigns domain name under one or more top level domains
### SOA - Start of authority - 1) Name of server 2_ Administrator of zone , 3) version of data file 4) Default number of seconds time to live 

E.g - users > ISP > .com - do you have NS record> will get SOA record.

### A record - most fundamental type of DNS - A means Address - A record is used by computer to translate name to IP adress.
### TTL - length of time a DNS record is cached on either the resolving server or users own local PC
### Cnames - canonical names or alias - used to rsolve one domain name to another,

### ALias records are used to map resource record sets  in your hosted zone to ELBs, cloudfront dist, or S3 buckets that are buckets  that are cnfigured as websites.
Always choose alias record over cname


### SOA Records - INformation stored in DNS zone about that zone.Each zone consists a single SOA record.