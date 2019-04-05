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
***

Launch templates can be created by :
Scrath
Copying launch configuration

Also, u can replace a launch configuration with Launch template by editing a laucnh configuration  

Also, with launch templates u can specify different instance types , along with on demand, spot instances in auto scaling group   

***
Launch configuration:  
you can't modify a launch configuration after you've created it.   
To change the launch configuration for an Auto Scaling group, you must create a launch configuration and then update your Auto Scaling group with it.  

Keep in mind that whenever you create an Auto Scaling group, you must specify a launch configuration, a launch template, or an EC2 instance.   

When you create an Auto Scaling group using an EC2 instance, Amazon EC2 Auto Scaling automatically creates a launch configuration for you and associates it with the Auto Scaling group. 

