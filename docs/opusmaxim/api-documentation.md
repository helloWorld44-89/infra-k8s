# OpusMaxim API Documentation

Source: `helloWorld44-89/ToDoList` (`todolist/api/core.py`). The machine-readable spec is served by the app at
`/api/v1/openapi.json`; treat it as authoritative if this page drifts.

## Base URL

```
https://opusmaxim.conderhome.xyz/api/v1
```

## Authentication

The JSON API is stateless: every request carries a bearer token. No session or cookie is read, so no CSRF token is
needed and it works cross-origin.

```bash
curl -H "Authorization: Bearer $TOKEN" https://opusmaxim.conderhome.xyz/api/v1/today
```

### API tokens

Create tokens in the web UI under **Settings -> API tokens**. The secret (`tdl_` + 43 chars) is shown **once**; only a
SHA-256 hash is stored.

| Field | Notes |
|---|---|
| Name | Required, max 60 chars |
| Scopes | At least one of `read`, `complete`, `write` |
| Expiry | Optional, 1-3650 days |
| Token for | Admins only: create a token on behalf of any active user |

Admins see and can revoke every user's tokens on the Settings page; other users see only their own. Revoked, expired
and inactive-owner tokens all return `401`.

### Scopes

A broader scope includes the narrower ones.

| Scope | Allows | Implies |
|---|---|---|
| `read` | View tasks, users, stats, assets, templates | - |
| `complete` | Mark tasks done / undo | `read` |
| `write` | Skip tasks, manage assets and templates (templates are parents only) | `complete`, `read` |

A token acts as its owner. A child's token only sees that child's tasks plus "anyone" tasks.

## Response format

```json
{ "data": ..., "meta": { "count": 3, "today": "2026-12-19" } }
```

Errors:

```json
{ "error": { "code": "not_found", "message": "No such task" } }
```

| Status | `code` | Meaning |
|---|---|---|
| 400 | `invalid_request` | Bad parameter or body |
| 401 | `unauthorized` | Missing/invalid/revoked/expired token (`WWW-Authenticate: Bearer`) |
| 403 | `insufficient_scope` / `forbidden` | Token lacks the scope, or the owner lacks the role |
| 404 | `not_found` | No such resource (or not visible to this user) |
| 405 | `method_not_allowed` | |
| 409 | `conflict` | |

### Caching

GET responses carry an `ETag`. Send it back as `If-None-Match` to poll cheaply; an unchanged response is `304`.

### CORS

Browser clients on another origin must be listed in `API_CORS_ORIGINS` (comma separated, or `*`). Currently set in the
HelmRelease to `https://homepage.conderhome.xyz`. Allowed headers: `Authorization, Content-Type, If-None-Match`;
methods `GET, POST, PATCH, DELETE, OPTIONS`; `ETag` is exposed.

## Endpoints

### Reading (`read`)

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/me` | Current user, token id/name, granted scopes, `points_enabled` |
| `GET` | `/users` | Active users (parents see all; others see only themselves) |
| `GET` | `/today` | Everything currently on someone's plate, including windowed tasks. `include_done=1` adds tasks completed today |
| `GET` | `/overdue` | Open tasks past due |
| `GET` | `/upcoming` | Open tasks due within `days` (default 7, max 400) |
| `GET` | `/occurrences` | Tasks in a range: `from` (default -7d), `to` (default +30d), max 400 days; `status` comma list of `pending,completed,skipped,cancelled,missed` |
| `GET` | `/occurrences/{id}` | One task |
| `GET` | `/templates` | Task templates (**parents only**); `include_archived=1` |
| `GET` | `/templates/{id}` | One template (**parents only**) |
| `GET` | `/stats` | Per person over `days` (default 90): complete, late, due_today, completion_rate, points if enabled |
| `GET` | `/assets` | Maintenance assets with last serviced / next due |
| `GET` | `/assets/{id}` | One asset with service history (`limit`, default 50) and upcoming tasks |

Common query parameter: `user` (id or username) filters by person. Parents can pick anyone; children get `403` for
anyone but themselves.

### Completing (`complete`)

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/occurrences/{id}/complete` | Mark a task done |
| `POST` | `/occurrences/{id}/uncomplete` | Undo completion |

### Writing (`write`)

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/occurrences/{id}/skip` | Skip a task |
| `POST` | `/assets` | Create an asset |
| `PATCH` | `/assets/{id}` | Edit an asset |
| `DELETE` | `/assets/{id}` | Delete an asset |
| `POST` | `/templates` | Create a template (parents only) |
| `PATCH` | `/templates/{id}` | Edit a template (parents only) |
| `POST` | `/templates/{id}/archive` | Archive a template (parents only) |
| `POST` | `/templates/{id}/restore` | Restore an archived template (parents only) |

Template body keys (unknown keys are rejected with `400`): `title, description, kind, category, priority, points,
est_minutes, checklist, asset_id, on_miss, due_time, assignment_mode, assignee_id, rotation, recurrence, interval_n,
weekdays, month_day, start_date, end_date, availability, lead_days`. Dates are `YYYY-MM-DD`, `due_time` is `HH:MM`;
`weekdays`, `rotation` and `checklist` must be lists.

### Task object

```json
{ "id": 1, "template_id": 1, "title": "", "description": "", "kind": "", "category": "", "points": null,
  "assignee_id": 2, "assignee": "name", "available_from": "2026-12-19", "due_date": "2026-12-19",
  "due_time": "09:30", "status": "pending", "overdue": false, "completed_at": null,
  "est_minutes": 15, "checklist": [], "asset": null }
```

`points` is `null` when the household has points disabled.

## Embeds (no login)

`/chores/api/<token>` and `/calendar/api/<token>` render stateless pages for iframes. The URL contains the token, so
it leaks into browser history and logs: give each embed its own token (`read` to display, plus `complete` if its
buttons should work). The old per-user "API key" URLs still work but are deprecated; `/api/login/<key>` is gone.

## Web (session) routes

The browser UI uses Flask-Login sessions with CSRF (Flask-WTF). Routes confirmed in the source:

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/healthz` | Health check (used by the k8s probes), 200 |
| `POST` | `/avatar` | Upload avatar PNG (drawn client-side in the browser) |
| `GET/POST` | `/settings/{username}` | User settings, API token create/revoke |
