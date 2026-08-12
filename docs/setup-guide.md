# Infrastructure Setup Guide

This guide outlines the step-by-step configuration of the multi-tier VPC environment.

## 1. VPC & Networking
1.  Create a custom VPC (`devops-vpc`).
2.  Provision public and private subnets across two Availability Zones (`us-east-1a`, `us-east-1b`).
3.  Deploy Internet Gateway (IGW) and configure NAT Gateways in the public subnets to provide internet access to the private tier.
4.  Configure Route Tables to direct public traffic to the IGW and private outbound traffic to the NAT Gateways.

## 2. Compute (ASG)
1.  **Launch Template:** Create a template using Ubuntu 26.04 (`t3.micro`), specifying the `your-key.pem` key pair.
2.  **Security Group:** Define a group allowing `SSH (22)` and `Custom TCP (8000)` for application traffic.
3.  **ASG Configuration:** 
    - Select the private subnets.
    - Set Desired Capacity: 2, Min: 1, Max: 4.
    - Attach the Launch Template created in step 1.

## 3. Bastion Host Deployment
1.  Launch an EC2 instance in a public subnet.
2.  Enable "Auto-assign Public IP" to allow external SSH access.
3.  Configure Security Group to permit SSH traffic only from trusted IPs.

## 4. Application Deployment
Once the private instances are running:
1.  **SSH into Bastion:** `ssh -i <key.pem> ubuntu@<bastion-public-ip>`
2.  **SCP Key to Bastion:** `scp -i <key.pem> <key.pem> ubuntu@<bastion-public-ip>:/home/ubuntu/`
3.  **Access Private Node:** `ssh -i <key.pem> ubuntu@<private-instance-ip>`
4.  **Host App:** Create `index.html` and execute `python3 -m http.server 8000`.

## 5. Load Balancer Configuration
1.  Create an **Application Load Balancer (ALB)** in the public subnets.
2.  Define a **Target Group** (`devops`) targeting Port `8000` on the private EC2 instances.
3.  Configure ALB Listeners to accept HTTP traffic on Port `80` and forward to the `devops` target group.
4.  Ensure ALB Security Group permits inbound traffic from `0.0.0.0/0` on Port `80`.
