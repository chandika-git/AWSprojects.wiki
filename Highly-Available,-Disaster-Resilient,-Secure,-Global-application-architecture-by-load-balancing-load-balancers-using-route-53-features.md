In this article, I have demonstrated how to build **highly available, disaster resilient, secure global application infrastructure** in the AWS cloud.

To create this infrastructure, we will use Application load balancers and route 53 service of AWS.

To achieve **high availability**, we are creating Application load balancers with target groups that spread across multiple AZs

To achieve **disaster resiliency**, we are creating Application load balancers in multiple AWS regions.

To achieve **security**, we are going to use SSL certificates powered by AWS certificate manager(ACM).

Since the architecture is going to be available in multiple regions, it is suitable for **applications with global users reach**.


Let us see the step by step procedure to do this.


# Step 1 : Configuring ALB in Ohio region

ALB creation involves creating target group by registering instances to the target group. Once ALB is created to receive HTTPS request using the certificate provided by ACM, we will route HTTP requests to redirect to HTTPS. 

## 1. Creating 2 Instances across multiple AZs in Ohio

### Instance 1 creation


Make sure you are in the **ohio region** of the console

**EC2 management console >> Instances >> Launch Instances**

**Name** : ohio-1

**AMI** : Amazon Linux



![image](https://github.com/chandika-git/AWSprojects/assets/97661137/273c39e0-be04-4392-9f8e-1445197ac640)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/a4dcc9e9-d8ed-4f09-9fd3-721c9bc1ca58)



**Instance type** : t2.micro

**Key pair** : Choose existing if not create a new one


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/84f662fa-3cf9-4d45-a698-5f1cd0bf75e2)



**Security group** : Choose existing if not create a new one


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/e2dc6298-9bde-492e-b61b-74b4c3615850)


**Configure storage** : A minimum of 8GB is created as root volume


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/c5eeb4fd-e70a-4f67-ab3c-ccf39c3cf127)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/853524a0-c136-45a6-96bd-66f7935b0b5d)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/2539c1ab-79dd-483c-a771-0da1dd113ba1)

### Instance 2 creation

**EC2 management console >> Instances >> Launch Instances**

**Name** : ohio-2

**AMI** : Amazon Linux

**Instance type** : t2.micro

**Key pair** : Choose existing if not create a new one

**Security group** : Choose existing if not create a new one


**Configure storage** : A minimum of 8GB is created as root volume



![image](https://github.com/chandika-git/AWSprojects/assets/97661137/61723a00-cacb-4990-ab7b-754749bd866c)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/1ce28917-2df8-4698-b4ca-ca0f4f691630)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/eb8f44c2-1340-4a29-a881-d45e3101c8eb)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/857da520-3df3-4e6f-9df4-83c08ef0b98d)



## 2. Creating Target group

**EC2 management console >> Target groups >> Create target group**


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/834086ef-48ca-4bd8-9927-8a37158dabe4)


**Choose a target type** : Instance


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/7b788c93-0f5f-42cd-b3e7-cabfa76df02c)


**Target group name** : ohio-tg

**Protocol** : HTTP

**Port** : 80

**VPC** : default VPC

**Protocol version** : HTTP1


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/15d0cc17-10bb-4983-93fd-3a6c12fbf7c7)



**Health check protocol** : HTTP

**Health check path** : /index.php


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/3a382b91-9673-4db3-82d7-99afc338775c)



**Health check port** : Traffic port

**Healthy threshold** : 2

**Unhealthy threshold** : 2

**Timeout** : 5

**Interval** : 30 seconds


Click **Next**


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/1b22f656-65bf-4d86-add5-e1bc462c40a4)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/fbccea1c-f474-46d3-ad3f-0d9f38a58e99)



**Register targets** from the available instances list

Click on **Include as pending below**

**Create target group**




