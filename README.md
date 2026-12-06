# AWS VPC Peering Project

A professional, beginner-friendly AWS networking project demonstrating private cross-VPC communication between two non-overlapping Amazon VPCs (`ewb-vpc-a` and `ewb-vpc-b`) in **Asia Pacific (Sydney) — `ap-southeast-2`**, administered securely through a single **Bastion Host** using **SSH ProxyJump**.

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
| **SSH & Ping Connectivity Tests** | **Not Tested Yet** (awaiting actual test execution and terminal evidence) |

> **Evidence vs. Illustrations Notice:**
> - **Actual Uploaded AWS Console Evidence:** 8 genuine setup screenshots are preserved in [screenshots/](screenshots/) and tracked in [screenshots/README.md](screenshots/README.md).
> - **Illustrative Documentation Diagrams:** 7 AWS-style architecture and workflow diagrams are provided in `docs/diagrams/` purely as **Illustrative Diagram — Not Actual AWS Console Evidence**.
> - **Connectivity Testing:** SSH and ICMP ping tests remain **Not Tested Yet** until real outputs are captured.

---

## Illustrative Architecture & Workflow Diagrams (`docs/diagrams/`)

*(Each labeled: **Illustrative Diagram — Not Actual AWS Console Evidence**.)*

1. [VPC Peering Architecture Diagram](docs/diagrams/01-vpc-peering-architecture.svg)
2. [Subnet Architecture Diagram](docs/diagrams/02-subnet-architecture.svg)
3. [Route Table Traffic Flow Diagram](docs/diagrams/03-route-table-traffic-flow.svg)
4. [Security Group Communication Diagram](docs/diagrams/04-security-group-communication.svg)
5. [Bastion Host SSH Connection Flow Diagram](docs/diagrams/05-bastion-ssh-flow.svg)
6. [Forward & Reverse Connectivity Testing Procedure Diagram](docs/diagrams/06-connectivity-testing-procedure.svg)
7. [AWS Resource Cleanup Checklist Visual](docs/diagrams/07-aws-cleanup-checklist.svg)

---

## Documentation & Evidence Index

| Resource | Purpose |
|---|---|
| [index.html](index.html) | Mobile-friendly project status website |
| [screenshots/README.md](screenshots/README.md) | Actual uploaded AWS screenshots (8 files) & 13-item evidence checklist |
| [docs/01-architecture.md](docs/01-architecture.md) | AWS architecture overview and traffic flows |
| [docs/02-vpc-and-subnets.md](docs/02-vpc-and-subnets.md) | VPC, subnet, Internet Gateway, and CIDR allocation |
| [docs/03-route-tables.md](docs/03-route-tables.md) | Route table entries, associations, and routing rationale |
| [docs/04-vpc-peering.md](docs/04-vpc-peering.md) | Active VPC peering configuration and limits |
| [docs/05-bastion-host.md](docs/05-bastion-host.md) | Bastion host and key-safe SSH ProxyJump guide |
| [docs/06-security-groups.md](docs/diagrams/04-security-group-communication.svg) / [docs/06-security-groups.md](docs/06-security-groups.md) | Security group rules and stateful firewall behavior |
| [docs/07-ec2-instances.md](docs/07-ec2-instances.md) | EC2 instance details and private host isolation |
| [docs/08-connectivity-testing.md](docs/08-connectivity-testing.md) | Connectivity testing procedures (**Not Tested Yet**) |
| [docs/09-conclusion.md](docs/09-conclusion.md) | Project conclusion and key architectural takeaways |

---

## Security & Hygiene Policy

- **No Secrets Committed:** Contains **no** AWS passwords, IAM access keys, secret keys, session tokens, or `.pem` private key files.
- **Private Hosts Isolated:** `ewb-app-a` and `ewb-app-b` have no public IPv4 addresses and no internet routes.
