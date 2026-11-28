# Homelab

Docker media stack running on the Ubuntu mini PC, deployed via Coolify.

## The mini PC (where this stack runs)

- Hostname `aaron-MINI-S`, Ubuntu 24.04 LTS, x86_64, 16GB RAM
- LAN IP: `192.168.1.206` · Public: `aarondawg.duckdns.org` (dynamic DNS via duckdns container)
- Registered in Coolify as server **"homelab"** (uuid `t0kgk4sokowcwo0cc80gscw8`)

## Remote access

```bash
ssh minipc          # Host alias in ~/.ssh/config → root@192.168.1.206, key ~/.ssh/id_ed25519
```

- The mini PC is the Ubuntu box. It is a different machine from the Mac mini. Passwordless SSH is set up per client Mac: the Mac mini (key installed 2026-08-08) and the MacBook Pro `Aarons-MacBook-Pro-3` (`~/.ssh/id_ed25519`, key generated 2026-11-28). A Mac without its own key, or without the `minipc` entry in `~/.ssh/config`, gets "Permission denied (publickey,password)". Non-root user on the box is `aaron` (uid 1000).
- Containers are deployed by Coolify, so runtime names are suffixed (e.g. `swag-zo4gsgss4oc00sgc0wc0ckww-...`). Find them with `docker ps -qf name=swag`.
- Interactive password prompts don't work in Claude's shell (no TTY) — anything like `ssh-copy-id` must be run by the user in a real terminal.

## Deployment

- `compose.yaml` (the media stack) is Coolify app `zo4gsgss4oc00sgc0wc0ckww`, deployed from `abroberts14/homelab@main`. `minecraft-compose.yaml` is app `n4okwg40g4800s0gswogkckw`.
- Workflow: edit compose → commit → push to `main` → Coolify deploys. Env vars (`TZ`, `PUID`, `PGID`, `DUCKDNSTOKEN`, VPN keys, etc.) live in Coolify, not in the repo — `docker compose config` locally warns about unset vars; that's expected.
- Coolify MCP tools are available in Claude for deploys, logs, and env vars.
- **sshd limits matter for deploys:** Coolify Cloud opens ~20+ parallel SSH connections during a deploy. The minipc's sshd is configured with `MaxSessions 100` (in `/etc/ssh/sshd_config.d/99-coolify-limits.conf`) and `MaxStartups 100:30:200` (in the main `sshd_config` — note `MaxStartups` in a drop-in does NOT override the main config's value, unlike most sshd directives). If deploys fail with exit 255 / "Session open refused by peer", check these first.

## Compose conventions (media stack)

- **Everything routes through gluetun (VPN).** Services use `network_mode: "service:gluetun"` + `depends_on: gluetun`. Because they share gluetun's network namespace, all inter-service traffic is `127.0.0.1:<port>`.
- **Ports are published on gluetun**, not on individual services. Adding a service = add its port to gluetun's `ports:` list with a `# comment`.
- **Exceptions:** plex and channels-dvr use `network_mode: host` (no VPN); duckdns just needs outbound.
- **Config volumes:** `/docker/appdata/<service>:/config` (or the image's config path, e.g. agregarr uses `/app/config`).
- **Data mounts:** media library on the Unraid SMB share `/mnt/network_share/data` (mounted wide-open 0777); torrents at `/data/torrents`; sabnzbd completes at `/data/sabnzbd_downloads/complete`; book ingest/downloads under `/data`.
- **Env style:** linuxserver images get bare `- PUID`, `- PGID`, `- TZ` passthrough (values from Coolify, 1000:1000). Non-linuxserver images (pulsarr, agregarr) typically just `- TZ`.
- **watchtower** auto-updates everything daily at 04:00 through the VPN; opt out with label `com.centurylinklabs.watchtower.enable=false` (gluetun and swag are opted out).

## Exposing a service at <name>.aarondawg.duckdns.org (SWAG)

SWAG holds a **wildcard** zerossl cert for `*.aarondawg.duckdns.org` (DNS validation via duckdns), so new subdomains need no cert work — only a proxy conf:

1. On the minipc: copy the pattern from an existing conf in `/docker/appdata/swag/nginx/proxy-confs/` (e.g. `pulsarr.subdomain.conf`) to `<name>.subdomain.conf`.
2. Set `server_name <name>.*;`, `set $upstream_app 127.0.0.1;` (shared gluetun namespace) and `set $upstream_port <port>;`.
3. `chown 1000:1000` the file. `SWAG_AUTORELOAD=true`, so nginx picks it up automatically — no restart. Verify with `docker exec $(docker ps -qf name=swag) nginx -t`.
4. Add the service to swag's `depends_on` in compose.

These proxy confs live only on the minipc, not in this repo.
