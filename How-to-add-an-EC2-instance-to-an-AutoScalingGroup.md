This article explains how to add an EC2 instance to an AutoScalingGroup and explains how AutoScalingGroup automatically creates new instance when the running instance is down/terminated by any cause

* Step 1 : Create an EC2 instance "App-server"
* Step 2 : Create AMI of the instance "App-server-image"
* Step 3 : Create launch configuration "App-lc"
* Step 4 : Create AutoScalingGroup "App-asg'
* Step 5 : Attach instance "shopping-app" to AutoScalingGroup "App-asg'
* Step 6 : Terminate instance from EC2 console
* Step 7 : Understanding how AutoScalingGroup creates the same instance with the AMI provided


# Step 1 : Create an EC2 instance "App-server"

## 1. Create a Security group : SG is instance level firewall to allow only selected ports to enter into the instance
 
EC2 console >> Security Group under "Network/Security" >> Click on Create Security Group


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/c1011b87-7a51-434a-b9b8-d710314c763e)


Enter Security Group name

Enter description

Select the VPC

Under Inbound Rule > Click Add rule
 Type : HTTP, 
 Source : Anywhere IPv4 (Other options automatically fills up)

Add another rule
 Type : HTTPS,
 Source : Anywhere IPv4 (Other options automatically fills up)


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/56112ede-bde8-4a6f-8e71-f2de9bf41135)


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/227235ab-a80b-48b7-99a3-1557820e1170)


Under Outbound Rule > All the traffic which goes out of the instance to anywhere (0.0.0.0/0) are allowed

Click on Create Security Group


## 2. Create an EC2 instance "App-server"


**Click on Launch Instance on the EC2 console panel**


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/7ab6d1a4-168b-4369-87cf-df3197508b91)


**Enter the Instance name**

Select the AMI as Amazon Linux

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/ab8a67b9-f436-40a2-b985-0361cda3322c)


**Instance Type**

t2.micro - which comes under free tier


**Key Pair**

Select if you have already Or Create New key Pair

Note : Make sure you have the private key in hand

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/a90cb7a0-94ce-4cb4-bc03-2535c777d854)


**Network Settings**

If you keep default, AWS would create the instance in any of the subnet under the default vpc

If you want the instance to be created in a specific AZ, please click on "Edit" in the "Network Settings"

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/dd64f10c-f6e8-48a5-886e-cf3a1e95a8f1)


If the instance is to be created in the subnet ap-south-1a, Choose the same

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/a027e902-919b-4497-a30f-290c960b242f)


Auto Assign Public IP - Auto enabled 

   This option would allocate a public IP automatically during the instance creation


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/33f7ec91-85be-4e24-aac9-106e4ae80198)


**Firewall (security groups)**

Enable checkbox "Select existing security group" as we have already created a security group


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/5558f076-d2df-4070-b932-5984a3aabfc8)


Choose the security group from the drop down


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/17325fed-460c-4096-9182-11cbdd6f7304)


**Configure Storage**

By default, 8GB root volume (instance store) is created 


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/40b850b3-6eae-4c34-bb90-0b7a0fb78a74)


**Click on Launch Instance**


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/94eaaaaf-a789-4258-b8ab-0c4ee7a8b8cb)


The instance "App-server" would be created and in running status




# Step 2 : Create AMI of the instance "App-server"

Go to the EC2 console >> Instances

Select the Instance of which you want to create the Image

Click on Actions >> Image and Templates >> Create Image


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/a0482ad3-2231-4e68-b5d7-326284ca3092)


Enter the Image name "App-server-image"

Enter the description "App-server-image"

No reboot "Enable" - Keep it disabled as it (recommended)
  If you do not want to instance to rebooted while taking the image, enable the checkbox


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/f2aeb847-e3f4-44bf-a8a3-385f748366a8)


Leave the default Tag option

Click "Create Image"


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/a6a08288-c584-4b33-b6c7-b1ecb78f58e4)


AMI's can be seen from the Images >> AMIs option in the EC2 console


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/f1dc8178-6d87-4f95-bf44-4427eb2509ee)




# Step 3: Create launch configuration "App-lc"

Creation of AutoScalingGroup requires a launch configuration as it contains the template of the EC2 instance specification which the AutoScalingGroup is going to create

Launch Configuration is immutable, hence it is not modifiable

To create launch configuration,

Click on Auto Scaling >> Launch Configurations option in the EC2 console


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/d80281ad-dbd3-4051-ac88-e3b5a0117eb7)


Enter the Launch configuration name as "app-lc"

Select the AMI that we created in the name of "App-server-image"

Select the Instance Type as t2.micro


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/2f69cf5e-2959-4b1d-a5e1-2c16f6de4aa0)


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/c7a9e15a-531a-4cbf-83c5-d72a7a4ee5c8)


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/b3587c89-ba11-4ecb-9dbb-fba2bc3d0a89)


