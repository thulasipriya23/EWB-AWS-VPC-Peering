# AWS VPC Peering Project

A beginner-friendly, professional AWS networking project demonstrating private cross-VPC communication between two non-overlapping Amazon VPCs (`ewb-vpc-a` and `ewb-vpc-b`) in **Asia Pacific (Sydney) — `ap-southeast-2`**, administered securely through a single **Bastion Host** using **SSH ProxyJump**.

---

## Project Summary & Current Status

| Component | Configuration / Status |
|---|---|
| **AWS Region** | `ap-southeast-2` (Sydney) |
| **VPC A** | `ewb-vpc-a` (`10.10.0.0/16`) — Configured |
| **VPC B** | `ewb-vpc-b` (`10.20.0.0/16`) — Configured |
| **Subnets** | Public A (`10.10.1.0/24`), Private A (`10.10.2.0/24`), Private B (`10.20.1.0/24`) — Configured |
| **EC2 Instances** | `ewb-bastion` (`10.10.1.10`, Public IP enabled), `ewb-app-a` (`10.10.2.10`, Private), `ewb-app-b` (`10.20.1.10`, Private) — Configured |
| **VPC Peering (`ewb-a-b-peer`)** | **Active** (`ewb-vpc-a` ↔ `ewb-vpc-b`) |
| **Route Tables** | Peering routes configured across public and private route tables |
| **Security Groups** | Least-privilege SSH and ICMP rules configured |
| **SSH & Ping Connectivity Tests** | **Pending** (awaiting actual test execution and evidence) |

> **Verification Notice:** Infrastructure, peering, routing, and security group rules are configured, **however SSH and ICMP ping connectivity tests are still `Pending`** until real terminal outputs and screenshots are captured.

---

## Repository Structure

| File | Contents |
|---|---|
| [README.md](README.md) | Project overview, deployment status, and documentation index |
| [docs/01-architecture.md](docs/01-architecture.md) | AWS architecture diagram (Mermaid + ASCII) and traffic flow design |
| [docs/02-vpc-and-subnets.md](docs/02-vpc-and-subnets.md) | VPC, subnet, Internet Gateway, and CIDR allocation documentation |
| [docs/03-route-tables.md](docs/03-route-tables.md) | Route table entries, subnet associations, and routing rationale |
| [docs/04-vpc-peering.md](docs/04-vpc-peering.md) | Active VPC peering configuration and AWS peering constraints |
| [docs/05-bastion-host.md](docs/05-bastion-host.md) | Bastion host architecture and key-safe SSH ProxyJump guide |
| [docs/06-security-groups.md](docs/06-security-groups.md) | Security group inbound/outbound rules and stateful firewall logic |
| [docs/07-ec2-instances.md](docs/07-ec2-instances.md) | EC2 instance specifications, IP plan, and isolation details |
| [docs/08-connectivity-testing.md](docs/08-connectivity-testing.md) | Step-by-step SSH/ping test procedures & **Pending** results tracker |
| [screenshots/README.md](screenshots/README.md) | Required screenshot checklist for project evidence |
| [docs/09-conclusion.md](docs/09-conclusion.md) | Project conclusion, key learnings, and architecture takeaways |

---

## Security & Hygiene Policy

- **No Secrets Committed:** This repository intentionally contains **no** AWS passwords, IAM access keys, secret keys, session tokens, or `.pem` private key files.
- **Private Workloads Stay Private:** `ewb-app-a` and `ewb-app-b` have no public IPv4 addresses and no internet routes.
- **No Key Copying:** SSH authentication uses local `ProxyJump` so the private key stays strictly on the administrator's workstation.
