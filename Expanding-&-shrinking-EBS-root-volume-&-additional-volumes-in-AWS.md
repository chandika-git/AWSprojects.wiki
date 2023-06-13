In this tutorial we will go through the steps involved in expanding or shrinking EBS volumes either it is root volume(instance store) or additional EBS volume. 

Amazon Elastic Block Store (Amazon EBS) is an easy-to-use, scalable, **high-performance block-storage service** designed for Amazon Elastic Compute Cloud (Amazon EC2).

EBS volumes are suitable for I/O intensive workloads, bigdata analytics engines, Running relational or NoSQL databases etc. 

# Amazon EBS volume types 

2 major categories of volume types offered that allow you to optimize storage performance and cost for a broad range of applications

## `SSD-backed EBS storage`

Use case : Transactional workloads, such as databases, virtual desktops and boot volumes

**Provisioned IOPS SSD (io1 & io2)** - suitable for most demanding transactional applications including SAP HANA, Microsoft SQL Server and IBM DB2

**General purpose SSD (gp2 & gp3)** - balance price and performance for transactional applications, including virtual desktops, test and development environments, and interactive gaming applications

## `HDD-backed EBS storage` 

Use case  : Throughput intensive workloads, such as MapReduce and log processing

**Throughput Optimized HDD (st1)** - suitable for frequently accessed, throughput intensive workloads
 
**Cold HDD (sc1)** - suitable for less frequently accessed data (lowest cost)

More information on properties/specifications of EBS volume types can be found [here](https://aws.amazon.com/ebs/volume-types/).

EBS volumes either it is instance store(root volume) or additional volume would need to be in the same availability zone as the instance is available.

## EBS root volume or Instance store

An instance store provides temporary block-level storage for your instance. This storage is located on disks that are physically attached to the host computer. Instance store is ideal for temporary storage of information that changes frequently, such as buffers, caches, scratch data, and other temporary content. 

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/a515d962-056d-4a55-8f10-1a821db0b4c1)


When an instance is launched, the image that is used to boot the instance is copied to the root volume. Any data on the instance store volumes persists as long as the instance is running, but this data is deleted when the instance is terminated.


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/d7c55d9a-6f8f-45f5-8c9a-e01820fdecdd)


## EBS additional volume

Amazon EBS volume can be used as root device for an instance. An Amazon EBS-backed instance can be stopped and later restarted without affecting data stored in the attached volumes. This EBS volume can be detached and attached to any other instance in the same availability zone.

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/35105b17-6d6e-4c27-af82-39284590689c)



We will answer the below questions one by one.


* How to attach an additional EBS volume to the EC2 instance ?

* How to increase the size of additional EBS volume in the EC2 instance ?

* How to shrink the size of additional EBS volume in the EC2 instance ?

* How to increase the size of root instance volume ?

* How to shrink the size of root instance volume ?



For this tutorial, I am launching an EC2 instance with t2.micro instance type which comes with 8GB root volume.


EC2 console >> **Launch Instance**



![image](https://github.com/chandika-git/AWSprojects/assets/97661137/405eeebb-5080-43c5-a6ae-f59cf751322d)


**AMI** : Amazon Linux



![image](https://github.com/chandika-git/AWSprojects/assets/97661137/96c19cdd-bbbf-4a4a-a2fa-f21338c379ec)


**Instance type** : t2.micro


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/b86d1c18-6954-48ae-a9e1-3ff962897c06)



**Keypair** : Choose existing key pair if you have. Otherwise create new key pair


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/1c8f8801-21f1-411f-a6f9-8c7593341a73)



**Network settings** >> Edit >> Select the subnet/AZ in which the instance has to be created



![image](https://github.com/chandika-git/AWSprojects/assets/97661137/f975978a-5a8f-4ab2-9888-f46e5c6b26af)


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/5d6f75dd-bfc5-47a0-98f6-d785c7692043)


**Security group** : Select existing security group. Otherwise create new security group


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/dfdb9292-c5ef-4ea0-991c-6bb504a5cd71)



**Configure storage**  : 8GB root volume added by default as per the instance type


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/94fb2c51-6c61-4026-997d-565340a20814)


**User data** : To pre initialize commands at the boot time


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/7fae7e94-dc8a-445d-b799-a286bfa22f3e)





# 1. How to attach an additional EBS volume (1GB) to the EC2 instance ?

## Create an additional volume

**EC2 console >> Volumes >> Create volume**

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/e86c20e3-4a3f-454f-afb0-dc1e09afb71f)


