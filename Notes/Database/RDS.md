# 📘 AWS RDS (Relational Database Service)

---

## 1️⃣ What is RDS?

### Simple Definition:

**RDS is a managed relational database service by AWS.**

### Technical Definition:

Amazon Web Services **RDS** is a fully managed database service that automates:

* Provisioning
* OS patching
* Database patching
* Backups
* High availability
* Monitoring
* Scaling

You focus on **schema & queries**, AWS manages **infrastructure & operations**.

---

## 2️⃣ Supported Database Engines (Very Important)

RDS supports:

* MySQL
* PostgreSQL
* MariaDB
* Oracle Database
* Microsoft SQL Server
* Amazon Aurora (AWS-optimized)

🔥 Interview Tip:
Aurora is NOT just another engine — it is AWS-built and cloud-optimized.

---

# 3️⃣ Core Components of RDS

### 1. DB Instance

* EC2 + Database Engine combined
* Has CPU, RAM, Storage

### 2. Storage Types

* General Purpose (gp3)
* Provisioned IOPS
* Magnetic (legacy)

### 3. DB Subnet Group

* RDS must be deployed in **private subnets**
* Minimum 2 AZ subnets required

### 4. Security

* Security Groups
* IAM authentication
* KMS encryption

---

# 4️⃣ How RDS Works Internally (Important for Interviews)

When you create RDS:

1. AWS launches hidden EC2
2. Attaches EBS storage
3. Installs selected DB engine
4. Configures automated backups to S3
5. Monitors using CloudWatch

👉 You cannot SSH into RDS (managed service).

---

# 5️⃣ Multi-AZ vs Read Replica (Most Asked Interview Question)

## 🔹 Multi-AZ

* Synchronous replication
* Used for High Availability
* Automatic failover
* Same endpoint

Used for: Production HA systems

---

## 🔹 Read Replica

* Asynchronous replication
* Used for scaling reads
* Separate endpoint
* Manual promotion

Used for: Read-heavy workloads

🔥 Hidden Interview Question:

> Can Read Replica become Multi-AZ?
> No. They serve different purposes.

---

# 6️⃣ Backup Mechanisms

## 1. Automated Backups

* Enabled by default
* Retention: 0–35 days
* Point-in-time recovery (PITR)

## 2. Manual Snapshots

* Never expire
* Stored in S3 internally

Hidden Concept:
Even if you delete RDS, manual snapshot remains.

---

# 7️⃣ Scaling in RDS

## Vertical Scaling

Increase:

* Instance type (CPU/RAM)
* Storage size

Downtime required (except some storage auto scaling cases).

---

## Storage Auto Scaling

RDS automatically increases storage when threshold reached.

Industry Insight:
Always enable storage auto scaling in production.

---

# 8️⃣ Security in RDS (Critical)

### 1. Encryption

* At Rest → KMS
* In Transit → SSL/TLS

### 2. IAM Database Authentication

Instead of password, use IAM token.

Advanced Interview Question:

> Can you enable encryption after RDS creation?
> No. You must create snapshot → restore encrypted copy.

---

# 9️⃣ Monitoring & Logs

RDS integrates with:

* Amazon CloudWatch
* Enhanced Monitoring
* Performance Insights
* Slow Query Logs

Hidden Industry Insight:
Performance Insights helps detect CPU-bound vs IO-bound workload.

---

# 🔟 RDS vs Aurora (Important Comparison)

| Feature     | RDS (MySQL) | Aurora                                      |
| ----------- | ----------- | ------------------------------------------- |
| Storage     | EBS         | Distributed storage (6 copies across 3 AZs) |
| Performance | Standard    | 5x MySQL performance                        |
| Failover    | 1–2 min     | <30 sec                                     |
| Cost        | Cheaper     | Expensive                                   |

Aurora is enterprise-level production choice.

---

# 1️⃣1️⃣ Parameter Groups & Option Groups

### Parameter Group

Controls DB configuration:

* max_connections
* query_cache_size

### Option Group

Adds additional features:

* Oracle TDE
* SQL Server features

Interview Trap:
Parameter group change may require reboot.

---

# 1️⃣2️⃣ High-Level Architecture Example

Production Architecture:

* App in EC2
* RDS Multi-AZ
* Read Replica for analytics
* Backup enabled
* Encryption enabled
* Monitoring via CloudWatch

---

# 1️⃣3️⃣ Common Interview Questions

### Basic:

* What is RDS?
* Difference between RDS & EC2-hosted DB?
* What is Multi-AZ?

### Intermediate:

* Explain failover process.
* How to scale RDS?
* How to migrate on-prem DB to RDS?

### Advanced:

* Design HA architecture for 10M users.
* How to reduce DB cost?
* How to optimize read-heavy application?

---

# 1️⃣4️⃣ Hidden Concepts (Most Candidates Don’t Know)

1. RDS uses EBS behind the scenes.
2. Multi-AZ standby is not readable.
3. Failover changes underlying IP but endpoint stays same.
4. RDS maintenance window can cause restart.
5. RDS does not auto-scale compute.
6. Backups are stored in S3 but not directly visible.
7. Cross-region read replicas available for DR.

---

# 1️⃣5️⃣ Real Industry Use Case

E-commerce Application:

* Primary DB: Multi-AZ
* 2 Read Replicas for product browsing
* Daily snapshot backup
* Performance Insights enabled
* Storage auto scaling ON

---

# 1️⃣6️⃣ Quick Memory Revision Sheet

RDS = Managed DB
Multi-AZ = HA
Read Replica = Scaling
Snapshot = Manual backup
PITR = Point-in-time recovery
Encryption = KMS
Monitoring = CloudWatch

---

# 🔥 Pro-Level Interview Question

If primary RDS crashes:

* How long failover?
* What happens to open transactions?
* Does DNS change?
* What happens if replication lag exists?

Think about these. We will practice next.

---