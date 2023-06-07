In this blog, we will learn how to connect S3 bucket from EC2 instance. In a single tier architecture (Traditional webhosting), an application's files and all its static assets are hosted in the same server/instance. This would make users feel slowness sometimes during high load and the traffic is at its peak.

In order to improve the speed and performance, at the same time keeping the cost factors in mind, we can host the application's images in S3 bucket and connect the application to fetch images from S3 bucket directly. 

By doing this way, image requests are handled by S3 and only the application is served by EC2 instance. This would accommodate some more users on the website by the EC2 instance and improve the business performance.

Lets see how to make this work. 

* Deploying the application in EC2 instance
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

# Step 1 : Deploying the application in EC2 instance

We are going to deploy a website template with images on the EC2 instance. 

Download the zip file of the template using **wget** command

**Unzip** the zipped file

Copy the unzipped directory to /var/www/html/ directory which apache's default document root

Change the permission of all the files and sub-directories to **apache:apache**

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/02a51b43-a978-4a59-bc1a-d292a68787d0)


Public DNS of the instance works fine with **images in the same instance**

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/8e16d8f9-17fe-4601-a0bf-22a224694a32)


# Step 2 : Creating an AWS IAM user with S3FullAccess policy

Navigate to the IAM console >> click on Users at the left side menu >> Add users



![image](https://github.com/chandika-git/AWSprojects/assets/97661137/deeb3eb1-8df8-4f64-8c8b-b6f58d7092f5)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/99d2f080-ed3d-4cdf-82bf-8fc557d14555)

**Username** : s3user

Disable **Provide user access to the AWS Management Console**

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/a0117680-cb44-45db-9a06-67a90f857908)


To provide the user S3FullAccess permission, click on **Attach policies directly** so that the IAM user could list objects, get objects etc.

Under **Permission policies**, Search for S3 >> Select **AmazonS3FullAccess** >> Next

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/cb08df23-e6ca-43a8-97ec-aabecf061e57)


Click on **Create user**

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/da453e8e-2186-4814-8d02-315decf62408)


In the IAM users page, you can see the list of IAM users that you have created.

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/d440c5ce-a161-4175-85b1-a01db5018572)


Click on the user **s3user** >> **Security credentials** tab >> Under Access keys, Click on **Create access key**

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/a40deaa8-a253-4439-8703-6d8f11b69822)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/a98fde4c-03a3-4b53-a1e7-7147632a06c4)

Select **other** in **Access key best practices & alternatives**

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/53815cc0-da20-4a6d-b10e-20bb87bbc403)

Retrieve access keys : Copy the **access key and secret access key** in a safe location

Note : secret access key cannot be retrieved once a user is created. Hence, it is important to copy and save the access key and secret access key.

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/ba74f7fe-0949-462b-8764-528c9e0d91d8)


# Step 3 : Configuring the IAM user in EC2 AWS CLI 

SSH into the EC2 instance where you have deployed the application.

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/dda1af86-0f4a-4861-a1a6-4a62337dc33b)

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/f04cecf2-0a8a-4bbf-bf32-2d4cf9263898)

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/9990489a-0f58-49fe-92f0-7a558f0ae781)



# Step 4 : Create an AWS S3 bucket

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/4a191703-9687-40f1-9c58-c3dbb9576098)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/41644a75-3853-43fe-a2c0-db52ee95fd69)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/ee554daf-9304-4079-b269-5df9fb80996b)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/d54a41fe-4d3f-473f-a1e0-35d015583710)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/d84ffeef-30d5-4b34-886d-72eec529c473)


# Step 5 : Syncing Images from EC2 to S3 via AWS CLI

sync vs cp command of AWS S3

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/59498766-75a5-4398-b766-39403a68fbfa)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/7ed43023-af6f-4c9c-a6b9-1ed9ffb55a10)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/b2d0182d-9aed-48ce-8075-0562cc93743a)


# Step 6 : Adding apache redirection of image request to S3

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/6494dbec-17d9-4072-bfe2-79e639c44455)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/45cea8eb-24d0-40ce-b84e-bbae674cb954)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/cd0e5a2c-8cd0-4813-8eb4-fbdf82e76945)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/c0dad430-7646-4904-89a5-4a7cf86b8a0e)


# Step 7 : Making S3 bucket public via S3 bucket policy

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/448d50e3-8cfa-4cdb-8b7f-518130bd503c)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/9523d415-182d-4044-9392-9f0ecd34442a)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/2457b8de-4d8b-4d1b-9756-d5b9b94f94b3)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/8b3a2cb7-a326-4fd0-afb7-eda6b24b6bf1)


# Step 8 : Understanding images are served by S3

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/3e9c2ad2-1e43-43f0-9a0e-923ec0cf067b)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/8065aef6-f9f6-45f2-8b66-496941920a42)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/bb8fded1-5ca1-45f8-bd35-ffca8313f7ba)
