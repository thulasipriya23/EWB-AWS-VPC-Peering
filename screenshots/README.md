# Screenshots & Evidence Checklist

> **Security Reminder:** Never upload `.pem` private key contents, AWS passwords, IAM access keys, or secret tokens.

## Uploaded Console Evidence (Cropped)

- [x] `01-subnet-ewb-a-private.jpg` — `ewb-a-private` subnet created in `ewb-vpc-a` (`ap-southeast-2`)
- [x] `02-route-table-ewb-rt-a-public-initial.jpg` — `ewb-rt-a-public` initial local route (`10.10.0.0/16 -> local`)
- [x] `03-security-group-ewb-sg-bastion-initial.jpg` — `ewb-sg-bastion` created in `ewb-vpc-a`
- [x] `04-subnet-ewb-b-private.jpg` — `ewb-b-private` subnet created in `ewb-vpc-b`
- [x] `05-route-table-ewb-rt-a-public-igw.jpg` — `ewb-rt-a-public` updated with `0.0.0.0/0 -> ewb-igw-a`
- [x] `06-security-group-ewb-sg-bastion-ssh.jpg` — `ewb-sg-bastion` updated with inbound SSH (TCP 22) rule

## Remaining Evidence Needed (Pending)

- [ ] `07-vpc-peering-active.png` — Active `ewb-a-b-peer` peering connection
- [ ] `08-route-tables-peering-and-associations.png` — Final `ewb-rt-a-public`, `ewb-rt-a-private`, and `ewb-rt-b-private` peering routes & subnet associations
- [ ] `09-security-groups-app-a-and-b.png` — `ewb-sg-app-a` and `ewb-sg-app-b` rules
- [ ] `10-ec2-instances-isolation.png` — `ewb-bastion` (Public IP) and `ewb-app-a` / `ewb-app-b` (No Public IP)
- [ ] `11-test-ssh-and-ping-results.png` — **Pending:** Live SSH & forward/reverse ping outputs
- [ ] `12-test-controlled-failure-and-recovery.png` — **Pending:** Controlled ICMP rule removal & recovery
- [ ] `13-cleanup-verification.png` — Post-lab cleanup verification
