# Evidence & Documentation Visuals Guide

> **Important Distinction:**
> - **Actual AWS Console Evidence (`screenshots/*.jpg`)** shows real screenshots captured from your AWS account (`ap-southeast-2`).
> - **Illustrative Documentation Visuals (`docs/diagrams/*.svg`)** are architecture and procedure diagrams created for project documentation—they are **not** AWS Console screenshots and do not claim test execution.
> - **Security Policy:** Never include `.pem` private keys, passwords, access keys, or tokens.

---

## 1. Actual Uploaded AWS Console Evidence (10 Genuine Screenshots)

| File | What It Actually Proves | Related Checklist Item |
|---|---|---|
| [07-vpc-ewb-vpc-a.jpg](07-vpc-ewb-vpc-a.jpg) | `ewb-vpc-a` (`10.10.0.0/16`) created & Available in `ap-southeast-2` | Supports `01-vpc-list-ap-southeast-2.png` |
| [08-vpc-ewb-vpc-b.jpg](08-vpc-ewb-vpc-b.jpg) | `ewb-vpc-b` (`10.20.0.0/16`) created & Available in `ap-southeast-2` | Supports `01-vpc-list-ap-southeast-2.png` |
| [01-subnet-ewb-a-private.jpg](01-subnet-ewb-a-private.jpg) | `ewb-a-private` created in `ewb-vpc-a` (`ap-southeast-2`) | Partial support for `02-subnets-and-igw.png` |
| [04-subnet-ewb-b-private.jpg](04-subnet-ewb-b-private.jpg) | `ewb-b-private` created in `ewb-vpc-b` | Partial support for `02-subnets-and-igw.png` |
| [02-route-table-ewb-rt-a-public-initial.jpg](02-route-table-ewb-rt-a-public-initial.jpg) | `ewb-rt-a-public` initial local route (`10.10.0.0/16 -> local`) | Intermediate step for `04-route-table-a-public.png` |
| [05-route-table-ewb-rt-a-public-igw.jpg](05-route-table-ewb-rt-a-public-igw.jpg) | `ewb-rt-a-public` updated with `0.0.0.0/0 -> ewb-igw-a` | Intermediate step for `04-route-table-a-public.png` |
| [03-security-group-ewb-sg-bastion-initial.jpg](03-security-group-ewb-sg-bastion-initial.jpg) | `ewb-sg-bastion` created in `ewb-vpc-a` (0 inbound rules) | Intermediate step for `07-security-groups.png` |
| [06-security-group-ewb-sg-bastion-ssh.jpg](06-security-group-ewb-sg-bastion-ssh.jpg) | `ewb-sg-bastion` updated with inbound SSH (TCP 22) | Partial support for `07-security-groups.png` |

---

## 2. Required Submission Evidence Checklist (13 Items)

- [x] `01-vpc-list-ap-southeast-2.png` — **Supported** by `07-vpc-ewb-vpc-a.jpg` (`10.10.0.0/16`) & `08-vpc-ewb-vpc-b.jpg` (`10.20.0.0/16`)
- [ ] `02-subnets-and-igw.png` — **Partial** (Have `ewb-a-private` & `ewb-b-private`; still need `ewb-a-public` and `ewb-igw-a` attached)
- [x] `03-peering-active.png` — **Completed** (`ewb-vpc-peering` / `pcx-07023c2c3c8ff1123` Active between `ewb-vpc-a` & `ewb-vpc-b`)
- [ ] `04-route-table-a-public.png` — **Partial** (Have initial & IGW routes; still need `10.20.0.0/16 -> pcx` & explicit subnet association)
- [ ] `05-route-table-a-private.png` — **Pending** (Capture `ewb-rt-a-private` routes & association to `ewb-a-private`)
- [ ] `06-route-table-b-private.png` — **Pending** (Capture `ewb-rt-b-private` routes & association to `ewb-b-private`)
- [ ] `07-security-groups.png` — **Partial** (Have `ewb-sg-bastion`; still need `ewb-sg-app-a` & `ewb-sg-app-b` inbound rules)
- [ ] `08-ec2-instances-isolation.png` — **Pending** (Capture EC2 Instances showing `ewb-bastion` Public IP and no Public IP on `ewb-app-a`/`ewb-app-b`)
- [ ] `09-test-bastion-and-app-a-ssh.png` — **Not Tested Yet** (Capture terminal output of `ssh ewb-bastion` and `ssh ewb-app-a`)
- [ ] `10-test-forward-ping-app-a-to-b.png` — **Not Tested Yet** (Capture `hostname`, `hostname -I`, `ping -c 4 10.20.1.10` on `ewb-app-a`)
- [ ] `11-test-ssh-app-b-and-reverse-ping.png` — **Not Tested Yet** (Capture `ssh ewb-app-b` and `ping -c 4 10.10.2.10` on `ewb-app-b`)
- [ ] `12-test-controlled-failure-and-recovery.png` — **Not Tested Yet** (Capture ping failure after ICMP removal and recovery after restore)
- [ ] `13-cleanup-verification.png` — **Pending** (Capture post-lab terminated EC2 / deleted VPCs & Billing verification)

---

## 3. Illustrative Documentation Visuals (`docs/diagrams/`)

*(Created as architecture/workflow illustrations only—not AWS Console screenshots.)*

1. [01-vpc-peering-architecture.svg](../docs/diagrams/01-vpc-peering-architecture.svg)
2. [02-subnet-architecture.svg](../docs/diagrams/02-subnet-architecture.svg)
3. [03-route-table-traffic-flow.svg](../docs/diagrams/03-route-table-traffic-flow.svg)
4. [04-security-group-communication.svg](../docs/diagrams/04-security-group-communication.svg)
5. [05-bastion-ssh-flow.svg](../docs/diagrams/05-bastion-ssh-flow.svg)
6. [06-connectivity-testing-procedure.svg](../docs/diagrams/06-connectivity-testing-procedure.svg)
7. [07-aws-cleanup-checklist.svg](../docs/diagrams/07-aws-cleanup-checklist.svg)


