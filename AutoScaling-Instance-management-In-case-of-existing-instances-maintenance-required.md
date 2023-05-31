This article explains how instances and auto scaling group is managed in case of maintenance/reboot required for existing instances. 

In some situations, we would be required to reboot the instances during kernel updates etc., and many more such situations. In those cases, once an instance is rebooted, autoscaling health check determines the instance as failed and creates new instances as per the desired capacity of the AutoScalingGroup. 

There are 2 ways to handle such situations.

1) **Detach Instance** which required reboot from the AutoScalingGroup, Reduce the desired capacity to 0 (so as to ensure ASG does not create new instance as per desired capacity), then reboot the instance and attach the same instance to the autoscaling group. Replace instance should be disabled

Detach instance refers the instance is no more a part of AutoScalingGroup and hence deleting the AutoScalingGroup does not have any impact on the detached instance.

2) **Standby Instance** to be rebooted and then reboot the instance. "Standby instance" refers to the instance be a part of AutoScalingGroup and hence deleting the AutoScalingGroup does delete the instance also

Lets see how it can be done.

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

Enter the Name of the Instance


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/f2aeefdf-2e14-4442-acee-a6117ed04d23)


AMI as Amazon Linux


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/4feed232-168e-4b92-bf82-081609ddd00a)


Instance type of t2.micro


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/90fd7a44-8f1f-4331-a061-d98672e93a13)


Key pair

Choose an existing keypair if you have any. Otherwise use "create new key pair"


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/34787f21-620d-4f9c-b4a6-f1ab9baf41f9)

Make sure to download the private key in your local and keep it save



# Step 2 : Create AMI of the instance



# Step 3 : Create Launch configuration


# Step 4 : Create AutoScalingGroup (Min=0, Desired=0, Max=1)


# Step 5 : Add the Instance to the AutoScalingGroup 


# Step 6 : Terminate the instance manually to understand how AutoScalingGroup manages instances depends on the Min, Max, desired value



# Step 7 : Detach Instance



# Step 8 : Standby Instance


# Step 9 : Understanding difference between "Detach Instance" & "Standby Instance"


