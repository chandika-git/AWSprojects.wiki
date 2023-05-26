This article explains how to add an EC2 instance to an AutoScalingGroup

* Create an EC2 instance "App-server"
* Create AMI of the instance "App-server"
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

**Select Instance Type**

t2.micro - which comes under free tier

**Select Key Pair**

Select if you have already. Or Create New key Pair

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/a90cb7a0-94ce-4cb4-bc03-2535c777d854)
