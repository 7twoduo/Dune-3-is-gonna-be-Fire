# 🌍 Geo-Routed Multi-Origin Web Infrastructure on AWS

![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Terraform](https://img.shields.io/badge/terraform-%235835CC.svg?style=for-the-badge&logo=terraform&logoColor=white)
![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E)

## Overview

**Production-style edge routing with CloudFront, Lambda@Edge, Application Load Balancers, and EC2.**

This project deploys a **geo-routed multi-origin web architecture on AWS** using Terraform. 

A user hits a single **CloudFront distribution**, and **Lambda@Edge** decides which backend origin to use based on viewer location metadata. The request is then forwarded to one of two **Application Load Balancers**, which send traffic to separate **EC2 web servers**.



**This demonstrates:**
* CDN and edge routing concepts
* Lambda@Edge origin selection
* Multi-origin CloudFront design
* Load balancing with ALB target groups
* Public VPC networking on AWS
* Infrastructure as Code with Terraform

---

## DEMO

**USA**
> 🎥 `Rec1.AWS.1.mp4`

**BRAZIL**
> 🎥 `Rec2.BR.1.mp4`

---

## What this builds

* ✅ A custom **VPC**
* ✅ **2 public subnets** across different Availability Zones
* ✅ An **Internet Gateway** and route table for public access
* ✅ Security groups for **ALB** and **EC2**
* ✅ **2 EC2 instances** serving different web pages
* ✅ **2 Application Load Balancers**
* ✅ **2 target groups** with health checks
* ✅ A **Lambda@Edge** function for geo-based origin routing
* ✅ A **CloudFront distribution** with custom cache/origin request policies
* ✅ A default `.cloudfront.net` endpoint for global access

---

## CORE AWS RESOURCES

| Service | Role in Architecture |
| :--- | :--- |
| **Amazon CloudFront** | Global CDN and primary entry point. |
| **AWS Lambda@Edge** | Executes routing logic at edge locations based on viewer geography. |
| **Application Load Balancer (ALB)** | Distributes traffic to the designated regional EC2 targets. |
| **Amazon EC2** | Hosts the web servers/applications for the specific regions. |
| **Amazon VPC** | Provides the isolated network infrastructure, subnets, and routing. |

---

## PROJECT STRUCTURE

```text
.
├── build/
│   └── geo_router.zip
├── lambda/
│   └── geo_router.js.tftpl
├── scripts/
│   ├── ec2-webpage.sh
│   ├── ec2-webpage2.sh
│   └── quick-run.sh
├── .gitignore
├── README.md
├── main.tf
├── output.tf
├── terraform.lock.hcl
└── var.tf
