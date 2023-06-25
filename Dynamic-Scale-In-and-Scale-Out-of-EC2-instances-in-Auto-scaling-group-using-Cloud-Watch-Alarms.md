*  Creation of Launch Template

*  Creation of Auto Scaling Group with No scaling policies

*  Creation of Cloud Watch Alarm (Load_Spike_Alarm) to Scale-Out and SNS alert when load spike

*  Creation of Cloud Watch Alarm (Load_Normal_Alarm) to Scale-In and SNS alert when load is normal

*  Add a Dynamic Scaling Policy (Scale-in-policy) to ASG when Load_Spike_Alarm rise

*  Add another Dynamic Scaling Policy (Scale-out-policy) to ASG when Load_Normal_Alarm rise

*  Understanding how ASG's dynamic scaling add instances as per the load of the ASG







# Step 1 : Creation of Launch Template

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/86841e5e-02d1-4226-8b71-8591618e70e4)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/6ee7028c-6ce7-4e9b-b94f-660f4ad8f600)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/b12818db-7a7e-4d9a-9a5c-a90fdaaed6d0)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/a151bdb1-cff1-40cc-911b-a74fc4711245)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/11f8c333-d4c8-4273-9486-788c787b27f0)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/e6db9cc9-3d8e-41b5-ae69-be8607fc770c)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/1a99bfe0-a506-4bdd-8133-bb8d9e617113)


# Step 2 : Creation of Auto Scaling Group with No scaling policies


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/b5f2c567-ee43-4ce3-a9a4-f9150b73c046)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/5b798eed-f198-4c37-973c-04f3ab46ccfe)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/725481d2-5ae2-4cdf-b638-fdc01ab8eb8f)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/57fa479a-c18f-427a-93bf-fc4a6ec68c99)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/e42437ba-9d38-4741-94ea-c65310dc4ed2)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/53db479e-d26b-4b62-aebc-845c49e59ec9)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/bed5143d-007b-4c81-806b-b406fe4c7b06)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/02da8925-f5dd-4c93-8717-d785e4e56f48)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/93a5c6b1-e433-4ffb-8ebe-ea6a9ef9b403)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/e5f564dd-02f4-4049-8b3b-c891c8a3f151)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/434a451c-0fd4-48c7-b297-a810008f4056)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/be66e668-98fe-40f2-8865-6ea5606da2e5)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/0ac73b6f-c6ea-460b-a99f-bb38ddb52de8)


# Step 3 : Creation of Cloud Watch Alarm (Load_Spike_Alarm) to Scale-Out and SNS alert when load spike


![image](https://github.com/chandika-git/AWSprojects/assets/97661137/b63e1533-3307-4b5e-a32d-fbaf4f9c8ade)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/69fcd6a1-8390-4e7d-b7f6-5379e03c496f)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/fc85e925-5a63-47a4-b6fc-964390b6f82e)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/0811f42d-54d3-4b05-98d6-71e726b964b1)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/fb0c146d-e45e-45c9-bd36-2fa6d0abb13d)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/59ae1de5-e7a0-48d8-831c-a75eca2ec0b2)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/07d9e9f3-b8e3-45ef-8349-468db652344a)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/d1a57bbe-9b0c-430d-b6ff-afb6618751dd)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/0d0d538a-fd9e-452e-9a38-d748b87e290b)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/d6134d3a-5b8f-4e48-8a98-d1c7650d685e)

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/47b1a1d5-7587-4ebf-b2bc-09fb689ae84f)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/1748ea98-324c-45de-a78d-d2e61d75b3a7)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/7bb33895-0859-4584-9729-4414b04f0e24)


# Step 4 : Creation of Cloud Watch Alarm (Load_Normal_Alarm) to Scale-In and SNS alert when load is normal

![image](https://github.com/chandika-git/AWSprojects/assets/97661137/b63e1533-3307-4b5e-a32d-fbaf4f9c8ade)
![image](https://github.com/chandika-git/AWSprojects/assets/97661137/69fcd6a1-8390-4e7d-b7f6-5379e03c496f)

# Step 5 : Add a Dynamic Scaling Policy (Scale-in-policy) to ASG when Load_Spike_Alarm rise

# Step 6 : Add another Dynamic Scaling Policy (Scale-out-policy) to ASG when Load_Normal_Alarm rise

# Step 7 : Understanding how ASG's dynamic scaling add instances as per the load of the ASG

