# AWS Configuration Management Project: Enforcing Security Policies & Avoiding Cloud Misconfigurations Using AWS Config

# **Introduction**

### As part of ensuring a secure and compliant cloud environment, this project demonstrates how to **monitor, detect, and remediate configuration drift** using **AWS Config**. Acting as a Security Engineer, the goal was to implement a **continuous compliance system** that enforces the organization’s security policy on EC2 instances and proactively addresses **common cloud misconfigurations** that often become attack surfaces.

# **Project Objective**

The aim of this project was to:

1. Set up AWS Config to monitor and enforce the following organization-wide EC2 security policies:
    - **Root account must have MFA enabled**
    - **SSH access must be restricted**
    - **All attached EBS volumes must be encrypted**
2. Identify and document **top cloud misconfigurations** that could weaken the security posture, and provide **guidance on avoiding them**.
    - Examples include overly permissive SSH access, lack of MFA, unencrypted volumes, excessive IAM permissions, and public S3 buckets.
3. Detect and record policy violations using AWS Config, then remediate non-compliant resources.

## Why This Matters for a Security Engineer

Cloud misconfigurations remain one of the **top causes of security breaches** in AWS. A Security Engineer must:

- **Have visibility** into every configuration change.
- **Recognize common misconfigurations** before attackers do.
- **Apply AWS Config rules** to continuously enforce and track compliance.

# **Process Overview**

## **Step 1: Set Up AWS Config**

1. Navigate to the **AWS Config** service.
2. Click **Get started**.
3. Under **Settings**, accept the default options to record all resources.
4. Click **Next** and complete the setup.

Screenshot: AWS Config page

![image.png](AWS%20Configuration%20Management%20Project%20Enforcing%20Sec%2024b5c4233bb680e1a865e3d8b741bdd0/image.png)

## **Step 2: Add and Evaluate Config Rules**

### **Rule 1: Root Account MFA Enabled**

1. In AWS Config, go to **Rules → Add Rule**.
2. Search for and select **`root-account-mfa-enabled`**.
3. Deploy the rule.
4. Status returned: **Compliant** ✅

**Reason for Compliance:**

MFA was enabled for the root account at the time of AWS account creation, fulfilling policy requirements.

 *[Insert screenshot of Root Account MFA added rule]*

![config1.png](AWS%20Configuration%20Management%20Project%20Enforcing%20Sec%2024b5c4233bb680e1a865e3d8b741bdd0/config1.png)

![config2.png](AWS%20Configuration%20Management%20Project%20Enforcing%20Sec%2024b5c4233bb680e1a865e3d8b741bdd0/config2.png)

### **Rule 2: Restricted SSH Access**

1. Add rule **`restricted-ssh`**.
2. Status returned: **Noncompliant** ❌

**Reason for Noncompliance:**

The Security Group inbound rule for Port 22 was open to `0.0.0.0/0` (allowing SSH from any IP), violating the restriction to specific IPs only.

 *[Insert screenshot of Restricted SSH added rule]*

![config3.png](AWS%20Configuration%20Management%20Project%20Enforcing%20Sec%2024b5c4233bb680e1a865e3d8b741bdd0/config3.png)

![config4.png](AWS%20Configuration%20Management%20Project%20Enforcing%20Sec%2024b5c4233bb680e1a865e3d8b741bdd0/config4.png)

![config7.png](AWS%20Configuration%20Management%20Project%20Enforcing%20Sec%2024b5c4233bb680e1a865e3d8b741bdd0/config7.png)

### **Rule 3: Encrypted Volumes**

1. Add rule **`encrypted-volumes`**.
2. Status returned: **Noncompliant** ❌

**Reason for Noncompliance:**

The EC2 instance was using an unencrypted EBS volume, contrary to company policy.

*[Insert screenshot of added Encrypted Volumes rule]*

![config5.png](AWS%20Configuration%20Management%20Project%20Enforcing%20Sec%2024b5c4233bb680e1a865e3d8b741bdd0/config5.png)

