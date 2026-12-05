# 1. AWS Architecture Diagram

This project connects two isolated, non-overlapping Amazon VPCs in **`ap-southeast-2` (Sydney)** over a private **VPC Peering** link while exposing only a single hardened entry point (**Bastion Host**) to the internet.

## Visual Architecture (Mermaid)

```mermaid
flowchart TB
    Laptop["Admin Workstation (Laptop)<br/>Local SSH Key + ProxyJump Config"]
    IGW["Internet Gateway (ewb-igw-a)<br/>Attached to VPC A"]

    subgraph VPCA["VPC A: ewb-vpc-a (10.10.0.0/16) — ap-southeast-2"]
        subgraph PubA["Public Subnet A: ewb-a-public (10.10.1.0/24)"]
            Bastion["ewb-bastion<br/>Private IP: 10.10.1.10<br/>Public IP: Enabled<br/>SG: ewb-sg-bastion"]
        end
        subgraph PrivA["Private Subnet A: ewb-a-private (10.10.2.0/24)"]
            AppA["ewb-app-a<br/>Private IP: 10.10.2.10<br/>Public IP: None<br/>SG: ewb-sg-app-a"]
        end
    end

    subgraph VPCB["VPC B: ewb-vpc-b (10.20.0.0/16) — ap-southeast-2 (No IGW)"]
        subgraph PrivB["Private Subnet B: ewb-b-private (10.20.1.0/24)"]
            AppB["ewb-app-b<br/>Private IP: 10.20.1.10<br/>Public IP: None<br/>SG: ewb-sg-app-b"]
        end
    end

    Laptop -- "SSH TCP/22 (Your IP /32)" --> IGW
    IGW --> Bastion
    Bastion -- "SSH TCP/22 (Local VPC Route)" --> AppA
    Bastion -. "SSH TCP/22 via ProxyJump (Over Peering)" .-> AppB
    AppA <-- "Private Traffic / ICMP Echo<br/>VPC Peering: ewb-a-b-peer (Active)" --> AppB
```

---

## Conceptual ASCII Diagram

```text
                     +------------------------------+
                     |      Admin Laptop (Local)    |
                     |   Private Key stays local    |
                     +--------------+---------------+
                                    | SSH (TCP 22)
                                    v
                     +------------------------------+
                     |  Internet Gateway (ewb-igw-a)|
                     +--------------+---------------+
                                    |
   +--------------------------------|--------------------------------+     +----------------------------------+
   | VPC A: ewb-vpc-a (10.10.0.0/16)v     Region: ap-southeast-2     |     | VPC B: ewb-vpc-b (10.20.0.0/16)  |
   |                                                                 |     | (No Internet Gateway)            |
   |  +-----------------------------------------------------------+  |     |                                  |
   |  | Public Subnet A: ewb-a-public (10.10.1.0/24)              |  |     |                                  |
   |  |  +-----------------------------------------------------+  |  |     |                                  |
   |  |  | ewb-bastion | 10.10.1.10 + Public IPv4              |  |  |     |                                  |
   |  |  +------+------------------------------------+---------+  |  |     |                                  |
   |  +---------|------------------------------------|------------+  |     |                                  |
   |            | SSH (local route)                  +---------------+-----+--> SSH via ProxyJump (peering)   |
   |            v                                                    |     |    v                             |
   |  +-----------------------------------------------------------+  |     |  +----------------------------+  |
   |  | Private Subnet A: ewb-a-private (10.10.2.0/24)            |  |     |  | Private Subnet B           |  |
   |  |  +-----------------------------------------------------+  |  |     |  | ewb-b-private              |  |
   |  |  | ewb-app-a   | 10.10.2.10 (No Public IP)             |<-+--+-----+->| (10.20.1.0/24)             |  |
   |  |  +-----------------------------------------------------+  |  | pcx |  |  +----------------------+  |  |
   |  +-----------------------------------------------------------+  |     |  |  | ewb-app-b            |  |  |
   +-----------------------------------------------------------------+     |  |  | 10.20.1.10 (No Pub)  |  |  |
                                                                           |  |  +----------------------+  |  |
                                                                           |  +----------------------------+  |
                                                                           +----------------------------------+
```

---

## Traffic Flows Explained

1. **Administrative Access (`Laptop -> Bastion -> App-A / App-B`):**
   - Your laptop connects over the internet through `ewb-igw-a` to `ewb-bastion` (`10.10.1.10`) on TCP port `22`.
   - Using SSH `ProxyJump`, the bastion opens a **separate internal SSH connection** to `ewb-app-a` (`10.10.2.10`) over VPC A's local route, or to `ewb-app-b` (`10.20.1.10`) over the `ewb-a-b-peer` peering connection.
2. **Application / Verification Traffic (`App-A <-> App-B`):**
   - Traffic between `10.10.2.10` and `10.20.1.10` travels directly over AWS's private backbone through `ewb-a-b-peer`—never traversing the public internet.
3. **Internet Isolation:**
   - `ewb-app-a` and `ewb-app-b` have no public IPv4 addresses and no NAT Gateway.
   - VPC Peering does **not** allow VPC B to use VPC A's Internet Gateway.
