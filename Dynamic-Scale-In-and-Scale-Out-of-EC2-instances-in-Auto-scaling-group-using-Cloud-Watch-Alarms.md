In this post, we will understand **how auto scaling group scale-out and scale-in instances based on the cloud watch alarm triggering.** 

Considering that we have an auto scaling group with minimum and desired capacity of 1 and maximum capacity of 2 instances. When the Average CPU utilization reaches above 60%, a cloud watch alarm triggers and goes to in-alarm state, an action to scale-out(increasing) one more instance and an email alert is sent by SNS topic. 

When Average CPU utilization is coming down below 30%, another cloud watch alarm triggers and goes to in-alarm state, an action of scale-in(decreasing) takes place and an email alert is sent by SNS topic.

Since Auto Scaling group is of no cost, the bill is charged only for the instances that the auto scaling group creates based on its running minutes.

Scale-in  and Scale-out are the terms we use in horizontal scaling such as distributed systems. Scale-out refers to adding components to the existing system and scale-in refers to detaching/reducing components from the existing system.

Below are the steps involved in configuring this system.


*  Creation of Launch Template

*  Creation of Auto Scaling Group with No scaling policies

*  Creation of Cloud Watch Alarm (Load_Spike_Alarm) to Scale-Out and SNS alert when load spike

*  Creation of Cloud Watch Alarm (Load_Normal_Alarm) to Scale-In and SNS alert when load is normal

*  Add a Dynamic Scaling Policy (Scale-in-policy) to ASG when Load_Spike_Alarm rise

*  Add another Dynamic Scaling Policy (Scale-out-policy) to ASG when Load_Normal_Alarm rise

*  Understanding how ASG's dynamic scaling add instances as per the load of the ASG


### AWS services used 

* **EC2 Auto Scaling Group** - As the name suggests, Auto scaling group automatically scales the workloads to a fleet of EC2 instances in order to make the application available and reliable. Auto Scaling group use the policy conditions that we define in it to scale the resources

* **EC2 instances** - A virtual machine that run your application

* **Cloud watch** - Cloud watch is a monitoring and resource metric collection service. It visualize the utilization metrics in the form of graphs.

* **Simple Notification Service (SNS)** - It is a pub-sub model to send email alerts, mobile push notifications.



We will go through each steps one by one.



# Step 1 : Creation of Launch Template

Launch template is a template or configuration information of the instances that the Auto scaling group creates dynamically as per the policies set.


Navigate to the **EC2 management console >> Launch templates >> Create Launch template**

Launch template is the latest edition of launch configuration. In launch configuration, we can add multiple versions of the application whenever there is a new feature/version release, we can create a separate version under the same Launch template.



![image](https://github.com/chandika-git/AWSprojects/assets/97661137/86841e5e-02d1-4226-8b71-8591618e70e4)


**Launch template name** : dynamic-scaling-lt

**Template version description** : dynamic-scaling-version1

Enable **Auto Scaling guidance : Select this if you intend to use this template with EC2 Auto Scaling**


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/6ee7028c-6ce7-4e9b-b94f-660f4ad8f600)


Select the **AMI as Amazon Linux**


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/b12818db-7a7e-4d9a-9a5c-a90fdaaed6d0)


**Instance type** : t2.micro

**Key pair** : Select existing one otherwise create new 


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/a151bdb1-cff1-40cc-911b-a74fc4711245)


**Security group**  : Select existing one otherwise create new 


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/11f8c333-d4c8-4273-9486-788c787b27f0)


**EBS volumes** : 8GB instance store/root volume is going to be attached to the instance


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/e6db9cc9-3d8e-41b5-ae69-be8607fc770c)



**User data** : A shell script which will install the commands at the instance boot time 

**Create Launch template**


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/1a99bfe0-a506-4bdd-8133-bb8d9e617113)



# Step 2 : Creation of Auto Scaling Group with No scaling policies


Navigate to **EC2 management console >> Auto scaling >> Auto scaling groups >> Create Auto Scaling group**



![image](https://github.com/chandika-git/AWSprojects/assets/97661137/b5f2c567-ee43-4ce3-a9a4-f9150b73c046)


Choose **launch template or configuration**

**Auto scaling group name** : dynamic-asg

**Launch template** : Choose the launch template that we have created in the previous step from the drop down


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/5b798eed-f198-4c37-973c-04f3ab46ccfe)


**Choose launch options**

**VPC** : Choose the VPC as default. If you have a custom VPC created, choose that one

