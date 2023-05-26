This article explains how to add an EC2 instance to an AutoScalingGroup

* Create an EC2 instance "App-server"
* Create AMI of the instance "App-server-image"
* Create launch configuration "App-lc"
* Create AutoScalingGroup "App-asg'
*     min, desired = 0, max = 1
* Attach instance "shopping-app" to AutoScalingGroup "App-asg'
* Terminate instance from EC2 console
* Understanding how AutoScalingGroup creates the same instance with the AMI provided

# * Create an EC2 instance "App-server"

## 1. Create a Security group : SG is instance level firewall to allow only selected ports to enter into the instance
 
**EC2 console >> Security Group under "Network/Security" >> Click on Create Security Group**


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/c1011b87-7a51-434a-b9b8-d710314c763e)

**Enter Security Group name**

**Enter description **

**Select the VPC**

**Under Inbound Rule > Click Add rule**
 Type : HTTP, 
 Source : Anywhere IPv4 (Other options automatically fills up)

**Add another rule**
 Type : HTTPS,
 Source : Anywhere IPv4 (Other options automatically fills up)


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/a6591c3e-c430-446d-a088-aec5049d6d26)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/227235ab-a80b-48b7-99a3-1557820e1170)


**Under Outbound Rule > All the traffic which goes out of the instance to anywhere (0.0.0.0/0) are allowed**

**Click on Create Security Group**


## Create an EC2 instance "App-server"


**Click on Launch Instance on the EC2 console panel**

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/7ab6d1a4-168b-4369-87cf-df3197508b91)


**Enter the Instance name**

**Select the AMI as Amazon Linux**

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


Firewall (security groups)

Enable checkbox "Select existing security group" as we have already created a security group

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/5558f076-d2df-4070-b932-5984a3aabfc8)


Choose the security group from the drop down

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/17325fed-460c-4096-9182-11cbdd6f7304)


**Configure Storage**

By default, 8GB root volume (instance store) is created 

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/40b850b3-6eae-4c34-bb90-0b7a0fb78a74)

**Click on Launch Instance**

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/9f01a418-87aa-4feb-92c7-2c13ba116cc3)


The instance "App-server" would be created and in running status



# Create AMI of the instance "App-server"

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



# Create launch configuration "App-lc"

Creation of AutoScalingGroup requires a launch configuration as it contains the template of the EC2 instance specification which the AutoScalingGroup is going to create


To create launch configuration,









