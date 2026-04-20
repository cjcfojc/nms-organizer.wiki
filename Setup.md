# Setup

First-run walkthrough. The setup wizard handles all of this automatically; this page exists for when you want to know what's actually happening or fix something manually.

## Prerequisites

- **Node.js** — any LTS release. Get it from [nodejs.org](https://nodejs.org/).
- **A modern browser** — Chrome, Edge, Brave, or Firefox.
- **A No Man's Sky save**, latest release.
- **(Optional) hgpaktool.exe** — for icon extraction. See step 4 below.

## Launching

Find the launcher for your OS at the repo root:

![Repo file listing with start-windows-quiet selected](assets/directory_structure_pic_start.png)

- **Windows:** `start-windows.bat` (terminal visible) or `start-windows-quiet.vbs` (no terminal — recommended).
- **macOS:** `start-macos.command` (right-click → Open the first time so Gatekeeper trusts it).
- **Linux:** `./start-linux.sh` from a terminal.

Double-click. The Node server starts and your default browser opens to `http://localhost:8765`.

If no `nmsorganizer.config.json` exists, the server detects this and serves the wizard instead of the main app.

## Wizard steps 1–2: welcome + save folder

![Wizard pages 1 and 2 — welcome callout and save folder detected](assets/wizard_landing_1.png)

Step 1 is just the warning that this only works on the latest NMS release. Click `CONTINUE`.

Step 2 auto-detects your NMS save folder. On Windows it scans `%APPDATA%\HelloGames\NMS`. Green `FOUND` means you're set — click `CONTINUE`.

If it shows red `NOT FOUND` (NMS not installed yet, or in a non-standard location), the app still works — but `OPEN SAVE` will fall back to the OS file picker and the WRITE-TO-NMS features won't work until you install the game.

## Wizard steps 3–4: NMS install + hgpaktool

![Wizard pages 3 and 4 — NMS install and hgpaktool both found](assets/wizard_landing_2.png)

Step 3 finds your NMS install via Steam library scan (`libraryfolders.vdf`). Used only for icon extraction — the app never reads here at runtime.

Step 4 finds `hgpaktool.exe`, the standard reader for HelloGames' `.pak` archives. The wizard auto-checks common AMUMSS install drives. If you don't have AMUMSS, click "Where to get hgpaktool" — direct links to download.

If you skip this step, the app still works. You'll just see colored category badges instead of game icons.

## Wizard steps 5–6: icon extraction + done

![Wizard pages 5 and 6 — icon extraction running with log output, then setup complete](assets/wizard_landing_icon_extraction.png)

Step 5 extracts ~1,627 DDS textures from `NMSARC.TexUI.pak`, converts each to PNG via `tools/texconv.exe`. Takes 1–2 minutes. Live progress streams to the log pane (Server-Sent Events from the server's child process).

Step 6 saves your config and offers `LAUNCH APP`. Click it — the page reloads to the real app.

## After setup

![Empty main app — no save loaded](assets/main_app_landing.png)

The main app shell with no save loaded yet. Top bar shows save status (none yet), backup status, NMS version, taxonomy size. Bottom is the live in-app terminal that mirrors the server log.

Click `OPEN SAVE` to begin → see [Loading a save](Loading-a-save).

## Re-running setup later

Delete `nmsorganizer.config.json` from the repo root and refresh the browser tab. Wizard appears again.

## Manual config

`nmsorganizer.config.json` is plain JSON. Edit it by hand if you want:

```json
{
  "nms_install":     "C:/SteamLibrary/steamapps/common/No Man's Sky",
  "hgpaktool":       "C:/Amumss/MODBUILDER/hgpaktool.exe",
  "setup_completed": true,
  "setup_completed_at": "2026-04-19T22:30:00.000Z"
}
```

Restart the server to pick up changes.

## macOS / Linux notes

- **NMS install path.** The wizard's Steam library scan is Windows-only. On macOS / Linux, type the path manually in step 3.
  - Typical macOS: `~/Library/Application Support/Steam/steamapps/common/No Man's Sky`
  - Typical Linux Proton: `~/.local/share/Steam/steamapps/common/No Man's Sky`
- **Icon extraction** requires `hgpaktool.exe` and `tools/texconv.exe`, both Windows binaries. Run via Wine, or skip.
- **Save folder auto-detection** works on both — Mac path or Steam Proton path is tried automatically.
