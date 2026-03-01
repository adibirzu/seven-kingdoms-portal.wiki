# Seven Kingdoms Portal — Wiki

Welcome to the **Seven Kingdoms Portal** wiki — a Game of Thrones-themed security testing platform with full OCI observability integration.

## Quick Links

| Page | Description |
|------|-------------|
| [OCI Resource Catalog](OCI-Resource-Catalog) | Complete inventory of all 70+ OCI resources |
| [Architecture Overview](Architecture-Overview) | System architecture, traffic flows, and component diagram |
| [Deployment Guide](Deployment-Guide) | VM, OKE, and Stack deployment instructions |
| [GOAD AD Lab](GOAD-AD-Lab) | GOADv3 Active Directory integration |
| [Observability Pipeline](Observability-Pipeline) | APM, Log Analytics, and detection rules |

## What Is This?

The Seven Kingdoms Portal is a **deliberately vulnerable web application** designed for:

- **Security training** — Practice penetration testing techniques (SQLi, XSS, IDOR, SSRF, command injection, JWT bypass, etc.)
- **Observability demos** — End-to-end tracing with OCI APM, Log Analytics saved searches, and custom detection rules
- **Active Directory attacks** — GOADv3 multi-domain forest (sevenkingdoms.local, north.sevenkingdoms.local, essos.local) with Kerberoasting, DCSync, Golden Ticket
- **Cloud security** — WAF bypass, SSRF to metadata, path traversal, and more

## Component Architecture

```
C1 (Infrastructure) ─┬→ C2 (GOADv3 AD Lab) [optional]
                      ├→ C3 (Observability) → C7 (Notifications) [optional]
                      └→ C4 (Application) → C5 (WAF) [optional]
                                           → C6 (DNS) [optional]
```

## Deployment Modes

| Mode | Description | Best For |
|------|-------------|----------|
| **VM** | Single compute instance + systemd | Simple, single-node deployments |
| **OKE** | Kubernetes with HPA, PDB, anti-affinity | HA, auto-scaling, production-like |
| **Docker** | Local Docker Compose | Development and local testing |
| **ORM Stack** | One-click Resource Manager deployment | Full platform with all components |

## Repository Structure

```
seven-kingdoms-portal/
├── server/                  # FastAPI backend (Python)
│   ├── main.py              # App entrypoint, OpenTelemetry setup
│   ├── vulnerable_portal.py # 48 vulnerability endpoints
│   ├── shop_enhanced.py     # Juice Shop-inspired vuln shop
│   ├── otel_security.py     # Security span instrumentation
│   └── detection_rules.py   # 38 OCI Log Analytics detection rules
├── web/static/              # Frontend
│   ├── seven_kingdoms_app.html  # Shop + Practice Lab UI
│   ├── portal.html              # Dashboard + CTF Board
│   └── portal.js                # Attack automation engine
├── deploy/                  # Infrastructure as Code
│   ├── terraform/modules/   # Network, Compute, OKE, LB, WAF, DNS
│   ├── kubernetes/          # K8s manifests (Kustomize)
│   └── docker/              # Dockerfile + compose
├── stack/                   # ORM Stack (one-click deployment)
├── goad/                    # GOADv3 Active Directory lab
├── scripts/                 # Deploy orchestrator scripts
└── components/              # Python deployment components (deploy.py)
```
