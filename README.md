# ☁️ NexusCloud — Professional Cloud Web Application

[![React](https://img.shields.io/badge/Frontend-React%2018%20%7C%20TypeScript-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![FastAPI](https://img.shields.io/badge/Backend-FastAPI%20%7C%20Python%203.12-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![MySQL](https://img.shields.io/badge/Database-MySQL%208.0-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Docker](https://img.shields.io/badge/Containerization-Docker%20%7C%20Compose-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![Nginx](https://img.shields.io/badge/Web%20Server-Nginx%20Reverse%20Proxy-009639?logo=nginx&logoColor=white)](https://nginx.org/)
[![AWS](https://img.shields.io/badge/Cloud-AWS%20EC2-FF9900?logo=amazon-aws&logoColor=white)](https://aws.amazon.com/ec2/)

**NexusCloud** is a professional-grade, full-stack cloud infrastructure management dashboard and containerized deployment platform. It features a modern, responsive Single-Page Application (SPA) built with React 18 and TypeScript, integrated with a high-performance Python FastAPI backend, backed by MySQL 8 with Alembic migrations, and orchestrated end-to-end using Docker Compose behind an Nginx reverse proxy on AWS EC2.

---

## 📌 Table of Contents
1. [Project Overview](#-project-overview)
2. [Workflow Diagram](#-workflow-diagram)
3. [Key Features](#-key-features)
4. [Tech Stack](#-tech-stack)
5. [System Architecture](#-system-architecture)
6. [Project Structure](#-project-structure)
7. [Getting Started & Local Execution](#-getting-started--local-execution)
   - [Prerequisites](#prerequisites)
   - [Environment Configuration](#1-environment-configuration)
   - [Docker Compose Deployment (Recommended)](#2-docker-compose-deployment-recommended)
   - [Manual Local Development Setup](#3-manual-local-development-setup)
8. [Docker Compose Services & Healthchecks](#-docker-compose-services--healthchecks)
9. [AWS EC2 Production Deployment](#-aws-ec2-production-deployment)
10. [API Endpoints & Documentation](#-api-endpoints--documentation)
11. [Security Considerations](#-security-considerations)
12. [Author](#-author)

---

## 🌐 Project Overview

Modern cloud platforms require unified observability, robust container workload lifecycle management, and reliable deployment workflows. **NexusCloud** was developed to demonstrate enterprise-grade engineering practices:

- **Decoupled 3-Tier Architecture:** Complete separation between the presentation layer (React SPA), application logic layer (FastAPI ASGI), and persistence layer (MySQL 8 with Alembic ORM migrations).
- **Zero-Downtime Container Orchestration:** Docker Compose coordinates container startup using explicit dependency healthchecks (`service_healthy`).
- **Production-Ready Reverse Proxy:** Nginx routes client traffic, serves static assets with gzip compression, handles React HTML5 history routing (`try_files`), and proxies `/api/` endpoints to the backend container.
- **Dual Database Flexibility:** Runs on persistent MySQL 8 in Docker/production, with automatic fallback to SQLite (`nexus.db`) for zero-dependency local development.

---

## 🔄 Workflow Diagram

The end-to-end development, containerization, and deployment lifecycle followed during the building of NexusCloud is illustrated below:

![NexusCloud Engineering Workflow](workflow_diagram.png)

### Workflow Stages:
1. **Requirement Analysis:** Formulated 3-tier system requirements, role-based access specifications, and cloud telemetry metrics.
2. **Technology Selection:** Selected React 18, Vite, TypeScript, Tailwind CSS, Python FastAPI, SQLAlchemy 2.0, Alembic, MySQL 8, and Docker.
3. **Database Design & Modeling:** Modeled 10 relational entities in 3NF (Users, Deployments, Cloud Resources, Containers, Monitoring Metrics, Logs, Settings) and created Alembic migrations.
4. **Backend API & Authentication:** Implemented asynchronous REST API endpoints, direct `bcrypt` password hashing, and stateless JWT Bearer token issuance.
5. **Frontend UI & Dashboard:** Built responsive glassmorphism UI components, interactive Recharts telemetry graphs, and client-side form validation with Zod.
6. **Containerization & Nginx Proxy:** Created multi-stage frontend Dockerfile (`node:20-alpine` → `nginx:alpine`) and configured reverse proxy routing with gzip compression.
7. **Testing & Integration:** Connected services via Docker Compose with automated healthcheck dependency gates and persistent volume storage.
8. **Cloud Deployment & Documentation:** Provisioned AWS EC2 Ubuntu host, mapped DuckDNS dynamic DNS resolution, verified port routing, and produced complete documentation.

---

## ✨ Key Features

- **📊 Central Analytics Dashboard:** Aggregates real-time metrics, system health indicators, 7-day traffic overviews, monthly infrastructure cost calculations, and recent activity logs.
- **⚡ Real-Time Cluster Monitoring:** Live time-series charts displaying CPU load, memory utilization (RAM), and network throughput (Mbps) with automated critical/warning threshold badges.
- **📦 Container Workload Manager:** Live container inventory supporting on-the-fly container deployment, state filtering (Running, Stopped, Failed), resource usage meters, and workload termination.
- **☁️ Cloud Resources Directory:** Multi-region tracking for Compute nodes (AWS EC2), Storage buckets (Amazon S3), and Managed Relational Databases (Amazon RDS).
- **🚀 CI/CD Deployment Pipeline Visualizer:** Interactive 8-stage visual pipeline tracker (Developer → GitHub → Actions → Test → Docker Build → Hub → EC2 → Live) with simulated terminal build logs and abort controls.
- **🔐 Secure JWT Authentication:** User registration, password strength metering, secure login with bcrypt verification, and protected client-side routes via `PrivateRoute`.
- **⚙️ Account & Security Settings:** User profile management, avatar uploads, password change forms, API key generation interfaces, and notification preference controls.
- **📖 Interactive API Documentation:** Auto-generated Swagger UI (`/docs`) and ReDoc (`/redoc`) powered by FastAPI and OpenAPI specifications.

---

## 🛠️ Tech Stack

### Frontend:
- **Framework:** React 18.2 with TypeScript 5.2
- **Build Tool:** Vite 5.2 (Fast HMR & optimized production bundling)
- **Styling:** Tailwind CSS 3.4 with custom glassmorphism theme, PostCSS, and `clsx` / `tailwind-merge`
- **Charts & Data Visualization:** Recharts 2.12 (Area, Line, and Pie charts)
- **Icons & Animation:** Lucide React & Framer Motion 11
- **Forms & Validation:** React Hook Form 7.51 with Zod 3.22 schema resolvers
- **Routing:** React Router DOM 6.22 with protected route wrappers
- **State & Server Cache:** TanStack React Query 5.28 & custom authenticated Fetch API client

### Backend:
- **Framework:** FastAPI 0.111 (Asynchronous Python web framework)
- **ASGI Server:** Uvicorn 0.30 with uvloop standard workers
- **ORM & Database Toolkit:** SQLAlchemy 2.0 with PyMySQL driver
- **Schema Evolution:** Alembic 1.13 for declarative migrations
- **Data Validation:** Pydantic 2.7 & `pydantic-settings`
- **Security & Cryptography:** Direct `bcrypt` 4.0 password hashing and `python-jose` for JWT (HS256) validation

### Infrastructure & Deployment:
- **Containerization:** Docker & Docker Compose
- **Web Server & Reverse Proxy:** Nginx Alpine (Gzip, SPA fallback, static asset caching)
- **Database:** MySQL 8.0 (InnoDB engine with persistent named volume)
- **Cloud Infrastructure:** AWS EC2 (Ubuntu 22.04 LTS)
- **Domain & DNS:** DuckDNS dynamic domain resolution

---

## 🏗️ System Architecture

NexusCloud follows a containerized three-tier architecture running inside an isolated Docker bridge network:

```text
                             Client Web Browser
                                     │
                                     │ HTTP (Port 80 / 3000)
                                     ▼
                     ┌───────────────────────────────┐
                     │     DuckDNS Dynamic DNS       │
                     └───────────────┬───────────────┘
                                     │
                                     ▼
                        AWS EC2 Host (Ubuntu Linux)
     ┌───────────────────────────────────────────────────────────────┐
     │                     Docker Network Engine                     │
     │                                                               │
     │   ┌───────────────────────────────────────────────────────┐   │
     │   │                    Nginx Web Server                   │   │
     │   │               (Frontend Container: Port 80)           │   │
     │   │                                                       │   │
     │   │   • Serves Built React 18 SPA (Static Assets)         │   │
     │   │   • Handles SPA Routing (try_files -> index.html)     │   │
     │   │   • Applies Gzip Compression & Cache-Control          │   │
     │   └───────────┬───────────────────────────┬───────────────┘   │
     │               │                           │                   │
     │               │ /api/*                    │ /health           │
     │               ▼                           ▼                   │
     │   ┌───────────────────────────────────────────────────────┐   │
     │   │                    FastAPI Backend                    │   │
     │   │                 (API Container: Port 8000)            │   │
     │   │                                                       │   │
     │   │   • Asynchronous REST API Endpoints                   │   │
     │   │   • JWT Authentication & Bcrypt Password Hashing      │   │
     │   │   • Pydantic Request Validation & Responses           │   │
     │   │   • SQLAlchemy 2.0 ORM & Generic Repositories         │   │
     │   └───────────────────────────┬───────────────────────────┘   │
     │                               │                               │
     │                               │ SQL Connection (Port 3306)    │
     │                               ▼                               │
     │   ┌───────────────────────────────────────────────────────┐   │
     │   │                    MySQL 8.0 Engine                   │   │
     │   │                  (DB Container: Port 3306)            │   │
     │   │                                                       │   │
     │   │   • Relational Schema (10 Tables in 3NF)              │   │
     │   │   • Alembic Migration Versioning                      │   │
     │   │   • Data Persistent Volume (mysql_data)               │   │
     │   └───────────────────────────────────────────────────────┘   │
     └───────────────────────────────────────────────────────────────┘
```

---

## 📂 Project Structure

```text
.
├── backend/
│   ├── alembic/                      # Database migration scripts
│   │   ├── versions/
│   │   │   └── 001_initial_schema.py # Full 10-table schema migration
│   │   ├── env.py                    # Alembic execution environment
│   │   └── script.py.mako            # Migration template
│   ├── app/
│   │   ├── core/
│   │   │   ├── exceptions.py         # Custom application exceptions & handlers
│   │   │   └── responses.py          # Unified JSON envelope response helpers
│   │   ├── models/
│   │   │   └── domain.py             # 10 SQLAlchemy ORM database models
│   │   ├── repositories/
│   │   │   ├── base.py               # Generic BaseRepository[ModelType] CRUD
│   │   │   └── domain.py             # Domain-specific repositories
│   │   ├── routers/
│   │   │   ├── api.py                # Dashboard, Deployments, Resources, Containers
│   │   │   └── auth.py               # Register, Login, Profile, Refresh
│   │   ├── schemas/
│   │   │   └── domain.py             # Pydantic validation and serialization schemas
│   │   ├── services/
│   │   │   ├── auth.py               # User authentication logic
│   │   │   └── domain.py             # Business logic layer
│   │   ├── config.py                 # Pydantic BaseSettings & environment loader
│   │   ├── database.py               # Engine initialization & session dependency
│   │   ├── dependencies.py           # OAuth2 Bearer token parser
│   │   ├── logger.py                 # Centralized logging configuration
│   │   ├── main.py                   # FastAPI app entry point, CORS & routes
│   │   └── security.py               # Bcrypt password hashing & JWT generation
│   ├── utils/
│   │   └── init_db.py                # Database seeding script (mock user & data)
│   ├── alembic.ini                   # Alembic configuration file
│   ├── Dockerfile                    # Python 3.12-slim production container
│   └── requirements.txt              # Pinned Python dependencies
├── src/
│   ├── components/
│   │   ├── ui/                       # Reusable headless UI library (Button, Card, Badge, etc.)
│   │   └── PrivateRoute.tsx          # JWT authentication route guard
│   ├── layouts/
│   │   ├── AuthLayout.tsx            # Centered split-screen authentication layout
│   │   ├── DashboardLayout.tsx       # Collapsible sidebar, topbar & notifications
│   │   └── MainLayout.tsx            # Public landing & documentation layout
│   ├── lib/
│   │   ├── api.ts                    # Centralized Fetch client with auto-Bearer auth
│   │   └── utils.ts                  # Class merge utility (cn)
│   ├── pages/
│   │   ├── Dashboard.tsx             # Analytics dashboard & overview charts
│   │   ├── DeploymentPipeline.tsx    # CI/CD visual tracker & live build log terminal
│   │   ├── CloudResources.tsx        # Cloud infrastructure asset management (EC2/S3/RDS)
│   │   ├── Containers.tsx            # Container workloads directory & controls
│   │   ├── Monitoring.tsx            # Real-time CPU, RAM, and network telemetry
│   │   ├── Settings.tsx              # User profile, password, and preference controls
│   │   ├── Landing.tsx               # Marketing landing page
│   │   ├── Login.tsx                 # Login page with validation
│   │   ├── Register.tsx              # Account registration with password strength meter
│   │   ├── Documentation.tsx         # In-app architecture & API guide
│   │   └── NotFound.tsx              # 404 page
│   ├── App.tsx                       # React Router configuration & QueryClientProvider
│   ├── main.tsx                      # React root entry point
│   └── index.css                     # Tailwind CSS imports & custom styles
├── Dockerfile                        # Multi-stage frontend build (Node 20 -> Nginx Alpine)
├── docker-compose.yml                # Multi-service container orchestration
├── nginx.conf                        # Nginx reverse proxy, gzip, and SPA routing
├── package.json                      # Frontend dependencies and npm scripts
├── tailwind.config.js                # Tailwind CSS theme & color configuration
├── tsconfig.json                     # TypeScript compiler configuration
├── vite.config.ts                    # Vite build configuration
├── workflow_diagram.png              # 8-step project engineering workflow diagram
├── .env.example                      # Root environment variables template
└── .gitignore                        # Git exclusion rules for secrets and build artifacts
```

---

## 🚀 Getting Started & Local Execution

### Prerequisites
- [Docker](https://docs.docker.com/get-docker/) (v24.0+) and [Docker Compose](https://docs.docker.com/compose/) (v2.20+)
- *Alternative for manual development:* [Node.js](https://nodejs.org/) (v18 or v20) and [Python](https://www.python.org/) (v3.10+)

---

### 1. Environment Configuration

Clone the repository and copy the environment template:

```bash
git clone https://github.com/Sachidanandanayak/professional-cloud-web-app.git
cd professional-cloud-web-app
cp .env.example .env
```

Review `.env` to verify your local settings:

```env
# Backend Secrets
SECRET_KEY=dev_secret_key_nexuscloud_2026
JWT_SECRET=dev_jwt_secret_nexuscloud_2026

# Database Credentials
DB_ROOT_PASSWORD=password
MYSQL_DATABASE=nexuscloud

# CORS & Frontend URLs
CORS_ORIGINS=http://localhost:3000,http://localhost:5173
VITE_API_URL=/api
```

---

### 2. Docker Compose Deployment (Recommended)

Build and launch all services in detached mode:

```bash
docker compose up -d --build
```

#### Check Service Status:
```bash
docker compose ps
```

All three services (`db`, `api`, `frontend`) will report `healthy`.

#### Access Points:
| Service | URL | Description |
| :--- | :--- | :--- |
| **Frontend Application** | `http://localhost:3000` | Full React SPA Dashboard |
| **Backend API Direct** | `http://localhost:8000/api` | FastAPI REST endpoints |
| **Interactive API Docs** | `http://localhost:8000/docs` | Swagger UI documentation |
| **API Health Check** | `http://localhost:8000/health` | System health probe |
| **MySQL Database** | `localhost:3307` | Host-mapped database port |

#### Seed Initial Sample Data (Optional):
```bash
docker compose exec api python utils/init_db.py
```
*Creates an admin account (`admin@nexuscloud.com` / `password123`) and initial mock deployments.*

#### Stop Application:
```bash
docker compose down
```
*(To wipe persistent database data as well, add `-v`: `docker compose down -v`)*

---

### 3. Manual Local Development Setup

If you prefer running services directly on your host:

#### Backend (Python & SQLite / MySQL):
```bash
cd backend
python -m venv venv
# On Windows:
.\venv\Scripts\activate
# On Linux/macOS:
source venv/bin/activate

pip install -r requirements.txt
alembic upgrade head
uvicorn app.main:app --reload --port 8000
```
*(When `MYSQL_HOST` is left unset in `.env`, the backend automatically uses `nexus.db` via SQLite).*

#### Frontend (Vite Dev Server):
```bash
# In the project root:
npm install
npm run dev
```
Open `http://localhost:5173` in your browser.

---

## 🐳 Docker Compose Services & Healthchecks

The multi-container orchestration is defined in `docker-compose.yml`:

```yaml
services:
  # 1. MySQL 8 Database
  db:
    image: mysql:8.0
    restart: always
    ports: ["3307:3306"]
    volumes: [mysql_data:/var/lib/mysql]
    healthcheck:
      test: ["CMD-SHELL", "mysqladmin ping -h 127.0.0.1 -u root -p$$MYSQL_ROOT_PASSWORD || exit 1"]
      interval: 5s
      timeout: 10s
      retries: 12
      start_period: 15s

  # 2. FastAPI Backend
  api:
    build: ./backend
    restart: always
    ports: ["8000:8000"]
    depends_on:
      db:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 10s

  # 3. React Frontend + Nginx
  frontend:
    build:
      context: .
      args:
        - VITE_API_URL=${VITE_API_URL:-/api}
    restart: always
    ports: ["3000:80"]
    depends_on:
      api:
        condition: service_healthy
```

- **Healthcheck Dependency Chain:** `api` waits for `db` to pass ping checks before executing migrations and launching Uvicorn. `frontend` waits for `api` healthcheck before opening traffic.
- **Data Persistence:** Database data is stored in the named Docker volume `mysql_data`, ensuring data survives container restarts.

---

## ☁️ AWS EC2 Production Deployment

NexusCloud is designed for cloud deployment on an **AWS EC2** instance (Ubuntu 22.04 LTS):

```mermaid
flowchart LR
    User["Client Browser"] -->|HTTP / DNS| DuckDNS["DuckDNS (nexuscloud.duckdns.org)"]
    DuckDNS -->|Public IP: 54.x.x.x| EC2["AWS EC2 Security Group (:80, :3000)"]
    EC2 --> Nginx["Nginx Reverse Proxy"]
    Nginx --> React["Built SPA Bundle"]
    Nginx -->|/api/| FastAPI["FastAPI ASGI Container"]
    FastAPI --> MySQL["MySQL 8 Container"]
```

### Production Setup Steps:

1. **Provision EC2 Instance:**
   - AMI: Ubuntu Server 22.04 LTS (t2.micro / t3.small)
   - Security Group Inbound Rules:
     - `SSH (Port 22)` — Restricted to your IP
     - `HTTP (Port 80)` — `0.0.0.0/0` (Anywhere)
     - `Custom TCP (Port 3000)` — `0.0.0.0/0` (Frontend host port)

2. **Install Docker on EC2:**
   ```bash
   sudo apt update && sudo apt upgrade -y
   curl -fsSL https://get.docker.com -o get-docker.sh
   sudo sh get-docker.sh
   sudo usermod -aG docker ubuntu
   newgrp docker
   ```

3. **Configure Dynamic Domain (DuckDNS):**
   - Point your chosen DuckDNS domain (e.g., `yourdomain.duckdns.org`) to your EC2 instance's Elastic/Public IPv4 address.
   - Configure a cron job on EC2 to periodically keep the DuckDNS IP mapping refreshed.

4. **Deploy Containers:**
   ```bash
   git clone https://github.com/Sachidanandanayak/professional-cloud-web-app.git
   cd professional-cloud-web-app
   cp .env.example .env
   # Edit .env to set strong production SECRET_KEY and JWT_SECRET
   docker compose up -d --build
   ```

5. **Nginx Reverse Proxy in Action:**
   In [nginx.conf](nginx.conf), `/api/` traffic is routed internally to the `api` container:
   ```nginx
   location /api/ {
       proxy_pass http://api:8000/api/;
       proxy_set_header Host $host;
       proxy_set_header X-Real-IP $remote_addr;
       proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
       proxy_set_header X-Forwarded-Proto $scheme;
   }
   ```

---

## 📡 API Endpoints & Documentation

Interactive API documentation is automatically generated by FastAPI:
- **Swagger UI:** `http://localhost:8000/docs`
- **ReDoc:** `http://localhost:8000/redoc`
- **OpenAPI Schema:** `http://localhost:8000/api/openapi.json`

### Key Endpoints Overview:

| Category | Method | Endpoint | Description | Auth Required |
| :--- | :---: | :--- | :--- | :---: |
| **System** | `GET` | `/health` | API and server health status | No |
| **Auth** | `POST` | `/api/auth/register` | Register new user account | No |
| **Auth** | `POST` | `/api/auth/login` | Authenticate and receive JWT Bearer token | No |
| **Auth** | `GET` | `/api/auth/profile` | Retrieve authenticated user profile | Yes (Bearer) |
| **Dashboard** | `GET` | `/api/dashboard/summary` | Summary stats (deployments, costs, resources) | Yes (Bearer) |
| **Dashboard** | `GET` | `/api/dashboard/statistics` | Time-series telemetry points for CPU & RAM | Yes (Bearer) |
| **Deployments**| `GET` | `/api/deployments` | List all project deployment records | Yes (Bearer) |
| **Deployments**| `POST` | `/api/deployments` | Create new deployment record | Yes (Bearer) |
| **Deployments**| `DELETE`| `/api/deployments/{id}` | Remove deployment record | Yes (Bearer) |
| **Resources** | `GET` | `/api/resources` | List cloud resources (EC2, S3, RDS) | Yes (Bearer) |
| **Resources** | `POST` | `/api/resources` | Provision new cloud asset | Yes (Bearer) |
| **Resources** | `DELETE`| `/api/resources/{id}` | Terminate cloud asset | Yes (Bearer) |
| **Containers** | `GET` | `/api/containers` | List active container workloads | Yes (Bearer) |
| **Containers** | `POST` | `/api/containers` | Launch new container workload | Yes (Bearer) |
| **Containers** | `DELETE`| `/api/containers/{id}` | Delete container workload | Yes (Bearer) |

---

## 🔒 Security Considerations

- **Password Hashing:** Passwords are never stored in plain text. Hashing is performed with `bcrypt` using cryptographic salt generation.
- **Stateless Authentication:** Secure JWT access tokens signed with `HS256` and strict expiration timestamps.
- **Environment Isolation:** Credentials, database passwords, and secrets are injected via `.env` files and excluded via `.gitignore`.
- **CORS Protection:** Configured tightly via FastAPI middleware to restrict API consumption to whitelisted origins.
- **Network Boundaries:** Database port 3306 is not exposed externally in Docker; the database communicates solely within the private Docker bridge network.

---

## 👨‍💻 Author

**Sachidananda Nayak**  
*B.Tech in Computer Science & Engineering*  
GitHub: [@Sachidanandanayak](https://github.com/Sachidanandanayak)
