# 📘 AWS CloudWatch

## 🔹 1. What is CloudWatch?

**Definition (Simple):**
Amazon CloudWatch is a monitoring and observability service in AWS used to monitor resources, applications, and infrastructure in real time.

**Technical Definition:**
CloudWatch collects **metrics, logs, events, and traces**, and allows you to create **alarms, dashboards, and automated actions** based on system behavior.

---

## 🔹 2. Why CloudWatch Exists (Problem It Solves)

Without monitoring:

* You don’t know if EC2 CPU is high.
* You don’t know if your app crashed.
* You don’t know if disk is full.
* You can’t automate scaling or recovery.

CloudWatch provides:

* 📊 Performance monitoring
* 🚨 Alerting system
* 🔁 Auto-scaling triggers
* 📜 Log centralization
* 🧠 Operational visibility

---

# 🔥 Core Components of CloudWatch

## 1️⃣ Metrics

### What are Metrics?

A **metric** is a time-ordered data point.

Example:

* CPUUtilization
* NetworkIn
* DiskReadOps

Example service:
Amazon EC2 automatically sends basic metrics to CloudWatch.

### Types of Metrics:

* Default AWS metrics
* Custom metrics (you push manually)

### Important Metric Concepts:

* Namespace
* Dimensions (like InstanceId)
* Period
* Statistic (Average, Sum, Min, Max)

---

## 2️⃣ CloudWatch Alarms

Used to trigger action when threshold is breached.

Example:

* If CPU > 80% for 5 minutes → Send alert

Actions can be:

* Send notification via Amazon Simple Notification Service
* Trigger Auto Scaling
* Stop/Terminate EC2
* Lambda function execution

Alarm States:

* OK
* ALARM
* INSUFFICIENT_DATA

---

## 3️⃣ CloudWatch Logs

Used to collect:

* Application logs
* System logs
* VPC Flow logs
* CloudTrail logs

Logs are grouped into:

* Log Groups
* Log Streams

Example:
EC2 → Install CloudWatch Agent → Push logs → CloudWatch Logs

---

## 4️⃣ CloudWatch Agent

Installed on EC2 to collect:

* Memory usage
* Disk usage
* Custom logs

Important:
By default, EC2 does NOT send memory metrics.
You need CloudWatch Agent.

---

## 5️⃣ CloudWatch Events (Now EventBridge)

Earlier called CloudWatch Events. Now replaced by:

Amazon EventBridge

Used for:

* Event-driven architecture
* Trigger actions based on AWS events

Example:
If EC2 state changes → Trigger Lambda

---

## 6️⃣ CloudWatch Dashboards

Custom dashboards for visualization.

You can show:

* Multiple EC2 CPU
* RDS performance
* Lambda errors

---

## 7️⃣ CloudWatch Logs Insights

Powerful log querying tool.

You can run SQL-like queries on logs.

Example:

```
fields @timestamp, @message
| filter status = 500
| sort @timestamp desc
```

Used heavily in production debugging.

---

# 🏗 Real-World Architecture Example

Production Web App:

EC2 → CloudWatch Metrics
Application → CloudWatch Logs
Alarm → SNS → Email/Slack
Alarm → Auto Scaling Group

Integrated with:

* AWS Auto Scaling
* AWS Lambda
* AWS CloudTrail

---

# 🎯 Interview Questions

## 🟢 Basic Level (0–2 Years)

**Q1: What is CloudWatch?**
Monitoring service for AWS resources.

**Q2: What are metrics?**
Time-based data points.

**Q3: What is an alarm?**
A monitoring rule that triggers action when threshold is crossed.

**Q4: Does EC2 send memory metrics by default?**
No.

---

## 🟡 Intermediate Level (2–4 Years)

**Q1: Difference between CloudWatch and CloudTrail?**

| CloudWatch             | CloudTrail           |
| ---------------------- | -------------------- |
| Performance monitoring | API activity logging |
| CPU, memory            | Who did what         |
| Metrics & alarms       | Audit trail          |

**Q2: How do you monitor disk usage?**
Install CloudWatch Agent.

**Q3: What are dimensions?**
Key-value pairs that identify metric uniqueness.

---

## 🔴 Advanced Level (4+ Years)

**Q1: How would you design centralized logging for 50 EC2 instances?**

Answer:

* Install CloudWatch Agent
* Send logs to centralized Log Group
* Use Logs Insights
* Set retention policy
* Use subscription filter to send logs to S3 or Lambda

**Q2: How does CloudWatch help in Auto Scaling?**

Alarm → Target Tracking Policy → Auto Scaling Group

**Q3: How to reduce CloudWatch cost?**

* Adjust retention period
* Reduce high-resolution metrics
* Avoid unnecessary custom metrics

---

# 🧠 Scenario-Based Questions

### Scenario 1:

Website becomes slow randomly. What will you check?

Answer:

* CPU metrics
* Memory usage
* Disk IOPS
* Network traffic
* Application logs
* Auto Scaling activity

---

### Scenario 2:

EC2 instance stopped automatically at midnight. How to investigate?

Answer:

* Check CloudWatch Events / EventBridge rules
* Check CloudTrail logs
* Check alarms

---

# ⚠️ Common Mistakes (Very Important)

❌ Thinking CloudWatch logs = CloudTrail
❌ Not setting retention (cost increases)
❌ Not using custom metrics
❌ Ignoring alarm evaluation period
❌ Forgetting IAM permissions for CloudWatch Agent

---

# 💎 Pro-Level Tips (Industry Secrets)

1. Always set log retention.
2. Use structured JSON logging.
3. Use metric filters to convert logs → metrics.
4. Use composite alarms to reduce noise.
5. Use cross-account monitoring in large organizations.
6. Enable detailed monitoring for production EC2.

---

# 🧾 1-Minute Revision Summary

CloudWatch =

* Metrics
* Logs
* Alarms
* Dashboards
* Events
* Insights

Used for:
Monitoring + Alerting + Automation + Observability

---