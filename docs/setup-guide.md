# AWS Path-Based Routing Project - Setup Guide

## Overview

This guide explains how to recreate the AWS Path-Based Routing project using an Application Load Balancer (ALB), private EC2 instances, Bastion Host, and NAT Gateway.

---

# Prerequisites

Before starting, ensure you have:

* An AWS Account
* Basic knowledge of AWS networking
* A Key Pair for EC2 SSH access
* Git (optional)
* SSH Client (Git Bash, Terminal, or PuTTY)

---

# Step 1: Create a VPC

1. Navigate to **VPC Dashboard**.
2. Create a new VPC.
3. Assign an IPv4 CIDR block (e.g., `172.16.0.0/16`).
4. Enable DNS Hostnames and DNS Resolution.

---

# Step 2: Create Subnets

Create the following subnets:

### Public Subnets

* Public Subnet (AZ-1a)
* Public Subnet (AZ-1b)

### Private Subnets

* Private Subnet (AZ-1a)
* Private Subnet (AZ-1b)

---

# Step 3: Create and Attach an Internet Gateway

1. Create an Internet Gateway.
2. Attach it to the VPC.
3. Update the Public Route Table.

Add route:

Destination:

```text
0.0.0.0/0
```

Target:

```text
Internet Gateway
```

---

# Step 4: Create a NAT Gateway

1. Allocate an Elastic IP.
2. Create a NAT Gateway inside a Public Subnet.
3. Wait until its status becomes **Available**.

---

# Step 5: Configure Route Tables

## Public Route Table

Associate:

* Public Subnet 1
* Public Subnet 2

Routes:

* Local
* Internet Gateway

---

## Private Route Table

Associate:

* Private Subnet 1
* Private Subnet 2

Routes:

* Local
* NAT Gateway

---

# Step 6: Launch EC2 Instances

Deploy:

## Public EC2

* Bastion Host

## Private EC2

* Home Server
* AWS Server
* Azure Server
* GCP Server

Install a web server (Nginx or Apache) on each private instance and host the corresponding HTML page.

---

# Step 7: Configure Security Groups

### Bastion Host

Allow:

* SSH (22) from your IP

### Private EC2

Allow:

* SSH from Bastion Host Security Group
* HTTP from Application Load Balancer Security Group

### Application Load Balancer

Allow:

* HTTP (80) from Anywhere (`0.0.0.0/0`)

---

# Step 8: Create Target Groups

Create four Target Groups.

Example:

* tg-home
* tg-aws
* tg-azure
* tg-gcp

Register the corresponding EC2 instance with each Target Group.

---

# Step 9: Create an Application Load Balancer

Configure:

* Internet-facing
* HTTP Listener (Port 80)
* Public Subnets
* Associated Security Group

---

# Step 10: Configure Listener Rules

Create path-based routing rules.

| Path   | Target Group |
| ------ | ------------ |
| /home  | Home         |
| /aws   | AWS          |
| /azure | Azure        |
| /gcp   | GCP          |

The default action can forward to the Home Target Group or return a fixed response.

---

# Step 11: Test the Deployment

Copy the ALB DNS Name.

Open a browser and verify:

```text
http://<ALB-DNS>/home
```

```text
http://<ALB-DNS>/aws
```

```text
http://<ALB-DNS>/azure
```

```text
http://<ALB-DNS>/gcp
```

Each path should display its respective webpage.

---

# Architecture

Refer to the architecture diagram in the **architecture/** directory for the complete infrastructure layout.

---

# Learning Outcomes

Through this project, I learned:

* AWS VPC Networking
* Public vs Private Subnets
* Internet Gateway
* NAT Gateway
* Bastion Host
* Route Tables
* EC2 Deployment
* Security Groups
* Application Load Balancer
* Target Groups
* Path-Based Routing

---

# Future Improvements

* HTTPS using AWS Certificate Manager (ACM)
* Route 53 Custom Domain
* Auto Scaling Group
* Docker Containers
* Kubernetes (EKS)
* CI/CD with GitHub Actions
* Terraform for Infrastructure as Code

---

## Author

**Birendra Sasmal**

Documenting my journey from BCA Student to DevOps Engineer through hands-on AWS and DevOps projects.
