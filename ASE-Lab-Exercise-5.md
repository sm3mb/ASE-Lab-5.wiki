To create a AWS Cloud Account and  to host a static website.
Created a AWS Cloud Account.

Static site url : https://testbucketase5.s3.us-east-2.amazonaws.com/index.html

Youtube Link : https://youtu.be/FUNDhFa9JCg

AWS :
*	Amazon Web Services is leading Cloud Provider by Amazon.
*	AWS provides many services for storage, computational servers.
*	AWS is highly available and scalable with low latency.
*	There are 3 types of services
*	IaaS - Infrastructure as a Service
*	PaaS - Platform as a Service
*	SaaS – Software as a Service
S3 :
*	S3 is Simple Storage Service.
*	S3 offers a object storage through a web service.
*	In S3 we need to create the buckets where we can store the objects.
*	We can customize the bucket permissions on who can access the storage objects.
*	Bucket Policies can be written to make the bucket public.
*	Below is the bucket policy that I have used to make the static site as Public.

{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AddPerm",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::testbucketase5/*"
        }
    ]
}

Steps to Host Static Site :

*	Login to your AWS Account
*	Open the S3 service which is under storage
*	Create a bucket
*	When creating the bucket we need to give the unique bucket name and need to turn off all the public access blockers.
*	Upload the static website files into that bucket
*	Declare the bucket policy to make it accessible to public.
*	In Bucket under the Properties tab there is static site hosting 
*	In that static site hosting we can give the index file for the website.

Screenshots

![](https://github.com/sm3mb/ASE-Lab-5/blob/master/screenshots/bucket%20policy.png)
The above shows the bucket policy 

![](https://github.com/sm3mb/ASE-Lab-5/blob/master/screenshots/off%20public%20blocks.png)
The above shows the Off the public blocks

![](https://github.com/sm3mb/ASE-Lab-5/blob/master/screenshots/public%20access.png)
The above shows the bucket with access as public

![](https://github.com/sm3mb/ASE-Lab-5/blob/master/screenshots/files%20in%20bucket.png)
The above shows the files in the bucket

![](https://github.com/sm3mb/ASE-Lab-5/blob/master/screenshots/website%20hosting.png)
The above shows the static web hosting in the bucket

![](https://github.com/sm3mb/ASE-Lab-5/blob/master/screenshots/static%20site.png)
The above is the static site deployed in s3 bucket


