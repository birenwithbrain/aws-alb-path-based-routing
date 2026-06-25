# AWS Path-Based Routing with Application Load Balancer

## 📖 Project Overview

This project demonstrates how to configure **Path-Based Routing** using an **AWS Application Load Balancer (ALB)** to route requests to multiple applications hosted on private EC2 instances.

Instead of exposing application servers directly to the internet, the architecture follows a more secure design where backend servers remain in private subnets while the Application Load Balancer acts as the public entry point.

---

## 🏗️ Architecture

![Architecture Diagram](architecture-diagram.png)

---

## 🚀 Services Used

* Amazon VPC
* Public & Private Subnets
* Internet Gateway
* NAT Gateway
* Route Tables
* Bastion Host
* Amazon EC2
* Application Load Balancer (ALB)
* Target Groups
* Security Groups

---

## 📂 Architecture Components

* **VPC** to isolate the network.
* **Public Subnets** for the Bastion Host, NAT Gateway, and Application Load Balancer.
* **Private Subnets** hosting application servers.
* **Bastion Host** for secure SSH access to private EC2 instances.
* **NAT Gateway** to provide outbound internet access for private instances.
* **Application Load Balancer** to receive incoming HTTP requests.
* **Target Groups** to route traffic to the appropriate backend server.

---

## 🔀 Path-Based Routing

The Application Load Balancer routes traffic based on the request path.

| URL Path | Target Application |
| -------- | ------------------ |
| /home    | Home               |
| /aws     | AWS                |
| /azure   | Azure              |
| /gcp     | GCP                |

Example:

```
http://<ALB-DNS>/home
```

```
http://<ALB-DNS>/aws
```

```
http://<ALB-DNS>/azure
```

```
http://<ALB-DNS>/gcp
```

---

## 📚 Learning Outcomes

Through this project, I learned:

* Designing secure AWS networking architectures.
* Difference between public and private subnets.
* Configuring Route Tables and Internet Gateway.
* Using a Bastion Host for secure administration.
* Providing outbound internet access using a NAT Gateway.
* Configuring an Application Load Balancer.
* Creating Target Groups.
* Implementing Path-Based Routing.
* Deploying applications on private EC2 instances.

---

## 🎯 Future Improvements

* HTTPS using AWS Certificate Manager (ACM)
* Auto Scaling Groups
* Multi-AZ high availability
* Route 53 custom domain
* Dockerized applications
* CI/CD using GitHub Actions

---

## 👨‍💻 Author

**Birendra Sasmal**

Learning in Public | AWS | Linux | DevOps

Currently documenting my journey from BCA Student to DevOps Engineer through hands-on cloud projects.
