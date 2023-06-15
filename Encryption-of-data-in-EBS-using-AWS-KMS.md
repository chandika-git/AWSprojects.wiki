In this tutorial, we will see how the below tasks are done.

* How to enable encryption on a EBS volume ?

* How to disable/remove encryption for an EBS volume ?

* How to change the paid KMS customer managed keys to free KMS keys ?


# What is KMS ?

KMS is a key management service of AWS using which we can enable keys for encrypting the data at rest in the storage services provided by AWS such as EBS, EFS, S3, RDS databases etc.

KMS comes with 2 kind of keys :

* Customer Managed Keys (CMK) - paid
* AWS Managed Keys - free

Both the keys does the same work of encryption. Both create keys for encrypting the data at rest but Customer Managed Keys can be managed by the customer, can be enabled/disabled/deleted and CMK can be managed by IAM users with the appropriate policies assigned to the IAM user.

To encrypt and decrypt the data in the EBS volume,

* CMK must be active (enabled)
* IAM user must have the user privilege's

Now, we will see the use cases one by one.

# How to create KMS customer managed keys(CMK) ?


Navigate the **KMS console** in AWS console >> Click on **Customer managed keys** >> **Create key**


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/7e290a60-2d55-4ff9-83a1-080efee3dcc0)



**Key Type** : Symmetric

NOTE : Amazon EBS supports only [symmetric KMS keys]. You cannot use an [asymmetric KMS key] to encrypt an Amazon EBS volume


**Key usage** : Encrypt and decrypt


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/16cc45f7-108f-4923-add5-ca0ab243667b)


**Key material origin** - KMS(recommended)

If you have key material in hand, you can import the key using External **(Import key material)**


**Regionality** : Single Region key

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/02953e0b-0698-4b5e-9ba5-13c061aecbc1)


Under **Add labels** >> **Alias** as the key name. Eg : zomato/prod 

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/56d9b184-f583-40c0-b404-95ec5b1e6646)



**Define Key administrative permissions** >>  Select the IAM user to whom you want to provide Key administrator permission

Key administrator is the one who can administer the key like enable/disable the key.


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/92442942-9d72-4d58-a1fb-b90066c4c23a)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/19d8bcac-bc22-405e-ab6a-9cc30f09d539)


**Define key usage permission** >> Select the IAM user who can use the key for encrypting the resources


Review the configuration and click **Finish**

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/3c9e2e80-255f-4b7c-ae76-205fb86c9b28)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/e8c98a52-737f-4daa-b551-3766854d7295)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/0731f21e-0d94-45f5-874e-c19d62ef3028)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/7be9366b-06a9-4533-bff5-09c90cec2cb3)


The key **zomato/prod** would list in the KMS console.

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/1d7302dd-f8c9-453b-aec2-563cb871d4ea)




# How to enable encryption on a EBS volume using the CMK ?

Encryption can be enabled ONLY **at the time of volume creation and EC2 instance creation**. 

Let's see how to enable encryption for a root volume while the instance creation.


## Encrypting root volume at the time of instance creation

Navigate to the EC2 console >> Instances >> Launch instances

**Instance name** : webserver

**AMI** : Amazon Linux

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/0f6ee47d-9cf8-4997-ac90-c3e60fd32292)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/905413a6-d8c3-442d-88be-df52dac42fdc)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/8e372e73-fa2c-4d40-a415-63ba4bf4f4d0)


**Instance type** : t2.micro

**Key pair** : Select if you already have a key. Otherwise create  new kay pair

**Security group** : Select if you already have a security group. Otherwise create security group

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/1298b1da-3540-4f47-aff0-e40b8596495e)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/2eeee9a2-b46f-4372-bbf6-945550e2e31f)


Since we are going to enable encryption for the root volume, Click on **Configure storage** >> Click **Advanced**

Click on the **Expand** arrow near to Volume 1(AMI root) (8 GiB, EBS, General purpose SSD(gp3)). Now advanced configurations would come.

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/24c8f117-f39f-437a-8362-9f281e2cd181)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/93d4193f-c572-436e-99f4-6928474ee8dd)


Encrypted Dropdown >> Select **encrypted**

Select the KMS key **zomato/prod** from the dropdown. If you want to use amazon managed free key, select aws/ebs

