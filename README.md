# Multi-Tier AWS VPC Infrastructure

This project demonstrates the deployment of a resilient, multi-tier VPC architecture on AWS. The design isolates application logic in private subnets, utilizing load balancing and auto-scaling to maintain service availability across multiple Availability Zones.

## Architecture Specification
- **Network:** Custom VPC with split public and private subnets across two AZs (us-east-1a, us-east-1b).
- **Compute:** Auto Scaling Group (ASG) maintaining a capacity of two t3.micro Ubuntu instances.
- **Access Control:** 
    - Public: Application Load Balancer (ALB) and NAT Gateways.
    - Private: Backend application servers with no public IP addresses.
    - Management: Bastion Host (Jump Server) required for administrative SSH access to private nodes.
- **Routing:** Layer 7 Load Balancing with target group integration on port 8000.

## Deployment Procedure
1. **Network Provisioning:** Define VPC, subnets, and internet/NAT gateways.
2. **Compute Configuration:** Initialize Launch Template and define ASG parameters.
3. **Connectivity:** Configure Bastion Host security groups to restrict SSH access.
4. **Application Host:** Execute internal web server via Python 3 on isolated instances.
5. **Traffic Flow:** Map ALB listeners to target groups for external traffic routing.

## Visual Verification

| VPC Resource Map | AWS Infrastructure Stack |
| :--- | :--- |
| ![VPC Resource Map](./assets/1vpc-resource-map.png) | ![EC2 Instances & Load Balancer](./assets/2ec2-tg-lb.png) |

| Backend Execution | Live Application Result |
| :--- | :--- |
| ![Terminal Server Log](./assets/3terminal-ss.png) | ![Browser Money Shot](./assets/4browser-ss.png) |

## Security Posture
- Application nodes are fully isolated from inbound public internet traffic.
- NAT Gateways facilitate outbound updates without exposing private instances.
- Bastion Host serves as a hardened gateway for infrastructure management.
