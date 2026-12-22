# homelab

Personal services I build and self-host on my own hardware, run with Docker Compose and reached privately over Tailscale.

It runs today on a Windows laptop (WSL2 + Docker Desktop). It's designed so that moving to a dedicated mini-PC means changing one line of config and copying one data folder.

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
    manga[("manga/")]
    astro[("astro/")]

    user -- HTTPS --> ts
    subgraph host ["Host (Docker Compose)"]
        ts -- "127.0.0.1:8000" --> reader
        ts -- "127.0.0.1:8001" --> fileshare
        reader -. "read-only" .-> manga
        fileshare -. "read-write" .-> astro
    end
```

- **No router ports are opened.** Containers publish only on `127.0.0.1`, so Tailscale is the only way in.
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
| Data on a separate drive from the OS virtual disk | Measured: the WSL virtual disk is 5× faster but lives on the system drive and never shrinks. Large media files are fine at 77 MB/s. |

## Running it

Expects the app repos next to this one:
```
project/reader/      git clone https://github.com/MinhDung1604/reader
project/fileshare/   git clone https://github.com/MinhDung1604/FileSharer fileshare
homelab/             this repo
```

```bash
cp .env.example .env          # set DATA_DIR, e.g. /srv/homelab-data
docker compose up -d --build
docker compose ps             # fileshare should show (healthy)
docker compose logs -f
```

`DATA_DIR` must contain `manga/` and `astro/`.

## Roadmap

- [x] Containerize both services with Compose; read-only and read-write mounts
- [x] Atomic uploads, fail-fast config, health check
- [ ] Tailscale: Funnel + password for reader, Serve (tailnet-only) for fileshare
- [ ] Restore drill: prove data survives `docker compose down` and a full rebuild
- [ ] Uptime monitoring, to publish real availability numbers
- [ ] Automated, verified off-machine backups
- [ ] Build images straight from the app repos' GitHub URLs, so a new machine needs only this repo
- [ ] Move to a dedicated mini-PC
