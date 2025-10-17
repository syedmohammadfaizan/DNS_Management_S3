# My Portfolio Website Hosted on AWS S3

## Project Overview
This project demonstrates hosting a **static website** on **AWS S3** and connecting it to a **custom domain** using **Route 53**. It is a hands-on example of deploying a website on the cloud without managing servers.

## Tech Stack / Tools Used
- AWS S3 (Static Website Hosting)
- AWS Route 53 (DNS Management)
- HTML & CSS
- Custom Domain Name

## Features
- Static HTML/CSS website
- Hosted on AWS S3 (serverless)
- Custom domain linked via Route 53
- Highly available and scalable

## Architecture / Workflow
1. Create an S3 bucket and upload your `index.html` and `style.css`.  
2. Enable **Static Website Hosting** on the S3 bucket.  
3. Assign bucket permissions to allow public read access.  
4. Create a **Route 53 Hosted Zone** for your custom domain.  
5. Create **A (Alias) record** pointing your domain to S3 bucket endpoint.  
6. Access your website using your custom domain.

## Setup / Deployment Instructions
1. Login to AWS Console → S3 → Create a new bucket.  
2. Upload your website files (`index.html`, `style.css`).  
3. Enable static website hosting from **Properties → Static website hosting**.  
4. Update bucket policy to allow public read access:  
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "PublicReadGetObject",
         "Effect": "Allow",
         "Principal": "*",
         "Action": "s3:GetObject",
         "Resource": "arn:aws:s3:::your-bucket-name/*"
       }
     ]
   }

Linkedin Link: https://www.linkedin.com/posts/md-faizan-bb9998234_aws-cloudcomputing-s3-activity-7385081179429052416-b0sr?utm_source=share&utm_medium=member_desktop&rcm=ACoAADqFwb0B3mY-3tfXzS8MUobP_65azcolSNo