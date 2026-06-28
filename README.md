# The Last Dungeon — Releases

This repo hosts the **public alpha client builds + launcher** for The Last Dungeon.
It contains **no game source** — only compiled, distributable artifacts.

## For testers

1. Download **`TLDLauncher.exe`** from the [**Launcher release**](../../releases/tag/launcher).
2. Put it anywhere (a dedicated folder is nice) and run it.
3. It downloads the latest game build, then click **Play**. Each time you open it,
   it pulls only what changed since your last update — no more re-downloading the
   whole game.

Windows may show a SmartScreen warning on the unsigned launcher — click
**More info → Run anyway**. The game installs to `%LOCALAPPDATA%\TheLastDungeon\`.

## How it works (for me)

The `latest` release is a **rolling channel**: every client file is uploaded as a
content-addressed asset named `<sha256>.bin`, plus a `manifest.json` mapping each
real path to its hash + size. Unchanged files (engine DLLs, UnityPlayer, etc.) are
only ever uploaded once; the launcher downloads just the blobs it's missing.

Publish a new build from the game repo:

```powershell
./Launcher/publish-client.ps1 -Notes "what changed"
```

Do **not** hand-edit or delete assets on the `latest` release — the launcher
depends on them. Old, unreferenced blobs can be cleared with the script's
`-Prune` switch.
