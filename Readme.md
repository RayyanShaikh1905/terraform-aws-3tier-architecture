# 🏗️ AWS 3‑Tier Architecture with Terraform

This project provisions a **highly available, scalable, and secure web application infrastructure** on AWS using Terraform.  
It includes a VPC, public/private/database subnets, a bastion host, an Application Load Balancer, an Auto Scaling group of web servers, an RDS MySQL database, and an S3 bucket for static assets.

## 📐 Architecture Overview

![Architecture Diagram](diagram.png)  <!-- You can add an image later -->

- **VPC** with CIDR `10.0.0.0/16` across two Availability Zones.
- **Public subnets** – contain the NAT Gateway, Bastion Host, and Load Balancer.
- **Private subnets** – host the Auto‑scaled web servers.
- **Database subnets** – isolate the RDS instance.
- **Bastion Host** – secure SSH access to private instances.
- **Application Load Balancer** – distributes HTTP traffic to web servers.
- **Auto Scaling Group** – maintains 2–4 web server instances.
- **RDS MySQL** – managed database in private subnets.
- **S3 bucket** – stores static assets (images, CSS, JS).

## 🚀 Technologies Used

- **Terraform** – Infrastructure as Code
- **AWS** – VPC, EC2, ALB, RDS, S3, NAT Gateway, Auto Scaling
- **Amazon Linux 2** – EC2 instances
- **MySQL** – database engine

## 📋 Prerequisites

- [Terraform](https://www.terraform.io/downloads) v1.0+
- [AWS CLI](https://aws.amazon.com/cli/) configured with appropriate credentials
- An existing EC2 key pair in your AWS account (for SSH access)

## ⚙️ Deployment Instructions

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/your-repo-name.git
   cd your-repo-name