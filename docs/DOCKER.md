# ScrollSense Docker & Docker Compose Guide

This guide covers containerized local development, multi-stage production Dockerfiles, `.dockerignore` hygiene, and troubleshooting on Windows, Linux, and macOS.

---

## 1. Docker Architecture

ScrollSense builds **three server-side container images** (all running as **non-root users** with explicit health checks and minimal base images) plus uses the official `mongo:7.0` image for persistence. The Chrome Extension (`extension/`) is built and packaged strictly as a client-side `.zip` bundle and is never containerized.

| Service | Dockerfile | Base Images (Builder → Runner) | Runtime User | Container Port | Health Check |
|---|---|---|---|---|---|
| **Backend API** | `backend/Dockerfile` | `node:22-alpine` → `node:22-alpine` | `node` | `5000` | `GET http://localhost:5000/health` |
| **Frontend SPA** | `frontend/Dockerfile` | `node:22-alpine` → `nginx:1.27-alpine` | `nginx` (UID `101`) | `8080` | `GET http://localhost:8080/healthz` |
| **AI Microservice** | `ai-service/Dockerfile` | `python:3.12-slim` → `python:3.12-slim` | `appuser` (UID `10001`) | `8000` | `GET http://localhost:8000/health` |
| **MongoDB** | Official `mongo:7.0` | `mongo:7.0` | `mongodb` (UID `999`) | `27017` | `mongosh --eval 'db.adminCommand("ping")'` |

### Security & Size Optimizations
- **No dev dependencies in production images:**
  - `backend/Dockerfile` compiles TypeScript in Stage 1 and runs `npm ci --omit=dev` in Stage 2.
  - `frontend/Dockerfile` compiles Vite static assets in Stage 1 and copies only `frontend/dist` to unprivileged Nginx Alpine in Stage 2.
  - `ai-service/Dockerfile` builds a clean `/opt/venv` strictly from pinned `ai-service/requirements.txt` (test packages live separately in `ai-service/requirements-dev.txt`).
- **`.dockerignore` coverage:**
  - Root `.dockerignore` blocks `.git`, `node_modules`, `.env*`, `.pytest_cache`, `extension`, `tests`, and local artifacts from entering container build contexts.
  - Per-service `.dockerignore` files (`backend/.dockerignore`, `frontend/.dockerignore`, `ai-service/.dockerignore`) also guard standalone builds.

---

## 2. Prerequisites

- **Docker Engine** & **Docker Compose v2** (`docker compose version`)
  - **Windows / macOS:** Install [Docker Desktop](https://www.docker.com/products/docker-desktop/) and ensure the Docker daemon is running before executing commands.
  - **Linux:** Install `docker-ce` and `docker-compose-plugin`.

---

## 3. Running Locally with Docker Compose

### Step 1: Configure Environment Variables

- **Windows PowerShell:**
  ```powershell
  Copy-Item .env.example .env
  ```
- **Linux / macOS:**
  ```bash
  cp .env.example .env
  ```

Edit `.env` to set secure local/dev values for `JWT_SECRET`, `DEVICE_TOKEN_SALT`, and `INTERNAL_API_KEY` (and optional `GEMINI_API_KEY` / `OPENAI_API_KEY` if not using `LLM_PROVIDER=fallback`).

### Step 2: Build and Start Containers

```bash
docker compose up -d --build
```

Verify all 4 services pass health checks:

```bash
docker compose ps
```

### Service Endpoints
- **Web Dashboard (Nginx SPA):** `http://localhost:3000`
- **Frontend Health Probe:** `http://localhost:3000/healthz`
- **Backend API:** `http://localhost:5000/api/v1`
- **Backend Health Probe:** `http://localhost:5000/health`
- **FastAPI AI Microservice:** `http://localhost:8000/health`
- **MongoDB:** `localhost:27017`

---

## 4. Building Individual Images Manually

Run from the **monorepo root** (`ScrollSense/`):

```bash
docker build -f backend/Dockerfile -t scrollsense-backend:local .
docker build -f frontend/Dockerfile --build-arg VITE_API_URL=/api/v1 -t scrollsense-frontend:local .
docker build -f ai-service/Dockerfile -t scrollsense-ai-service:local .
```

---

## 5. Logs, Inspection & Cleanup

```bash
# Follow live logs across all services
docker compose logs -f

# Follow logs for a single service
docker compose logs -f backend ai-service

# Check container resource usage
docker stats

# Stop containers (preserves MongoDB volume)
docker compose down

# Stop containers AND remove MongoDB volume (destructive reset)
docker compose down -v
```
