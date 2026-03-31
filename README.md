# Dar | DevOps / Platform Engineer

I build and operate production infrastructure. Currently running a bare-metal Kubernetes platform serving an ML application to the public internet.

## Namiview -- Production Kubernetes Platform

**Namiview** is an underwater image restoration application powered by neural networks (FunieGAN) and physics-based image processing. I built it as a real-world platform engineering project -- not a tutorial follow-along.

| | |
|---|---|
| **Live App** | [namiview.com](https://namiview.com) |
| **Dev Environment** | [dev.namiview.com](https://dev.namiview.com) |
| **Monitoring** | [grafana.namiview.com](https://grafana.namiview.com) |
| **GitOps** | [argocd.namiview.com](https://argocd.namiview.com) (guest / guestguest) |

### Platform Architecture

3-node bare-metal Kubernetes cluster (kubeadm, not managed K8s) running:

| Component | Implementation |
|-----------|---------------|
| **GitOps** | ArgoCD with app-of-apps pattern, auto-sync and self-healing |
| **Secrets** | HashiCorp Vault HA (3-node Raft) + External Secrets Operator |
| **Data** | MongoDB 3-replica set + MinIO S3-compatible object storage |
| **Monitoring** | Prometheus + Grafana + Grafana Operator with 7 dashboards |
| **Ingress** | Cloudflare Tunnel (zero-trust, no traditional ingress controller) |
| **CI/CD** | GitHub Actions -- build, push, update Helm values, ArgoCD syncs |
| **Application** | FastAPI + React/Vite, PyTorch ML inference, Google OAuth |

### Repository Structure

| Repository | Purpose |
|-----------|---------|
| [namiview](https://github.com/Darbuki/namiview) | Application source -- FastAPI backend + React frontend |
| [namiviewk8s](https://github.com/Darbuki/namiviewk8s) | Kubernetes infrastructure, ArgoCD apps, service monitors, dashboards |
| [namiview-charts](https://github.com/Darbuki/namiview-charts) | Helm charts with multi-environment values (dev/prod) |
| [namiview-base](https://github.com/Darbuki/namiview-base) | Base Docker image -- Python 3.12 + PyTorch CPU for optimized builds |

### Deployment Flow

```
git push --> GitHub Actions --> Docker Hub --> Helm chart values updated --> ArgoCD syncs --> live
```

16 ArgoCD-managed applications across 10 namespaces. Full observability with Prometheus metrics, custom Grafana dashboards, and ServiceMonitors for every infrastructure component.

### Roadmap

**Multi-Cloud Kubernetes with Terraform** -- Deploying Namiview across cloud providers, provisioned with Terraform and managed by the same GitOps pipeline:

| Environment | Platform | URL |
|-------------|----------|-----|
| Homelab (current) | kubeadm bare-metal | [namiview.com](https://namiview.com) |
| AWS | EKS via Terraform | eks.namiview.com |
| Azure | AKS via Terraform | aks.namiview.com |

**Interactive Globe Gallery** -- A map-based view where users explore underwater photos by location, with GPS data extracted automatically from image EXIF metadata.

---

*Everything listed above is live and running. Click the links to see for yourself.*
