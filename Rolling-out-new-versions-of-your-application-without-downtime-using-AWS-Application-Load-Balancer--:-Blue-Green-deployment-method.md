In this section, we will learn how to deploy new releases/updates of your application without affecting the performance ensuring high availability and reliability. We will leverage the features of Application Load balancer to implement blue/green deployment.

# What is Blue/Green deployment ?

A blue/green deployment is a deployment strategy in which you create two separate, but identical environments. One environment (blue) is running the current application version and one environment (green) is running the new application version. Using a blue/green deployment strategy increases application availability and reduces deployment risk by simplifying the rollback process if a deployment fails. Once testing has been completed on the green environment, live application traffic is directed to the green environment and the blue environment is deprecated.

In the image, we have two production environments, Blue and Green. The Blue environment is one where current (let's say version 1) of the application is running and is live as well. All the traffic of the application is directed to Blue by Router or load balancer (as per the infra set up). Meanwhile, version 2 of the application is deployed and tested on Green Environment.

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/e55af468-b9df-4cfe-971a-eaa32b51044c)

Currently, at this stage, we can refer to Blue environment as Live and Green as idle or at staging state.

Once the code for version 2 is tested and ready to be live for production, we redirect the traffic from Blue Environment to Green Environment, making Green as Live and Blue as a staging environment. If any problem is detected with the Infrastructure or application after version 2 is made live, we can roll back to the previous version just by swapping the environment.

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/92118c14-a05a-4572-ade3-8544a462613b)


Lets see how this can be done.

`Deploying App Version 1`

* Create Launch configuration (app-version1-lc)
* Create Auto Scaling Group (app-version1-asg)
* Create Target group (app-version1-tg)
* Attach Auto Scaling Group (app-version1-asg) to Target Group (app-version1-tg)
* Create Application Load balancer (app-alb)
* Forwarding traffic 100% to target group (app-version1-tg) using ALB rules

`Deploying App Version 2`

Rolling out App's New version. Application with new features has to be deployed in another target groups

* Create Launch configuration (app-version2-lc)
* Create Auto Scaling Group (app-version2-asg)
* Create Target group (app-version2-tg)
* Attach Auto Scaling Group (app-version2-asg) to Target Group (app-version2-tg)
* Forwarding 100% of traffic to new target group (app-version2-tg) using ALB rules

`Enabling group level stickiness`

### Glossary

_Application Load balancer_ is used to route the requests to a specific target group(servers) based on the rules defined in it

_Target group_ is a group of servers/instances which process and serves the request back to Application Load balancer

_Auto scaling group_ is used to automatically provision new instances so as to handle the peak requests. To what limit Auto scaling group could create new instances is defined in min, max and desired capacity. By using scaling policies of Auto scaling group, we can set to provision new instances based on resource utilization metrics (dynamic scaling policies).ASG is attached to target group so that the new instances created by Auto scaling group would be attached to the corresponding target group. And so, application load balancer would start to send requests to the new instance which is recently attached to the target group by the Auto scaling group

_Launch configuration_ is a template contains the configuration and specification of an instance which Auto scaling group use to provision new instances


Let's first look at the deployment of version1 of the App under an Application Load balancer

# Step 1 : Create Launch configuration (app-version1-lc)

**EC2 >> Auto Scaling groups >> Create Auto Scaling group >> switch to launch configuration >> Create a new launch configuration**


