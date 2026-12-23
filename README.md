# homelab

Personal services I build and self-host on my own hardware, run with Docker Compose and reached privately over Tailscale.

It runs on **supernova**, a Debian 13 desktop PC at home. It started on a Windows laptop (WSL2 + Docker Desktop). Moving it to the desktop took one changed config line and one copied data folder, because code and data are kept apart.

## Services

| Service | What it does | Exposure | Data |
|---|---|---|---|
| [reader](https://github.com/MinhDung1604/reader) | Web reader for my CBZ/PDF comic library (FastAPI) | Public over HTTPS, password-protected *(in progress)* | Library, mounted **read-only** |
| [fileshare](https://github.com/MinhDung1604/FileSharer) | Upload endpoint for an iOS Shortcut that sends astrophotography from my phone (FastAPI) | Private: my Tailscale network only *(in progress)* | Photos, mounted **read-write** |

## Architecture

```mermaid
flowchart LR
    user(["Phone / browser"])
    ts["Tailscale"]
    reader["reader"]
    fileshare["fileshare"]
    homepage["homepage"]
    manga[("manga/")]
    astro[("astro/")]
    hpconf[("homepage/config<br/>(in this repo)")]

    user -- HTTPS --> ts
    subgraph host ["supernova: Debian 13, Docker Compose"]
        ts -- "127.0.0.1:8000" --> reader
        ts -- "127.0.0.1:8001" --> fileshare
        ts -- "Tailscale IP :3000" --> homepage
        reader -. "read-only" .-> manga
        fileshare -. "read-write" .-> astro
        homepage -. "config" .-> hpconf
    end
```

- **No router ports are opened.** reader and fileshare publish only on `127.0.0.1`; homepage binds to the Tailscale IP. Either way, only Tailscale can reach them.
- **Code and data are separate.** Images contain only code and dependencies. All data lives under one host folder (`DATA_DIR`), with one subfolder per service. Each container mounts only its own subfolder:

```
DATA_DIR/
├── manga/   → reader     (/library, read-only)
└── astro/   → fileshare  (/data/astro, read-write)
```

## Design decisions

| Decision | Why |
|---|---|
| Bind mounts scoped to one folder per service; `:ro` where the service only reads | A bug can only reach the folder it was given. `:ro` is enforced by the mount, even for root, unlike file permissions. |
| Containers run as a non-root user | Root ignores file permissions |
| Ports bound to `127.0.0.1`, not `0.0.0.0` | Not reachable from the local network, only through Tailscale |
| Config through environment variables (`DATA_DIR`, `MANGA_DIR`, `ASTRO_DIR`) | The same image runs anywhere; the host supplies the paths |
| Fail fast on bad config | A missing `DATA_DIR` stops Compose, and a missing upload folder stops fileshare at startup, so files never get silently written into a disposable container layer |
| Atomic uploads (temp file + rename on the same filesystem) | A dropped upload never leaves a half-written photo under a real name |
| Uploads never overwrite (`M42.jpg` → `M42-1.jpg`) | Two photos with the same name both survive |
| Health check on fileshare (`/health` checks the data folder is writable) | `docker compose ps` shows whether it can actually save, not just whether it's running |
| Data folder created and `chown`ed to the container user before first start | Docker creates a missing bind-mount folder owned by root, and the non-root app then couldn't write to it |
| Off-the-shelf images run as non-root via `PUID`/`PGID` | homepage's startup script switches from root to uid 1000 before starting the app |

## Setting up a machine

Tested on Debian 13. Needs Docker Engine with the Compose plugin, git and rsync.

**1. Code:** the app repos sit next to this one.
```bash
mkdir -p ~/dev/project && cd ~/dev
git clone https://github.com/MinhDung1604/reader      project/reader
git clone https://github.com/MinhDung1604/FileSharer project/fileshare
git clone https://github.com/MinhDung1604/homelab     homelab
```

**2. Data:** create the folder yourself and give it to uid 1000 (the containers' user).
```bash
sudo mkdir -p /srv/homelab-data/{manga,astro}
sudo chown -R 1000:1000 /srv/homelab-data
```
If you skip this, Docker creates the folders owned by root, and fileshare reports `unhealthy` because it can't write.

**3. Config and start**
```bash
cd ~/dev/homelab
echo 'DATA_DIR=/srv/homelab-data' > .env     # see .env.example
docker compose up -d --build
docker compose ps                            # fileshare: (healthy)
docker compose logs -f
```
`restart: unless-stopped` plus Docker enabled at boot (`systemctl enable docker`) brings both services back after a reboot.

**Moving to another machine:** do steps 1–3, copy the data with `rsync -rt --info=progress2 <old>:/srv/homelab-data/ /srv/homelab-data/`, verify it with `--dry-run --checksum`, and start.

## Roadmap

- [x] Containerize both services with Compose; read-only and read-write mounts
- [x] Atomic uploads, fail-fast config, health check
- [ ] Tailscale: Funnel + password for reader, Serve (tailnet-only) for fileshare
- [ ] Restore drill: prove data survives `docker compose down` and a full rebuild
- [ ] Uptime monitoring, to publish real availability numbers
- [x] Add the homepage dashboard as a service in this repo
- [ ] Automated, verified off-machine backups
- [ ] Build images straight from the app repos' GitHub URLs, so a new machine needs only this repo
- [x] Move from a WSL2 laptop to a dedicated home server (supernova, a desktop PC)
