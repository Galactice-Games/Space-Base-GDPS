# Space Base GDPS

Download and play Space Base GDPS. No account, no launcher install, no zips after the first one.

## Play

1. Go to **[Releases](https://github.com/Galactice-Games/Space-Base-GDPS/releases/latest)**.
2. Download `SpaceBaseGDPS-v0.01.zip`.
3. Extract it anywhere (e.g. `C:\Games\SpaceBaseGDPS`).
4. Run **`SpaceBaseGDPS.exe`** — the launcher starts the game.

Windows 10/11 x64. SmartScreen may warn on first run because the exe is unsigned: *More info → Run anyway*.

## Updates

You only download the zip once. On every launch the launcher checks

```
updater/manifest.txt
```

for the newest version and pulls **only the files that changed** from `updater/blobs/`,
then starts the game. A typical update is a few MB, not a full 300 MB re-download.
If GitHub is unreachable it just plays the installed build — nothing breaks offline.

Your saves, mods, logs and configs are never touched: the updater only manages files
listed in the manifest and removes files that were removed *from* the manifest.

## What's inside the zip

| Path | What it is |
|---|---|
| `SpaceBaseGDPS.exe` | Launcher + local proxy (255 KB) |
| `Geometry Dash/` | The game, pointed at `spacebasegdps.byethost13.com` |

The launcher runs a local proxy so the game talks to the GDPS host directly. ByetHost
serves a JavaScript anti-bot page (`aes.js`) that the game client can't solve, which is
why a plain GDPS download never worked — the proxy handles that handshake in the
launcher, so `www.boomlings.com` requests go to the GDPS instead.

## For maintainers

```bash
./build.sh windows          # rebuild the launcher (zig cc / mingw)
./tools/publish_github.sh 0.02   # bump the version players receive
```

`publish_github.sh` regenerates `updater/manifest.txt` and the content-addressed
`updater/blobs/<sha256>` store, so an unchanged file keeps its old blob and the repo
only ever grows by what actually changed.
