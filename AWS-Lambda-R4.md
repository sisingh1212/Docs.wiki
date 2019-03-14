https://www.youtube.com/watch?v=IrRMEclU8kU
Serverless - 
No servers to provisioned /manage. 
Scales with usage  
Never pay for idle  
Availibility and fault tolerance built in   


Node.js, python, java, go, c#. 

Event source >> lambda function

Lambda function has key aspects -   
**handler** (entry point of the code)  - function to be executed upon invocation    
**Event object** - datas sent during lambda function invocation.   
**Context object** - method available to interact with runtime information. 


1 M requests and 4 lakh gb of compute. 

Select power rating from 128 MB to 3 GB. 

Lambda permission model 
Execution - what function can do
Function  - who can invoke 

Monitoring and logging :

Metrics for requests, errors,  throttles. 
Amazon cloud watch logs. 
x ray integration. 

Lambda execution models:  
**Synchronous (push)** -  Amazon API gateway  to  lambda.   
**Asynchrounous (Events)** -    SNS or S3  Lambda.   
**Poll based** -  Amazon dynamo  db or Kinesis  or SQS are polled by lambda service  and in case of changed  lambda is invoked. 

Use cases:
Web application:Satis websites, complex web apps, packages for flask and espresso. 
Backends:apps and services, mobile, IoT. 
Data processing : Real time(Kinesis), Mapreduce, Batch
Chatbots: 
Amazon Alexa:
IT automation: infra management, policy engines,  Extensing AWS services. 

API Gateway - 21:23 in the video 

AWS step functions server less workflow management. 

SAM - Serverless application model 

Put metric data - custom metrics. 

Log aggregation and visualization - sumo logic and spunk 

X- Ray - calls and execution inside of the code base 

* Identify performance bottlenecks and errors. 
* Pinpoint issues to specific services  in your application.  
* Identify impact 
* Visualize service call graph 
