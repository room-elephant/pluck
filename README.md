```
██████╗ ██╗     ██╗   ██╗ ██████╗██╗  ██╗
██╔══██╗██║     ██║   ██║██╔════╝██║ ██╔╝
██████╔╝██║     ██║   ██║██║     █████╔╝
██╔═══╝ ██║     ██║   ██║██║     ██╔═██╗
██║     ███████╗╚██████╔╝╚██████╗██║  ██╗
╚═╝     ╚══════╝ ╚═════╝  ╚═════╝╚═╝  ╚═╝
```

> **Lightweight, label-based torrent media sorter.**

> Pluck watches Transmission for completed downloads and places them in the right folder, based on their label. The originals stay where they are and keep seeding.

For a short overview, see the [Pluck page](https://roomelephant.com/projects/pluck/) on roomelephant.com.

[![Release](https://img.shields.io/github/v/release/room-elephant/pluck)](https://github.com/room-elephant/pluck/releases) [![Docker pulls](https://haul.roomelephant.com/pluck.svg)](https://roomelephant.com/projects/pluck/) [![GitHub Container Registry](https://img.shields.io/badge/ghcr.io-pluck-2496ED?logo=github)](https://github.com/room-elephant/pluck/pkgs/container/pluck) [![License](https://img.shields.io/github/license/room-elephant/pluck)](https://github.com/room-elephant/pluck/blob/main/LICENSE) [![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=room-elephant_pluck&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=room-elephant_pluck)

---

## Why pluck?

If you self-host a media server (Jellyfin, Plex, Audiobookshelf, Calibre-web) alongside Transmission, you need a way to route completed downloads to the right library folder. The \*arr stack is powerful — but overkill if you just need **"label X → folder Y"**.

That's what pluck does. Nothing more, nothing less.

```
Like Sonarr's import, but without the rest of Sonarr.
```

---

## Quick Start

### 1. Create a rules file

Create a `config` folder with a `rules.conf` file in it. Each line maps a torrent label to a destination folder: `label:destination`.

```ini
# config/rules.conf
audiobook:/data/media/audiobooks
ebook:/data/media/ebooks
music:/data/media/music
movie:/data/media/movies
tv:/data/media/tv
```

> Labels are matched **case-insensitively**. `Audiobook`, `AUDIOBOOK`, and `audiobook` all match the same rule.

### 2. Run with Docker Compose

```yaml
services:
  pluck:
    image: roomelephant/pluck:latest
    restart: unless-stopped
    environment:
      - PLUCK_CLIENT=transmission
      - PLUCK_CLIENT_URL=http://transmission:9091
      - PLUCK_MODE=hardlink
      - PLUCK_WATCH_DIR=/data/downloads/complete
    volumes:
      # Holds rules.conf and the record of what was already placed
      - ./config:/config
      # Mount the common parent as a single volume (required for hardlink mode)
      - /data:/data
```

> Available on [Docker Hub](https://hub.docker.com/r/roomelephant/pluck) (`roomelephant/pluck`) 
> and [GHCR](https://github.com/room-elephant/pluck/pkgs/container/pluck) (`ghcr.io/room-elephant/pluck`).

### 3. Label your torrents

Add labels in Transmission. When a download completes, pluck picks it up and places it in the matching directory.

Torrents with **multiple labels** are processed per label — each label gets its own placement.

---

## How It Works

```
┌─────────────────┐   3. Read Label    ┌─────────┐   5. Place File    ┌──────────────────────┐
│  Torrent Client │◀───────────────────│         │───────────────────▶│ /media/audiobooks/   │
│    (labels)     │                    │  pluck  │                    │ /media/ebooks/       │
└─────────────────┘   2. File added    │         │                    │ /media/music/        │
         │          ┌─────────────────▶│         │                    └──────────────────────┘
         │          │                  └─────────┘
         │ 1. Done  │                       │
         ▼          │                       │ 4. Check Rules
┌─────────────────┐ │                       ▼
│  Watch Dir      │─┘                  rules.conf
│  /data/downloads│                   label:directory
└─────────────────┘
```

Pluck detects completed torrents two ways:

| Trigger | How |
|---|---|
| **Filesystem watcher** | Uses [`fsnotify`](https://github.com/fsnotify/fsnotify) to watch the downloads directory recursively. Fires after a **2-second debounce** to let files settle. |
| **Periodic rescan** | Catches torrents labeled after completion. Default: every 60 minutes, configurable via `PLUCK_RESCAN_INTERVAL`. |
---

## Configuration

All configuration is done via environment variables:

| Variable | Default | Description |
|---|---|---|
| `PLUCK_CLIENT` | `transmission` | Torrent client. Only `transmission` is supported |
| `PLUCK_CLIENT_URL` | `http://transmission:9091` | Client URL |
| `PLUCK_CLIENT_USER` | | Username, if Transmission asks for a login |
| `PLUCK_CLIENT_PASS` | | Password, if Transmission asks for a login |
| `PLUCK_MODE` | `hardlink` | `hardlink`, `symlink`, or `copy` |
| `PLUCK_WATCH_DIR` | `/data/downloads` | Directory to watch for new files |
| `PLUCK_RULES_FILE` | `/config/rules.conf` | Path to rules file |
| `PLUCK_STATE_FILE` | `/config/state.txt` | Path to state history file |
| `PLUCK_RESCAN_INTERVAL` | `3600` | Seconds between periodic rescans |
| `PLUCK_DRY_RUN` | `false` | Log actions without executing them |
| `PLUCK_LOG_LEVEL` | `info` | `debug`, `info`, or `error` |

### Rules File Format

```ini
# One rule per line: label:destination
# Labels are matched case-insensitively
# Lines starting with # are comments

audiobook:/data/media/audiobooks
ebook:/data/media/ebooks
music:/data/media/music
movie:/data/media/movies
tv:/data/media/tv
```

### File Placement Modes

| Mode | Behavior | Cross-filesystem? | Disk usage |
|---|---|---|---|
| `hardlink` *(default)* | Hard-links files; source and destination share the same disk blocks | ❌ No | None |
| `symlink` | Creates a symbolic link pointing to the source file | ✅ Yes | None |
| `copy` | Copies files to the destination | ✅ Yes | Doubles usage |

> **Tip:** Use `hardlink` when downloads and media share a filesystem. Use `symlink` across different filesystems. Use `copy` when you need the most reliability, but it doubles disk usage.

> **💡 Note on Ownership & Visibility:** Pluck natively reads and replicates the exact User ID and Group ID (`UID`/`GID`) of your original downloads and applies them directly to the placed files and directories. This guarantees that your files retain perfect visibility and permissions for your media server.

> **⚠️ Hardlink mode:** Docker treats each bind-mount as a separate filesystem. To allow hardlinking between your downloads and media folders, mount their **common parent** (e.g., `/data:/data`) as a single volume. Mounting them individually will cause a `cross-device link` error.

> **⚠️ Symlink mode:** Ensure your media server container (Jellyfin, Plex, etc.) also mounts the downloads directory at the **same path**, so symlinks can resolve correctly.
---

## Scope

Pluck works with Transmission only. It places files under their original names: it doesn't search for torrents, rename files or fetch metadata.

It does what it was built for, and no more features are planned.

---

## Dry Run

Test your rules without touching any files:

```bash
docker run --rm \
  -e PLUCK_DRY_RUN=true \
  -e PLUCK_LOG_LEVEL=debug \
  -e PLUCK_CLIENT_URL=http://YOUR_SERVER_IP:9091 \
  -v ./config:/config \
  -v /data:/data \
  roomelephant/pluck:latest
```

---

## Building from Source

**Docker:**
```bash
docker build -t pluck .
```

**Native (Go 1.26+):**
```bash
go build -o pluck ./cmd/pluck
```

---

## License

[MIT](https://github.com/room-elephant/pluck/blob/main/LICENSE)