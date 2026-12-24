---
title: Connect
description: Point Claude Code, Cursor, or any HTTP MCP client at processd-mcp (direct X-Access-Token or public OAuth 2.1 gateway).
---

Install first ([Linux binary](/terminal)). Both modes speak Streamable HTTP on `/mcp` (and `/mcp/text-only`); only the transport and authentication differ.

## Public mode (OAuth 2.1 over HTTPS)

When installed with `--mode public`, `processd-auth-gateway` sits in front of `processd-mcp` behind Tailscale Funnel or Cloudflare Tunnel.

| | |
| --- | --- |
| Transport | Streamable HTTP over **HTTPS** |
| MCP | `https://<public-host>/mcp` — tools return text **and** `structuredContent` |
| MCP text-only | `https://<public-host>/mcp/text-only` — same tools, `structuredContent` stripped |
| Auth | OAuth 2.1 Authorization Code + PKCE (`S256`) + Dynamic Client Registration (`scope: mcp`), `Authorization: Bearer <token>` |
| Metadata | `/.well-known/oauth-protected-resource`, `/.well-known/oauth-authorization-server` |
| Health | `GET /healthz` (`https://<public-host>/healthz` or `http://127.0.0.1:8081/healthz`) — no auth, expect **204** |

### Client config (OAuth)

Drop this into Claude Code (`.mcp.json`) or Cursor MCP settings — no static `headers` needed:

```json
{
  "mcpServers": {
    "daimon": {
      "type": "http",
      "url": "https://<public-host>/mcp"
    }
  }
}
```

On first connect, the client discovers the OAuth endpoints and opens your browser to `/oauth/authorize`. Enter the owner approval code from the server:

```bash
sudo cat /etc/processd-auth-gateway/owner_code
```

For headless or non-OAuth clients in `public` mode, you can optionally set `GATEWAY_MASTER_BEARER` in `/etc/processd-auth-gateway/gateway.env` and pass `Authorization: Bearer <master-token>` (note: `install` and `upgrade` regenerate `gateway.env`, so re-apply manual edits after upgrading). See [Configuration](/config#auth-gateway-environment-public-mode).

## Local, tailnet, or raw mode (static token)

When talking directly to `processd-mcp` (or through a tunnel in `raw` mode):

| | |
| --- | --- |
| Transport | Streamable HTTP (**plain HTTP** directly to `processd-mcp`; HTTPS only if fronted by a tunnel) |
| MCP | `http://<host>:<port>/mcp` — tools return text **and** `structuredContent` |
| MCP text-only | `http://<host>:<port>/mcp/text-only` — same tools, `structuredContent` stripped; use this when the client only consumes `content` text |
| Auth | `X-Access-Token: <token>` on `/mcp` and `/mcp/text-only` |
| Health | `GET /health` — no token, expect **204** |

```bash
curl -i http://127.0.0.1:8080/health
```

### Client config (static token)

Drop this into Claude Code (`.mcp.json`) or Cursor MCP settings. Change `url` and the token.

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

For text-only, set `url` to `http://127.0.0.1:8080/mcp/text-only`. Some clients call the type `streamable_http` instead of `http`.

## Which URL

| Deployment | `url` | Auth |
| --- | --- | --- |
| `--mode local` | `http://127.0.0.1:8080/mcp` (or `.../mcp/text-only`) | `X-Access-Token` from `/etc/processd-mcp/processd-mcp.env` |
| `--mode local` + Tailscale | `http://<tailscale-ip>:8080/mcp` or `tailscale serve` URL | `X-Access-Token` from `/etc/processd-mcp/processd-mcp.env` |
| `--mode public` | `https://<public-host>/mcp` (or `.../mcp/text-only`) | OAuth 2.1 browser approval with `/etc/processd-auth-gateway/owner_code` |
| `--mode raw` | `https://<public-host>/mcp` (or `.../mcp/text-only`) | `X-Access-Token` from `/etc/processd-mcp/processd-mcp.env` |
