# GreenLight Dash Server

> Self-hosting package for GreenLight Dash Server: the Compose file, environment template and docs.
> The application image is published at `ghcr.io/wpsoul/greenlight-dash`; this repository carries no application source.

The self-hosted web app: your boards, media and video editor on your own Linux server,
opened from a browser, with AI agents working in the same workspace through the API.
One owner per installation. Data never leaves your server unless you configure a
provider.

## Quickstart (Docker Compose, ~5 minutes)

Requirements: a Linux host with Docker Compose, 2 vCPU / 4 GB (4 vCPU / 8 GB for
server-side rendering), a hostname with TLS in front (Caddy, Traefik, or your
platform's proxy).

```bash
mkdir greenlight && cd greenlight
curl -fsSLO https://raw.githubusercontent.com/wpsoul/greenlight-dash-web/main/docker-compose.yml
curl -fsSL  https://raw.githubusercontent.com/wpsoul/greenlight-dash-web/main/env.example -o .env
# 1. pin the image and set GL_INSTANCE_URL in .env
#    (GL_PREVIEW_ORIGIN too — a second hostname on the same container)
# 2. owner password: put it in .env as GL_AUTH_PASSWORD (8+ characters). The server
#    hashes it on first boot into /data/secrets; changing the variable and restarting
#    changes the password. Prefer not to keep it in .env? Paste a hash instead:
docker run --rm -i ghcr.io/wpsoul/greenlight-dash:<version> hash-password   # → GL_AUTH_PASSWORD_HASH
# 3. start
docker compose up -d
```

One click instead: the **Railway template** deploys this image with a volume and the
Railway-specific variables pre-filled (see [docs/hosting/railway.md](docs/hosting/railway.md)).

Put TLS in front of `127.0.0.1:8080`. Caddyfile:

```
boards.example.com, preview.boards.example.com {
    reverse_proxy 127.0.0.1:8080
}
```

`preview.boards.example.com` is a second hostname for the same container: HTML
cards are shown from it so a card's script can never act as you (it runs with no
session, on an opaque origin). Without `GL_PREVIEW_ORIGIN` the server still works
and `Settings ▸ Server` reports preview isolation as off.

## Hosting

See [docs/hosting](docs/hosting/README.md): a Linux VPS with Docker + Caddy is recommended;
Coolify/Dokploy, Railway, Fly.io and Render are prepared; Vercel, Netlify and Cloudflare
Workers/Pages cannot run a persistent server with a disk.

## The image

`ghcr.io/wpsoul/greenlight-dash:<version>` (~4.3 GB — Chromium, its browser dependencies
and ffmpeg are most of it). It runs the whole app: boards, media, HTML cards, the video
editor, the agent API, AI providers with your keys, and server-side rendering — stills,
previews and final videos for agents.

It is built for **linux/amd64** — the architecture nearly every VPS and managed host
runs. There is no arm64 build, so Graviton/Ampere instances and Apple Silicon machines
cannot run it without emulation.

Rendering needs Chromium, ffmpeg and free disk; `GET /api/ready` reports each of them,
and Settings ▸ Server shows the result. Routes that reach the host's filesystem or launch
local applications do not exist on a server at all; the only shell is the browser
terminal (see Agents below).

Rendering works on a CPU-only server (open-source Chromium, frames encoded by
ffmpeg). Expect minutes, not seconds, for effect-heavy 1080p on a small VPS.

## Agents

- **The browser terminal** is on by default (`backend/web_terminal.py`; `GL_WEB_TERMINAL=0`
  turns it off). **GLAI** (board) and **GLEA** (video editor / mockups) in the header run
  Claude Code, Codex or Antigravity (`agy`) in a terminal on the server; you sign in there to your own
  subscription, and the login stays in the CLI's own files under `GL_AGENT_HOME`. Each
  shell runs as an unprivileged user with a minimal environment and its own board API
  token, and only the owner's browser session can open one.
- **External agents** run on your own computer: pick **Connect External Agent** in the
  same menu (with the terminal off, the menu lists Claude Code, Codex, Antigravity CLI or
  OpenCode directly). The connection modal
  mints an API token (owner password), downloads the bundled `greenlight-dash` skill
  and shows one copyable block to run on your own computer —
  `export GREENLIGHT_API_BASE_URL=…`, `export GREENLIGHT_API_TOKEN=glt_…`, the skill
  download (`GET /api/agent-skills/greenlight-dash.zip`) and the launch command. Any
  HTTP client works the same way: `Authorization: Bearer <token>` on every request to
  `https://boards.example.com/api/…`. Tokens are listed and revoked in
  `Settings ▸ API Keys ▸ Server`. Long operations are jobs: `GET /api/jobs?active=true`,
  `DELETE /api/jobs/{id}`, `POST /api/jobs/download`.
