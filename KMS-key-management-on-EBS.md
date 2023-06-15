In this tutorial, we will see how the below tasks are done.

* How to enable encryption on a EBS volume ?

* How to disable/remove encryption for an EBS volume ?

* How to change the paid KMS customer managed keys to free KMS keys ?


# Introduction about KMS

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

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/7e290a60-2d55-4ff9-83a1-080efee3dcc0)

NOTE : Amazon EBS supports only [symmetric KMS keys]. You cannot use an [asymmetric KMS key] to encrypt an Amazon EBS volume

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/16cc45f7-108f-4923-add5-ca0ab243667b)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/02953e0b-0698-4b5e-9ba5-13c061aecbc1)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/56d9b184-f583-40c0-b404-95ec5b1e6646)

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/92442942-9d72-4d58-a1fb-b90066c4c23a)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/19d8bcac-bc22-405e-ab6a-9cc30f09d539)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/3c9e2e80-255f-4b7c-ae76-205fb86c9b28)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/e8c98a52-737f-4daa-b551-3766854d7295)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/0731f21e-0d94-45f5-874e-c19d62ef3028)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/7be9366b-06a9-4533-bff5-09c90cec2cb3)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/1d7302dd-f8c9-453b-aec2-563cb871d4ea)


# How to enable encryption on a EBS volume using the CMK ?

Encryption can be enabled ONLY at the time of volume creation and EC2 instance creation.

## Encrypting root volume at the time of instance creation

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/0f6ee47d-9cf8-4997-ac90-c3e60fd32292)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/905413a6-d8c3-442d-88be-df52dac42fdc)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/8e372e73-fa2c-4d40-a415-63ba4bf4f4d0)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/1298b1da-3540-4f47-aff0-e40b8596495e)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/2eeee9a2-b46f-4372-bbf6-945550e2e31f)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/24c8f117-f39f-437a-8362-9f281e2cd181)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/93d4193f-c572-436e-99f4-6928474ee8dd)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/d254ac73-da83-4101-b77c-74154e629c9b)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/fa7aa15a-3c35-4e0c-b392-eea6f4ee9e66)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/b514f701-7f2c-4701-b26e-f3352b9dded9)


## Encrypting an additional EBS volume at the time of volume creation

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/5299f959-a1e1-42a7-bfe3-ca0f031d881e)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/692b319c-63c5-4cf3-b154-047b7b810778)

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

Create a new volume with AWS managed keys encryption enabled

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/4cbf4577-8927-4a6d-a50c-6af10a1bdb4c)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/98f03f6b-f779-442f-9ec4-c27a84a271e4)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/2f989e33-d834-42ae-bc32-e3979f5f96f4)

Attach volume to the instance

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/3e222b3b-1aed-4e8c-bb97-b26e8c39fb3b)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/1245f27f-76a9-4630-a738-8dea5de19b61)

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/f4b8b12d-859d-4d3e-a21b-e0fdc2fa1181)

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/5469aee0-e0b9-4605-ab42-acafbb67b3a6)

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/37426029-3bad-4550-a5de-c86dc3e294ea)

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/21a8bd1e-df97-4ba0-a998-e0d483ee5bdd)

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/cdf40e8b-5fe0-4209-8bf6-96bdb2033a07)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/2555225e-50d9-41f5-b96a-2742064b14d8)