**Availability zones and subnets** : Choose the Availability zones in which the Auto scaling group could create the instances


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/725481d2-5ae2-4cdf-b638-fdc01ab8eb8f)


**Configure advanced options** 

**Load balancing**  : No load balancer

**Health checks** : always enabled


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/57fa479a-c18f-427a-93bf-fc4a6ec68c99)



**Health check grace period** : ASG automatically checks the health of the instances under it, if any instance is created new, ASG skips the health check of the new instance for "Health check grace period". Default 300 sec



![image](https://github.com/chandika-git/AWSprojects/assets/97661137/e42437ba-9d38-4741-94ea-c65310dc4ed2)




Additional settings 

Monitoring **Enable group metrics collection within cloudWatch** - When you enable this, EC2 instance's resource utilization data points would be sent every minute.

When basic monitoring(free) is enabled,  a service sends data points to CloudWatch every five minutes.


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/53db479e-d26b-4b62-aebc-845c49e59ec9)


**Configure group size and scaling policies**

**Desired capacity** : 1  (Represents the initial capacity of the Auto Scaling group at the time of creation)

**Min capacity** : 1 (This is the maximum number of instances that your autoscaling group can have)

**Max capacity** : 2 (This is the minimum number of instances that your autoscaling group required)


**Scaling policies** : None [We will enable scaling policies after creating alarms]


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/bed5143d-007b-4c81-806b-b406fe4c7b06)



Add notifications 

Notifications can be set in Auto scaling group to notify the administrator whenever there is an instance launch, terminates, error in launch or termination. AWS SNS service is used for sending notifications.

Click on **Add notification**

**Create a topic**


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/02da8925-f5dd-4c93-8717-d785e4e56f48)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/93a5c6b1-e433-4ffb-8ebe-ea6a9ef9b403)



**Send a notification to** : Subject or name of the topic

**With these recipients** : Enter the email id to be notified

**Event types** : Select all


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/e5f564dd-02f4-4049-8b3b-c891c8a3f151)



**Add tags** : Enter the tags that has to be attached to the instances that are going to be created by the Auto scaling group

Name tag is mandatory to add in order to recognize the instances that are created by the Auto scaling group

Key : Name

Value : dynamic-scaling-ec2



![image](https://github.com/chandika-git/AWSprojects/assets/97661137/434a451c-0fd4-48c7-b297-a810008f4056)


Review the settings and create auto scaling group


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/be66e668-98fe-40f2-8865-6ea5606da2e5)


When the auto scaling group is created, it launches the number of instances as specified in the desired capacity. Here, we mentioned desired capacity as 1, so one instance has been launched.


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/0ac73b6f-c6ea-460b-a99f-bb38ddb52de8)



# Step 3 : Creation of Cloud Watch Alarm (Load_Spike_Alarm) to Scale-Out and SNS alert when load spike


Now that we have created an auto scaling group, we have to make the auto scaling group understand when to add/remove instances from its fleet. 

We will need to add instances when the current capacity is not enough and will need some compute capacity to serve the application users. As cloudwatch system receives data points from the EC2 instances every minute, cloud watch alarm would trigger when the CPU utilization reaches a threshold and when the cloud watch alarm is in the in-alarm state, it will add or reduce capacity depends on the settings we mentioned in the alarm actions.

Navigate to cloud watch page in AWS management console

**Alarms >> Create alarm**


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/b63e1533-3307-4b5e-a32d-fbaf4f9c8ade)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/69fcd6a1-8390-4e7d-b7f6-5379e03c496f)


Select** Metric >> EC2 >> By Auto scaling group** >> Select the Auto scaling group name "dynamic-asg" and metric name "CPUUtilization" >> Select metric
 

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/fc85e925-5a63-47a4-b6fc-964390b6f82e)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/0811f42d-54d3-4b05-98d6-71e726b964b1)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/fb0c146d-e45e-45c9-bd36-2fa6d0abb13d)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/59ae1de5-e7a0-48d8-831c-a75eca2ec0b2)


Specify metric and conditions

**Metric name** : CPUUtilization

**AutoScalingGroup Name** : dynamic-asg

**Statistics** : Average

**Period** : 1 minute


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/07d9e9f3-b8e3-45ef-8349-468db652344a)


Conditions

**Threshold type** : Static

Whenever CPU Utilization is Greater/Equal than **50%** (any percentage as per your requirement) - This decides when the average CPU usage exceeds 50%, Auto scaling group will add an instance

