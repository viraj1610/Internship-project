# project 1

# Secure AWS Infrastructure Design using Bastion Host and IAM Roles

## Project Overview

This project demonstrates the design and implementation of a **secure AWS infrastructure** for a fintech company where backend application servers are **completely private** and not exposed directly to the internet.

The architecture enforces **least-privilege access**, uses a **Bastion Host for secure SSH access**, and ensures that EC2 instances use **IAM Roles instead of hardcoded AWS credentials**.

This design follows **production-grade AWS security best practices** including private networking, controlled access, and secure authentication.

---

# Workflow

- Developers cannot access application servers directly from the internet.
- All access must go through a **Bastion Host**.
- Bastion Host resides in a **public subnet**.
- Application servers run inside **private subnets**.
- Private instances **do not have public IP addresses**.
- Private servers access the internet only via **NAT Gateway**.
- AWS services are accessed using **IAM Roles instead of access keys**.

---

# Architecture Diagram

![](./img/ChatGPT%20Image%20Mar%208,%202026,%2004_29_10%20PM.png)


---

# Tools & Technologies

- AWS EC2
- AWS VPC
- AWS IAM
- Amazon S3
- NAT Gateway
- Bastion Host
- Nginx / Apache
- Linux (Ubuntu / Amazon Linux)

---

# Network Architecture

## VPC Configuration

A custom Virtual Private Cloud (VPC) was created to isolate resources.

VPC CIDR : 10.0.0.0/16


---

## Subnet Configuration

### Public Subnets

Public Subnet 1 : 10.0.1.0/24

Public Subnet 2 : 10.0.2.0/24


Used for:

- Bastion Host
- NAT Gateway

Route Table:

0.0.0.0/0 → Internet Gateway


---

### Private Subnets

Private Subnet 1 : 10.0.3.0/24

Private Subnet 2 : 10.0.4.0/24


Used for:

- Application Servers

Route Table:

0.0.0.0/0 → NAT Gateway


Private subnets **do not allow direct inbound traffic from the internet**.

![](<img width="1393" height="752" alt="project-step-1" src="https://github.com/user-attachments/assets/e94e77b0-fcde-4946-9245-6d09030b64da" />
)

---

# Bastion Host Configuration

The Bastion Host acts as a **secure jump server** to access private EC2 instances.

Instance Details:

Instance Type : t2.micro

Subnet : Public Subnet

Public IP : Enabled

SSH (Port 22) → Allowed only from my Public IP


Security Hardening:

- Password login disabled
- Only **SSH key-based authentication** allowed
- SSH access restricted to a **single trusted IP**

![](./img/project-step-2.png)

---

# Private Application Server

Application servers are deployed inside **private subnets**.

Configuration:

- No Public IP
- Accessible only through Bastion Host
- Nginx installed for sample web application

![](./img/IAM-Role-Attach.png)

Install Nginx:

sudo apt update

sudo apt install nginx -y

Deploy Sample Application:

sudo vim  /usr/share/nginx/html/index.html

![](./img/project-code-1.png)
---

# Access Flow

Access to private instance follows this path:

Local Machine → Bastion Host → Private EC2 Instance


SSH Example:

ssh -i key.pem ec2-user@bastion-public-ip

ssh ec2-user@private-ec2-ip

![](./img/project-code-2.png)


Direct SSH from local machine to private instance **will fail**.

---

# IAM Role Implementation

To avoid storing AWS credentials on servers, **IAM Roles were used**.

IAM Role Details:

Role Name : EC2-S3-ReadOnly-Role

Policy : AmazonS3ReadOnlyAccess


The IAM role was attached to the **private EC2 instance**.

![](./img/project-step-4.png)

Verify access to S3:

aws s3 ls

The instance successfully accessed S3 **without using AWS access keys**.

---

# Security Validation

The following validations were performed to ensure the infrastructure is secure.

---

## Private Instance Not Accessible Directly

Attempted SSH connection from local machine:

ssh ec2-user@private-ip


Result:

Connection Timed Out


This confirms the private instance is **not accessible from the internet**.

---

## IAM Role Validation

Command executed on private server

aws s3 ls


Result:

- S3 bucket list displayed successfully
- No access keys stored on the server

![](./img/project-step-5.png)

---

# Key Outcomes

