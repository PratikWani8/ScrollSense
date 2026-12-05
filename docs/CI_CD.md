# ScrollSense CI/CD & Release Architecture

This guide documents the GitHub Actions pipelines, GitHub Container Registry (GHCR) publishing, Chrome Extension artifact generation, security scanning, and branch protection configuration for `PratikWani8/ScrollSense`.

---

## 1. DevOps Separation of Concerns

ScrollSense cleanly separates **client-side browser distribution** from **server-side cloud workloads**:

| Component | Runtime Target | Pipeline Output | Deployed to Kubernetes? |
|---|---|---|---|
| **Chrome Extension (`extension/`)** | Desktop Chrome (Manifest V3) | `scrollsense-extension-v<version>.zip` | **No** (client-side browser extension) |
| **React Frontend (`frontend/`)** | Unprivileged Nginx Alpine (`:8080`) | `ghcr.io/pratikwani8/scrollsense-frontend` | **Yes** |
| **Express Backend (`backend/`)** | Node.js 22 Alpine (`:5000`) | `ghcr.io/pratikwani8/scrollsense-backend` | **Yes** |
| **FastAPI AI Service (`ai-service/`)** | Python 3.12 Slim (`:8000`) | `ghcr.io/pratikwani8/scrollsense-ai-service` | **Yes** |
| **MongoDB (`mongo:7.0`)** | Database / Atlas | Stateful workload or MongoDB Atlas | **Required by Backend** (or external Atlas) |

---

## 2. Continuous Integration (`.github/workflows/ci.yml`)

Triggered on `push` and `pull_request` for branches `main`, `develop`, `feature/**`, and `bugfix/**`.

### Jobs Executed

1. **`frontend-ci`**
   - Sets up Node.js 22 with `npm` cache and installs locked dependencies (`npm ci` when `package-lock.json` is present).
   - Runs ESLint (`frontend/eslint.config.mjs`) against `frontend/src`.
   - Runs TypeScript type-checking (`npm --workspace=frontend run typecheck`).
   - Runs Vitest + Testing Library unit tests (`npm --workspace=frontend run test:run`).
   - Builds production SPA assets (`npm --workspace=frontend run build`) and uploads `frontend/dist/`.

2. **`extension-ci`**
   - Validates `extension/manifest.json` for Manifest V3 (`manifest_version === 3`, service worker, content scripts, popup, icons).
   - Runs TypeScript type-checking (`npm --workspace=extension run typecheck`) and all extension unit/integration tests (`npm run test:extension:run`).
   - Builds `extension/dist/` (`npm run build:extension`), verifies assets, and packages `extension/dist-zip/scrollsense-extension-v<version>.zip` (`npm run package:extension`).
   - Uploads the `.zip` as a workflow artifact.

3. **`backend-ci`**
   - Provisions a `mongo:7.0` service container with health checks on port `27017`.
   - Runs `npm ci`, `npm --workspace=backend run typecheck`, integration tests (`npm run test:backend`), and compiles TypeScript (`npm run build:backend`).

4. **`python-ai-ci`**
   - Sets up Python 3.12 with `pip` caching and installs `ai-service/requirements-dev.txt` + `pip-audit`.
   - Runs Ruff lint checks (`ruff check ai-service/app ai-service/tests`).
   - Verifies Python imports (`import app.main`).
   - Boots FastAPI via Uvicorn and verifies HTTP `200` from `GET /health`.
   - Executes `pytest` (`npm run test:ai`) and runs `pip-audit -r ai-service/requirements.txt`.

---

## 3. Continuous Deployment (`.github/workflows/cd.yml`)

Triggered only after the `CI` workflow succeeds on `main` or `develop`, when a version tag (`v*.*.*`) is pushed, or via manual `workflow_dispatch`.

> **Gate Guarantee:** `determine-target` refuses to execute on failed `workflow_run` conclusions (`github.event.workflow_run.conclusion == 'success'`).

### Pipeline Flow

1. **Image Build & GHCR Push (`build-and-push`)**:
   - Uses Docker Buildx and GitHub Actions layer caching.
   - Authenticates to `ghcr.io` with least-privilege `packages: write` (`secrets.GITHUB_TOKEN`).
   - Builds `backend/Dockerfile`, `frontend/Dockerfile`, and `ai-service/Dockerfile`.
   - Tags images with short commit SHA (`sha-<7-chars>`), release tag (when triggered on `v*.*.*`), and environment tag (`latest` on `main`, `dev` on `develop`).