**Volume type** : General purpose SSD (gp2) [Please select the volume type as per your workload requirement]

**Size** : 1 GB

**Availability Zone** : AZ has to be the same as the instance's availability zone


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/ba707220-330e-4265-833d-7422a4ac0f6d)


Tags 

**Key : Name ; Value : webserver-docroot**

**Create volume**

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/8a884bd9-e686-45cc-98be-802932ec8d59)


The new volume **webserver-docroot** is created and available in the volumes list


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/d3b3050d-9e5d-44e7-89d7-718bdd57f48a)


## Attach it to the instance

**EC2 console** >> **Volumes** >> Select the volume **webserver-docroot** that we have created now >> **Actions** >> **Attach volume**

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/8e26357b-6ebe-4ea8-8791-00ff208b138f)


Select the **Instance** from the dropdown to which the created volume to be attached 

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/6ca9ce08-4c67-4ebd-bbaa-69dbc6b32948)


Device name is auto populated **/dev/sdf**

Click on **Attach volume**

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/40e8f6bf-9f4c-4c5b-b98a-ef54e3dbaef6)


The volume is attached to the instance and it is listed in the instance's storage column as shown in the screenshot 

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/adc75f41-6161-4285-b3c9-4648ae5b0bbf)



## Partition the volume


`lsblk` shows the list of disk volumes attached to the instance


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/e08d1868-bb35-4e65-b5de-155fa1f85498)


Partition the disk using `fdisk /dev/xvdf`

By default, one partition is created out of the disk volume /dev/xvdf. It is shown as partition /dev/xvdf1 in `lsblk`


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/f35c9787-fc53-4067-b089-ba4b6385bacc)



## Format the volume

EBS volume is formatted in ext4 using `mkfs -t ext4 /dev/xvdf1`

`lsblk -f` shows the file system type of all the file systems available


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/d7b1bab7-9b74-4853-8798-43f3a1915dc8)


## Add the volume entry to /etc/fstab  & Mount the volume


Add the new file system volume on mount point (/var/www/html/) in /etc/fstab file  so that during the next boot, the additional disk would be automatically mounted.

`mount -a` command mount all the file systems available in /etc/fstab file


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/46880787-cfd2-4161-b966-7eed7a654bcf)


Now, the apache document root is mounted on the newly created additional EBS volume.


## Deploy website template to document root /var/www/html/


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/5b300aa3-e1d4-44c2-a48b-021cfde6702d)


The public DNS of the instance works fine as shown in the screenshot


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/5de3d60a-0d27-4257-8faf-86c787150986)


# 2. How to increase the size of additional EBS volume in the EC2 instance ?

## Increase volume size in AWS console


In this example, we will show how to increase the size of the volume from 1GB to 2GB. 

**EC2 console >> Volumes** >> Select the volume **webserver-docroot** which need to be increased in size >> **Actions** >> **Modify volume**


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/d8cee38d-a5b3-40f9-94bc-8396aca74b02)


**Size** : 2GB

Click **Modify**


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/a762447a-dd09-436d-b397-5f08e99d910b)

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/8924731d-e9be-4508-9d2c-2fbefc852b73)


## Increase the file system size in the server 


The increased volume has to be grown to increase the file system size. Otherwise, even though we have increased the size of the volume with the provider, we cannot utilize it in the server unless we expand the file system.


`growpart /dev/xvdf 1` is used to increase the partition size

`resize2fs /dev/xvdf1` is used to increase the file system size

`lsblk & df -h` shows the increased size now.


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/d7f91582-a999-406f-9da8-5062b26bd835)


# 3. How to increase the size of root instance volume ?


At times, when the root volume size is needed to be increased from 8GB to 10Gb, we need to request the size increase from the provider thru AWS console by modifying the root volume. Once increased in the console, we need to increase the partition and file system size to effectively make use of the increased blocks.


Confirm / Note down the **root volume Id** of the instance in the EC2 instance page


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/6c6c828c-4782-482f-8582-efb7d088da9c)


**EC2 console >> Volumes** >> Select the **root volume Id**  which need to be increased in size >> **Actions** >> **Modify volume**


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/c357bed7-1d6a-45ef-99a6-ef27832e3a9f)


**Size** : 10GB


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/f09a5a94-4b3c-41b7-9642-97b6bac65c67)


Click **Modify**


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/0126efe8-64c8-409d-aa40-55ac476dec56)