- Backend servers secured inside **private subnets**
- Bastion Host implemented for **controlled SSH access**
- IAM Roles used instead of storing credentials
- NAT Gateway allows internet access without exposure
- Security groups enforce **least privilege access**

---

# Security Design Decisions

### Network Isolation

Application servers were placed inside **private subnets** to prevent direct internet exposure.

### Bastion Host Access

All administrative access is routed through a **single Bastion Host**.

### IAM Role Authentication

IAM roles eliminate the need to store **AWS credentials on servers**.

### NAT Gateway

Allows private instances to **install packages and updates** securely.

### Least Privilege

Security groups and IAM policies restrict access to **only what is required**.

---

# Lessons Learned

This project provided hands-on experience with AWS secure infrastructure design.

Key learnings include:

- Importance of **private subnets**
- Secure server access using **Bastion Host**
- Using **IAM Roles instead of Access Keys**
- Proper **VPC routing configuration**
- Implementing **least privilege security principles**

---

# Conclusion

This project demonstrates how to design a **secure, production-ready AWS infrastructure**. Backend servers remain private, administrative access is tightly controlled through a Bastion Host, and AWS services are accessed securely using IAM Roles.

The architecture follows **AWS security best practices suitable for real-world cloud environments**.


# project 2

# Blue-Green Deployment with Jenkins and ALB

## Architecture

![](./img/Blue-Green%20deployment%20with%20Jenkins%20pipeline.png)

## Overview

This project implements a **Blue-Green Deployment** for aapplication to achieve **zero-downtime deployments**.  
It uses **Jenkins** for CI/CD and an **AWS Application Load Balancer (ALB)** to switch traffic between environments.


## Features

- Pulls code from GitHub
- Deploys to inactive environment (Blue or Green)
- Performs health check
- Switches ALB traffic automatically
- Rollback if deployment fails

## How It Works

1. Jenkins pulls the latest code from GitHub.
2. Deploys the new version to the inactive environment.
3. Runs health checks.
4. If successful, switches traffic via ALB to the new environment.
5. If health check fails, rollback to previous environment.


### first created two servers
1. green deployment
2. blue deployment

![](./img/project2-server.png)

installed dependencies on both servers

![](./img/project2-webserver.png)

### Step 2: Configure AWS ALB
- Create an **Application Load Balancer (ALB)**.
- Create **two target groups**:
  - `Blue-Target-Group` → points to the Blue server
  - `Green-Target-Group` → points to the Green server
- Configure **health checks** for both target groups.
- Set the ALB to route traffic to the currently active server.

![](./img/project2-TC.png)

![](./img/project2-TG.png)

### Step 3 launch a jenkins server

![](./img/project2-loginjenkins.png)

- Install Jenkins plugins: Git, Pipeline, ssh agent
- install cli in jenkins server
- stored blue & green server (private key) credentials on Jenkins.

![](./img/project2-plugin.png)

## step 4 pushed all required files on github 

index.html
jenkinsfile       

![](./img/project2-githubcode.png)

![](./img/project2githubpush.png)


### Step 5: Set Up Jenkins Pipeline

![](./img/project2-deploycode.png)

Jenkins Pipeline Logic
1. **Pull Code from GitHub**
   - Jenkins fetches the latest code from the repository.
2. **Determine Inactive Server**
   - Check which server (Blue or Green) is currently inactive.
3. **Deploy to Inactive Server**
   - Deploy the new application version to the inactive server.
4. **Health Check**
   - Verify that the new deployment is running correctly.
5. **Switch Traffic via ALB**
   - If health check passes, switch ALB traffic to the new server.
6. **Rollback (if needed)**

   - If health check fails, traffic stays on the current active server.

![](./img/project2-jobsucces.png)   


## Benefits

- Zero-downtime deployments
- Reduced deployment risk
- Quick rollback capability
- Fully automated CI/CD pipeline


## output 

![](./img/project2-DNS.png)

![](./img/project2-blueTGH.png)

## target group switching after new deployment

![](./img/project2-2ndversion.png)

![](./img/project2-greenTGH.png)


Conclusion

Implementing a Blue-Green Deployment pipeline with Jenkins and AWS Application Load Balancer ensures zero-downtime releases and improves the reliability of production deployments. By automatically deploying to an inactive environment, performing health checks, and switching traffic only when the deployment is verified, the system significantly reduces the risk of service disruptions.

