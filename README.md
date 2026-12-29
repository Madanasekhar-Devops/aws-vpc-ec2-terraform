# AWS VPC and EC2 Infrastructure using Terraform

This repository contains Terraform configuration files (`main.tf`) to automate the provisioning of a custom Virtual Private Cloud (VPC) and EC2 infrastructure on Amazon Web Services (AWS).

## 🏗 Architecture Overview

* **Cloud Provider:** AWS
* **Infrastructure as Code:** Terraform
* **Core Components Provisioned:**
  * Custom VPC with configurable CIDR block
  * Public and Private Subnets across Availability Zones
  * Internet Gateway (IGW) and Route Tables for internet access
  * Security Groups allowing SSH (Port 22) and HTTP (Port 80) traffic
  * Amazon Linux EC2 Instance(s)

---## Architecture Diagram

![AWS VPC and EC2 Architecture](architecture.png.jpg)



## 🛠 Prerequisites

Before running this Terraform code, ensure you have the following installed and configured:

1. [Terraform](https://hashicorp.com) (v1.0+)
2. [AWS CLI](https://amazon.com) configured with valid IAM credentials (`aws configure`)
3. An active AWS Account and an existing EC2 Key Pair (if connecting via SSH)

---

## 🚀 How to Deploy

Follow these steps to spin up the infrastructure:

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd aws-vpc-ec2-terraform
   ```

2. **Initialize Terraform:**
   Downloads the required AWS provider plugins.
   ```bash
   terraform init
   ```

3. **Review the Execution Plan:**
   Checks what resources Terraform will create before making any changes.
   ```bash
   terraform plan
   ```

4. **Apply the Configuration:**
   Creates the VPC, subnets, security groups, and EC2 instance on AWS.
   ```bash
   terraform apply -auto-approve
   ```

---

## 🧹 Clean Up (Destroy Resources)

To avoid unnecessary AWS charges, destroy the created resources when you are done testing:

```bash
terraform destroy -auto-approve
```

---

## 👨‍💻 Author

**Madanasekhar**  
Multi-Cloud DevOps Engineer (AWS | Terraform | Kubernetes | Linux)
