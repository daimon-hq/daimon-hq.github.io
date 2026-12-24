---
title: Configuration
description: Environment variables, OAuth gateway settings, deploy state, and sandbox-policy.yaml for processd-mcp.
---

Configuration files created by the Linux binary installer:

| File | Role |
| --- | --- |
| `/etc/processd-mcp/processd-mcp.env` | Kernel environment (`processd-mcp.service`). Mode `600`. |
| Policy YAML (optional) | Kernel sandbox. Path set in `MCP_SANDBOX_POLICY_FILE`. |
| `/etc/processd-auth-gateway/gateway.env` | OAuth gateway environment (`processd-auth-gateway.service`, `public` mode). Mode `600`. |
| `/etc/processd-auth-gateway/owner_code` | Owner approval code for OAuth `/oauth/authorize` (`public` mode, passed via systemd `LoadCredential`). Mode `600`. |
| `/etc/processd-deploy/state` | Saved `MODE`, `EXPOSE`, `PUBLIC_HOST`, and `TARGET_PORT` used by `install`, `upgrade`, `status`, and `uninstall`. Mode `600`. |
| `/etc/processd-deploy/tunnel.env` | `TUNNEL_TOKEN` for `processd-tunnel.service` (`cloudflared` exposure). Mode `600`. |

There is **no hot reload**. Change env or YAML, then restart the affected service.

## Kernel environment

The installer creates `/etc/processd-mcp/processd-mcp.env` mode `600`:

```bash
MCP_HOST=127.0.0.1
MCP_PORT=8080
PROCESSD_TOKEN=<random hex>
```