![config6.png](AWS%20Configuration%20Management%20Project%20Enforcing%20Sec%2024b5c4233bb680e1a865e3d8b741bdd0/config6.png)

![config7.png](AWS%20Configuration%20Management%20Project%20Enforcing%20Sec%2024b5c4233bb680e1a865e3d8b741bdd0/config7%201.png)

## **Step 3: Understanding Why Rule 1  Was Compliant**

The first  rules returned **Compliant** immediately because:

- **Root account MFA** had already been enabled at the time of **creating the AWS account**.

This pre-emptive configuration aligned with the organization’s security policy, ensuring compliance from the start.

 Screenshot: AWS root account MFA setup confirmation

![Screenshot 2025-07-12 195316.png](AWS%20Configuration%20Management%20Project%20Enforcing%20Sec%2024b5c4233bb680e1a865e3d8b741bdd0/Screenshot_2025-07-12_195316.png)

## **Reason for Non-Compliance: Rule 2 & 3**

1. The Security Group inbound rule for Port 22 was open to `0.0.0.0/0` (allowing SSH from any IP), violating the restriction to specific IPs only
2. The instance was using an **unencrypted EBS volume**. AWS Config automatically flags this because encryption at rest is a best practice for protecting data.

## **Troubleshooting & Remediation Steps**

### **Fixing Rule 2 – Restricted SSH Access**

1. Go to **EC2 → Security Groups**.
2. Select the relevant Security Group → **Inbound Rules**.
3. Edit inbound rule for **Port 22**.
4. Change **Source** from `0.0.0.0/0` to **My IP**.
5. Save rules.

 *[Insert screenshot of updated inbound SSH rule]*

![config9.png](AWS%20Configuration%20Management%20Project%20Enforcing%20Sec%2024b5c4233bb680e1a865e3d8b741bdd0/config9.png)

---

### **Fixing Rule 3 – Encrypted Volumes**

1. Stop the EC2 instance.

*[Insert screenshot of*  Stopped the EC2 instance.]

![config10.png](AWS%20Configuration%20Management%20Project%20Enforcing%20Sec%2024b5c4233bb680e1a865e3d8b741bdd0/config10.png)

1. Navigate to **Volumes** → Select unencrypted volume.

*[Insert screenshot of selected unencrypted volume]*

![image.png](AWS%20Configuration%20Management%20Project%20Enforcing%20Sec%2024b5c4233bb680e1a865e3d8b741bdd0/image%201.png)

1. Create a **Snapshot** of the unencrypted volume.
    
     *[Insert screenshot of snapshot creation page]*
    
    ![config12.png](AWS%20Configuration%20Management%20Project%20Enforcing%20Sec%2024b5c4233bb680e1a865e3d8b741bdd0/config12.png)
    
2. Once snapshot reaches **100%**, encrypt it.
    
     *[Insert screenshot of encryption process 100%]*
    
    ![config13.png](AWS%20Configuration%20Management%20Project%20Enforcing%20Sec%2024b5c4233bb680e1a865e3d8b741bdd0/config13.png)
    
3. Create a **new encrypted volume** from the encrypted snapshot.

 *[Insert screenshot of new encrypted volume]*

![config14.png](AWS%20Configuration%20Management%20Project%20Enforcing%20Sec%2024b5c4233bb680e1a865e3d8b741bdd0/config14.png)

1. Detach the unencrypted volume from the instance.

*[Insert screenshot of detached unencrypted volume]*

![config16.png](AWS%20Configuration%20Management%20Project%20Enforcing%20Sec%2024b5c4233bb680e1a865e3d8b741bdd0/config16.png)

1. Attach the new encrypted volume.

*[Insert screenshot of new encrypted volume]*

![config18.png](AWS%20Configuration%20Management%20Project%20Enforcing%20Sec%2024b5c4233bb680e1a865e3d8b741bdd0/config18.png)

