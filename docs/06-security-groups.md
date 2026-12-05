# 6. Security Group Configuration

Security groups act as **stateful virtual firewalls** at the EC2 network interface level. Outbound rules use the default allow-all rule, and return traffic for permitted inbound requests is allowed automatically. Default allow-all Network ACLs are retained.

| Security Group | VPC | Type / Protocol | Port / ICMP Type | Source | Purpose |
|---|---|---|---|---|---|
| `ewb-sg-bastion` | `ewb-vpc-a` | SSH (TCP) | `22` | `<ADMIN_PUBLIC_IP>/32` | Allows SSH only from the admin public IP |
| `ewb-sg-app-a` | `ewb-vpc-a` | SSH (TCP) | `22` | `10.10.1.10/32` | Allows SSH only from `ewb-bastion` |
| `ewb-sg-app-a` | `ewb-vpc-a` | Custom ICMP - IPv4 | Echo Request (`Type 8, Code 0`) | `10.20.1.10/32` | Allows reverse ping from `ewb-app-b` |
| `ewb-sg-app-b` | `ewb-vpc-b` | SSH (TCP) | `22` | `10.10.1.10/32` | Allows SSH ProxyJump only from `ewb-bastion` |
| `ewb-sg-app-b` | `ewb-vpc-b` | Custom ICMP - IPv4 | Echo Request (`Type 8, Code 0`) | `10.10.2.10/32` | Allows forward ping from `ewb-app-a` |
