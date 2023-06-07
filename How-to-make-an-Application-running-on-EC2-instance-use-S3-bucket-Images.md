In this blog, we will learn how to connect S3 bucket from EC2 instance. In a single tier architecture (Traditional webhosting), an application's files and all its static assets are hosted in the same server/instance. This would make users feel slowness sometimes during high load and the traffic is at its peak.

In order to improve the speed and performance, at the same time keeping the cost factors in mind, we can host the application's images in S3 bucket and connect the application to fetch images from S3 bucket directly. 

By doing this way, image requests are handled by S3 and only the application is served by EC2 instance. This would accommodate some more users on the website by the EC2 instance and improve the business performance.

Lets see how to make this work. 

* Hosting the application in EC2 instance
* Create an AWS S3 bucket
* Creating an AWS IAM user with S3FullAccess policy
* Configuring the IAM user in EC2 AWS CLI
* Syncing Images from EC2 to S3 via AWS CLI
* Adding apache redirection of image request to S3
* Making S3 bucket public via S3 bucket policy
* Understanding images are served by S3
 
Considering that we have an **EC2 instance** running with **httpd** installed.

**httpd/apache installation steps**

_sudo yum install httpd -y_

_sudo systemctl restart httpd.service_

_sudo systemctl enable httpd.service_

# Step 1 : Hosting the application in EC2 instance



# Step 2 : Creating an AWS IAM user with S3FullAccess policy

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/deeb3eb1-8df8-4f64-8c8b-b6f58d7092f5)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/99d2f080-ed3d-4cdf-82bf-8fc557d14555)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/a0117680-cb44-45db-9a06-67a90f857908)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/cb08df23-e6ca-43a8-97ec-aabecf061e57)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/da453e8e-2186-4814-8d02-315decf62408)


# Step 3 : Configuring the IAM user in EC2 AWS CLI



# Step 4 : Create an AWS S3 bucket

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/4a191703-9687-40f1-9c58-c3dbb9576098)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/41644a75-3853-43fe-a2c0-db52ee95fd69)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/ee554daf-9304-4079-b269-5df9fb80996b)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/d54a41fe-4d3f-473f-a1e0-35d015583710)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/d84ffeef-30d5-4b34-886d-72eec529c473)


# Step 5 : Syncing Images from EC2 to S3 via AWS CLI

# Step 6 : Adding apache redirection of image request to S3

# Step 7 : Making S3 bucket public via S3 bucket policy

# Step 8 : Understanding images are served by S3