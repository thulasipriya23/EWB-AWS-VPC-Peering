# 4. VPC Peering Configuration

## Peering Connection Summary

| Setting | Value |
|---|---|
| **Name Tag** | `ewb-a-b-peer` |
| **Region** | `ap-southeast-2` (Sydney) |
| **Account Scope** | Same AWS Account |
| **Requester VPC** | `ewb-vpc-a` (`10.10.0.0/16`) |
| **Accepter VPC** | `ewb-vpc-b` (`10.20.0.0/16`) |
| **Peering Status** | **Active** |
| **DNS Resolution Option** | Not required (tests target private IPv4 addresses directly) |

---

## How VPC Peering Works in This Architecture

1. **Creation & Acceptance:** Even when both VPCs exist in the same AWS account and Region (`ap-southeast-2`), a peering connection starts in `Pending Acceptance` and must be explicitly accepted to become **`Active`**.
2. **Control Plane vs. Data Plane:** An `Active` peering connection alone does not move packets. Traffic flows only when:
   - Subnet route tables on **both** VPCs route traffic to the peering connection ID (`pcx-...`).
   - Security Groups (and Network ACLs) permit the source IP and port/protocol.
3. **Key AWS VPC Peering Limitations Demonstrated:**
   - **Non-Transitive:** If VPC A peers with VPC B and VPC C, VPC B and VPC C cannot communicate through VPC A.
   - **No Edge-to-Edge Routing:** VPC B cannot use `ewb-vpc-a`'s Internet Gateway (`ewb-igw-a`) over the peering connection.
   - **One-to-One:** Changing either peered VPC requires creating a new peering connection.
