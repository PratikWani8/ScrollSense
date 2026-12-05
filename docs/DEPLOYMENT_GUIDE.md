# ScrollSense Production Deployment Guide

This guide provides a high-level overview of deploying ScrollSense in production across Docker Compose, Kubernetes, and managed platforms. For focused guides, see:

- **[CI/CD & Release Architecture](CI_CD.md)** — GitHub Actions workflows, GHCR, branch protection, extension `.zip` releases
- **[Docker & Docker Compose Guide](DOCKER.md)** — Multi-stage non-root images, `.dockerignore`, local container stack
- **[Kubernetes Guide](KUBERNETES.md)** — `k8s/` manifests, Minikube/kind setup, remote rollouts, probes, NetworkPolicies, rollback

---

## 1. System Architecture & Topology

```text
                  ┌───────────────────────────────┐
                  │    Google Chrome Extension    │
                  │    (Manifest V3 / Offline)    │
                  └───────────────┬───────────────┘
                                  │ HTTPS (Paired Sync)
                                  ▼
┌───────────────────────────────┬───────────────────────────────┐
│        Frontend (SPA)         │         Backend (API)         │
│   Unprivileged Nginx /:8080   │       Node.js / Port 5000     │
│   (try_files + /api proxy)    │     (Express + Rate Limit)    │
└───────────────────────────────┴───────────────┬───────────────┘
                                                │
                       ┌────────────────────────┴────────────────────────┐
                       │                                                 │
                       ▼                                                 ▼
        ┌───────────────────────────────┐                 ┌───────────────────────────────┐
        │      MongoDB Database         │                 │    FastAPI AI Microservice    │
        │   Port 27017 / Mongo 7.0      │                 │         Port 8000             │
        │   (Replica Set or Atlas)      │                 │   (Protected by X-Internal-Key│
        └───────────────────────────────┘                 └───────────────────────────────┘
```

---

## 2. Quick Start: Local Multi-Container Deployment

```bash
cp .env.example .env
docker compose up -d --build
docker compose ps
```

Services will be accessible at:
- **Web Dashboard:** `http://localhost:3000`
- **Backend API:** `http://localhost:5000/api/v1`
- **AI Microservice:** `http://localhost:8000/health`
- **MongoDB:** `localhost:27017`

---

## 3. Production Environment Variables Inventory

| Variable | Service | Description | Recommended Production Setting |
| :--- | :--- | :--- | :--- |
| `NODE_ENV` | Backend | Environment flag | `production` |
| `PORT` | Backend | API Port | `5000` |
| `MONGODB_URI` | Backend | Database connection | MongoDB Atlas `mongodb+srv://...` connection string |
| `JWT_SECRET` | Backend | Auth signing key | Random 64-character secret |
| `JWT_EXPIRES_IN` | Backend | Auth token TTL | `7d` |
| `CORS_ORIGIN` | Backend | Allowed web origins | Comma-separated origins (e.g. `https://app.scrollsense.io`) |
| `DEVICE_TOKEN_SALT` | Backend | Salt for device hashes | Unique 64-character random salt |
| `AI_SERVICE_URL` | Backend | Internal AI endpoint | `http://ai-service:8000` |
| `AI_SERVICE_KEY` | Backend | Shared secret header | Random 32+ character key |
| `INTERNAL_API_KEY` | AI Service | Shared secret validator | Must match `AI_SERVICE_KEY` |
| `LLM_PROVIDER` | AI Service | Model provider | `fallback` (zero external deps), `gemini`, or `openai` |
| `GEMINI_API_KEY` | AI Service | Google AI Studio Key | Optional when `LLM_PROVIDER=fallback` |
| `OPENAI_API_KEY` | AI Service | OpenAI API Key | Optional when `LLM_PROVIDER=fallback` |
| `VITE_API_URL` | Frontend | Build-time API root | `/api/v1` (via Nginx reverse proxy) or public API URL |

---

## 4. Health & Readiness Monitoring

- **Backend Health:** `GET /health` and `GET /api/v1/health` — Returns `200 OK` (`HEALTHY`, database `CONNECTED`) or `503 Service Unavailable` (`DEGRADED`).
- **AI Microservice Health:** `GET /health` — Returns `200 OK` (`healthy`) with active LLM provider status.
- **Frontend SPA Health:** `GET /healthz` — Returns `200 OK` (`healthy`) directly from unprivileged Nginx (`:8080`).

---

## 5. Database Backup & Disaster Recovery

```bash
# Dump complete database to an archive
mongodump --uri="mongodb://localhost:27017/scrollsense" --archive=backup-$(date +%F).gz --gzip

# Restore from gzipped archive
mongorestore --uri="mongodb://localhost:27017/scrollsense" --archive=backup-YYYY-MM-DD.gz --gzip --drop
```
