
# Website Delivery with CloudFront



![Image](http://nextwork.ai/lively_blue_beautiful_jellyfish/uploads/aws-networks-cloudfront_1dddddwe)

---

## Introducing Today's Project!

In this project, I will create a storage space in S3 for my website's files.
Set up CloudFront to distribute my website globally.
Manage permissions for both S3 and CloudFront.
Compare different methods for hosting my website and analyze their performance.

### Tools and concepts

Services I used were Amazon S3 and Amazon CloudFront. Key concepts I learnt include content delivery network (CDN), caching content at edge locations closer to users for faster delivery, Origin Access Control (OAC) for keeping S3 private, default root objects, bucket policies, and Block Public Access settings


## Set Up S3 and Website Files

I started the project by creating an S3 bucket to store my website's files. I can't use CloudFront for this task because Cloud front is a content delivery network solution, not a storage solution. It hosts content that is stored in the S3 bucket.

The three files that make up my website are index.html, style.css and script.js.


![Image](http://nextwork.ai/lively_blue_beautiful_jellyfish/uploads/aws-networks-cloudfront_qgo7wcd3)

---

## Exploring Amazon CloudFront

Amazon CloudFront is a content delivery network, which means it speeds up the distribution ofstatic and dynamic web content. Businesses and developers use CloudFront because it caches the website content in multiple servers around the world,

To use Amazon CloudFront, I set up distributions, which are a set of instructions that tells CloudFront how to deliver your content. I set up a distribution for my website. The origin is my s3 bucket where my website's files are stored.

I set up CloudFront with my S3 bucket as origin, default settings, and Default Root Object set to index.html. This means visiting the root URL automatically loads index.html, giving proper homepage behavior instead of an error or exposed file listing

![Image](http://nextwork.ai/lively_blue_beautiful_jellyfish/uploads/aws-networks-cloudfront_qgo7wcdt)

---

## Handling Access Issues

When I tried visiting my distributed website, I ran into an access denied error because I forgot to give CloudFront explicit permission to access the files in my S3 bucket.

My distribution's origin access settings were set to public. This caused the access denied error because I still need to set my objects in my S3 bucket to PUBLIC for everyone to access them.

To resolve the error, I set up origin access control (OAC). OAC is a user for CloudFront that lets you keep your S3 bucket and objects not publicly accessible, while still making sure they can be accessed through CloudFront.

![Image](http://nextwork.ai/lively_blue_beautiful_jellyfish/uploads/aws-networks-cloudfront_egrhntyu)

---

## Updating S3 Permissions

Once I set up my OAC, I still needed to update my bucket policy because OAC's role is that it makes sure only CloudFront can access the files stored in the S3 bucket. For this restricted access to be effective, the S3 bucket's policy still needs to explicitly grant the OAC permission to the bucket's contents.

Creating an OAC automatically gives me a policy I could copy, which allows CloudFront to access my S3 bucket

![Image](http://nextwork.ai/lively_blue_beautiful_jellyfish/uploads/aws-networks-cloudfront_eg98ntyu)

---

## S3 vs CloudFront for Hosting

Now I'm comparing S3 vs CloudFront website hosting. I initially had an error with static website hosting 403 Forbidden

I tried resolving this by unchecking the Block all public access setting. I still ran into an error because I still need a bucket policy to explicitly grant permissions

I could finally see my S3 hosted website when I added permissions by changing the bucket's policy 
 {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::3-tier-ishak/*"
        }

Compared to CloudFront, using S3 meant relying on bucket policies and public access settings, which risked exposing files directly if misconfigured. I preferred CloudFront's OAC setup since it keeps the S3 bucket fully private, only allowing access through CloudFront, giving tighter, centralized security control.

---

## S3 vs CloudFront Load Times

The load times for the CloudFront site were faster than the S3 site because CloudFront's CDN caches content closer to users globally, while S3 static website hosting serves files directly from a single region.

A business would prefer CloudFront when they need global low-latency delivery, HTTPS with custom domains, and a private S3 origin secured via OAC. S3 static website hosting alone might suffice for simple, low-traffic, single-region sites where public bucket access and no SSL/custom domain are acceptable trade-offs

![Image](http://nextwork.ai/lively_blue_beautiful_jellyfish/uploads/aws-networks-cloudfront_12verpuh)

---

---
