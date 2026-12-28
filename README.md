# Space Base GDPS

Download and play Space Base GDPS. No account, no launcher install, no zips after the first one.

## Play (Windows / Linux)

1. Go to **[Releases](https://github.com/Galactice-Games/Space-Base-GDPS/releases/latest)**.
2. Download `SpaceBaseGDPS-v0.03.zip`.
3. Extract it anywhere (e.g. `C:\Games\SpaceBaseGDPS`).
4. Run **`SpaceBaseGDPS.exe`** — the launcher starts the game.

Windows 10/11 x64. SmartScreen may warn on first run because the exe is unsigned: *More info → Run anyway*.

On Linux, extract the zip and run:

```bash
chmod +x sbgdps_linux && ./sbgdps_linux
```

It runs the game under Wine and starts the GDPS proxy for you. See `LINUX.txt`.

## Android

Download **`SpaceBaseGDPS-android.apk`** from the same Releases page.

It installs alongside the official Geometry Dash as a separate app labelled
**SpaceBaseGDPS**, so you can keep both. If you installed an earlier Space Base GDPS APK
(which shared Geometry Dash's package), uninstall that older Space Base copy first — your
official Geometry Dash is untouched. The APK points at the same GDPS through the
Cloudflare Worker proxy, so no PC or local proxy is required.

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
| `SpaceBaseGDPS.exe` | Launcher + local proxy |
| `sbgdps_linux` | Linux launcher + local proxy |
| `Geometry Dash/` | The game |
| `LINUX.txt` | Linux notes |

The launcher runs a local proxy that forwards the game's `www.boomlings.com` requests
through the Space Base Cloudflare Worker to the GDPS host. The Worker handles ByetHost's
JavaScript anti-bot page (`aes.js`), so the game client never sees it.

## For maintainers

```bash
./build.sh windows               # rebuild the launcher (zig cc / mingw)
./build.sh linux                 # rebuild the Linux launcher
./tools/publish_github.sh 0.03   # bump the version players receive
```

`publish_github.sh` regenerates `updater/manifest.txt` and the content-addressed
`updater/blobs/<sha256>` store, so an unchanged file keeps its old blob and the repo
only ever grows by what actually changed.