![image](https://github.com/chandika-git/AWSprojects/assets/97661137/bf8f5968-4652-495a-84df-ad5a5d7ce7fe)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/4f0f327c-6a77-44c8-9d09-694c2bf6ec7a)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/3f54702c-b6ac-4e02-a2f6-962085c74091)




## 3. Request ACM certificate

Make sure you are in the ohio region

Navigate to **AWS certificate manager** (ACM) >> **Request a certificate**

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/b976ea8d-7f0e-48cc-9e64-025a20cdb71e)


Click on **Request a public certificate** >> Next



![image](https://github.com/chandika-git/AWSprojects/assets/97661137/f6a4a41d-87c3-40bf-86cf-1bb27ec8e277)


**Fully qualified domain name** : Enter the domain name on which the application is going to be available for the public


**Validation method** : DNS validation




![image](https://github.com/chandika-git/AWSprojects/assets/97661137/0bae0f49-7ee3-4847-9ebb-099c49fdca00)


**Key algorithm** : RSA 2048

Click on **Request**

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/86760550-4439-4ce2-b702-e83c94ec14f4)


Click on the **certificate ID** which status shows pending validation


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/fddb6cfd-2cb1-41c3-b67c-b666d55e7673)


Click on **create records in Route 53** >> Create records



![image](https://github.com/chandika-git/AWSprojects/assets/97661137/059b787b-20bf-4e86-967a-4ceb5ed84028)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/b8f1b1df-ed78-4798-989c-f3b3325e2e75)



Now the **DNS validation** has been done and the certificate is now in **Issued** status

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/80e7eddb-ed2b-4623-a131-cd278ef4a33c)



## 4. Creating ALB


Navigate to **EC2 management console >> Load balancers >> Create load balancer**

Click on **Create** under **Application Load Balancer**


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/8dca3503-6d1b-4d71-a07d-bad587a93cde)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/952593cb-9b39-48c8-87d7-38c010eacb0e)


**Load balancer name** : ohio-alb

**Scheme** : Internet facing

**Ip address type** : IPv4



![image](https://github.com/chandika-git/AWSprojects/assets/97661137/54974c65-01f7-44db-9b01-54da0ea88b9b)



**VPC** : Select the default VPC

**Mappings** : Select the subnets in which your target groups resides  us-east-2a & us-east-2b


**Security groups** : Choose a suitable security if you have any otherwise create one



![image](https://github.com/chandika-git/AWSprojects/assets/97661137/fb5915d0-8664-4ac1-a3f1-dd24ed14d546)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/454bb8f1-e40c-42e7-9963-d31be1a15055)


**Listeners and routing **


**Protocol** : HTTPS

**Port** : 443

**Default action** : Forward to target group **ohio-tg**


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/354a2fa8-f075-4347-9978-56360f727223)



Security listener settings 

Default SSL/TLS certificate >> **From ACM** >> Select the **certificate** that we requested from the drop down

Click on **create load balancer**




![image](https://github.com/chandika-git/AWSprojects/assets/97661137/8915e186-3b0a-4519-86a3-6593030dbc58)

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/14ffc2b4-cfe5-4ef2-8037-74543001fd8d)

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/76723b45-fa4f-4883-8294-ee7dbbef8194)



## 5. Securing the ALB endpoint

Now, we are going to allow the HTTPS request only for the ALB endpoint. So we are going to forward all the HTTP requests to HTTPs requests.

Go inside the settings of the load balancer that we have created **ohio-alb**



![image](https://github.com/chandika-git/AWSprojects/assets/97661137/d0432da1-ab48-4f44-b5ae-f89baa6d77df)



Click on the **Listeners** tab >> **Add listener**

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/7a14273d-119b-49f8-8ff8-dba9024133a9)



Listener details

**Protocol** : HTTP

**Port** : 80

**Default actions** : Redirect 

Redirect info : **Protocol : HTTPS, Port : 443 >> Click add**



