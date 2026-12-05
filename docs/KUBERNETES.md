# ScrollSense Kubernetes Architecture & Deployment Guide

This guide describes the Kubernetes manifests under `k8s/`, local testing with **Minikube** or **kind**, remote cluster deployment, monitoring, scaling, and rollbacks.

---

## 1. Kubernetes Architecture

All server-side workloads live inside the `scrollsense` namespace. The Chrome Extension runs client-side in Chrome and communicates over HTTPS via Ingress.

```mermaid
flowchart TB
    Browser["User Browser & Chrome Extension (Client-Side)"]
    Ingress["NGINX Ingress Controller<br/>/ → frontend:80 | /api → backend:5000"]

    subgraph NS["Namespace: scrollsense"]
        FE["Frontend Pods (x2–4)<br/>Unprivileged Nginx :8080<br/>Probe: /healthz"]
        BE["Backend Pods (x2–6)<br/>Express + Mongoose :5000<br/>Probe: /health"]
        AI["AI Service Pods (x2–5)<br/>FastAPI + Uvicorn :8000<br/>Probe: /health"]
        DB["MongoDB Pod + PVC (5Gi)<br/>mongo:7.0 :27017<br/>(or external MongoDB Atlas)"]
    end

    Browser --> Ingress
    Ingress -->|"/"| FE
    Ingress -->|"/api"| BE
    FE -.->|"/api proxy"| BE
    BE -->|"NetworkPolicy: 8000"| AI
    BE -->|"NetworkPolicy: 27017"| DB
```

### Manifest Inventory (`k8s/`)

| Path | Kind(s) | Purpose |
|---|---|---|
| `k8s/namespace.yaml` | `Namespace` | Isolates resources in namespace `scrollsense` |
| `k8s/secrets.example.yaml` | `Secret` (template) | Reference schema only; do **not** commit populated secret values |
| `k8s/backend/configmap.yaml` | `ConfigMap` | Non-sensitive backend runtime env vars |
| `k8s/backend/deployment.yaml` | `Deployment` | 2 replicas, non-root UID `1000`, rolling updates, `/health` probes |
| `k8s/backend/service.yaml` | `Service` | `ClusterIP` on port `5000` |
| `k8s/ai-service/configmap.yaml` | `ConfigMap` | FastAPI & LLM provider config (`LLM_PROVIDER=fallback`) |
| `k8s/ai-service/deployment.yaml` | `Deployment` | 2 replicas, non-root UID `10001`, rolling updates, `/health` probes |
| `k8s/ai-service/service.yaml` | `Service` | `ClusterIP` on port `8000` |
| `k8s/frontend/deployment.yaml` | `Deployment` | 2 replicas, unprivileged Nginx UID `101`, `/healthz` probes |
| `k8s/frontend/service.yaml` | `Service` | `ClusterIP` port `80` → targetPort `8080` |
| `k8s/mongodb/pvc.yaml` | `PersistentVolumeClaim` | `5Gi` `ReadWriteOnce` persistent volume for MongoDB |
| `k8s/mongodb/deployment.yaml` | `Deployment` | `mongo:7.0` (`Recreate` strategy for RWO PVC) |
| `k8s/mongodb/service.yaml` | `Service` | `ClusterIP` on port `27017` |
| `k8s/ingress.yaml` | `Ingress` | Routes `/api` → `backend:5000` and `/` → `frontend:80` |
| `k8s/hpa.yaml` | `HorizontalPodAutoscaler` | CPU/Memory autoscaling for `backend`, `ai-service`, `frontend` |
| `k8s/networkpolicy.yaml` | `NetworkPolicy` | Restricts MongoDB & AI Service ingress strictly to `backend` |

---

## 2. Prerequisites

- `kubectl` (`v1.28+`)
- A local cluster tool (**kind** or **Minikube**) or a managed cluster (EKS, GKE, AKS, DigitalOcean Kubernetes)
- **NGINX Ingress Controller** (for `k8s/ingress.yaml`)
- **Metrics Server** (required for `k8s/hpa.yaml` autoscaling)

---

## 3. Deploying Locally with Minikube or kind

### Step 1: Create Cluster & Enable Addons

- **Option A — Minikube (Linux / macOS / Windows):**
  ```bash
  minikube start --cpus=4 --memory=6144
  minikube addons enable ingress
  minikube addons enable metrics-server
  ```
- **Option B — kind:**
  ```bash
  kind create cluster --name scrollsense
  kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
  ```

If testing locally-built images instead of GHCR pulls:
- **Minikube:**
  ```bash
  # Bash: eval $(minikube docker-env)
  # PowerShell: & minikube -p minikube docker-env --shell powershell | Invoke-Expression
  docker build -f backend/Dockerfile -t ghcr.io/pratikwani8/scrollsense-backend:latest .
  docker build -f frontend/Dockerfile -t ghcr.io/pratikwani8/scrollsense-frontend:latest .
  docker build -f ai-service/Dockerfile -t ghcr.io/pratikwani8/scrollsense-ai-service:latest .
  ```
- **kind:**
  ```bash
  kind load docker-image ghcr.io/pratikwani8/scrollsense-backend:latest --name scrollsense
  kind load docker-image ghcr.io/pratikwani8/scrollsense-frontend:latest --name scrollsense
  kind load docker-image ghcr.io/pratikwani8/scrollsense-ai-service:latest --name scrollsense
  ```

### Step 2: Create Namespace and Secrets

Never store real secrets in Git. Create `scrollsense-secrets` imperatively:

