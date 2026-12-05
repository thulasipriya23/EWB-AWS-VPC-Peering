# Required Screenshots & Evidence Checklist

Save captured screenshots in `screenshots/` without any `.pem` keys, passwords, or AWS access keys visible.

- [ ] `01-vpc-list-ap-southeast-2.png` — `ewb-vpc-a` (`10.10.0.0/16`) and `ewb-vpc-b` (`10.20.0.0/16`) in `ap-southeast-2`
- [ ] `02-subnets-and-igw.png` — Subnets (`10.10.1.0/24`, `10.10.2.0/24`, `10.20.1.0/24`) and `ewb-igw-a`
- [ ] `03-peering-active.png` — `ewb-a-b-peer` showing **Active** status
- [ ] `04-route-table-a-public.png` — `ewb-rt-a-public` routes + subnet association
- [ ] `05-route-table-a-private.png` — `ewb-rt-a-private` routes + subnet association
- [ ] `06-route-table-b-private.png` — `ewb-rt-b-private` routes + subnet association
- [ ] `07-security-groups.png` — Inbound rules for `ewb-sg-bastion`, `ewb-sg-app-a`, `ewb-sg-app-b`
- [ ] `08-ec2-instances-isolation.png` — `ewb-bastion` (Public IP) and `ewb-app-a` / `ewb-app-b` (No Public IP)
- [ ] `09-test-bastion-and-app-a-ssh.png` — **Pending**
- [ ] `10-test-forward-ping-app-a-to-b.png` — **Pending**
- [ ] `11-test-ssh-app-b-and-reverse-ping.png` — **Pending**
- [ ] `12-test-controlled-failure-and-recovery.png` — **Pending**
- [ ] `13-cleanup-verification.png` — Resource & billing cleanup proof