**Launch instance**


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/d254ac73-da83-4101-b77c-74154e629c9b)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/fa7aa15a-3c35-4e0c-b392-eea6f4ee9e66)


Instance would be launched and running. The root volume is encrypted using the customer managed key.

The **storage section** of the instance shows the volume /dev/xvda is encrypted.


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/b514f701-7f2c-4701-b26e-f3352b9dded9)


## Encrypting an additional EBS volume at the time of volume creation


Here, we will see how to enable encryption for an additional EBS volume. 

Navigate to **EC2 console** >> **Volumes** >> **Create volume**


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/5299f959-a1e1-42a7-bfe3-ca0f031d881e)


**Volume type** : General purpose SSD (gp2)

Each volume type is suitable for different workloads. Please choose a correct one according to your requirement

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/692b319c-63c5-4cf3-b154-047b7b810778)


Availability zone >> Select the availability zone in which the instance is created. EBS volumes must be present in the same availability zone

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/af48711d-d72e-41b6-80e0-eefd3086161a)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/ef08b752-f254-4c1b-98cc-950599781566)

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/46cdcab4-fb21-4368-9e37-7ed592400906)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/a9707654-5893-4d91-8a06-9cf4f879f76c)



# How to disable/remove encryption for an EBS volume ?

Once encryption is enabled during the creation of the EBS volume, it is not possible to disable/remove the encryption. Every resource that is created from the encrypted volume would be an encrypted one. 

For eg, we created docroot-1g EBS volume with encryption. If we create a snapshot of docroot-1g, the snapshot also would be an encrypted one and any volume that is created from the snapshot is an encrypted volume. Encrypted data cannot be decrypted without the encryption keys.

But, it is possible to copy the plain text data from the encrypted volume to unencrypted volume once it is attached to an instance. Lets how to do this.

Create a plain volume  with encryption disabled

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/b116ec0f-0e55-42af-b344-72c5bdd1d7d7)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/d49ad85d-a5d4-4534-972a-8c24964a0a0f)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/eab3cd2b-2de1-4ce1-a9b0-1c9c30e8c740)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/c432c4ee-4b6a-4135-999b-eadc2cce10de)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/59a3188d-ef97-49ef-a57f-a1b7fb5d88d6)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/6bb272b9-12ec-4dc6-ae68-bd68e79d4fc8)

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/bfefd84c-8539-4f19-ba7c-ec64b90a69f5)

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/a15a996c-d9d0-410c-b7ed-adb90f5cc6eb)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/93e8692e-598c-4304-b548-068b7d09a4f7)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/fc3e8a85-cdc7-4b05-a568-707986fb52e3)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/fc73e6cc-de04-4d77-a84f-19100c4f37a1)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/c1dfeaf5-2b6d-4fde-b414-4c8a86c9eb13)


# How to change the paid KMS customer managed keys to free KMS keys ?


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/78932756-ffc5-490b-ac74-73ccdadcf478)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/846c7855-6194-4a98-b4d0-7907b4d34197)

Snapshot of the CMK encrypted volume

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/49732846-78e7-4ef3-a853-33d918100025)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/f3a6d8a5-3316-4c75-b1ff-8ed98780f60e)

Create a new volume with AWS managed keys encryption enabled from the snapshot 

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/aefa9345-daa5-4824-97da-0a41d46af570)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/72af2f3c-50cc-4e99-8726-e4d6f484309b)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/16ea215b-edb4-4caa-a6b0-da4985b34776)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/659f10a6-64e0-4ab2-8490-09d5656570de)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/de710bd0-24d4-4a75-ac04-22258258ccf6)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/fe3aa908-c1ee-4745-81e6-40c496720509)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/ec733b7b-216a-4f25-9332-b9dc1440e7f0)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/b476279e-d3ae-4ce5-b542-38609b3756f0)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/2a7e36d4-0154-4e97-b61b-2fdbb10ee4cb)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/ff056270-effa-44ad-a539-245aafb58cdc)

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/384ce485-6c7a-43d1-a211-ec683018080c)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/91892f87-58dd-4855-b144-ee677dfb1a8b)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/b5ed480f-7d42-4fd9-a4a5-0df9c7b8b5c8)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/f86d72a6-a79d-4f81-b4df-ec323530907c)


