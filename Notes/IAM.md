# 📘 AWS IAM (Identity and Access Management)

---

## 1️⃣ What is IAM?

### Simple Definition:

IAM controls **who can access what in AWS**.

### Technical Definition:

Amazon Web Services **IAM** is a global service that manages authentication (who you are) and authorization (what you can do) for AWS resources.

IAM is the **security backbone** of AWS.

---

# 2️⃣ Core Components of IAM

## 1️⃣ User

Represents a person or application.

Example:

* Umesh (Admin)
* CI/CD pipeline user

---

## 2️⃣ Group

Collection of users with same permissions.

Example:

* Developers
* Admins
* Finance

Best Practice:
Assign permissions to groups, not directly to users.

---

## 3️⃣ Role (Very Important)

Temporary access entity assumed by:

* EC2
* Lambda
* Other AWS services
* Cross-account users

🔥 Interview Tip:
Roles do NOT have permanent credentials.

---

## 4️⃣ Policy

JSON document defining permissions.

Two types:

* Managed Policy (AWS or customer managed)
* Inline Policy (attached directly)

---

# 3️⃣ How IAM Works Internally

When you make API call:

1. Authentication (IAM verifies identity)
2. Authorization (policy evaluation engine runs)
3. Explicit Deny checked first
4. Allow evaluated
5. Final decision returned

🔥 Critical Rule:
Explicit Deny always overrides Allow.

---

# 4️⃣ Policy Structure (Must Know for Interviews)

Example:

```json
{
 "Version": "2012-10-17",
 "Statement": [
   {
     "Effect": "Allow",
     "Action": "s3:PutObject",
     "Resource": "arn:aws:s3:::mybucket/*"
   }
 ]
}
```

### Key Elements:

* Effect → Allow/Deny
* Action → API call
* Resource → ARN
* Condition → Optional restrictions

---

# 5️⃣ Types of Policies (Very Important)

## 1️⃣ Identity-Based Policy

Attached to user, group, role.

## 2️⃣ Resource-Based Policy

Attached to resource (like S3 bucket policy).

## 3️⃣ Permission Boundary

Limits maximum permissions of user/role.

## 4️⃣ Service Control Policy (SCP)

Used in AWS Organizations to restrict accounts.

---

# 6️⃣ Authentication Methods

* Username + Password
* Access Key + Secret Key
* MFA
* IAM Roles
* Federation (SSO)

Enterprise uses:

* SAML
* OIDC
* AWS SSO

---

# 7️⃣ IAM Roles Deep Understanding (Most Asked)

Example:
EC2 needs S3 access.

Correct Way:

* Create role
* Attach S3 policy
* Attach role to EC2

Wrong Way:

* Hardcode access keys in application

Industry Rule:
Never store access keys in code.

---

# 8️⃣ Cross-Account Access (Advanced Topic)

Account A wants to access Account B:

1. Create Role in Account B
2. Add Trust Policy
3. Account A assumes role

Trust policy defines who can assume role.

---

# 9️⃣ IAM Best Practices (Interview Must Answer)

1. Enable MFA for root.
2. Never use root for daily work.
3. Use least privilege principle.
4. Rotate access keys.
5. Use roles instead of access keys.
6. Enable CloudTrail.

---

# 🔟 IAM Policy Evaluation Logic (Advanced)

Evaluation Order:

1. SCP
2. Permission Boundary
3. Identity Policy
4. Resource Policy

If any Explicit Deny found → Denied.

Hidden Insight:
Permission boundary does NOT grant permission — it only limits.

---

# 1️⃣1️⃣ Condition Keys (Pro-Level Knowledge)

Conditions restrict access:

Example:

* IP restriction
* Time-based access
* MFA required
* Region restriction

Example condition:

```json
"Condition": {
  "IpAddress": {
     "aws:SourceIp": "192.168.1.0/24"
  }
}
```

---

# 1️⃣2️⃣ IAM vs Resource Policy Difference

IAM Policy → Who can access resource
Resource Policy → Who can access me

Example:

* S3 bucket policy allows cross-account access
* Lambda resource policy allows invocation

---

# 1️⃣3️⃣ IAM Security Risks (Industry Insight)

1. Over-permissioned roles
2. Unused access keys
3. No MFA on root
4. Broad wildcard permissions (*)
5. Not restricting region

---

# 1️⃣4️⃣ Common Interview Questions

### Basic:

* What is IAM?
* Difference between user and role?
* What is policy?

### Intermediate:

* Explain policy evaluation logic.
* What is permission boundary?
* How cross-account access works?

### Advanced:

* How to design secure multi-account setup?
* How to restrict developers from deleting production resources?
* How to enforce MFA for sensitive actions?

---

# 1️⃣5️⃣ Real Production Example

Enterprise Setup:

* Multi-account structure
* SCP restricts root-level services
* IAM roles for workloads
* No IAM users for applications
* Federation for employees
* CloudTrail enabled

---

# 1️⃣6️⃣ Hidden Industry Concepts (Very Important)

1. IAM is global service.
2. Root user cannot be restricted by IAM policy.
3. You cannot attach policy to group inside group.
4. Role session duration can be configured.
5. Temporary credentials generated via STS.
6. IAM Access Analyzer detects unintended access.
7. Policy simulator used for debugging.

---

# 1️⃣7️⃣ Quick Memory Sheet

IAM = Identity control
User = Permanent identity
Role = Temporary access
Policy = Permission JSON
Explicit Deny > Allow
Least Privilege = Best practice
SCP = Org-level restriction

---

# 🔥 Pro-Level Scenario Question

You have:

* 5 AWS accounts
* Developers should access only Dev account
* Production should be read-only
* No one should delete S3 backups
* MFA mandatory for admin actions

How will you design IAM + SCP structure?

Think like architect.

---
