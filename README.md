[![Nogy](docs/assets/nogy-banner.gif)](#quick-start)

# Nogy

**[Self-host Nogy Community Edition for free →](#quick-start)** · Unlimited users on your own infrastructure.

<p align="center">
  <a href="#editions-open-core"><img src="https://img.shields.io/badge/Community-Free-14804A" alt="Free Community Edition"></a>
  <a href="#editions-open-core"><img src="https://img.shields.io/badge/Self--hosted-Unlimited_users-14804A" alt="Unlimited users when self-hosted"></a><br>
  <a href="#quick-start"><img src="https://img.shields.io/badge/Docker-Compose-1672C4?logo=docker&amp;logoColor=white" alt="Install with Docker Compose"></a>
  <a href="docs/deployment.md#platform-support"><img src="https://img.shields.io/badge/Linux-AMD64_%C2%B7_ARM64-485769" alt="Linux on AMD64 and ARM64"></a><br>
  <a href="https://www.nogy.app/#pricing"><img src="https://img.shields.io/badge/Cloud-Managed-1266A0" alt="Managed cloud hosting plans"></a>
  <a href="#support-matrix-evaluation"><img src="https://img.shields.io/badge/Kubernetes-Tested-326CE5?logo=kubernetes&amp;logoColor=white" alt="Nogy tested on Kubernetes"></a><br>
  <a href="https://github.com/nogylabs/nogy/tags"><img src="https://img.shields.io/github/v/tag/nogylabs/nogy?label=Git%20tag" alt="Latest Nogy Git tag"></a>
  <a href="https://hub.docker.com/r/nogylabs/nogy-core"><img src="https://img.shields.io/docker/pulls/nogylabs/nogy-core?label=Core%20pulls&amp;logo=docker&amp;logoColor=white" alt="Docker Hub pulls for the Nogy Core image"></a><br>
  <a href="https://demo.nogy.cloud/"><img src="https://img.shields.io/badge/Demo-Try_Nogy-14804A" alt="Try the Nogy demo"></a>
  <a href="SECURITY.md"><img src="https://img.shields.io/badge/Security-Policy-146C5A" alt="Security policy"></a><br>
  <a href="LICENSE"><img src="https://img.shields.io/badge/Installer-Apache_2.0-7058A3" alt="Nogy installer license: Apache 2.0"></a>
  <a href="https://github.com/nogylabs/nogy/commits/main/"><img src="https://img.shields.io/github/last-commit/nogylabs/nogy" alt="Last commit to nogylabs/nogy"></a>
</p>

**Nogy is a self-hosted project management platform for teams and their AI assistants.** See how work across teams contributes to one [portfolio plan](#workspace-hierarchy--governance). Plan sprints on a board, publish guides from the wiki and handle customer requests through the [Help Centre](#help-centre).

**[Install the prebuilt Community Edition →](#quick-start)** · [Try the live demo](https://demo.nogy.cloud/) · [Browse the source](#build-from-source)

Run the prebuilt images with Docker Compose on a single machine. [See where Nogy has run](#support-matrix-evaluation), including AWS, Civo Kubernetes and Apple Silicon. The public demo resets daily, so use sample data.

<p align="center">
  <a href="https://www.youtube.com/watch?v=e4GDUwX4BxQ&amp;list=PLXbg3zXxPHWs&amp;index=5">
    <img src="https://img.youtube.com/vi/e4GDUwX4BxQ/maxresdefault.jpg" width="400" alt="Nogy quick tour"><br>
    <strong>▶ Watch the Nogy overview on YouTube</strong>
  </a>
  <br>
  <a href="docs/quick-start.md#video-guides">More video guides</a>
</p>

## Quick Links

| I want to… | Start here |
|---|---|
| See progress across teams | [Workspace Hierarchy & Governance](#workspace-hierarchy--governance) |
| Plan and track work | [Kanban](#kanban-boards) · [Scrum](#scrum-management) · [My Work](#my-work) · [Time tracking](#time-tracking--effort-estimation) |
| Work with an AI assistant | [MCP server](#mcp-server) · [Connect a client](#connect-an-ai-assistant) |
| Share knowledge | [Workspace wiki](#wiki--documentation) · [Whiteboards](#workspace-whiteboards) · [Public documentation](#public-documentation) |
| Support customers | [Help Centre](#help-centre) · [Customer portal](#customer-support-portal) · [Queues and SLAs](#service-desk-queues-and-slas) |
| Run Nogy | [Quick start](#quick-start) · [Deployment guide](docs/deployment.md) · [Upgrade](#upgrade) · [Release notes](CHANGELOG.md) |

---

## Workspace Hierarchy & Governance

**Team progress rolls up automatically into the portfolio plan.** As teams update their own workspaces, the project management office (PMO) sees progress, blockers and deadlines across the portfolio without writing complex queries or customising reports.

Each workspace has its own activity hierarchy and workflows. The PMO can organise work into **initiatives and epics**, while developers break **features** down into **stories and sub-tasks**. Link a feature to a portfolio epic and you can trace it back to the initiative it supports.

Portfolio owners and managers can **manage teams and access directly from the portfolio** without involving an instance administrator.

- **Child Workspaces** — Create a workspace or link an existing one you manage that has no parent.
- **Access** — When adding or removing a member, choose whether to apply the same change to all direct child workspaces.

[Video guide to creating a workspace](docs/quick-start.md#create-a-workspace)

![The portfolio plan combines team progress. A manager creates or links child workspaces, compares the PMO and development hierarchies and traces a feature back to its portfolio epic and initiative.](docs/assets/nogy-workspace-v2.gif)

---

## Kanban Boards

Give each team a board that reflects how it works. Map workflow statuses to columns, choose colours and drag cards between the steps your workflow allows. Open a card to see its details without leaving the board.

[Video guide to Kanban boards](docs/quick-start.md#use-a-kanban-board)

![Kanban, boards, columns, and workflow mapping](docs/assets/nogy-board-kanban.gif)

---

## MCP Server

Connect ChatGPT, Cursor, Claude Desktop or another AI client through Nogy’s **Model Context Protocol (MCP) server**. Your assistant can search activities, read wiki pages and update work with your account’s permissions.

> **Example prompt** — Which tasks are blocking this release? Link to each one and summarise the open questions.

[Connect an AI assistant](#connect-an-ai-assistant) or explore the [Nogy skill](https://github.com/nogylabs/skills).

![MCP — Personal Access Tokens and AI client connection](docs/assets/nogy-mcp.gif)

---

## Wiki & Documentation

Write specifications, runbooks and guides in the workspace wiki. Organise pages in a tree, add tables and attachments, and use **macros** to show related activities or child pages. The **Page Context Sidebar** keeps links, comments and revision history beside the text.

Keep working notes private and publish selected guides to the [Help Centre](#help-centre). See the [Wiki guide](docs/wiki.md) and [Wiki macros](docs/wiki-macros.md).

![Wiki block editor, macros, and Page Context Sidebar](docs/assets/nogy-wiki-macros.gif)

---

## Help Centre

Give customers one place to search guides and ask for help. The Help Centre opens at `/help` by default. Add your logo, choose a colour and [use your own domain](docs/deployment.md#optional-help-centre-domain).

### Public documentation

Publish a page directly from the wiki. Readers see the latest saved version of that page, while unpublished pages stay private. Make a documentation space public, open it to signed-in customers or restrict it to selected organisations.

![A reader chooses Browse documentation in the Help Centre, opens a support article and switches from light to dark mode.](docs/assets/nogy-public-documentation.gif)

### Customer support portal

Customers choose **Get support**, sign in and select a request type. In **My requests**, they can check the status, attach files and reply to the team.

![A customer signs in, chooses a service desk, opens a request form and reviews the conversation and My requests list.](docs/assets/nogy-support-portal.gif)

### Service Desk queues and SLAs

Agents can filter the queue and check first-response and resolution deadlines. They can reply to the customer or leave an internal note for a teammate. Managers can test [service-level agreement rules](docs/releases/1.7.0.md#added) against a sample request before applying them.

[Try Nogy in the demo](https://demo.nogy.cloud/) · [Install it on your server](#quick-start)

---

## Activities & Workflow Management

An **activity** is a unit of work, such as a task or a bug. Give each activity type its own fields and workflow. Open a full activity page to review comments, attachments and status changes, or update the same activity from a board.

[Video guide to creating an activity](docs/quick-start.md#create-an-activity)

![Activities, workflow, detail, and contextual panels](docs/assets/nogy-activity.gif)

---

## Scrum Management

Prioritise the backlog, estimate stories and start a sprint. The **Active Sprint** board shows work in progress. At review time, compare the team’s commitment with completed work and see what changed after the sprint began.

Use the review checklist and retrospective to close the sprint. Track velocity and scope changes over time in activities or story points.

![Scrum, backlog, sprint ceremonies, and delivery metrics](docs/assets/nogy-board-scrum.gif)

---

## My Work

See your assignments across workspaces on one personal board. **Needs Attention**, **Ready to Start**, **Active Work**, **Waiting** and **Recently Completed** give you a starting point. Customise the columns and card fields to suit your day.

![My Work shows assignments across workspaces and lets you customise the columns on your personal board.](docs/assets/nogy-my-work-universal-kanban.gif.gif)

---

## Time Tracking & Effort Estimation

Estimate an activity, log time by hand or let Nogy suggest hours based on status changes and the working calendar. Review suggested time before it counts towards the total. **My Time** brings your worklogs together across workspaces.

[Time tracking guide](docs/time-tracking.md) · [Time tracking release notes](docs/releases/0.13.0.md)

![Time tracking — Log Time, Worklogs, Time & Estimate, and My Time](docs/assets/nogy-time-tracking.gif)

---

## Relationships & Traceability

Use **Links** to show which activities block each other and connect them to wiki specifications, designs and whiteboards. **Impact** shows what a delay could affect, and the **Plan** timeline draws dependencies between activities.

Insert an activity with `/activity` in the wiki or a whiteboard. Follow the reference back to the work from the page or board.

![Activity Links — dependencies, knowledge, whiteboards, and plan lines](docs/assets/nogy-links.gif)

---

## Workspace Whiteboards

Sketch a process or map an architecture together on an infinite canvas. Add sticky notes, images and shapes, then connect them with arrows. Changes save automatically. Star a board to find it under **Home → Favorites → Whiteboards**.

![Workspace whiteboards — list, editor, and collaboration](docs/assets/nogy-whiteboards.gif)

---

## Enabling Forms

Share a form at `/form/:code` to turn each submission into an activity. Public forms accept submissions from visitors who haven’t signed in. Sharing the form gives people a way to submit work while keeping workspace membership separate.

![Enabling Forms — list, wizard, public page, and submitted request](docs/assets/nogy-forms.gif)

---

## Search & Workspace Management

Start from **Home** to find workspaces and recent activities. Search across the workspaces you can access, share a filtered search by copying its URL, or select results in bulk and export them to CSV.

![Home, search, workspaces, and operational overview](docs/assets/nogy-home.gif)

---

## Products, Services & Catalogue

Keep products, services, components and versions in a shared catalogue. Link them to workspaces and select them when creating activities. Switch from the list to the relationship graph to see how a product depends on its components.

![Products, Services, Components catalogue](docs/assets/nogy-catalogue.gif)

---

## Workspace Archive

Archive activities, wiki pages and whiteboards to remove them from search and active boards. Open **Archive** in the workspace sidebar to browse by type, restore items in bulk or confirm permanent deletion.

![Workspace Archive — browse, restore, and manage archived elements](docs/assets/nogy-archive.gif)

---

## Challenge game

Run a live workshop using real workspace activities as missions. A presenter starts a session and shares a join link or token. Participants complete missions and follow the leaderboard.

[Set up a live challenge](docs/event-challenges.md)

![Challenges — admin sessions, join tokens, and live missions](docs/assets/nogy-challenge.gif)

---

## Editions (open core)

| Edition | Price | What you get |
|---------|-------|--------------|
| **Community Edition** | Free to self-host with unlimited users | Project boards, wiki, whiteboards, time tracking, Help Centre, Service Desk and the MCP server. |
| **Enterprise** | Commercial | LDAP, SAML/OIDC, advanced governance, high availability, marketplace capabilities and commercial support. |

Self-host Community Edition on one machine with [Docker Compose](#quick-start). NogyLabs runs its [managed cloud service](https://www.nogy.app/#pricing) on Kubernetes. The public installer does not include Kubernetes manifests.

For commercial licensing, email [licensing@nogylabs.com](mailto:licensing@nogylabs.com). For managed hosting and Enterprise enquiries, visit [www.nogy.app](https://www.nogy.app).

---

## Quick start

This repository installs the **Community Edition** on a single machine. Install [Docker](https://docs.docker.com/get-docker/) with Docker Compose v2 and Git. The [Compose file](docker-compose.yml) starts four prebuilt Nogy services from [Docker Hub](https://hub.docker.com/u/nogylabs) alongside PostgreSQL.

**1. Download the installer**

```bash
git clone https://github.com/nogylabs/nogy.git
cd nogy
cp .env.example .env
```

**2. Set your credentials**

Edit `.env` before starting the services.

- `POSTGRES_PASSWORD` sets the database password for `nogy_u` on `nogy_db`. Core and the worker share this login.
- `JWT_SECRET` signs sessions. Use a separate, long random string.

**3. Choose a published version**

In your local `docker-compose.yml`, replace `latest` with `1.7.0` for all four Nogy images and the `APP_VERSION` and `REACT_APP_VERSION` values. Leave `postgres:14` unchanged. The [1.7.0 images](docs/quick-start.md#docker-images) are available for both AMD64 and ARM64.

**4. Start Nogy**

```bash
docker compose pull
docker compose up -d
```

Open [localhost:3000](http://localhost:3000) and create your first administrator account in the setup wizard. The API listens on `http://localhost:4000`.

[Full installation guide](docs/quick-start.md) · [Supported platforms](#support-matrix-evaluation) · [Deployment guide](docs/deployment.md)

---

## Connect an AI assistant

Create a **Personal Access Token** under **Manage Account → Personal Access Tokens**. Connect your client to the MCP endpoint for the same instance.

| Instance | Open Nogy | MCP endpoint |
|----------|-----------|--------------|
| Local Docker | [localhost:3000](http://localhost:3000) | `http://localhost:3100/mcp` |
| Public demo | [demo.nogy.cloud](https://demo.nogy.cloud/) | `https://demo.nogy.cloud/mcp` |

Follow the [MCP setup guide](docs/mcp.md) for client configuration. The shared demo resets daily. Use sample data and keep tokens private.

---

## How the services work together

The web UI and MCP server both use the Core API. Core checks permissions and stores workspace data in PostgreSQL. The background worker reads events from the same database to process notifications and send email.

The included Compose setup targets **single-node evaluation**. See the [deployment guide](docs/deployment.md) for storage, networking and backups.

---

## Support matrix (evaluation)

| Environment | Support |
|-------------|---------|
| Linux **AMD64** | Supported (Docker Hub multi-arch) |
| Linux **ARM64** | Supported |
| macOS Apple Silicon | Docker Desktop on M1 and M3 |
| Windows | **WSL2** + Docker only |

### Where Nogy has run

| Environment | Deployment used by NogyLabs |
|---|---|
| AWS (AMD64) | Docker Compose and Kubernetes |
| Civo | Kubernetes |
| Apple Silicon (M1 and M3) | Local Docker Compose |

The [public installer](#quick-start) uses Docker Compose. To run Nogy on Kubernetes, supply your own manifests or Helm chart.

---

## Upgrade

Application database migrations run **automatically** when the core container starts.

For a reproducible upgrade, set all four `nogylabs/nogy-*` image tags, `APP_VERSION` and `REACT_APP_VERSION` in your local `docker-compose.yml` to the same published version. Then pull and restart the services.

```bash
docker compose pull
docker compose up -d
```

See [docs/deployment.md](docs/deployment.md) for volumes, rollback, and PostgreSQL lifecycle.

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

## Documentation

| Resource | What you’ll find |
|----------|------------------|
| [Quick start](docs/quick-start.md) and [deployment](docs/deployment.md) | Installation, ports, storage and upgrades |
| [Wiki](docs/wiki.md) and [macros](docs/wiki-macros.md) | Editing pages, adding content and linking work |
| [Time tracking](docs/time-tracking.md) | Estimates, worklogs and the working calendar |
| [MCP setup](docs/mcp.md) | Connecting AI clients with a personal access token |
| [Challenge game](docs/event-challenges.md) | Running a live onboarding session |
| [FAQ](docs/faq.md) and [roadmap](docs/roadmap.md) | Editions and product direction |
| [Changelog](CHANGELOG.md) and [release notes](docs/releases/) | Changes and upgrade instructions by version |

---

## Legal

- [LICENSE](LICENSE), Apache-2.0 (installer repository)
- [SECURITY.md](SECURITY.md), responsible disclosure
- [TRADEMARKS.md](TRADEMARKS.md), brand use
- [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)
- [CONTRIBUTING.md](CONTRIBUTING.md)
