# OpusMaxim Deployment Guide

## Prerequisites

- Kubernetes cluster (k3s v1.35+)
- Traefik ingress with wildcard TLS
- local-path storage provisioner
- kubectl / Flux access

## Deploy via Flux (GitOps)

```bash
cd /home/jconder44/homelab/infra-k8s
git add apps/tools/opusmaxim/
git commit -m "Deploy OpusMaxim"
git push
```

## Manual Deploy

```bash
kubectl apply -k apps/tools/opusmaxim/
```

## Configuration

### HelmRelease (`apps/tools/opusmaxim/helmrelease.yml`)

```yaml
image:
  repository: ghcr.io/helloworld44-89/opusmaxim
  tag: latest

env:
  SESSION_COOKIE_SECURE: "1"
  API_CORS_ORIGINS: "https://homepage.conderhome.xyz"  # comma separated
  SECRET_KEY:
    valueFrom:
      secretKeyRef:
        name: opusmaxim-secrets
        key: SECRET_KEY
  TZ: "America/Chicago"

persistence:
  instance:   # /app/instance (app + scheduler)
    storageClass: local-path
    size: 1Gi
  avatars:    # /app/todolist/static/avatars (app)
    storageClass: local-path
    size: 1Gi

# Second container in the same pod (shares the RWO instance PVC)
scheduler:
  args: ["flask", "scheduler"]
  env:
    RUN_MIGRATIONS: "0"
    MAINTENANCE_INTERVAL_SECONDS: "3600"

resources:
  requests:
    cpu: 20m
    memory: 64Mi
  limits:
    cpu: 500m
    memory: 256Mi

probes:   # app container only
  liveness:
    path: /healthz
  readiness:
    path: /healthz

ingress:
  host: opusmaxim.conderhome.xyz
  tls: wildcard-conderhome-xyz-tls
```

### Required Secret

```bash
kubectl create secret generic opusmaxim-secrets -n tools \
  --from-literal=SECRET_KEY="<your-secret-key>" \
  --dry-run=client -o yaml | kubectl apply -f -
```

### PVC

- `opusmaxim-instance` (1Gi, local-path) → `/app/instance` (`opus.db`)
- `opusmaxim-avatars` (1Gi, local-path) → `/app/todolist/static/avatars`

## Post-Deploy Verification

```bash
kubectl get pods -n tools -l app.kubernetes.io/instance=opusmaxim
kubectl logs -n tools deploy/opusmaxim -c app --tail=20
kubectl logs -n tools deploy/opusmaxim -c scheduler --tail=5   # "Scheduler started..."
curl -k https://opusmaxim.conderhome.xyz/
# Should load homepage (200); /healthz also returns 200
```

## Migration from Docker (Historical)

Previous: Docker on 192.168.5.43
1. `docker stop opusmaxim`
2. Tar `/opt/docker/opusmaxim` (460KB DB + 88K avatars)
3. Copy to k3s node, extract into PVC via node-debugger
4. Scale deployment to 1
4. Verify: login works, data intact
5. DNS: `opusmaxim.conderhome.xyz` → 192.168.5.65
6. Stop old Docker container

## Backup

```bash
kubectl exec -n tools <pod> -- tar czf /tmp/opus-backup.tar.gz -C /app/instance .
kubectl cp tools/<pod>:/tmp/opus-backup.tar.gz ./opus-backup-$(date +%F).tar.gz
```

## Upgrade

App source: `helloWorld44-89/ToDoList` (builds the `opusmaxim` image; `latest` = `main`, `dev` = dev branch).

1. Back up first (see Backup): the app runs `flask init-db` migrations on every start.
2. Containers use `pullPolicy: Always`; to pick up a new `latest`, restart: `kubectl rollout restart deploy/opusmaxim -n tools`
   (or pin a tag in helmrelease.yml for both `app` and `scheduler`, commit, push).
3. Verify `/healthz`, login and data.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Pod CrashLoop | Check logs for DB errors |
| 502 Bad Gateway | Pod not ready, check readiness probe |
| DB locked | Only one replica, check for duplicate pods |
| Static files 404 | Check Flask static folder config |
| Login loops / cookie not kept | `SESSION_COOKIE_SECURE=1` needs HTTPS access |
| Browser API call blocked | Add the origin to `API_CORS_ORIGINS` |
| Scheduler never runs | Check `-c scheduler` logs; must have `RUN_MIGRATIONS=0` |

## Monitoring

- **Health**: `/healthz` (liveness/readiness, app container; scheduler has no probes)
- **Logs**: Flask/Gunicorn stdout
- **Metrics**: None exposed
- **Alerts**: Pod crashloop, PVC full