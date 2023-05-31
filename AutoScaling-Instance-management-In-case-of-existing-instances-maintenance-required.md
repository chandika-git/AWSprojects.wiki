This article explains how instances and auto scaling group is managed in case of maintenance/reboot required for instances attached under an auto scaling group. 

In some situations, we would be required to reboot the instances during kernel updates etc., and many such situations. In those cases, once an instance is rebooted, auto scaling health check determines the instance as failed and creates new instances as per the desired capacity of the AutoScalingGroup. 

There are 2 ways to handle such situations.

1) **Detach Instance** which required reboot from the AutoScalingGroup, ensure the desired capacity to 0 (so as to ensure ASG does not create new instance as per desired capacity), then reboot the instance and attach the same instance to the autoscaling group. Replace instance should be disabled

Detach instance refers the instance is no more a part of AutoScalingGroup and hence deleting the AutoScalingGroup does not have any impact on the detached instance.

2) **Standby Instance** to be rebooted and then reboot the instance. "Standby instance" refers the instance be a part of AutoScalingGroup still and hence deleting the AutoScalingGroup does delete the instance also. Replace instance should be disabled.

Lets see how this can be done.

* Step 1 : Create an EC2 instance
* Step 2 : Create AMI of the instance
* Step 3 : Create Launch configuration
* Step 4 : Create AutoScalingGroup (Min=0, Desired=0, Max=1)
* Step 5 : Add the Instance to the AutoScalingGroup 
* Step 6 : Terminate the instance manually to understand how AutoScalingGroup manages instances depends on the Min, Max, desired value
* Step 7 : Detach Instance
* Step 8 : Standby Instance
* Step 9 : Understanding difference between "Detach Instance" & "Standby Instance"


# Step 1 : Create an EC2 instance

Login to AWS management console >> EC2 >> Instances >> Launch Instances

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/50c1cf44-e605-4e26-b03c-b75dbc5d055c)

Enter the **Name of the Instance**


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/f2aeefdf-2e14-4442-acee-a6117ed04d23)


**AMI** as Amazon Linux


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/4feed232-168e-4b92-bf82-081609ddd00a)


**Instance type** as t2.micro


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/90fd7a44-8f1f-4331-a061-d98672e93a13)


**Key pair**

Choose an existing keypair if you have any. Otherwise use "create new key pair"


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/34787f21-620d-4f9c-b4a6-f1ab9baf41f9)


Make sure to download the private key in your local and keep it save


Click on Edit option under **Network settings** to select in which subnet (AZ/datacenter) your instance has to be created


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/e9e36908-e74c-4107-8902-c465f596a179)


I have selected ap-south-1b subnet


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/d8783f80-6b2f-4727-9f01-f00802d88fc1)


**Firewall (security groups)** >> Select existing security group >> choose the security group from the drop down


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/4254de50-9be0-4bb5-b331-73b702e04cdc)


**Configure storage** creates 8GB EBS root volume by default. If you want additional volume, click "Add new volume"


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/5a6fdbd8-7aa5-440f-a42c-e563f62535da)


Under **"Advanced details"** >> User data >> Enter the set of commands that has to be executed automatically after the instance is provisioned


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/cddd62a5-37cd-4199-aa7d-575ebe25efca)


Click Launch instance

The instance would be created and shown in the instances section.

Make a call to the public DNS of the instance and make sure it works. 


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/69ffd8c1-e549-469b-8cc1-1ee61053fa56)


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/d5a1bd44-af56-4a9a-af9a-313a57223ea3)



**Note** : Reboot the instance and make sure the public DNS works fine after the reboot. This is to ensure when the new instances are created by the AutoScalingGroup with the same Instance AMI, httpd service is restarted automatically so that the website works fine.

Rebooting the instance via EC2 console or it can be done via the SSH >> reboot command
 

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/fab10ed0-0275-477c-9238-28a9f5be1e98)


I have confirmed that website works fine after the reboot



# Step 2 : Create AMI of the instance

**What is AMI ?**

AMI is the backup/snapshot of an EC2 instance which includes 

* One or more Amazon Elastic Block Store (Amazon EBS) snapshots, or, for instance-store-backed AMIs, a template for the root volume of the instance (for example, an operating system, an application server, and applications).

* Launch permissions that control which AWS accounts can use the AMI to launch instances.

