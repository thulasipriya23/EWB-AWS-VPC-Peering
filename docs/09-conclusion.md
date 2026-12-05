# 9. Project Conclusion

This project deploys a multi-VPC architecture in **`ap-southeast-2` (Sydney)** connecting **`ewb-vpc-a` (`10.10.0.0/16`)** and **`ewb-vpc-b` (`10.20.0.0/16`)** over an active **VPC Peering** link (`ewb-a-b-peer`).

- **Configured Infrastructure:** VPCs, subnets, Internet Gateway, route tables with peering routes, security groups, and EC2 instances (`ewb-bastion`, `ewb-app-a`, `ewb-app-b`).
- **Connectivity Verification:** **Pending** (awaiting live SSH and ping test evidence).
- **Key Takeaways:** Non-overlapping CIDRs are mandatory; peering requires symmetrical routes on both sides plus a peering route on `ewb-rt-a-public` for Bastion `ProxyJump`; peering is non-transitive and does not share VPC A's Internet Gateway.
