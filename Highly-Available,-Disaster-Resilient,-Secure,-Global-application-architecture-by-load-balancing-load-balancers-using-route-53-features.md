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

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/273c39e0-be04-4392-9f8e-1445197ac640)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/a4dcc9e9-d8ed-4f09-9fd3-721c9bc1ca58)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/84f662fa-3cf9-4d45-a698-5f1cd0bf75e2)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/e2dc6298-9bde-492e-b61b-74b4c3615850)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/c5eeb4fd-e70a-4f67-ab3c-ccf39c3cf127)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/853524a0-c136-45a6-96bd-66f7935b0b5d)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/2539c1ab-79dd-483c-a771-0da1dd113ba1)

### Instance 2 creation

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/61723a00-cacb-4990-ab7b-754749bd866c)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/1ce28917-2df8-4698-b4ca-ca0f4f691630)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/eb8f44c2-1340-4a29-a881-d45e3101c8eb)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/857da520-3df3-4e6f-9df4-83c08ef0b98d)



## 2. Creating Target group

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/834086ef-48ca-4bd8-9927-8a37158dabe4)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/7b788c93-0f5f-42cd-b3e7-cabfa76df02c)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/15d0cc17-10bb-4983-93fd-3a6c12fbf7c7)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/3a382b91-9673-4db3-82d7-99afc338775c)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/1b22f656-65bf-4d86-add5-e1bc462c40a4)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/fbccea1c-f474-46d3-ad3f-0d9f38a58e99)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/bf8f5968-4652-495a-84df-ad5a5d7ce7fe)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/4f0f327c-6a77-44c8-9d09-694c2bf6ec7a)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/3f54702c-b6ac-4e02-a2f6-962085c74091)




## 3. Request ACM certificate

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/b976ea8d-7f0e-48cc-9e64-025a20cdb71e)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/f6a4a41d-87c3-40bf-86cf-1bb27ec8e277)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/0bae0f49-7ee3-4847-9ebb-099c49fdca00)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/86760550-4439-4ce2-b702-e83c94ec14f4)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/fddb6cfd-2cb1-41c3-b67c-b666d55e7673)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/059b787b-20bf-4e86-967a-4ceb5ed84028)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/b8f1b1df-ed78-4798-989c-f3b3325e2e75)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/80e7eddb-ed2b-4623-a131-cd278ef4a33c)



## 4. Creating ALB


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/8dca3503-6d1b-4d71-a07d-bad587a93cde)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/952593cb-9b39-48c8-87d7-38c010eacb0e)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/54974c65-01f7-44db-9b01-54da0ea88b9b)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/fb5915d0-8664-4ac1-a3f1-dd24ed14d546)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/454bb8f1-e40c-42e7-9963-d31be1a15055)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/354a2fa8-f075-4347-9978-56360f727223)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/8915e186-3b0a-4519-86a3-6593030dbc58)

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/14ffc2b4-cfe5-4ef2-8037-74543001fd8d)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/76723b45-fa4f-4883-8294-ee7dbbef8194)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/cbb11887-c2d0-499a-8fe8-40dc84783d19)


## 5. Securing the ALB endpoint

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/d0432da1-ab48-4f44-b5ae-f89baa6d77df)

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/7a14273d-119b-49f8-8ff8-dba9024133a9)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/6fa4b357-776b-4bc9-b016-c1ccc24a09a3)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/3bf0ea38-eab8-4661-828f-4396f8bd2b55)


# Step 2 : Configuring ALB in N.Virginia region
## 1. Creating 2 Instances across multiple AZs in N.Virginia


## 2. Creating Target group
## 3. Creating ALB
## 4. Request ACM certificate
## 5. Securing the ALB endpoint

# Step 3 : Configuring weighted routing policy in route53











