AWS Static Website Hosting Using Amazon S3 and CloudFront

1. Project Overview

This project focuses on hosting a static website using Amazon Web Services (AWS).

It includes HTML website files and AWS configuration examples to understand static website hosting, content delivery, access management, and cloud infrastructure.

Project Category: Cloud Computing / AWS

Platform: Amazon Web Services (AWS)

Repository: GitHub

---

2. Project Objectives

- Understand static website hosting on AWS.
- Learn how Amazon S3 stores website files.
- Understand content delivery using CloudFront.
- Explore IAM permissions and access control.
- Learn basic cloud monitoring concepts.
- Understand AWS security configurations.

---

3. AWS Services Used

AWS Service| Purpose
Amazon S3| Stores static website files
Amazon CloudFront| Content delivery network
AWS IAM| Identity and access management
Amazon CloudWatch| Monitoring and alerts
AWS Certificate Manager (ACM)| SSL/TLS certificate management

---

4. Project Architecture

The proposed architecture follows this flow:

       User / Browser
             |
             v
       CloudFront
        (CDN)
             |
             v
       Amazon S3
      (Website Files)

    IAM - Access Control
    CloudWatch - Monitoring
    ACM - SSL/TLS Certificates

---

5. Repository Structure

aws-static-website-hosting/
│
├── README.md
├── index.html
├── error.html
├── s3-bucket-policy.json
└── iam-cloudfront-policy.json

File Description

- "index.html" – Main website page.
- "error.html" – Custom error page.
- "s3-bucket-policy.json" – Example S3 bucket access policy.
- "iam-cloudfront-policy.json" – IAM and CloudFront policy configuration example.
- "README.md" – Project documentation.

---

6. Implementation Workflow

The intended implementation workflow is:

1. Create an Amazon S3 bucket.
2. Upload the static website files.
3. Configure the required bucket permissions.
4. Set up an Amazon CloudFront distribution.
5. Configure access permissions using IAM.
6. Configure HTTPS using AWS Certificate Manager, where applicable.
7. Explore monitoring using Amazon CloudWatch.
8. Test website accessibility and document the results.

---

7. Security Considerations

- Follow the principle of least privilege.
- Use appropriate IAM permissions.
- Avoid unnecessary public access to S3.
- Protect AWS credentials.
- Use HTTPS where configured.
- Review bucket and distribution access policies.

---

8. Skills and Technologies

Cloud Platform

- Amazon Web Services (AWS)

AWS Services

- Amazon S3
- Amazon CloudFront
- AWS IAM
- Amazon CloudWatch
- AWS Certificate Manager

Technical Skills

- HTML
- JSON
- Cloud Computing Fundamentals
- Basic Cloud Security
- Git and GitHub

---

9. Project Status

Current Status: Project files and configuration examples available in this repository.

AWS deployment and live website testing are not yet verified. Deployment details will be updated after successful implementation.

---

10. Cost Considerations

AWS charges depend on service usage, region, and account eligibility. Some services may incur costs. Refer to the official AWS pricing pages before deployment.

---

11. Author

Insha Shaikh

Cloud Computing & DevOps Learner

GitHub: https://github.com/insha1224
