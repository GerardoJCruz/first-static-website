\# 🛠️ Setup Guide – Static Website on S3



Follow these steps to deploy your own static website using AWS S3.



---



\## ✅ Prerequisites



\- AWS account (Free Tier works)

\- Basic knowledge of HTML

\- A project folder with your website files (e.g., `index.html`)



---



\## 🚀 Deployment Steps



\### 1. Create an S3 Bucket

\- Go to \[S3 in AWS Console](https://s3.console.aws.amazon.com/s3/)

\- Click \*\*Create bucket\*\*

\- Bucket name: must be globally unique (e.g., `mystaticwebsite-gjc-2025`)



\### 2. Update permissions to access the S3 publicly 

\- Uncheck \*\*Block all public access\*\*

\- Acknowledge the warning and create the bucket



---



\### 3. Enable Static Website Hosting

\- Go to the bucket > \*\*Properties\*\*

\- Scroll to \*\*Static website hosting\*\*

\- Select “Enable”

\- Choose “Host a static website”

\- Index document: `index.html`



---



\### 4. Upload Your Website Files

\- Go to \*\*Objects\*\* tab

\- Click \*\*Upload\*\* > Add `index.html`, image-example.jpg, etc.

\- After uploading, go to \*\*Permissions\*\* tab



\### 5. Update the policy 

\- Add a bucket policy to make it public (You can use the one shared in this project or AWS will show you one)



---



\### 6. Test the Website

\- Copy the \*\*Website endpoint\*\* URL (shown in the Static Hosting section)

\- Open it in your browser – your website is live!



---



\## ✅ Done!

You now have a public static website hosted entirely on Amazon S3.



