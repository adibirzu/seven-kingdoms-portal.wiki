# Architecture Overview

## System Architecture

```
                                  ┌──────────────────────────────────────────────────────────┐
                                  │                   OCI Region                              │
                                  │                                                           │
                                  │  ┌─── App VCN (10.0.0.0/16) ──────────────────────────┐  │
    Internet                      │  │                                                      │  │
        │                         │  │  Public Subnet (10.0.1.0/24)                         │  │
        │     ┌──────────┐        │  │  ┌────────────┐  ┌────────────┐  ┌──────────────┐   │  │
        ├────►│   WAF    │────────┼──┼──│ Load       │  │  Bastion   │  │  Deployer VM │   │  │
        │     │ Policy   │        │  │  │ Balancer   │  │ (SSH jump) │  │  (build/push)│   │  │
        │     └──────────┘        │  │  │ :80/:443   │  └────────────┘  └──────────────┘   │  │
        │                         │  │  └─────┬──────┘                                     │  │
        │                         │  │        │                                             │  │
        │     ┌──────────┐        │  │  Private Subnet (10.0.2.0/24)                       │  │
        ├────►│   DNS    │        │  │  ┌─────▼──────┐            ┌────────────────────┐   │  │
        │     │  Zones   │        │  │  │ App VM     │     OR     │ OKE Node Pool      │   │  │
        │     └──────────┘        │  │  │ uvicorn    │            │ (2-5 nodes)        │   │  │
        │                         │  │  │ :9010      │            │ 3 pods, HPA, PDB   │   │  │
        │                         │  │  └────────────┘            └────────────────────┘   │  │
        │                         │  │        │ LPG peering                                 │  │
        │                         │  └────────┼────────────────────────────────────────────┘  │
        │                         │           │                                               │
        │                         │  ┌────────▼── GOAD VCN (192.168.0.0/16) ──────────────┐  │
        │                         │  │                                                      │  │
        │                         │  │  Public (192.168.57.0/24)   Private (192.168.56.0/24)│  │
        │                         │  │  ┌────────────┐   ┌──────┐ ┌──────┐ ┌──────┐        │  │
        │                         │  │  │  Jumpbox   │   │ DC1  │ │ DC2  │ │ DC3  │        │  │
        │                         │  │  │  Ubuntu    │   │Kings │ │Wint  │ │Meer  │        │  │
        │                         │  │  └────────────┘   │.56.10│ │.56.11│ │.56.12│        │  │
        │                         │  │                   └──────┘ └──────┘ └──────┘        │  │
        │                         │  │                   ┌──────┐ ┌──────┐                  │  │
        │                         │  │                   │MSSQL1│ │MSSQL2│                  │  │
        │                         │  │                   │Castle│ │Braav │                  │  │
        │                         │  │                   │.56.22│ │.56.23│                  │  │
        │                         │  │                   └──────┘ └──────┘                  │  │
        │                         │  └──────────────────────────────────────────────────────┘  │
        │                         └────────────────────────────────────────────────────────────┘
```

## Traffic Flows

### Inbound (User → App)

1. **DNS Resolution**: User → OCI DNS Zone → LB Public IP
2. **WAF Inspection**: Request → WAF Policy (country block, rate limit) → Allow/Block
3. **Load Balancer**: WAF-approved request → LB (public subnet) → Backend (private subnet)
4. **Application**: LB → App VM (:9010) or OKE Pod (:9010)

### SSH Access (Admin → VM)

1. **Bastion Jump**: Admin → Bastion (public) → SSH proxy → App VM (private)
2. **Command**: `ssh -i key -o "ProxyCommand=ssh -i key -W %h:%p opc@BASTION" opc@APP_VM`

### Observability Pipeline

```
Browser (RUM) ──► App Server (FastAPI) ──► OCI APM Domain
                       │                        │
                       ├─ security_span() ──────┤
                       │  (MITRE + OWASP)       │
                       │                        ▼
                       │                  Trace Explorer
                       │                        │
                       ▼                        ▼
                  Log Analytics ◄──── Detection Rules (38)
                       │
                       ▼
                  Monitoring Alarms → Notifications
```

### GOAD AD Integration

```
App Server ──── pymssql ──► MSSQL (castelblack:1433, braavos:1433)
    │                           │
    ├── SQLi queries ───────────┘
    ├── Kerberos attacks ──► DC1 (kingslanding:88)
    ├── LDAP queries ──────► DC2 (winterfell:389)
    └── DCSync replication ► DC3 (meereen:445)
```

## Application Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Frontend** | Vanilla JS + HTML | Shop UI, Practice Lab, CTF Board |
| **API Server** | FastAPI (Python 3.11) | 48 vulnerability endpoints |
| **Tracing** | OpenTelemetry SDK | Distributed tracing with security spans |
| **APM** | OCI APM | Trace collection, RUM agent |
| **Logging** | OCI Log Analytics | Detection rules, saved searches |
| **Monitoring** | OCI Monitoring | Alarms, custom metrics |
| **AD Lab** | GOADv3 | Multi-domain Windows AD forest |
| **Database** | MSSQL Server | SQL injection targets (on GOAD VMs) |

## Security Span Architecture

Every vulnerability endpoint wraps its logic in `security_span()`, which creates OpenTelemetry spans with standardized attributes:

```python
with security_span("sqli", severity="critical", payload=query, source_ip=ip) as span:
    # Vulnerability logic here
    result = execute_vulnerable_query(query)
```

### Span Attributes

| Attribute | Example | Purpose |
|-----------|---------|---------|
| `security.attack.detected` | `true` | Detection flag |
| `security.attack.type` | `sqli` | Attack category |
| `security.attack.severity` | `critical` | Risk level |
| `security.attack.mitre_id` | `T1190` | MITRE ATT&CK technique |
| `security.attack.mitre_tactic` | `Initial Access` | MITRE tactic |
| `security.attack.owasp` | `A03:2021 Injection` | OWASP Top 10 mapping |
| `security.attack.payload` | `' OR 1=1--` | Attack payload (first 512 chars) |
| `security.source_ip` | `10.0.1.50` | Attacker IP |
| `security.username` | `arya.stark` | Authenticated user |
