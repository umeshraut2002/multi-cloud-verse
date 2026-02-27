---

# 1️⃣ OIDC (OpenID Connect)

## What is OIDC?

OIDC is an identity layer built on top of OAuth 2.0 for authentication.

In AWS, OIDC is mainly used for:

* Federation
* CI/CD pipelines
* Kubernetes (IRSA)
* GitHub Actions to assume IAM roles

---

## Where AWS Uses OIDC

Example:
GitHub Actions → Assume IAM Role in
Amazon Web Services via OIDC

Instead of storing AWS access keys in GitHub.

---

## How OIDC Works in AWS

1. External provider (GitHub, Google, etc.)
2. AWS IAM OIDC provider configured
3. Trust policy allows specific repo
4. Role assumed using temporary credentials (STS)

---

## Industry-Level Use Case

Secure CI/CD:

GitHub → OIDC → IAM Role → Deploy to S3/EC2

No long-term credentials stored.

---

## Hidden Concepts

* OIDC uses JWT tokens.
* Trust policy must match audience (`aud`) and subject (`sub`).
* Common mistake: overly broad trust policy.
* Much safer than access keys.

---

## Interview Questions

* What is difference between SAML and OIDC?
* How GitHub deploys to AWS without access keys?
* How OIDC trust policy works?

---

# 2️⃣ AWS WAF (Web Application Firewall)

## What is WAF?

AWS WAF protects web apps from:

* SQL injection
* XSS
* Bots
* DDoS layer 7 attacks

Works with:

* CloudFront
* ALB
* API Gateway

---

## How WAF Works

1. HTTP request hits CloudFront/ALB
2. WAF rules evaluated
3. Allow / Block / Count decision

---

## Rule Types

* Managed rules (AWS provided)
* Custom rules
* Rate-based rules
* IP set rules
* Geo match rules

---

## Hidden Industry Insights

* WAF does not protect against volumetric DDoS (use Shield).
* Rate limiting very useful for login APIs.
* Logging must be enabled for analysis.
* WAF works at Layer 7 only.

---

## Pro-Level Scenario

Protect login API from brute-force attack:

* Rate-based rule (limit 100 requests/5min per IP)
* Add AWS managed rule group

---

# 3️⃣ EMR (Elastic MapReduce)

## What is EMR?

Amazon EMR is a managed big data processing service.

Used for:

* Hadoop
* Spark
* Hive
* Presto

---

## Core Components

* Master node
* Core nodes
* Task nodes

Runs on EC2 behind the scenes.

---

## How EMR Works

1. Cluster launched
2. Data stored in S3
3. Processing happens on EC2 nodes
4. Output stored in S3

---

## EMR vs Hadoop On-Prem

| Feature | On-Prem     | EMR         |
| ------- | ----------- | ----------- |
| Setup   | Complex     | Managed     |
| Scaling | Manual      | Auto        |
| Cost    | Fixed infra | Pay per use |

---

## Hidden Industry Concepts

* EMR is not serverless (EMR Serverless exists separately).
* Spot instances reduce cost significantly.
* Use S3 as data lake (not HDFS for persistence).
* EMRFS used to integrate S3.

---

## Interview Questions

* Why use EMR instead of EC2?
* EMR vs Glue?
* How to reduce EMR cost?

---

# 4️⃣ SSM (Systems Manager)

## What is SSM?

AWS Systems Manager manages EC2 and on-prem servers at scale.

Major Feature:
No SSH required.

---

## Key Components

### 1️⃣ Session Manager

Access EC2 via browser/CLI securely.

### 2️⃣ Run Command

Execute command on multiple servers.

### 3️⃣ Patch Manager

Automate patching.

### 4️⃣ Parameter Store

Store configuration & secrets.

---

## How SSM Works

1. SSM Agent installed on EC2
2. IAM Role attached
3. Communicates with AWS via HTTPS

No inbound port 22 needed.

---

## Industry-Level Use Case

Production security:

* Disable SSH
* Use Session Manager
* Audit logs sent to CloudWatch

---

## Hidden Concepts

* SSM requires outbound internet or VPC endpoint.
* Parameter Store supports encryption via KMS.
* Session logs can be stored in S3.
* Works with hybrid servers (on-prem).

---

# 🔥 High-Level Comparison Summary

| Service | Purpose                  |
| ------- | ------------------------ |
| OIDC    | Federated authentication |
| WAF     | Web layer protection     |
| EMR     | Big data processing      |
| SSM     | Server management        |

---

# 🔥 Pro Interview Scenario

Company Requirements:

* CI/CD without storing keys → OIDC
* Protect web app from SQL injection → WAF
* Process 5TB daily logs → EMR
* Manage 200 EC2 without SSH → SSM

Explain architecture.

---

