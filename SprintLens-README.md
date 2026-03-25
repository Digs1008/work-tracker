# SprintLens — Deployment Guide

Full-stack work tracker with Jira Server integration.
Stack: **FastAPI · PostgreSQL · Nginx · Docker**

---

## Project Structure

```
sprintlens/
├── backend/
│   ├── app/
│   │   ├── api/          # FastAPI route handlers
│   │   │   ├── tasks.py      # CRUD for tasks
│   │   │   ├── jira.py       # Jira connection test
│   │   │   └── sync.py       # Manual trigger + sync logs
│   │   ├── core/
│   │   │   ├── config.py     # All settings (reads .env)
│   │   │   └── database.py   # Async SQLAlchemy engine
│   │   ├── models/
│   │   │   ├── task.py       # Task ORM model
│   │   │   └── sync_log.py   # SyncLog ORM model
│   │   ├── schemas/
│   │   │   └── schemas.py    # Pydantic request/response schemas
│   │   ├── services/
│   │   │   ├── jira_client.py  # Jira REST API client
│   │   │   ├── sync_service.py # Pull + push sync orchestrator
│   │   │   └── scheduler.py    # APScheduler auto-sync
│   │   └── main.py
│   ├── alembic/          # Database migrations
│   ├── Dockerfile
│   ├── requirements.txt
│   └── .env.example      ← copy to .env and fill in
├── frontend/
│   └── index.html        # Single-file UI (no build step needed)
├── nginx/
│   └── nginx.conf        # Serves frontend + proxies /api to backend
└── docker-compose.yml
```

---

## Quick Start (Docker — recommended)

### 1. Clone / copy the project

```bash
git clone https://github.com/yourorg/sprintlens.git
cd sprintlens
```

### 2. Configure environment

```bash
cp backend/.env.example backend/.env
```

Open `backend/.env` and fill in **at minimum**:

```env
# Your Jira Server base URL
JIRA_BASE_URL=https://jira.yourcompany.com

# Service account credentials
JIRA_USERNAME=svc-sprintlens

# Personal Access Token (Jira Server 8.14+) — preferred over password
JIRA_API_TOKEN=your-pat-token-here

# Projects to import (comma-separated Jira project keys)
JIRA_PROJECT_KEYS=PROJ,TEAM,OPS

# How often to auto-sync (minutes)
SYNC_INTERVAL_MINUTES=15

# Push status changes from SprintLens back to Jira
SYNC_PUSH_BACK=true
```

> **Self-signed TLS cert on your Jira Server?**
> Add `JIRA_VERIFY_SSL=false` to `.env`

> **Older Jira Server (pre-8.14, no PAT support)?**
> Leave `JIRA_API_TOKEN` blank and set `JIRA_PASSWORD` instead.

### 3. Start the stack

```bash
docker compose up -d
```

This starts:
| Container | Role | Port |
|---|---|---|
| `sprintlens-db` | PostgreSQL 16 | 5432 (internal) |
| `sprintlens-api` | FastAPI backend | 8000 (internal) |
| `sprintlens-nginx` | Nginx + frontend | **80** |

Open **http://your-server-ip** in any browser.

### 4. Verify

```bash
# Check all containers are healthy
docker compose ps

# Tail API logs
docker compose logs -f api

# Test Jira connectivity
curl http://localhost/api/jira/test
```

---

## Local Development (without Docker)

### Prerequisites
- Python 3.12+
- PostgreSQL 14+ running locally
- Node.js not required — frontend is plain HTML

### Backend setup

```bash
cd backend

# Create virtual environment
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Copy and edit config
cp .env.example .env
# Edit .env — set DATABASE_URL to your local Postgres

# Apply database migrations
alembic upgrade head

# Start development server (auto-reload)
uvicorn app.main:app --reload --port 8000
```

API available at: http://localhost:8000
Interactive docs: http://localhost:8000/docs

### Frontend setup

No build step. Simply open `frontend/index.html` in a browser,
or serve it with any static server:

```bash
# Python one-liner
cd frontend && python -m http.server 8080
```

Open http://localhost:8080 — the frontend talks to the API at `http://localhost:8000`.

---

## Jira Integration Details

### Authentication

| Jira Version | Method | `.env` setting |
|---|---|---|
| Server 8.14+ / DC | Personal Access Token | `JIRA_API_TOKEN=<token>` |
| Server < 8.14 | Basic auth | `JIRA_USERNAME` + `JIRA_PASSWORD` |

**How to generate a PAT in Jira Server:**
1. Log in to Jira as the service account
2. Go to **Profile → Personal Access Tokens → Create token**
3. Give it a name, set expiry, copy the token into `.env`

### Field Mapping

| Jira Field | SprintLens Field | Notes |
|---|---|---|
| `summary` | Title | — |
| `description` | Description | Truncated to 1000 chars |
| `assignee.displayName` | Assignee | Falls back to `name` |
| `priority.name` | Priority | Mapped: Blocker/Critical/Highest → critical |
| `status.name` | Status | Mapped via status category |
| `duedate` | End Date | Falls back to today if blank |
| `created` | Start Date | Issue creation date |
| `timeoriginalestimate` | Estimated Hours | Seconds ÷ 3600 |
| `customfield_10016` (story points) | Estimated Hours | Points × 8h if no time estimate |
| `customfield_10020` (sprint) | Epic/Sprint label | Last active sprint name |
| `customfield_10014` (epic link) | Epic/Sprint label | Combined with sprint name |

