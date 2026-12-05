# 3. Route Table Configuration

Every subnet is **explicitly associated** with a dedicated custom route table so routing behavior is predictable and auditable. All three route tables have their peering routes configured.

---

## 1. Public Route Table A — `ewb-rt-a-public`
- **VPC:** `ewb-vpc-a` (`10.10.0.0/16`)
- **Explicit Subnet Association:** `ewb-a-public` (`10.10.1.0/24`)

| Destination CIDR | Target | Purpose |
|---|---|---|
| `10.10.0.0/16` | `local` | Enables `ewb-bastion` to communicate with `ewb-app-a` inside VPC A |
| `0.0.0.0/0` | `ewb-igw-a` | Allows internet SSH traffic between your laptop and `ewb-bastion` |
| `10.20.0.0/16` | `ewb-a-b-peer` (`pcx-...`) | Allows `ewb-bastion` to reach `ewb-app-b` in VPC B during SSH `ProxyJump` |

> **Why does the public subnet need the `10.20.0.0/16` peering route?**  
> Because `ProxyJump` makes `ewb-bastion` initiate a TCP connection to `10.20.1.10`. Without `10.20.0.0/16 -> pcx`, traffic would fall back to `0.0.0.0/0` (`ewb-igw-a`) and fail. By longest-prefix match, `10.20.0.0/16` overrides `0.0.0.0/0`.

---

## 2. Private Route Table A — `ewb-rt-a-private`
- **VPC:** `ewb-vpc-a` (`10.10.0.0/16`)
- **Explicit Subnet Association:** `ewb-a-private` (`10.10.2.0/24`)

| Destination CIDR | Target | Purpose |
|---|---|---|
| `10.10.0.0/16` | `local` | Allows communication within VPC A (including `ewb-bastion` <-> `ewb-app-a`) |
| `10.20.0.0/16` | `ewb-a-b-peer` (`pcx-...`) | **Forward path** for `ewb-app-a` (`10.10.2.10`) to reach `ewb-app-b` (`10.20.1.10`) |

---

## 3. Private Route Table B — `ewb-rt-b-private`
- **VPC:** `ewb-vpc-b` (`10.20.0.0/16`)
- **Explicit Subnet Association:** `ewb-b-private` (`10.20.1.0/24`)

| Destination CIDR | Target | Purpose |
|---|---|---|
| `10.20.0.0/16` | `local` | Default local routing within VPC B |
| `10.10.0.0/16` | `ewb-a-b-peer` (`pcx-...`) | **Return path** so `ewb-app-b` can send replies back to `ewb-app-a` and `ewb-bastion` |

> **Routing Symmetry Rule:** A peering route on only one side is insufficient. Both VPC A and VPC B route tables must point to `ewb-a-b-peer` for request and reply packets to complete the round trip.
