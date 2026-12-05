# 5. Bastion Host Documentation

## Purpose of the Bastion Host

`ewb-bastion` (`10.10.1.10`) is the **single public administrative entry point** for this environment. Instead of assigning public IPv4 addresses to `ewb-app-a` and `ewb-app-b`, administrators connect first to `ewb-bastion` and jump privately from there.

| Attribute | Value |
|---|---|
| **Instance Name** | `ewb-bastion` |
| **Region** | `ap-southeast-2` (Sydney) |
| **VPC / Subnet** | `ewb-vpc-a` / `ewb-a-public` (`10.10.1.0/24`) |
| **Private IPv4** | `10.10.1.10` |
| **Public IPv4** | Enabled (auto-assigned at launch) |
| **Security Group** | `ewb-sg-bastion` |
| **OS / Login User** | Amazon Linux 2023 (`ec2-user`) |

## Secure Access Using SSH `ProxyJump` (No Key Copying)

**Best Practice:** Never upload or paste your `.pem` private key onto `ewb-bastion`. OpenSSH `ProxyJump` keeps the private key strictly on your local laptop.

```sshconfig
Host ewb-bastion
    HostName <BASTION_PUBLIC_IP>
    User ec2-user
    IdentityFile <PATH_TO_LOCAL_PEM_FILE>
    IdentitiesOnly yes

Host ewb-app-a
    HostName 10.10.2.10
    User ec2-user
    IdentityFile <PATH_TO_LOCAL_PEM_FILE>
    IdentitiesOnly yes
    ProxyJump ewb-bastion

Host ewb-app-b
    HostName 10.20.1.10
    User ec2-user
    IdentityFile <PATH_TO_LOCAL_PEM_FILE>
    IdentitiesOnly yes
    ProxyJump ewb-bastion
```

When you connect to `ewb-app-b` via `ProxyJump`, `ewb-app-b` sees the source IP as `10.10.1.10` (the bastion's private IP).
