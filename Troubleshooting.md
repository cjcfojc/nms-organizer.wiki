# Troubleshooting

## "Save loaded but the chests look the same in-game"

NMS pairs save files into slots: `(save.hg + save2.hg) = slot 1`, `(save3.hg + save4.hg) = slot 2`, etc. Within each slot, NMS loads whichever of the two files is newer. If you wrote `save5.hg` (slot 3 autosave) but `save6.hg` (slot 3 manual) is older, the next time NMS autosaves it'll overwrite our changes with the manual save's older state.

Two fixes:
- After loading the modified save in NMS, immediately make a manual save in-game so both files of that slot reflect our changes.
- Or use **OVERWRITE ORIGINAL** which replaces the loaded file in place — same slot, same kind (auto/manual).

## "NomNom says incompatible"

Means the manifest checksum on disk doesn't match the save bytes. Should never happen — we always emit save + manifest together as a pair. If you see this:

1. Check your NMS save folder for orphan files: a `save<N>.hg` without its matching `mf_save<N>.hg` (or vice versa).
2. Check the apply audit log under `backups/` for the most recent run. It records both files' SHA-256 — confirm both made it to disk.
3. If both files are present and intact, share the latest `logs/session.*.jsonl` — there was a race condition or write failure we should know about.

## "Setup wizard can't find my NMS install"

The Steam library scan reads `libraryfolders.vdf`. If you installed Steam to a non-default location, or NMS isn't in any registered Steam library, auto-scan won't find it.

In the wizard's NMS Install step → click `Set manually` → paste the absolute path to the folder containing `GAMEDATA/PCBANKS/`. Click `VERIFY`.

The path looks like:
- Windows: `D:\SteamLibrary\steamapps\common\No Man's Sky`
- macOS: `~/Library/Application Support/Steam/steamapps/common/No Man's Sky`
- Linux (Proton): `~/.local/share/Steam/steamapps/common/No Man's Sky`

## "hgpaktool not found"

You need a copy of `hgpaktool.exe`. Two sources:

- AMUMSS bundle (most NMS modders have this): `C:\Amumss\MODBUILDER\hgpaktool.exe`. The wizard auto-scans `C:` through `G:` for `Amumss` / `AMUMSS` folders.
- Standalone: [zencq/HGPak releases](https://github.com/zencq/HGPak/releases). Drop at `tools/hgpaktool.exe` in this repo and the wizard picks it up next refresh.

Or skip the icons step — app works fine with category badges.

## "Icons aren't showing in the audit grid"

Run `node extract_icons.js` from the command line to extract them. The wizard's icon step does the same thing.

If extraction succeeds but icons still don't show, check `app/data/icons.json` exists and has a non-empty `icons` field. Hard-refresh the browser (`Ctrl+Shift+R`) to reload the manifest.

## "I made a mistake — how do I revert?"

Every save you load is auto-backed-up to `backups/<name>.<timestamp>.<sha8>.bak` BEFORE any modification. The OVERWRITE flow makes an additional `<name>.<timestamp>.<sha8>.pre-overwrite.bak`.

To restore:

1. Find the right `.bak` file (timestamps in the filename).
2. Copy it to your NMS save folder, renaming to the original `save.hg` (or `save<N>.hg`).
3. You'll also need the matching manifest. The auto-backup is save bytes only — NOT the manifest. If you have NomNom installed, it can rebuild the manifest from save bytes. Otherwise your in-NMS-folder manifest from the same time period should still match.

If the manifest is also gone or corrupt, NMS will refuse to load that slot. Use a different slot, or restore from a Steam Cloud backup if you have one.

## "How do I share a bug report?"

Attach two things:

1. **The latest session log:** `logs/session.<latest-timestamp>.<pid>.jsonl`. Both server and browser events from your session, timestamped, structured. Both halves of the conversation in one file.

2. **The save that triggered the issue.** If sharing your save publicly is a privacy concern, at minimum tell us:
   - The summary line from `mf_save.hg` (visible in the slot picker — e.g. "In the Parlungm system")
   - The total play time
   - The save version (NMS shows this in the load menu's bottom-left corner)

[Open an issue](https://github.com/cjcfojc/nms-organizer/issues/new) with both attached.

## "The browser shows a blank page"

Either the server isn't running or your browser doesn't trust `http://localhost`.

- Make sure the launcher window is still open (or the quiet vbs is still running). If you closed/stopped it, double-click the launcher again.
- Check the launcher's terminal output for errors (only visible if you used the non-quiet `start-windows.bat`).
- Try `http://127.0.0.1:8765` instead of `http://localhost:8765`.
- If your browser auto-redirects HTTP to HTTPS, the redirect breaks because the server only speaks HTTP. Disable HTTPS-only mode for `localhost`.

## "I started the quiet launcher twice"

The second instance detects port 8765 is already in use and just opens the browser tab — it doesn't try to start a duplicate server. So no harm done. To stop the (single) running server, double-click `stop-windows.bat`.
