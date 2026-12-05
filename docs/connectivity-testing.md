# Connectivity Testing Report

## Objective
Verify private communication between two EC2 instances located in separate VPCs.

## Test 1: Before VPC Peering
- Objective: Verify that private communication is unavailable before peering routes are configured.
- Result: Evidence pending.
- Status: Pending verification.

## Test 2: VPC Peering Configuration
- Peering connection: ewb-vpc-peering
- Peering ID: pcx-07023c2c3c8ff1123
- AWS status: Active.

## Test 3: Bastion SSH Access
- Bastion private IP: 10.10.1.10
- Bastion public SSH connection: Not yet successful.
- Status: Pending verification.

## Test 4: Private EC2 Connectivity
- App A: 10.10.2.10
- App B: 10.20.1.10
- Expected test: Private communication using private IP addresses.
- Status: Pending verification.

## Conclusion
The VPCs, subnets, route tables, security groups, EC2 instances, and VPC peering connection have been configured. Connectivity testing remains to be completed and documented with actual results.
