# AWS VPC Peering Architecture

## 1. VPC Configuration

### VPC A
- Name: ewb-vpc-a
- CIDR: 10.10.0.0/16
- VPC ID: vpc-06db50a8ff8ff8fa8

### VPC B
- Name: ewb-vpc-b
- CIDR: 10.20.0.0/16
- VPC ID: vpc-0e88e3acdde454019

The CIDR blocks do not overlap.

## 2. Subnet Configuration

| Subnet | VPC | CIDR |
|---|---|---|
| ewb-a-public | VPC A | 10.10.1.0/24 |
| ewb-a-private | VPC A | 10.10.2.0/24 |
| ewb-b-private | VPC B | 10.20.1.0/24 |

## 3. Internet Gateway
- Name: ewb-igw-a
- ID: igw-03be4a6993ee11052
- Attached to: VPC A

## 4. VPC Peering
- Name: ewb-vpc-peering
- ID: pcx-07023c2c3c8ff1123
- Requester: VPC A
- Accepter: VPC B
- Status: Active

## 5. EC2 Instances

| Instance | Private IP | Role |
|---|---|---|
| ewb-bastion | 10.10.1.10 | Bastion host |
| ewb-app-a | 10.10.2.10 | Private EC2 in VPC A |
| ewb-app-b | 10.20.1.10 | Private EC2 in VPC B |

Both application instances have no public IPv4 address.

## 6. Route Tables

- ewb-rt-a-public: 10.10.0.0/16 local, 0.0.0.0/0 via Internet Gateway, 10.20.0.0/16 via VPC Peering.
- ewb-rt-a-private: 10.10.0.0/16 local, 10.20.0.0/16 via VPC Peering.
- ewb-rt-b-private: 10.20.0.0/16 local, 10.10.0.0/16 via VPC Peering.

## 7. Connectivity Verification
SSH and private EC2-to-EC2 connectivity tests are still pending successful verification. Add screenshots and actual test results after completing them.
