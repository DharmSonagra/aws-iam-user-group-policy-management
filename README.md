# aws-iam-user-group-policy-management
# AWS IAM User, Group and Policy Management

## Project Overview

This project demonstrates how to manage users, groups, and permissions using **AWS Identity and Access Management (IAM)**.

I created an IAM user named `developer-demo`, created an IAM group named `Developers`, and attached the AWS-managed policy `AmazonS3ReadOnlyAccess` to the group.

The main objective was to understand how IAM permissions work and how to control access to AWS services using the principle of least privilege.

## AWS Services Used

- AWS IAM (Identity and Access Management)
- Amazon S3 (Simple Storage Service)
- AWS Management Console

## Project Architecture

```text
AWS Account
    |
    v
IAM User Group
    |
    v
Developers
    |
    v
AmazonS3ReadOnlyAccess
    |
    v
IAM User: developer-demo
    |
    v
Amazon S3
    |
    +-- View buckets       : Allowed
    +-- View objects       : Allowed
    +-- Download objects   : Allowed
    +-- Create bucket      : Denied
    +-- Upload objects     : Denied
    +-- Delete objects     : Denied
```

## Project Implementation

### Step 1: Create an IAM Group

- Opened the AWS IAM service.
- Created a group named `Developers`.
- Selected the `AmazonS3ReadOnlyAccess` AWS-managed policy.
- Created the group.

### Step 2: Create an IAM User

Created an IAM user with the following details:

| Setting | Value |
|---|---|
| IAM Username | `developer-demo` |
| Console Access | Enabled |
| Group | `Developers` |
| Permission Policy | `AmazonS3ReadOnlyAccess` |
| Region used for S3 testing | Asia Pacific (Mumbai) |

### Step 3: Add the User to the Group

Added `developer-demo` to the `Developers` group.

The user inherited the permissions attached to the group.

### Step 4: Sign in as the IAM User

Signed in to the AWS Management Console using the IAM user credentials.

This helped me understand the difference between the AWS account root user and an IAM user.

### Step 5: Test S3 Permissions

Logged in as `developer-demo` and attempted to create an S3 bucket.

**Result: Access Denied**

AWS displayed the following permission error:

`To create a bucket, the s3:CreateBucket permission is required.`

This confirmed that the IAM user did not have permission to create buckets under the assigned read-only policy.

## Permission Testing Results

| Action | Expected Result |
|---|---|
| Access Amazon S3 | Allowed |
| View S3 buckets | Allowed |
| View objects | Allowed |
| Download objects | Allowed |
| Create a bucket | Denied |
| Upload objects | Denied |
| Delete objects | Denied |

## What I Learned

Through this hands-on project, I learned:

- How to create IAM users and groups.
- How to attach AWS-managed policies.
- How IAM users inherit group permissions.
- How to provide read-only access to Amazon S3.
- How to test IAM permissions using a separate user account.
- How AWS handles unauthorized actions.
- Why the principle of least privilege is important in cloud security.

## Screenshots

Create a folder named `screenshots` in this repository and add your **redacted** screenshots using these filenames:

1. `iam-group.png` – IAM Developers group and attached policy.
2. `iam-user.png` – IAM user creation.
3. `user-details.png` – IAM user permissions.
4. `aws-login.png` – Login as the IAM user.
5. `bucket-denied.png` – S3 bucket creation permission error.

Then add these images below:

### 1. IAM Group Creation

![IAM Group](https://github.com/DharmSonagra/aws-iam-user-group-policy-management/blob/main/screenshots/iamgroup1.png)

### 2. IAM User Creation

![IAM User](https://github.com/DharmSonagra/aws-iam-user-group-policy-management/blob/main/screenshots/iamuser.png)

### 3. IAM User Permissions

![User Permissions](https://github.com/DharmSonagra/aws-iam-user-group-policy-management/blob/main/screenshots/suser%20details.png)

### 4. IAM User Login

![AWS Login](https://github.com/DharmSonagra/aws-iam-user-group-policy-management/blob/main/screenshots/loged%20in%20aws.png)

### 5. S3 Bucket Creation Denied

![S3 Access Denied](https://github.com/DharmSonagra/aws-iam-user-group-policy-management/blob/main/screenshots/bucket%20not%20creating.png)

## Important Security Notes

- Never upload AWS passwords, access keys, secret keys, or other credentials to GitHub.
- Enable MFA for IAM users.
- Follow the principle of least privilege.
- Avoid using the root account for everyday activities.
- Review IAM permissions regularly.

## Conclusion

This project helped me understand the practical implementation of AWS IAM and permission management.

I successfully created an IAM user and group, attached an S3 read-only policy, and tested the permissions. The S3 bucket creation attempt was denied because the user did not have the required `s3:CreateBucket` permission.

**Project Status:** Completed

**Learning Level:** Beginner

**Technology:** Amazon Web Services (AWS)
