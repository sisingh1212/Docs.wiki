### SQS
Amazon SNS/Lambda isn't currently compatible with FIFO queues.   
https://www.youtube.com/watch?v=UesxWuZMZqI

*** 
When you subscribe an Amazon SQS queue to an Amazon SNS topic, Amazon SNS uses HTTPS to forward messages to Amazon SQS.   
one queue with one or more Lambda functions.

 an encrypted queue that uses an AWS managed customer master key for Amazon SQS with a Lambda function in a different AWS account.  

If you associate an encrypted queue with a a Lambda function but Lambda doesn't poll for messages, add the kms:Decrypt permission to your Lambda role.  

When you purge a queue, you can't retrieve any messages deleted from it.

The message deletion process takes up to 60 seconds. We recommend waiting for 60 seconds regardless of your queue's size.  

You can delete a queue even when it isn't empty.

By default, a queue retains a message for four days after it is sent. You can configure a queue to retain messages for up to 14 days.   

You can't convert an existing standard queue into a FIFO queue. To make the move, you must either create a new FIFO queue for your application or delete your existing standard queue and recreate it as a FIFO queue.  

There is no charge for the Amazon SQS metrics reported in CloudWatch. They're provided as part of the Amazon SQS service.

Detailed monitoring (or one-minute metrics) is currently unavailable for Amazon SQS. Making requests to CloudWatch at this resolution might return no data.

CloudWatch metrics are supported for both standard and FIFO queues.  

***
Amazon Kinesis is differentiated from Amazon’s Simple Queue Service (SQS) in that Kinesis is used to enable real-time processing of streaming big data. SQS, on the other hand, is used as a message queue to store messages transmitted between distributed application components.  

***
applications using Kinesis can work with messages in larger batches than when using SQS.  


### SNS 

web service that coordinates and manages the delivery or sending of messages to subscribing endpoints or clients.  

two types of clients—publishers and subscribers—also referred to as producers and consumers.   
ublishers communicate asynchronously with subscribers by producing and sending a message to a topic, which is a logical access point and communication channel. Subscribers (i.e., web servers, email addresses, Amazon SQS queues, AWS Lambda functions) consume or receive the message or notification over one of the supported protocols (i.e., Amazon SQS, HTTP/S, email, SMS, Lambda) when they are subscribed to the topic.   

Delete subscriptiona nd then delete the topic

Fanout

The "fanout" scenario is when an Amazon SNS message is sent to a topic and then replicated and pushed to multiple Amazon SQS queues, HTTP endpoints, or email addresses. This allows for parallel asynchronous processing. For example, you could develop an application that sends an Amazon SNS message to a topic whenever an order is placed for a product. Then, the Amazon SQS queues that are subscribed to that topic would receive identical notifications for the new order. The Amazon EC2 server instance attached to one of the queues could handle the processing or fulfillment of the order while the other server instance could be attached to a data warehouse for analysis of all orders received.   

Application and System Alerts

Application and system alerts are notifications, triggered by predefined thresholds, sent to specified users by SMS and/or email.  

Push Email and Text Messaging

Push email and text messaging are two ways to transmit messages to individuals or groups via email and/or SMS. For example, you could use Amazon SNS to push targeted news headlines to subscribers by email or SMS. Upon receiving the email or SMS text, interested readers could then choose to learn more by visiting a website or launching an application.  

Mobile Push Notifications

Mobile push notifications enable you to send messages directly to mobile apps. For example, you could use Amazon SNS for sending notifications to an app, indicating that an update is available.  

Message Durability

Amazon SNS provides durable storage of all messages that it receives. When Amazon SNS receives your Publish request, it stores multiple copies of your message to disk. B  

 Before Amazon SNS confirms to you that it received your request, it stores the message in multiple isolated locations known as Availability Zones.  


*** 

Amazon SNS provides support to log the delivery status of notification messages sent to topics with the following Amazon SNS endpoints:

    Application

    HTTP

    Lambda

    SQS


Amazon SNS and AWS Lambda are integrated so you can invoke Lambda functions with Amazon SNS notifications. When a message is published to an SNS topic that has a Lambda function subscribed to it, the Lambda function is invoked with the payload of the published message. The Lambda function receives the message payload as an input parameter and can manipulate the information in the message, publish the message to other SNS topics, or send the message to other AWS services.

In addition, Amazon SNS also supports message delivery status attributes for message notifications sent to Lambda endpoints.  

Amazon SNS isn't currently compatible with Amazon SQS FIFO queues.  
All requests to topics with SSE enabled must use HTTPS and Signature Version 4.   

