# AWS S3 Bucket Management Project
## 📌 Overview
### This project demonstrates the creation, configuration, and cleanup of an Amazon S3 bucket using AWS best practices. It covers secure storage setup, lifecycle management, and access control. 
## 📖 Table of Contents
- 📌 [Overview](#Overview)
- 🏛️ [ Architecture](#Architecture)
- 🚀 [Objectives](#Objectives)
- 📋 [Prerequisites](#Prerequisites)
- 🪜 [Steps Performed](#StepsPerformed)
  - [1. Create S3 Bucket](#CreateS3Bucket)
  - [2. Enforce Object Ownership](EnforceObjectOwnership)
  - [3. Configure Security Settings](ConfigureSecuritySettings)
  - [4. Create Lifetime Policy](#CreateLifetimePolicy)
  - [5. Configure Bucket Policy](#ConnfigureBucketPolicy)
  - [6. Delete Lifecycle Policy](#DeleteLifecyclePolicy)
  - [7. Cleanup (Resource Deletion)](#CleanupResourceDeletion)
- 🔑 [Key Concepts Learned](KeyConceptsLearned)
- 💡 [Outcome](#Outcome)
- 📚 [Tools Used](ToolsUsed)
- ✍️ [Author](Author)
# 🏛️ Architecture
This project follows a simple S3 architecture:
-  **User Interaction:** Interacts with AWS S3 via AWS Console or CLI.
- **Bucket Configuration:**
  -   Block Public Access Enabled.
  -   Server-side encryption (SSE-S3).
  -   Bucket owner enforced (ACLs disabled).
- **Automation:** Lifecycle policy automates object deletion after 30 days.
```
User ➛ AWS CLI / Console ➛ S3 Bucket ➛ Lifecycle Rule ➛ Auto Deletion 
```
## 🚀 Objectives 
- Create an S3 bucket with secure configurations
- Enforce bucket ownership (disable ACLs)
- Implement lifecycle policies for cost optimization
- Configure and remove bucket policies 
- Perform full cleanup of resources
# 📋 Prerequisites
### Before starting, ensure you have:
- An AWS Account
- **IAM User** with ```AmazonFullAccess``` permissions
- (Optional) **AWS CLI** installed and configured for command-line steps
## 🪜 Steps Performed
## 1. **Steps Performed**
- Console: Created a bucket with a globally unique name: ```my-devops-bucket-00001``` in ```us-east-1```
- **CLI Command:**
```
aws s3api create-bucket --bucket my-devops-bucket-00001 --region us-east-1
```
## 2. Enforce Object Ownership
- **Console:** Disabled ACLs (**Bucket owner enforced**).
- **CLI Command:**
```
aws s3api put-bucket-ownership-controls --bucket my-devops-bucket-00001 --ownership-controls="Rules[{ObjectOwnership=BucketOwnerEnforced}]"
```
![image](Downloads/s3bucket-object-ownership.png)
## 3. Configure Security Settings
- **Public Access:** Enabled **Block all public access.**
- **Encryption:** Enabled default encryption (**SSE-S3**)
- **CLI Command (Security):**
```
aws s3api put-public-access-block --bucket my-devops-bucket-00001 --public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"
```
- **CLI Command (Encryption):**
```
aws s3api put-bucket-encryption --bucket my-devops-bucket-00001 --server-side-encryption-configuration '{"Rules": [{"ApplyServerSideEncryptionByDefault": {"SSEAlgorithm": "AES256"}}]}'
```
## 4. Create Lifestyle Policy
- **Rule Name:** ```delete-old-files
- **Configuration:** Automatically delete objects after **30 days**.
- **CLI Command:**
```
aws s3api put-bucket-lifecycle-configuration --bucket my-devops-bucket-00001 --lifecycle-configuration '{"Rules": [{"ID": "delete-old-files", "Status": "Enabled", "Prefix": "", "Expiration": {"Days": 30}}]}'
```
## 5. Configure Bucket Policy
- **Action:** Added a bucket policy for granular access control testing.
- **Purpose:** Demonstrated how policies control access instead of legacy ACLs
## 6. Delete Lifecycle Policy
- **Action:** Removed lifecycle rule to verify cleanup procedures.
- **CLI Command:**
```
aws s3api delete-bucket-lifecycle --bucket my-devops-bucket-00001
```
## 7. Cleanup (Resource Deletion)
- **Action:** Deleted all objeects, removed policies, and finally deleted the bucket.
- **CLI Command:**
```
# Empty bucket
aws s3 rm s3://my-devops-bucket-00001 --recursive
# Delete bucket
aws s3api delete-bucket --bucket my-devops-bucket-00001
```
## 🔑 Key Concenpts Learned
✅ ** ACLs vs Policies**
- ACLs are **legacy**: Modern AWS uses **IAM and Bucket Policies.**
- **Best Practice:** Disable ACLs and use policy-based access control for consistency.
✅ **Security & Optimization**
- **Block Public Access:** A critical first line of defense for data privacy.
- **Lifecycle Policies:** Essential for cost optimization and automated data retention
## 💡 Outcome
Successfully implemented a secure and cost-optimized S3 bucket following AWS best practices, including proper access control and lifecycle management.
## 📚 Tools Used
- **AWS S3**
- **AWS Management Console**
- **AWS CLI**
## 🧠 Author
**Oluwapelumi Ogungbe** Devops Engineer | Cloud | Linux