# 2. VPC and Subnet Configuration

All network resources are deployed inside a single AWS account and a single Region: **`ap-southeast-2` (Sydney)**.

## VPC Configuration

| VPC Name | CIDR Block | Tenancy | IPv6 CIDR | Internet Gateway | Purpose |
|---|---|---|---|---|---|
| `ewb-vpc-a` | `10.10.0.0/16` | Default | None | `ewb-igw-a` (Attached) | Hosts the public bastion tier and private `App-A` workload |
| `ewb-vpc-b` | `10.20.0.0/16` | Default | None | None | Isolated private network hosting the `App-B` workload |

### Why Non-Overlapping CIDRs Matter
- `10.10.0.0/16` (VPC A) and `10.20.0.0/16` (VPC B) have zero IP overlap.
- AWS VPC Peering **rejects** or cannot route between VPCs whose CIDR blocks overlap—even if individual subnets appear distinct.

---

## Subnet Configuration

| Subnet Name | VPC | CIDR Block | Type | Auto-Assign Public IPv4 | Hosted Instance |
|---|---|---|---|---|---|
| `ewb-a-public` | `ewb-vpc-a` | `10.10.1.0/24` | Public | Disabled at subnet level (enabled per-instance on Bastion) | `ewb-bastion` (`10.10.1.10`) |
| `ewb-a-private` | `ewb-vpc-a` | `10.10.2.0/24` | Private | Disabled | `ewb-app-a` (`10.10.2.10`) |
| `ewb-b-private` | `ewb-vpc-b` | `10.20.1.0/24` | Private | Disabled | `ewb-app-b` (`10.20.1.10`) |

### What Makes a Subnet "Public" vs. "Private"?
- **Public Subnet (`ewb-a-public`):** Associated with a route table (`ewb-rt-a-public`) that has a `0.0.0.0/0` default route pointing to an Internet Gateway (`ewb-igw-a`).
- **Private Subnets (`ewb-a-private`, `ewb-b-private`):** Have **no** route to an Internet Gateway and no NAT Gateway, keeping `ewb-app-a` and `ewb-app-b` completely unreachable from the public internet.

---

## Internet Gateway

| Resource Name | Attached VPC | Purpose |
|---|---|---|
| `ewb-igw-a` | `ewb-vpc-a` | Enables inbound SSH from the administrator's workstation to `ewb-bastion` and return traffic back out |
