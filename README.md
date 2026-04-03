# RagFlow Local Stack (Docker Compose)

This repo runs a local RagFlow stack with supporting services for storage, cache, search, vector/indexing, and outbound proxying.

## What This Repo Runs

- `ragflow`: RagFlow app container (nginx + backend)
- `mysql`: primary relational database
- `redis`: cache / queue state
- `minio`: object storage
- `infinity`: vector/index service
- `es01`: Elasticsearch service
- `privoxy`: HTTP proxy gateway (routes selected traffic to SOCKS5)

## Prerequisites

- Docker Desktop or Docker Engine 24+
- Docker Compose plugin (`docker compose`)
- `host.docker.internal` support
  - On Docker Desktop (Mac/Windows), this works out of the box.
  - This compose file also sets `extra_hosts: host.docker.internal:host-gateway` for container-side resolution.

## Quick Start

1. Prepare environment values:

```bash
cp env_template .env
```

If you already have a tuned `.env`, keep it and skip the copy.

2. Validate config:

```bash
docker compose config
```

3. Start stack:

```bash
docker compose up -d
```

4. Check status:

```bash
docker compose ps
docker compose logs --tail=100 ragflow
docker compose logs --tail=100 privoxy
```

5. Open RagFlow UI:

- `http://localhost:${SVR_WEB_HTTP_PORT}` (default: `http://localhost:8080`)

## Common Operations

Restart one service:

```bash
docker compose restart ragflow
```

Follow logs:

```bash
docker compose logs -f ragflow
docker compose logs -f privoxy
```

Full reset (destructive, erases data):

```bash
docker compose down --volumes --remove-orphans
docker compose up -d
```

Optional deeper cleanup (also removes images):

```bash
docker compose down --volumes --remove-orphans --rmi all
```

## Proxy Behavior

- `ragflow` uses `privoxy` via `HTTP_PROXY` / `HTTPS_PROXY` / `ALL_PROXY`.
- Privoxy is configured so only `nimbus.chpc.utah.edu` is routed through SOCKS5.
- Other external destinations are routed direct.
- Internal service-to-service traffic bypasses proxy via `NO_PROXY`.

## Troubleshooting

### Files/Folders visible in Incognito but not normal browser

Symptom:
- Files and folders exist (uploads/creates succeed), but the Files page appears empty in your normal browser profile.
- The same account/data works in an Incognito window.

Cause:
- Stale browser-side app state/cache for `localhost:8080`.

Fix (Chrome):
1. Open `http://localhost:8080` in your normal browser window.
2. Open DevTools (`F12`) and go to `Application`.
3. In `Storage`, click `Clear site data` for `http://localhost:8080`.
4. In `Service Workers`, click `Unregister` (if present).
5. In `Local Storage` for `http://localhost:8080`, remove remaining keys.
6. Hard refresh (`Cmd+Shift+R` on macOS / `Ctrl+Shift+R` on Windows/Linux).

### 405 errors from nginx on API calls

Symptom:
- `POST /v1/dialog/next` or `POST /v1/kb/list` returns `405 Not Allowed`.

Expected behavior:
- nginx should proxy `/v1/` (and `/api`) to RagFlow backend.
- Verify current config includes a `location /v1/ { proxy_pass http://ragflow_backend; ... }` block.

Check logs:

```bash
docker compose logs --tail=200 ragflow
```

### Model setup in UI: `Max tokens` and `tenant_id` issues

- If prompted for `Max tokens`, use a practical default like `4096` unless your target model requires a different limit.
- Error `required argument are missing: tenant_id` usually indicates tenant/workspace context was not properly selected or initialized in the UI session.
- Refresh session, ensure you are in an active workspace/tenant context, then retry model save.

### Quick connectivity checks from `ragflow` container

Nimbus endpoint:

```bash
docker compose exec ragflow sh -lc "curl -sS -o /dev/null -w '%{http_code}\n' http://nimbus.chpc.utah.edu:44142/v1/models"
```

Direct external endpoint:

```bash
docker compose exec ragflow sh -lc "curl -sS -o /dev/null -w '%{http_code}\n' https://example.com"
```

Inspect Privoxy routing evidence:

```bash
docker compose logs --tail=200 privoxy
```

Look for:
- Nimbus requests: `Connected to host.docker.internal ... :4567` (SOCKS hop)
- Non-Nimbus requests: direct connection to destination host, without SOCKS-hop line
