# Simple workflow service - Easy to coordinate work across distributed application components.
Media processing, web application backends, business process workflows, and analytics pipelines.

SWF Workers - Programs that interact with A SWF to get tasks , process recieved taska ad reurn the results

Decider - Controls coordination of tasks , ordering , concurr3ncy and acheduling according to application logic.


SWF - Task oriented API
SQS - message oriented API

SWF - task is assigned only once,
SQS - Need to handle duplicated messages and may also need to ensure that a s=mesage is priocessed only once.
SWF _ keeps track of all tasks and events in an application.
SQS - Need to implement your own application -level tracking