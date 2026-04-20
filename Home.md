# No Man's Organizer

A local web app that organizes your No Man's Sky inventory across the 10 storage containers, freighter, and ships. Pick a layout, hit apply, the app rewrites your save with everything sorted into the chests you specified.

![Audit grid with item icons](assets/main_app_open_save_audit_view.png)

> ⚠ **Use at your own risk.** Latest NMS release only. No back-testing against older versions. Always keep a manual backup of any save you care about — the app auto-backs up every save you load, but a manual copy you control is still wise.

## Pages

- **[Setup](Setup)** — first-run wizard, paths, hgpaktool, icon extraction
- **[Loading a save](Loading-a-save)** — picking a save and exploring chests in the Audit tab
- **[Organizing and applying](Organizing-and-applying)** — Layout → Preview → Apply, with all three output modes
- **[Troubleshooting](Troubleshooting)** — common issues and how to share bug reports

## What it does (and doesn't)

- ✓ Reads your save (LZ4-compressed JSON in NMS chunks).
- ✓ Walks every inventory: 10 storage containers, freighter, ships, exocrafts, exosuit.
- ✓ Classifies every item against a taxonomy (~2,900 records derived from MBIN game data) into 11 buckets.
- ✓ Lets you map each bucket to a chest via built-in or custom presets.
- ✓ Generates a plan, validates it (no items destroyed), shows you a visual before/after diff.
- ✓ On apply: rewrites the save bytes (preserving every C# float literal) and regenerates the encrypted manifest so NomNom and the game both accept it.
- ✓ Three output modes: download, write to a new NMS slot, or overwrite in place (with typed-confirm + auto-backup).
- ✗ No cheats — never adds items, never edits amounts, only moves existing inventory.
- ✗ No telemetry, no network calls. Runs entirely on `localhost`.
- ✗ No back-testing on older NMS versions.

## Repo

Source code: https://github.com/cjcfojc/nms-organizer
