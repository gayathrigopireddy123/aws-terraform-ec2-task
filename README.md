# aws-terraform-ec2-task
# AWS EC2 Deployment – Manual & Terraform

## Task Overview
In this task, I learned AWS basic concepts and launched an EC2 instance in two ways:
1. Manually using AWS Console  
2. Automatically using Terraform  

The goal of this task is to understand how cloud infrastructure works and how Infrastructure as Code helps in automation.

---

## AWS Core Concepts (Basic Understanding)

- **AWS (Amazon Web Services):**  
  A cloud platform that provides servers, storage, and other services over the internet.

- **EC2 (Elastic Compute Cloud):**  
  A virtual server in AWS used to run applications.

- **AMI (Amazon Machine Image):**  
  An OS image used to launch an EC2 instance (example: Ubuntu).

- **Instance Type:**  
  Defines CPU, RAM, and performance of the instance (example: t2.micro).

- **Security Group:**  
  Acts as a firewall to allow or deny traffic.

- **Key Pair:**  
  Used to securely connect to the EC2 instance using SSH.

---

## Manual EC2 Instance Creation (AWS Console)

Steps I followed:
1. Logged into AWS Management Console
2. Opened the EC2 service
3. Clicked on **Launch Instance**
4. Selected **Ubuntu AMI**
5. Chose **t2.micro** instance type
6. Created and selected a key pair
7. Configured security group (allowed SSH)
8. Launched the EC2 instance
9. Verified the instance was running

This helped me understand how EC2 works internally using the AWS UI.

---

## EC2 Instance Creation Using Terraform

Terraform helps us create infrastructure using code instead of manual steps.

Steps I followed:
1. Installed Terraform on my system
2. Created a project folder
3. Created `provider.tf` to define AWS provider and region
4. Created `main.tf` to define EC2 resource
5. Ran the following Terraform commands:
   - `terraform init`
   - `terraform plan`
   - `terraform apply`
6. Verified the EC2 instance in AWS Console

Using Terraform made the process faster and reusable.

---

## Tools Used
- AWS EC2
- Terraform
- GitHub
- Loom

---

## Conclusion
Through this task, I learned the difference between manual infrastructure creation and Infrastructure as Code using Terraform. Terraform makes cloud resource creation easy, consistent, and automated.

