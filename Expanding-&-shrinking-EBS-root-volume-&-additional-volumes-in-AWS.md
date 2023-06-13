In this tutorial we will go through the steps involved in expanding or shrinking EBS volumes either it is root volume(instance store) or additional EBS volume. 

Amazon Elastic Block Store (Amazon EBS) is an easy-to-use, scalable, **high-performance block-storage service** designed for Amazon Elastic Compute Cloud (Amazon EC2).

EBS volumes are suitable for I/O intensive workloads, bigdata analytics engines, Running relational or NoSQL databases etc. 

# Amazon EBS volume types 

2 major categories of volume types offered that allow you to optimize storage performance and cost for a broad range of applications

## `SSD-backed storage`

Use case : Transactional workloads, such as databases, virtual desktops and boot volumes

**Provisioned IOPS SSD (io1 & io2)** - suitable for most demanding transactional applications including SAP HANA, Microsoft SQL Server and IBM DB2

**General purpose SSD (gp2 & gp3)** - balance price and performance for transactional applications, including virtual desktops, test and development environments, and interactive gaming applications

## `HDD-backed storage` 

Use case  : Throughput intensive workloads, such as MapReduce and log processing

**Throughput Optimized HDD (st1)** - suitable for frequently accessed, throughput intensive workloads
 
**Cold HDD (sc1)** - suitable for less frequently accessed data (lowest cost)

More information on properties/specifications of EBS volume types can be found [here](https://aws.amazon.com/ebs/volume-types/).

EBS volumes either it is instance store(root volume) or additional volume would need to be in the same availability zone as the instance is available.

# EBS root volume or Instance store

An instance store provides temporary block-level storage for your instance. This storage is located on disks that are physically attached to the host computer. Instance store is ideal for temporary storage of information that changes frequently, such as buffers, caches, scratch data, and other temporary content. 

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/a515d962-056d-4a55-8f10-1a821db0b4c1)


When an instance is launched, the image that is used to boot the instance is copied to the root volume. Any data on the instance store volumes persists as long as the instance is running, but this data is deleted when the instance is terminated.

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/d7c55d9a-6f8f-45f5-8c9a-e01820fdecdd)


# EBS additional volume

Amazon EBS volume can be used as root device for an instance. An Amazon EBS-backed instance can be stopped and later restarted without affecting data stored in the attached volumes. This EBS volume can be detached and attached to any other instance in the same availability zone.

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/35105b17-6d6e-4c27-af82-39284590689c)


We will answer the below questions one by one.

* How to attach an additional EBS volume to the EC2 instance ?

* How to increase the size of additional EBS volume in the EC2 instance ?

* How to shrink the size of additional EBS volume in the EC2 instance ?

* How to increase the size of root instance volume ?

* How to shrink the size of root instance volume ?


For this tutorial, I am launching an EC2 instance with t2.micro instance type which comes with 8GB root volume. We are going to upload a website template to the root volume.


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/405eeebb-5080-43c5-a6ae-f59cf751322d)

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/96c19cdd-bbbf-4a4a-a2fa-f21338c379ec)

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/b86d1c18-6954-48ae-a9e1-3ff962897c06)

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/1c8f8801-21f1-411f-a6f9-8c7593341a73)

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/f975978a-5a8f-4ab2-9888-f46e5c6b26af)

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/5d6f75dd-bfc5-47a0-98f6-d785c7692043)

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/dfdb9292-c5ef-4ea0-991c-6bb504a5cd71)

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/94fb2c51-6c61-4026-997d-565340a20814)

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/7fae7e94-dc8a-445d-b799-a286bfa22f3e)

Deploying application




# 1. How to attach an additional EBS volume (1GB) to the EC2 instance ?

## Create an additional volume

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/e86c20e3-4a3f-454f-afb0-dc1e09afb71f)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/ba707220-330e-4265-833d-7422a4ac0f6d)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/8a884bd9-e686-45cc-98be-802932ec8d59)

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/d3b3050d-9e5d-44e7-89d7-718bdd57f48a)

## Attach it to the instance

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/8e26357b-6ebe-4ea8-8791-00ff208b138f)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/6ca9ce08-4c67-4ebd-bbaa-69dbc6b32948)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/40e8f6bf-9f4c-4c5b-b98a-ef54e3dbaef6)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/adc75f41-6161-4285-b3c9-4648ae5b0bbf)


## Partition the volume

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/e08d1868-bb35-4e65-b5de-155fa1f85498)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/f35c9787-fc53-4067-b089-ba4b6385bacc)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/d7b1bab7-9b74-4853-8798-43f3a1915dc8)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/46880787-cfd2-4161-b966-7eed7a654bcf)



## Format the volume
## Add the volume entry to /etc/fstab 
## Mount the volume on apache doc root

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/5b300aa3-e1d4-44c2-a48b-021cfde6702d)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/5de3d60a-0d27-4257-8faf-86c787150986)


# 2. How to increase the size of additional EBS volume in the EC2 instance ?

# 3. How to shrink the size of additional EBS volume in the EC2 instance ?

# 4. How to increase the size of root instance volume ?

# 5. How to shrink the size of root instance volume ?