### Status Push-back

When a manager changes a task's status in SprintLens:

1. **Immediate push** — on `PATCH /api/tasks/{id}`, the API tries to find and
   execute a matching Jira transition right away.
2. **Sync-cycle push** — on every scheduled sync, all Jira-sourced tasks have
   their current SprintLens status pushed to Jira as a safety net.

SprintLens → Jira transition name mapping:

| SprintLens Status | Jira Transition Names Tried |
|---|---|
| `not-started` | "To Do", "Open", "Reopen" |
| `in-progress` | "Start Progress", "In Progress", "Start" |
| `done` | "Done", "Close", "Resolve" |
| `blocked` | "Block", "Blocked", "Flag" |

If your Jira workflow uses different transition names, update `REVERSE_STATUS_MAP`
in `backend/app/services/jira_client.py`.

### Auto-sync Schedule

The scheduler fires every `SYNC_INTERVAL_MINUTES` (default: 15 min).
Each run:
1. Fetches all issues from `JIRA_PROJECT_KEYS` via paginated JQL
2. Upserts into PostgreSQL (create new / update existing by `jira_key`)
3. Pushes any status changes back to Jira (if `SYNC_PUSH_BACK=true`)
4. Records a `SyncLog` entry visible in the UI **Sync Logs** tab

Manual sync is available via the **⟳ Sync Jira** button in the header
or the **Sync Now** button in the sidebar.

---

## Database Migrations

```bash
# Create a new migration after model changes
cd backend
alembic revision --autogenerate -m "describe your change"

# Apply pending migrations
alembic upgrade head

# Roll back one step
alembic downgrade -1
```

---

## Production Checklist

- [ ] Change `SECRET_KEY` in `.env` to a long random string
- [ ] Set `CORS_ORIGINS` to your exact frontend domain (not `*`)
- [ ] Enable HTTPS — uncomment the HTTPS block in `nginx/nginx.conf`
      and mount TLS certs (Let's Encrypt / your corporate CA)
- [ ] Remove or password-protect `/docs` and `/openapi.json` in nginx.conf
- [ ] Set `JIRA_VERIFY_SSL=true` (use a trusted cert on Jira Server)
- [ ] Use a strong `POSTGRES_PASSWORD` (edit `docker-compose.yml` and `.env`)
- [ ] Consider running behind your corporate VPN / firewall
- [ ] Set up log rotation for Docker: add `--log-opt max-size=50m` or use
      a logging driver

---

## API Reference

Full interactive docs available at `/docs` when the backend is running.

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/tasks/` | List tasks (filterable) |
| `POST` | `/api/tasks/` | Create task |
| `GET` | `/api/tasks/{id}` | Get single task |
| `PATCH` | `/api/tasks/{id}` | Update task (partial) |
| `DELETE` | `/api/tasks/{id}` | Delete task |
| `GET` | `/api/jira/test` | Test Jira credentials |
| `POST` | `/api/sync/trigger` | Trigger manual sync |
| `GET` | `/api/sync/status` | Is a sync running? |
| `GET` | `/api/sync/logs` | Last 20 sync runs |
| `GET` | `/api/sync/logs/latest` | Most recent completed sync |
| `GET` | `/health` | Backend health check |

---

## Troubleshooting

**"Cannot connect to Jira" in the UI**
- Check `JIRA_BASE_URL` has no trailing slash
- Test credentials: `curl -H "Authorization: Bearer <token>" https://jira.yourcompany.com/rest/api/2/serverInfo`
- If using self-signed cert: set `JIRA_VERIFY_SSL=false`

**Tasks not syncing**
- Verify `JIRA_PROJECT_KEYS` matches real project keys (case-sensitive)
- Check API logs: `docker compose logs -f api`
- Run a manual sync and watch the Sync Logs tab for errors

**Push-back transitions failing**
- Open Sync Logs tab, look at error column
- Check `REVERSE_STATUS_MAP` in `jira_client.py` matches your workflow transitions
- The service account needs `Transition Issues` permission in Jira

**Database connection refused**
- Ensure the `db` container is healthy: `docker compose ps`
- Check `DATABASE_URL` matches the Postgres credentials

---

## Architecture Diagram

```
Managers' browsers
        │  HTTP/HTTPS
        ▼
  ┌─────────────┐
  │    Nginx    │  :80/:443
  │  (frontend  │──── serves index.html
  │  + proxy)   │
  └──────┬──────┘
         │  /api/* → proxy_pass
         ▼
  ┌─────────────────────────────┐
  │      FastAPI Backend        │  :8000
  │                             │
  │  /api/tasks   CRUD          │
  │  /api/jira    Connection    │
  │  /api/sync    Sync control  │
  │                             │
  │  APScheduler (every 15 min) │
  └──────┬──────────────────────┘
         │                    │
         ▼                    ▼
  ┌────────────┐    ┌──────────────────────┐
  │ PostgreSQL │    │  Jira Server /        │
  │  (tasks,   │    │  Data Center          │
  │  sync_logs)│    │  REST API v2          │
  └────────────┘    └──────────────────────┘
```
