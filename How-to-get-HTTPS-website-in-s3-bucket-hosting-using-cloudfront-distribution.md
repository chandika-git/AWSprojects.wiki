In this tutorial, we will learn about how to create a static website hosting in S3 and how to make it secure with HTTPS using cloudfront distribution.

_S3 (Simple storage service)_ is an Object storage service of AWS in which files of any type (video, image, audio, pdfs, docs etc) can be stored but those files cannot edited or modified. Using **S3 bucket website hosting feature**, we can make a website live by uploading static assets(html, css, js files) of a website to a S3 bucket. However, S3 does not support SSL installation or importing of existing SSL via ACM (AWS Certificate Manager). 

In order to make the S3 bucket website secure with HTTPS, we will make use of another AWS service called **AWS CloudFront distribution**. 

_CloudFront_ is a Content Delivery Network service of AWS.  It retrieves data from Amazon S3 bucket and distributes it to multiple datacenter locations. It delivers the data through a network of data centers called edge locations. The nearest edge location is routed when the user requests for data, resulting in lowest latency, low network traffic, fast access to data, etc

Let's go through how to achieve this.

* Create a S3 bucket website hosting
* Making the website public
* Enabling website hosting on the bucket
* Route53 pointing of demo.chandika.tech to S3 website hosting endpoint
* Requesting certificate via ACM
* Load the SSL certificate on to the website using cloudfront distribution
* Route53 pointing to cloudfront distribution

I am taking the domain name "demo.chandika.tech" (Actually a subdomain) for demonstrating this blog.


# Step 1 : Create a S3 bucket website hosting

Creating a bucket through **S3 console >> Create bucket**

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/f42dcad1-e871-48f5-8d32-d40da38d5f44)

**Bucket name** : demo.chandika.tech 

**Note** : Bucket name should be the website name which you want to work in the internet. 

**AWS Region** : ap-south-1

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/d62eb30c-0747-4e5b-9a75-f02882606c2a)

Keep **ACL disabled**

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/4e90968d-11f2-4978-9340-2af97db5f156)

Untick/Disable **Block all public access**

Enable **I acknowledge that the current settings might result in this bucket and the objects within becoming public**

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/26a3aa2a-6895-4053-b75b-7dbaf230fb33)

**Bucket version** - Disable

**Tags** - Key : Name, Value : demo.chandika.tech

**Encryption key type** - default (Amazon S3 managed keys)

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/05ce5859-7d82-485b-9b25-1d9b0efc6c9e)

Click on **Create bucket**

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/36a907b9-b85d-4750-b959-e4f9503f53c1)

List of S3 buckets shown

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/9a24d21d-ba39-4f58-a78c-58bf596c2d90)

Click on the bucket demo.chandika.tech to upload files using **Upload** option

You may also drag and drop the files from your local machine to the S3 console

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/713cbf0f-9314-472a-ad5a-7a4dee6b596b)

Expand **Properties** >> You may choose the **storage class** under which the bucket and its objects to be stored and you will be billed depending on the storage class

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/2bdebdb2-ca6d-47de-89d3-c4549900db42)


Click **upload**


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/e56ffdef-cc3f-4e73-a553-2c55f09ea1e2)


Uploading in progress


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/f8e53285-c5bc-44fb-a253-5faf0e391380)


Upload completed


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/c58e00dc-76c1-4ea8-a771-ef84233bd176)


# Step 2 : Making the website public

Already while creating the bucket, we have disabled "Block all public access". So that the bucket and its objects can be made public. Now, we need to give all the public users privilege to access the files. This privilege will be given via a bucket policy.


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/e8931f1b-08b6-45a3-9837-7542dddc59ed)


**Amazon S3 >> Buckets >> demo.chandika.tech >> Edit bucket policy**


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/55b3b9ea-d5a6-4d43-9705-45a65b6d2fa6)


Click **Save changes** to save the bucket policy


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/402ada79-3e27-42dc-96af-3fbb346eb0e8)


# Step 3 : Enabling website hosting on the bucket

Go inside the **bucket page >> Properties Tab >> Static website hosting (Edit)**

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/6ecbdebb-69a7-41bc-b3de-97d9058b058a)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/e9b215f4-e6b3-468e-bb25-b222ca59c7c0)


**Static website hosting** >> Enable 

**Hosting type** : Host a static website

**Index document** : index.html

Click on **Save changes**

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/5ddf29ea-6dc9-4170-92f7-5ba35dfa5092)


Once hosting is enabled, you could see the **bucket website endpoint**.


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/671c8723-b655-4558-b817-22972fda197a)


And the S3 bucket website endpoint works fine in my browser


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/74c984d7-35f1-443a-a016-73f97c6fe520)





# Step 4 : Route53 pointing of demo.chandika.tech to S3 website hosting endpoint

Navigate to the Route 53 console in AWS

Click on **Hosted zone**

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/5ed614e2-3a96-4f3e-820f-f9a5eeb199e1)

Click on the domain name "chandika.tech"

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/4f37f563-52bf-4234-ae37-2c6835aa0e6f)

**Create Record **

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/82952790-410d-473d-835a-381c52a99a46)

**Record name** : demo

Enable **Alias**

**Route traffic to** : Alias to S3 website endpoint

**Choose Region** : ap-south-1 (Region of the S3 bucket)

**S3 endpoint** : Click on S3 bucket website endpoint (s3-website.ap-south-1.amazonaws.com(demo.chandika.tech))




