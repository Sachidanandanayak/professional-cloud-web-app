# ☁️ NexusCloud — Full-Stack Cloud Dashboard

[![React](https://img.shields.io/badge/Frontend-React%2018%20%7C%20TypeScript-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![FastAPI](https://img.shields.io/badge/Backend-FastAPI%20%7C%20Python%203.12-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![MySQL](https://img.shields.io/badge/Database-MySQL%208.0-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Docker](https://img.shields.io/badge/Containerization-Docker%20%7C%20Compose-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![Nginx](https://img.shields.io/badge/Web%20Server-Nginx%20Reverse%20Proxy-009639?logo=nginx&logoColor=white)](https://nginx.org/)

**NexusCloud** is a containerized full-stack cloud management dashboard built with a **React 18 + TypeScript** frontend, a **Python FastAPI** backend, and **MySQL 8** (with **SQLAlchemy 2.0** and **Alembic** migrations), orchestrated with **Docker Compose** behind an **Nginx** reverse proxy.

> **Scope Note for Reviewers:** Authentication, dashboard summary/statistics queries, and CRUD operations for deployments, cloud resources, and containers are backed by FastAPI and SQLAlchemy. Real-time cluster charts, CI/CD pipeline stages/logs, and certain account/OAuth/password-reset flows are simulated or UI-only in the current frontend (detailed in [Implemented vs. Simulated Behavior](#-implemented-vs-simulated-behavior)).

---

## 📌 Table of Contents
1. [Project Overview](#-project-overview)
2. [Workflow Diagram](#-workflow-diagram)
3. [Implemented vs. Simulated Behavior](#-implemented-vs-simulated-behavior)
4. [Tech Stack](#-tech-stack)
5. [System Architecture](#-system-architecture)
6. [Project Structure](#-project-structure)
7. [Full-Stack Setup (Repo Root)](#-full-stack-setup-repo-root)
   - [Option A: Docker Compose (Recommended)](#option-a-docker-compose-recommended)
   - [Option B: Local Development Without Docker](#option-b-local-development-without-docker)
   - [Optional Local Demo Data Seeding](#optional-local-demo-data-seeding-dev-only)
8. [Backend-Only Setup (`backend/`)](#-backend-only-setup-backend)
9. [API Endpoints & Documentation](#-api-endpoints--documentation)
10. [Target Deployment Architecture (AWS EC2)](#-target-deployment-architecture-aws-ec2)
11. [Security Notes](#-security-notes)
12. [Author](#-author)

---

## 🌐 Project Overview

NexusCloud demonstrates a three-tier web application architecture:
- **Presentation Layer:** React 18 SPA bundled with Vite, styled with Tailwind CSS, using React Hook Form + Zod for client-side validation and Recharts for charts.
- **Application Layer:** FastAPI REST API mounted under `/api` with layered routers, services, repositories, Pydantic v2 schemas, standardized JSON response envelopes, `bcrypt` password hashing, and HS256 JWT Bearer authentication.
- **Data Layer:** SQLAlchemy 2.0 ORM with Alembic migrations (`001_initial_schema.py`), supporting **MySQL 8.0** (used by Docker Compose) and automatic **SQLite** fallback (`backend/nexus.db`) when `MYSQL_HOST` is empty.
- **Container & Proxy Layer:** Multi-stage frontend `Dockerfile` (`node:20-alpine` → `nginx:alpine`) serving static SPA assets and proxying `/api/` and `/health` to the `api` container.

---

## 🔄 Workflow Diagram

![NexusCloud Engineering Workflow](workflow_diagram.png)

---

## ✨ Implemented vs. Simulated Behavior

### Backend-Persisted Features
- **Authentication (`/api/auth/*`):** User registration (`POST /api/auth/register`), login returning HS256 JWT Bearer tokens (`POST /api/auth/login`), and profile lookup (`GET /api/auth/profile`). Protected frontend routes use `PrivateRoute` to check for an access token.
- **Dashboard Queries (`/api/dashboard/*`):** `GET /api/dashboard/summary` aggregates deployment counts, resource counts, successful deployments, and monthly cost from the database; `GET /api/dashboard/statistics` returns up to 24 points from `monitoring_metrics`.
- **Resource & Workload CRUD (`/api/deployments`, `/api/resources`, `/api/containers`):** Authenticated `GET`, `POST`, and `DELETE` operations persisted via SQLAlchemy repositories.
- **API Documentation & Health:** Interactive Swagger UI (`/docs`), ReDoc (`/redoc`), OpenAPI schema (`/api/openapi.json`), and `/health`.

### Simulated / UI-Prototype Elements
- **Monitoring (`src/pages/Monitoring.tsx`):** Generates client-side simulated CPU, memory, and network time-series updates every 2 seconds via `setInterval` and displays static alert cards.
- **Deployment Pipeline (`src/pages/DeploymentPipeline.tsx`):** Queries `GET /api/deployments` for the latest project name and version when present, while the 8 pipeline stages, terminal `build.log`, and Cancel button are client-side UI simulation.
- **Dashboard Widgets (`src/pages/Dashboard.tsx`):** System Health progress bars, Cost Breakdown pie chart, and Recent Activity feed display static sample data.
- **Row Controls & Settings (`src/pages/CloudResources.tsx`, `Containers.tsx`, `Settings.tsx`, `ForgotPassword.tsx`):** Start/Stop/Restart/Logs row buttons, GitHub/Google OAuth buttons, Forgot Password submission, and non-profile Settings tabs are UI prototypes; profile edits in `Settings.tsx` persist to browser `localStorage`. `/api/auth/logout` and `/api/auth/refresh` currently return static acknowledgement responses.

---

## 🛠️ Tech Stack

- **Frontend:** React 18, TypeScript 5, Vite 5, Tailwind CSS 3, React Router DOM 6, TanStack React Query 5, React Hook Form + Zod, Recharts, Framer Motion, Lucide React
- **Backend:** Python 3.10+ (3.12 in Docker), FastAPI, Uvicorn, SQLAlchemy 2.0, Alembic, PyMySQL, Pydantic v2, `pydantic-settings`, `bcrypt`, `python-jose`
- **Infrastructure & Tooling:** Docker, Docker Compose, Nginx (`nginx:alpine`), MySQL 8.0

---

## 🏗️ System Architecture

```text
  Browser
     │
     │  HTTP :3000 (Docker Compose) / :5173 (Vite Dev)
     ▼
┌───────────────────────────────────────────────────────────┐
│  Nginx Container (frontend:80 -> host :3000)              │
│  • Serves built React SPA (try_files -> /index.html)      │
│  • Proxies /api/   -> http://api:8000/api/                │
│  • Proxies /health -> http://api:8000/health              │
└──────────────────────────┬────────────────────────────────┘
                           │
                           ▼
┌───────────────────────────────────────────────────────────┐
│  FastAPI Container (api:8000 -> host :8000)               │
│  • Runs `alembic upgrade head` on startup, then Uvicorn   │
│  • JWT auth, bcrypt hashing, SQLAlchemy 2.0 ORM           │
└──────────────────────────┬────────────────────────────────┘
                           │
                           ▼
┌───────────────────────────────────────────────────────────┐
│  MySQL 8.0 Container (db:3306 -> host :3307)              │
│  • Database: nexuscloud                                   │
│  • Named volume: mysql_data                               │
└───────────────────────────────────────────────────────────┘
```

---

## 📂 Project Structure

```text
.
├── backend/
│   ├── alembic/
│   │   ├── versions/001_initial_schema.py  # 10-table initial schema
│   │   └── env.py                          # Reads settings.DATABASE_URL
│   ├── app/
│   │   ├── core/                           # Exceptions & response envelopes
│   │   ├── models/domain.py                # SQLAlchemy ORM models
│   │   ├── repositories/                   # BaseRepository & entity repos
│   │   ├── routers/                        # auth.py & api.py (/api prefix)
│   │   ├── schemas/domain.py               # Pydantic v2 schemas
│   │   ├── services/                       # AuthService & GenericService
│   │   ├── config.py                       # Pydantic BaseSettings (.env)
│   │   ├── database.py                     # Engine & SessionLocal
│   │   ├── dependencies.py                 # JWT get_current_user_id
│   │   ├── main.py                         # FastAPI app & CORS setup
│   │   └── security.py                     # bcrypt & HS256 JWT helpers
│   ├── utils/init_db.py                    # Local/dev sample data seeder
│   ├── .dockerignore
│   ├── .env.example
│   ├── alembic.ini
│   ├── docker-compose.yml                  # Backend-only Compose (db + api)
│   ├── Dockerfile
│   ├── README.md
│   └── requirements.txt
├── src/
│   ├── components/                         # UI primitives & PrivateRoute
│   ├── layouts/                            # Auth, Dashboard, Main layouts
│   ├── lib/api.ts                          # Fetch wrapper & 401 handler
│   ├── pages/                              # App routes & dashboard views
│   ├── App.tsx
│   └── main.tsx
├── .dockerignore
├── .env.example
├── .gitignore
├── docker-compose.yml                      # Full-stack Compose (db + api + frontend)
├── Dockerfile                              # Multi-stage Node 20 -> Nginx Alpine
├── nginx.conf                              # SPA routing & /api reverse proxy
├── package.json
└── vite.config.ts                          # Vite config + dev proxy (/api, /health)
```

---

## 🚀 Full-Stack Setup (Repo Root)

All commands in this section assume your working directory is the **repository root** (`professional-cloud-web-app`).

### Option A: Docker Compose (Recommended)

**Prerequisites:** Docker Desktop / Docker Engine with Docker Compose v2.

1. **Create `.env` from the template** (PowerShell):
   ```powershell
   Copy-Item .env.example .env
   ```
   Edit `.env` to replace placeholder/dev values before non-local use:
   ```env
   FRONTEND_PORT=3000
   API_PORT=8000
   MYSQL_HOST_PORT=3307

   SECRET_KEY=<your-random-secret-key>
   JWT_SECRET=<your-random-jwt-secret>
   DB_ROOT_PASSWORD=<your-mysql-root-password>
   MYSQL_DATABASE=nexuscloud
   CORS_ORIGINS=http://localhost:3000,http://localhost:5173
   VITE_API_URL=/api
   ```

   If any default host port (`3000`, `8000`, `3307`) is already in use, override `FRONTEND_PORT`, `API_PORT`, or `MYSQL_HOST_PORT` in `.env` (or pass them for the session in PowerShell; update `CORS_ORIGINS` as well if accessing the API directly across origins):
   ```powershell
   $env:FRONTEND_PORT=3100; $env:API_PORT=8100; $env:MYSQL_HOST_PORT=3317; docker compose up -d --build
   ```

2. **Build and start the full stack** (`db`, `api`, `frontend`):
   ```powershell
   docker compose up -d --build
   docker compose ps
   ```
   `api` waits for `db` healthcheck (`mysqladmin ping`), runs `alembic upgrade head`, and starts Uvicorn on container port `8000` (host `API_PORT`, default `8000`). `frontend` waits for `api` healthcheck (`/health`) and serves Nginx on container port `80` (host `FRONTEND_PORT`, default `3000`).

3. **Verify URLs (with default ports):**
   - **Frontend App (via Nginx):** `http://localhost:3000` (or `http://localhost:<FRONTEND_PORT>`)
   - **Health Endpoint:** `http://localhost:3000/health` or `http://localhost:8000/health`
   - **Swagger UI:** `http://localhost:8000/docs`
   - **API Base Prefix:** `http://localhost:3000/api` (proxied) or `http://localhost:8000/api` (direct)
   - **MySQL Host Port:** `localhost:3307` (or `localhost:<MYSQL_HOST_PORT>`)

4. **Stop containers (preserves `mysql_data` volume):**
   ```powershell
   docker compose down
   ```

---

### Option B: Local Development Without Docker

**Prerequisites:** Node.js 18+/20+ and Python 3.10+.

1. **Start the backend** from `backend/` (see [Backend-Only Setup (`backend/`)](#-backend-only-setup-backend) — supports SQLite out of the box when `MYSQL_HOST` is empty, or local MySQL).

2. **Install dependencies and start the frontend** from the **repo root** (PowerShell):
   ```powershell
   Copy-Item .env.example .env
   npm ci
   npm run dev
   ```
   - Vite serves the frontend at `http://localhost:5173`.
   - `vite.config.ts` proxies `/api` and `/health` requests to `http://localhost:8000`, so `VITE_API_URL=/api` works during local development without CORS issues.
   - To produce a production bundle locally:
     ```powershell
     npm run build
     ```

---

### Optional Local Demo Data Seeding (Dev Only)

For local testing only (do not run in production), you can seed a sample user and deployment record using `backend/utils/init_db.py`:

- **Inside full-stack Docker Compose (from repo root):**
  ```powershell
  docker compose exec api python utils/init_db.py
  ```
- **Local Python environment (from `backend/`):**
  ```powershell
  python utils/init_db.py
  ```
This creates a local demo account (`admin@nexuscloud.com` / `password123`) and a sample `frontend-web` deployment record.

---

## 🧩 Backend-Only Setup (`backend/`)

For backend-specific setup, Docker Compose (`backend/docker-compose.yml`), Alembic migrations, and SQLite vs. MySQL configuration from the `backend/` directory, see [backend/README.md](backend/README.md).

---

## 📡 API Endpoints & Documentation

- **Swagger UI:** `http://localhost:8000/docs`
- **ReDoc:** `http://localhost:8000/redoc`
- **OpenAPI JSON:** `http://localhost:8000/api/openapi.json`
- **Health Check:** `GET /health`

| Group | Endpoints (`prefix: /api`) | Auth |
| :--- | :--- | :--- |
| **Auth** | `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/profile`, `POST /api/auth/logout`, `POST /api/auth/refresh` | `profile` requires Bearer JWT |
| **Dashboard** | `GET /api/dashboard/summary`, `GET /api/dashboard/statistics` | Bearer JWT |
| **Deployments** | `GET /api/deployments`, `POST /api/deployments`, `DELETE /api/deployments/{id}` | Bearer JWT |
| **Resources** | `GET /api/resources`, `POST /api/resources`, `DELETE /api/resources/{id}` | Bearer JWT |
| **Containers** | `GET /api/containers`, `POST /api/containers`, `DELETE /api/containers/{id}` | Bearer JWT |

---

## ☁️ Target Deployment Architecture (AWS EC2)

No live EC2 provisioning scripts or deployed host configuration are stored in this repository; **AWS EC2 (Ubuntu)** is the target deployment environment for the Docker Compose stack:

1. Provision an Ubuntu EC2 instance with Docker Engine and Docker Compose plugin installed, opening inbound ports `22` (SSH, restricted), `80` (HTTP), and `3000` (or map `frontend` to `80:80` in `docker-compose.yml` for standard HTTP traffic).
2. Clone the repository on the instance, create `.env` from `.env.example` with generated `SECRET_KEY`, `JWT_SECRET`, and `DB_ROOT_PASSWORD`, and set `CORS_ORIGINS` to your instance IP or domain.
3. Run `docker compose up -d --build`.
4. (Recommended for production) Terminate TLS/HTTPS in front of Nginx via Certbot/Let's Encrypt or an AWS Application Load Balancer with ACM, and configure DNS (e.g., DuckDNS or Route 53) to point to the instance IP.

---

## 🔒 Security Notes

- Passwords are hashed using `bcrypt` with per-password salts (`backend/app/security.py`).
- JWT tokens are signed with `HS256` (`ACCESS_TOKEN_EXPIRE_MINUTES=1440` by default in `backend/app/config.py`).
- `backend/app/config.py` emits a startup warning if default `SECRET_KEY` or `JWT_SECRET` values are active; always supply unique secrets via `.env` or environment variables outside local testing.
- `.gitignore` and `.dockerignore` exclude `.env`, `*.db`, virtual environments, and build caches from Git commits and Docker build contexts.

---

## 👨‍💻 Author

**Sachidananda Nayak**  
*B.Tech in Computer Science & Engineering*  
GitHub: [@Sachidanandanayak](https://github.com/Sachidanandanayak)
