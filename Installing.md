# Installing BOLLOCKS

BOLLOCKS is a single Node.js server with **zero npm dependencies** and a built-in SQLite database (`node:sqlite`) — no build step, no external database, nothing to compile. Pick your OS below; each section goes easiest-first.

## Windows

**Easiest — the standalone exe.** Releases ship **`bollocks-<ver>-windows-x64.exe`**: the entire app *and* the Node runtime in one file. No install, no prerequisites.

1. Download the exe, put it anywhere
2. Double-click it — a console window opens saying it's running, and your browser opens to http://localhost:8100
3. Keep the console window open while you use it

Your data lives in a `data/` folder created next to the exe. To update, drop the new exe beside the old `data/` — everything carries over.

**Alternatively** — install [Node.js 24+](https://nodejs.org) yourself, unzip the release's `-source.zip`, then in a terminal inside that folder: `npm install` then `npm start`. Or use the `-docker.zip` bundle with Docker Desktop.

## macOS

> ⚠️ These builds are untested on real Mac hardware — feedback welcome.


**Easiest — the portable binary.** Releases ship **`bollocks-<ver>-macos-arm64.zip`** (Apple Silicon — M1 and newer) and **`bollocks-<ver>-macos-x64.zip`** (Intel). Unzip it, then:

- First launch needs a one-time bypass (macOS blocks unsigned downloads): **right-click `bollocks` → Open → Open Anyway**
- Or in Terminal, inside the folder: `xattr -d com.apple.quarantine bollocks` then `./bollocks`

A Terminal window opens and your browser goes to http://localhost:8100 — keep it open while you use the app. Data lands in `data/` beside the binary; updates = swap the binary. The zip's `READ-ME-FIRST.txt` repeats all of this.

> Not sure which Mac you have? Apple menu → *About This Mac*: "Chip" = arm64, "Processor" = Intel x64.

**Alternatively** — same as Linux below: Node 24+ from [nodejs.org](https://nodejs.org) or `brew install node`, then the source install. Docker Desktop also works with the `-docker.zip` bundle.

## Linux

**Easiest — the portable binary.** Releases ship `bollocks-<ver>-linux-x64.zip`: unzip, then double-click **BOLLOCKS.desktop** (or run `./bollocks`) — a terminal opens and your browser goes to http://localhost:8100. Data lands in `data/` beside it.

**Alternatively — plain Node.js**, the app's native habitat:
