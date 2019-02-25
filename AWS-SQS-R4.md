# SQS  
First ever AWS service - Web service give you access to message queue, which can be used to store messages while witing for a computer to process them.

Its is a distributed queue system that enables web service applications to quickly and reliably queue messages that one component  in one application generates to be consumed by another component.

* pull based
* Messages are 256 kb insize.
* default 4 days, can be kept from 1 min to 14 days.


Acts as a buffer betwenn the component producing and saving data and the component receiving  the data prom processing.

Types - Standard)(default) and FIFO ( First in first out)
### Standard:
* Unlimited no of trx /sec
* Gurantees messages are delivered atleast once
* More than one copy of message might be delivered out of order.
* Best effort ordering which ensures that messages are generally delivered in the same order as they are sent.

### FIFO - 
* Complements Standard quque.
* FIFO and exactly one processing.
* Order in which messages are sent and recieved are striclty preserved.
* Message is delivered once and remains available until consumer processes and deletes it( duplicates are not introduced into the queue)
* Support message grps that allow multiple ordered message groups within single queue.
* 300 trx per second, but have all capabilitues of std queues

 visibility timeout, a period of time during which Amazon SQS prevents other consumers from receiving and processing the message. 

The default visibility timeout for a message is **30 seconds**. The minimum is **0 seconds**. The maximum is **12 hours**.

### SQL Long polling - Way to retrieve messages from SQL queues. unitl meesage arrives in meesage queue/long polling times out.




