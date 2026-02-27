# 📘 AWS CloudWatch Agent

## 🔹 1. What is CloudWatch Agent?

**Definition (Simple):**
Amazon CloudWatch Agent is a software agent installed on servers (EC2 or on-premises) to collect detailed system-level metrics and logs and send them to Amazon CloudWatch.

**Technical Definition:**
A unified monitoring agent that collects:

* OS-level metrics (memory, disk, swap, processes)
* Custom application logs
* On-premises server metrics
  and publishes them as **custom metrics** to CloudWatch.

---

# 🔹 2. Why CloudWatch Agent Is Needed

By default, services like
Amazon EC2 send only:

* CPUUtilization
* NetworkIn / NetworkOut
* DiskReadOps / DiskWriteOps

❌ They do NOT send:

* Memory usage
* Disk space usage
* Swap usage
* Application logs

👉 To collect these → You must install CloudWatch Agent.

---

# 🔥 3. What Can CloudWatch Agent Collect?

## ✅ System Metrics

* Memory usage %
* Disk usage %
* Disk I/O
* Swap usage
* Inodes
* CPU per core
* Processes

## ✅ Log Files

* /var/log/messages
* /var/log/syslog
* Application logs
* Nginx logs
* Apache logs

## ✅ Custom Metrics

You can define your own metrics in config file.

---

# 🔹 4. Architecture Flow

EC2 Instance
↓
CloudWatch Agent Installed
↓
Agent reads config file
↓
Sends metrics/logs to CloudWatch
↓
CloudWatch Alarms / Dashboards

---

# 🔹 5. Practical Installation Flow (Linux)

### Step 1: Attach IAM Role to EC2

Policy Required:

* CloudWatchAgentServerPolicy

Without IAM → Agent cannot push metrics.

---

### Step 2: Install Agent

Amazon Linux:

```bash
sudo yum install amazon-cloudwatch-agent
```

Ubuntu:

```bash
sudo apt install amazon-cloudwatch-agent
```

---

### Step 3: Create Configuration File

Use wizard:

```bash
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-config-wizard
```

It asks:

* Collect metrics? (Yes)
* Collect logs? (Yes)
* Metrics interval?
* Log file path?

Config file stored at:

```
/opt/aws/amazon-cloudwatch-agent/bin/config.json
```

---

### Step 4: Start Agent

```bash
sudo systemctl start amazon-cloudwatch-agent
```

---

### Step 5: Verify in CloudWatch

Go to:
CloudWatch → Metrics → CWAgent namespace

---

# 🔹 6. Important Concepts

## Namespace

Agent metrics go to:

```
CWAgent
```

(not AWS/EC2)

---

## Detailed vs Basic Monitoring

* Basic: 5-minute interval
* Detailed: 1-minute interval

Agent can send even 10-second metrics (high resolution).

---

## Log Group & Log Stream

When sending logs:

* Log Group = Application name
* Log Stream = Instance ID

---

# 🎯 Interview Questions

## 🟢 Basic Level

**Q1: Why do we need CloudWatch Agent?**
To collect memory, disk, and application logs not available by default.

**Q2: Does EC2 send memory metrics by default?**
No.

**Q3: Where do agent metrics appear?**
Under CWAgent namespace.

---

## 🟡 Intermediate Level

**Q1: What IAM role is required?**
CloudWatchAgentServerPolicy.

**Q2: Difference between CloudWatch Agent and default EC2 monitoring?**

| Default EC2       | CloudWatch Agent   |
| ----------------- | ------------------ |
| CPU only          | Memory, Disk, Swap |
| Basic metrics     | Custom metrics     |
| No log collection | Log collection     |

**Q3: Can CloudWatch Agent work on on-prem servers?**
Yes.

---

## 🔴 Advanced Level

**Q1: How do you monitor 100 EC2 instances automatically?**

Answer:

* Create IAM role
* Use Launch Template
* Add user-data script to auto-install agent
* Use centralized config from SSM Parameter Store
* Start agent automatically

---

**Q2: How do you centralize logs from multiple servers?**

Answer:

* Same Log Group
* Different Log Streams per instance
* Use retention policy
* Use Logs Insights for querying

---

**Q3: How to troubleshoot if agent not sending metrics?**

Check:

* IAM role attached?
* Agent service running?
* Correct config file?
* Network access?
* /opt/aws/amazon-cloudwatch-agent/logs logs

---

# 🧠 Scenario-Based Questions

### Scenario 1:

Production app is slow but CPU is normal. What do you check?

Answer:

* Memory usage (Agent metric)
* Disk I/O
* Swap usage
* Application logs

---

### Scenario 2:

Disk became full and server crashed. How to prevent?

Answer:

* Monitor disk usage via agent
* Create alarm at 80%
* Send SNS alert
* Optional: Lambda to clean temp files

---

# ⚠️ Common Mistakes

❌ Forgetting IAM role
❌ Not starting agent service
❌ Wrong log file path
❌ Not setting log retention
❌ Not enabling detailed monitoring

---

# 💎 Pro-Level Industry Tips

1. Use Systems Manager to manage agent config centrally.
2. Use Infrastructure-as-Code (Terraform/CloudFormation) to automate agent setup.
3. Send logs in JSON format for better querying.
4. Use metric filters to convert log errors into metrics.
5. Enable cross-account monitoring in large enterprises.

---

# 🧾 1-Minute Revision Summary

CloudWatch Agent =

* Installed on EC2
* Collects memory, disk, swap
* Collects logs
* Sends custom metrics
* Requires IAM role
* Metrics stored in CWAgent namespace

---

Now tell me next deep dive:

* CloudWatch Agent with Systems Manager?
* CloudWatch Logs deep dive?
* Log Insights advanced queries?
* Alarm + Auto Scaling integration practical?
* CloudWatch troubleshooting real production cases?

We move to next level. 🚀
