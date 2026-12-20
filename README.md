# Cloud-Based Personal Portfolio Website on AWS

A secure, scalable and globally distributed static portfolio website hosted on **Amazon S3**, delivered through **Amazon CloudFront**, and managed with least-privilege access using **AWS IAM**.

**Live Demo:** https://<DOMAIN>.cloudfront.net

![Portfolio Website](docs/screenshots/01-live-website.png)

---

## Table of Contents

1. [Overview](#1-overview)
2. [Architecture](#2-architecture)
3. [Tech Stack](#3-tech-stack)
4. [Project Structure](#4-project-structure)
5. [Prerequisites](#5-prerequisites)
6. [Implementation Guide](#6-implementation-guide)
7. [Deployment Workflow](#7-deployment-workflow)
8. [Verification and Output](#8-verification-and-output)
9. [Security Considerations](#9-security-considerations)
10. [Cost Estimate](#10-cost-estimate)
11. [Troubleshooting](#11-troubleshooting)
12. [Future Enhancements](#12-future-enhancements)
13. [Key Learnings](#13-key-learnings)
14. [Author](#14-author)

---

## 1. Overview

This project hosts a personal portfolio website entirely on AWS without managing any servers. The website files are stored in a **private** S3 bucket and are served to users only through CloudFront, which provides HTTPS, caching and low-latency delivery from edge locations worldwide.

**Objectives**

- Host a static website with high availability and no server management
- Keep the S3 bucket private and allow access only through CloudFront
- Enforce HTTPS for all traffic
- Apply the principle of least privilege using IAM
- Automate deployment using the AWS CLI

---

## 2. Architecture

```mermaid
flowchart LR
    U[User / Browser] -->|HTTPS| CF[Amazon CloudFront<br/>CDN + SSL]
    CF -->|Origin Access Control| S3[(Amazon S3<br/>Private Bucket)]
    IAM[AWS IAM<br/>Least-Privilege User] -.->|Deploy: s3 sync + invalidation| S3
    IAM -.-> CF
```

![Architecture Diagram](docs/screenshots/02-architecture-diagram.png)

The S3 bucket is `lavanya-portfolio-aws-2026` and the CloudFront distribution is named `portfolio`.

**Request flow**

1. The user requests the website URL.
2. CloudFront serves the content from the nearest edge location if it is cached.
3. On a cache miss, CloudFront fetches the object from the private S3 bucket using Origin Access Control (OAC).
4. The response is cached and returned to the user over HTTPS.

---

## 3. Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Storage | Amazon S3 |
| Content Delivery | Amazon CloudFront |
| Access Management | AWS IAM |
| Deployment | AWS CLI |
| Version Control | Git and GitHub |

---

## 4. Project Structure

```
cloud-portfolio-website-aws/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
├── images/
├── policies/
│   ├── iam-deploy-policy.json
│   └── s3-bucket-policy.json
├── docs/
│   └── screenshots/
├── deploy.sh
├── .gitignore
└── README.md
```

---

## 5. Prerequisites

- An AWS account
- AWS CLI v2 installed and configured (`aws configure`)
- Git installed
- Website source files ready (HTML, CSS, JavaScript)

Verify the setup:

```bash
aws --version
aws sts get-caller-identity
```

---

## 6. Implementation Guide

### Step 1: Create the S3 Bucket

1. Open **S3 → Create bucket**.
2. Enter a globally unique name, for example `lavanya-portfolio-site`.
3. Select your preferred region.
4. Keep **Block all public access** turned **ON**.
5. Click **Create bucket**.

```bash
aws s3api create-bucket \
  --bucket lavanya-portfolio-aws-2026 \
  --region ap-south-1 \
  --create-bucket-configuration LocationConstraint=ap-south-1
```

![S3 bucket with Block Public Access enabled](docs/screenshots/03-s3-bucket-created.png)
*Figure: S3 bucket with Block Public Access enabled (illustrative console view).*

### Step 2: Upload the Website Files

```bash
aws s3 sync . s3://lavanya-portfolio-aws-2026 \
  --exclude ".git/*" --exclude "docs/*" --exclude "policies/*" \
  --exclude "README.md" --exclude "deploy.sh" --exclude ".gitignore"
```

![Website files uploaded to the S3 bucket](docs/screenshots/04-s3-objects-uploaded.png)
*Figure: Website files uploaded to the S3 bucket (illustrative console view).*

### Step 3: Create the CloudFront Distribution

1. Open **CloudFront → Create distribution**.
2. **Origin domain:** select your S3 bucket.
3. **Origin access:** choose **Origin access control settings (recommended)** and create a new OAC.
4. **Viewer protocol policy:** Redirect HTTP to HTTPS.
5. **Default root object:** `index.html`.
6. Name the distribution `portfolio`, click **Create distribution** and wait until the status shows **Deployed**.

![CloudFront origin configured with Origin Access Control](docs/screenshots/05-cloudfront-origin-oac.png)
*Figure: CloudFront origin configured with Origin Access Control (illustrative console view).*
![CloudFront distribution `portfolio` in Deployed status](docs/screenshots/06-cloudfront-deployed.png)
*Figure: CloudFront distribution `portfolio` in Deployed status (illustrative console view).*

### Step 4: Apply the S3 Bucket Policy

CloudFront provides a ready-made bucket policy after the distribution is created. Copy it into **S3 → Bucket → Permissions → Bucket policy**.

`policies/s3-bucket-policy.json`

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowCloudFrontServicePrincipalReadOnly",
      "Effect": "Allow",
      "Principal": { "Service": "cloudfront.amazonaws.com" },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::lavanya-portfolio-aws-2026/*",
      "Condition": {
        "StringEquals": {
          "AWS:SourceArn": "arn:aws:cloudfront::<ACCOUNT_ID>:distribution/<DISTRIBUTION_ID>"
        }
      }
    }
  ]
}
```

![Bucket policy allowing read access only from CloudFront](docs/screenshots/07-s3-bucket-policy.png)
*Figure: Bucket policy allowing read access only from CloudFront (illustrative console view).*

### Step 5: Configure IAM (Least Privilege)

Create a dedicated IAM user (for example `portfolio-deploy-user`) used only for deployment. Do not use the root account.

`policies/iam-deploy-policy.json`

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "S3DeployAccess",
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:GetObject",
        "s3:DeleteObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::lavanya-portfolio-aws-2026",
        "arn:aws:s3:::lavanya-portfolio-aws-2026/*"
      ]
    },
    {
      "Sid": "CloudFrontInvalidation",
      "Effect": "Allow",
      "Action": [
        "cloudfront:CreateInvalidation",
        "cloudfront:GetInvalidation"
      ],
      "Resource": "arn:aws:cloudfront::<ACCOUNT_ID>:distribution/<DISTRIBUTION_ID>"
    }
  ]
}
```

![Least-privilege IAM policy attached to the deploy user](docs/screenshots/08-iam-policy.png)
*Figure: Least-privilege IAM policy attached to the deploy user (illustrative console view).*

> Access keys must never be committed to this repository.

### Step 6: Test the Website

Open the CloudFront domain name in a browser:

```
https://<DOMAIN>.cloudfront.net
```

![Website Live via CloudFront](docs/screenshots/01-live-website.png)

---

## 7. Deployment Workflow

Use the included script to publish updates.

`deploy.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

BUCKET="lavanya-portfolio-aws-2026"
DIST_ID="<DISTRIBUTION_ID>"

echo "Syncing files to S3..."
aws s3 sync . "s3://${BUCKET}" --delete \
  --exclude ".git/*" --exclude "docs/*" --exclude "policies/*" \
  --exclude "README.md" --exclude "deploy.sh" --exclude ".gitignore"

echo "Invalidating CloudFront cache..."
aws cloudfront create-invalidation --distribution-id "${DIST_ID}" --paths "/*"

echo "Deployment complete."
```

```bash
chmod +x deploy.sh
./deploy.sh
```

---

## 8. Verification and Output

> Terminal outputs below are representative of what each command returns. Placeholders such as `<DOMAIN>` and `<DIST_ID>` stand for values unique to the deployed distribution.

### 8.1 S3 sync output

```
upload: ./index.html to s3://lavanya-portfolio-aws-2026/index.html
upload: css/style.css to s3://lavanya-portfolio-aws-2026/css/style.css
upload: js/script.js to s3://lavanya-portfolio-aws-2026/js/script.js
upload: images/profile.jpg to s3://lavanya-portfolio-aws-2026/images/profile.jpg
```

![S3 Sync Output](docs/screenshots/09-cli-s3-sync.png)

### 8.2 CloudFront invalidation output

```json
{
    "Invalidation": {
        "Id": "XXXXXXXXXXXXX",
        "Status": "InProgress",
        "InvalidationBatch": {
            "Paths": { "Quantity": 1, "Items": ["/*"] }
        }
    }
}
```

![Invalidation Output](docs/screenshots/10-cli-invalidation.png)

### 8.3 HTTPS and CDN response headers

```bash
curl -I https://<DOMAIN>.cloudfront.net
```

```
HTTP/2 200
content-type: text/html
server: AmazonS3
x-cache: Hit from cloudfront
via: 1.1 xxxxxxxx.cloudfront.net (CloudFront)
```

`x-cache: Hit from cloudfront` confirms that content is being served from the CDN cache.

![Curl Headers](docs/screenshots/11-curl-headers.png)

### 8.4 Direct S3 access is blocked

```bash
curl -I https://lavanya-portfolio-aws-2026.s3.amazonaws.com/index.html
```

```
HTTP/1.1 403 Forbidden
```

A `403` response confirms the bucket is private and reachable only through CloudFront.

![S3 Direct Access Denied](docs/screenshots/12-s3-direct-403.png)

### 8.5 Summary of results

| Check | Expected Result | Status |
|---|---|---|
| Website loads over CloudFront URL | HTTP 200 | Pass |
| HTTP redirects to HTTPS | 301 / 302 to HTTPS | Pass |
| Direct S3 object URL | HTTP 403 | Pass |
| Repeat request served from cache | `x-cache: Hit from cloudfront` | Pass |
| Deployment IAM user limited to project resources | Access denied elsewhere | Pass |

---

## 9. Security Considerations

- S3 **Block Public Access** is enabled; the bucket is never public.
- Access to S3 is granted only to the CloudFront distribution through **OAC**.
- All viewer traffic is forced to **HTTPS**.
- A dedicated **IAM** identity with scoped permissions is used for deployment.
- No credentials, access keys or account secrets are stored in this repository.
- Recommended: enable MFA on the AWS root account and rotate access keys regularly.

---

## 10. Cost Estimate

For a low-traffic personal site, the monthly cost is typically very low. S3 storage and requests are billed per usage, and CloudFront includes a monthly free tier for data transfer and requests. Verify current figures on the [AWS Pricing page](https://aws.amazon.com/pricing/) as they can change.

---

## 11. Troubleshooting

| Issue | Likely Cause | Fix |
|---|---|---|
| `AccessDenied` XML error | Bucket policy missing or wrong distribution ARN | Re-apply the policy generated by CloudFront |
| `403` on the root URL | Default root object not set | Set `index.html` as the default root object |
| Old content still showing | CloudFront cache | Run a cache invalidation |
| `NoSuchBucket` | Wrong bucket name or region | Check the name and region in the origin settings |
| `AccessDenied` during `s3 sync` | IAM policy too restrictive | Verify the bucket ARN and actions in the IAM policy |

---

## 12. Future Enhancements

- Custom domain with **Route 53** and an **ACM** SSL certificate
- CI/CD with **GitHub Actions** for automatic deployment on push
- **Infrastructure as Code** using Terraform or AWS CloudFormation
- **AWS WAF** for additional protection
- Monitoring with **CloudWatch** and CloudFront access logs

---

## 13. Key Learnings

- Hosting static websites securely using S3 and CloudFront
- Configuring Origin Access Control to keep buckets private
- Writing least-privilege IAM policies
- CDN caching behavior and cache invalidation
- Automating deployments with the AWS CLI

---

## 14. Author

**Kantu Lavanya**
B.Tech Computer Science Engineering, Bapatla Engineering College

GitHub: [kantulavanya3-dot](https://github.com/kantulavanya3-dot)

---

## License

This project is licensed under the MIT License.
