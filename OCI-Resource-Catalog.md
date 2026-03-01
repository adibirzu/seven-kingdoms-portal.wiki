# OCI Resource Catalog

Complete inventory of all Oracle Cloud Infrastructure resources created by the Seven Kingdoms Portal platform. Resources are organized by deployment component and include conditional resources that depend on deployment mode and feature toggles.

## Resource Summary

| Component | Resources | Conditional On |
|-----------|-----------|----------------|
| [Network](#1-network) | 17 | Always created |
| [Compute](#2-compute) | 3 | `app_deploy_mode` |
| [OKE (Kubernetes)](#3-oke-kubernetes) | 3 | `app_deploy_mode == "oke"` |
| [Load Balancer](#4-load-balancer) | 9 | Always created (SSL optional) |
| [GOAD AD Lab](#5-goad-active-directory-lab) | 15 | `deploy_goad == true` |
| [WAF](#6-web-application-firewall) | 3 | `deploy_waf == true` |
| [DNS](#7-dns) | 8 | `deploy_dns == true` |
| [IAM](#8-iam--identity) | 4 | Always created |
| [Kubernetes Resources](#9-kubernetes-resources) | 10 | `app_deploy_mode == "oke"` |
| **Total** | **~72** | |

---

## 1. Network

All network resources are created by `deploy/terraform/modules/network/`.

### VCN

| Resource | TF Name | Display Name | Details |
|----------|---------|--------------|---------|
| `oci_core_vcn` | `main` | `skp-vcn` | CIDR: `10.0.0.0/16`, DNS: `skp` |

### Subnets

| Resource | TF Name | Display Name | CIDR | Public IP | Purpose |
|----------|---------|--------------|------|-----------|---------|
| `oci_core_subnet` | `public` | `skp-public-subnet` | `10.0.1.0/24` | Yes | LB, Bastion |
| `oci_core_subnet` | `private` | `skp-private-subnet` | `10.0.2.0/24` | No | App VM, OKE nodes |
| `oci_core_subnet` | `oke_api` | `skp-oke-api-subnet` | `10.0.3.0/24` | Yes | OKE API endpoint (OKE mode only) |

### Gateways

| Resource | TF Name | Display Name | Purpose |
|----------|---------|--------------|---------|
| `oci_core_internet_gateway` | `main` | `skp-igw` | Public internet access |
| `oci_core_nat_gateway` | `main` | `skp-natgw` | Private subnet outbound |
| `oci_core_service_gateway` | `main` | `skp-sgw` | Access OCI services privately |

### Route Tables

| Resource | TF Name | Display Name | Routes |
|----------|---------|--------------|--------|
| `oci_core_route_table` | `public` | `skp-public-rt` | `0.0.0.0/0` → IGW |
| `oci_core_route_table` | `private` | `skp-private-rt` | `0.0.0.0/0` → NAT; OCI Services → SGW; `192.168.0.0/16` → LPG (if GOAD) |

### Security Lists

| Resource | TF Name | Display Name | Ingress Rules |
|----------|---------|--------------|---------------|
| `oci_core_security_list` | `public` | `skp-public-sl` | TCP 22, 80, 443 from `0.0.0.0/0` |
| `oci_core_security_list` | `private` | `skp-private-sl` | TCP 9010 from public subnet; TCP 22 from VCN; all from GOAD VCN (if peering) |
| `oci_core_security_list` | `oke_api` | `skp-oke-api-sl` | TCP 6443 from `0.0.0.0/0`; all from VCN (OKE mode only) |

### Network Security Groups (NSGs)

| Resource | TF Name | Display Name | Ingress Rules |
|----------|---------|--------------|---------------|
| `oci_core_network_security_group` | `lb` | `skp-lb-nsg` | TCP 80, 443 from `0.0.0.0/0` |
| `oci_core_network_security_group` | `app` | `skp-app-nsg` | TCP 9010 from LB NSG; TCP 22 from public subnet |

### Local Peering Gateway

| Resource | TF Name | Display Name | Condition |
|----------|---------|--------------|-----------|
| `oci_core_local_peering_gateway` | `app_to_goad` | `skp-app-to-goad-lpg` | `deploy_goad == true` |

---

## 2. Compute

Created by `stack/main.tf` (deployer) and `deploy/terraform/modules/compute/` (app VM, bastion).

### Deployer VM (always created by ORM Stack)

| Attribute | Value |
|-----------|-------|
| TF Name | `oci_core_instance.deployer` |
| Display Name | `skp-stack-deployer` |
| Shape | `VM.Standard.E4.Flex` (configurable) |
| OCPUs | 2 (default) |
| Memory | 16 GB (default) |
| OS | Oracle Linux 8 (latest) |
| Boot Volume | 100 GB |
| Subnet | Public (skp-public-subnet) |
| NSG | skp-app-nsg |
| Public IP | Yes |
| Cloud-init | Installs Docker, OCI CLI, kubectl; clones repo; runs `deploy.py` |
| Purpose | Orchestrates all remaining deployment (Docker build, OCIR push, app deploy, GOAD, observability, WAF) |

### Application VM (VM mode only)

| Attribute | Value |
|-----------|-------|
| TF Name | `oci_core_instance.app` |
| Display Name | `skp-app-vm` |
| Shape | `VM.Standard.E5.Flex` (configurable) |
| OCPUs | 2 (default) |
| Memory | 8 GB (default) |
| OS | Oracle Linux 8 |
| Boot Volume | 50 GB |
| Subnet | Private (skp-private-subnet) |
| NSG | skp-app-nsg |
| Public IP | No |
| Cloud-init | Python 3.11, FastAPI, uvicorn, systemd service, firewalld port 9010 |
| Condition | `app_deploy_mode == "vm"` |

### Bastion VM (optional)

| Attribute | Value |
|-----------|-------|
| TF Name | `oci_core_instance.bastion` |
| Display Name | `skp-bastion` |
| Shape | `VM.Standard.E5.Flex` |
| OCPUs | 1 |
| Memory | 6 GB |
| OS | Ubuntu 22.04 LTS |
| Subnet | Public |
| Public IP | Yes |
| Purpose | SSH jump host to private subnet instances |

---

## 3. OKE (Kubernetes)

Created by `deploy/terraform/modules/oke/`. Only when `app_deploy_mode == "oke"`.

### OKE Cluster

| Attribute | Value |
|-----------|-------|
| TF Name | `oci_containerengine_cluster.main` |
| Display Name | `skp-oke-cluster` |
| K8s Version | Latest available |
| CNI | Flannel (configurable) |
| Pod CIDR | `10.244.0.0/16` |
| Service CIDR | `10.96.0.0/13` |
| API Endpoint | Public (OKE API subnet) |
| Service LB Subnet | Public subnet |

### Node Pool

| Attribute | Value |
|-----------|-------|
| TF Name | `oci_containerengine_node_pool.main` |
| Display Name | `skp-node-pool` |
| Size | 2 (configurable, 1-5) |
| Shape | `VM.Standard.E4.Flex` (configurable) |
| OCPUs | 2 per node (configurable) |
| Memory | 16 GB per node (configurable) |
| Subnet | Private (skp-private-subnet) |
| NSG | skp-app-nsg |
| Labels | `app=observability` |

### Virtual Node Pool (optional)

| Attribute | Value |
|-----------|-------|
| TF Name | `oci_containerengine_virtual_node_pool.virtual` |
| Display Name | `skp-virtual-node-pool` |
| Shape | `Pod.Standard.E4.Flex` |
| Purpose | Serverless workload execution |

---

## 4. Load Balancer

Created by `deploy/terraform/modules/loadbalancer/`.

| Resource | TF Name | Details |
|----------|---------|---------|
| `oci_load_balancer_load_balancer` | `main` | Display: `skp-lb`, Shape: Flexible 10-400 Mbps, Public subnet |
| `oci_load_balancer_backend_set` | `main` | Policy: ROUND_ROBIN, Health: HTTP GET `/health` every 10s |
| `oci_load_balancer_backend` | `vm` | App VM IP:9010 (VM mode only) |
| `oci_load_balancer_listener` | `http` | Port 80, Protocol HTTP |
| `oci_load_balancer_listener` | `https` | Port 443, Protocol HTTPS, TLS 1.2/1.3 (if SSL enabled) |
| `oci_load_balancer_certificate` | `main` | SSL cert from Let's Encrypt (if SSL enabled) |
| `oci_load_balancer_rule_set` | `redirect_to_https` | 301 redirect HTTP → HTTPS (if SSL enabled) |
| `oci_load_balancer_rule_set` | `host_routing` | Security headers: X-Frame-Options, X-Content-Type-Options, HSTS |
| `oci_load_balancer_hostname` | `primary` / `secondary` | Custom domain hostnames (if configured) |

> **Note**: In OKE mode, the K8s LoadBalancer Service creates a separate OCI Load Balancer automatically. The K8s-created LB handles traffic directly to pods, bypassing the Terraform-managed LB.

---

## 5. GOAD Active Directory Lab

Created by `goad/terraform/`. Only when `deploy_goad == true`.

### GOAD Network

| Resource | Display Name | Details |
|----------|--------------|---------|
| `oci_core_vcn` | `goad-vcn` | CIDR: `192.168.0.0/16` |
| `oci_core_subnet` (public) | `goad-public-subnet` | CIDR: `192.168.57.0/24` — Jumpbox |
| `oci_core_subnet` (private) | `goad-private-subnet` | CIDR: `192.168.56.0/24` — AD domain controllers, MSSQL servers |
| `oci_core_subnet` (attack) | `goad-attack-subnet` | CIDR: `192.168.100.0/24` — Attack tools |
| `oci_core_internet_gateway` | `goad-igw` | Public internet |
| `oci_core_nat_gateway` | `goad-natgw` | Private outbound |
| `oci_core_local_peering_gateway` | `goad-to-app-lpg` | Peers with App VCN LPG |

### Windows VMs (5 instances)

| VM Name | IP | OS | Role | Domain |
|---------|----|----|------|--------|
| **kingslanding** | `192.168.56.10` | Windows Server 2019 | Domain Controller #1 | `sevenkingdoms.local` |
| **winterfell** | `192.168.56.11` | Windows Server 2019 | Domain Controller #2 | `north.sevenkingdoms.local` |
| **meereen** | `192.168.56.12` | Windows Server 2016 | Domain Controller #3 | `essos.local` |
| **castelblack** | `192.168.56.22` | Windows Server 2019 | MSSQL Server #1 | `north.sevenkingdoms.local` |
| **braavos** | `192.168.56.23` | Windows Server 2016 | MSSQL Server #2 | `essos.local` |

All Windows VMs: Shape `VM.Standard.E5.Flex`, 2 OCPUs, 8 GB RAM (configurable up to 64 GB).

### Jumpbox VM

| Attribute | Value |
|-----------|-------|
| Display Name | `goad-jumpbox` |
| OS | Ubuntu 22.04 LTS |
| Shape | `VM.Standard.E5.Flex` |
| OCPUs | 2 |
| Memory | 8 GB |
| Subnet | Public (`192.168.57.0/24`) |
| Public IP | Yes |
| Purpose | Admin access to Windows AD environment; Ansible provisioning |

---

## 6. Web Application Firewall

Created by `deploy/terraform/modules/waf/`. Only when `deploy_waf == true`.

| Resource | TF Name | Details |
|----------|---------|---------|
| `oci_waf_web_app_firewall_policy` | `main` | Display: `skp-waf-policy` |
| `oci_waf_web_app_firewall` | `main` | Display: `skp-waf`, attached to LB |
| `oci_logging_log_group` | `waf` | Display: `skp-waf-log-group` |
| `oci_logging_log` | `waf_access` | Display: `skp-waf-access-log` |

### WAF Rules

| Rule Name | Type | Condition | Action |
|-----------|------|-----------|--------|
| `blockSuspiciousCountries` | Access Control | Country: CN, RU, KP | 403 Block |
| `rateLimitRule` | Rate Limiting | 1000 req/min (configurable) | 429 Rate Limit |

---

## 7. DNS

Created by `deploy/terraform/modules/dns/`. Only when `deploy_dns == true`.

| Resource | TF Name | Details |
|----------|---------|---------|
| `oci_dns_zone` | `primary` | Primary domain zone (e.g., `learnoci.cloud`) |
| `oci_dns_zone` | `secondary` | Secondary domain zone (e.g., `cyber-sec.ro`) |
| `oci_dns_rrset` (A) | `primary_a` / `secondary_a` | A records pointing to LB public IP |
| `oci_dns_rrset` (CAA) | `primary_caa` / `secondary_caa` | Let's Encrypt CA authorization |
| `oci_dns_rrset` (TXT) | `primary_txt` / `secondary_txt` | Domain verification |
| `oci_health_checks_http_monitor` | `main` | HTTP health check on `/health` every 30s |

---

## 8. IAM / Identity

Created by `stack/main.tf`.

| Resource | TF Name | Details |
|----------|---------|---------|
| `oci_identity_dynamic_group` | `deployer` | Name: `skp-stack-deployer`, matches deployer instance OCID |
| `oci_identity_policy` | `deployer` | Allows deployer to manage all resources in compartment + repos in tenancy |
| `oci_identity_auth_token` | `ocir` | OCIR push token for Docker image uploads (OKE/Docker mode only) |
| `tls_private_key` | `deploy_key` | RSA 4096-bit key for deployer → jumpbox/app VM SSH |

### IAM Policy Statements

```hcl
Allow dynamic-group skp-stack-deployer to manage all-resources in compartment id <compartment_ocid>
Allow dynamic-group skp-stack-deployer to manage repos in tenancy
```

---

## 9. Kubernetes Resources

Applied by `deploy/kubernetes/` via Kustomize. Only when `app_deploy_mode == "oke"`.

| Kind | Name | Namespace | Details |
|------|------|-----------|---------|
| `Namespace` | `observability-app` | — | Application namespace |
| `Deployment` | `observability-app` | `observability-app` | 3 replicas, RollingUpdate, pod anti-affinity |
| `Service` (LB) | `observability-app` | `observability-app` | LoadBalancer, ports 80/443 → 9010 |
| `Service` (ClusterIP) | `observability-app-internal` | `observability-app` | Internal port 9010 |
| `ConfigMap` | `observability-config` | `observability-app` | ENV, APP_PORT, APP_WORKERS |
| `Secret` | `observability-secrets` | `observability-app` | APM keys, JWT secret |
| `ServiceAccount` | `observability-app` | `observability-app` | Pod identity |
| `HorizontalPodAutoscaler` | `observability-app` | `observability-app` | 3-20 replicas, CPU 70%, Memory 80% |
| `PodDisruptionBudget` | `observability-app` | `observability-app` | minAvailable: 2 |
| `NetworkPolicy` | `observability-app` | `observability-app` | Ingress: port 9010; Egress: DNS, HTTPS |

### Container Spec

| Attribute | Value |
|-----------|-------|
| Image | `<OCIR_URL>/seven-kingdoms-portal:latest` |
| Port | 9010 |
| Requests | 200m CPU, 512Mi memory (prod) |
| Limits | 1000m CPU, 1Gi memory (prod) |
| Liveness Probe | HTTP GET `/health`, 10s initial, 30s interval |
| Readiness Probe | HTTP GET `/ready`, 5s initial, 10s interval |
| Security | Non-root (UID 1000), read-only rootfs, no capabilities |

### OCI Load Balancer Annotations (K8s Service)

```yaml
oci.oraclecloud.com/load-balancer-type: "lb"
service.beta.kubernetes.io/oci-load-balancer-shape: "flexible"
service.beta.kubernetes.io/oci-load-balancer-shape-flex-min: "10"
service.beta.kubernetes.io/oci-load-balancer-shape-flex-max: "100"
service.beta.kubernetes.io/oci-load-balancer-backend-protocol: "HTTP"
```

---

## 10. Observability Resources

Created by `scripts/deploy_observability.sh` (C3 component). These are created via OCI CLI, not Terraform.

| Resource Type | Display Name | Purpose |
|---------------|--------------|---------|
| APM Domain | `skp-apm-domain` | Application Performance Monitoring |
| Log Group | `skp-log-group` | Log Analytics log group |
| Custom Log | `skp-app-log` | Application log ingestion |
| Monitoring Alarms | Various | Alert on attack detections, health failures |
| Saved Searches | 38 detection rules | OCI Log Analytics queries for vulnerability detection |

### Detection Rule Categories

| Category | Count | Examples |
|----------|-------|---------|
| Injection | 8 | SQL injection, command injection, LDAP injection, SSTI |
| Access Control | 6 | IDOR, privilege escalation, JWT bypass |
| Authentication | 4 | Credential dump, password reset, Kerberoasting |
| Client-side | 3 | Stored XSS, reflected XSS, open redirect |
| Business Logic | 5 | Negative quantity, price tampering, coupon forgery |
| Infrastructure | 4 | SSRF, path traversal, XXE, prototype pollution |
| AD Attacks | 4 | DCSync, Golden Ticket, Kerberoasting, pass-the-hash |
| Discovery | 4 | Admin panel, score board, hidden endpoints, deleted products |

---

## Resource Tags

All Terraform-managed resources are tagged with:

```hcl
freeform_tags = {
  Project   = "seven-kingdoms-portal"
  ManagedBy = "orm-stack"
}
```

Use these tags to find all resources in OCI Console:
```
Tag: Project = seven-kingdoms-portal
```

---

## Cost Estimation

| Component | Resources | Est. Monthly Cost (Always Free eligible) |
|-----------|-----------|------------------------------------------|
| Network | VCN, subnets, gateways | Free |
| Deployer VM | 2 OCPU, 16 GB | ~$30-50 (or free tier) |
| App VM | 2 OCPU, 8 GB | ~$20-35 (or free tier) |
| OKE Cluster | Control plane | Free (managed) |
| OKE Nodes | 2x 2 OCPU, 16 GB | ~$60-100 |
| Load Balancer | Flexible 10 Mbps | ~$10-15 |
| GOAD (5 Windows) | 5x 2 OCPU, 8 GB | ~$150-250 |
| GOAD Jumpbox | 2 OCPU, 8 GB | ~$20-35 |
| WAF | Policy + firewall | ~$10-20 |
| DNS | 2 zones | ~$1-2 |
| APM | Traces | Free tier (up to 1000 spans/hr) |
| **Total (full)** | | **~$300-510/month** |
| **Total (no GOAD)** | | **~$120-220/month** |
| **Total (minimal VM)** | | **~$60-100/month** |

> Costs vary by region. Use OCI Cost Analysis or the [OCI Pricing Calculator](https://www.oracle.com/cloud/costestimator.html) for exact estimates.
