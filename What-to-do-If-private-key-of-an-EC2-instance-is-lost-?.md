In this tutorial we will understand the importance of keeping the private key safe and **how to manage to login to an EC2 instance for which private key is lost**. 

When an instance is created, key pairs has to be created / selected (from existing key pairs). A key pair contains a public key and private key. While a key pair is chosen for an instance, the public key of the key pair is loaded on to the EC2 instance and private key has to be loaded in to the SSH client of client machine from where the SSH access is requested.

Without private key, we can never login to an EC2 instance. Hence, it is highly important to keep the private key safe.  

At some situations when the private key is lost and we would need to login to the SSH of the EC2 instance. Amazon EC2 doesn't keep a copy of your private key, there is no way to recover a private key if you lose it. However, there can still be a way to connect to instances for which you've lost the private key. This tutorial helps you to recover private key and login to the running EC2 instance.


* Create New key pair
* AMI creation of the Instance with new key pair
* Launch new instance from the created AMI
* Login to the new instance with the new key pair
* Terminate the old instance for which private key is lost safely

I have an instance running an application for which I lost the private key (mykey.pem). Now, we will see how to gain access to the SSH of the EC2 instance without affecting the running application.


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/ad5b34a4-9cf2-4210-bb63-5f1710052643)


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/55308001-fee7-4a00-8c11-1fafdf8253f9)



# Step 1 : Create a New key pair

**EC2 console >> Key pairs >> Create key pair**


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/57dc8586-3b2f-4234-9277-48fc68f6993a)


**Name**  : newkey-mumbai

**Key pair type** : RSA

**private key file format** : .pem format or .ppk format depending on the SSH client

private key is available in 2 formats - .pem or .ppk - You might choose the one which your SSH client support.

Click on **Create key pair**


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/9bc64d7d-17a9-4d40-bad7-dc913431f3aa)



The private key file _newkey-mumbai.pem_ is downloaded to my local system. Copy it to a safe location


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/7da19149-91ff-407a-b34b-bc88ff1117f4)

AWS supports upto **5000 key pairs** creation in a region.


# Step 2 : AMI creation of the Instance with new key pair

EC2 console >> Instances >> Select the instance **webserver** >> Click on **Actions** >> **Images and templates** >> **Create Image**

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/38a039ea-19cc-4c07-b888-01571f9250da)



**Image Name** : webserver-ami

**Image description** : webserver-ami

No-reboot : **Keep it unchecked** as the recommended best practice. If you do not want the instance to be rebooted while taking the image, enable the checkbox

**Instance volumes** : Snapshot of the EBS volume of the running instance would be taken along with the AMI

Enable **Tag image and Snapshots together**

Click on **Create Image**


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/037ca186-f447-488a-8397-83e0ebddea30)

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/683cd149-26d6-409d-96cd-85e08fc5682f)


Created AMI can be seen from the EC2 console >> AMIs

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/8d6299fc-d7d4-425e-9495-656bac7a3628)



# Step 3 : Launch new instance from the created AMI


**EC2 console >> Instances >> Launch instances**

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/337182bf-82fb-4269-8757-d99a562c957f)


**Name** : webserver-new

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/c30f951c-5b9d-4d07-ac4c-86d0df2549dc)


**Application and OS images (AMI)** >> Select **My AMIs** >> Click **Owned by me** >> Select the **webserver-ami** that we have created from the running instance

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/6612416e-74c3-4765-bd97-eabb1001200a)


**Instance Type** : t2.micro (As per your requirement)

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/8a2c399e-3e13-4515-aa74-8a6814ea1c20)


**Key Pair** : Select the new key **newkey-mumbai** from the drop-down

When you load the key pair for the instance, public key is loaded into the instance for authentication at ~/.ssh/authorized_keys and the corresponding private key should be available in your local machine from where the SSH connection is made.


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/a2227af4-357e-492a-a991-ccacff6ad1e7)


Network settings >> **Select Existing security group** >> Select the appropriate security group
Click on **Launch instance**

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/6ac7218f-c4ab-4e9f-b407-b9b278e8718e)

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/f5b3dc08-be05-405d-9b09-100ae0832833)



# Step 4 : Login to the new instance with the new key pair


We can see the **new instance is launched and running**


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/7d21f075-609f-4a9e-a55d-bef714a10347)


Application is running as it was running in the old instance


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/98ef71ce-8198-483d-86be-40cd2e4bab5a)


Open your SSH client 

**Remote Host** : Copy the public of your instance

**User** : ec2-user

**Port** : 22

**Advanced SSH settings** >> Use **private key** >> Upload the private key from the local machine >> Connect


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/ffdacdc0-9d09-4a68-bf39-29578f585b2f)


SSH is connected successfully


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/97671060-37ef-4a89-9565-412920519e87)


# Step 5 : Terminate the old instance for which private key is lost safely

As we have the private key available to access the instance, we need to terminate the old instance to avoid unnecessary compute cost for the old instance.

EC2 console >> select the old instance **webserver** >> **Instance state** >> **Terminate Instance** >> **Terminate**


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/2f5f511c-35cc-4985-afdb-0a7a058b58ac)

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/ad5de076-bd4f-420b-b9a5-90c80a5b1909)


Old instance **webserver** is terminated successfully.

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/2060220e-455f-40f6-a522-9476a2e66911)


By this way, we have retrieved the private key of the instance without affecting the application. 

Ref URL (another way) : [here](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/TroubleshootingInstancesConnecting.html#replacing-lost-key-pair)