![image](https://github.com/chandika-git/AWSprojects/assets/97661137/698c8cf0-325f-46e1-b8c2-c20870b32a81)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/ed654267-51e0-4e0e-8c99-7ff5c24eddc6)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/882588cb-ca74-42d3-a2c7-c0d8bd644788)

Click on **Create records**


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/98f4a98f-5b6a-4cc9-88ee-913dab3405a4)


So, the website http://demo.chandika.tech works well in the browser. 

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/1d96c16b-27ea-47dd-a543-601fafaffc5c)


To make the website work with https, we will need to import SSL certificate onto the bucket which is not possible in Amazon S3 bucket website hosting. Hence, we will see an indirect way to make the website work with HTTPS.


# Step 5 : Requesting certificate via ACM

Navigate to **us-east-1 region** in the AWS management console by clicking on the region name at the top right corner of the console.

Note : Requesting the certificate from any other region won't make the certificate available for importing in the cloudfront distribution.

Navigate to AWS Certificate Manager in the AWS management console.

Click on **Request** to request for a SSL certificate


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/a9205bd5-b5d7-4cb7-be76-c151f73c8b88)


**Certificate type** : Request a public certificate >> Next

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/a7cdc9c0-3860-4876-bd50-777a04bf88dc)


**Fully qualified domain name** : demo.chandika.tech

**Validation method** : DNS validation

Click **Request**

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/65b675d1-d121-47d0-ba98-c0c8535f7033)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/2c802348-266d-494e-ab9a-824629448896)


A certificate request is created with **pending status** - Click on **View certificate**


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/fc81f65a-c3e5-47aa-b3a6-d2f64c7d02e7)


You could see the status as **Pending validation**. The certificate would be provided only after the DNS validation succeeded

Click on **create records** in Route 53


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/767c552f-30f9-4cd2-baa9-b79c40e3e547)


Select the record **demo.chandika.tech** >> Click on **Create records**


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/7e781d6e-4cb4-4c98-9674-d4df07250e15)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/146edae0-e409-4eae-8666-f9b1ecbec757)

Refresh the certificate page to see the status of the certificate as **Issued**. The certificate is now ready to use.

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/fcee3a89-67f5-432a-bedc-ad7fca2d89cb)


# Step 6 : Load the SSL certificate on to the website using cloudfront distribution

Navigate to cloudfront in the AWS management console


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/ef692d1e-8bea-4d6c-b73b-f9046994f854)


Origin domain : Place the cursor on the box **Choose origin domain** >> You will get the list of S3 buckets >> Choose demo.chandika.tech bucket


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/431bddbe-ac23-4b87-9114-3147fe0dc5e7)


Click on **Use website endpoint**

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/6375004d-b0d1-41f8-9172-6c6c8e8976f2)

**Name** : This would be auto filled

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/ba85977e-bfe4-4bc0-8939-cd85d447f7a5)


Protocol : HTTP only, Port : 80

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/b6210534-cdf4-417f-9a02-7ed5c39cc094)


**Default cache behavior**

Select the **View protocol policy** as **Redirect HTTP to HTTPS**.

Leave the rest default

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/731c9b9f-f336-47d1-a5e7-36d0cd61393e)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/7e1a6965-d5e3-4cdf-aa2e-355449d8fb4c)

**Alternate domain name** : demo.chandika.tech

**Custom SSL certificate** : Import the certificate that we issued using AWS ACM

Choose **ACM certificates** >> demo.chandika.tech

Click on **Create distribution**

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/6ac3cf65-7f7b-470c-842f-1e35ffc2846e)

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/55a41632-9689-4b5a-a6af-b2f466831ee8)


The deployment of the cloudfront distribution would take few minutes of time.

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/96c17ffb-28fb-4130-b53a-894293ef208c)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/eb7fed45-fd41-4886-b2ba-14fcdbd424a6)


cloudfront distribution is deployed successfully.

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/24c81adb-c304-4e8a-804d-b697b351dab6)

While the cloudfront distribution, you might add A record of the domain demo.chandika.tech to cloudfront distribution's DNS. 


# Step 7 : Route53 pointing to cloudfront distribution


We already created an alias setup to point to the S3 bucket website endpoint. We will remove that record and point the domain to cloudfront distribution.

Navigate to the Route 53 console in AWS

Click on **Hosted zone**.


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/4d925d25-65b4-424c-8574-b59fd0abcbf9)

Click on the domain name **chandika.tech**

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/019bd451-dea8-43f3-950c-94fc0759ea2b)


Delete the existing A record which pointed to S3 bucket endpoint

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/907fc462-32cc-4187-80b3-b2d7251b9fca)

Click on **Create record**

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/e1efe1d1-1322-4729-bebe-a3d8dd61d1f9)

**Record name** : demo

Enable **Alias**

**Route traffic to** : Alias to CloudFront distribution

**Choose distribution** : demo.chandika.tech

Click **create records**

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/78e01643-9d63-4957-a9cd-38db25d813a6)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/a4133480-7d24-4b0c-b74a-ec58277d9bed)


Now, the website with **https://demo.chandika.tech** works fine. 

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/1d8cf4be-5ca1-4d95-9f6c-99e5f5d50eac)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/899b14b5-ba4b-450c-8e6b-f280a3b3730f)



Hope the blog is helpful ! See you soon in the next blog !!
