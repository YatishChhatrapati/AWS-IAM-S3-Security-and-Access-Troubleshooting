# AWS IAM & S3 — Security and Access Troubleshooting

Hands-on IAM and S3 security scenarios practised on AWS Free Tier
— part of my transition into Cloud Support Engineering.

---

## Environment

- AWS IAM — Users, Roles, Policies
- Amazon S3 — Bucket Policies, Versioning, Lifecycle, Static Website Hosting
- Amazon EC2 — Ubuntu Server (Free Tier)
- AWS Management Console and CLI

---

## Scenario 1 — S3 Access Denied Error

**Problem:**
IAM User was receiving Access Denied error
when attempting to access an S3 bucket.

**Investigation Steps:**
1. Confirmed S3 bucket existed and was accessible from console (root)
2. Checked IAM User's attached policies — S3 read permission was present
3. Checked S3 Bucket Policy — explicit Deny was applied for the IAM User's ARN
4. Identified conflict: IAM Policy Allow + Bucket Policy Deny = Access Denied
5. Removed explicit Deny from S3 Bucket Policy
6. Tested access — IAM User could access bucket successfully

**Resolution:**
Removed explicit Deny from S3 Bucket Policy.
IAM User access restored.

**Root Cause:**
S3 Bucket Policy had an explicit Deny for the IAM User's ARN.
In AWS, explicit Deny always overrides Allow — regardless of IAM policy.

**Key Learning:**
In AWS policy evaluation — explicit Deny always wins.
Always check both IAM Policy and S3 Bucket Policy when Access Denied occurs.
Bucket Policy is resource-based; IAM Policy is identity-based.

---

## Scenario 2 — IAM Role for EC2 — No Hardcoded Credentials

**Problem:**
Application on EC2 needed to access S3 bucket.
Developer was using hardcoded AWS Access Keys — security risk.

**Steps Performed:**
1. Created IAM Role — Trusted Entity: EC2
2. Attached policy: AmazonS3ReadOnlyAccess (least privilege)
3. Attached IAM Role to EC2 instance via console

```
EC2 Console → Instance → Actions → Security → Modify IAM Role → Attach Role
```

4. SSH into EC2 instance
5. Removed hardcoded credentials from application config
6. Verified S3 access using role (no keys required)

```bash
# Test S3 access via IAM Role — no keys needed
aws s3 ls s3://<bucket-name>
```

**Resolution:**
EC2 instance accesses S3 via IAM Role.
No hardcoded credentials — secure and best practice compliant.

**Root Cause:**
Hardcoded credentials are a security anti-pattern.
IAM Roles provide temporary, auto-rotated credentials via instance metadata.

**Key Learning:**
Always use IAM Roles for EC2 — never hardcode Access Keys.
IAM Roles use AWS STS to issue temporary credentials automatically.
Principle of least privilege — attach only required permissions.

---

## Scenario 3 — S3 Bucket Configuration — Versioning, Lifecycle, Static Website

**Steps Performed:**

### S3 Versioning
1. Enabled versioning on S3 bucket
2. Uploaded multiple versions of same file
3. Verified version history in S3 console
4. Restored previous version — confirmed recovery worked

### Lifecycle Policy
1. Created lifecycle rule on S3 bucket
2. Configured: Transition objects to S3-IA after 30 days
3. Configured: Expire (delete) objects after 90 days
4. Applied to all objects in bucket

### Static Website Hosting
1. Enabled static website hosting on S3 bucket
2. Set index document: index.html
3. Uploaded index.html to bucket
4. Updated Bucket Policy — allow public read

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::<bucket-name>/*"
    }
  ]
}
```

5. Accessed website via S3 endpoint URL — page loaded successfully

**Key Learning:**
S3 versioning protects against accidental deletes and overwrites.
Lifecycle policies automate cost optimisation — move to cheaper storage tiers.
Static website hosting on S3 — no server required, cost effective.

---

## IAM Policy Evaluation — Precedence Summary

| Scenario | Result |
|---|---|
| No policy attached | Deny (implicit) |
| IAM Allow only | Allow |
| Bucket Policy Allow only | Allow |
| IAM Allow + Bucket Policy Allow | Allow |
| IAM Allow + Bucket Policy Deny | Deny (explicit wins) |
| IAM Deny + Bucket Policy Allow | Deny (explicit wins) |

---

## Least Privilege IAM Policy — Example

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::<bucket-name>",
        "arn:aws:s3:::<bucket-name>/*"
      ]
    }
  ]
}
```

---

## Skills Demonstrated

| Skill | Scenario |
|---|---|
| S3 Access Denied diagnosis | 1 |
| IAM Policy vs Bucket Policy conflict | 1 |
| IAM Role creation for EC2 | 2 |
| Removing hardcoded credentials | 2 |
| Least privilege IAM policies | 1, 2 |
| S3 versioning | 3 |
| S3 lifecycle policies | 3 |
| S3 static website hosting | 3 |
| Bucket Policy configuration | 1, 3 |
| Root cause analysis (RCA) | 1, 2 |

---

## About

6+ years of Operations & Support experience at Accenture and Genpact
— transitioning into AWS Cloud Support Engineering.
All scenarios practised on AWS Free Tier.
