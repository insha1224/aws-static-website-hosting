# ☁️ AWS Static Website Hosting — S3 + CloudFront + IAM + CloudWatch

A complete AWS project demonstrating static website hosting using Amazon S3, content delivery via CloudFront, security with IAM, and monitoring with CloudWatch — all within the AWS Free Tier.

---

## 📌 Project Overview

This project shows how to deploy a secure, fast, and scalable static website on AWS without managing any servers. It covers 5 core AWS services that appear in the **AWS Cloud Practitioner** and **Solutions Architect Associate** exams.

---

## 🏗️ Architecture

```
User Browser
     │
     ▼
Amazon CloudFront (CDN + HTTPS)
     │
     ▼
Amazon S3 Bucket (Static Website)
     │
     ▼
IAM Policy (CloudFront-only access)
     │
     ▼
CloudWatch (Monitoring + Billing Alerts)
```

---

## 🛠️ AWS Services Used

| Service | Purpose |
|---------|---------|
| Amazon S3 | Store and host website files |
| Amazon CloudFront | CDN — fast global delivery + HTTPS |
| AWS IAM | Restrict S3 access to CloudFront only |
| AWS Certificate Manager (ACM) | Free SSL/TLS certificate for HTTPS |
| Amazon CloudWatch | Monitor traffic + set billing alerts |

---

## 📁 Project Structure

```
project2-aws-website/
├── website/
│   ├── index.html          # Main website page
│   └── error.html          # Custom 404 error page
├── policies/
│   ├── s3-bucket-policy.json       # S3 bucket policy
│   └── iam-cloudfront-policy.json  # IAM least-privilege policy
├── screenshots/            # Add your AWS console screenshots here
└── README.md
```

---

## 🚀 Step-by-Step Setup

### Step 1: Create S3 Bucket
1. Go to AWS Console → S3 → **Create Bucket**
2. Bucket name: `your-name-portfolio-site`
3. Region: `ap-south-1` (Mumbai — closest to India)
4. Uncheck **Block all public access**
5. Enable **Static website hosting** under Properties
6. Index document: `index.html`
7. Error document: `error.html`
8. Upload files from `/website/` folder

### Step 2: Apply Bucket Policy
- Go to S3 Bucket → **Permissions** → **Bucket Policy**
- Paste the contents of `policies/s3-bucket-policy.json`

### Step 3: Create CloudFront Distribution
1. Go to CloudFront → **Create Distribution**
2. Origin Domain: Select your S3 bucket
3. Viewer Protocol Policy: **Redirect HTTP to HTTPS**
4. Allowed HTTP Methods: **GET, HEAD**
5. Enable **Compress Objects Automatically**
6. Default Root Object: `index.html`
7. Click **Create Distribution** (takes 10–15 mins to deploy)

### Step 4: Set Up IAM Policy
- Go to IAM → Policies → **Create Policy**
- Paste contents of `policies/iam-cloudfront-policy.json`
- This restricts S3 access to CloudFront only (least privilege)

### Step 5: Set Up CloudWatch Billing Alert
1. Go to CloudWatch → **Alarms** → Create Alarm
2. Metric: **Billing → Total Estimated Charge**
3. Threshold: **Greater than $1**
4. Notification: Add your email via SNS
5. Alarm name: `FreeTierBillingAlert`

---

## 🔒 Security Best Practices Applied

- ✅ S3 bucket NOT directly public — only accessible via CloudFront
- ✅ HTTPS enforced via CloudFront + ACM certificate
- ✅ IAM least privilege — CloudFront gets minimum required permissions
- ✅ S3 versioning enabled — recover from accidental deletions
- ✅ Billing alerts configured — no surprise charges

---

## 💰 Cost

This entire project runs on the **AWS Free Tier**:
- S3: First 5GB free
- CloudFront: First 1TB transfer/month free
- CloudWatch: 10 alarms free
- ACM: Free for AWS services

**Estimated monthly cost: $0.00**

---

## 📸 Screenshots

> Add screenshots of your:
> - S3 bucket configuration
> - CloudFront distribution settings
> - CloudWatch billing alarm
> - Live website URL

---

## 🎓 What I Learned

- AWS S3 static website hosting and bucket policies
- CloudFront CDN setup and HTTPS configuration
- IAM roles and least-privilege security principles
- CloudWatch monitoring and billing alert setup
- AWS Free Tier management

---

## 🔗 Live Demo

> Add your CloudFront URL here once deployed:
> `https://xxxxxxxxxx.cloudfront.net`

---

## 👩‍💻 Author

**Insha Taj Shaikh**
📧 inshashaikh1210@gmail.com
🌍 Belagavi, Karnataka
🎓 Cloud Computing & DevOps Training — E&ICT Academy IIT Guwahati
