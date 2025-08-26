# CloudLaunch – AWS Deployment Assessment

This repository contains the setup and configuration for **CloudLaunch**, a lightweight product hosted on AWS.  
The project demonstrates my understanding of **S3, IAM, and VPC fundamentals**.

---

## Task 1: Static Website Hosting with S3 + IAM User

### S3 Buckets

1. **cloudlaunch-site-bucket**  
   - Hosts a simple static website (HTML/CSS/JS).  
   - Enabled static website hosting.  
   - Publicly accessible (read-only for anonymous users).  
   - CloudFront distribution added for HTTPS and caching.  

   🔗 **Static Website URL:**  
   http://cloudlaunch-site-bucket-graceikpang.s3-website-us-east-1.amazonaws.com  

   🔗 **CloudFront Distribution (HTTPS):**  
   https://d1qe6n46i6tsp3.cloudfront.net  

2. **cloudlaunch-private-bucket**  
   - Not publicly accessible.  
   - IAM user has **GetObject** and **PutObject** permissions only (no Delete).  

3. **cloudlaunch-visible-only-bucket**  
   - Not publicly accessible.  
   - IAM user can **see the bucket name** in list results but cannot read its contents.  

---

### IAM User

- **IAM Username:** `cloudlaunch-user`  
- **Permissions:**  
  - `ListBucket` on all three buckets.  
  - `GetObject/PutObject` on `cloudlaunch-private-bucket-graceikpang`.  
  - `GetObject` on `cloudlaunch-site-bucket-graceikpang`.  
  - No access to objects in `cloudlaunch-visible-only-bucket-graceikpang`.  
  - No `DeleteObject` permissions anywhere.  

---

### IAM Policy JSON

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowListBuckets",
      "Effect": "Allow",
      "Action": ["s3:ListBucket"],
      "Resource": [
        "arn:aws:s3:::cloudlaunch-site-bucket-graceikpang",
        "arn:aws:s3:::cloudlaunch-private-bucket-graceikpang",
        "arn:aws:s3:::cloudlaunch-visible-only-bucket-graceikpang"
      ]
    },
    {
      "Sid": "AllowSiteBucketRead",
      "Effect": "Allow",
      "Action": ["s3:GetObject"],
      "Resource": "arn:aws:s3:::cloudlaunch-site-bucket-graceikpang/*"
    },
    {
      "Sid": "AllowPrivateBucketReadWrite",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::cloudlaunch-private-bucket-graceikpang/*"
    }
  ]
}

---

## Account Details
Account ID: 7863-5946-5632
Account Alias: (none)
IAM Username: cloudlaunch-user

---

## Task 2: VPC Design for CloudLaunch Environment

For this task, I designed and documented a secure Virtual Private Cloud (VPC) for the CloudLaunch environment. No paid resources (EC2, RDS, NAT) were provisioned, only the VPC structure.

### VPC Details
- **VPC Name:** `cloudlaunch-vpc`
- **CIDR Block:** `10.0.0.0/16`

### Subnets
1. **Public Subnet**
   - Name: `cloudlaunch-public-subnet`
   - CIDR Block: `10.0.1.0/24`
   - Purpose: for future load balancers or public-facing services.

2. Application Subnet**
   - Name: `cloudlaunch-app-subnet`
   - CIDR Block: `10.0.2.0/24`
   - Purpose: private app servers.

3. Database Subnet**
   - Name: `cloudlaunch-db-subnet`
   - CIDR Block: `10.0.3.0/28`
   - Purpose: private database layer (e.g., RDS).

### Internet Gateway
- **Name:** `cloudlaunch-igw`
- Attached to: `cloudlaunch-vpc`

### Route Tables
1. **Public Route Table**
   - Name: `cloudlaunch-public-rt`
   - Associated with: `cloudlaunch-public-subnet`
   - Routes:
     - Local (10.0.0.0/16 → local)
     - Internet (0.0.0.0/0 → cloudlaunch-igw)

2. **App Route Table**
   - Name: `cloudlaunch-app-rt`
   - Associated with: `cloudlaunch-app-subnet`
   - Routes:
     - Local only (no internet access).

3. **DB Route Table**
   - Name: `cloudlaunch-db-rt`
   - Associated with: `cloudlaunch-db-subnet`
   - Routes:
     - Local only (no internet access).

### Security Groups
1. **cloudlaunch-app-sg**
   - Allows HTTP (port 80) access only **within the VPC**.

2. **cloudlaunch-db-sg**
   - Allows MySQL (port 3306) traffic **only from the App Subnet**.

### IAM Permissions
The IAM user `cloudlaunch-user` has:
- Read-only access (list/view) to the VPC and its components (subnets, route tables, security groups).
- No modification rights.

---

This design ensures:
- Public services are isolated from private ones.
- App and DB layers remain fully private (no 0.0.0.0/0 routes).
- Strict least-privilege access control is enforced.
