collections of EC2 instances, called **Auto Scaling groups**  
If you **specify scaling policies**, then Amazon EC2 Auto Scaling can launch or terminate instances as demand on your application increases or decreases.  

Autoscaling components:  
* Groups  
* Configuration templates - Launch configuration and launch templates  
* Scaling options- dynamic or schdeuled    

***
Autoscaling lifecycle:[link](https://docs.aws.amazon.com/autoscaling/ec2/userguide/AutoScalingGroupLifecycle.html)  
![AS](https://github.com/sisingh1212/Docs/blob/master/AS_LS.JPG)  
Life cycle hooks  -    You can add a lifecycle hook to your Auto Scaling group so that you can perform custom actions when instances launch or terminate.  
You can put any instance that is in an InService state into a Standby state. This enables you to remove the instance from service, troubleshoot or make changes to it, and then put it back into service.  
***

Attching an instance to auto caling group - running instance, instances AMI should exists,  any AZ defined under autoscaling group, must not be in any other group  

Because Amazon EC2 Auto Scaling attempts to launch new instances before terminating the old ones  

***
Launch template most part same as launch configuration; except:
1. You can create versions of a template
2. Use latest feature of EC2, like  T2 unlimited instances
3. provision capacity across multiple instance types using both On-Demand Instances and Spot Instances to achieve the desired scale, performance, and cost.

*Auto scaling group settings trumps whats mentioned in launch templates*