![image](https://github.com/chandika-git/AWSprojects/assets/97661137/6fa4b357-776b-4bc9-b016-c1ccc24a09a3)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/3bf0ea38-eab8-4661-828f-4396f8bd2b55)


We are going to set rules in the listener to **match the requests with the request header** and return a fixed site not found error for requests that does not contain the host header as **shop.chandika.tech**


ALB >> **Listeners >> Select HTTPS:443 >> Actions >> Manage rules**

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/b8cefa23-2833-4380-9a12-60484a9c2379)


IF (all match) - Host header is **shop.chandika.tech **

THEN - Forward to - Target group **ohio-tg**


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/84da56b8-5b11-4d1c-b9ec-3636be2c1d0f)


Edit the default rule 

If (all match) - requests otherwise not routed

THEN - **Return fixed response** - Site not found



![image](https://github.com/chandika-git/AWSprojects/assets/97661137/46b47cd5-1e15-4c4f-ad5d-8cc008ac279f)




# Step 2 : Configuring ALB in N.Virginia region

Change the AWS console to N.Virginia region.

Make sure you have a key pair and security group in this region(N.Virginia).

## 1. Creating 2 Instances across multiple AZs in N.Virginia

### Instance 1 creation


**EC2 management console >> Instances >> Launch Instances**

**Name** : Nvirginia-1

**AMI** : Amazon Linux



![image](https://github.com/chandika-git/AWSprojects/assets/97661137/cc38c288-b4f4-4988-89ba-a719621bf0b9)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/63a1987c-3c9c-44b5-9539-881b41d8fd18)



**Instance type** : t2.micro

**Key pair** : Choose existing if not create a new one



![image](https://github.com/chandika-git/AWSprojects/assets/97661137/50b70246-9770-4f2b-9a7e-6ddde26c6cfb)






**Security group** : Choose existing if not create a new one




![image](https://github.com/chandika-git/AWSprojects/assets/97661137/da2fa722-fe38-48e6-86aa-5a5462aaed5d)




**Configure storage** : A minimum of 8GB is created as root volume


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/a76c8bcd-1dbd-4fd0-bc00-c28e62cc944c)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/a0bcc3e7-1351-4895-a740-aa214899c9fc)

### Instance 2 creation


**EC2 management console >> Instances >> Launch Instances**

**Name** : Nvirginia-2

**AMI** : Amazon Linux




![image](https://github.com/chandika-git/AWSprojects/assets/97661137/5dbe746c-8de4-4243-a05a-59e2a13164ae)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/a224cdb8-809e-4054-81e9-c00bd61ec27c)



**Instance type** : t2.micro

**Key pair** : Choose existing if not create a new one

**Security group** : Choose existing if not create a new one


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/732a293d-fd6f-457e-8057-da2eccde561b)






**Configure storage** : A minimum of 8GB is created as root volume


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/5b75e182-7b0d-4867-bcb3-3a0f9387e023)


Enter the userdata and click on **Launch instance**

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/2a1a4d55-968c-44b4-aa7f-481833bed367)



## 2. Creating Target group



**EC2 management console >> Target groups >> Create target group**












Click **Next**



**Register targets** from the available instances list

Click on **Include as pending below**

**Create target group**


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/758fcc46-7291-4126-ac98-a810ef6c68f2)




**Choose a target type** : Instance


**Target group name** : nvirginia-tg

**Protocol** : HTTP

**Port** : 80

**VPC** : default VPC


**Health check settings**


**Health check protocol** : HTTP

**Health check path** : /index.php


**Advanced health check settings** 


**Health check port** : Traffic port

**Healthy threshold** : 2

**Unhealthy threshold** : 2

**Timeout** : 5

**Interval** : 30 seconds



![image](https://github.com/chandika-git/AWSprojects/assets/97661137/f1ba6778-95b9-4d72-b53a-67676f11a7eb)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/5cab05bd-7ec0-4e2b-ac20-f90fdea0d8cf)

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/2792fb41-967d-45b7-8a1c-d50a3c6f9415)



Select the target group **nvirginia-tg** which we created now >> Click on **register and deregister instance /IP targets**


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/0370651d-5cc1-4f8f-bf47-bfa27008fe24)



