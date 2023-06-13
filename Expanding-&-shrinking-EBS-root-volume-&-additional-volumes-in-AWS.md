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




# 1. How to attach an additional EBS volume to the EC2 instance ?

# 2. How to increase the size of additional EBS volume in the EC2 instance ?

# 3. How to shrink the size of additional EBS volume in the EC2 instance ?

# 4. How to increase the size of root instance volume ?

# 5. How to shrink the size of root instance volume ?
