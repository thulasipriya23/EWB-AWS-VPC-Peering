# 8. Connectivity Testing Instructions & Results Tracker

> **Status Notice:** **All SSH and ICMP ping tests below are currently `Pending`.** No test is marked passed until actual terminal outputs and screenshots are captured.

| Test ID | Test Name | Source -> Target | Status | Recorded Result |
|---|---|---|---|---|
| **Test 01** | Baseline (Pre-Peering) | `ewb-app-a` -> `10.20.1.10` | **Pending** | *Awaiting evidence* |
| **Test 02** | Forward Ping (Post-Peering) | `ewb-app-a` -> `10.20.1.10` | **Pending** | *Awaiting evidence* |
| **Test 03** | Reverse Ping (Return Path) | `ewb-app-b` -> `10.10.2.10` | **Pending** | *Awaiting evidence* |
| **Test 04** | Private SSH via Bastion | Laptop -> `ewb-bastion` -> `ewb-app-b` | **Pending** | *Awaiting evidence* |
| **Test 05** | Public IP Isolation Check | EC2 Console (`ewb-app-a`, `ewb-app-b`) | **Pending** | *Awaiting evidence* |
| **Test 06** | Controlled ICMP Failure & Recovery | Modify `ewb-sg-app-b` ICMP rule, test, restore | **Pending** | *Awaiting evidence* |

## Testing Commands (To Run & Capture)
1. **Bastion & App-A:** `ssh ewb-bastion` (then `exit`), then `ssh ewb-app-a`.
2. **Forward Ping (`ewb-app-a`):** `hostname && hostname -I && ping -c 4 10.20.1.10`
3. **Private SSH (`Laptop`):** `ssh ewb-app-b`
4. **Reverse Ping (`ewb-app-b`):** `hostname && hostname -I && ping -c 4 10.10.2.10`
5. **Controlled Failure:** Temporarily remove `ewb-sg-app-b` inbound ICMP (`10.10.2.10/32`), confirm ping stops, restore rule, confirm ping resumes.
