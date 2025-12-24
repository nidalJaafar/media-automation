# Media Server Stack

Docker/Podman Compose setup for Prowlarr, Sonarr, Radarr, Bazarr, qBittorrent,
Jellyfin, Jellyseerr, and FlareSolverr.

## Requirements

- Podman + podman-compose, or Docker + docker compose
- A local media directory (default: `./media`)

## Quick Start

1) Copy the example env file:

```bash
cp .env.example .env
```

2) (Optional) Adjust ports, media root, and image tags in `.env`.

3) Start the stack:

```bash
podman-compose up -d
# or
docker compose up -d
```

## Volumes

The stack expects these folders under `MEDIA_ROOT` (default: `./media`):

- `config/` (all app configs)
- `movies/`
- `tv/`
- `downloads/`

## Rootless Podman Permissions

If Radarr/Sonarr cannot write to `/movies` or `/tv`, fix ownership inside the
user namespace:

```bash
podman unshare chown -R 1000:1000 ./media/movies ./media/tv ./media/downloads ./media/config
```

If that does not work, check your UID map and chown to the mapped host UID:

```bash
podman unshare cat /proc/self/uid_map
sudo chown -R <mapped_uid>:<mapped_uid> ./media/movies ./media/tv ./media/downloads ./media/config
```

## Access URLs (defaults)

- Prowlarr: `http://localhost:${PROWLARR_PORT}`
- Sonarr: `http://localhost:${SONARR_PORT}`
- Radarr: `http://localhost:${RADARR_PORT}`
- Bazarr: `http://localhost:${BAZARR_PORT}`
- qBittorrent: `http://localhost:${QBITTORRENT_WEBUI_PORT}`
- Jellyfin: `http://localhost:${JELLYFIN_PORT}`
- Jellyseerr: `http://localhost:${JELLYSEERR_PORT}`

## Prowlarr + FlareSolverr

If an indexer is blocked by Cloudflare, add FlareSolverr in Prowlarr:

- URL: `http://flaresolverr:8191`

## Service Wiring

- Prowlarr → Radarr/Sonarr: add Radarr/Sonarr under Prowlarr Settings → Apps.
- Radarr/Sonarr → qBittorrent: add qBittorrent under Download Clients.
- Jellyseerr → Radarr/Sonarr/Jellyfin: configure in Jellyseerr Settings.

## Notes

- Image versions are pinned in `.env`.
