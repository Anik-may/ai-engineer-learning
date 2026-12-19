# Langfuse 06: Self-Hosting

**Main reason to choose Langfuse**: traces contain customer messages; some customers require data stays on your infrastructure.

## Local with Docker Compose (Verified)

```bash
git clone https://github.com/langfuse/langfuse.git
cd langfuse
docker compose up
```

Open http://localhost:3000, create first user via **Sign up**. **No default login.**

Point your app at it:

```bash
LANGFUSE_BASE_URL="http://localhost:3000"
LANGFUSE_PUBLIC_KEY="pk-lf-..."      # from the project you create in the UI
LANGFUSE_SECRET_KEY="sk-lf-..."
```

## What runs (Verified where noted)

| Service | Role |
| --- | --- |
| `langfuse-web` | UI and API, port 3000 (Verified) |
| `worker` | Background processing of incoming events (Verified) |
| ClickHouse | Analytical store for traces, observations, scores (Verified) |
| MinIO / S3 | Blob storage for events and media uploads, port 9090 (Verified) |
| PostgreSQL | Users, projects, prompts, settings (From memory) |
| Redis | Queue and cache (From memory) |
| `langfuse-ai-gateway` | Optional, beta, port 3031 (Verified) |

Exact list for your version: `docker-compose.yml`.

## Before exposing it to a network (Verified)

Every sensitive line in `docker-compose.yml` is marked `# CHANGEME` → replace all with long random values, including:

- database passwords
- encryption key
- auth secret

## Running it on a server (Verified)

- **VM minimum**: 4 cores, 16 GiB memory, ~100 GiB disk. Traces accumulate → watch disk.
- **Docker Compose**: no high availability, no horizontal scaling. For that → Kubernetes (Helm chart exists).

## Production hardening checklist

1. **HTTPS** via reverse proxy (Nginx or Caddy).
2. **Secrets**: change every `CHANGEME`; store in a secrets manager.
3. **Ports**: never expose database, ClickHouse, Redis, MinIO publicly.
4. **Backups**: PostgreSQL and ClickHouse; test a restore.
5. **Managed services** where possible (managed Postgres, S3 instead of MinIO).
6. **Data retention** → disk doesn't fill.
7. **Sign-up**: restrict, or configure SSO.
8. **Monitor** containers and disk space.
9. **Pin image version**, upgrade deliberately; read upgrade notes.

## Your app must survive Langfuse being down

- **Background sending** → slow/unreachable Langfuse doesn't block requests.
- **Client-side prompt cache** → app keeps last fetched prompt.
- **Still** wrap explicit calls (`create_score`, `get_prompt` on first start) in error handling; provide a fallback prompt.

## Cloud or self-hosted?

| Question | If yes |
| --- | --- |
| Must customer data stay on your servers or in your country? | Self-host |
| Do you have someone to run ClickHouse and backups? | Self-host is realistic |
| Small team, no ops time? | Cloud |
| Very high trace volume and cost-sensitive? | Self-host can be cheaper |

## Exercise

1. Run Langfuse locally with Docker Compose.
2. Point your agent at it and confirm traces arrive.
3. Stop the Langfuse containers and confirm your agent still answers.
4. Write a one-page deployment plan for a 4-core VM: domain, HTTPS, secrets, backups, retention.
