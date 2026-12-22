# Deployment guide

## Single-node evaluation

This installer targets a **single-machine evaluation** deployment: one Docker host, bundled PostgreSQL, no HA, no Kubernetes. It is the fastest way to try Nogy; production topologies are a separate Enterprise conversation.

## Volumes

| Volume | Purpose |
|--------|---------|
| `nogy-postgres-data` | PostgreSQL database files |
| `nogy-core-data` | Nogy instance config, uploads, and runtime state (`/data` in the core container) |

### What persists

- All workspaces, activities, and settings in PostgreSQL
- Files and instance configuration under `nogy-core-data`

### Safe reset

To destroy **all** evaluation data and start fresh:

```bash
docker compose down -v
docker compose up -d
```

Do not run `down -v` on a system you intend to keep.

## Docker Hub

Published images: [hub.docker.com/u/nogylabs](https://hub.docker.com/u/nogylabs)

| Repository | Role in evaluation compose |
|------------|----------------------------|
| `nogylabs/nogy-core` | API + migrations on startup |
| `nogylabs/nogy-ui` | Web UI |
| `nogylabs/nogy-worker` | Email delivery and notification jobs |
| `nogylabs/nogy-mcp` | MCP server for AI clients (port **3100**) |
| `nogylabs/nogy-apps` | Not used by this installer |

## Upgrading Nogy (application)

All `nogy/*` images in `docker-compose.yml` must use the **same version tag** (for example `0.1.14`). Mixed versions are unsupported.

Read [CHANGELOG.md](../CHANGELOG.md) and the matching file under [docs/releases/](releases/) for what changed in each version.

1. Edit all runtime image tags in `docker-compose.yml` (`nogy-core`, `nogy-ui`, `nogy-worker`, `nogy-mcp`) and `REACT_APP_VERSION` on the UI service to the target release.
2. Pull and restart:

   ```bash
   docker compose pull
   docker compose up -d
   ```

**Database schema migrations** for Nogy run **automatically** when the core container starts (`prisma migrate deploy`). You do not run SQL migrations manually for normal upgrades.

### Rollback

Set image tags back to the previous semver, `docker compose pull`, and `docker compose up -d`. Use caution: if a newer migration already ran against the database, rolling back images without restoring a database backup may fail. Back up volumes before major upgrades.

## PostgreSQL major-version upgrades (manual)

The compose file pins:

```yaml
image: postgres:14
```

**Nogy does not automatically perform PostgreSQL major-version upgrades.**

Do **not** change:

```yaml
image: postgres:14
```

to:

```yaml
image: postgres:15
```

against an existing `nogy-postgres-data` volume without following a proper [PostgreSQL major-version upgrade](https://www.postgresql.org/docs/current/upgrading.html) procedure (dump/restore or `pg_upgrade`). Changing only the image tag will typically prevent PostgreSQL from starting.

Minor updates within PostgreSQL 14 are generally safer; still back up first.

## Environment variables

Two values are required in `.env`:

| Variable | Purpose |
|----------|---------|
| `POSTGRES_PASSWORD` | Password for PostgreSQL user `nogy_u` (database `nogy_db`; core and worker share this login) |
| `JWT_SECRET` | Signing secret for sessions |

Do not commit `.env` to version control.

## Optional Help Centre domain

Use matching Core and UI images that support custom Help Centre domains. The self-hosted Compose sample enables the option. An empty hostname leaves it inactive. You supply the HTTPS proxy, DNS and certificates.

1. Set `FRONTEND_URL` and `REACT_APP_API_BASE_URL` to your staff HTTPS origin, for example `https://staff.example.com`. Set `HELP_CENTRE_CUSTOM_DOMAIN_ENABLED=true` and `HELP_CENTRE_HOST=portal.example.com`. Use one bare customer hostname per installation.
2. Point the customer name to your proxy. Connect the proxy to the Compose network. Route only that exact HTTPS host to `nogy-core:4001`. Keep port 4001 private. On the staff site, send `/help` and its descendants to the same listener, `/api` to Core on 4000 and staff UI traffic to the UI on 3000.
3. For each route to 4001, overwrite `Host` with the requested hostname and `X-Nogy-Edge-Name` with the TLS server name. Strip Authorization and untrusted forwarding headers. Forward only the customer cookies. For the custom host use `__Host-nogy-help` and `__Host-nogy-help-return`. For staff-site Help Centre paths use `__Secure-nogy-help` and `__Secure-nogy-help-return`.
4. Recreate the services with the new environment. In **Global settings → Help Centre → Custom domain**, save the matching hostname. Verify the root, `/docs` and `/support`. Customers sign in separately on this site.

Clear the setting to restore the staff site's `/help` address. To disable the option entirely, set `HELP_CENTRE_CUSTOM_DOMAIN_ENABLED=false`, recreate Core and remove the customer site from the proxy. The saved name is retained. Local development keeps its existing gateway.

## Platform support

| Environment | Evaluation support |
|-------------|-------------------|
| Linux AMD64 | Yes |
| Linux ARM64 | Yes |
| macOS (Apple Silicon) | Yes (Docker Desktop) |
| Windows | WSL2 + Docker only |

## Not included in this installer

- pgAdmin, external PostgreSQL, reverse proxy, SMTP in compose
- High availability or Kubernetes manifests

## MCP (AI clients)

The evaluation stack includes **`nogy-mcp`**. AI clients connect over HTTP:

- Local: `http://localhost:3100/mcp`
- Public demo (try without self-hosting): `https://demo.nogy.cloud/mcp` — see [mcp.md](mcp.md) for wipe warnings and client setup

See [mcp.md](mcp.md) for client setup and available tools.

For Enterprise deployment options, contact Nogy via [www.nogy.app](https://www.nogy.app).
