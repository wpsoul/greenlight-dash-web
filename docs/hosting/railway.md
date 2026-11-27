# Railway (verified 2026-09-13)

Railway runs the image well; the one rule is that its filesystem is **ephemeral**:
without a Volume every redeploy wipes your boards.

## One click: the template

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/greenlight-dash?utm_medium=integration&utm_source=button&utm_campaign=greenlight-dash)

New to Railway? [Sign up through our link](https://railway.com?referralCode=mk5vhT) and get $20 in credits.

The marketplace overview (README) is [railway-template-overview.md](railway-template-overview.md).

The published template deploys `ghcr.io/wpsoul/greenlight-dash:latest` with a 5 GB Volume at
`/data`, the health check, and every Railway-specific variable below already set. It asks
for one thing: **`GL_AUTH_PASSWORD`**, the owner password (8+ characters), which the server
hashes into `/data/secrets` on first boot — change the variable and redeploy to change the
password. The variable is readable by everyone with access to the Railway project (as any
database password in a Railway template is); the server drops it from its own environment as
soon as it has hashed it, so nothing it launches inherits it. Prefer `GL_AUTH_PASSWORD_HASH`
where you administer the machine yourself. `GL_INSTANCE_URL` is pre-filled from the service's public domain
(`https://${{RAILWAY_PUBLIC_DOMAIN}}`); replace it if you attach your own domain.
After the deploy: enlarge the Volume before uploading real media, optionally add a second
domain and set `GL_PREVIEW_ORIGIN` to it, then sign in and create an agent token for the
desktop (Settings ▸ Server ▸ Agent tokens). The desktop app's **Web version ▸ Host your own**
tab walks through it: the sign-up link, the Deploy button, then the address and token, pasted
right there to connect the desktop.

## By hand

1. New project → **Deploy a Docker image** → `ghcr.io/wpsoul/greenlight-dash:<version>`.
2. Service → **Volumes** → add a volume mounted at `/data`. Railway's default volume is
   5 GB; enlarge it before uploading real media.
3. Service → **Variables**: everything from `env.example` except `GREENLIGHT_IMAGE`.
   Railway injects `PORT`; the image reads it. Set `GL_INSTANCE_URL` to the service's
   public HTTPS domain (`https://<service>.up.railway.app` or your custom domain), and
   `GL_PREVIEW_ORIGIN` to a second domain attached to the same service — Railway allows
   several domains per service; without it HTML preview isolation is reported as off.
   `GL_TRUSTED_PROXIES` is not needed: on Railway the server accepts `X-Forwarded-For` from a
   peer on the platform's private network (10/8, 172.16/12, 192.168/16, 100.64/10, fc00::/7),
   which is how the edge proxy reaches the container. A connection from any other address keeps
   its own — a forwarded header is a claim, and the login rate limit keys on it. Set the variable
   to your ingress's network to override, or to `*` to accept the header from any peer.
   `GL_CHROMIUM_NO_SANDBOX=1` is the
   image default (Railway blocks Chromium's user-namespace sandbox).
   For the owner password use `GL_AUTH_PASSWORD` (plain, hashed on first boot) unless you
   prefer to paste a `GL_AUTH_PASSWORD_HASH`.
4. Volumes are mounted owned by root while the image runs as uid 1000. Set the variable
   `RAILWAY_RUN_UID=0` (Railway's documented workaround) so `/data` is writable.
5. Health check path: `/health`. Memory: 4 GB is enough for browsing and short renders;
   pick 8 GB for effect-heavy 1080p renders.
6. Chromium inside Railway has no `/dev/shm` control; the launcher already passes
   `--disable-dev-shm-usage`.

A typical deploy builds and starts in 2–3 minutes; renders take a few seconds for a
short clip on the shared CPU.

Building from a Dockerfile instead of the image (only meaningful with the private source
repository): Railway ignores the Dockerfile unless the service variable
`RAILWAY_DOCKERFILE_PATH` points at it, and it rejects any `VOLUME` instruction.

`railway.toml` in this repository carries the health check and restart policy for
template-based deploys.

## Updating

When a newer image is published, the header shows **Update**. Two ways, pick one:

- **From the panel, one click.** The dialog asks once for a Railway token: open the
  project's Settings ▸ Tokens (the dialog links straight to it), create a token for the
  environment the service runs in, paste it. The server checks it against this service
  (Railway injects `RAILWAY_PROJECT_ID`, `RAILWAY_ENVIRONMENT_ID`, `RAILWAY_SERVICE_ID`),
  keeps it in `/data/secrets/railway_token` and never shows it again. **Update to <version>**
  then sets the service's image to `ghcr.io/wpsoul/greenlight-dash:<version>`
  (`serviceInstanceUpdate`) and deploys it (`serviceInstanceDeployV2`); the dialog follows
  the deployment and offers a reload when the new version answers. An account or workspace
  token works too, but reaches every project it can see; the project token is the narrow one.
  A service that runs anything other than that image (a build from source, a mirror) is
  left alone.
- **Let Railway do it.** Service ▸ Settings ▸ Source ▸ **Configure Auto Updates**: Railway
  watches the tag (`:latest` included) and redeploys in a maintenance window you choose;
  on the Pro plan it also backs up the volume first.

Either way the server snapshots its database before the new version first starts, and
setting the previous tag again rolls back (see the Docker README, "Backup, restore, upgrade").
