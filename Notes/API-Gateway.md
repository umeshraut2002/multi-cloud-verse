---

# 📘 Amazon API Gateway

---

# 1️⃣ What is API Gateway?

### Simple Definition:

A fully managed service to create, publish, secure, and monitor APIs.

### Technical Definition:

Amazon API Gateway is a fully managed service that enables developers to build RESTful and WebSocket APIs that act as a front door for backend services.

It handles:

* Request routing
* Authentication
* Throttling
* Monitoring
* Scaling

---

# 2️⃣ Why API Gateway is Needed?

Without API Gateway:

Client → Direct Lambda / EC2
❌ No throttling
❌ No authentication
❌ No rate limiting
❌ No monitoring control

With API Gateway:

Client → API Gateway → Backend

You get:

* Security
* Control
* Observability

---

# 3️⃣ API Gateway Types (Very Important)

## 1️⃣ REST API

* Full-featured
* Supports API keys
* Usage plans
* Request validation
* More configuration control

Older but powerful.

---

## 2️⃣ HTTP API

* Cheaper
* Faster
* Simpler
* Limited advanced features

Used for most modern serverless apps.

---

## 3️⃣ WebSocket API

* Real-time communication
* Chat apps
* Live notifications

---

# 4️⃣ How API Gateway Works (Internal Flow)

1. Client sends HTTP request.
2. API Gateway receives request.
3. Authentication check.
4. Throttling check.
5. Request mapping.
6. Sends to backend.
7. Receives response.
8. Response transformation.
9. Returns to client.

---

# 5️⃣ API Gateway Integrations

Backend can be:

* AWS Lambda
* Amazon EC2
* Elastic Load Balancing
* Amazon DynamoDB
* HTTP endpoint

Most common:
API Gateway + Lambda.

---

# 6️⃣ Endpoint Types (Very Important)

## 1️⃣ Edge-Optimized

Uses:
Amazon CloudFront internally.

Best for:
Global users.

---

## 2️⃣ Regional

Accessible in specific region.

Used with:
Custom CloudFront setup.

---

## 3️⃣ Private

Accessible only inside VPC via VPC Endpoint.

Enterprise internal APIs.

---

# 7️⃣ Security in API Gateway

## 1️⃣ IAM Authentication

Signed AWS requests only.

## 2️⃣ Lambda Authorizer

Custom token validation (JWT, etc.)

## 3️⃣ Cognito Authorizer

User authentication using Cognito.

## 4️⃣ API Keys

Track usage (not security).

---

# 8️⃣ Throttling & Rate Limiting (Interview Favorite)

API Gateway protects backend.

Two levels:

* Account-level throttle
* Stage-level throttle

Default burst limit and steady rate.

Prevents DDoS-like overload.

---

# 9️⃣ Usage Plans

Used to:

* Define request limits
* Attach API keys
* Monetize APIs

Example:
Free plan → 1000 req/day
Premium → 10000 req/day

---

# 🔟 Caching in API Gateway

API Gateway can cache responses.

Useful for:

* GET APIs
* Frequently accessed data

Reduces Lambda cost.

---

# 1️⃣1️⃣ Request & Response Mapping

You can:

* Modify request before sending to backend
* Modify response before returning to client

Using:
Velocity Template Language (VTL)

Advanced but powerful.

---

# 1️⃣2️⃣ Monitoring & Logging

Integrated with:
Amazon CloudWatch

Logs include:

* Latency
* Integration latency
* 4xx errors
* 5xx errors

---

# 1️⃣3️⃣ API Gateway vs ALB (Interview Comparison)

| Feature        | API Gateway | ALB     |
| -------------- | ----------- | ------- |
| Serverless     | Yes         | No      |
| Lambda support | Native      | Yes     |
| Rate limiting  | Yes         | Limited |
| WebSocket      | Yes         | No      |
| Cost           | Higher      | Lower   |

Use API Gateway for:
Public APIs & serverless.

Use ALB for:
Traditional microservices.

---

# 1️⃣4️⃣ Real Production Architecture

Global Serverless API:

Client
↓
CloudFront
↓
API Gateway
↓
Lambda
↓
DynamoDB

Fully scalable.

---

# 1️⃣5️⃣ Hidden Industry Concepts (Very Important)

1. HTTP API is cheaper than REST API.
2. Cold start latency includes Lambda + API Gateway.
3. API Gateway adds ~20–30ms latency.
4. Private API requires VPC endpoint.
5. Binary payload support must be configured.
6. CORS must be enabled manually.
7. Timeout max is 29 seconds.

---

# 1️⃣6️⃣ Common Interview Questions

### Basic:

* What is API Gateway?
* Types of API Gateway?
* Difference between REST and HTTP API?

### Intermediate:

* How throttling works?
* How authentication handled?
* Difference between IAM and Lambda authorizer?

### Advanced:

* Design secure public API for 10M users.
* Reduce cost for high-traffic API.
* Prevent API abuse.

---

# 1️⃣7️⃣ Quick Memory Sheet

API Gateway = Front door
REST API = Full features
HTTP API = Cheap & fast
Private API = VPC only
Throttling = Protect backend
Usage Plan = Rate control
Authorizer = Authentication

---

# 🔥 Pro-Level Scenario Question

Your API:

* Public facing
* 5M daily users
* Backend is Lambda
* Need authentication
* Need rate limiting
* Need cost optimization

How will you design?

Think:

* HTTP API
* JWT auth
* CloudFront
* Caching
* WAF

---