| Variable | Default | Meaning |
| --- | --- | --- |
| `MCP_HOST` | `0.0.0.0` without the installer; installer sets `127.0.0.1` | Bind address. See [Linux binary](/terminal#no-tls--use-tailscale). |
| `MCP_PORT` | `8080` | Listen port. |
| `PROCESSD_TOKEN` | unset (no auth) | Value of `X-Access-Token`. Always set this. |
| `MCP_SANDBOX_POLICY_FILE` | unset (no kernel sandbox) | Absolute path to policy YAML. |
| `MCP_SANDBOX_RUNTIME_DIR` | `$TMPDIR/processd-mcp/sandbox` | Helper runtime dir. |
| `MCP_DEFAULT_SHELL` | `$SHELL` or `/bin/bash` | Shell for `Bash`. |
| `MCP_ALLOW_ESCALATED` | `false` | Break-glass: skip sandbox for shell tools. Keep `false` in production. |
| `MCP_ALLOW_LOGIN_SHELL` | `true` | Login shell for `Bash`. |
| `MCP_BASH_DEFAULT_TIMEOUT_MS` | `120000` | Default `Bash` timeout. |
| `MCP_BASH_MAX_TIMEOUT_MS` | `600000` | Hard max timeout. |
| `MCP_WEB_FETCH_DEFAULT_TIMEOUT_MS` | `30000` | `WebFetch` timeout. |
| `MCP_WEB_FETCH_DEFAULT_MAX_BYTES` | `2 MiB` | `WebFetch` body cap. |
| `MCP_BASH_INLINE_OUTPUT_MAX_CHARS` | `30000` | `Bash` stdout+stderr above this is saved under `.processd/bash`. |
| `MCP_READ_INLINE_OUTPUT_MAX_CHARS` | `30000` | UTF-8 files and converted office/PDF Markdown above this must be read with `limit`. |
| `MCP_READ_OUTPUT_DIR` | `.processd/read` | Internal cache of converted Markdown (`<sha256>-<basename>.md`). |

`PROCESSD_ENV_*` copies into the command environment (prefix stripped). Example: `PROCESSD_ENV_TERM=linux` becomes `TERM=linux` inside `Bash`.

Edit the env file, then:

```bash
sudo systemctl restart processd-mcp
```

## Auth gateway environment (public mode)

In `--mode public`, the installer writes `/etc/processd-auth-gateway/gateway.env` mode `600`:

```bash
GATEWAY_LISTEN=127.0.0.1:8081
GATEWAY_UPSTREAM=http://127.0.0.1:8080
GATEWAY_UPSTREAM_TOKEN=<PROCESSD_TOKEN>
GATEWAY_PUBLIC_URL=https://<public-host>
GATEWAY_STATE_DIR=/var/lib/processd-auth-gateway
GATEWAY_OWNER_CODE_FILE=/etc/processd-auth-gateway/owner_code
GATEWAY_TRUSTED_REDIRECT_HOSTS=
```

| Variable | Default | Meaning |
| --- | --- | --- |
| `GATEWAY_LISTEN` | `127.0.0.1:8081` | Bind address for `processd-auth-gateway`. Installer port override: `PROCESSD_GATEWAY_PORT` (pass on both `install` and `upgrade`). |
| `GATEWAY_UPSTREAM` | `http://127.0.0.1:8080` | Upstream `processd-mcp` URL. Installer derives this from `MCP_HOST` and `MCP_PORT`. |
| `GATEWAY_UPSTREAM_TOKEN` | required | Static token forwarded to `processd-mcp` as `X-Access-Token`. Installer copies `PROCESSD_TOKEN`. |
| `GATEWAY_PUBLIC_URL` | required (or `GATEWAY_PUBLIC_HOST`) | Public origin, e.g. `https://mcp.example.com` (no trailing slash). Used for OAuth metadata and `Secure` cookies. |
| `GATEWAY_STATE_DIR` | `/var/lib/processd-auth-gateway` | Persistent OAuth clients, tokens, and `cookie_secret`. |
| `GATEWAY_OWNER_CODE_FILE` | `$GATEWAY_STATE_DIR/owner_code` | Path to owner approval code. Under systemd `DynamicUser=yes`, `LoadCredential` exposes `/etc/processd-auth-gateway/owner_code` via `CREDENTIALS_DIRECTORY`. |
| `GATEWAY_OWNER_CODE` | unset | Optional env override for the owner approval code (takes precedence over file). |
| `GATEWAY_MASTER_BEARER` | unset | Optional static `Authorization: Bearer <token>` accepted directly without OAuth. |
| `GATEWAY_TRUSTED_REDIRECT_HOSTS` | empty | Comma-separated redirect hosts allowed to reuse the owner approval cookie without re-entering the code. |
| `GATEWAY_ACCESS_TTL` | `2592000` (30d) | Access token lifetime in seconds. |
| `GATEWAY_REFRESH_TTL` | `0` (no expiry) | Refresh token lifetime in seconds (`0` disables expiry). |
| `GATEWAY_REFRESH_ROTATE` | `false` | Set `1` or `true` to rotate refresh tokens on each refresh. |
| `GATEWAY_OWNER_COOKIE_TTL` | `2592000` (30d) | Owner approval cookie lifetime in seconds. |
| `GATEWAY_DCR_WINDOW` / `GATEWAY_DCR_MAX_PER_WINDOW` / `GATEWAY_DCR_MAX_CLIENTS` | `3600`s / `30` / `200` | Dynamic Client Registration rate limit and total client cap. |
| `GATEWAY_AUTH_FAIL_WINDOW` / `GATEWAY_AUTH_FAIL_MAX` | `300`s / `5` | Rate limit on failed owner code attempts. |

Edit `gateway.env` (or `owner_code`), then restart:

```bash
sudo systemctl restart processd-auth-gateway
```

Note: re-running `install` or `upgrade` regenerates `gateway.env` from the installer defaults (preserving `GATEWAY_TRUSTED_REDIRECT_HOSTS` unless overridden via `--trusted-redirect-hosts` or `PROCESSD_TRUSTED_REDIRECT_HOSTS`).

## Policy YAML

See [Sandbox policy](/config/policy) for the full schema and a worked example.
