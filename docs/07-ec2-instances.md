# 7. EC2 Instance Details

All three EC2 instances are deployed in **`ap-southeast-2` (Sydney)** using **Amazon Linux 2023**, a small x86 instance type (e.g., `t3.micro`), and a shared key pair stored locally only (never uploaded to EC2 or Git).

| Name Tag | Role | VPC | Subnet | Private IPv4 | Public IPv4 | Security Group | Instance ID |
|---|---|---|---|---|---|---|---|
| `ewb-bastion` | Public Jump Host | `ewb-vpc-a` | `ewb-a-public` (`10.10.1.0/24`) | `10.10.1.10` | **Enabled** (`<Record Actual IP>`) | `ewb-sg-bastion` | `<Record i-...>` |
| `ewb-app-a` | Private App Server A | `ewb-vpc-a` | `ewb-a-private` (`10.10.2.0/24`) | `10.10.2.10` | **None (Disabled)** | `ewb-sg-app-a` | `<Record i-...>` |
| `ewb-app-b` | Private App Server B | `ewb-vpc-b` | `ewb-b-private` (`10.20.1.0/24`) | `10.20.1.10` | **None (Disabled)** | `ewb-sg-app-b` | `<Record i-...>` |
