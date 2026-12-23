[![Nogy](docs/assets/nogy-banner.gif)](#quick-start)

# Nogy

[![Install with Docker Compose](https://img.shields.io/badge/install-Docker_Compose-1672C4?logo=docker&logoColor=white)](#quick-start)
[![Try the Nogy demo](https://img.shields.io/badge/demo-try_Nogy-14804A)](https://demo.nogy.cloud/)
[![Installer license: Apache 2.0](https://img.shields.io/badge/installer-Apache_2.0-7058A3)](LICENSE)
[![Security policy](https://img.shields.io/badge/security-policy-146C5A)](SECURITY.md)
[![Last commit](https://img.shields.io/github/last-commit/nogylabs/nogy)](https://github.com/nogylabs/nogy/commits/main/)

Nogy brings project boards, a team wiki and a service desk together on your own servers. Your team and AI assistants can work on the same projects, while customers use the [Help Centre](#help-centre) to find answers and track requests.

**[Install the prebuilt Community Edition →](#quick-start)** · [Try the live demo](https://demo.nogy.cloud/) · [Browse the source](#build-from-source)

This repository contains the Docker Compose installer. It runs the API, web UI, background worker and MCP server alongside PostgreSQL. The Community Edition is free to self-host.

## Quick start

Install [Docker](https://docs.docker.com/get-docker/) with Docker Compose v2 and Git.

The [Compose file](docker-compose.yml) pulls the four prebuilt Nogy images from [Docker Hub](https://hub.docker.com/u/nogylabs) using the `latest` tag. No source build is required.

```bash
git clone https://github.com/nogylabs/nogy.git
cd nogy
cp .env.example .env
```

Set both values in `.env` before starting the services.

- `POSTGRES_PASSWORD`, database password for user `nogy_u` / database `nogy_db` (core and worker share this login)
- `JWT_SECRET`, long random string (session signing)

Download the images and start Nogy.

```bash
docker compose pull
docker compose up -d
```

Open [localhost:3000](http://localhost:3000) and create your first administrator account in the setup wizard.

The API listens on `http://localhost:4000` and the MCP endpoint is `http://localhost:3100/mcp`.

See [docs/quick-start.md](docs/quick-start.md) for more detail.

---

## Help Centre

Customers can search your guides and contact your team from one place. The Help Centre opens at `/help` by default. You can add your logo, choose a colour and [use your own domain](docs/deployment.md#optional-help-centre-domain).

### Public documentation

Publish a guide directly from your workspace wiki. Readers see the latest saved version of each published page, and unpublished pages stay private. You can make a documentation space public, open it to signed-in customers or restrict it to selected organisations.

![A reader chooses Browse documentation in the Help Centre, opens a support article and switches from light to dark mode.](docs/assets/nogy-public-documentation.gif)

### Customer support portal

When a guide doesn't answer their question, customers can choose **Get support**, sign in and select a request type. In **My requests**, they can check the status, reply to the team and attach files to the conversation.

![A customer signs in, chooses a service desk, opens a request form and reviews the conversation and My requests list.](docs/assets/nogy-support-portal.gif)

### Service Desk queues and SLAs

Agents can filter the queue and see how much time remains until the first response or resolution is due. They can reply to the customer or leave an internal note for a teammate. Managers can test [service-level agreement rules](docs/releases/1.7.0.md#added) against a sample request before applying them.

---

## Build from source

The installer needs no compilation. To change an individual component, follow its build instructions.

| Component | What it does |
| --- | --- |
| [Core](https://github.com/nogylabs/nogy-core#build-from-source) | Serves the API and manages permissions and workspace data. |
| [UI](https://github.com/nogylabs/nogy-ui#build-from-source) | Builds the web app and customer help centre. |
| [Worker](https://github.com/nogylabs/nogy-worker#build-from-source) | Processes notifications and sends email. |
| [MCP server](https://github.com/nogylabs/nogy-mcp#build-from-source) | Connects AI assistants to the API. |

The [Apache 2.0 license](LICENSE) covers this installer. See the [nogy Community License](https://github.com/nogylabs/nogy-core/blob/main/LICENSE.md) for the application source and official Community images.

---

## Quick Links

| Resource | Description |
|----------|-------------|
| [Quick Start](docs/quick-start.md) | Install Nogy in minutes |
| [Help Centre](#help-centre) | [Public documentation](#public-documentation), [customer support portal](#customer-support-portal) and [Service Desk queues](#service-desk-queues-and-slas) |
| [Deployment Guide](docs/deployment.md) | Upgrades, volumes, platform support |
| [Wiki guide](docs/wiki.md) | Pages, block editor, slash commands, sidebar |
| [Wiki macros](docs/wiki-macros.md) | toc, child pages, callouts, activity list |
| [Time Tracking](docs/time-tracking.md) | Estimates, Log Time, Worklogs, My Time, Working Calendar |
| [MCP Server](docs/mcp.md) | Connect Cursor, Claude Desktop and AI clients |
| [Challenge Game](docs/event-challenges.md) | Interactive onboarding and training |
| [Roadmap](docs/roadmap.md) | Product direction and upcoming capabilities |
| [Release Notes](CHANGELOG.md) | Version history and releases |
| [FAQ](docs/faq.md) | Common questions |
| [Website](https://www.nogy.app) | Product, early access, and Enterprise |

---

## Why Nogy Exists

Organisations that depend on self-hosted operational tooling face a narrowing set of viable long-term options. As legacy ALM vendors shift focus away from data-center deployments, teams need an enterprise-grade alternative that preserves sovereignty without inheriting decades of operational complexity.

Nogy addresses that gap with a distributed, container-ready architecture and a workspace-centric model built for modern governance, not a feature checklist aimed at replicating every legacy screen.

---

## What Makes Nogy Different

Unlike traditional ALM platforms, Nogy was designed from the beginning for workspace hierarchies, portfolio visibility, self-hosted deployments, and AI-assisted operational workflows.

### Modern Self-Hosted Platform

Distributed runtime, not a monolith: separate API, web UI, and notification worker containers in this installer, with room for more workers and app marketplace nodes as the platform grows. Docker Compose evaluation today; Kubernetes and private-cloud packaging on the roadmap.

### Enterprise Flexibility Without Legacy Complexity

Published activity workflows, parent and child workspaces, workspace schemes, public or private visibility, and role-based access (Guest, Member, Manager, Owner), structured for real organisational hierarchy without legacy ALM overhead.

### Operational Simplicity at Scale

Workspace permission matrix, instance and per-workspace notification policies, SMTP-backed email delivery, and workspace administration shaped by enterprise delivery experience across industries.

### Unified Operational Workspace

Kanban and Scrum boards, activities, workflows, workspace hierarchy, portfolio workspaces, full-text search, saved views, notifications, workspace wiki, workspace whiteboards, and cross-entity **Links** (dependencies, documentation traceability, plan lines) in one operational model. **Coming soon:** app marketplace integrations and additional background workers.

### AI-Ready by Architecture

Nogy already exposes an **MCP Server** for AI clients such as Cursor and Claude Desktop.
Future releases will introduce AI-assisted planning, AI-powered documentation, self-hosted LLM integration, and agent-driven operational workflows while keeping data under your control.

---

## Search & Workspace Management

Home dashboard and instance-wide search with URL-persisted filters, bulk selection, CSV export, and structured workspace navigation, a unified operational entry point across teams.

![Home, search, workspaces, and operational overview](docs/assets/nogy-home.gif)

---

## Activities & Workflow Management

Workspace activities with published workflows, custom fields, comments, attachments, and status transitions, with contextual panels on boards plus full detail views for consistent operational execution.

![Activities, workflow, detail, and contextual panels](docs/assets/nogy-activity.gif)

---

## Kanban Boards

Kanban boards map published workflow statuses to configurable columns and colours, with drag-and-drop execution aligned to each workspace's delivery model.

![Kanban, boards, columns, and workflow mapping](docs/assets/nogy-board-kanban.gif)

---

## Scrum Management

Run Scrum with a paginated backlog, planned/active/completed sprint lifecycle, Active Sprint Kanban, Start and Close Sprint flows, Sprint Review with per-assignee activity checklists, retrospectives, story points, and delivery metrics including commitment vs completed work, velocity, scope added after sprint start, and historical trends in activities or story points.

![Scrum, backlog, sprint ceremonies, and delivery metrics](docs/assets/nogy-board-scrum.gif)

---

## Workspace Hierarchy & Governance

Parent and child workspaces with public or private visibility, Owner-led governance, and role-based access (Guest, Member, Manager), organisational hierarchy and isolation without fragmented tooling.

![Workspace hierarchy and governance](docs/assets/nogy-workspace.gif)

---

## Wiki & Documentation

Build hierarchical wiki pages with a **block editor**, **macros** (toc, child-pages, callouts, activity and attachment lists), file and image attachments, and a **Page Context Sidebar** (links, attachments, comments, contents, history). Reparent pages via **Change parent** or tree drag-and-drop; navigation state persists per user. See the **[Wiki guide](docs/wiki.md)** and **[Wiki macros](docs/wiki-macros.md)**.

![Wiki block editor, macros, and Page Context Sidebar](docs/assets/nogy-wiki-macros.gif)

---

## Time Tracking & Effort Estimation

Estimate expected effort, log work manually or from automatic status sessions, confirm pending time, and review personal work in **My Time**. Activity detail shows **Time & Estimate** (Total Spent, Estimated, Current activity / Sub-elements, Time to confirm). Configure the instance **Working Calendar** and workspace **Estimation Defaults**. See the **[Time Tracking guide](docs/time-tracking.md)** and [0.13.0 release notes](docs/releases/0.13.0.md).

![Time tracking — Log Time, Worklogs, Time & Estimate, and My Time](docs/assets/nogy-time-tracking.gif)

---

## Workspace Whiteboards

Brainstorm, sketch architectures, map processes, and collaborate visually on an infinite canvas inside each workspace. Create sticky notes, text, shapes, connectors, and images; pan and zoom; connect shapes with arrows; edit together in real time with presence indicators; changes autosave to your instance. Star boards from the workspace list and open them from **Home → Favorites → Whiteboards**.

![Workspace whiteboards — list, editor, and collaboration](docs/assets/nogy-whiteboards.gif)

---

## Workspace Archive

Soft-archive individual activities, wiki pages, and whiteboards inside a workspace without deleting the workspace itself. Open **Archive** from the workspace sidebar to browse archived elements by type, bulk restore items, or permanently delete them with typed confirmation. Archive from search, activity lists, boards, wiki, and whiteboard menus; archived content stays out of search and active boards. Users with **View Archive** permission can open archived items read-only; others see a restricted access message.

![Workspace Archive — browse, restore, and manage archived elements](docs/assets/nogy-archive.gif)

---

## Relationships & Traceability

Link work items to each other and to wiki pages and whiteboards with system-defined relationship types — without a separate issue-link admin layer. On activity detail, use **Links** to add **Blocks**, **Relates To**, or **Duplicates** between activities; **Specification**, **Design**, or **Reference** to wiki pages; and **Reference** to whiteboards. See direct and transitive **Impact** from **Blocks** dependencies, automatic **Used by activities** and **Referenced by** sidebars on wiki and whiteboards, and **Blocks** dependency lines on the workspace **Plan** timeline. Insert activity references from wiki and whiteboard editors with `/activity`; archive and purge flows warn when inbound links exist.

![Activity Links — dependencies, knowledge, whiteboards, and plan lines](docs/assets/nogy-links.gif)

---

## MCP Server

Connect AI apps (Cursor, Claude Desktop, ChatGPT, and other MCP clients) to Nogy so they can search work, open wiki pages, and update activities with your permissions.

| Try this | Product UI | MCP URL |
|----------|------------|---------|
| Local Docker (this installer) | `http://localhost:3000` | `http://localhost:3100/mcp` |
| Public demo (wiped daily — no real data) | `https://demo.nogy.cloud` | `https://demo.nogy.cloud/mcp` |

Create a **Personal Access Token** in the UI (**Manage Account → Personal Access Tokens**), then point your client at the matching MCP URL. Step-by-step Cursor setup: [docs/mcp.md](docs/mcp.md).

![MCP — Personal Access Tokens and AI client connection](docs/assets/nogy-mcp.gif)

---

## Challenge game

Run **live event challenges** to onboard teams in an interactive way: presenters create sessions with join tokens, open a player queue, and tie missions to workspace activities. Attendees join from the profile menu or a share link, complete missions in a HUD, and see results on the leaderboard — ideal for workshops, conferences, and guided “learn by doing” sessions.

See **[docs/event-challenges.md](docs/event-challenges.md)** for a step-by-step **admin guide** (first-time presenters).

![Challenges — admin sessions, join tokens, and live missions](docs/assets/nogy-challenge.gif)

---

## Enabling Forms

Publish a direct link, `/form/:code`, that creates a real Activity. The same page works for a signed-in visitor and, when the form is Public, for someone who is not signed in. Opening the link does not add them to the workspace.

![Enabling Forms — list, wizard, public page, and submitted request](docs/assets/nogy-forms.gif)

---

## Products, Services & Catalogue

Organisation-shared **Products**, **Services**, **Components**, and product **Versions** live in one catalogue (`/home/products-services`). Browse list or relationship graph, attach entities to workspaces, manage editors and kind grants, seed a starter sample, and pick catalogue fields when creating activities — so delivery work stays tied to what you ship.

![Products, Services, Components catalogue](docs/assets/nogy-catalogue.gif)

---

## My Work

Desktop **My Work** is a personal five-column Kanban across your discoverable workspaces — Needs Attention, Ready to Start, Active Work, Waiting, and Recently Completed — with Customize, workflow-valid drag-and-drop, and the same board chrome as workspace Kanban and Active Scrum.

![My Work Universal Kanban](docs/assets/nogy-catalogue.gif)

---

## How the services work together

The web UI and MCP server connect to the Core API. Core and the background worker share PostgreSQL, so the worker can process notifications and email independently of web requests.

The compose file in this repository targets **single-node evaluation**: straightforward secrets, internal PostgreSQL, and automatic application schema migrations on core startup. Production-style topologies (Kubernetes, private cloud, HA, enterprise governance) are part of the product direction, see [docs/deployment.md](docs/deployment.md) and [docs/roadmap.md](docs/roadmap.md) for what is supported today versus planned.

---

## Editions (open core)

Nogy follows an **open-core** model: a free self-hosted Community Edition and a commercial Enterprise offering.

| Edition | Price | What you get |
|---------|-------|--------------|
| **Community Edition** | **Free** (self-hosted) | Full core platform: workspaces, workflows, Kanban and Scrum boards, wiki, whiteboards, activity Links and traceability, notifications, search, export, and collaboration from the Community image set |
| **Enterprise** | Commercial | LDAP, SAML/OIDC, advanced governance, enterprise licensing, high availability, marketplace capabilities, and commercial support — [licensing@nogylabs.com](mailto:licensing@nogylabs.com) |

For managed hosting and Enterprise enquiries, visit [www.nogy.app](https://www.nogy.app).

---

## Documentation

| Doc | Topic |
|-----|--------|
| [docs/quick-start.md](docs/quick-start.md) | First install |
| [docs/time-tracking.md](docs/time-tracking.md) | Time & Estimate, Log Time, My Time, Working Calendar |
| [docs/mcp.md](docs/mcp.md) | MCP server, PAT auth, Cursor setup |
| [docs/event-challenges.md](docs/event-challenges.md) | Live event challenges — admin runbook |
| [docs/deployment.md](docs/deployment.md) | Upgrade, volumes, platform support |
| [docs/roadmap.md](docs/roadmap.md) | Product roadmap |
| [CHANGELOG.md](CHANGELOG.md) | Release index → [docs/releases/](docs/releases/) |
| [docs/faq.md](docs/faq.md) | Editions, installer vs source |

---

## Upgrade

Application database migrations run **automatically** when the core container starts.

For a reproducible upgrade, replace `latest` in your local `docker-compose.yml` with the same published version for all four `nogylabs/nogy-*` images. Then pull and restart the services.

```bash
docker compose pull
docker compose up -d
```

See [docs/deployment.md](docs/deployment.md) for volumes, rollback, and PostgreSQL lifecycle.

---

## Support matrix (evaluation)

| Environment | Support |
|-------------|---------|
| Linux **AMD64** | Supported (Docker Hub multi-arch) |
| Linux **ARM64** | Supported |
| macOS Apple Silicon | Supported for evaluation |
| Windows | **WSL2** + Docker only |

---

## Legal

- [LICENSE](LICENSE), Apache-2.0 (installer repository)
- [SECURITY.md](SECURITY.md), responsible disclosure
- [TRADEMARKS.md](TRADEMARKS.md), brand use
- [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)
- [CONTRIBUTING.md](CONTRIBUTING.md)
