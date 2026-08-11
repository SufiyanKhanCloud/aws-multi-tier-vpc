# Architectural Design Principles

## Multi-Availability Zone (AZ) Deployment
To ensure high availability and fault tolerance, the infrastructure is deployed across two Availability Zones (`us-east-1a` and `us-east-1b`). 

- **Redundancy:** If one AZ experiences a service disruption, the Application Load Balancer (ALB) automatically routes incoming traffic to the healthy instances in the second AZ, ensuring continuous service uptime.
- **Auto Scaling:** The Auto Scaling Group (ASG) is configured to maintain a desired capacity of two instances, distributed across these zones to handle traffic spikes and instance failure scenarios.

## Network Security & NAT Gateway
The infrastructure employs a strict segmentation strategy to secure backend application nodes:

- **Isolation:** Backend servers are deployed within **Private Subnets**. These nodes lack public IPv4 addresses, rendering them unreachable from the public internet, which mitigates the risk of direct external attacks.
- **Egress Security:** To allow private instances to fetch OS updates and necessary packages, a **NAT Gateway** is deployed in the public subnet. 
- **IP Masking:** When private instances initiate requests to the internet, the NAT Gateway translates the private source IP to a public IP. This effectively masks the internal topology of the VPC, protecting sensitive server information from direct exposure to the public internet.

## Management Access
- **Bastion Host:** An administrative jump server is deployed in the public subnet. It acts as the single point of entry for secure SSH access. All management operations for the private backend servers are performed by SSH-ing into the Bastion Host and subsequently forwarding the connection to the private instances via private key authentication.
