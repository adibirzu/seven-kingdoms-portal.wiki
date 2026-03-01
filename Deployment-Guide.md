# Deployment Guide

## Deployment Options

| Method | Complexity | Best For |
|--------|-----------|----------|
| [ORM Stack](#orm-stack-one-click) | Low | Full platform, demos, workshops |
| [deploy.py CLI](#deploypy-cli) | Medium | Custom deployments, CI/CD |
| [Manual Terraform](#manual-terraform) | High | Fine-grained control |
| [GitHub Actions](#github-actions-cicd) | Automated | Code updates to existing deployments |

---

## ORM Stack (One-Click)

The simplest way to deploy everything. Uses OCI Resource Manager.

### Steps

1. **OCI Console** → Resource Manager → Stacks → Create Stack
2. **Source**: GitHub → `adibirzu/seven-kingdoms-portal`, Working Directory: `stack/`
3. **Configure Variables**:
   - Region, Compartment, SSH Public Key
   - Deployment Mode: `oke` (recommended), `vm`, or `docker`
   - Toggle: GOAD AD Lab, WAF, Observability
4. **Plan** → Review → **Apply**

### What Gets Created

The ORM Stack creates infrastructure via Terraform, then launches a **deployer VM** that orchestrates the rest:

```
ORM Apply (Terraform)           Deployer VM (cloud-init)
────────────────────            ────────────────────────
1. VCN + Subnets                1. Clone git repo
2. OKE Cluster (if oke mode)    2. Docker build + OCIR push
3. GOAD VMs (if enabled)        3. kubectl apply (K8s manifests)
4. IAM (dynamic group, policy)  4. GOAD AD provisioning
5. Deployer VM                  5. Observability setup
                                6. WAF configuration
```

### Getting the Portal URL

After deployment completes (15-30 min):

```bash
# SSH to deployer
ssh opc@<DEPLOYER_PUBLIC_IP>

# Check deployment log
tail -f /opt/skp/stack-deploy.log

# Get app URL (OKE mode)
kubectl get svc observability-app -n observability-app -o jsonpath='{.status.loadBalancer.ingress[0].ip}'

# Get app URL (VM mode)
grep APP_URL /opt/skp/.env.local
```

---

## deploy.py CLI

The deployment orchestrator manages components with dependency resolution.

### Component Graph

```
C1 (Infrastructure) ─┬→ C2 (GOADv3 AD Lab) [optional]
                      ├→ C3 (Observability) → C7 (Notifications) [optional]
                      └→ C4 (Application) → C5 (WAF) [optional]
                                           → C6 (DNS) [optional]
```

### Commands

```bash
# Deploy everything
python deploy.py --component all

# Deploy specific components
python deploy.py --component c1,c3,c4

# Deploy app in OKE mode
python deploy.py --component c4 --app-mode oke

# Check status
python deploy.py --status

# Verify health
python deploy.py --verify all

# Destroy everything
python deploy.py --destroy

# Preview without executing
python deploy.py --component all --dry-run

# Skip dependency resolution (when infra already exists)
python deploy.py --component c4 --app-mode oke --no-deps
```

### Prerequisites

```bash
# .env.local must contain:
OCI_REGION=eu-frankfurt-1
OCI_COMPARTMENT_ID=ocid1.compartment...
VCN_OCID=ocid1.vcn...
PUBLIC_SUBNET_OCID=ocid1.subnet...
PRIVATE_SUBNET_OCID=ocid1.subnet...
APP_DEPLOY_MODE=oke  # or vm, docker
```

---

## GitHub Actions CI/CD

Pushes to `main` automatically deploy to both VM and OKE.

### Required Secrets

#### VM Deployment
| Secret | Description |
|--------|-------------|
| `SSH_PRIVATE_KEY` | SSH private key for bastion + app VM |
| `BASTION_IP` | Public IP of bastion host |
| `INSTANCE_IP` | Private IP of app VM |

#### OKE Deployment
| Secret | Description |
|--------|-------------|
| `OCI_REGION` | OCI region (e.g., `eu-frankfurt-1`) |
| `OCI_NAMESPACE` | Object Storage namespace |
| `OKE_CLUSTER_ID` | OKE cluster OCID |
| `OCI_AUTH_TOKEN` | OCIR auth token for Docker push |
| `OCI_TENANCY_OCID` | Tenancy OCID |
| `OCI_USER_OCID` | User OCID |
| `OCI_FINGERPRINT` | API key fingerprint |
| `OCI_PRIVATE_KEY` | OCI API private key (PEM) |
| `OCIR_USERNAME` | OCIR username (email) |

### Manual Trigger

Go to **Actions** → **Deploy Seven Kingdoms Portal** → **Run workflow** → Select mode (vm/oke/both).

---

## Manual Terraform

For fine-grained control over individual modules.

```bash
cd deploy/terraform/environments/prod

# Configure
cp terraform.tfvars.example terraform.tfvars
# Edit terraform.tfvars

# Deploy
terraform init
terraform plan
terraform apply

# Get outputs
terraform output lb_public_ip
terraform output bastion_public_ip
terraform output instance_private_ip
```

---

## Post-Deployment

### Verify Health

```bash
# Via LB
curl http://<LB_IP>/health

# Direct (VM mode, via bastion)
ssh -J opc@<BASTION> opc@<APP_VM> 'curl -s http://127.0.0.1:9010/health'

# OKE
kubectl exec -it deploy/observability-app -n observability-app -- curl http://localhost:9010/health
```

### Access URLs

| URL | Description |
|-----|-------------|
| `http://<IP>/` | Main application |
| `http://<IP>/portal/` | Security operations portal |
| `http://<IP>/shop` | Seven Kingdoms Marketplace |
| `http://<IP>/health` | Health check endpoint |
| `http://<IP>/api/score-board` | Hidden CTF score board |

### SSH to GOAD

```bash
# Jumpbox
ssh ubuntu@<GOAD_JUMPBOX_IP>

# From jumpbox → Windows (use deploy key)
xfreerdp /v:192.168.56.10 /u:Administrator /p:'8dCT-DJjgScp' /cert-ignore
```