Additional configuration

Datapoints to **alarm 3 out of 4**


### Understanding how the datapoints works.

Cloudwatch receive detailed monitoring metrics every minute and it monitor the every minute's data as a data point. 

Window 1 : It checks first 4 datapoints and see if 3 data points in that falls under the threshold limit of 50% or more - No, only on datapoint reached the threshold (refer the screenhot)

Window 2 : As it takes the sliding window, 1st data point would be skipped and 2,3,4,5 datapoints are analysed. out of 4, 2 datapoints exceeded the threshold (refer the screenhot)

Window 4 : Datapoints 3,4,5,6 analysed and out of 4 datapoints, 3 exceeded the threshold. As it satisfies the alarm condition we set, the alarm Load_Spike_Alarm is in alarm status and the dynamic policy will be triggered by the alarm.


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/cf70d2de-381b-40f5-a01f-2f737629cedb)


**Missing data treatment** : Treat missing data as missing

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/d1a57bbe-9b0c-430d-b6ff-afb6618751dd)



Notification

**Alarm state trigger** :  In alarm

**Send a notification to the following SNS topic** : Create a new topic. If you have already, select that one

**Create a New topic** : Load_Spike_Alarm

**Email ID** : your email ID

Click on **Create topic** 

Click Next

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/0d0d538a-fd9e-452e-9a38-d748b87e290b)


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/d6134d3a-5b8f-4e48-8a98-d1c7650d685e)


Once a SNS topic is created, you will receive an e-mail to subscribe the notification emails from AWS.


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/1b368a95-4961-4eae-bbdb-a04ddcefb3d3)


Click Next



![image](https://github.com/chandika-git/AWSprojects/assets/97661137/1748ea98-324c-45de-a78d-d2e61d75b3a7)



Create Alarm



![image](https://github.com/chandika-git/AWSprojects/assets/97661137/7bb33895-0859-4584-9729-4414b04f0e24)


# Step 4 : Creation of Cloud Watch Alarm (Load_Normal_Alarm) to Scale-In and SNS alert when load is normal

Now, we are going to create another alarm to trigger when the load becomes normal and as a result, one instance or defined number of instances would be removed by the auto scaling group. Auto scaling group always ensures the desired capacity is in place.

Navigate to cloud watch page in AWS management console

**Alarms >> Create alarm**



![image](https://github.com/chandika-git/AWSprojects/assets/97661137/b63e1533-3307-4b5e-a32d-fbaf4f9c8ade)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/69fcd6a1-8390-4e7d-b7f6-5379e03c496f)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/4c96d7bf-c790-450d-9855-060f2f212b15)


**Select metric**

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/564ac297-04e8-4da7-86fb-e2ca8cfb6f9a)


**Select EC2**

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/2bb07dd0-e5bd-4d36-96e1-6408d6b7b51e)


**Select By Auto Scaling group**


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/37a3b9a4-be2e-4dca-9ac2-fc9abed2b82d)


Select Auto Scaling group name dynamic-asg and metric name **CPUUtilization**


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/1dd3b3cd-876c-4b9c-949a-2f0c2138a5f5)


Specify metric and conditions

**Metric name** : CPUUtilization

**AutoScalingGroup Name** : dynamic-asg

**Statistics** : Average

**Period** : 1 minute


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/f2184eb0-dfcd-415f-a473-fb9524bdef28)






Conditions

**Threshold type** : Static

Whenever CPU Utilization is **Less than 30%** (any percentage as per your requirement) - This decides when the average CPU usage reached below 30%, Auto scaling group will reduce an instance

Additional configuration

Datapoints to **alarm 3 out of 4**

**Missing data treatment** : Treat missing data as missing



![image](https://github.com/chandika-git/AWSprojects/assets/97661137/f1603c4b-7c39-42fe-9ee1-7ac091fb477d)


Notification

Alarm state trigger **In alarm**

Send a notification to the following SNS topic : Create a new topic. If you have already, select that one

**Create a New topic** : Load_Normal_Alarm

**Email ID** : your email ID

Click on **Create topic**

Click Next


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/391f0794-9c21-4086-83ec-1458ab0921c9)


Click Next


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/7b42d3b0-004d-420c-b79c-17020c166adf)


Review and create alarm

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/48114432-4d30-45ab-a7b9-cd4ae072fa29)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/276a06d0-cc1f-4065-905d-8571404220c6)



