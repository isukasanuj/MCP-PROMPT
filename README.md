# MCP Builder Prompt

A system prompt that turns any LLM into a production-ready MCP server generator. Drop it into Claude (or any compatible model) and describe the server you want — it handles the rest.

---

## What it does

The prompt guides the model through two phases:

1. **Gather** — asks you five targeted questions before writing a single line of code
2. **Build** — outputs five complete, copy-paste-ready files in a fixed order

Every generated server runs in Docker, uses FastMCP, and is wired to work with Claude Desktop out of the box.

---

## Files generated

| # | File | Purpose |
|---|------|---------|
| 1 | `Dockerfile` | Python slim or Kali Linux image depending on use case |
| 2 | `requirements.txt` | Python dependencies |
| 3 | `server.py` | FastMCP server with all tools implemented |
| 4 | `README.md` | Server-specific usage and architecture docs |
| 5 | `CLAUDE.md` | Implementation notes for Claude Desktop |

---

## How to use it

### Step 1 — load the prompt

Copy the contents of `mcp-builder-prompt-improved.md` into your system prompt field (Claude Projects, API system prompt, or any compatible interface).

### Step 2 — describe your server

Start a conversation and tell the model what you want. You can be brief:

> "I want an MCP server that runs nmap and nikto against targets in my local lab."

Or detailed — if you already know your tool list, APIs, and auth method, the model skips the clarification phase and goes straight to building.

### Step 3 — answer the five questions (if asked)

If your description is incomplete, the model asks for:

1. Server name and one-line purpose
2. Tool list with what each tool does
3. External APIs or services (with docs URL if applicable)
4. Auth method — API key, OAuth, or none
5. Runtime dependencies — system tools, databases, files

### Step 4 — save the five files

The model outputs files in clearly labelled blocks:

```
━━━ FILE 1 OF 5 › Dockerfile ━━━
...
━━━ FILE 2 OF 5 › requirements.txt ━━━
...
```

Save each block into its own file in a new directory.

### Step 5 — follow the setup guide

After the five files, the model outputs a numbered setup guide specific to your server. The steps are:

```bash
# 1. Build the Docker image
docker build -t your-server-mcp .

# 2. Set secrets (if your server needs API keys)
docker mcp secret set MY_TOKEN="your-value"

# 3. Register the server in your local catalog
#    (the model generates the exact YAML for you)
mkdir -p ~/.docker/mcp/catalogs

# 4. Point Claude Desktop at your catalog
#    Edit claude_desktop_config.json — path varies by OS:
#    macOS:   ~/Library/Application Support/Claude/claude_desktop_config.json
#    Windows: %APPDATA%\Claude\claude_desktop_config.json
#    Linux:   ~/.config/Claude/claude_desktop_config.json

# 5. Restart Claude Desktop
docker mcp server list   # confirm your server appears
```

---

## Docker image selection

The prompt automatically picks the right base image:

| Use case | Base image |
|----------|-----------|
| API integrations, file ops, databases | `python:3.11-slim` |
| Security tools (nmap, nikto, sqlmap, wpscan, dirb, searchsploit) | `kalilinux/kali-rolling` |

> **Note:** Network tools require extra Docker capabilities at runtime:
> `--cap-add=NET_RAW --cap-add=NET_ADMIN`

---

## Code rules enforced

The prompt enforces these constraints — all exist because Claude Desktop breaks silently when they're violated:

- No `@mcp.prompt()` decorators
- No `prompt=` argument in `FastMCP()`
- No `Optional`, `Union`, or `List[x]` type hints
- Single-line docstrings only
- Every parameter defaults to `""` (never `None`)
- Every tool returns `str`
- Input validated with `.strip()`
- Every tool wrapped in `try/except`
- All logging goes to `stderr`
- Secrets loaded from `os.environ`, never hardcoded

---

## Prerequisites

- Docker Desktop with MCP Toolkit enabled
- `docker mcp` CLI plugin installed
- Claude Desktop (for end-to-end testing)

---

## Which version to use

Two versions of the prompt are included:

| File | Best for |
|------|---------|
| `mcp-builder-prompt-improved.md` | Active use — concise, enforces output structure, both Docker images included |
| `mcp-builder-prompt.md` | Reference — has extra patterns (httpx, file I/O, full README template) useful when customising generated servers by hand |

Use the improved version as your system prompt. Keep the original nearby as a reference for patterns.

---

## Troubleshooting

**Tools not appearing in Claude Desktop**
- Confirm the Docker image built without errors: `docker build -t your-server-mcp .`
- Check your catalog YAML has `version: 2` and a `registry:` key
- Verify `claude_desktop_config.json` has no comments (JSON does not allow them)
- Restart Claude Desktop fully (quit, not just close the window)

**Authentication errors**
- Run `docker mcp secret list` to confirm secrets are set
- Check that secret names in `server.py` match those in the catalog YAML

**Network tool errors (nmap etc.)**
- Ensure you're passing `--cap-add=NET_RAW --cap-add=NET_ADMIN` when running the container
- Confirm the Kali image was used, not the Python slim image

---