* A block device mapping that specifies the volumes to attach to the instance when it's launched.


To create AMI of an Instance, Select the instance in the instances section >> Actions >> Image and templates >> Create Image


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/085e0aac-656b-4686-b6a9-ef3a16656421)


Enter the **Image name and description**

**No reboot - Enable** - is chosen when you don't need the instance reboot at the time of image creation. By default, AMI creation would stop the instance, take the image of the server and start the instance. This would change the public IP, Public DNS of the instance.


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/507d614d-6710-4250-aec0-bf33c50be501)


Click "Create Image"


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/2aff05e9-142a-4227-8213-515579059d23)


You can see the image created under AMIs 

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/86cfa727-da3f-4ac3-a63f-2bc1eb79244f)



# Step 3 : Create Launch configuration

Launch configuration is the template/configuration of the EC2 instances that the AutoScalingGroup is going to create

To create launch configuration,

In the EC2 management console, Click on Launch configuration under Auto Scaling 


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/0eea44be-a0b2-4f6d-a9e6-3d689dd75fe7)


Enter the **Name** of the launch configuration

Select the AMI to be loaded in to the EC2 instance that the AutoScalingGroup is going to create. You can see the AMI which we created in the name of "webserver" under My AMIs. Select the same


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/ece5750f-f53e-46a3-87af-451128d23e62)


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/b01f51c2-f1d1-4285-842a-0f59ff4bd958)


**Instance type** as t2.micro

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/40cb27e9-e49f-4670-8c69-7ad7ad9ee6ea)


**Additional configuration**

**Request Spot Instances** - If the instance that are created by AutoScalingGroup is spot instance, you are going to save money on the billing part. But remember that spot instances are the instances that are created by AWS from the unused compute capacity as per AWS choice when the capacity needed for AWS, the instance would be terminated by AWS anytime and new instance with new IPs would be created. There wont be any prior notice about the interruption in the instances. Hence you would lose the data. Choose spot instances according to your application's flexibility.


**Enable EC2 instance detailed monitoring within CloudWatch**

Choose whether EC2 instances are enabled for detailed or basic monitoring. The default is **free, basic monitoring**, where instance metrics are available in 5-minute periods. You can enable **detailed monitoring**, where instance metrics are available in 1-minute periods for an additional charge. After you enable detailed monitoring, when you use this launch configuration, the Auto Scaling group can have associated scaling policies that scale on Amazon EC2 instance metrics with a 1-minute frequency.


**Launch as EBS-optimized instance**

EBS-optimized instance would improve the performance of the instance but it would cost additional


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/e3aaff1b-06a9-4e54-b758-1cd7af55838b)


**Storage(volumes)**

The snapshot of EBS volume of the original instance "webserver" would be attached

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/1f363c49-9fe3-4655-a9cd-5104b0a5cb6c)


**Security groups**

Assign a security group >> Select an existing security group


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/7e22e9a0-eb38-47ac-ba79-ff4c967c0244)


**Key pair (login)**

Key pair options >> choose an existing key pair

Existing key pair >> Select the keypair which you have already created and having the private key of the same in your local

Enable "I acknowledge that I have access to the selected private key file (devops.pem), and that without this file, I won't be able to log into my instance."


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/d5a79439-0de1-4cdc-a64c-17dc14e63b51)


Click on Create launch configuration


# Step 4 : Create AutoScalingGroup (Min=0, Desired=0, Max=1)

To create AutoScalingGroup,

In the EC2 console, click on Auto Scaling Groups >> Create Auto Scaling Group


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/a75cd03c-7dc6-4472-888f-91c032c844d9)


**Choose launch template or configuration**

Enter the **Name** of ASG

Click on **Switch to Launch configuration**


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/c048f710-bc98-4f65-9956-afe0e6a43ce5)


Select the launch configuration in the drop down as "web-app-lc" >> click Next

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/ec602bfb-9fbb-4429-a076-d889be7baa7b)


**Choose instance launch options**

Select the default VPC


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/906dd852-c27a-43b0-a1ee-4fbf517a90d8)


**Availability Zones and subnets**


Select the subnets in which ASG can create the instances 


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/71632463-62c1-44fb-a390-f505d0e5552d)


**Configure advanced options**

Load balancing >> No load balancer

