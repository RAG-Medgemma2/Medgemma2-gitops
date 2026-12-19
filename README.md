# Medgemma2 GitOps

GitOps declarative Kubernetes manifests and ArgoCD `Application` definitions for the **MedGemma 2 Medical RAG System**, managing isolated `medgemma-dev` and `medgemma-prod` environments on Docker Desktop Kubernetes.

## Architecture Overview

```text
GitHub Actions (Medgemma2-backend / Medgemma2-frontend)
  ├── push to `develop` -> CI + CodeQL -> GHCR (`dev-<sha>`, `dev-latest`)  -> update `dev/*.yaml`  on `Medgemma2-gitops@develop`
  └── push to `main`    -> CI + CodeQL -> GHCR (`prod-<sha>`, `prod-latest`) -> update `prod/*.yaml` on `Medgemma2-gitops@main`
                                                                               │
                                                                               ▼
                                                     ArgoCD (`argocd/applications.yaml`)
                                                       ├── `medgemma-rag-dev`  (`targetRevision: develop`) -> `medgemma-dev`  Pods (UI :3001)
                                                       └── `medgemma-rag-prod` (`targetRevision: main`)    -> `medgemma-prod` Pods (UI :3000)
                                                                               │
                                                                               ▼
                                                Windows Host Ollama (`http://host.docker.internal:11434/v1`)
                                                  ├── Chat Model: `medgemma2:e4b`
                                                  └── Embeddings: `bge-m3` (1024-dim)
```

## Repository Structure

```text
Medgemma2-gitops/
├── argocd/
│   └── applications.yaml   # ArgoCD Application CRDs for dev & prod
├── dev/
│   ├── pgvector.yaml       # pgvector/pgvector:pg16 + 5Gi RWO PVC + ClusterIP :5432
│   ├── backend.yaml        # rag-backend (:dev-latest) + ClusterIP :8000
│   └── frontend.yaml       # rag-frontend (:dev-latest) + LoadBalancer :3001 -> :3000
├── prod/
│   ├── pgvector.yaml       # pgvector/pgvector:pg16 + 5Gi RWO PVC + ClusterIP :5432
│   ├── backend.yaml        # rag-backend (:prod-latest) + ClusterIP :8000
│   └── frontend.yaml       # rag-frontend (:prod-latest) + LoadBalancer :3000 -> :3000
└── README.md
```

## Prerequisites

1. **Windows Host AI Runtime (Ollama)**
   - Ensure Ollama listens on all interfaces so Kubernetes pods can reach `http://host.docker.internal:11434/v1`:
     ```powershell
     setx OLLAMA_HOST "0.0.0.0:11434"
     # Restart Ollama after setting the environment variable
     ```
   - Pull the required models:
     ```powershell
     ollama pull medgemma2:e4b
     ollama pull bge-m3
     ```
2. **Docker Desktop Kubernetes**
   - Enable Kubernetes in Docker Desktop Settings and verify `kubectl config current-context` points to `docker-desktop`.
3. **GitHub Actions & GHCR**
   - Add a repository/organization secret named `GITOPS_TOKEN` (PAT with `contents: write` on `RAG-Medgemma2/Medgemma2-gitops`) to both `Medgemma2-backend` and `Medgemma2-frontend`.
   - Ensure the GHCR packages `ghcr.io/rag-medgemma2/medgemma2-backend` and `ghcr.io/rag-medgemma2/medgemma2-frontend` are set to **Public** (or configure an `imagePullSecret` in both namespaces).

## Bootstrap Commands (`kubectl`)

### 1. Install ArgoCD

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl wait --for=condition=available --timeout=300s deployment/argocd-server -n argocd
```

### 2. Deploy Both GitOps Applications (`medgemma-dev` & `medgemma-prod`)

```bash
kubectl apply -f https://raw.githubusercontent.com/RAG-Medgemma2/Medgemma2-gitops/main/argocd/applications.yaml
```

*(Or from a local clone of this repository:)*

```bash
kubectl apply -f argocd/applications.yaml
```

### 3. Access the ArgoCD Dashboard

```bash
# Retrieve initial admin password (Linux/macOS/Git Bash)
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo

# PowerShell alternative:
# [System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String((kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}")))

# Port-forward ArgoCD UI to https://localhost:8080
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

### 4. Verify Workloads & Access Endpoints

```bash
# Check ArgoCD Application sync status
kubectl get applications -n argocd

# Inspect dev & prod pods and services
kubectl get pods,svc,pvc -n medgemma-dev
kubectl get pods,svc,pvc -n medgemma-prod

# Tail backend logs if needed
kubectl logs -n medgemma-dev -l app=rag-backend -f
kubectl logs -n medgemma-prod -l app=rag-backend -f
```

Once pods are `Running` and `Ready`:
- **Development UI**: `http://localhost:3001`
- **Production UI**: `http://localhost:3000`