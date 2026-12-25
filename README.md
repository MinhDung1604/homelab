# homelab

Personal services I build and self-host on my own hardware, run with Docker Compose and reached privately over Tailscale.

It runs on **supernova**, a Debian 13 desktop PC at home.

## Services

All four are reached over HTTPS through [Tailscale Serve](https://tailscale.com/kb/1312/serve), from devices on my Tailscale network only. Nothing is public.

| Service | What it does | Tailnet port → local port | Data |
|---|---|---|---|
| [reader](https://github.com/MinhDung1604/reader) | Web reader for my CBZ/PDF comic library (FastAPI) | 443 → 8000 | Library, mounted **read-only** |
| [fileshare](https://github.com/MinhDung1604/FileSharer) | Upload endpoint for an iOS Shortcut that sends astrophotography from my phone (FastAPI) | 8443 → 8001 | Photos, mounted **read-write** |
| [homepage](https://gethomepage.dev) | Dashboard linking to the other services | 3000 → 3000 | Config, kept in this repo |
| [Jellyfin](https://jellyfin.org) | Media server | 10000 → 8096 | Movies, mounted **read-only** |

## Architecture

```mermaid
flowchart LR
    user(["Phone / browser<br/>on my tailnet"])

    subgraph host ["supernova: Debian 13"]
        ts["Tailscale Serve<br/>(HTTPS ends here)"]
        subgraph compose ["Docker Compose"]
            reader["reader"]
            fileshare["fileshare"]
            homepage["homepage"]
            jellyfin["jellyfin"]
        end
        manga[("manga/")]
        astro[("astro/")]
        movies[("movies/")]
    end

    user -- "HTTPS" --> ts
    ts -- "127.0.0.1:8000" --> reader
    ts -- "127.0.0.1:8001" --> fileshare
    ts -- "127.0.0.1:3000" --> homepage
    ts -- "127.0.0.1:8096" --> jellyfin
    reader -. "read-only" .-> manga
    fileshare -. "read-write" .-> astro
    jellyfin -. "read-only" .-> movies
```

- **No router ports are opened.** Every service is published only on `127.0.0.1`; Tailscale Serve is the way in from other devices, and it handles the HTTPS certificates.
- **Code and data are separate.** Images contain only code and dependencies. Libraries and uploads live under one host folder (`DATA_DIR`), and each container mounts only its own subfolder:

```
DATA_DIR/
├── manga/   → reader     (/library, read-only)
├── astro/   → fileshare  (/data/astro, read-write)
└── movies/  → jellyfin   (/media/movies, read-only)
```

## Design decisions

- **Services are only reachable through Tailscale.** Each one listens on `127.0.0.1` on the server, so I don't open any router ports.
- **A container only gets the folder it needs.** If an app only reads, like the comic reader, its folder is mounted read-only.
- **Apps don't run as root.** If one has a bug or gets broken into, it can only do what a normal user can.
- **A broken upload shouldn't leave a broken photo.** fileshare writes to a temporary file and renames it once it's complete. A duplicate name gets a number instead of replacing the old photo.
- **If a setting is wrong, it fails at startup** instead of losing photos later.
- **Code and data are kept apart.** Moving from my laptop to this server took one changed line and a copy of the data folder.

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
sudo mkdir -p /srv/homelab-data/{manga,astro,movies}
sudo chown -R 1000:1000 /srv/homelab-data
```
If you skip this, Docker creates the folders owned by root, and fileshare reports `unhealthy` because it can't write.

**3. Config and start**
```bash
cd ~/dev/homelab
cp .env.example .env                         # then fill in all three values
mkdir -p jellyfin/{config,cache}             # create these yourself, so root doesn't own them
docker compose up -d --build
docker compose ps                            # fileshare: (healthy)
docker compose logs -f
```

**4. Serve to your tailnet** (HTTPS certificates and MagicDNS must be enabled in the Tailscale admin console)
```bash
sudo tailscale serve --bg 8000                    # reader
sudo tailscale serve --bg --https=3000 3000       # homepage
sudo tailscale serve --bg --https=8443 8001       # fileshare
sudo tailscale serve --bg --https=10000 8096      # jellyfin
tailscale serve status                            # every entry: (tailnet only)
```
`restart: unless-stopped`, Docker enabled at boot (`systemctl enable docker`) and `serve --bg` are meant to bring everything back after a reboot.

**Moving to another machine:** do steps 1–4, copy the data with `rsync -rt --info=progress2 <old>:/srv/homelab-data/ /srv/homelab-data/`, verify it with `--dry-run --checksum`, and start.

## Roadmap

- [x] Containerize reader and fileshare with Compose; read-only and read-write mounts
- [x] Atomic uploads, fail-fast config, health check
- [x] Move from a WSL2 laptop to a dedicated home server (supernova, a desktop PC)
- [x] Add homepage and Jellyfin as services
- [x] Serve every service over HTTPS to my tailnet
- [ ] Password for reader, then Tailscale Funnel so friends can read without installing Tailscale
- [ ] Reboot test and restore drill: prove everything comes back and data survives a full rebuild
- [ ] Uptime monitoring, to publish real availability numbers
- [ ] Automated, verified off-machine backups
- [ ] Build images straight from the app repos' GitHub URLs, so a new machine needs only this repo