- **Linux / macOS:**
  ```bash
  kubectl apply -f k8s/namespace.yaml

  kubectl create secret generic scrollsense-secrets -n scrollsense \
    --from-literal=MONGODB_URI="mongodb://mongodb:27017/scrollsense" \
    --from-literal=JWT_SECRET="replace_with_32_plus_char_random_jwt_secret" \
    --from-literal=DEVICE_TOKEN_SALT="replace_with_32_plus_char_random_salt" \
    --from-literal=AI_SERVICE_KEY="replace_with_shared_internal_ai_key" \
    --from-literal=INTERNAL_API_KEY="replace_with_shared_internal_ai_key" \
    --from-literal=GEMINI_API_KEY="" \
    --from-literal=OPENAI_API_KEY=""
  ```
- **Windows PowerShell:**
  ```powershell
  kubectl apply -f k8s/namespace.yaml

  kubectl create secret generic scrollsense-secrets -n scrollsense `
    --from-literal=MONGODB_URI="mongodb://mongodb:27017/scrollsense" `
    --from-literal=JWT_SECRET="replace_with_32_plus_char_random_jwt_secret" `
    --from-literal=DEVICE_TOKEN_SALT="replace_with_32_plus_char_random_salt" `
    --from-literal=AI_SERVICE_KEY="replace_with_shared_internal_ai_key" `
    --from-literal=INTERNAL_API_KEY="replace_with_shared_internal_ai_key" `
    --from-literal=GEMINI_API_KEY="" `
    --from-literal=OPENAI_API_KEY=""
  ```

### Step 3: Apply Manifests

```bash
# In-cluster MongoDB (skip this line if pointing MONGODB_URI to MongoDB Atlas)
kubectl apply -f k8s/mongodb/

# ConfigMaps & Application Workloads
kubectl apply -f k8s/backend/
kubectl apply -f k8s/ai-service/
kubectl apply -f k8s/frontend/

# Networking & Autoscaling
kubectl apply -f k8s/ingress.yaml -f k8s/hpa.yaml -f k8s/networkpolicy.yaml
```

### Step 4: Verify Rollout & Access Locally

```bash
kubectl rollout status deployment/mongodb -n scrollsense --timeout=180s
kubectl rollout status deployment/ai-service -n scrollsense --timeout=180s
kubectl rollout status deployment/backend -n scrollsense --timeout=180s
kubectl rollout status deployment/frontend -n scrollsense --timeout=180s

# Forward frontend locally if not using Ingress /etc/hosts
kubectl port-forward svc/frontend 3000:80 -n scrollsense
```

Then open `http://localhost:3000` (requests to `/api/*` proxy to `backend:5000` inside the cluster!).

---

## 4. Deploying to a Remote Cluster

1. Provision your Kubernetes cluster + Ingress Controller + MongoDB Atlas (recommended for managed backups).
2. Create `scrollsense-secrets` in namespace `scrollsense` with your Atlas `MONGODB_URI`, production `JWT_SECRET`, `DEVICE_TOKEN_SALT`, and matching `AI_SERVICE_KEY`/`INTERNAL_API_KEY`.
3. Update `CORS_ORIGIN` in `k8s/backend/configmap.yaml`, `ALLOWED_ORIGINS` in `k8s/ai-service/configmap.yaml`, and `host` + TLS block in `k8s/ingress.yaml` to match your domain.
4. Encode your remote cluster `kubeconfig` in Base64 and save it as `KUBE_CONFIG_DATA` in GitHub **Settings → Environments → production**. Every passing CI run on `main` will automatically build, push to GHCR, roll out immutable SHA tags, and verify health probes.

---

## 5. Monitoring & Troubleshooting

```bash
# Inspect pods, services, HPAs, and events
kubectl get pods,svc,hpa,ingress -n scrollsense
kubectl get events -n scrollsense --sort-by='.lastTimestamp'

# Check CPU & memory usage (requires metrics-server)
kubectl top pods -n scrollsense

# Stream application logs
kubectl logs -l app=backend -n scrollsense --tail=100 -f
kubectl logs -l app=ai-service -n scrollsense --tail=100 -f
kubectl logs -l app=frontend -n scrollsense --tail=100 -f

# Verify liveness/readiness probe endpoints from inside the cluster
kubectl run curl-debug --rm -i --restart=Never -n scrollsense --image=curlimages/curl:8.11.1 -- \
  sh -c 'curl -sS http://backend:5000/health && echo && curl -sS http://ai-service:8000/health && echo && curl -sS http://frontend:80/healthz'
```

### Common Troubleshooting
- **Pod stuck in `ImagePullBackOff`**: Ensure GHCR images exist for the repo and are public, or configure `imagePullSecrets` if private.
- **`backend` failing readiness probe (`503 DEGRADED`)**: Inspect `kubectl logs deploy/backend -n scrollsense` and confirm `MONGODB_URI` in `scrollsense-secrets` resolves cleanly.
- **`NetworkPolicy` blocking traffic**: Verify your Ingress controller runs in `ingress-nginx` (or update `namespaceSelector` in `k8s/networkpolicy.yaml` to match your Ingress controller namespace).

---

## 6. Rollback Procedures

```bash
# Check deployment revision history
kubectl rollout history deployment/backend -n scrollsense

# Roll back immediately to the previous working ReplicaSet
kubectl rollout undo deployment/backend -n scrollsense
kubectl rollout undo deployment/ai-service -n scrollsense
kubectl rollout undo deployment/frontend -n scrollsense

# Verify rollback status
kubectl rollout status deployment/backend -n scrollsense
```
