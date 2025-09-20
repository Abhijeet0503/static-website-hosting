Deployed a Static website using S3 Bucket

This is a demo project where I delpoyed a simple html file on AWS using their resources. I created a Bucket from scratch and then configure it to host my application. I tried to maintain security practices for hosting. A detailed explanation of the project is given below.


Resources used in this project:

Amazon S3 (Simple Storage Service):
Stores your website files (HTML, CSS, JavaScript).
Configured for Static Website Hosting.
Manages bucket policies and permissions to make content public.


IAM (Identity and Access Management):
You may use IAM to create policies or roles for accessing your S3 bucket securely.


Project Architecture:

<img width="436" height="165" alt="image" src="https://github.com/user-attachments/assets/496117ad-c740-42f3-ab7d-bd63762f1a61" />


Learning Outcomes:

- Understanding of Amazon S3 storage and static website hosting.
- Working with bucket policies and permissions.
- Basic AWS hosting workflow for static websites.


What I did:


In this project, I created a fully static website using HTML. I then set up an Amazon S3 bucket and uploaded all the website files to it. After that, I enabled static website hosting in the bucket properties and configured the bucket permissions using a policy to make the site publicly accessible. Finally, I deployed the website and verified that it was live and accessible via the S3 endpoint URL. Through this process, I gained hands-on experience with S3 storage, managing bucket policies, and deploying a basic static website on AWS.
