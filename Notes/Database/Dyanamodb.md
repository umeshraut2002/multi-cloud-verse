# 📘 Amazon DynamoDB 

---

## 1️⃣ What is DynamoDB?

### Simple Definition:

A fully managed **NoSQL key-value and document database**.

### Technical Definition:

Amazon Web Services **DynamoDB** is a serverless, distributed, horizontally scalable NoSQL database designed for **single-digit millisecond latency at any scale**.

It automatically handles:

* Partitioning
* Replication
* Scaling
* Failover

You manage data, AWS manages infrastructure.

---

# 2️⃣ Core Characteristics

* NoSQL (non-relational)
* Serverless (no instance management)
* Multi-AZ by default
* Millisecond latency
* Automatic scaling

🔥 Interview Tip:
DynamoDB is NOT a relational database. No joins. No foreign keys.

---

# 3️⃣ Data Model

DynamoDB uses:

### 1️⃣ Table

Top-level container.

### 2️⃣ Item

Row equivalent (JSON-like document).

### 3️⃣ Attribute

Column equivalent (key-value pair).

---

## Primary Key Types (Very Important)

### 🔹 Simple Primary Key

* Partition Key only

Example:

```
UserID
```

### 🔹 Composite Primary Key

* Partition Key + Sort Key

Example:

```
UserID (PK)
OrderID (SK)
```

🔥 Hidden Concept:
Partition key determines data distribution across partitions.

Bad partition design = throttling issues.

---

# 4️⃣ Internal Architecture (Industry-Level Understanding)

DynamoDB automatically:

* Splits data into partitions (10GB per partition)
* Replicates data across 3 AZs
* Routes request using partition key hash

Behind the scenes:

* Uses SSD storage
* Auto-creates partitions when throughput increases

🔥 Pro Insight:
Hot partition problem happens when uneven partition key usage.

---

# 5️⃣ Read/Write Capacity Modes

## 1️⃣ Provisioned Mode

You define:

* RCU (Read Capacity Units)
* WCU (Write Capacity Units)

Used for predictable workloads.

---

## 2️⃣ On-Demand Mode

Auto-scales instantly.

Used for unpredictable traffic.

🔥 Interview Trap:
Switching from Provisioned → On-Demand allowed once every 24 hours.

---

# 6️⃣ Consistency Models

## Eventually Consistent (Default)

* Faster
* May return stale data

## Strongly Consistent

* Always latest data
* Double RCU cost

🔥 Advanced Interview Question:
Is strong consistency available on Global Tables?
No.

---

# 7️⃣ Secondary Indexes (Very Important)

## 1️⃣ LSI (Local Secondary Index)

* Same partition key
* Different sort key
* Created during table creation
* Max 5

## 2️⃣ GSI (Global Secondary Index)

* Different partition key
* Created anytime
* Unlimited (practically limited)

🔥 Hidden Concept:
GSI has separate throughput settings.

---

# 8️⃣ DynamoDB Streams

Captures changes in table:

* INSERT
* MODIFY
* REMOVE

Used with:

* AWS Lambda
* Real-time processing
* Event-driven architecture

---

# 9️⃣ Backup & Recovery

* On-demand backup
* Continuous backup (PITR – 35 days)

Backups stored internally by AWS.

---

# 🔟 Global Tables (Advanced)

Multi-region active-active replication.

Example:

* India region
* US region
* Both writable

Used for:

* Low latency global apps
* Disaster recovery

🔥 Hidden Interview Insight:
Conflict resolution = last writer wins (timestamp-based).

---

# 1️⃣1️⃣ DynamoDB Accelerator (DAX)

In-memory cache for DynamoDB.

* Microsecond latency
* Read-heavy workloads

Acts like Redis but managed.

---

# 1️⃣2️⃣ Security

* IAM-based access control
* Encryption at rest (KMS)
* Encryption in transit (TLS)
* VPC endpoints supported

Hidden Concept:
Fine-grained access control using IAM condition keys.

---

# 1️⃣3️⃣ When to Use DynamoDB?

✔ High traffic applications
✔ Serverless apps
✔ IoT
✔ Gaming leaderboards
✔ Shopping carts
✔ Session management

---

# 1️⃣4️⃣ When NOT to Use?

❌ Complex joins required
❌ Heavy relational queries
❌ Strict ACID multi-table operations (limited)

---

# 1️⃣5️⃣ RDS vs DynamoDB (Interview Favorite)

| Feature    | RDS        | DynamoDB        |
| ---------- | ---------- | --------------- |
| Type       | Relational | NoSQL           |
| Scaling    | Vertical   | Horizontal      |
| Joins      | Yes        | No              |
| Schema     | Fixed      | Flexible        |
| Latency    | ms         | single-digit ms |
| Serverless | No         | Yes             |

---

# 1️⃣6️⃣ Real Production Architecture Example

Serverless App:

* API Gateway
* Lambda
* DynamoDB
* Streams → Lambda
* Global Tables for DR

Fully serverless architecture.

---

# 1️⃣7️⃣ Hidden Industry Concepts (Very Important)

1. Partition key cardinality is critical.
2. Throttling happens if partition exceeds 1000 WCU.
3. DynamoDB auto scales partitions but not instantly.
4. TTL (Time To Live) deletes expired items automatically.
5. Transactions supported (limited to 25 items).
6. Scan is expensive — avoid in production.
7. Query is efficient (uses partition key).

---

# 1️⃣8️⃣ Common Interview Questions

### Basic:

* What is DynamoDB?
* Difference between RDS & DynamoDB?
* What is partition key?

### Intermediate:

* Explain GSI vs LSI.
* What is hot partition?
* How to handle scaling?

### Advanced:

* Design DynamoDB for 50M users.
* How to prevent throttling?
* How Global Tables handle conflicts?

---

# 1️⃣9️⃣ Quick Memory Sheet

DynamoDB = NoSQL
Partition Key = Distribution
Sort Key = Range query
Provisioned = Fixed throughput
On-demand = Auto scaling
LSI = Same PK
GSI = Different PK
Streams = Change capture
Global Tables = Multi-region

---

# 🔥 Pro-Level Scenario Question

If traffic suddenly increases 100x:

* What happens in provisioned mode?
* How to prevent throttling?
* How many partitions created?
* How to redesign partition key?

Think like architect.

---