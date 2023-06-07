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



# Step 3 : Configuring the IAM user in EC2 AWS CLI



# Step 4 : Create an AWS S3 bucket


# Step 5 : Syncing Images from EC2 to S3 via AWS CLI

# Step 6 : Adding apache redirection of image request to S3

# Step 7 : Making S3 bucket public via S3 bucket policy

# Step 8 : Understanding images are served by S3