---
title: Linux binary
description: Static musl processd-mcp and processd-auth-gateway for Linux amd64/arm64, with a systemd installer for local or public HTTPS OAuth deployments.
---

Use this when you already have a Linux server and want an MCP client to drive **that host's** terminal. No Docker.

The release binaries are **static musl** (`processd-mcp-linux-amd64` / `arm64`, plus `processd-auth-gateway-linux-amd64` / `arm64`). They do not link glibc, so they run on generic Linux. The **install script** is the systemd path (tested on Debian/Ubuntu): it writes unit files under `/etc/systemd/system` and saves deployment state under `/etc/processd-deploy/state`.

## Install (Debian / Ubuntu)

```bash
curl -fsSL https://github.com/daimon-hq/release/releases/latest/download/install-processd-kernel.sh \
  | sudo bash -s -- install
```

When `/dev/tty` is available, `install` runs an interactive prompt to pick the deployment mode and exposure method. In non-interactive shells it defaults to `--mode local`. Pin a release tag with `sudo PROCESSD_RELEASE_TAG=core-v1.0.0 bash -s -- install` if you do not want `latest`.

### Deployment modes

| Mode | What it installs | Auth |
| --- | --- | --- |
| `local` | `processd-mcp` on `127.0.0.1:8080` (`processd-mcp.service`) | Static `X-Access-Token` |
| `public` | `processd-mcp` (`127.0.0.1:8080`) + `processd-auth-gateway` (`127.0.0.1:8081`, `processd-auth-gateway.service`) + HTTPS tunnel (`tailscale` or `cloudflared`) | OAuth 2.1 + PKCE + browser owner approval code |
| `raw` | `processd-mcp` + HTTPS tunnel directly to the kernel (**not recommended**) | Static `X-Access-Token` |

`public` mode requires **systemd >= 247** (for `LoadCredential`, because `processd-auth-gateway.service` runs with `DynamicUser=yes`).

### Local mode

```bash
curl -fsSL https://github.com/daimon-hq/release/releases/latest/download/install-processd-kernel.sh \
  | sudo bash -s -- install --mode local
```

Writes `/usr/local/bin/processd-mcp`, `processd-mcp.service`, and `/etc/processd-mcp/processd-mcp.env` (`MCP_HOST=127.0.0.1`, `MCP_PORT=8080`, random `PROCESSD_TOKEN`).

```bash
sudo systemctl status processd-mcp --no-pager
curl -i http://127.0.0.1:8080/health   # 204
sudo awk -F= '/^PROCESSD_TOKEN=/{print $2}' /etc/processd-mcp/processd-mcp.env
```

### Public mode (OAuth + HTTPS tunnel)

Recommended when connecting from remote clients or hosted MCP clients over the internet.

**Tailscale Funnel** (requires `tailscale` installed, logged in via `tailscale up`, and Funnel enabled on your tailnet; auto-detects your `*.ts.net` hostname and exposes `127.0.0.1:8081` on HTTPS 443):

```bash
curl -fsSL https://github.com/daimon-hq/release/releases/latest/download/install-processd-kernel.sh \
  | sudo bash -s -- install --mode public --expose tailscale --yes
```

**Cloudflare Tunnel** (requires `cloudflared` installed in `PATH`; installs `processd-tunnel.service` running `cloudflared tunnel --no-autoupdate run`):

```bash
curl -fsSL https://github.com/daimon-hq/release/releases/latest/download/install-processd-kernel.sh \
  | sudo bash -s -- install \
      --mode public \
      --expose cloudflared \
      --public-host mcp.example.com \
      --cloudflared-token-file /path/to/tunnel.token \
      --yes
```

In the Cloudflare Zero Trust dashboard, route `mcp.example.com` to `http://127.0.0.1:8081` (or `http://127.0.0.1:8080` in `raw` mode).

Read the generated OAuth owner approval code:

```bash
sudo cat /etc/processd-auth-gateway/owner_code
curl -i http://127.0.0.1:8081/healthz   # 204
```

### Installer options

