<img src="https://upstreamyard.github.io/helm-charts/logo.png" alt="upstreamyard logo" width="120" align="right">

# Aegra container image

[![Running Aegra in production? Email an engineer](https://img.shields.io/badge/Running_Aegra_in_production%3F-Email_an_engineer-0a7d3b?style=for-the-badge)](mailto:contact@upstreamyard.com?subject=Aegra%20image%3A%20&body=What%20we%20run%20Aegra%20for%3A%0D%0A%0D%0AWhere%20we%20are%20stuck%20or%20what%20we%20need%3A%0D%0A)

**Questions about this image?** We build and test it, and we answer every email ourselves, usually within two days. Ask about upgrades, configuration, hardened or custom images, or anything else. A one-line question is fine: **[contact@upstreamyard.com](mailto:contact@upstreamyard.com?subject=Aegra%20image%3A%20)**

Multi-arch (`amd64`, `arm64`), signed container images for [Aegra](https://github.com/aegra/aegra), the open-source, self-hosted alternative to LangGraph Platform.

> Community-maintained by **upstreamyard**. This is not an official Aegra image. Aegra is © its authors and licensed under Apache-2.0 (license text in `/licenses/aegra/LICENSE` inside the image).

| Registry | Image |
|---|---|
| Docker Hub | `upstreamyard/aegra` |
| GitHub Container Registry | `ghcr.io/upstreamyard/aegra` |

**Tags:** `latest`, `<major>.<minor>` (e.g. `0.10`), `<version>` (e.g. `0.10.8`, matching the [Aegra releases](https://github.com/aegra/aegra/releases)). New Aegra releases are built automatically within 24 hours.

## At a glance

| | |
|---|---|
| Port | `2026` |
| Probes | liveness `GET /live`, readiness `GET /ready`, full health `GET /health` |
| API docs | `GET /docs`, `GET /openapi.json` |
| Requires | PostgreSQL with the pgvector extension, e.g. `pgvector/pgvector:pg18` (`DATABASE_URL`). Redis only for multiple replicas |
| Runs as | non-root UID `10001` |
| Migrations | automatic on startup, or `aegra db upgrade` |
| Default auth | none: the bundled example agents accept every request. Add an auth handler in your `aegra.json` (see below) |

**AI agents and coding assistants:** read [`AGENTS.md`](https://github.com/upstreamyard/aegra/blob/main/AGENTS.md) for deployment rules, and [`llms.txt`](https://github.com/upstreamyard/aegra/blob/main/llms.txt) for an index of all docs.

## Quick start

Aegra needs PostgreSQL with the [pgvector](https://github.com/pgvector/pgvector) extension; the `pgvector/pgvector:pg18` image is Postgres 18 with pgvector included ([Aegra requirement](https://github.com/aegra/aegra/blob/main/docs/installation.mdx)). Redis is optional and only needed when you run several replicas.

```bash
curl -O https://raw.githubusercontent.com/upstreamyard/aegra/main/docker-compose.yml
export OPENAI_API_KEY=sk-...
docker compose up -d
curl http://localhost:2026/ready
```

Or with plain `docker run`:

```bash
docker run -d -p 2026:2026 \
  -e DATABASE_URL=postgresql://user:password@your-postgres:5432/aegra \
  -e OPENAI_API_KEY=sk-... \
  upstreamyard/aegra:latest
```

Point any LangGraph SDK client at `http://localhost:2026`.

## Running your own agents

Aegra runs **your** agent code. The image provides the server and its dependencies; you add a folder with your files:

```
my-agents/
├── aegra.json      # which graphs to serve (and optionally which auth handler)
├── graph.py        # your LangGraph graph(s)
└── my_auth.py      # optional: authentication handler
```

```json
{
  "graphs": { "agent": "./graph.py:graph" },
  "auth": { "path": "./my_auth.py:auth" }
}
```

Paths in `aegra.json` are relative to the folder containing `aegra.json`.

> **Put your folder under `/app`** (e.g. `/app/agents`) and point `AEGRA_CONFIG` at it. `aegra serve` ignores an `AEGRA_CONFIG` outside its working directory `/app` and silently serves the bundled example agents instead. See Aegra's docs for [writing graphs](https://github.com/aegra/aegra/tree/main/docs) and the [auth handler](https://github.com/aegra/aegra/blob/main/docs/guides/authentication.mdx).

### Option 1: mount your files (no build)

Works when your code only uses packages that are already in the image. This is best for development, since you can edit files and restart without rebuilding.

```bash
docker run -d -p 2026:2026 \
  -e DATABASE_URL=postgresql://user:password@your-postgres:5432/aegra \
  -e AEGRA_CONFIG=/app/agents/aegra.json \
  -v ./my-agents:/app/agents:ro \
  upstreamyard/aegra:0.10
```

With Docker Compose, add the same `AEGRA_CONFIG` variable and a `volumes: ["./my-agents:/app/agents:ro"]` entry to the `aegra` service. The Helm chart can't mount files yet, so on Kubernetes use option 2.

### Option 2: build your own image on top (recommended for production)

Needed when your code uses extra Python packages, e.g. for Salesforce or Microsoft Teams, and the usual way to ship agents to Kubernetes:

```dockerfile
FROM upstreamyard/aegra:0.10
USER root
RUN pip install --no-cache-dir simple-salesforce msgraph-sdk
USER 10001:10001
COPY my-agents/ /app/agents/
ENV AEGRA_CONFIG=/app/agents/aegra.json
```

```bash
docker build -t registry.example.com/my-agents:1.0 .
docker push registry.example.com/my-agents:1.0
```

Pinning `0.10` gets you Aegra's patch releases (and our image fixes) whenever you rebuild. With the [Helm chart](https://github.com/upstreamyard/helm-charts/tree/main/charts/aegra), deploy it with `--set image.repository=registry.example.com/my-agents --set image.tag=1.0`.

### Credentials and settings

Never put API keys or passwords into the image. Pass them as environment variables when the container starts, and read them in your code with `os.environ["SALESFORCE_TOKEN"]`:

- `docker run`: `-e SALESFORCE_TOKEN=...` or `--env-file .env`
- Docker Compose: `environment:` or `env_file:`
- Helm chart: `extraEnv` for plain values, `extraEnvFrom` for a Kubernetes Secret:

```yaml
extraEnvFrom:
  - secretRef:
      name: salesforce-credentials   # kubectl create secret generic salesforce-credentials --from-literal=SALESFORCE_TOKEN=...
```

## Configuration

All of Aegra's settings are environment variables. See the [Aegra project's `.env.example`](https://github.com/aegra/aegra/blob/main/.env.example) for the full list. The most important ones:

| Variable | Default in image | Notes |
|---|---|---|
| `DATABASE_URL` | – | `postgresql://user:pass@host:5432/db` (or set `POSTGRES_HOST`, `POSTGRES_USER`, …) |
| `AEGRA_CONFIG` | `/app/aegra.json` | Path to your graph config |
| `PORT` / `HOST` | `2026` / `0.0.0.0` | |
| `RUN_MIGRATIONS_ON_STARTUP` | `true` | Set `false` for multi-replica deployments and run `aegra db upgrade` as a one-off job |
| `REDIS_BROKER_ENABLED` / `REDIS_URL` | `false` | Needed for multiple replicas (shared streaming and job queue) |
| `ENV_MODE` | `PRODUCTION` | JSON logs |
| `ENABLE_PROMETHEUS_METRICS` | `false` | Exposes `/metrics` |

## Kubernetes

The recommended way is the Helm chart ([`upstreamyard/helm-charts`](https://github.com/upstreamyard/helm-charts/tree/main/charts/aegra)). It runs migrations as a Helm pre-install/pre-upgrade Job before pods start, which is the approach Aegra's docs recommend:

```bash
helm repo add upstreamyard https://upstreamyard.github.io/helm-charts
helm install aegra upstreamyard/aegra --set database.url='postgresql://user:password@host:5432/aegra'
```

Without Helm, [`examples/kubernetes/aegra.yaml`](https://github.com/upstreamyard/aegra/blob/main/examples/kubernetes/aegra.yaml) is a plain-manifest starting point (Secret, migration Job, Deployment with probes, Service).

For more than one replica (the chart does all of this for you):

1. Run migrations once per release as a Job: `command: ["aegra", "db", "upgrade"]`.
2. Set `RUN_MIGRATIONS_ON_STARTUP=false`, `REDIS_BROKER_ENABLED=true` and `REDIS_URL` on the Deployment.
3. Use `/live` for liveness and startup probes and `/ready` for readiness. Avoid `/health` for liveness: it fails when the database is down, and Kubernetes would then restart pods that are fine.

The container runs as non-root UID `10001` and is compatible with `runAsNonRoot: true`.

> **Not sure about your values or manifests?** [Tell us about your setup](mailto:contact@upstreamyard.com?subject=Aegra%20on%20Kubernetes%3A%20) and we'll share what we found while testing.

## Verifying images

Images are signed keylessly with [cosign](https://github.com/sigstore/cosign) and include an SBOM and SLSA provenance:

```bash
cosign verify upstreamyard/aegra:latest \
  --certificate-identity-regexp '^https://github.com/upstreamyard/aegra/' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com

docker buildx imagetools inspect upstreamyard/aegra:latest --format '{{ json .SBOM }}'
```

## How it's built

[`.github/workflows/build.yml`](https://github.com/upstreamyard/aegra/blob/main/.github/workflows/build.yml) checks out the Aegra release tag and builds [`Dockerfile`](https://github.com/upstreamyard/aegra/blob/main/Dockerfile). Before publishing, it starts the image against a real PostgreSQL and waits for `/health` to pass. Everything is public and reproducible.

Differences from the Aegra project's own `deployments/docker/Dockerfile`: the `aegra` CLI is installed (so the default `aegra serve` command works), `tini` runs as PID 1, there's a built-in `HEALTHCHECK`, the UID is fixed, and builds are multi-arch.

## Support

### Talk to the people who build this image

Email **[contact@upstreamyard.com](mailto:contact@upstreamyard.com?subject=Aegra%20image%3A%20&body=What%20we%20run%20Aegra%20for%3A%0D%0A%0D%0AWhere%20we%20are%20stuck%20or%20what%20we%20need%3A%0D%0A)**. The maintainers of this image read and answer it.

You can write to us about:

- **setup:** configuration, connecting Aegra to your other services, Kubernetes manifests;
- **problems:** a failing upgrade, a container that won't start, errors you can't explain;
- **security:** hardened or minimal images, custom base images, CVEs in the image.

Not sure if your question fits? Send it anyway. Two sentences about what you run and where you're stuck are enough.

### Bugs

Issues with the image: [open an issue here](https://github.com/upstreamyard/aegra/issues). Issues with Aegra itself: [aegra/aegra](https://github.com/aegra/aegra/issues).
