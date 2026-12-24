---
title: Introduction
description: Rust MCP sandbox for AI agents. Isolate Linux workspaces with kernel policy and drive them from Claude Code or Cursor.
---

DAIMON exposes an MCP server whose tools line up with Claude Code's built-ins — `Bash`, `Read`, `Write`, `Edit`, `Glob`, `Grep`, `WebFetch`, plus a PTY session. Point an MCP client at a Linux host and the agent drives that machine's terminal as if the tools were local.

The kernel is a single Rust binary (static musl, `amd64` / `arm64`).

By itself, `processd-mcp` speaks **plain HTTP** with a static `X-Access-Token` — never expose that port directly on the public internet. For remote HTTPS access, the installer can also deploy `processd-auth-gateway` (OAuth 2.1 + PKCE) behind Tailscale Funnel or Cloudflare Tunnel.

## Quick start (Debian / Ubuntu)

The installer runs interactively when attached to a TTY and lets you choose between `local`, `public`, and `raw` modes. You can also pass flags directly:

```bash
# Local only (127.0.0.1:8080, static X-Access-Token)
curl -fsSL https://github.com/daimon-hq/release/releases/latest/download/install-processd-kernel.sh \
  | sudo bash -s -- install --mode local

curl -i http://127.0.0.1:8080/health   # 204
sudo awk -F= '/^PROCESSD_TOKEN=/{print $2}' /etc/processd-mcp/processd-mcp.env
```

Or deploy **public HTTPS with OAuth** (kernel + auth gateway + Tailscale Funnel; requires `tailscale` logged in with Funnel enabled):

```bash
curl -fsSL https://github.com/daimon-hq/release/releases/latest/download/install-processd-kernel.sh \
  | sudo bash -s -- install --mode public --expose tailscale --yes

sudo cat /etc/processd-auth-gateway/owner_code
```

For `local` mode, paste this into Claude Code (`.mcp.json`) or Cursor MCP settings, replacing the token. If you bound a Tailscale IP, put that host in `url` instead of `127.0.0.1`. For `public` mode, use `https://<public-host>/mcp` without `headers` and approve the OAuth flow in your browser with the owner code.

```json
{
  "mcpServers": {
    "daimon": {
      "type": "http",
      "url": "http://127.0.0.1:8080/mcp",
      "headers": {
        "X-Access-Token": "<PROCESSD_TOKEN>"
      }
    }
  }
}
```

Other clients and OAuth setup: [Connect](/connect). All modes, Cloudflare Tunnel, upgrade, status: [Linux binary](/terminal).

## Core MCP tools

| Tool | Role |
| --- | --- |
| `Bash` | Run a shell command; long jobs can move to the background. |
| `Read` / `Write` / `Edit` | Read, write, and patch files (text, images, office/PDF Markdown). |
| `Glob` / `Grep` | Find files by pattern; search contents with ripgrep. |
| `WebFetch` | Fetch a URL through the sandbox instead of shell `curl`. |
| `exec_command` / `write_stdin` | Interactive PTY session when you need a real TTY. |
| `GetRuntimeContext` | Workdir, filesystem/network policy, and tool capabilities. |

Direct kernel requests use `X-Access-Token` (`/health` is unauthenticated). Behind `processd-auth-gateway` (`public` mode), clients authenticate with OAuth 2.1 `Authorization: Bearer <token>` (`/healthz` is unauthenticated).

## Tutorials

<Cards>
  <Card
    title="Linux binary"
    href="/terminal"
    description="Static musl binaries for Linux. One-liner installer supports local, public OAuth + HTTPS tunnel (Tailscale Funnel / Cloudflare Tunnel), and raw modes."
  />
  <Card
    title="Connect"
    href="/connect"
    description="Claude Code, Cursor, or any HTTP MCP client: OAuth 2.1 over HTTPS or direct URL + X-Access-Token."
  />
  <Card
    title="Configuration"
    href="/config"
    description="Kernel env, OAuth auth gateway env, deploy state, and sandbox-policy.yaml."
  />
</Cards>

Assets come from [daimon-hq/release](https://github.com/daimon-hq/release/releases) **latest**. A new `core-v*` tag updates what the install commands download.