| Flag | Meaning |
| --- | --- |
| `--mode <local\|public\|raw>` | Deployment mode (default: interactive prompt, or `local` non-interactively). |
| `--expose <none\|tailscale\|cloudflared>` | Tunnel provider for `public` or `raw` mode. |
| `--public-host <host>` | Public hostname (required for `cloudflared`; auto-detected for `tailscale`). |
| `--cloudflared-token <token>` | Cloudflare Tunnel token (or set `PROCESSD_CLOUDFLARED_TOKEN`). |
| `--cloudflared-token-file <path>` | Read the Cloudflare Tunnel token from a file. |
| `--owner-code <code>` | Set the OAuth gateway approval code explicitly (default: reuse existing or generate). |
| `--trusted-redirect-hosts <csv>` | Comma-separated OAuth redirect hosts allowed to reuse the owner approval cookie (or set `PROCESSD_TRUSTED_REDIRECT_HOSTS`). |
| `--yes` | Skip confirmation prompts. |

Then [connect an MCP client](/connect).

## Other Linux

Download `processd-mcp-linux-<arch>` (and optionally `processd-auth-gateway-linux-<arch>`) plus `processd-mcp-linux-sha256.txt` from [daimon-hq/release](https://github.com/daimon-hq/release/releases/latest), verify SHA256, and run under your own supervisor (OpenRC, custom unit, or foreground process). Set `MCP_HOST`, `MCP_PORT`, and `PROCESSD_TOKEN` in the environment.

## No TLS — use Tailscale

`processd-mcp` itself speaks **plain HTTP**. The static token is a shared secret, not encryption. Do not set `MCP_HOST=0.0.0.0` and open `8080` on the public internet. Without the installer env file the binary itself defaults to `0.0.0.0` — always set `MCP_HOST`.

For private tailnet-only access (no public endpoint), keep `--mode local` and join both the server and MCP client to the same [Tailscale](https://tailscale.com/) tailnet, then either:

- Keep `MCP_HOST=127.0.0.1` and reach it with `tailscale serve` or an SSH tunnel, or
- Bind only the Tailscale IP:

```bash
TS_IP=$(tailscale ip -4)
sudo sed -i "s/^MCP_HOST=.*/MCP_HOST=${TS_IP}/" /etc/processd-mcp/processd-mcp.env
sudo systemctl restart processd-mcp
```

If you need a public HTTPS URL, use `--mode public` (OAuth gateway in front of the kernel) rather than exposing `processd-mcp` directly with `--mode raw` or an unauthenticated tunnel. Client config: [Connect](/connect).

Environment & Policy YAML: [Configuration](/config).

## Status, upgrade, and uninstall

```bash
# Check services, /health, env summary, deploy mode, and public MCP URL
curl -fsSL https://github.com/daimon-hq/release/releases/latest/download/install-processd-kernel.sh \
  | sudo bash -s -- status

# Upgrade binaries while keeping the saved mode/exposure in /etc/processd-deploy/state
curl -fsSL https://github.com/daimon-hq/release/releases/latest/download/install-processd-kernel.sh \
  | sudo bash -s -- upgrade

# Stop services, disable tunnel/Funnel, and remove binaries, configs, and state
curl -fsSL https://github.com/daimon-hq/release/releases/latest/download/install-processd-kernel.sh \
  | sudo bash -s -- uninstall
```

Pass `--yes` to `uninstall` to skip the confirmation prompt. To switch modes (for example `local` -> `public`), re-run `install` with the new flags; the script cleans up the previous gateway/tunnel configuration automatically.

Port in use:
- **`local` mode**: change `MCP_PORT` in `/etc/processd-mcp/processd-mcp.env` and run `sudo systemctl restart processd-mcp`.
- **`public` mode**: if you change `MCP_PORT`, also update `GATEWAY_UPSTREAM` in `/etc/processd-auth-gateway/gateway.env` (or re-run `upgrade`) and restart both `processd-mcp` and `processd-auth-gateway`. To change the gateway port, pass `sudo PROCESSD_GATEWAY_PORT=<port> bash -s -- install ...` (and pass the same `PROCESSD_GATEWAY_PORT` on `upgrade`).
- **`raw` mode**: change `MCP_PORT` in `/etc/processd-mcp/processd-mcp.env` and re-run `install` (or update your tunnel target) so the tunnel points to the new port.

Logs:

```bash
journalctl -u processd-mcp -n 200 --no-pager
journalctl -u processd-auth-gateway -n 200 --no-pager
journalctl -u processd-tunnel -n 200 --no-pager
```