Health check grace period - 120 Sec

Click next


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/06d01511-87bc-484e-9c2b-03434ecd3d73)


**Configure group size and scaling policies**


Min capacity, Desired capacity - 0 So that AutoScalingGroup does not create new instance as we are going to attach an existing instance "webserver" to the AutoScalingGroup


Max capacity - 1 would allow us to attach an existing instance to the AutoScalingGroup


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/8cdad429-2bf0-407d-b6c4-b7e4036073c8)


**Scaling policies**

Dynamic scaling policy - dynamically resize your Auto Scaling group to meet changes in demand

As of now, choosing None to use static scaling policy


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/a2674797-68fa-4127-ad4a-affdd579c438)


**Add notifications**

Click next


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/527b2181-4118-4ba3-ae6c-40387b816ae1)


**Add tags**

Enter the name and value as tags to add to the new instances that the AutoScalingGroup creates so that we can understand the instances which are created by the AutoScalingGroup


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/0c275690-aa84-45c9-b93a-f236b31ca328)


**Review**

In this page, we can review the AutoscalingGroup configuration and if any section need to be modified, click on edit option on the same section to make changes


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/f2cb7d0f-7987-45d5-8798-7fc434b8d480)


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/ea69a21f-f40d-4dae-8573-20d065af9048)


Click on "Create Auto Scaling Group"

Now we can see the AutoScalingGroup  is created.

Any changes to the AutoScalingGroup can be done using Edit option. Details section explains the capacity details of AutoScalingGroup 


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/d7be2b34-1cda-4947-9ec1-686b49e7dad1)


Instance management section shows the instances that are managed by the AutoScalingGroup 


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/9c4664c1-a631-44c5-9769-64cc2becbd45)


# Step 5 : Add the Instance to the AutoScalingGroup 

To add an existing instance to the AutoScalingGroup, Go to EC2 management console >> Instances >> Select the instance to be attached >> Actions >> Instance settings >> Attach to Auto Scaling group


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/896a0399-675a-462d-8e72-86919028c72c)


Select the Auto Scaling Group "web-app-asg"


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/1412e58d-cd05-4470-8d01-150acb56cac3)


Click Attach

Now, you can see the instance under "Instance management" section of the AutoScalingGroup "web-app-asg"


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/4aee50a8-0545-4ece-8e48-250d332cb7c0)



# Step 6 : Terminate the instance manually to understand how AutoScalingGroup manages instances depends on the Min, Max, desired value

Now, we are going to terminate the original EC2 instance and increase the Min, Max, desired values to 2 to understand AutoScalingGroup creates 2 new instances with the AMIs attached in the Launch configuration.


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/90253466-3542-4a38-b4d2-53cce350affa)

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/900827d0-a65b-4264-b9b5-19864f4b816b)


Now, Increasing the AutoScalingGroups capacity values by clicking on the Edit option


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/e1c75a63-abb2-43b2-a96e-cd1f4ba7f34a)


Enter Min = 2, Max = 2, Desired = 2


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/9bb6646b-7e16-4c89-a304-f7c2c22c4fd0)


We can see the 2 new instances in the running state with the name "webserver" as mentioned in the AutoScalingGroup tags.


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/ad320a4b-f034-4dae-904d-80a0147c18c2)


Same 2 instances are under the instance management of AutoScalingGroup 


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/dacbbfbd-67bc-44ac-9abb-3fa8e6925a39)




# Step 7 : Detach Instance

When the instances are needed a reboot, we can detach the instances from the AutoScalingGroup. Now the instances will become independent of the AutoScalingGroup and at the same time, we need to make sure AutoScalingGroup does not create new instances by choosing disable "replace instances". 

EC2 >> Auto Scaling groups >> web-app-asg

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/5189e232-1a1c-43b3-9921-29d46314c37f)


Select the instances under Instance management >> Options >> Detach


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/99a377d7-83fb-44c4-9c20-8afc31e067be)


Disable "replace instance", otherwise the new instances would be created by the Auto Scaling group

Now the instances are not a part of Auto Scaling groups 


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/8fdd0181-e6ec-431b-8a78-2f5c44c6737e)


But Still we can see and manage the instances in the EC2 console.


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/cf669272-952e-443f-844a-b2757d5fca65)