# project 3

## Centralized Log Aggregation and Monitoring using ELK Stack

# Architecture

![](./img/3%20arch.jpg)

## *Project Overview*

This project implements a centralized logging and monitoring system using the ELK Stack (Elasticsearch, Logstash, Kibana).
It helps collect logs from multiple servers, process them, and visualize insights in a single dashboard.

## *Objective*

Collect logs from multiple EC2 instances

Parse and filter logs (4xx, 5xx errors)

Store structured logs in Elasticsearch

Visualize logs using Kibana dashboards

Configure alerts for abnormal error spikes


## Step 1: Launch EC2 Instances

Create 3 EC2 instances in AWS:

Server Type	Count	Purpose
Log Server	1	ELK Stack
App Server	2	Nginx + Logs

![](./img/project3-server.png)


## Configuration

OS: Ubuntu 22.04

Instance Type: t2.medium (for log server)
Instance Type: t2.micro (for app server)

Security Groups:

22 → SSH

80 → HTTP

5601 → Kibana

9200 → Elasticsearch

5044 → Logstash

##  Install Elasticsearch

![](./img/project3-elkinstall.png)

### Install Logstash

![](./img/project3-logstash.png)

### Install Kibana

![](./img/project3-kibana.png)


## SSH into App Server 1 & 2

## Install Nginx

## Install Filebeat in app server

![](./img/project3-filebeat.png)

### Configure Filebeat
sudo nano /etc/filebeat/filebeat.yml

![](./img/project3-configfile.png)

![](./img/project3-configfile2.png)


Enable Nginx Module

sudo filebeat modules enable nginx

 Start Filebeat

sudo systemctl enable filebeat

sudo systemctl start filebeat

## Setup Kibana Dashboard

## http://<PUBLIC_IP>:5601

Open Kibana

Go to Stack Management → Index Patterns

Create index pattern:

nginx-logs-*

Select @timestamp

 View Logs

Go to:

Discover → Select nginx-logs-*

![](./img/project3-dashboard.png)

![](./img/project3-finalresult.png)


✅ Project Conclusion

This centralized logging system significantly enhances operational efficiency by consolidating logs from multiple servers into a single platform, making troubleshooting faster and more effective. By using the ELK Stack, logs are structured, searchable, and visualized through intuitive dashboards, giving complete visibility into system behavior. Additionally, automated alerts help detect unusual error patterns in real time, allowing teams to respond proactively before issues escalate. Overall, this solution improves system reliability, reduces downtime, and simplifies monitoring and maintenance.



# project 4

# Infrastructure-Drift-Detection-Auto-Remediation

# Architecture

![](./img/4%20arch.jpg)

## Project Overview

This project demonstrates how to detect and automatically remediate infrastructure drift in AWS environments where Infrastructure as Code (IaC) is enforced using Terraform.

In real-world scenarios, engineers sometimes make manual changes via AWS Console, leading to configuration drift. This project solves that problem by implementing:

Drift detection mechanism

Automated remediation using AWS Lambda

Logging via Amazon CloudWatch

 # step 1: 
1. Infrastructure Provisioning Using Terraform

created instance
security group 
s3 bucket

![](./img/project4-code.png)

![](./img/project4-EC2-1.png)

![](./img/project4-s3bucketcreate.png)

 # step 2 :
2. Simulate Drift
Manually modify:
Security group rule
EC2 tag
 
![](./img/project4-sg1.png)

 # step 3:

3. Drift Detection
Implement:
 	Scheduled Terraform plan

![](./img/project4-processchange2.png)

# step 4:

4. Auto Remediation
Create Lambda function that:
Detects drift
Re-applies Terraform

![](./img/project4-lambda.png)

attached i am role to lambda function

![](./img/project4-IAMrole.png)

uploded lambda-package.zip file in lambda function

![](./img/project4-lambdafun.png)

![](./img/project4-s3bucket.png)


## eventbridge setup

### How It Works
EventBridge runs on a fixed schedule (cron or rate)
It triggers the Lambda function
Lambda executes:
terraform init
terraform plan
If drift detected → terraform apply
Logs are stored in CloudWatch Logs

### Rule Configuration
Rule Name: terraform-drift-auto-fix
Event Bus: default
Type: Scheduled Rule
Target: Lambda Function (terraform-drift-remediation)
Status: Enabled

