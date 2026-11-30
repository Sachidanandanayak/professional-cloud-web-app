# NexusCloud — FastAPI Backend

This directory contains the Python FastAPI backend for **NexusCloud**, using SQLAlchemy 2.0, Alembic migrations, `bcrypt` password hashing, and HS256 JWT authentication.

## Architecture & Database Behavior

- **Framework:** FastAPI + Uvicorn (Python 3.10+ locally, Python 3.12 in Docker)
- **Layered Design:** `Router (app/routers/) -> Service (app/services/) -> Repository (app/repositories/) -> Database (app/models/)`
- **Database Selection (`app/config.py`):**
  - **SQLite fallback:** When `MYSQL_HOST` is empty (`""`), `DATABASE_URL` defaults to `sqlite:///./nexus.db` (relative to `backend/`).
  - **MySQL 8.0:** When `MYSQL_HOST` is set, `DATABASE_URL` connects via `mysql+pymysql://<MYSQL_USER>:<MYSQL_PASSWORD>@<MYSQL_HOST>:<MYSQL_PORT>/<MYSQL_DATABASE>`.
- **Important:** `app/config.py` reads `.env` from the current working directory (`env_file = ".env"`), so run all backend commands from inside `backend/`.

---

## Option 1: Backend-Only Docker Compose (MySQL 8 + FastAPI)

Run all commands from the **`backend/`** directory:

```powershell
cd backend
docker compose up -d --build
docker compose ps
```

- `backend/docker-compose.yml` starts:
  - `db` (`mysql:8.0`, exposed on host port `3307`, persistent volume `mysql_data`)
  - `api` (FastAPI on `http://localhost:8000`, waits for `db` healthcheck, runs `alembic upgrade head`, then starts Uvicorn)
- Verify endpoints:
  - **Health Check:** `http://localhost:8000/health`
  - **Swagger UI:** `http://localhost:8000/docs`
  - **API Base Prefix:** `http://localhost:8000/api`

To stop the backend stack (preserving `mysql_data`):
```powershell
docker compose down
```

---

## Option 2: Local Python Setup (Without Docker)

Run all commands from the **`backend/`** directory in PowerShell:

### 1. Create and activate a virtual environment
```powershell
cd backend
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### 2. Configure `backend/.env`
```powershell
Copy-Item .env.example .env
```

`backend/.env.example` sets `MYSQL_HOST="localhost"` and placeholders for secrets/passwords:
- **To run with local SQLite (`nexus.db`) without installing MySQL:** set `MYSQL_HOST=` (empty) in `backend/.env` and replace `SECRET_KEY` and `JWT_SECRET` with random values.
- **To run with local MySQL 8:** ensure MySQL is running on `localhost:3306` with database `nexuscloud`, and set `MYSQL_USER`, `MYSQL_PASSWORD`, `SECRET_KEY`, and `JWT_SECRET` in `backend/.env`.

### 3. Run migrations and start the server
```powershell
alembic upgrade head
uvicorn app.main:app --reload --port 8000
```

- **Health Check:** `http://localhost:8000/health`
- **Swagger UI:** `http://localhost:8000/docs`
- **OpenAPI JSON:** `http://localhost:8000/api/openapi.json`

---

## Optional Local Demo Data Seeding (Dev Only)

To seed a sample local user (`admin@nexuscloud.com` / `password123`) and a sample deployment record for local testing only:

- **Local Python (from `backend/`):**
  ```powershell
  python utils/init_db.py
  ```
- **Docker Compose (from `backend/`):**
  ```powershell
  docker compose exec api python utils/init_db.py
  ```

---

## API Routes Summary

- `GET /health` — Health probe (`{"success": true, ...}`)
- `POST /api/auth/register` — Register a user
- `POST /api/auth/login` — Authenticate and obtain a JWT Bearer token
- `GET /api/auth/profile` — Get current authenticated user profile
- `POST /api/auth/logout`, `POST /api/auth/refresh` — Acknowledgement endpoints
- `GET /api/dashboard/summary`, `GET /api/dashboard/statistics` — Authenticated dashboard metrics
- `GET|POST /api/deployments`, `DELETE /api/deployments/{id}` — Deployment records
- `GET|POST /api/resources`, `DELETE /api/resources/{id}` — Cloud resource records
- `GET|POST /api/containers`, `DELETE /api/containers/{id}` — Container records