We can reboot the instance and reattach to the Auto Scaling group


**Reattaching to the Auto Scaling group**


Select the instance >> Actions >> Instance settings >> Attach to Auto Scaling group


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/a5b8b0f9-2a67-415b-9383-d765fbf2aa16)


Select the Auto Scaling Group >> Attach


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/8c28ec21-419c-4397-b30d-9883ddc05d07)


Do the same for another instance also. Now seeing both the instances in the Auto scaling group.


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/489fbd9b-4872-46f6-96a6-cc73f504390a)


**Other Use cases**

When client no more needs Auto scaling group but still require the instances under the Auto scaling group. In such cases, we can detach the instances and remove the auto scaling group


# Step 8 : Standby Instance


In this section, we will mark both the instances to standby to understand both are still a part of Auto scaling group but they are not under the monitoring of Auto scaling group


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/b4bf2747-dbd9-459c-8c81-a4fbd9a9d560)


Select the instance >> Actions >> Instance settings >> Set to standby


Disable "replace instance" >> Set to standby


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/464b38a8-f898-4e7c-9118-f5cd8b4942fc)


Instance management section of Auto scaling group shows both the instances as "standby"


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/39970dee-cdae-41c3-aa26-983071f97dda)


We will try to stop and start the instances


Select both the instances >> Instance state >> Stop instance


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/fd4c2532-3b46-452e-be47-96d018a4ac64)


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/2fc5a02e-77a8-434d-a779-b5d72a052be7)


Understanding, the instances are still a part of Auto scaling group


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/191fcd37-f7fa-48b2-abd4-bf8cb2e5db4c)


Starting the instances


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/b42b1790-a8fe-4818-ab85-7a2137086439)


Setting both the instances to "InService" from "Standby"


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/e39d22b9-b76f-4b83-8cf9-02cfbd4cee15)


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/0bd3bb84-26c3-4b77-a00b-ca3f42f5be90)


Both the instances are changed to Inservice state.


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/fb5202a4-1836-407e-bf7f-064321ac9cdf)




# Step 9 : Understanding difference between "Detach Instance" & "Standby Instance"

In this section, we will change one instance to detach and one instance to standby to understand that _deleting the Auto scaling group would_,

* Remove the instance in **standby state** as it is a part of Auto scaling group
* **Detached instance** would still present in EC2 console as an independent one

**One instance to detach**

EC2 >> Auto Scaling groups >> web-app-asg 

Select the instance under Instance management >> Options >> Detach


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/95cc098a-8170-4f25-927a-13cc480535a5)


Disable "replace instance"


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/eb5e8523-3fca-4166-917b-414d83f3c033)


Now, one instance is only the part of Auto Scaling group

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/f872218d-4204-4519-8dff-3cc0302f94ae)



**One instance to standby**

EC2 >> Auto Scaling groups >> web-app-asg 

Select the instance under Instance management >> Options >> Set to Standby


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/d2e0b1dc-8bde-45b2-b86d-cea29d99aefc)


Disable "replace instance"


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/d54bc8ce-610f-4b3b-9669-847bc7cc349c)


The instance set to standby is still present in Auto Scaling group


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/b043ebff-8960-464a-99be-90668c97c2af)


Both the instances (detached & standby) are present in the EC2 console


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/07278bca-c150-4f69-94e0-34715ab1dc17)


We are going to delete the Auto scaling group "web-app-asg"

EC2 >> Auto Scaling groups

Select "web-app-asg" >> Click Delete


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/c2819a7d-4aa3-49b9-a780-f0b0d63e130f)


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/05a757ff-94ab-4749-913d-778ad6e66580)


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/b8416cbe-17ab-49dc-a5e6-868965f4dfc1)


The instance which was set to standby is terminated as the auto scaling group is deleted.


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/11d3c2c0-5956-4e9a-826d-385f40179a73)


The instance which was detached from the auto scaling group is independent and still exist in the EC2 console.


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/0805b325-1742-4b7c-a761-8ab2cc6dc252)


Thus, difference between detaching an instance and standby instance is understood and clear that detaching would make an instance independent of the auto scaling group and any changes to the auto scaling group would not affect the detached instance. Standby would make the instance to be still a part of the auto scaling group and any changes to the auto scaling group would affect the standby instance

Thanks for your time. See you in the next post !

****