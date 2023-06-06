In this tutorial, we will learn about how to create a static website hosting in S3 and how to make it secure with HTTPS using cloudfront distribution.

**S3 (Simple storage service)** is an Object storage service of AWS in which files of any type (video, image, audio, pdfs, docs etc) can be stored but those files cannot edited or modified. Using **S3 bucket website hosting feature**, we can make a website live by uploading static assets(html, css, js files) of a website to a S3 bucket. However, S3 does not support SSL installation or importing of existing SSL via ACM (AWS Certificate Manager). 

In order to make the S3 bucket website secure with HTTPS, we will make use of another AWS service called AWS CloudFront distribution. 

**CloudFront** is a Content Delivery Network service of AWS.  It retrieves data from Amazon S3 bucket and distributes it to multiple datacenter locations. It delivers the data through a network of data centers called edge locations. The nearest edge location is routed when the user requests for data, resulting in lowest latency, low network traffic, fast access to data, etc

Lets go through how to achieve this.

* Create a S3 bucket website hosting
* Making the website public
* Route53 pointing to S3
* Requesting certificate via ACM
* Load the SSL certificate on to the website using cloudfront distribution


# Step 1 : Create a S3 bucket website hosting


# Step 2 : Making the website public


# Step 3 : Route53 pointing to S3


# Step 4 : Requesting certificate via ACM


# Step 5 : Load the SSL certificate on to the website using cloudfront distribution




