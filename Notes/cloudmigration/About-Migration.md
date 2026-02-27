Excellent.
---

# 📘 Cloud Migration (AWS-Focused)

---

# 1️⃣ What is Cloud Migration?

### Simple Definition:

Moving applications, data, and infrastructure from on-premises or another cloud to AWS.

### Technical Definition:

Cloud migration is a structured process of transferring workloads, databases, applications, and infrastructure to cloud environments while ensuring availability, security, and performance.

Most migrations today target:
Amazon Web Services

---

# 2️⃣ Why Companies Migrate to Cloud?

✔ Reduce infrastructure cost
✔ Improve scalability
✔ Increase availability
✔ Modernize applications
✔ Disaster recovery
✔ Global expansion

---

# 3️⃣ The 7 R’s of Cloud Migration (Most Important Interview Topic)

You must memorize this.

| Strategy   | Meaning               |
| ---------- | --------------------- |
| Rehost     | Lift & shift          |
| Replatform | Minor optimization    |
| Repurchase | Move to SaaS          |
| Refactor   | Re-architect          |
| Retire     | Remove unused apps    |
| Retain     | Keep on-prem          |
| Relocate   | Move hypervisor-level |

---

## 1️⃣ Rehost (Lift & Shift)

Move application as-is.

Example:
On-prem VM → Amazon EC2

Fast but not optimized.

---

## 2️⃣ Replatform

Small improvements.

Example:
Self-managed MySQL → Amazon RDS

---

## 3️⃣ Refactor (Re-architect)

Convert monolith → microservices.

Example:
App → Lambda + API Gateway

---

## 4️⃣ Repurchase

Move to SaaS product.

Example:
On-prem CRM → Salesforce

---

# 4️⃣ Cloud Migration Phases (Interview Framework)

## Phase 1: Assess

* Application inventory
* Dependencies mapping
* Cost estimation
* Risk analysis

Tool:
AWS Application Discovery Service

---

## Phase 2: Plan

* Choose migration strategy (7 R’s)
* Design target architecture
* Define timeline

---

## Phase 3: Migrate

Use AWS migration tools.

---

## Phase 4: Optimize

* Cost optimization
* Performance tuning
* Security hardening

---

# 5️⃣ AWS Migration Tools (Very Important)

## 1️⃣ AWS Application Migration Service (MGN)

Lift & shift VM migration.

---

## 2️⃣ AWS Database Migration Service (DMS)

Migrate databases with minimal downtime.

Supports:

* Homogeneous (MySQL → RDS MySQL)
* Heterogeneous (Oracle → Aurora)

---

## 3️⃣ AWS Snowball

For large data transfer (TB–PB).

---

## 4️⃣ AWS DataSync

Transfer on-prem file systems to:

* S3
* EFS
* FSx

---

## 5️⃣ AWS Migration Hub

Track migration progress.

---

# 6️⃣ Database Migration Strategies

## Offline Migration

Downtime required.

## Online Migration

Use replication → minimal downtime.

DMS uses:
CDC (Change Data Capture)

---

# 7️⃣ Common Migration Architectures

### 1️⃣ Lift & Shift

On-prem VM → EC2
DB → RDS

---

### 2️⃣ Hybrid Migration

On-prem + AWS connected via VPN or Direct Connect.

---

### 3️⃣ Modernization

Monolith → Microservices
EC2 → Lambda
DB → DynamoDB

---

# 8️⃣ Major Migration Challenges

❌ Dependency mapping
❌ Network latency
❌ Data consistency
❌ Downtime management
❌ Security gaps
❌ Cost estimation errors

---

# 9️⃣ Security During Migration

* Use IAM roles (not access keys)
* Encrypt data in transit (TLS)
* Encrypt at rest (KMS)
* Enable CloudTrail
* Restrict temporary access

---

# 🔟 Disaster Recovery Strategy

During migration:

Active-Passive
Active-Active
Backup & Restore
Pilot Light

Important for interviews.

---

# 1️⃣1️⃣ Cost Optimization After Migration

Common mistake:
Lift & shift → High cost.

Optimize by:

* Right-sizing EC2
* Use Auto Scaling
* Move to managed services
* Use Savings Plans

---

# 1️⃣2️⃣ Real Interview Scenario

Company:

* 200 VMs
* 50TB data
* Oracle DB
* 24x7 operations
* Minimal downtime required

Approach:

* Assess dependencies
* MGN for VMs
* DMS for DB (CDC)
* Direct Connect
* Phased migration

---

# 1️⃣3️⃣ Cloud Migration vs Cloud Adoption

Migration = Moving workloads
Adoption = Cultural + DevOps + automation change

---

# 1️⃣4️⃣ Hidden Industry Concepts (Very Important)

1. Most migrations fail due to poor assessment.
2. Network bandwidth planning is critical.
3. Data gravity problem.
4. Rehosting without cost optimization leads to bill shock.
5. Refactoring is costly but long-term beneficial.
6. Always migrate non-critical apps first.
7. Perform wave-based migration.

---

# 1️⃣5️⃣ Common Interview Questions

### Basic:

* What is cloud migration?
* Explain 7 R’s?
* What is lift and shift?

### Intermediate:

* How to migrate large database with minimal downtime?
* What tools used in AWS migration?
* Difference between rehost and replatform?

### Advanced:

* Design migration plan for enterprise.
* How to reduce downtime?
* How to handle dependency mapping?

---

# 1️⃣6️⃣ Quick Memory Sheet

7 R’s = Migration strategies
MGN = VM migration
DMS = DB migration
Snowball = Large data
CDC = Near-zero downtime
Assess → Plan → Migrate → Optimize

---

# 🔥 Pro-Level Scenario

Company migrating from AWS to GCP (or vice versa).

Questions:

* How handle DNS cutover?
* How manage database sync?
* How prevent data loss?
* How reduce downtime?

This is architect-level thinking.

---