![](./img/project4-amazonevent.png)

##  Architecture Flow

EventBridge (Schedule)
        ↓
Lambda Function
        ↓
Terraform (init → plan → apply)
        ↓
AWS Infrastructure (EC2, S3, SG, etc.)
        ↓
CloudWatch Logs


## project output:

manually changed on aws console

changed security group rule
deleted ssh
added 80

changed instance name with my-ec2

![](./img/project4-sg2.png)

![](./img/project4-EC2-2.png)

If we manually change something in the AWS Console:

 Terraform detects it as drift

Your actual AWS resources no longer match your Terraform code

 What your system does next:

 #### Amazon EventBridge triggers your Lambda automatically

   AWS Lambda runs terraform plan

   Drift is detected

   Lambda runs terraform apply to fix it

 Final result:

Your infrastructure is restored back to the original Terraform configuration ✅

![](./img/project4-EC2-1.png)


 # step 5:

5. Logging
Store events in:
CloudWatch Logs 

![](./img/project4-logs.png)


### Conclusion

This project builds a self-healing infrastructure system using Terraform and AWS services like AWS Lambda and Amazon EventBridge. It automatically detects and fixes infrastructure drift, ensuring consistency, reducing manual effort, and improving reliability of cloud resources.



# project 5

# 🚀 GitOps-Based Kubernetes Deployment using ArgoCD

# Architecture

![](./img/arch%205.jpg)

## 📌 Project Overview

This project demonstrates a **GitOps-based CI/CD pipeline** for deploying applications on Kubernetes using **ArgoCD**.
All deployments are managed through Git — **no manual kubectl changes** are allowed in production.

---

## 🎯 Objective

* Containerize application using Docker
* Deploy on Kubernetes cluster
* Use ArgoCD to monitor Git repository
* Automatically sync changes to cluster

---

## 🛠️ Tech Stack

* 🐳 Docker
* ☸️ Kubernetes (Minikube / EKS)
* 🔄 ArgoCD
* 📂 GitHub

---

## 🏗️ Architecture Flow

1. Developer pushes code to GitHub
2. Docker image is built and pushed to registry
3. Kubernetes manifests are updated in Git
4. ArgoCD monitors repo
5. ArgoCD automatically syncs and deploys changes to cluster

---

## 📦 Project Structure

```
.
├── Dockerfile
├── app/
├── k8s/
│   ├── deployment.yaml
│   ├── service.yaml
├── argocd/
│   ├── application.yaml
├── README.md
```

---

## ⚙️ Setup Instructions

### 1️⃣ Clone Repository

```
git clone <your-repo-url>
cd <repo-name>
```
![](./img/project5-github.png)

### 2️⃣ Build & Push Docker Image

```
docker build -t <docker-username>/my-app .
docker push <docker-username>/my-app
```
![](./img/project5-dockerhub.png)

![](./img/project5-Dhubimages.png)

### 3️⃣ Kubernetes Deployment


kubectl apply -f k8s/deployment.yaml

![](./img/project5-deployymlfile.png)

kubectl apply -f k8s/service.yaml

![](./img/project5-servicefile.png)

![](./img/project5-svcdeployfinal.png)

---

## 🚀 ArgoCD Setup

### Install ArgoCD

```
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

### Access ArgoCD UI

```
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

### Login

* Username: admin
* Password:

![](./img/project5-argocdwindow.png)

```
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 --decode
```

![](./img/project5-conrepo.png)

![](./img/project5-syncsucces.png)

---

## 🔄 GitOps Workflow

1. Modify Kubernetes YAML (e.g., image version)
2. Commit & push changes:

```
git add .
git commit -m "update image version"
git push
```
![](./img/project5-k8spush.png)

3. ArgoCD detects changes

![](./img/project5-replicaschange.png)

![](./img/project5-outofsync.png)

4. Auto-sync deploys new version

![](./img/project5-syncsucces.png)
---

## ⚡ Optional Enhancements

* Helm Charts for templating
* Ingress for external access
* HPA (Horizontal Pod Autoscaler)

![](./img/project5-valuesfile.png)

![](./img/project5-HPA.png)

---

## 📖 Conclusion

This project ensures **fully automated, Git-driven deployments**, improving reliability, traceability, and consistency using GitOps principles with ArgoCD.

---

