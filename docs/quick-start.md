# Quick start

For product overview and positioning, see the [repository README](../README.md).

## What you get

A **single-node evaluation** stack:

- PostgreSQL 14 (bundled, internal network only)
- Nogy Core (API, port **4000**)
- Nogy UI (port **3000**)
- Worker (email delivery and notification jobs; container `ng-worker`)
- Nogy MCP (AI clients, port **3100**)

## Docker images

Nogy runtime images are on [Docker Hub — nogylabs](https://hub.docker.com/u/nogylabs):

| Image | Used by this installer |
|-------|-------------------------|
| [nogylabs/nogy-core](https://hub.docker.com/r/nogylabs/nogy-core) | Yes |
| [nogylabs/nogy-ui](https://hub.docker.com/r/nogylabs/nogy-ui) | Yes |
| [nogylabs/nogy-worker](https://hub.docker.com/r/nogylabs/nogy-worker) | Yes |
| [nogylabs/nogy-mcp](https://hub.docker.com/r/nogylabs/nogy-mcp) | Yes |
| [nogylabs/nogy-apps](https://hub.docker.com/r/nogylabs/nogy-apps) | No (other topologies) |

`docker compose pull` downloads the images in [`docker-compose.yml`](../docker-compose.yml). The sample file uses `latest`. Choose a published version before pulling the images.

## Install

1. Install Docker and Docker Compose v2.
2. Clone [the installer](https://github.com/nogylabs/nogy#quick-start) and enter the `nogy` directory.
3. Copy `.env.example` to `.env`.
4. Set `POSTGRES_PASSWORD` and `JWT_SECRET` in `.env` (Postgres user `nogy_u`, database `nogy_db`; core and worker share that login).
5. In your local `docker-compose.yml`, replace `latest` with `1.7.0` for the four Nogy images, both `APP_VERSION` entries and `REACT_APP_VERSION`. Keep `postgres:14` unchanged.
6. Download the prebuilt images and start the services.

   ```bash
   docker compose pull
   docker compose up -d
   ```

7. Open **http://localhost:3000**.
8. Complete the setup wizard to create the first administrator account.

First startup may take one to two minutes while the database initializes and migrations apply.

## Video guides

Follow along in your own installation or [try the public demo](https://demo.nogy.cloud/). The demo resets daily, so use sample data. If you’re starting with an empty installation, [create a workspace](#create-a-workspace) first.

### Create an activity

Select **Create**, choose a workspace and activity type, and enter a summary. Open the new activity to assign it to a teammate or change its status.

<p align="center">
  <a href="https://www.youtube.com/watch?v=jaK8tXxET5Q">
    <img src="https://img.youtube.com/vi/jaK8tXxET5Q/maxresdefault.jpg" width="400" alt="Create an activity in Nogy"><br>
    <strong>▶ Watch how to create an activity on YouTube</strong>
  </a>
</p>

### Use a Kanban board

Open a card to review the activity, then drag it to the next column. The board uses the activity’s workflow to determine which moves are available.

<p align="center">
  <a href="https://www.youtube.com/watch?v=14W5-koqnfA&amp;list=PLXbg3zXxPHWs&amp;index=2">
    <img src="https://img.youtube.com/vi/14W5-koqnfA/maxresdefault.jpg" width="400" alt="Nogy Kanban boards"><br>
    <strong>▶ Watch the Kanban board walkthrough on YouTube</strong>
  </a>
</p>

### Create a workspace

Open **Workspaces → Create Workspace**. Choose the workspace type that fits your team, give it a name and key, and decide who can see it.

<p align="center">
  <a href="https://www.youtube.com/watch?v=DCpy3eBmfqI&amp;list=PLXbg3zXxPHWs&amp;index=4">
    <img src="https://img.youtube.com/vi/DCpy3eBmfqI/maxresdefault.jpg" width="400" alt="Create a workspace in Nogy"><br>
    <strong>▶ Watch how to create a workspace on YouTube</strong>
  </a>
</p>

## Ports

| Service | URL |
|---------|-----|
| UI | http://localhost:3000 |
| API | http://localhost:4000 |
| MCP | http://localhost:3100/mcp |

## Reset (wipe all local data)

```bash
docker compose down -v
docker compose up -d
```

You will need to run the setup wizard again.

## Next steps

- [deployment.md](deployment.md) — upgrades, volumes, PostgreSQL notes
- [time-tracking.md](time-tracking.md) — Time & Estimate, Log Time, My Time, Working Calendar
- [mcp.md](mcp.md) — connect Cursor/AI clients via MCP
- [event-challenges.md](event-challenges.md) — run a live event challenge (admin)
- [faq.md](faq.md) — editions and open core
