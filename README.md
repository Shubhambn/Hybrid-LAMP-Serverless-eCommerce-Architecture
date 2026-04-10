# 🛒 Hybrid LAMP + Serverless eCommerce Architecture (OpenCart on AWS)

## 📌 Overview

This project demonstrates a **hybrid cloud architecture** combining a traditional LAMP stack with modern serverless components to deploy and scale an OpenCart-based eCommerce application on AWS.

Instead of forcing a fully serverless approach, this implementation strategically uses:

- **LAMP (EC2)** → for compatibility with OpenCart (PHP + sessions)
- **Serverless + Managed Services** → for scalability, performance, and cost optimization

This reflects how real production systems are designed — **practical, not theoretical**.

---

## 🎯 Problem Statement

Traditional OpenCart deployment on a single server leads to:

- ❌ High latency for global users  
- ❌ Increased load on backend (serving static assets)  
- ❌ Difficult scaling  
- ❌ Tight coupling between frontend, backend, and storage  

---

## 💡 Solution: Hybrid Architecture

We decouple responsibilities using AWS services:

### 🔹 Core Idea

> Use EC2 only where necessary (PHP execution),  
> and offload everything else to scalable managed services.

---

## 🏗️ Architecture

![Architecture Diagram](./diagram.png)  
*Replace with your actual architecture diagram image*

**Data flow:**
text


---

## 🧰 Tech Stack

### 🔹 Traditional Layer (LAMP)
- **Linux** → Ubuntu (EC2)
- **Apache** → Web server
- **MySQL** → Replaced with Aurora
- **PHP** → OpenCart runtime

### 🔹 Cloud / Serverless Layer
- **Amazon CloudFront** → CDN
- **Amazon S3** → Static asset storage
- **Amazon Aurora** → Managed MySQL DB
- **AWS Lambda** → Optional async tasks
- **API Gateway** → API routing
- **VPC** → Secure networking

---

## ⚙️ Real Implementation Steps

### 1️⃣ EC2 (LAMP Setup for OpenCart)

```bash
sudo apt update
sudo apt install apache2 php php-mysql unzip

    Downloaded OpenCart source

    Configured Apache

    Set proper permissions

Why EC2?
OpenCart relies on PHP sessions and filesystem → not ideal for pure serverless
2️⃣ Aurora (Managed Database)

    Created MySQL-compatible Aurora cluster

    Placed inside private VPC subnet

    Connected EC2 via Security Group

Why Aurora?
Auto-scaling, better reliability than local MySQL, production-ready
3️⃣ S3 (Static Asset Offloading)

Moved:

    Product images

    CSS / JS files

Why?
Reduce EC2 load, faster delivery via CDN
4️⃣ CloudFront (CDN Layer)

Configured routing:
Path	Target
/image/*	S3
/assets/*	S3
/*	EC2

Why CloudFront?
Global caching, reduced latency, DDoS protection (basic)
5️⃣ API Gateway + Lambda (Optional Layer)

Used for:

    Background tasks

    Future microservices

    Payment/webhook integrations

Why not fully serverless?
OpenCart is monolithic → hybrid approach is more practical
⚠️ Real Challenges & Decisions
Challenge	Decision / Fix
❌ Tried full serverless (Lambda + PHP) – session & file storage issues	✅ Keep OpenCart on EC2
❌ Performance bottleneck – all assets from EC2	✅ Move assets to S3 + CloudFront
❌ DB connection failure – Aurora in private subnet	✅ Update Security Groups, allow EC2 access
❌ Mixed content issue – HTTPS (CloudFront) vs HTTP (EC2)	✅ Force HTTPS in OpenCart config
📈 Why This Architecture is Valuable

🔥 1. Real-World Design (Not Over-Engineered)
Uses serverless where it makes sense, keeps legacy app stable.

⚡ 2. Performance Optimization
CDN reduces load time globally; static content served faster.

💰 3. Cost Efficiency
EC2 handles only dynamic logic; S3 + CloudFront reduce compute usage.

📦 4. Scalability
Aurora auto-scales; CloudFront handles traffic spikes; can add Auto Scaling to EC2 later.

🔐 5. Security
DB inside private VPC, no direct public DB access, IAM-based permissions.

🧠 6. Industry-Relevant Approach
Exactly how companies migrate legacy systems: step‑by‑step modernization, not full rewrite.
🧪 Testing

    Homepage load via CloudFront ✅

    Product images from S3 ✅

    Add to cart ✅

    Checkout flow ✅

    Admin panel ✅

🚀 Future Enhancements

    Add Redis (ElastiCache) for sessions

    Auto Scaling Group for EC2

    CI/CD pipeline

    Replace parts with microservices

👨‍💻 Author

Shubham Nagare
Final Year IT Student
Focus: Backend + Cloud + System Design
⭐ Resume Highlights

    Designed hybrid cloud architecture combining LAMP and serverless

    Deployed OpenCart on AWS with CloudFront, S3, and Aurora

    Improved performance by decoupling static and dynamic content

    Solved real-world issues in networking, scaling, and deployment

