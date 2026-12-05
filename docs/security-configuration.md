# Security Configuration

## Bastion Security Group
- Name: ewb-sg-bastion
- Inbound: SSH (TCP 22) from administrator's public IP (/32).
- Outbound: Allow all traffic.

## Application Security Group A
- Name: ewb-sg-app-a
- Inbound SSH (TCP 22): 10.10.1.10/32
- Inbound ICMP Echo Request: 10.20.1.10/32
- Outbound: Allow all traffic.

## Application Security Group B
- Name: ewb-sg-app-b
- Inbound SSH (TCP 22): 10.10.1.10/32
- Inbound ICMP Echo Request: 10.10.2.10/32
- Outbound: Allow all traffic.

## Security Notes
- Private application instances do not have public IPv4 addresses.
- Bastion SSH access is restricted to the administrator's public IP.
- Never upload private SSH keys (.pem), AWS credentials, passwords, or tokens to GitHub.
- Verify connectivity before declaring the project tests successful.
