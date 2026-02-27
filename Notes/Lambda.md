---

# 📘 AWS Lambda 

---

# 1️⃣ What is Lambda?

### Simple Definition:

Run code without managing servers.

### Technical Definition:

AWS Lambda is a serverless compute service that executes code in response to events and automatically manages the underlying infrastructure.

You upload code → AWS runs it → You pay per execution.

---

# 2️⃣ Why Lambda Exists?

Traditional Model:

* Launch EC2
* Install runtime
* Manage scaling
* Patch OS

Lambda Model:

* No server management
* Automatic scaling
* Event-driven

---

# 3️⃣ Lambda Core Concepts

## 1️⃣ Function

The code you write.

Supports:

* Node.js
* Python
* Java
* Go
* .NET

---

## 2️⃣ Trigger (Event Source)

Lambda runs when triggered by:

* Amazon S3
* Amazon API Gateway
* Amazon DynamoDB
* Amazon SQS
* Amazon EventBridge

---

## 3️⃣ Execution Role (Very Important)

Lambda uses IAM role to access other AWS services.

Example:
Lambda needs S3 access → attach S3 policy to execution role.

Never hardcode credentials.

---

# 4️⃣ How Lambda Works Internally (Interview Gold)

When event triggers:

1. AWS creates execution environment (container).
2. Runtime loads your code.
3. Code executes.
4. Response returned.
5. Environment may be reused (warm start).

---

# 5️⃣ Cold Start vs Warm Start (Very Important)

## Cold Start

When Lambda runs for first time:

* Container created
* Runtime initialized
* Slower

## Warm Start

Container reused:

* Faster execution

🔥 Interview Tip:
Java has higher cold start compared to Node.js.

---

# 6️⃣ Lambda Scaling Model

Lambda scales automatically.

If 1000 requests come:
→ 1000 concurrent executions created (if limit allows).

Default concurrency limit:
1000 per region (can increase).

---

# 7️⃣ Memory & CPU Relationship

In Lambda:

More memory = More CPU power.

This is hidden but very important.

Example:
512MB vs 1024MB
1024MB gets more CPU → faster execution.

Sometimes increasing memory reduces cost due to faster execution.

---

# 8️⃣ Timeout

Maximum execution time:
15 minutes

If function exceeds → it is terminated.

---

# 9️⃣ Lambda Pricing Model

You pay for:

* Number of requests
* Execution duration (ms)
* Memory allocated

Not paying for idle time.

---

# 🔟 Lambda + VPC (Advanced Topic)

If Lambda needs to access:

* RDS
* Private EC2
* Internal services

Then attach Lambda to VPC.

⚠ Important:

VPC Lambda may increase cold start time.

Use VPC endpoints for optimization.

---

# 1️⃣1️⃣ Lambda Use Cases

✔ Image processing
✔ API backend
✔ Real-time data processing
✔ Scheduled jobs
✔ Event-driven automation
✔ File transformation

---

# 1️⃣2️⃣ Lambda Layers

Used to:

* Share common libraries
* Reduce code duplication
* Separate dependencies

Example:
Common Python packages layer.

---

# 1️⃣3️⃣ Environment Variables

Store:

* DB connection string
* API keys

Can encrypt using KMS.

---

# 1️⃣4️⃣ Error Handling & Retry Behavior

Depends on trigger type:

Synchronous (API Gateway):
→ No automatic retry

Asynchronous (S3, EventBridge):
→ Retries automatically

Stream-based (DynamoDB, Kinesis):
→ Batch retry behavior

---

# 1️⃣5️⃣ Dead Letter Queue (DLQ)

If Lambda fails after retries:

Message sent to:

* SQS
* SNS

Used for debugging failed events.

---

# 1️⃣6️⃣ Lambda vs EC2 (Interview Favorite)

| Feature           | Lambda       | EC2          |
| ----------------- | ------------ | ------------ |
| Server management | No           | Yes          |
| Scaling           | Auto         | Manual       |
| Max runtime       | 15 min       | Unlimited    |
| Use case          | Event-driven | Long-running |

---

# 1️⃣7️⃣ Hidden Industry Concepts (Very Important)

1. Lambda execution environment reused.
2. Global variables persist between invocations (warm).
3. Avoid heavy initialization outside handler.
4. Use provisioned concurrency to reduce cold start.
5. Avoid large deployment package.
6. Monitor using Amazon CloudWatch.
7. Max payload size: 6MB (sync).

---

# 1️⃣8️⃣ Real Production Architecture Example

Serverless Web App:

User
↓
API Gateway
↓
Lambda
↓
DynamoDB

Static frontend hosted on S3 + CloudFront.

Fully serverless.

---

# 1️⃣9️⃣ Advanced Topics (Pro-Level)

* Lambda Provisioned Concurrency
* Lambda Destinations
* Step Functions integration
* Event-driven microservices
* Lambda cost optimization

---

# 2️⃣0️⃣ Common Interview Questions

### Basic:

* What is Lambda?
* What is cold start?
* What is execution role?

### Intermediate:

* How Lambda scales?
* What happens if function fails?
* How to access RDS from Lambda?

### Advanced:

* How to reduce cold start?
* Design event-driven architecture.
* Optimize Lambda cost at scale.

---

# 🔥 Pro-Level Scenario Question

Your Lambda:

* Connected to RDS
* Getting high traffic
* DB connections exhausting
* Cold start high
* Cost increasing

How will you optimize?

Think:

* RDS Proxy
* Provisioned concurrency
* Memory tuning
* Connection pooling

---
