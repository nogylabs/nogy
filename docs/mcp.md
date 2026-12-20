# Connect AI tools to Nogy (MCP)

Nogy can talk to AI apps such as **Cursor**, **Claude Desktop**, and **ChatGPT** through an **MCP server** (Model Context Protocol). Once connected, the AI can search your work, open wiki pages, and update activities — using the same permissions as your account.

You only need two things:

1. The address of your Nogy instance (or the public demo)
2. A **Personal Access Token** (PAT) from your Nogy account

---

## Quick start: which URL do I use?

MCP is part of your Nogy instance. Take the address you open Nogy at and add `/mcp`.

| Where you use Nogy | Open the product (UI) | Connect MCP here |
|--------------------|------------------------|------------------|
| **Your Nogy instance** | `https://nogy.example.com` | `https://nogy.example.com/mcp` |
| **Public demo** (try without installing) | `https://demo.nogy.cloud` | `https://demo.nogy.cloud/mcp` |

To check an address, open it with `/health` added, for example `https://demo.nogy.cloud/mcp/health`. It should show `{"ok":true}`. If it does not, ask your Nogy administrator for the MCP address. Some instances use a separate host.

Installed Nogy on your own computer? See [Nogy on your own computer](#nogy-on-your-own-computer).

### About the public demo

`demo.nogy.cloud` is a shared sandbox hosted by **NogyLabs Ltd**. It is wiped on a **daily** schedule (similar to an EasyBI-style public demo).

- Fine for learning and “does MCP work?” checks  
- **Do not** put real projects, secrets, or anything you need to keep  
- After a wipe you will need a new account / token on demo

For anything serious, use your own Nogy instance.

---

## Step 1 — Create a token

1. Open your Nogy instance (or `https://demo.nogy.cloud`).
2. Sign in.
3. Go to **Manage Account → Personal Access Tokens**.
4. Create a token and **copy it once** — treat it like a password.

Token values look like `ng_pat_…`.

---

## Step 2 — Connect Cursor (recommended)

1. Open (or create) the file `~/.cursor/mcp.json` on your computer.
2. Paste the block below.
3. Replace the address with your own MCP address, and the placeholder with your real token.
4. Restart Cursor.
5. In Chat, try: “List tools from the nogy MCP server” or “Search Nogy for wiki pages about onboarding.”

```json
{
  "mcpServers": {
    "nogy": {
      "transport": "streamable_http",
      "url": "https://demo.nogy.cloud/mcp",
      "headers": {
        "Authorization": "Bearer <PASTE_YOUR_PAT>"
      }
    }
  }
}
```

This example uses the public demo. Create the token on the same instance you connect to. A demo token does not work on your own instance.

---

## ChatGPT and other clients without auth headers

Some clients cannot send an `Authorization` header. For those, put the token in the URL (temporary bridge):

```text
https://demo.nogy.cloud/mcp?pat=<PASTE_YOUR_PAT>
```

Replace the address with your own MCP address.

Prefer the header style (Cursor example above) when your client supports it. If both are present, the header wins.

---

## What can the AI do?

Typical tools include:

- Search activities and wiki  
- Read / create / update wiki pages  
- Read / update activities  
- Time tracking helpers (log time, list worklogs, “my time”, and related reads)

The AI only sees what your token’s user is allowed to see.

---

## Safety

- Treat PATs like passwords; revoke tokens you no longer need  
- Never paste real tokens into screenshots, GitHub issues, or docs  
- Demo is public and reset daily — use your own instance for real work  

---

## Screenshots

![Personal Access Tokens and MCP in Cursor](assets/nogy-mcp.gif)

*Create a PAT under **Manage Account → Personal Access Tokens**, then point Cursor at your instance’s MCP address, for example `https://demo.nogy.cloud/mcp`.*

---

## Nogy on your own computer

If you installed Nogy with this repository’s Docker Compose, the services use separate ports. Use these addresses in the steps above.

| Service | Address |
|---------|---------|
| UI | `http://localhost:3000` |
| API | `http://localhost:4000` |
| MCP | `http://localhost:3100/mcp` |

These addresses only work on that computer. Web-based assistants such as ChatGPT cannot reach them.

---

## More detail (operators / self-host)

If you run your own hostname, MCP is usually:

`https://<your-mcp-host>/mcp`

Examples of hostname layouts some operators use:

| Service | Example pattern |
|---------|-----------------|
| UI | `https://acme.example.com` |
| API | `https://acme.api.example.com` |
| MCP | `https://acme.mcp.example.com/mcp` |

Full tool catalogue, wiki image upload via MCP, and time-tracking limits are documented in product release notes and in the MCP server itself (your client can list tools after connect).