![image](https://github.com/chandika-git/test1/assets/97661137/20b23d02-ebdb-48de-a187-514164c7bd2f)

![image](https://github.com/chandika-git/test1/assets/97661137/12605aa6-0540-41f9-918b-123a97aed23c)


**Launch configuration Name** : app-version1-lc

**AMI** : ami-0xxxxxxx (You can get Amazon Linux ID from EC2 Instance Launch Panel)

**Instance type** : t2.micro


![image](https://github.com/chandika-git/test1/assets/97661137/93039d27-47dc-40ef-9d96-b8ffd0812130)

![image](https://github.com/chandika-git/test1/assets/97661137/809c7dc7-ae2b-48e1-97ff-063368c3237b)


Advanced configuration >> Advanced details >> **Userdata** : Enter the set of commands that has to be executed automatically after the instance is provisioned

![image](https://github.com/chandika-git/test1/assets/97661137/43b8cbfb-9fc2-4c9b-8d61-7744404486d0)

![image](https://github.com/chandika-git/test1/assets/97661137/b93100f2-877c-4f8f-88d5-6cd64a308911)

![image](https://github.com/chandika-git/test1/assets/97661137/2d240959-f732-43dd-94e0-7c39bc860b7a)


**Storage(volumes)** : By default, 8GB Root volume is attached for t2.micro class

![image](https://github.com/chandika-git/test1/assets/97661137/772a251e-5ba5-44af-8186-0975744cb6aa)

**Security groups** : Select from existing security groups. If you don't have any existing security groups, you can create a new one using "create a new security group"


![image](https://github.com/chandika-git/test1/assets/97661137/25aef24e-388b-4bb2-858b-465682703db8)


**Key pair** >> choose an existing key pair

Existing key pair >> Select the keypair which you have already created and having the private key of the same in your local

Enable "I acknowledge that I have access to the selected private key file (devops.pem), and that without this file, I won't be able to log into my instance."

Click on **Create launch configuration**

![image](https://github.com/chandika-git/test1/assets/97661137/9ec5f247-06db-4d2a-840c-a9bb618ebcbd)

![image](https://github.com/chandika-git/test1/assets/97661137/8667bcd3-6c5a-45c5-b7a9-f9fa5ed35860)


Note : Launch configuration is deprecated now, hence AWS suggest to use Launch template instead.


# Step 2 : Create Auto Scaling Group (app-version1-asg)

To create AutoScalingGroup,

In the EC2 console, click on **EC2 >> Auto Scaling groups >> Create Auto Scaling group**

**Name** : app-version1-asg

Click on **Switch to Launch configuration**

Select the **launch configuration** in the drop down as "app-version1-lc" >> click Next

![image](https://github.com/chandika-git/test1/assets/97661137/cae584e2-574f-4ca8-9a1f-6d4d0fe3a64b)


Select the **default VPC**

**Availability Zones and subnets** : Select the subnets in which ASG can create the instances


![image](https://github.com/chandika-git/test1/assets/97661137/4f1ba3bb-180b-487d-af92-3e3c6480979f)


Configure advanced options

**Load balancing** >> No load balancer

**Health check grace period** - 120 Sec

Click **next**


![image](https://github.com/chandika-git/test1/assets/97661137/f862da62-d72c-4115-a458-7642e339ef06)


Configure group size and scaling policies

**Min, Max, Desired capacity - 2 **


**Scaling policies**

Dynamic scaling policy - dynamically resize your Auto Scaling group to meet changes in demand

As of now, choosing **None** to use static scaling policy

![image](https://github.com/chandika-git/test1/assets/97661137/ecf7a1cb-1812-45b4-b13d-43336df406e4)

Add notifications

Click next


![image](https://github.com/chandika-git/test1/assets/97661137/6203e83e-fe33-410e-afb7-e9bc5dfc3805)

Add tags

Enter the name and value as tags to add to the new instances that the AutoScalingGroup creates so that we can understand the instances which are created by the AutoScalingGroup

**Key : Name, Value : version1**


![image](https://github.com/chandika-git/test1/assets/97661137/d938d417-0d8f-48e5-b2d3-8b005d77b13b)

Review

In this page, we can review the Auto scaling group configuration and if any section need to be modified, click on edit option on the same section to make changes

Click on **Create Auto Scaling Group**

![image](https://github.com/chandika-git/test1/assets/97661137/31ad07df-263f-4dba-affd-739d432917b4)

![image](https://github.com/chandika-git/test1/assets/97661137/85d1871c-ac24-495d-88b1-68cf8fda1dc8)

The AutoScalingGroup is created. 

**Details** section explains the capacity details of AutoScalingGroup

**Instance management** section shows the instances that are managed by the AutoScalingGroup


# Step 3 : Create Target group (app-version1-tg)

A Target group tells a load balancer where to direct traffic to : EC2 instances, fixed IP addresses; or AWS Lambda functions, amongst others.

EC2 management console >> Click on Target Group under Load Balancing >> Click on **Create Target Group**

Choose a target type : **Instances**


![image](https://github.com/chandika-git/test1/assets/97661137/032cea4e-b991-4501-8e37-966546e759d7)

![image](https://github.com/chandika-git/test1/assets/97661137/ce7af5c5-b6ad-4e1b-9a61-85a1df794da3)

**Target group name** : app-version1-tg

**Protocol** : HTTP
**Port** : By default, a load balancer routes requests to its targets using the protocol and port number that you specified when you created the target group. Instance Port : 80

![image](https://github.com/chandika-git/test1/assets/97661137/15915bdf-9db3-435a-bc8c-c28bb3657a89)


Health checks : The associated load balancer periodically sends requests, per the settings provided, to the registered targets to test their status

**Health check protocol** : HTTP
**Health check path** : /index.php


![image](https://github.com/chandika-git/test1/assets/97661137/776ad5fd-ad02-4527-b83c-37281ba94da7)

Advanced health check settings

**Healthy threshold** : 2 (It is the number of consecutive health checks successes required before considering an unhealthy target healthy)

**Unhealthy threshold** : 2 (It is the number of consecutive health check failures required before considering a target unhealthy)

**Timeout** : 5 seconds (It is the amount of time, in seconds, during which no response means a failed health check)

**Interval** : 30 seconds (It is the approximate amount of time between health checks of an individual target)

**Success codes** : 200 


![image](https://github.com/chandika-git/test1/assets/97661137/3649dc50-7ae6-4c5b-aade-727467724a09)


**Register targets** : Do not select any specific instance as targets. Why registering instances as targets is not recommended here is, we will be attaching asg to target group. If we select and register a particular instance from the list shown in the pic, when that particular instance is down ASG will create new instance following the health check failed situation. But the new instance which is replaced by the ASG would need to be manually registered to the target group. Hence, We will attach auto scaling group to target group so that the instances created by the ASG would automatically attached as targets for the load balancer. 

Click on Create Target Group. A Target Group with name "app-version1-tg" will be created.

![image](https://github.com/chandika-git/test1/assets/97661137/437b0302-9ee8-48b2-b44e-9494fdd1aa8b)


We can see the Target Group with name "app-version1-tg" is created with no registered targets. In the next section, we will register the targets which are created by the auto scaling group indirectly by attaching the auto scaling group to target group


![image](https://github.com/chandika-git/test1/assets/97661137/67018803-b7c0-4e36-8002-b11e4bbb43c0)


# Step 4 : Attach Auto Scaling Group to Target Group

EC2 management console >>  Auto scaling Group >> Select the Auto scaling Group "app-version1-asg" >> Edit


![image](https://github.com/chandika-git/test1/assets/97661137/494aa309-5ec4-4938-bcae-91e19497f6e9)


Under **Load balancing** option, select "Application, Network or Gateway Load Balancer target groups" and select the Target group we created "app-version1-tg" and click on update.


![image](https://github.com/chandika-git/test1/assets/97661137/6c1c88ce-282b-488a-abc8-ed43958d6211)

![image](https://github.com/chandika-git/test1/assets/97661137/ad1addef-bb50-4647-9df6-27938893c02e)


**Now the Instances created by the Auto scaling Group are added to the Target Group**.

![image](https://github.com/chandika-git/test1/assets/97661137/7bce6bc4-bee7-43f3-a276-47a584f2e080)


# Step 5 : Create Application Load balancer (app-alb)
 
In the EC2 management console, Click on **Load Balancer >> Create Load Balancer >> Application Load Balancer >> Create**


![image](https://github.com/chandika-git/test1/assets/97661137/ec801bcc-5bbb-4b9f-8c48-4fc5ee00bdb2)

![image](https://github.com/chandika-git/test1/assets/97661137/d34afbda-5ba2-4a80-a201-f7d40ef0df44)


**Load balancer name** : app-alb


![image](https://github.com/chandika-git/test1/assets/97661137/9308c1b7-57b6-4629-af2e-52677778aab8)


**Network mapping** : Select at least two Availability Zones and one subnet per zone. The load balancer routes traffic to targets in these Availability Zones only. 


![image](https://github.com/chandika-git/test1/assets/97661137/ce9d0787-e163-438d-bad5-213370d916f2)


**Security Group** : Select an existing security group : freedom


![image](https://github.com/chandika-git/test1/assets/97661137/1f6853a0-5e63-4715-88ff-c9d70f0a618e)

**Listeners and routing** :

Application load balancer endpoint would listen only on this particular listener protocol and port number only.  Application load balancer wont support any other protocol and port other than what is defined as listener.

If a request comes with https protocol for 443 port, the default Action we select as **Forward to** the Target Group we created **app-version1-tg** which means HTTP requests that comes to the load balancer, would be forwarded to the underlying target group.


![image](https://github.com/chandika-git/test1/assets/97661137/72c3cdf6-6eba-4e43-b252-dec68b9ba6cf)


Using **AWS Certificate Manager (ACM)** we can provision and manage SSL/TLS certificates for your AWS based websites and applications. 

Since ALB is configured to listen on HTTPS port only, We are loading the certificate created for chandika.tech domain from ACM. This certificate will automatically be added to the listener certificate list.


![image](https://github.com/chandika-git/test1/assets/97661137/63c4a693-263d-42b9-a85d-5dd307ae8d75)


Now Click on **Create Load Balancer**.

![image](https://github.com/chandika-git/test1/assets/97661137/a78c2283-2386-4916-8e97-97f1d84ddb99)




## Step 5(1) : Add HTTP listener to redirect to HTTPS

Another listener for HTTP(80) is added to ensure the requests that comes with HTTP protocol are also served properly.

**EC2 >> Load Balancer >> Select the load balancer "app-alb" >> Under Listeners tab >> Add Listener**



![image](https://github.com/chandika-git/test1/assets/97661137/761a42a3-8996-4925-85b6-d64d8854bd24)

**Protocol** : HTTP
**Port** : 80
**Default action** : Redirect to HTTPS : 443
Click on Add

![image](https://github.com/chandika-git/test1/assets/97661137/84502a2a-ee7c-468f-841b-75e58984d0ee)


![image](https://github.com/chandika-git/test1/assets/97661137/31cd8709-86a6-4d8e-b22a-85e883c46288)

![image](https://github.com/chandika-git/test1/assets/97661137/28bf4dcc-fc80-4eaa-bbb5-ddfcd5cc4e97)


# Step 6 : Forwarding traffic to target group 1 (app-version1-tg) using ALB rules

**EC2 >> Load Balancer >> Select the load balancer "app-alb" >> Under Listeners tab >> Select the Listener "HTTPS:443" >> Actions >> Manage rules**


![image](https://github.com/chandika-git/test1/assets/97661137/210b817e-4902-4efd-a3ed-d71576813070)



Click on **+ icon** to add rules, Click on **pencil icon** to edit existing rules

To add a new rule, Click on **Insert Rule**

![image](https://github.com/chandika-git/test1/assets/97661137/e3c1273a-9e2f-4ba6-9d35-2413d700c3d4)


**Add condition** >>  Select "Host header" >> **Host header** : shopping.chandika.tech


![image](https://github.com/chandika-git/test1/assets/97661137/ef8cd75d-e1bd-4fc5-aa3c-dc0c505cd028)


**Add action** >> Select "Forward to" >> Select target group "app-version1-tg"


![image](https://github.com/chandika-git/test1/assets/97661137/6cef1c29-77eb-4d1e-8ca3-927731874ffd)

![image](https://github.com/chandika-git/test1/assets/97661137/9aaa8aa7-45ee-45cb-b3e5-70cf44b7ed5e)

Click on **Tick** to save the rule >> Click on **Save**

![image](https://github.com/chandika-git/test1/assets/97661137/f66fb518-db38-423d-9169-8e7957561c00)


![image](https://github.com/chandika-git/test1/assets/97661137/985eac7b-0c9e-49fb-a7bf-3a4c6d45ae93)


The requests come with shopping.chandika.tech host header would be subjected to the first rule which forwards the request to the target group containing the version1 instances.

All other requests (not containing shopping.chandika.tech host header) would be subjected to the "default action" rule(second rule in the pic). By default, it is also set to redirect to app-version1-tg. We will edit it to return fixed responses as "Site not found". 

Click on **pencil** straight to **default action rule**

![image](https://github.com/chandika-git/test1/assets/97661137/cb61e200-633f-4d35-8f42-99edd689128e)

**IF (all match)** :  Requests otherwise not routed
**Forward To** : delete the current rule 

Click on **Add action >> Return Fixed Response**

**Response code** : 503
**Content-Type** : text/html 
**Response body** : <p>Site Not Found</p>

Click on the **Tick**


![image](https://github.com/chandika-git/test1/assets/97661137/92977c91-754b-4a00-a980-f1c08848d008)


![image](https://github.com/chandika-git/test1/assets/97661137/ca904d83-7a7f-4c29-8a74-36ef876188e3)


![image](https://github.com/chandika-git/test1/assets/97661137/8efdecd4-0237-4724-8ad3-ebe225be9825)


Default rule was successfully updated.


![image](https://github.com/chandika-git/test1/assets/97661137/d48885ab-7481-4f1c-9985-d7cf1ad05fd3)





# Step 7 : Pointing my domain "shopping.chandika.tech" to ALB endpoint in route 53

Navigate to **Route 53** Dashboard >> Click on **Hosted Zone**

![image](https://github.com/chandika-git/test1/assets/97661137/0b16ee5c-3b2c-4914-82da-02ef205a213e)

Click on the Domain's zone (chandika.tech)
Click on **Create record**


![image](https://github.com/chandika-git/test1/assets/97661137/0822612a-8f6b-4fa2-a7da-ca0e06cad3a7)
![image](https://github.com/chandika-git/test1/assets/97661137/0db8327a-3f10-4722-93a6-cb0f1cc01584)


**Record name** : shopping
Enable : **Alias**
**Route traffic to** : Alias to Application and Classic Load Balancer 
**Choose Region** : Asia Pacific Mumbai [ap-south-1] 
**Choose Load Balancer** : dualstack.Shopping-app-xxxxx.ap-south-1.elb.amazonaws.com 
Click on Create.

![image](https://github.com/chandika-git/test1/assets/97661137/40d6faca-692e-4a78-bc9c-8b9edf11c396)
![image](https://github.com/chandika-git/test1/assets/97661137/af1ff66b-0ce4-4f5a-b04a-c6aa2f6d23a8)


Calling https://shopping.chandika.tech is working fine

![image](https://github.com/chandika-git/test1/assets/97661137/190b9a67-1377-4651-8841-e096fc786cbe)


`Deploying App Version 2`

# Step 8 : Create Launch configuration (app-version2-lc)

**EC2 >> Auto Scaling groups >> Create Auto Scaling group**

Click on **Create a Launch configuration**

**Launch configuration Name** : app-version2-lc

AMI : ami-0xxxxxxx (You can get Amazon Linux ID from EC2 Instance Launch Panel)

Instance type : t2.micro



![image](https://github.com/chandika-git/test1/assets/97661137/3c78fd29-faa1-4580-aff2-ced41be60ee9)
![image](https://github.com/chandika-git/test1/assets/97661137/2284e17e-8144-439e-bd39-4be9f1a56577)
![image](https://github.com/chandika-git/test1/assets/97661137/8bfca91b-5ea2-4930-a836-a133710e7e45)

![image](https://github.com/chandika-git/test1/assets/97661137/6598d842-16ec-4d48-b79a-48b67b827cc7)

Advanced configuration >> Advanced details >> **Userdata** : Enter the set of commands that has to be executed automatically after the instance is provisioned


![image](https://github.com/chandika-git/test1/assets/97661137/d4c5aff8-f809-49ac-9836-1ed4eaa9e7d1)
![image](https://github.com/chandika-git/test1/assets/97661137/4a0a1c1c-156c-48e0-9519-210027903ea6)


**Storage(volumes)** : By default, 8GB Root volume is attached for t2.micro class

![image](https://github.com/chandika-git/test1/assets/97661137/b3190cfb-6264-4e03-a600-1129703ad0ce)


**Security groups** : Select from existing security groups. If you don't have any existing security groups, you can create a new one using "create a new security group"

![image](https://github.com/chandika-git/test1/assets/97661137/149ac03c-4183-4e7b-b769-2f0eb6b071b1)


**Key pair** >> choose an existing key pair

Existing key pair >> Select the keypair which you have already created and having the private key of the same in your local

Enable "I acknowledge that I have access to the selected private key file (devops.pem), and that without this file, I won't be able to log into my instance."

Click on Create launch configuration


![image](https://github.com/chandika-git/test1/assets/97661137/07698431-ac7e-40b9-8632-3469bef0f29c)


We can see 2 launch configurations, One is for version1 and another is for version2.

![image](https://github.com/chandika-git/test1/assets/97661137/25a41ecd-cd04-40f0-bb8b-86b291a44c85)


# Step 9 : Create Auto Scaling Group (app-version2-asg)

To create AutoScalingGroup,

**EC2 >> Auto Scaling groups >> Create Auto Scaling group**

**Name** : app-version2-asg

Click on **Switch to Launch configuration**

Select the **launch configuration** in the drop down as "app-version2-lc" >> click Next


![image](https://github.com/chandika-git/test1/assets/97661137/9b175371-a697-4f94-bf0b-218f9194170a)
![image](https://github.com/chandika-git/test1/assets/97661137/bf4bce0a-69c2-4931-a6c9-f73bbef7ff7f)


Choose instance launch options >> Select the **default VPC**

**Availability Zones and subnets** : Select the subnets in which ASG provision the instances

**Configure advanced options >> Load balancing >> No load balancer**

**Health check grace period** :  120 Sec


![image](https://github.com/chandika-git/test1/assets/97661137/d306785c-5df2-4c62-ad27-a68fbb6dee47)


Configure group size and scaling policies

**Min, Max, Desired capacity - 2**

**Scaling policies**

Dynamic scaling policy - dynamically resize your Auto Scaling group to meet changes in demand

As of now, choosing **None** to use static scaling policy

![image](https://github.com/chandika-git/test1/assets/97661137/ece7a314-2ab4-4863-a0dc-3af3fd7c3316)


Add tags

Enter the name and value as tags to add to the new instances that the Auto Scaling Group creates so that we can understand the instances which are created by the Auto Scaling Group

**Key : Name, Value : version1**


![image](https://github.com/chandika-git/test1/assets/97661137/1f68a588-1eeb-4c27-986c-2c3dc8d1011d)

Review

In this page, we can review the AutoscalingGroup configuration and if any section need to be modified, click on edit option on the same section to make changes

Click on "Create Auto Scaling Group"


![image](https://github.com/chandika-git/test1/assets/97661137/3c896f5d-841c-41ca-ae32-fe48f78b9004)
![image](https://github.com/chandika-git/test1/assets/97661137/7e6efa51-5928-4c04-9e5f-e0b0c2f5ac5b)

Now we can see the AutoScalingGroup is created.

**Details** section explains the capacity details of AutoScalingGroup

**Instance management** section shows the instances that are managed by the Auto Scaling Group

# Step 10 : Create Target group (app-version2-tg)

A Target group tells a load balancer where to direct traffic to : EC2 instances, fixed IP addresses; or AWS Lambda functions, amongst others.

**In the EC2 management console >> Click on Target Group under Load Balancing >> Click on Create Target Group**

**Target type** : Instances



![image](https://github.com/chandika-git/test1/assets/97661137/e3345cbe-b0cf-46a8-a8d1-51fa9255f39e)
![image](https://github.com/chandika-git/test1/assets/97661137/59913ee2-b1c4-4f49-bb35-ec69e6de13ec)

**Target group name** : app-version2-tg
**Protocol** : HTTP
**Port** : By default, a load balancer routes requests to its targets using the protocol and port number that you specified when you created the target group. Instance Port : 80


![image](https://github.com/chandika-git/test1/assets/97661137/a28bdd17-4a97-4151-bc86-1030dfee5ce0)


Health checks : The associated load balancer periodically sends requests, per the settings provided, to the registered targets to test their status

**Health check protocol** : HTTP
**Health check path** : /index.php

![image](https://github.com/chandika-git/test1/assets/97661137/2f9d7b50-f31f-4946-809c-6ed1e78aa836)


**Advanced health check settings**

**Healthy threshold** : 2 (It is the number of consecutive health checks successes required before considering an unhealthy target healthy)

**Unhealthy threshold** : 2 (It is the number of consecutive health check failures required before considering a target unhealthy)

**Timeout** : 5 seconds (It is the amount of time, in seconds, during which no response means a failed health check)

**Interval** : 30 seconds (It is the approximate amount of time between health checks of an individual target)

**Success codes** : 200

![image](https://github.com/chandika-git/test1/assets/97661137/48b39b2e-b9d7-47f9-9a73-d21577ec7c1f)



**Register targets** : Do not select any specific instance as targets. Why registering instances as targets is not recommended is, when that particular instance is down ASG will create new instance following the health check failed situation. But the new instance which is replaced by the ASG would need to be manually registered to the target group. Hence, We will attach auto scaling group to target group so that the instances created by the ASG would automatically act as targets for the load balancer. 


![image](https://github.com/chandika-git/test1/assets/97661137/4cee15ca-25d1-42f6-aa46-9946530834ea)

Click on Create Target Group. A Target Group with name "app-version2-tg" will be created. Select the target group "app-version2-tg" from the list, you can see **no targets** under "Registered targets"

![image](https://github.com/chandika-git/test1/assets/97661137/4fac50ae-58de-4894-8669-b1f3a2a2b870)




# Step 11 : Attach Auto Scaling Group to Target Group

**EC2 management console >> Auto scaling Group >> Select the Auto scaling Group "app-version2-asg" >> Edit**


![image](https://github.com/chandika-git/test1/assets/97661137/07c3ade1-437d-4e92-bbf4-8e9b224c1151)


Under **Load balancing** option, select "Application, Network or Gateway Load Balancer target groups" and select the Target group we created "app-version2-tg" and click on update.



![image](https://github.com/chandika-git/test1/assets/97661137/4e6d7fca-5e15-4d7e-8415-a19de2907cdd)

The instances of the auto scaling group are attached to the target group now. 

![image](https://github.com/chandika-git/test1/assets/97661137/d27727d7-374d-45dd-b7fb-c59bda52524f)


# Step 12 : Forwarding 100% of traffic to new target group (app-version2-tg) using ALB rules

**EC2 console >> Load Balancers >> Click on app-alb**

Under **Listener tab >> Choose HTTPS:443 listener >> Actions >> Manage rules**


![image](https://github.com/chandika-git/test1/assets/97661137/13b36808-01e6-4cc1-be7e-77afc584c5b0)


Click on **edit (pencil icon)** option  >> Edit the rule number 1 where IF = Host is shopping.chandika.tech

![image](https://github.com/chandika-git/test1/assets/97661137/e06a7810-a238-4da9-9305-78afdee3f510)


Click on **Edit of Forward to**  where IF = Host is shopping.chandika.tech

![image](https://github.com/chandika-git/test1/assets/97661137/eac41343-1faa-4c75-b7d1-2dbeb99a77f0)


Select a second target group from the dropdown >> Choose **app-version2-tg**

![image](https://github.com/chandika-git/test1/assets/97661137/e50c48ba-83b6-401f-a723-1dbae5e5ac2f)


Enter the **weightage** in the small box next to target group box 
app-version1-tg : 0 (0%)
app-version2-tg : 1 (100%)

This allows the ALB to forward 100% of the traffic to app-version2-tg target group and No traffic to  app-version1-tg target group.

Click the **tick** to save the rule

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/309b80af-c6e2-4638-a8ef-c285a7346660)

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/733ef6cb-9f09-475e-8f60-f363cfad3382)

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/b2558a0a-d8a2-49d4-b1e8-de7423df84a2)

The website/application shopping.chandika.tech is served fully by app-version2-tg target group and not by app-version1-tg target group as in the screenshot

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/cd6b4185-f182-4bef-b056-535aac35f625)

All other requests having host header other than shopping.chandika.tech are served with "Site Not Found" fixed response.

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/f193167f-666b-4226-9811-fec7964a482e)
![image](https://github.com/chandika-git/test1/assets/97661137/153478eb-37c5-4555-833e-9e97eee662d6)




For a **cost effective solution**, reduce the auto scaling group version1's (app-version1-asg) capacity to 0. When there is a revert needed to version 1, we can increase the capacity to the need so the auto scaling group 1(app-version1-asg) will launch new instances from the launch configuration 1(app-version1-lc).


# Advantages & Disadvantages of Blue/Green Deployments

Advantages:

* Debugging: In Blue-green deployment, rollbacks always leave the failed deployment intact for analysis.
* Zero-downtime: no downtime means that we can make releases at any time. There is no need to wait for maintenance windows.
* Instant switch: users are switched to another environment instantaneously.
* Instant rollback: we can easily go back to the previous version in an instant.
* Replacement: we can easily switch to the other environment if a data center containing our live environment goes down. This will work as long we have had the precaution of not putting blue and green on the same availability zone.

Disadvantages:

* Data Migration: database migrations are harder, even to the point of being a showstopper. Databases schema changes must be forward and backwards compatible. We may need to move back and forth between the old and new versions
* Sudden Delays: If users are suddenly switched to a new environment, they might experience some slowness
* Expenses: Compared to other methods, the blue-green deployments are more expensive. Provisioning infrastructure on-demand helps. But when we’re making several scaled-out deployments per day, the costs can snowball
* Time & Effort: setting up the blue-green deployment process takes time and effort. The process is complex and has a great deal of responsibility. We may need to do many iterations before we get it working right
* Handling transactions: while switching the environment, some user transactions will get interrupted
* Shared services: databases and other shared services can leak information between blue and green. This could break the isolation rule and interfere with the deployment


In this blog, we learned about how to deploy application's new versions without downtime, without affecting the performance ensuring user satisfaction. 

Thank you. Hope the post is useful ! See you again !!
