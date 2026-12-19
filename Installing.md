# Installing BOLLOCKS

BOLLOCKS is a single Node.js server with **zero npm dependencies** and a built-in SQLite database (`node:sqlite`) — no build step, no external database, nothing to compile. You need **Node.js 24 or newer**, or Docker.

## Option 0 — the standalone exe (easiest)

Starting with the release that ships it, each GitHub release carries **`bollocks-<ver>-windows-x64.exe`** — the *entire app plus the Node runtime in one file*. No install, no Docker, no prerequisites:

1. Download the exe, put it anywhere
2. Double-click it — a console window opens saying it's running, and your browser opens to http://localhost:8100
3. Keep the console window open while you use it

Your data lives in a `data/` folder created next to the exe. To update, download the new exe and drop it beside the old `data/` — everything carries over. (In-app self-update is disabled in this build by design — the app files live inside the exe.)

**Mac:** releases also ship `bollocks-<ver>-macos-arm64.zip` (Apple Silicon) and `-x64.zip` (Intel). Unzip, then the first launch needs a one-time bypass — right-click → **Open** → **Open Anyway**, or `xattr -d com.apple.quarantine bollocks` in Terminal. Full instructions are in the zip's READ-ME-FIRST.txt. A Terminal window opens and the browser goes to the app; data lands in `data/` beside it.

Anyone can build for another OS/arch locally: `node scripts/make-exe.mjs --node <downloaded-node-binary>`.

## Option A — plain Node.js (no Docker)

The simplest install: four commands.

```bash
# 1. Install Node 24+ (LTS) — https://nodejs.org or your package manager
node --version        # check it's ≥ 24

# 2. Get the source — either clone it:
git clone https://github.com/XanthiaJo/BOLLOCKS.git
cd BOLLOCKS
#    …or grab the -source.zip from the latest GitHub release and unzip it

# 3. Install (no real dependencies — this just runs housekeeping)
npm install

# 4. Run
npm start           # → http://localhost:8100
```

That's it. Everything it creates — the database, avatars, backgrounds — lands in `data/` inside the folder. Stop it with Ctrl+C; `npm start` to bring it back.

## Option B — the offline Docker bundle

Each GitHub release ships `bollocks-<ver>-docker.zip`: the container **image inside the zip** — no registry pull, no build. You still need Docker (Docker Desktop on Windows/macOS, engine+compose on Linux).

1. Unzip it
2. `./install.sh` (Linux/macOS) or `.\install.ps1` (Windows)
3. http://localhost:8100

Data persists in a `bollocks-data` docker volume, so a newer bundle upgrades in place — unzip elsewhere, run its installer, the volume carries forward.

## Option C — docker compose from source

The repo's own `Dockerfile`/`docker-compose.yml` build and run it (`docker compose up -d`), with an optional `stt` profile that adds a Whisper speech-to-text sidecar.

## First run

Unless told otherwise, the server **seeds a demo** so there's something to click immediately: users `admin` (the site admin), `alice`, `bob`, `carol` — all password `changeme` — plus a chat called *The House* with a character in it.

> **Change the seeded passwords** (Profile settings → Change password), or skip the demo entirely with `BOLLOCKS_SEED=0` and register your own account — the first registered user becomes admin.

To get actual replies: sign in → **Connection** → add an OpenAI-compatible API profile → see [Getting Started](Getting-Started).

## Environment variables

| Variable | Default | Purpose |
|---|---|---|
| `PORT` | `8100` | Listen port |
| `BOLLOCKS_DATA` | `./data` | Where the DB + avatars + backgrounds live |
| `BOLLOCKS_SEED` | `1` | Set `0` to skip the demo seed on first run |
| `BOLLOCKS_STT_URL` | — | Whisper-style `/v1/audio/transcriptions` endpoint; enables the dictation mic |

## Updating

The version badge at the bottom of the sidebar checks for updates and can pull one into a running server. Otherwise: `git pull` + restart, or run the next release's docker bundle installer (the volume carries your data).

## LAN & exposure notes

It's built for the LAN — plain HTTP is fine between friends on a network. If you expose it beyond that, put it behind a reverse proxy with TLS; the login gate is session-based but credentials travel as plain HTTP otherwise. To reach it from other machines just share `http://<server-ip>:8100`.
