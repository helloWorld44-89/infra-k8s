# OpusMaxim Architecture

## Overview

OpusMaxim is a Flask-based personal portfolio / project showcase application with SQLite backend. Serves a React frontend via Flask templates.

## Components

| Component | Technology | Purpose |
|---|---|---|
| `app` container | Gunicorn/Flask (ghcr.io/helloworld44-89/opusmaxim:latest = `main` branch) | Web app; runs `flask init-db` migrations on start |
| `scheduler` container | Same image, `flask scheduler` (`RUN_MIGRATIONS=0`) | Generates upcoming tasks, marks missed, purges old; every 3600s. Replaces in-container cron. Same pod as `app` (shares the RWO instance PVC) |
| `opusmaxim-instance` | SQLite (local-path PVC) | Database |
| `opusmaxim-avatars` | local-path PVC | Avatar uploads (PNG, drawn client-side) |

## Data Flow

```
Browser
    │
    ▼ HTTPS
Traefik Ingress
    │
    ▼ HTTP
OpusMaxim (port 5000)
    │
    ├──▶ SQLite (/app/instance/opus.db)
    └──▶ Avatars (/app/todolist/static/avatars/)

scheduler ──▶ SQLite (same pod, same PVC)
```

## Network

- **Ingress**: `opusmaxim.conderhome.xyz` → Traefik → OpusMaxim service (port 5000)
- **TLS**: Wildcard cert `wildcard-conderhome-xyz-tls`
- **Internal**: HTTP on port 5000

## Storage

| PVC | Size | Mount | Contents |
|---|---|---|---|
| opusmaxim-instance | 1Gi | /app/instance (app + scheduler) | `opus.db` (SQLite) |
| opusmaxim-avatars | 1Gi | /app/todolist/static/avatars (app) | Avatar PNGs |

## Security

- **Auth**: Flask-Login sessions (Secure, HttpOnly, SameSite=Lax)
- **CSRF**: Flask-WTF
- **Passwords**: bcrypt
- **Cookies**: `SESSION_COOKIE_SECURE=1` (HTTPS only)
- **API CORS**: `API_CORS_ORIGINS` (currently `https://homepage.conderhome.xyz`); API tokens for dashboards via `/api/v1`
- **Secrets**: `SECRET_KEY` from k8s Secret `opusmaxim-secrets`

## Resources

```yaml
requests:
  cpu: 20m
  memory: 64Mi
limits:
  cpu: 500m
  memory: 256Mi
```

## Health Checks

- **Liveness/Readiness**: `GET /` on port 5000
- Initial delay: 15s / 5s
- Period: 20s / 10s