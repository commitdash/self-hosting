# CommitDash — Self-Hosting

Everything you need to run **CommitDash** on your own infrastructure from
**published container images** — no source build required. This repo contains only
deployment manifests and config templates; the application images are pulled from
GitHub Container Registry (GHCR).

```
platform/   # the CommitDash platform (postgres + backend + frontend)
agent/      # the CommitDash agent (Jira/Bitbucket/GitHub/GitLab poller)
```

## What you run

- **Platform** — three services that run together:
  - **postgres** (`pgvector/pgvector:pg16`) — database, with the `vector` extension.
  - **backend** (`:3000`) — API; runs DB migrations on boot.
  - **frontend** (`:3001`) — the web UI your users visit.
- **Agent** (`:8080`) — a stateless poller that reads your Jira / Bitbucket /
  GitHub / GitLab and pushes events to the platform. Runs anywhere it can reach
  both your sources and the platform.

Images (GHCR):

```
ghcr.io/commitdash/commitdash-backend
ghcr.io/commitdash/commitdash-frontend
ghcr.io/commitdash/commitdash-agent
```

Tags: `latest` and a semver tag (e.g. `0.1.0`) for releases; `edge` tracks the
latest development build. Pin a version with `export TAG=0.1.0` before bringing a
stack up.

## 1. Access to the images

GHCR **package access is separate from source access** — you do not need access
to the CommitDash source repositories to pull these images. Either:

- **Public images** — pull with no authentication:
  ```bash
  docker pull ghcr.io/commitdash/commitdash-backend:latest
  ```
- **Private images** — `docker login` with a GitHub Personal Access Token (classic)
  that has the `read:packages` scope and has been granted Read on the packages:
  ```bash
  echo "$GHCR_PAT" | docker login ghcr.io -u YOUR_GITHUB_USERNAME --password-stdin
  ```

Your CommitDash contact will tell you which model applies and, for private images,
issue you a token.

## 2. Platform — standalone Compose (recommended)

```bash
cp platform/env/postgres.env.example platform/env/postgres.env
cp platform/env/backend.env.example  platform/env/backend.env
cp platform/env/frontend.env.example platform/env/frontend.env
```

Edit the three files and set, at minimum:

- `platform/env/postgres.env` — `POSTGRES_PASSWORD`.
- `platform/env/backend.env` — the same password inside `DATABASE_URL` and
  `DIRECT_DATABASE_URL`; `FRONTEND_URL` / `CORS_ORIGINS` (your public URL);
  `TICKET_EVENTS_SECRET_ENCRYPTION_KEY` (64 hex chars — `openssl rand -hex 32`).
- `platform/env/frontend.env` — `NEXTAUTH_URL` (your public URL),
  `NEXTAUTH_SECRET` (`openssl rand -base64 32`), and any OAuth provider pairs.

Bring it up:

```bash
export TAG=0.1.0   # or leave unset for `latest`
docker compose -f platform/docker-compose.yml up -d
docker compose -f platform/docker-compose.yml ps   # wait for healthy
```

Verify:

- Backend: `curl -fsS http://localhost:3000/organizations` returns JSON.
- Frontend: open `http://localhost:3001` (or your `NEXTAUTH_URL`).

Put your own TLS-terminating reverse proxy (nginx/Caddy/Traefik) in front of the
frontend and point it at `:3001`.

## 3. Platform — Docker Swarm

Same env files as above, then:

```bash
export TAG=0.1.0
docker stack deploy -c platform/commitdash-stack.yml --with-registry-auth commitdash
docker stack services commitdash   # wait for replicas to converge
```

`--with-registry-auth` ships your GHCR credentials to the worker nodes so they can
pull (only needed for private images).

## 4. Agent

The agent needs platform API credentials (`COMMITDASH_CLIENT_ID` /
`COMMITDASH_CLIENT_SECRET`, issued in the CommitDash UI) and at least one enabled
provider.

```bash
cp agent/env/agent.env.example agent/env/agent.env
```

Edit `agent/env/agent.env`:

- `COMMITDASH_BASE_URL` — the platform's public URL.
- `COMMITDASH_CLIENT_ID` / `COMMITDASH_CLIENT_SECRET`.
- Enable a provider (e.g. `JIRA_ENABLED=true` + creds, `BITBUCKET_ENABLED=true` + creds).

Run it (standalone Compose):

```bash
export TAG=0.1.0
docker compose -f agent/docker-compose.yml up -d
docker compose -f agent/docker-compose.yml logs -f   # watch the first sync
```

Or on Swarm:

```bash
docker stack deploy -c agent/commitdash-agent-stack.yml --with-registry-auth commitdash-agent
```

Health: `curl http://localhost:8080/actuator/health` → `{"status":"UP"}`. Keep the
agent at a single replica — the platform serializes ingestion per org (a second
concurrent run gets HTTP 429).

## 5. Upgrades

```bash
export TAG=0.2.0
docker compose -f platform/docker-compose.yml pull
docker compose -f platform/docker-compose.yml up -d
```

The backend re-runs `prisma migrate deploy` on boot, so schema changes apply
automatically. On Swarm, re-run `docker stack deploy` with the new `TAG`.

## Scaling (platform)

The default platform stack is a single backend with `APP_ROLE=all` (serves
requests **and** runs scheduled metric aggregation) — fine for most installs.
For larger deployments, `APP_ROLE` splits the work across processes:

- `web` — serves requests, no scheduled aggregation.
- `ingest` — dedicated to push ingestion (route `/api/v1/*-events*` here).
- `worker` — runs scheduled aggregation only.
- `all` — does everything (default, single-instance).

Per-org work is guarded by a DB lease lock, so the split is safe across processes.
At scale, put **PgBouncer** (transaction mode) in front of Postgres and run N
`web` + dedicated `ingest` + one `worker`. Ask your CommitDash contact for the
detailed multi-tenant topology and connection-budget guidance.

## Troubleshooting

- **`denied` / `manifest unknown` on pull** — for private images, re-check
  `docker login ghcr.io` and that your token has `read:packages` and Read on the packages.
- **Backend unhealthy / migrate errors** — confirm `DIRECT_DATABASE_URL` is set and
  reaches Postgres directly, and that the password matches `postgres.env`.
- **Login redirect loop** — `NEXTAUTH_URL` must be the exact public URL users hit.
- **Agent pushes rejected (401/403)** — verify the client id/secret and that
  `COMMITDASH_BASE_URL` points at the platform, not localhost.

## License

CommitDash is dual-licensed (AGPL-3.0 + commercial). These deployment manifests are
provided to operate the published images; see the product repositories for full
license terms.