2. **Kubernetes Rollout (`deploy-kubernetes`)**:
   - Targets GitHub Environment `production` (`main` / tags) or `development` (`develop`).
   - Decodes `secrets.KUBE_CONFIG_DATA` if supplied; if no cluster kubeconfig is configured yet, logs clear setup instructions to the job summary without exposing secrets.
   - Applies manifests in `k8s/`, pins deployments to the immutable `sha-<7-chars>` image tag via `kubectl set image`, waits on `kubectl rollout status`, and executes an in-cluster smoke probe against `/health` and `/healthz`.

---

## 4. Chrome Extension Pipeline (`.github/workflows/extension-build.yml`)

Triggered on changes to `extension/**`, pushes to `v*.*.*` tags, or manual dispatch:

1. Validates `extension/manifest.json` (MV3 schema and icon presence).
2. Runs extension type-check and Vitest suite.
3. Builds `extension/dist/` and generates `extension/dist-zip/scrollsense-extension-v<version>.zip`.
4. Uploads the ZIP artifact (`retention-days: 30`).
5. When a version tag (e.g., `v1.0.0`) is pushed, creates a **GitHub Release** attaching the packaged `.zip`.

---

## 5. DevSecOps & Branch Protection (`.github/workflows/security.yml` & `.github/dependabot.yml`)

### Security Automation
- **CodeQL Analysis**: Weekly + PR/push static analysis for `javascript-typescript` and `python`.
- **Trivy Scans**:
  - Repository filesystem, Kubernetes manifests, and Dockerfiles (`fs` scanner checking `vuln,misconfig,secret`).
  - Built production images (`backend`, `frontend`, `ai-service`) reporting `CRITICAL` and `HIGH` findings to GitHub Security (SARIF).
- **Dependency Audits**: `npm audit --omit=dev --audit-level=high` and `pip-audit`.
- **Dependabot**: Weekly automated dependency PRs across npm workspaces, pip (`ai-service`), Dockerfiles, and GitHub Actions.
- **Secret Scanning**: Enable **GitHub Secret Scanning** and **Push Protection** under **Repository Settings → Code security and analysis**.

### Recommended Branch Protection Rules (`main` and `develop`)
In GitHub **Settings → Branches → Branch protection rules**:
1. Enable **Require a pull request before merging** (`main`: at least 1 approval).
2. Enable **Require status checks to pass before merging** and mark these required:
   - `Frontend CI`
   - `Chrome Extension MV3 CI`
   - `Backend API CI`
   - `Python FastAPI AI CI`
3. Enable **Require branches to be up to date before merging**.
4. Disable force pushes and branch deletions on `main`.

---

## 6. Required GitHub Secrets, Environments & GHCR Setup

### GitHub Environments
Create two environments in **Settings → Environments**:
- `production` (optionally add required reviewers + restrict deployment branches to `main` and `v*.*.*` tags)
- `development` (restrict deployment branches to `develop`)

### Required Secrets

| Secret Name | Scope | Purpose |
|---|---|---|
| `GITHUB_TOKEN` | Built-in | Authenticates Docker pushes to `ghcr.io` (`packages: write`) and release publishing |
| `KUBE_CONFIG_DATA` | Environment (`production` / `development`) | Base64-encoded `kubeconfig` for `kubectl` deployments |

**Generating `KUBE_CONFIG_DATA`:**
- **Linux / macOS:**
  ```bash
  base64 -w 0 ~/.kube/config
  ```
- **Windows PowerShell:**
  ```powershell
  [Convert]::ToBase64String([IO.File]::ReadAllBytes("$HOME\.kube\config"))
  ```

### GHCR Package Visibility / Cluster Pull Secrets
- By default, packages pushed to `ghcr.io/pratikwani8/*` inherit repository visibility or can be linked in GitHub **Packages → Package settings**.
- If your GHCR packages are private, create an `imagePullSecret` named `ghcr-secret` in namespace `scrollsense` and attach `imagePullSecrets: [{ name: ghcr-secret }]` to pod specs.

---

## 7. Production Release Procedure

1. Merge verified feature/bugfix PRs into `main` (all CI jobs must be green).
2. Bump `"version"` in `extension/manifest.json` (and workspace `package.json` files if releasing a new version).
3. Create and push a semantic version tag:
   ```bash
   git tag -a v1.0.1 -m "Release v1.0.1"
   git push origin v1.0.1
   ```
4. `extension-build.yml` packages `scrollsense-extension-v1.0.1.zip` and publishes a GitHub Release.
5. `cd.yml` builds and tags container images with both `v1.0.1` and `sha-<commit>`, pushes to GHCR, and rolls out to Kubernetes (when `KUBE_CONFIG_DATA` is configured).

### Rolling Back a Release
- **Kubernetes**: See [KUBERNETES.md](KUBERNETES.md#rollback-procedures) (`kubectl rollout undo`).
- **Docker Compose**: Re-tag or pin a prior immutable `sha-*` image tag and run `docker compose up -d`.