1. Restart the EC2 instance.

*[Insert screenshot of restarted EC2 Instance]*

![config20.png](AWS%20Configuration%20Management%20Project%20Enforcing%20Sec%2024b5c4233bb680e1a865e3d8b741bdd0/config20.png)

---

### **Re-Checking Compliance**

After remediation:

- **Restricted SSH** – Now compliant.
- **Encrypted Volumes** – Now compliant.

 *[Insert screenshot of AWS Config showing all compliant rules]*

![config21.png](AWS%20Configuration%20Management%20Project%20Enforcing%20Sec%2024b5c4233bb680e1a865e3d8b741bdd0/config21.png)

## **Security Best Practices Demonstrated**

| **Security Concern** | **How It Was Addressed** |
| --- | --- |
| Root Account Security | Enforced MFA via AWS Config rule |
| SSH Exposure | Ensured restricted SSH access via security groups |
| Data Encryption at Rest | Encrypted EBS volumes manually |
| Compliance Visibility | Enabled through AWS Config rule tracking |

## **Lessons Learned**

- AWS Config rules are powerful for **continuous compliance monitoring**.
- Immediate visibility into misconfigurations allows faster remediation.
- Automated rules can serve as **preventive security controls**.
- Encryption remediation often requires careful planning to avoid downtime.

## **Top 5 Cloud Misconfigurations & Attack Surfaces**

### Understanding common vulnerabilities in cloud environments is key to proactive defense. Below are 5 critical misconfigurations or exposures in AWS environments:

## **1. Open SSH (Port 22) to the World**

- **Attack Surface:** Exposes EC2 to brute-force SSH attacks.
- **Fix:** Restrict SSH access to specific IPs via security groups.
- **AWS Config Rule:** restricted-ssh

## **2. Root Account Without MFA**

- **Attack Surface:** If credentials are leaked, attackers gain full control.
- **Fix:** Enforce MFA on root using AWS IAM and monitor via AWS Config.
- **AWS Config Rule:** root-account-mfa-enabled

## **3. Unencrypted EBS Volumes**

- **Attack Surface:** Stolen snapshots or volume data can be read without restriction.
- **Fix:** Always enable encryption when creating snapshots/volumes.
- **AWS Config Rule:** encrypted-volumes

## **4. Overly Permissive IAM Roles or Policies**

- **Attack Surface:** Allows privilege escalation or lateral movement within the account.
- **Fix:** Use the principle of least privilege; regularly audit IAM policies.
- **Monitoring Tool:** IAM Access Analyzer, AWS Config rules for iam-policy-blacklist

## **5. Public S3 Buckets**

- **Attack Surface:** Anyone on the internet can access sensitive data.
- **Fix:** Disable public access settings at both the bucket and account level.
- **AWS Config Rule:** s3-bucket-public-read-prohibited, s3-bucket-public-write-prohibited

## **Conclusion**

This project successfully demonstrates how AWS Config can be used to enforce key EC2 security policies through rule-based detection and remediation. The process included:

- Detecting security drift (unencrypted EBS volume and restricted SSH access)
- Remediating the issue manually
- Revalidating compliance with AWS Config

By understanding common cloud misconfigurations, organizations can **reduce their attack surface**, and with tools like AWS Config, they can **continuously enforce best practices**.

## **Recommendations for Future Automation**

- Implement **automatic remediation** using AWS Config + Systems Manager (SSM).
- Monitor compliance at scale with **AWS Security Hub**.
- Integrate findings into **SIEM** solutions for real-time threat detection.

 2025 Iniabasi Okorie | All Rights Reserved

🔗 LinkedIn: [linkedin.com/in/iniabasiokorie](https://linkedin.com/in/iniabasiokorie)

📌 Please do not copy, reproduce, or republish this content without permission.

Created by Iniabasi Okorie

Not for unauthorized distribution

[linkedin.com/in/iniabasiokorie](http://linkedin.com/in/iniabasiokorie)