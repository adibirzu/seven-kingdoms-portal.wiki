# GOAD Active Directory Lab

The Seven Kingdoms Portal integrates with [GOADv3](https://github.com/Orange-Cyberdefense/GOAD) (Game of Active Directory) — a vulnerable multi-domain Active Directory environment themed after Game of Thrones.

## Domain Architecture

```
                    ┌────────────────────────┐
                    │ sevenkingdoms.local     │
                    │ DC: kingslanding        │
                    │ IP: 192.168.56.10       │
                    └────────┬───────────────┘
                             │ trust
              ┌──────────────┼──────────────┐
              │                              │
    ┌─────────▼──────────┐     ┌─────────────▼──────────┐
    │ north.sevenkingdoms │     │ essos.local            │
    │ .local              │     │ DC: meereen            │
    │ DC: winterfell      │     │ IP: 192.168.56.12      │
    │ IP: 192.168.56.11   │     │ Member: braavos (.23)  │
    │ Member: castelblack │     └────────────────────────┘
    │ (.22)               │
    └─────────────────────┘
```

## VMs

| VM | IP | OS | Services | Domain Role |
|----|----|----|----------|-------------|
| kingslanding | 192.168.56.10 | Win Server 2019 | AD DS, DNS, MSSQL | Root DC (sevenkingdoms.local) |
| winterfell | 192.168.56.11 | Win Server 2019 | AD DS, DNS | Child DC (north.sevenkingdoms.local) |
| castelblack | 192.168.56.22 | Win Server 2019 | MSSQL Server | Member server (north) |
| meereen | 192.168.56.12 | Win Server 2016 | AD DS, DNS | Root DC (essos.local) |
| braavos | 192.168.56.23 | Win Server 2016 | MSSQL Server | Member server (essos) |
| jumpbox | 192.168.57.x | Ubuntu 22.04 | Ansible, attack tools | Admin/provisioning |

## Network Integration

The GOAD VCN (`192.168.0.0/16`) peers with the App VCN (`10.0.0.0/16`) via Local Peering Gateways (LPGs):

- App → GOAD: The portal's vulnerable endpoints connect to MSSQL servers for SQL injection
- Route: `10.0.2.x (app VM)` → LPG → `192.168.56.22 (castelblack MSSQL)`

## Attack Scenarios Supported

| Attack | MITRE ATT&CK | Target |
|--------|-------------|--------|
| SQL Injection | T1190 | MSSQL on castelblack / braavos |
| Kerberoasting | T1558.003 | DCs via SPN enumeration |
| DCSync | T1003.006 | Domain controllers |
| Golden Ticket | T1558.001 | Krbtgt hash from DCs |
| Pass-the-Hash | T1550.002 | Lateral movement between VMs |
| LDAP Enumeration | T1087 | Domain controllers port 389 |
| Credential Dumping | T1003 | LSASS on domain controllers |

## MSSQL Connection

The portal connects to GOAD MSSQL servers for SQL injection demos:

```python
# From server/vulnerable_portal.py
GOAD_MSSQL_CASTELBLACK_HOST = "192.168.56.22"
GOAD_MSSQL_BRAAVOS_HOST = "192.168.56.23"
GOAD_MSSQL_USER = "sa"
GOAD_MSSQL_PASSWORD = "password123!"
```

## Provisioning

GOAD provisioning runs automatically from the deployer VM:

1. Terraform creates 5 Windows VMs + jumpbox
2. Cloud-init on jumpbox installs Ansible + GOAD
3. `provision_goad_ad.sh` runs Ansible playbooks to:
   - Promote DCs and establish trusts
   - Install MSSQL Server instances
   - Create vulnerable user accounts and SPNs
   - Configure Kerberos delegation

Provisioning takes 30-60 minutes after VMs are created.