**Cloud Watch >> Alarms** >> List the alarms that we have created now 


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/17d0a815-49bf-40d9-9e3a-7dd747481147)





# Step 5 : Add a Dynamic Scaling Policy (Scale-Out-Policy) to ASG when Load_Spike_Alarm rise

After we create the alarms, we are going to change the auto scaling policy to dynamic and  when the alarm is "in alarm" state, the defined actions would be taken place.


EC2 console >> Auto scaling groups >> dynamic-asg  >> **Automatic scaling**  tab >> Create dynamic scaling policy

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/54ff3211-b5bf-46f7-b667-ef2e26b1dcc2)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/79092f9a-123e-41c0-a63f-bdcf3469b789)


Create dynamic scaling policy


**Policy type** : simple scaling

**Scaling policy name** : Scale-Out-Policy

**CloudWatch alarm** : Load_Spike_Alarm


**Take the action** : **Add and 1 capacity units**

and then wait 300 (default) seconds before allowing another scaling activity


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/60e3a3ba-3d0b-4433-8fe0-49aee37b833a)


# Step 6 : Add another Dynamic Scaling Policy (Scale-In-Policy) to ASG when Load_Normal_Alarm rise


We are adding the second policy to automatically reduce an instance from the auto scaling group when the load comes to normal.


**EC2 console >> Auto scaling groups >> dynamic-asg**  >> **Automatic scaling**  tab >> Create dynamic scaling policy


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/db84a485-b765-4c31-83ac-abecc658d610)


Create dynamic scaling policy

**Policy type** : simple scaling

**Scaling policy name** : Scale-In-Policy

**CloudWatch alarm** : Load_Normal_Alarm


Take the action : **Remove and 1 capacity units**

and then wait 300 (default) seconds before allowing another scaling activity

Click on Create

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/bdab59d9-0e8f-4369-a35d-c46519d32be2)

Under Automatic scaling tab of the ASG, we could see 2 dynamic policies are attached to the ASG

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/936bd96b-e6cb-457d-9718-77c21b37f0c2)


# Step 7 : Understanding how ASG's dynamic scaling add instances as per the load of the ASG


Manually, increasing the CPU usage by stressing the CPU for 5 minutes


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/4b4a0f56-b5df-485c-98b3-b6a9ed9f05d6)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/c50f9daa-d0db-4ddf-a641-58509562763d)



We could see Load_Spike_Alarm is In Alarm status which would trigger Scale-Out-Policy dynamic policy. hence auto scaling group add one more instance to the fleet.



![image](https://github.com/chandika-git/AWSprojects/assets/97661137/4cf21de8-65b5-4409-87aa-06b9477bfc6a)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/d8da55ca-671c-49fe-957a-64ecd3d898c2)



Auto scaling group added one more instance to it. While adding it also make sure that the maximum capacity is not exceeded. 


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/9aea91a5-87ff-472e-9fa7-2ce9135a2b2e)


SNS topic that we created would when the Load_Spike_Alarm is In Alarm status and notification received as a result of load spike



![image](https://github.com/chandika-git/AWSprojects/assets/97661137/74e4fd5f-b111-4066-91f5-2b5f97b7c017)


After 5 min of stressing the CPU, both the alarms are in ok status




![image](https://github.com/chandika-git/AWSprojects/assets/97661137/e93a24ab-8d47-4a30-a613-7e2c38265a18)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/a76c5784-f2f3-4d11-b8f2-d78f7af438db)


Now CPU utilization would become to normal less than 30% if there is load. As the load is normal less than 30%, Load_Normal_Alarm is in alarm status and Scale-In-Policy dynamic policy would be triggered by the alarm. 



![image](https://github.com/chandika-git/AWSprojects/assets/97661137/b7b9f54a-825a-49ba-a192-319a461fedb0)



Auto scaling group is terminating an instance as defined in the scaling policy Scale-In-Policy when  Load_Normal_Alarm is in alarm status

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/b9c9dde1-dd17-4e7e-ad45-f51e18761590)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/c059db82-0a0e-44d1-9852-09ba6abecf62)



SNS topic that we created would when the Load_Normal_Alarm is In Alarm status and notification received as a result of load normal


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/065480ab-3337-49f6-96e1-5cd42124aac7)


Activity tab of  auto scaling group shows an instance launch and instance termination as a result of demonstrating 2 alarms when the load exceeds 50% and when the load reaches below 30%.


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/1de3c2f2-8187-4af2-a55a-2d678b2267a6)


Hope you find the article useful ! Thank you !!