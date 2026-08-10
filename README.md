# aws-cloud-security-audit
AWS IAM least-privilege audit: identified over-privileged roles, remediated policies, and hardened S3 and CloudTrail configurations in a simulated environment
# ☁️ AWS Cloud Security Audit

![AWS IAM](https://img.shields.io/badge/AWS_IAM-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![CloudTrail](https://img.shields.io/badge/CloudTrail-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![S3 Security](https://img.shields.io/badge/S3_Security-FF9900?style=for-the-badge&logo=amazons3&logoColor=white)
![Least Privilege](https://img.shields.io/badge/Least_Privilege-00ff41?style=for-the-badge)

> Comprehensive IAM permissions audit on a simulated AWS environment — identified over-privileged roles, remediating using least-privilege JSON policies, and hardened S3, CloudTrail, and Security Group configurations.

---

## 📋 Project Overview

This project simulates an AWS cloud security audit performed on a poorly configured AWS environment. The goal was to identify security misconfigurations, enforce least-privilege access principles, and document findings in a structured audit report — mirroring real-world cloud security engagements.

**Duration:** 2 weeks | **Difficulty:** Intermediate | **Platform:** AWS Free Tier + LocalStack

---

## 🎯 Objectives

- Audit IAM users, roles, groups, and policies for over-permissions
- Identify and remediate wildcard (*) actions and resource statements
- Enforce MFA for all IAM users with console access
- Review and harden S3 bucket policies and ACLs
- Enable and validate CloudTrail logging across all regions
- Document all findings in a structured audit report

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| AWS IAM | Identity and access management audit target |
| AWS CloudTrail | API activity logging and audit trail |
| AWS S3 | Storage security and bucket policy review |
| AWS Security Hub | Centralized security findings dashboard |
| AWS Config | Resource configuration compliance tracking |
| IAM Access Analyzer | Identify external and unused access |
| AWS CLI | Command-line audit queries and policy generation |

---

## 📁 Audit Findings

### IAM Findings

| Finding | Severity | Status |
|---|---|---|
| 3 IAM users with AdministratorAccess policy attached directly | Critical | ✅ Remediated |
| 5 IAM roles with `*` wildcard on S3 actions | High | ✅ Remediated |
| 8 users missing MFA enforcement | High | ✅ Remediated |
| 2 service accounts with console login enabled | Medium | ✅ Remediated |
| 4 stale access keys older than 90 days | Medium | ✅ Remediated |
| 6 unused IAM roles not accessed in 180+ days | Low | ✅ Remediated |

### S3 Findings

| Finding | Severity | Status |
|---|---|---|
| 2 S3 buckets with public ACL (public-read) | Critical | ✅ Remediated |
| 1 bucket missing server-side encryption (SSE-S3) | High | ✅ Remediated |
| 3 buckets without versioning enabled | Medium | ✅ Remediated |
| 2 buckets with no access logging | Low | ✅ Remediated |

---

## 🔐 Remediation Examples

### Before — Over-privileged S3 Policy
```json
{
  "Effect": "Allow",
  "Action": "s3:*",
  "Resource": "*"
}
```

### After — Least-Privilege S3 Policy
```json
{
  "Effect": "Allow",
  "Action": [
    "s3:GetObject",
    "s3:PutObject",
    "s3:ListBucket"
  ],
  "Resource": [
    "arn:aws:s3:::company-data-bucket",
    "arn:aws:s3:::company-data-bucket/*"
  ]
}
```

### MFA Enforcement Policy
```json
{
  "Effect": "Deny",
  "NotAction": [
    "iam:CreateVirtualMFADevice",
    "iam:EnableMFADevice",
    "iam:GetUser",
    "sts:GetSessionToken"
  ],
  "Resource": "*",
  "Condition": {
    "BoolIfExists": {
      "aws:MultiFactorAuthPresent": "false"
    }
  }
}
```

---

## 📊 Audit Summary

| Category | Issues Found | Remediated | Risk Reduction |
|---|---|---|---|
| IAM Users & Roles | 18 | 18 | 100% |
| S3 Bucket Security | 8 | 8 | 100% |
| CloudTrail Logging | 3 | 3 | 100% |
| Security Groups | 4 | 4 | 100% |
| **Total** | **33** | **33** | **100%** |

---

## 📝 Lessons Learned

- The principle of least privilege must be enforced at account creation, not retroactively
- IAM Access Analyzer is essential for detecting cross-account access that is easy to miss manually
- CloudTrail should be enabled in ALL regions — attackers deliberately use inactive regions
- S3 Block Public Access settings should be enforced at the account level, not just per bucket
- Regular access reviews (quarterly minimum) are critical to catching stale credentials

---

## 👤 Author

**Andre Wesley** | Cybersecurity Analyst | Atlanta, GA

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/andrewesley1211)
[![Profile](https://img.shields.io/badge/GitHub-Profile-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/andrewesley1211)

---

*Completed as part of the Per Scholas Cybersecurity Analyst Training Program*
