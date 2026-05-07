# Scalable-AWS-Web-Application-Architecture
AWS web application architecture project implementing scalable cloud services, load balancing, compute, storage, database, networking, and monitoring for production-ready application deployment
## Overview

This project demonstrates the design and implementation of a scalable and highly available web application architecture using Amazon Web Services (AWS).

The solution is built using cloud-native AWS services to provide:

- High availability
- Fault tolerance
- Scalability
- Secure networking
- Reliable database integration

The architecture reflects modern production-style deployment practices commonly used in enterprise cloud environments.

---

## Project Objectives

- Design scalable cloud infrastructure
- Implement high availability architecture
- Configure secure networking using VPC
- Deploy load-balanced web applications
- Enable automatic scaling using Auto Scaling Groups
- Configure DNS routing using Route 53
- Deploy relational database services
- Demonstrate cloud-native architecture practices

---

## Technologies Used

- Amazon VPC
- EC2
- Auto Scaling Group (ASG)
- Application Load Balancer (ALB)
- Route 53
- Amazon RDS
- Amazon DynamoDB
- NAT Gateway
- Internet Gateway
- Security Groups

---

## Architecture Components

- Virtual Private Cloud (VPC)
- Public & Private Subnets
- Internet Gateway
- NAT Gateway
- Route Tables
- Security Groups
- Launch Template
- Auto Scaling Group
- Application Load Balancer
- Target Groups
- Amazon Route 53
- Amazon RDS PostgreSQL
- Amazon DynamoDB

---

## Infrastructure Architecture

```text
Internet Users
       ↓
Route 53
       ↓
Application Load Balancer
       ↓
Auto Scaling Group
       ↓
EC2 Web Servers
       ↓
Amazon RDS PostgreSQL
       ↓
Amazon DynamoDB
```

---

## Tasks Completed

### Network Infrastructure
- Created custom VPC
- Configured:
  - Public subnets
  - Private subnets
  - Internet Gateway
  - NAT Gateway
  - Route Tables

### Security Configuration
- Created Security Groups
- Configured:
  - HTTP access
  - HTTPS access
  - SSH access
  - Database connectivity

### Application Load Balancing
- Created Target Group
- Configured Application Load Balancer
- Verified healthy target instances

### Compute Layer Deployment
- Created Launch Template
- Configured EC2 instance settings
- Created Auto Scaling Group
- Attached ASG to Target Group

### DNS Configuration
- Configured Route 53
- Connected domain routing to ALB

### Database Layer
- Created Amazon RDS PostgreSQL database
- Configured secure database access
- Connected EC2 instances to RDS

### NoSQL Integration
- Implemented Amazon DynamoDB
- Designed for session and activity storage

---

## Network Design

| Layer | Purpose |
|---|---|
| Public Subnets | Load Balancer & internet-facing resources |
| Private Subnets | Application & database layer |
| NAT Gateway | Secure outbound internet access |
| Route Tables | Traffic routing configuration |

---

## High Availability Features

- Multi-AZ deployment
- Auto Scaling Group
- Load balancing across instances
- Redundant networking architecture
- Fault-tolerant infrastructure design

---

## Security Features

- VPC network isolation
- Private subnet database deployment
- Security Group-based access control
- Controlled SSH access
- Secure RDS connectivity

---

## Validation Performed

- Verified VPC connectivity
- Tested public and private subnet routing
- Confirmed ALB accessibility
- Verified Target Group health checks
- Tested Auto Scaling Group functionality
- Verified Route 53 DNS routing
- Confirmed EC2-to-RDS database connectivity

---

## Expected Results

- Web application accessible through ALB
- Traffic distributed across EC2 instances
- Infrastructure automatically scales during load
- Database securely accessible from application layer
- Highly available multi-AZ deployment operational

---

## Learning Outcome

This project demonstrates practical knowledge of:

- AWS cloud architecture design
- Highly available infrastructure deployment
- Auto Scaling implementation
- Load balancing concepts
- DNS routing with Route 53
- Relational database integration
- NoSQL database usage
- Cloud networking and security
- Production-grade AWS web application architecture
