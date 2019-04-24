collections of EC2 instances, called **Auto Scaling groups**  
If you **specify scaling policies**, then Amazon EC2 Auto Scaling can launch or terminate instances as demand on your application increases or decreases.  

Autoscaling components:  
* Groups  
* Configuration templates - Launch configuration and launch templates  
* Scaling options- dynamic or schdeuled    

***
Autoscaling lifecycle:[link](https://docs.aws.amazon.com/autoscaling/ec2/userguide/AutoScalingGroupLifecycle.html)  
![AS](https://github.com/sisingh1212/Docs/blob/master/AS_LS.JPG)  
Life cycle hooks  -    You can add a lifecycle hook (wait state default 1 hour)to your Auto Scaling group so that you can perform custom actions when instances launch or terminate.  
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
Scratch
Copying launch configuration

Also, u can replace a launch configuration with Launch template by editing a launch configuration  

Also, with launch templates, u can specify different instance types, along with on-demand, spot instances in the auto scaling group   

***
**Launch configuration**:  
you **CAN'T** modify a launch configuration after you've created it.   
To change the launch configuration for an Auto Scaling group, you must create a launch configuration and then update your Auto Scaling group with it.  

Keep in mind that whenever you create an **Auto Scaling group**, you must specify **a launch configuration, a launch template, or an EC2 instance**.   

When you create an Auto Scaling group using an EC2 instance,** Amazon EC2 Auto Scaling automatically creates a launch configuration **for you and associates it with the Auto Scaling group.   
***

Launch configuration create from :
Scratch   
Alternatively, you can create a launch configuration using attributes from a running EC2 instance  

 When you create a VPC, by default its tenancy attribute is set to default. In such a VPC, you can launch instances with a tenancy value of dedicated so that they run as single-tenancy instances. Otherwise, they run as shared-tenancy instances by default. If you set the tenancy attribute of a VPC to dedicated, all instances launched in the VPC run as single-tenancy instances.  

You can create a launch configuration and an Auto Scaling group in a single procedure by using the Amazon EC2 launch wizard.   



You can use scaling policies to increase or decrease the number of instances in your group dynamically to meet changing conditions. When the scaling policy is in effect, the Auto Scaling group adjusts the desired capacity of the group, between the minimum and maximum capacity values that you specify, and launches or terminates the instances as needed. You can also scale on a schedule.   

An Auto Scaling group can launch On-Demand Instances, Spot Instances, or both. You can specify multiple purchase options for your Auto Scaling group only when you configure the group to use a launch template.  

For an advanced scaling configuration, your Auto Scaling group can have more than one scaling policy.  

cooldown only used with simple scaling policy

When you manually scale your Auto Scaling group, the default is not to wait for the cooldown period, but you can override the default and honor the cooldown period. If an instance becomes unhealthy, the Auto Scaling group does not wait for the cooldown period to complete before replacing the unhealthy instance.   
***
To specify which instances to terminate first during scale in, configure a termination policy for the Auto Scaling group.
You can also optionally use **instance protection/termination protection** to prevent specific instances from being terminated during automatic scale in. For instances in an Auto Scaling group, use Amazon EC2 Auto Scaling features to protect an instance if a scale in occurs instead of Amazon EC2 termination protection.  

Default termination policy:  
* AZ with most instances and at least an instance with that is not protected from scale in 
* if multiple unprotected instances:
1. Determine which instance to terminate so as to align the remaining instances to the allocation strategy for the On-Demand or Spot Instance that is terminating, your current selection of instance types, and distribution across your N lowest priced Spot pools.
2. oldest launch template
3. oldest launch config
4. Determine which instances  are closest  to next billing  hour.

few linux distros and windows are hourly build/ amz linux and ubuntu are secondly billed ..

Instane protection from scale in:
* On Auto scaling group > actions > Instance protection 
* Particula rinstance on auto scaling group > set delete protection  

***
Amazon EC2 Auto Scaling can suspend processes for Auto Scaling groups that repeatedly fail to launch instances. This is known as an administrative suspension. It most commonly applies to Auto Scaling groups that have been trying to launch instances for over 24 hours but have not succeeded in launching any instances. You can resume processes suspended for administrative reasons.

***
Suspend or resume scaling processes:Suspending scaling processes can be useful when you want to investigate a configuration problem or other issue with your web application and then make changes to your application, without invoking the scaling processes   
![suspend](https://github.com/sisingh1212/Docs/blob/master/suspecnd.JPG)

***
By default, basic monitoring is enabled when you create a launch template or when you use the AWS Management Console to create a launch configuration. Detailed monitoring is enabled by default when you create a launch configuration using the AWS CLI or an SDK.
***
During AZ rebalancing - instance is created first and then the impaired/unhealthy instances is terminated.  
Unlike AZ rebalancing, termination of unhealthy instances happens first, then Auto Scaling attempts to launch new instances to replace terminated instances

***

https://digitalcloud.training/certification-training/aws-solutions-architect-associate/compute/aws-auto-scaling/

***
If you stop an instance from Auto scaling group, it will not stop, rather it will get terminated; if you indeed want to stop an instance - detach it first and decrease the desired count  
***
U can temporarily remove the instance by putting it into standby mode
U can detach the instance and decrease desired countin ASG  
You can suspend and then resume one or more of the scaling processes for your Auto Scaling group. This can be useful for investigating a configuration problem or other issues with your web application and making changes to your application without invoking the scaling processes.  


Amazon EC2 Auto Scaling can suspend processes for Auto Scaling groups that repeatedly fail to launch instances. This is known as an administrative suspension. It most commonly applies to Auto Scaling groups that have been trying to launch instances for over 24 hours but have not succeeded in launching any instances.   

***
Health status is either hwalthy or unhealthy; initially instance is cnoncidered healthy unless ASG deterined/declaes it unhealthy - heathchecks are done from - ELB, EC2 status checks and custom health check 
