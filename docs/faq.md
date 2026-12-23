# FAQ

## Is this the full Nogy source code?

This repository contains the Docker Compose installer and documentation. See [Build from source](../README.md#build-from-source) for the API, UI, worker and MCP server repositories.

## How do I run Nogy without compiling it?

Follow the [Quick start](../README.md#quick-start). Docker Compose downloads the prebuilt application images and starts them alongside PostgreSQL.

## Where are the Docker images?

The [NogyLabs organisation on Docker Hub](https://hub.docker.com/u/nogylabs) publishes `nogy-core`, `nogy-ui`, `nogy-worker` and `nogy-mcp`.

## Are all Nogy images the same version?

The evaluation installer uses the floating `latest` tag for all four images. To reproduce a particular release, set the same published version on each Nogy image in your local Compose file.

## Do I need to run database migrations manually?

No. Nogy applies Prisma migrations automatically when the **core** container starts, as long as `DATABASE_URL` is configured (the default compose file does this).

## Where are release notes?

See [CHANGELOG.md](../CHANGELOG.md) for the version index. Each release has a dedicated page under [docs/releases/](releases/) (for example [0.1.5.md](releases/0.1.5.md)).

## Can I upgrade PostgreSQL by editing the compose file?

Only with care. **Minor** image updates within PostgreSQL 14 may work with backups. **Major** upgrades (14 → 15) require a dedicated PostgreSQL migration procedure. See [deployment.md](deployment.md).

## Community vs Enterprise

| Edition | Summary |
|---------|---------|
| **Community** | Self-hosted core platform from published images |
| **Enterprise** | Additional capabilities, support, and deployment options — [licensing@nogylabs.com](mailto:licensing@nogylabs.com) |

## Where do I report security issues?

Email **security@nogylabs.com**. Do not file public GitHub issues for vulnerabilities. See [SECURITY.md](../SECURITY.md).
