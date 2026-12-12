# Automated 3-Tier AWS Cloud Infrastructure & CI/CD Deployment — Campus Fee System

A production-grade, highly available **3-Tier Cloud Infrastructure** and automated **CI/CD pipeline** built on **Amazon Web Services (AWS)** to host the **Campus Fee Management System** web application and distribute its Android mobile client.

---

## Architecture Overview

The infrastructure is architected inside a custom VPC spanning two Availability Zones (`ap-south-1a` and `ap-south-1b`) with **4 subnets (2 Public & 2 Private)** to ensure network isolation, fault tolerance, and automated deployments:

1. **Network & Edge Layer (Public Subnets):**
   - **AWS Application Load Balancer (`campusfee-alb`):** Internet-facing load balancer routing incoming HTTP traffic across multiple Availability Zones to a Target Group (`campusfee-tg`) on port `8000` with automated health checks.
   - **Amazon S3 (`campusfeeapp`):** Hosts the production Android APK (`app-release.apk`) with a public-read bucket policy, integrated directly into the web portal's login screen for one-click student downloads.

2. **Application Tier (2x EC2 Instances — Private Subnets):**
   - Two dedicated Red Hat Enterprise Linux (RHEL) `t3.micro` instances running isolated application containers (`aadithp/campusfee-app:latest`) via **Docker** on port `8000` for consistent execution and load distribution.

3. **Database Tier (1x EC2 Instance — Private Subnet):**
   - A standalone Linux database server running the relational database directly on the operating system inside the private network tier for secure, persistent data storage and clean tier separation.

4. **Management & CI/CD Tier (1x EC2 Instance — Public Subnet):**
   - Centralized automation server configured with **Git**, **GitHub**, **Jenkins**, and **Docker** (`campusfee-cicd-pipeline`) to pull source updates, build updated container images, push to Docker Hub, and automatically roll out containers to both private application servers.

---

## Tech Stack

- **Cloud & Networking:** AWS (EC2, Custom VPC, Public & Private Subnets, Route Tables, Internet Gateway, Application Load Balancer, Target Groups, S3, Security Groups, IAM)
- **Containerization & Registry:** Docker, Docker Hub
- **CI/CD & Version Control:** Jenkins, Git, GitHub
- **Operating System:** Red Hat Enterprise Linux (RHEL)

---

## Deployment & Verification Screenshots

### 1. Multi-Tier EC2 Infrastructure (4 Instances across Multi-AZ)
![EC2 Instances](ec2-instances.png)

### 2. Application Load Balancer & Healthy Target Group (Port 8000)
![Target Group](target-group.png)

### 3. Containerized Application Servers (`docker ps` across Private Nodes)
![Docker Containers](docker-containers.png)

### 4. Automated Jenkins CI/CD Pipeline (`campusfee-cicd-pipeline`)
![Jenkins Pipeline](jenkins-pipeline.png)

### 5. Amazon S3 Hosting for Android Client (`app-release.apk`)
![S3 Bucket](s3-bucket.png)

### 6. Live Web Portal with Direct Student App Download
![Live Portal](live-portal.png)

### 7. Android Mobile Client
<img src="mobile-app.png" alt="Mobile App" width="300"/>