**Select the instances as targets** >> **Add to registered** >> **Save**


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/3334620f-12cb-4573-a828-01a3fedc1aad)





## 3. Request ACM certificate


Make sure you are in the N-virginia region

Navigate to **AWS certificate manager** (ACM) >> **Request a certificate**

Click on **Request a public certificate** >> Next





![image](https://github.com/chandika-git/AWSprojects/assets/97661137/f7914605-189f-4849-a42c-d9172090d88e)



![image](https://github.com/chandika-git/AWSprojects/assets/97661137/cfc3a2f7-edf9-4f3b-89d6-a0c4fa6a6854)





**Fully qualified domain name** : Enter the domain name on which the application is going to be available for the public


**Validation method** : DNS validation


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/88ef3a2b-3f3e-44eb-a2aa-dfff14332df9)




**Key algorithm** : RSA 2048

Click on **Request**


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/01bfc049-e304-4733-bab5-2abc62081b2c)




Click on the **certificate ID** which status shows pending validation


Click on **create records in Route 53** >> Create records


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/c8f40758-4554-4fd5-84ca-4b631e4e7a74)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/79433b20-ac38-47e3-a86d-b1c27fcaa7a9)



Now the **DNS validation** has been done and the certificate is now in **Issued** status



![image](https://github.com/chandika-git/AWSprojects/assets/97661137/22f7b0d5-5a99-4e96-b6af-a7304122b520)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/0a6c01bf-cdcf-4092-b378-751406a975fe)



## 4. Creating ALB



Navigate to **EC2 management console >> Load balancers >> Create load balancer**

Click on **Create** under **Application Load Balancer**






![image](https://github.com/chandika-git/AWSprojects/assets/97661137/9f287a85-ee13-40a9-87c0-3578da693d3b)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/ff6b764e-216c-4359-b931-d6ce9ac57e6e)




**Load balancer name** : nvirginia-alb

**Scheme** : Internet facing

**Ip address type** : IPv4



![image](https://github.com/chandika-git/AWSprojects/assets/97661137/cb1cd354-c4aa-4808-a658-bdb9f969f009)





**Listeners and routing **


**Protocol** : HTTPS

**Port** : 443


**VPC** : Select the default VPC

**Availability zones** : Select the subnets in which your target groups resides  us-east-1a & us-east-1b



![image](https://github.com/chandika-git/AWSprojects/assets/97661137/7f55b211-1aa2-42df-96f1-e8f354d8538f)


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/44840578-0226-492b-9a71-c91cd423975b)









Security listener settings 

Default SSL/TLS certificate >> **From ACM** >> Select the **certificate** that we requested from the drop down






![image](https://github.com/chandika-git/AWSprojects/assets/97661137/62e44382-0656-435f-be0a-cd5f46b7d100)



**Security groups** : Choose a suitable security if you have any otherwise create one



![image](https://github.com/chandika-git/AWSprojects/assets/97661137/a9c8c616-66cb-4a30-9f7d-53336005b16e)



**Configure routing **

**Target group** : Select existing

**Name** : Nvirginia-tg

**Next** : register targets

Select the instances >> register targets


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/c372cd92-33da-408f-988b-8f7935432207)


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/deb59744-c238-4aea-ab09-1dad29ecb37a)


Click on **create** to load balancer


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/073d1031-662a-4f49-86cb-2ca0ef59ce1d)



## 5. Securing the ALB endpoint



Now, we are going to allow the HTTPS request only for the ALB endpoint. So we are going to forward all the HTTP requests to HTTPs requests.

Go inside the settings of the load balancer that we have created **nvirginia-alb**

Click on the **Listeners** tab >> **Add listener**





![image](https://github.com/chandika-git/AWSprojects/assets/97661137/474ce16e-d386-452c-bd47-b101eadbea32)



Listener details

**Protocol** : HTTP

**Port** : 80

**Default actions** : Redirect 

Redirect info : **Protocol : HTTPS, Port : 443 >> Click add**



![image](https://github.com/chandika-git/AWSprojects/assets/97661137/82db70b4-b100-4df7-9b17-687b30cbc45b)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/d682f88e-fa99-40da-8d2d-a7b90d4425f0)




We are going to set rules in the listener to **match the requests with the request header** and return a fixed site not found error for requests that does not contain the host header as **shop.chandika.tech**


ALB >> **Listeners >> Select HTTPS:443 >> View/edit rules**




![image](https://github.com/chandika-git/AWSprojects/assets/97661137/86eb7c24-2485-49c9-977a-c4d7a78257e5)




IF (all match) - Host header is **shop.chandika.tech **

THEN - Forward to - Target group **nvirginia-tg**



![image](https://github.com/chandika-git/AWSprojects/assets/97661137/662c9566-421b-47a2-976f-b2da69fcf81e)



Edit the default rule 

If (all match) - requests otherwise not routed

THEN - **Return fixed response** - Site not found



![image](https://github.com/chandika-git/AWSprojects/assets/97661137/c7e9963f-6a6e-489b-b113-90f1ec7178b5)


# Step 3 : Configuring weighted routing policy in route53


In order to load balancer the load balancers like we have 2 load balancers at the backend and we have to route the requests that comes for our application to any of the load balancer. Thus ensuring high availability if one load balancer does not work, another load balancer might process the requests.

For this we will make use of weighted routing policy of the AWS route 53 service. We will set 50:50 weight for both the load balancers so that half of the requests are handled by ohio-alb and half by nvirginia-alb

Navigate to **AWS route 53 console >> Hosted zones >> Chandika.tech**

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/0a67f574-fa1c-4284-9f8b-5595fb208af8)


Click on **create record**


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/ab08d207-8120-4a11-bcd6-e2029bbf3425)



**Record name** : shop.chandika.tech

Enable **alias** (which will create record to the ALB endpoint and which will also adjust the record automatically to the ALB endpoint if any changes in the end point name)


**Route traffic to** : Alias to application and classic load balancer

**Region** : us-east-2 (ohio)

Select the **ALB endpoint name**

**Routing policy** : Weighted

**Weight** : 50



![image](https://github.com/chandika-git/AWSprojects/assets/97661137/f20ed487-9f73-497b-8267-8e5bc9f8d971)


Add the second record

**Record name** : shop.chandika.tech

Enable **alias** (which will create record to the ALB endpoint and which will also adjust the record automatically to the ALB endpoint if any changes in the end point name)


**Route traffic to** : Alias to application and classic load balancer

**Region** : us-east-1 (N.virginia)

Select the **ALB endpoint name**

**Routing policy** : Weighted

**Weight** : 50

Create records


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/4cd87d44-db24-4ea7-befd-cfcef440558f)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/01383e5b-fc38-4a77-b770-300b3e40a13e)



**From this architecture working, we understand that the requests are routed to 2 ALB's equally at the DNS level and then once each ALB receives a request, it again forwards the request to its target group which contains 2 registered instances. By the round robin algorithm, each request that comes to the ALB is getting forwarded to each instances consequently.**



![image](https://github.com/chandika-git/AWSprojects/assets/97661137/ff8305ac-00c7-4510-bf3c-13c9258ee365)

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/1ce84f70-461c-41fe-9abf-0fbcf785474e)

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/3c38017a-1899-409f-b6a1-bb21574ade21)

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/fc021b53-97dd-4342-8b02-9f2019ab2828)


**DNS level load balancing** is done via the **weighted routing policy** of route 53. We can also use **failover routing policy** to use automatic failover if one region is down due to disasters, another region would be available to handle the requests.

Since application is deployed in multiple regions, we can use geolocation or latency routing policies to make it faster for its global users.

**Application level load balancing** is done via the 2 application load balancers which further load balance its request to two of its targets.


Thus this architecture is going to be **highly available, disaster resilient, secure and global**. 

Thank you !