Additional configuration - Optional

 Purchase Spot Instance - Cost would be reduced 90% of on demand price but anytime instance would be recycled without any notice

Monitoring - EC2 detailed monitoring within cloudwatch - It incur charges

EBS - optimized instance - It incur charges


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/d850dee4-abe7-4b6d-ad2e-75a1734b654b)


**Storage (Volumes)**

 Volume of the AMI which is attached in the Launch configuration is implicitly attached so that every instance that are created by the AutoScalingGroup would have the same data


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/5007f639-aa23-49f7-826e-cde6981b4ad5)



**Security groups**

 Enable the security group which should be applied to the instance that is going to be created by the AutoScalingGroup


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/925f5ba1-7f19-4d54-9c57-dd6d39f93958)



**Key pair (login)**

Key pair options - Choose an existing key pair

Existing key pair - Select the existing key pair from the list


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/afd63599-c692-48be-b431-40c3cfc65ab1)


Click "Create launch configuration"

Launch configuration is created successfully


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/030a3503-621d-4b12-938c-79a849978720)




# Step 4 : Create AutoScalingGroup "App-asg'

Navigate to EC2 console >> Auto Scaling >> Auto Scaling Groups  >> Create Auto Scaling Group


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/07935a6e-c866-4b5e-ade6-f1ec345e2a22)


Enter Auto Scaling group name as "App-sg"


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/75141bcf-c608-492f-b567-813265fffc58)


Click on "Switch to Launch configuration"


Under Launch configuration, Select "app-lc"


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/c671090c-0a34-4642-972b-3f276425ef14)


Click Next


Choose instance launch options

Select Default VPC



![image](https://github.com/chandika-git/AWSprojects/assets/97661137/0ae92c07-e9ee-419c-bed3-b7efd7e46dd3)


Availability Zones and subnets >> Select the AZs in which instances can be created by the AutoScalingGroup



![image](https://github.com/chandika-git/AWSprojects/assets/97661137/f876ea5e-d57d-421e-9f07-2ac9fc94ded3)



Load Balancing


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/ccdf9afb-6e76-4c00-a1fd-0b650de88d13)


Health checks

EC2 health checks - Always Enabled

Health check grace period - 120Sec - The instance that is created during the instance creation and initialization would be delayed for EC2 health check


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/da4332d5-edb6-49b2-ada9-fe3b433910c0)


Configure group size and scaling policies - optional

Desired capacity - 0
Minimum capacity - 0
Maximum capacity - 1


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/edce8ddd-5f11-4328-a47d-6d223ad63489)


Scaling policies - None


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/72157d40-f395-4f42-a9c0-c5c39deaacef)


Add notifications - Next

Add Tags - Tags has to be added so that instances that are created by AutoScalingGroup


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/76f2dff9-939c-48ff-bd8d-3b8916641843)


Under Review page, click "Create auto scaling group"


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/15f696ea-aa5e-42b2-85cb-879d4030075f)




# Step 5 : Attach instance "App-server" to AutoScalingGroup "App-asg'

To attach an existing instance to the AutoScalingGroup, Navigate to EC2 console

Select the instance to be added >> Actions >> Instance settings >> Attach to AutoScalingGroup


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/6371319f-5294-4a3b-9749-f72e684ffab1)


AutoScaling Group >> Select the "App-asg" from the drop down


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/b88d9545-557d-4fd0-8ae0-16df9e4a946e)

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/ad0d7d85-063b-4c92-9b8d-44445bb02e40)


Navigate to EC2 console >> AutoScaling Groups >> Click on the "App-asg" 

Under Activity History, you can see the activity of EC2 instance that is attached to AutoScalingGroup


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/a5a23f86-b3dd-4ee8-abae-d2899b2eb451)


Under "Instance Management", you can see the instance that is attached to AutoScalingGroup


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/e497b914-a5c5-42e4-bbec-8ad1941578c8)



# Step 6 : Terminate instance from EC2 console

Now, creating a disaster by terminating the instance that we attached to the AutoScalingGroup. AutoScalingGroup would create a new instance from the AMI mentioned in the launch configuration.

Navigate to EC2 console >> Instances >> Select the instance >> Instance state >> Terminate Instance


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/08b1137b-e8f5-462e-a395-dd4419843696)


Click on Terminate on the confirmation page


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/fde16dda-5dc2-4d12-a677-10ed1b931134)



# Step 7 : Understanding how AutoScalingGroup creates the same instance with the AMI provided

Instance is getting terminated and a new instance is getting created by the AutoScalingGroup.


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/c890ce2b-8e40-46a3-91d0-26d2a8888256)


Now refreshing the activity section of AutoScalingGroup, we can see 2 new activities are logged, one is about previous instance termination and one is about new instance creation.


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/f17b1c86-e51f-4e07-b476-ab41f74dd6aa)



Hope the blog is helpful. Thank you. See you again!













 










