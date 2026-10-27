# 🚀 Engineering Journal: Multi-Environment IaC with Stateful Firewalls

## Introduction
Welcome to the core Infrastructure as Code (IaC) engineering journal for the **Chattter** platform! As an SRE, my goal for this layer is to enforce absolute environmental portability backed by a strict **Zero-Trust Network Architecture**.

This repository logs the evolution of our platform's infrastructure. It details the refactoring of our local prototyping virtualization containers into a hardened cloud layout anchored inside Amazon Web Services (AWS).

---

## 🏗️ Cloud Infrastructure Architecture Topology
To protect our virtual hardware instance from malicious automated web scraping scripts and port vulnerability scans, a stateful layer firewall (**AWS Security Group**) was provisioned directly in front of the compute node. 

Inbound transmission parameters are tightly restricted, dropping all public traffic from the world while white-listing the engineer's exact home network connection line:

```text
       [ PUBLIC INTERNET TRAFFIC ]  ---> [ BLOCKED / PURGED ] (Default Drop Rule)
                    |
 [ Engineer Home Network Connection Node ] 
   (IPv6: 2607:fb92:2506:7e64::/128)
                    |
                    v Passes Verification Loop
    +----------------------------------+

    |    Stateful AWS Security Group   | <-- Enforces TCP Protocol on Port 8080
    +----------------------------------+
                    |
                    v Ingress Channel Clear
    +----------------------------------+

    |   Chattter-Cloud-Prod-Server     | <-- Provisioned on Free-Tier t2.micro Hardware
    +----------------------------------+
                    |
                    v Egress Sync Stream
    +----------------------------------+

    |    AWS S3 Central Log Bucket     | <-- Immutable Telemetry Vault Base Layer
    +----------------------------------+
```

---

## 💾 Core Production Infrastructure Blueprint (`main.tf`)
This configuration establishes our complete target cloud architecture, wrapping the compute blocks cleanly inside stateful security parameter restrictions:

```hcl
# 1. Cloud Provider Requirement Specifications
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "us-west-1"
}

# 2. Stateful Firewall Security Groups
resource "aws_security_group" "chattter_firewall" {
  name        = "chattter-production-firewall"
  description = "SRE Zero-Trust Firewall Rule Matrix for Chattter platform"

  # Inbound Rules (Ingress): White-list specific engineer laptop network coordinates
  ingress {
    description     = "Secure access channel from engineer laptop location"
    from_port       = 8080
    to_port         = 8080
    protocol        = "tcp"
    ipv6_cidr_blocks = ["2607:fb92:2506:7e64:755b:e084:43a8:ffad/128"] 
  }

  # Outbound Rules (Egress): Allow instance to query remote update repositories
  egress {
    description = "Allow complete outbound communication channels to the web"
    from_port   = 0
    to_port     = 0
    protocol    = "-1" 
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "Chattter-Prod-Firewall"
  }
}

# 3. Declarative Virtual Hardware Machine Manifests
resource "aws_instance" "chattter_cloud_server" {
  ami                    = "ami-0cbd40f694b804622" 
  instance_type          = "t2.micro"
  vpc_security_group_ids = [aws_security_group.chattter_firewall.id]

  tags = {
    Name = "Chattter-Cloud-Prod-Server"
  }
}

# 4. Remotely Deployed Persistent Storage Vaults
resource "aws_s3_bucket" "chattter_log_vault" {
  bucket        = "chattter-log-vault-mrowens"
  force_destroy = true

  tags = {
    Name        = "Chattter-Log-Vault"
    Environment = "Production"
  }
}
```

---

## 🧠 SRE Post-Mortem: Stateful IPv6 Routing
*   **The Address Layout Shifting Loop:** Traditional local networks evaluate traffic properties across standard 32-bit IPv4 layout patterns. Modern network service routers frequently allocate dynamic 128-bit IPv6 headers instead.
*   **Precision Host Masking (`/128`):** To enforce the perimeter, the HCL argument matrix was transitioned away from standard `cidr_blocks` mappings onto the dedicated `ipv6_cidr_blocks` arrays. Appending the structural **`/128`** single-host block allocation restriction parameter ensures AWS blocks every other connection packet on the internet except the exact signature matching the developer's laptop node.