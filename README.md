# AWS Custom VPC Architecture (Multi-AZ Public & Private Subnets)

A segmented Amazon Web Services (AWS) Virtual Private Cloud (VPC) architecture designed for high availability, network isolation, and controlled internet connectivity. The environment spans two Availability Zones and includes **1 VPC**, **2 Public Subnets**, **2 Private Subnets**, **4 EC2 Instances**, **2 NAT Gateways**, **1 Internet Gateway (IGW)**, and **4 Route Tables**.

---

## Architecture Diagram

[AWS Custom VPC Architecture 

<img width="2688" height="1512" alt="Gemini_Generated_Image_y2e0l2y2e0l2y2e0" src="https://github.com/user-attachments/assets/febb8f51-043b-4d0a-984f-7103eaf012e7" />


---

## Network Design & Architecture Overview

- **VPC Isolation:** Built a custom VPC with a dedicated CIDR block (e.g., `10.0.0.0/16`) to separate resources from default network boundaries.
- **Multi-AZ High Availability:** Split public and private subnets across two Availability Zones (e.g., AZ-1 and AZ-2) so workloads remain resilient against single-AZ disruptions.
- **Public Subnets (2):** Connected via route tables to an **Internet Gateway (IGW)**, allowing public-facing EC2 instances and Bastion/Jump hosts to communicate with the internet.
- **Private Subnets (2):** Isolated from direct inbound internet traffic. Outbound traffic (such as OS updates and package installations) is routed through **NAT Gateways** placed in the public subnets.

---

## AWS Components Summary

| Component | Count | Purpose & Technical Role |
| :--- | :---: | :--- |
| **VPC** | 1 | Logical network boundary with custom IPv4 CIDR allocation (`10.0.0.0/16`) |
| **Public Subnets** | 2 | Subnets with a route to the IGW for internet-reachable resources (`10.0.1.0/24`, `10.0.2.0/24`) |
| **Private Subnets** | 2 | Non-public subnets for internal/backend workloads (`10.0.11.0/24`, `10.0.12.0/24`) |
| **EC2 Instances** | 4 | Compute instances distributed across public and private subnets |
| **NAT Gateways** | 2 | Managed network address translation devices enabling outbound internet access from private subnets |
| **Internet Gateway** | 1 | Provides public internet access at the VPC edge for associated public subnets |
| **Route Tables** | 4 | Controls traffic forwarding rules (`0.0.0.0/0` and `local` routes) across subnets |

---

## Routing & Traffic Flow

1. **Public Route Configuration:** Directs default outbound traffic (`0.0.0.0/0`) to the **Internet Gateway (IGW)** while keeping intra-VPC traffic on the `local` route.
2. **Private Route Configuration:** Directs default outbound traffic (`0.0.0.0/0`) from private subnets to the corresponding **NAT Gateway** rather than exposing private instances directly to the internet.
3. **Administrative Access (Bastion Pattern):** Public EC2 instances can serve as jump/bastion hosts to securely reach private EC2 instances over internal network paths, paired with least-privilege **Security Group** rules.

---

## Repository Structure

```text
├── README.md
└── screenshots/
    ├── architecture-diagram.png
    ├── vpc.png
    ├── subnets.png
    ├── igw.png
    ├── nat-gateways.png
    ├── route-tables.png
    └── ec2-instances.png