- **A token for one board** is for work you hand to an agent you do not fully trust with
  everything, e.g. one customer order per board: it reaches that board's cards, media,
  video projects, renders and jobs, and nothing else (other boards, the board list,
  sharing, posting, schedules, settings answer `403` with `"code": "board_scope"`). It
  lives 24 hours by default (at most 30 days) and dies with its board. Make one in
  `Settings ▸ API Keys ▸ Server` (pick the board), on the host with
  `web_entry.py tokens issue <name> --board <board_id> [--hours N] [--spend]`, or from a
  whole-server token that may run agents: `POST /api/auth/tokens`
  `{"name", "board_id", "can_spend", "expires_in_hours"}` (`tokens issue <name> --agents`
  makes such a token on the host); the token that made it revokes it with
  `DELETE /api/auth/tokens/{id}`. `can_spend` lets it run paid
  AI (generation, transcription, GreenLight Cloud renders). A server render started with
  it reads that board only, so a page inside the project cannot read other boards either.

## Security model

- Owner password (scrypt), HttpOnly session cookie bound to the instance hostname,
  CSRF header on writes, bearer tokens for agents (whole-server or one board), login
  rate limit.
- Default-deny route policy: desktop-only routes (host paths, native apps, the desktop
  terminal, Telegram, sounds) do not exist on a server. The browser terminal is the
  server's own (owner session only, `GL_WEB_TERMINAL=0` turns it off).
- Outbound policy at connect time: private, loopback, link-local and metadata
  addresses are refused for every fetch and for yt-dlp/curl through an internal
  egress proxy. `GL_OUTBOUND_ALLOW_HOSTS` allow-lists internal providers.
- Chromium runs with `--no-sandbox` inside the container (Docker's seccomp blocks its
  user-namespace sandbox); the container itself is non-root with
  `no-new-privileges`.

## Backup, restore, upgrade

- Online backup: header ▸ Update ▸ **Back up now** (owner session), or
  `POST /api/admin/backup` (`?background=1` answers 202 and reports on
  `GET /api/admin/backup/status`). Writes pause while the SQLite backup API snapshots the
  DB and the durable directories are archived to `/data/backups/…tar.gz`; it answers 507
  when the volume can't hold the archive. Download via `GET /api/admin/backups/<name>`,
  free the space with `DELETE /api/admin/backups/<name>`.
- Offline: stop the container, `docker compose run --rm greenlight backup /data/backups/manual.tar.gz`.
- Restore into an EMPTY volume: `docker compose run --rm greenlight restore /data/backups/<file>.tar.gz`
  (mount the archive inside `/data` first). Restore never overwrites a live root.
- Upgrade: change the image tag, `docker compose pull && docker compose up -d`. The header's
  **Update** dialog shows the steps for the platform the server detects (Railway, Render,
  Fly, otherwise Compose) and a prompt to hand to an AI agent. On Railway it updates in one
  click with a project token the owner pastes once (`secrets/railway_token`); Railway's own
  Auto Updates (Service ▸ Settings ▸ Source) work too.
- Automatic snapshot: the first boot of a newer release saves the database, `secrets/`,
  `instance_id` and every board's `.database/board.json` (not media, which no release
  rewrites) to `/data/backups/greenlight-preupgrade-<from>-to-<to>-<time>.tar.gz` before it
  migrates anything; the newest three are kept. Put one back with the server stopped:
  `docker compose run --rm greenlight restore-db /data/backups/greenlight-preupgrade-….tar.gz`
  (the files it replaces go to `/data/backups/replaced-<time>/`).
- Rolling back: a data root records the oldest release that can open it (`DATA_COMPAT_FLOOR`
  in `backend/ops.py`, currently 11.0.0), so setting an older tag at or above it just works.
  Older than that, the server refuses to start; restore the snapshot or a backup.
- Health: `GET /health` (public), `GET /api/ready` (authenticated diagnostics).
  Uploads, downloads, renders and tasks return 507 below `GL_MIN_FREE_BYTES` (1 GiB).

## Licence

The same licence and the same gates as the desktop app: free by default, and the
features that are PRO on the desktop (AI Shorts, PRO effects and templates, Telegram,
the GLAI/GLEA agents) are PRO here. Server rendering is not
gated. Activate in the app (header ▸ Account ▸ "Already have a License Key?": key +
email, owner session) — the key is stored under `/data/secrets` — or set `GL_LICENSE_KEY`
(and `GL_LICENSE_EMAIL`) on the server, which then manages it. Either way it is validated
against greenlightdash.pro at activation and daily, with a 7-day offline grace. One
activation per domain: the instance id derives from the hostname, so a redeploy on the
same domain reuses its activation.

## Troubleshooting

- `docker compose logs -f greenlight` shows startup; `/data/logs/server.log` the app log.
- "refusing to start": a required variable is missing; the message names it.
- Renders fail on a CPU host: check `/api/ready` → `chromium`; mount a 1 GB `shm_size`.
- Behind Cloudflare/other proxies set `GL_TRUSTED_PROXIES` to the proxy's network so
  rate limits see real client addresses. Only list networks that cannot be reached
  directly: `X-Forwarded-For` from a trusted peer is taken at face value. Failed logins
  are also capped per peer and per instance, so a rotating header buys nothing.
- Changing the owner password (`GL_AUTH_PASSWORD`/`GL_AUTH_PASSWORD_HASH`) and restarting
  signs every browser session out; agent tokens are unaffected and revoked separately.
