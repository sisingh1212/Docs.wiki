
Describe your new note here.

Jenkins
It is an automation server that supports building, deploying and performing tasks for software projects

Supports CI, CD and deployment practices

Increases prductivity  and decreases time to deliver by automating common dev tasks

Write code , may be changes are needed to existing capability > then check in source code repo > build war file and deploy in tomcat


Jenkins automation server is able to monitor monitors our tool  fr any change that req any dev task to be started - monitors Source code reposiotory for when a dev checks in code, one a code is checked in , it triggered software build or a deployment.

CI

Approach /practice used by software del teams to govern del of new code.
At any time a working copy of the software should be available to the source code.


Daily CI process:
Build/test new code on local machine
Iform team memebers
Check out code from tje code repo
build/test integrated code on local macine
commit the new code
Build the doe on integration server
complete integration

CI- Code changes are built, prepared and tested automatically
CDeploy- Expands by deploying those changes out to testingor production testing

Incremental approach - increase team collab
Eliminates unpredictable tail end integratoin events
Established a predictable dev process
Faster bug detections

Continuous delivery/deployment
Cont Dev- Auto deploy to any env any time
Prod deployent triggered manually
Cont deploy - Extends practice of cont delivery
automates prod deployment


USE of JENKINS
Extremely useful- intuitive user interface
Robust plugin library
sceduled or triggered builds
Distributed build across multiple machines
Build notifications and status monitoring
Security models to limit permissions

Build - Project execution 

Project -  User configured description of work that jenkins should perform.
Job >> Project(renamed) 
Build - Single execution of a project 



CI > CDel>CDep

Flow of continuous I - regularly and frequently merging and build hcnages to the application

Developer >> Code changes >> Cont Integration server >> Automated build >> Automated tests 

C Delivery : Regularly releasing your software to the destination(Beta or testing env)
Developer >> Code changes >> Cont Integration server >> Automated build >> Automated tests  >> Release
C Deployment - Release goes to customers /end-user(production)

CI - Jenkins, Bamboo, Circle CI and Team city

###CI/CD Pipeline :
Pipeline - Sequence of steps a code cnage goes through ,
Depending on steps a pipeline can either be CI or CDeliver/C Deployment.

###Pipeline building blocks:
Source code repository(github/bitbucket
Build action
Test( no manual testing)
Deployment
Approval(Time based approval)

###Why CI/CD
Moving fast - Release changes and updates frequently
Reliability - Consistent process for each and every change.
Rapid troubleshooting - A test failure will block the pipeline and merits immediate investigation.
Avoid stress - 

###Monitoring:
HTTP Ping - Get HTTP response
Deep HTTP Ping - Simulate interactions and validate results
Fucntional checks - Simulate interactions and validate results
Metrics : Host and application metrics