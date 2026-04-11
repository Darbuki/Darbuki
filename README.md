# Dar | DevOps / Platform Engineer

I build and operate production infrastructure. Currently running a bare-metal Kubernetes platform serving an ML application to the public internet.

## Namiview -- Production Kubernetes Platform

**Namiview** is an underwater image restoration application powered by neural networks (FunieGAN) and physics-based image processing. I built it as a real-world platform engineering project -- not a tutorial follow-along.

| | Homelab | AWS EKS |
|---|---|---|
| **Live App** | [namiview.com](https://namiview.com) | [eks.namiview.com](https://eks.namiview.com) |
| **Dev Environment** | [dev.namiview.com](https://dev.namiview.com) | -- |
| **Monitoring** | [grafana.namiview.com](https://grafana.namiview.com) | [grafana.eks.namiview.com](https://grafana.eks.namiview.com) |
| **GitOps** | [argocd.namiview.com](https://argocd.namiview.com) | [argocd.eks.namiview.com](https://argocd.eks.namiview.com) |

### Environments

| Environment | Platform | URL |
|-------------|----------|-----|
| Homelab | kubeadm bare-metal (3 nodes) | [namiview.com](https://namiview.com) |
| AWS | EKS via Terraform | [eks.namiview.com](https://eks.namiview.com) |

### Homelab Architecture

3-node bare-metal Kubernetes cluster bootstrapped with kubeadm (not managed K8s). Full production stack self-hosted on physical hardware.

| Component | Implementation |
|-----------|---------------|
| **Cluster** | kubeadm, 3 nodes, Kubernetes 1.31 |
| **GitOps** | ArgoCD with app-of-apps pattern, auto-sync and self-healing |
| **Secrets** | HashiCorp Vault HA (3-node Raft) + External Secrets Operator |
| **Data** | MongoDB 3-replica set + MinIO S3-compatible object storage |
| **Monitoring** | Prometheus + Grafana + Grafana Operator with 7 custom dashboards |
| **Ingress** | Cloudflare Tunnel (zero-trust, no open ports, no traditional ingress controller) |
| **CI/CD** | GitHub Actions -- build, push to DockerHub, update Helm values, ArgoCD syncs |
| **Application** | FastAPI + React/Vite, PyTorch ML inference (FunieGAN), Google OAuth |

16 ArgoCD-managed applications across 10 namespaces. Full observability with Prometheus metrics, custom Grafana dashboards, and ServiceMonitors for every infrastructure component.

### AWS EKS Architecture

Same application, cloud-native infrastructure provisioned with Terraform and managed by the same GitOps pipeline.

| Component | Implementation |
|-----------|---------------|
| **Cluster** | EKS 1.35, VPC with 2 AZs, private subnets, NAT gateway |
| **System Nodes** | Managed node group (3x t3.medium) -- ArgoCD, Karpenter, Prometheus, CoreDNS |
| **Autoscaling** | Karpenter -- dynamic node provisioning (t3.medium/large), consolidation after 60s, SQS interruption queue with EventBridge rules |
| **GitOps** | ArgoCD with multi-source applications ($values ref pattern for environment-specific overrides) |
| **Secrets** | AWS Secrets Manager + External Secrets Operator with ClusterSecretStore (IRSA) |
| **Data** | MongoDB Atlas (free tier, mongodb+srv) + S3 object storage via IRSA (no static credentials) |
| **Monitoring** | kube-prometheus-stack + Grafana (sidecar dashboard discovery) + metrics-server addon |
| **Ingress** | AWS ALB Controller with shared ALB, path-based routing (/api, /), ACM TLS, sticky sessions |
| **CI/CD** | GitHub Actions with OIDC federation -- no static AWS credentials, least-privilege IAM policy |
| **IaC** | Terraform (S3 backend, state locking) with GitHub Actions plan-on-PR / apply-on-merge pipeline |
| **Security** | S3 public access block + encryption, scoped ArgoCD AppProject, branch-locked OIDC trust |

The same Docker image runs in both environments -- a storage abstraction layer (factory pattern) switches between MinIO and S3 based on environment config. MongoDB connection supports both replica set URIs (homelab) and Atlas SRV URIs via a Helm chart toggle.

### Repository Structure

| Repository | Purpose |
|-----------|---------|
| [namiview](https://github.com/Darbuki/namiview) | Application source -- FastAPI backend + React frontend |
| [namiviewk8s](https://github.com/Darbuki/namiviewk8s) | Kubernetes manifests, ArgoCD apps, environment-specific values (homelab + EKS) |
| [namiview-charts](https://github.com/Darbuki/namiview-charts) | Helm charts -- generic, environment-agnostic |
| [namiview-terraform](https://github.com/Darbuki/namiview-terraform) | AWS infrastructure -- EKS, VPC, IAM, Karpenter, ALB, secrets |
| [namiview-base](https://github.com/Darbuki/namiview-base) | Base Docker image -- Python 3.12 + PyTorch CPU for optimized builds |

### Deployment Flow

```
git push --> GitHub Actions --> Docker Hub --> Helm chart values updated --> ArgoCD syncs --> live
```

16 ArgoCD-managed applications across 10 namespaces on homelab. EKS runs the same app-of-apps pattern with cloud-native infrastructure components.

### Roadmap

- **KEDA / HPA** -- Automatic pod scaling to complement Karpenter's node scaling
- **Spot instances** -- Cost optimization with graceful interruption handling (SQS queue already wired)
- **Private EKS endpoint** -- VPN/bastion access for production security
- **Azure AKS** -- Third environment via Terraform at aks.namiview.com
- **Interactive Globe Gallery** -- Map-based view where users explore underwater photos by GPS location

---

*Everything listed above is live and running. Click the links to see for yourself.*