As shown in the screenshot, /dev/xvda shows 10GB but the partition /dev/xvda1 still shows 8GB. 

The usable space is the file system space. Hence we need to increase the partition size and file system size.

`growpart /dev/xvda 1` is used to increase the partition size


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/4fecd418-7ce4-45c0-8869-eff54bd613b9)



`lsblk -f` command is used to identify the file system type of the disk volume.  Since the root volume is of xfs type, we need to use `xfs growfs -d /`. It is used to increase the file system size

`lsblk & df -h` shows the increased size (10GB) now.



![image](https://github.com/chandika-git/AWSprojects/assets/97661137/ddb32977-5b26-47a3-876b-5e8400e541bf)


# 4. How to shrink the size of additional EBS volume in the EC2 instance ?

There is no direct way to shrink/reduce the EBS volume size from 2GB to 1GB. However, it can be done by following the following way.


## Create another EBs volume of 1GB size 


**EC2 console >> Volumes >> Create volume**


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/0fde5a29-9798-4b7c-b1de-0f2c4ae3005e)


**Volume type** : General purpose SSD (gp2)

**Size** : 1 GB

**Availability Zone** : AZ has to be the same as the instance's availability zone


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/fcd0c9d7-4344-468b-82cc-8fbce3b26d6f)


Tags 

**Key : Name ; Value : docroot-1gb**

**Create volume**


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/4974a355-22e9-4c57-8e2b-576ac8af8cbf)


## Attach it to the instance


The new volume **docroot-1gb** is created and available in the volumes list


EC2 console >> Volumes >> Select the volume **docroot-1gb** that we have created now >> Actions >> Attach volume


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/8277e05e-eb86-4b25-a340-af02abb7d988)


Select the **Instance** from the dropdown to which the created volume to be attached 

Device name is auto populated **/dev/sdg**

Click on **Attach volume**


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/c4fc5081-4ed3-4499-9adf-bffffe021b27)


## Partition the volume


`lsblk` shows the list of disk volumes attached to the instance. /dev/xvdg is listed there

Partition the disk using `fdisk /dev/xvdg`

By default, one partition is created out of the disk volume /dev/xvdg. It is shown as partition /dev/xvdg1 in `lsblk`


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/1b9dfe7e-12a2-4fec-a23a-0056bcf8474d)


## Format the volume


New 1GB EBS volume is formatted in ext4 using `mkfs -t ext4 /dev/xvdg1`

`lsblk -f` shows the file system type of all the file systems available


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/31db3bb6-dcdf-4dc7-ae30-d0d9955d53e4)


## Mount it on the temporary mount point (/mnt)


`mount /dev/xvdg1 /mnt` is used to mount the partition /dev/xvdg1 on /mnt


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/04674770-a1a8-42d2-ab4f-ee10860856d1)


## Copy the document root files (2GB volume which was mounted on /var/www/html/) to the new temporary mount point


After copying using cp command from 2GB volume which was mounted on /var/www/html/ to the newly created 1GB volume


**unmount the temporary mount point and unmount the /var/www/html mount point**.

Before unmounting apache doc root (/var/www/html), you are advised to stop apache and then do it.


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/9a3af3b0-8e09-4784-a446-cf2d8a4ca097)

Edit the /etc/fstab file to change the disk volume of /var/www/html mount point from /dev/xvdf1 (2GB) to  /dev/xvdg1 (1GB).



![image](https://github.com/chandika-git/AWSprojects/assets/97661137/0df66bf7-da1b-4ab5-8b0e-0b6b31c20123)


`mount -a` mount all the entries mentioned in /etc/fstab


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/5f05dc6c-c53f-4e8f-a76c-545c110dc9a6)


## Detach and delete the 2GB volume


EC2 console >> Volumes >> Select the 2GB volume >> Actions >> detach volume >> Detach

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/0ef84e78-2c01-49b7-83dc-a33ee9e67ca8)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/19559ace-c527-41fa-ae31-95ceef68aa78)


It takes few seconds time to complete the detach process

EC2 console >> Volumes >> Select the 2GB volume >> Actions >> Delete volume >> Delete


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/30fe0904-1a67-4969-93f8-c12116dd442e)

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/5155c888-63c4-4406-94b1-f326278e36c9)



# 5. How to shrink the size of root instance volume ?

It is not possible to **reduce/decrease the size of root volume/instance**. Please refer the screenshots :

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/563cc123-f336-4aef-b956-764add5e625a)


See you in the next post !