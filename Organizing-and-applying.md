# Organizing and applying

Three tabs do the work: **Layout** (configure), **Preview** (verify), **Apply** (commit).

## Layout — pick a preset, tweak per-chest

![Layout tab — The Vault preset selected, source selection sidebar, per-chest config](assets/layout_view.png)

The dropdown in the top right of the Layout pane is the preset selector. Built-ins:

- **The Vault** — split raw materials into 4 chests (Common / Stellar / Atmospheric / Exotic), one chest each for Components / Curios / Cooking / Trade / Tech Modules / Contraband. Most thorough.
- **Storage Only** — pulls only from chests, leaves ships and freighter alone.
- **Trader Stockpile** — emphasizes Trade Commodities + Salvage & Charts.
- **Cooking Lab** — Cooking + ingredients prioritized.
- **Builder's Bench** — Components + building parts.
- **Refiner's Den** — Raw substances together.
- **Combat Loadout** — keep ammo, contraband out, weapons reserved.
- **Rookie Setup** — minimal sorting for a small inventory.
- **Pristine** — strict, leaves anything unrecognized in source.

The big block under the preset dropdown is the source selector — every container the plan will pull FROM. Uncheck anything you want left alone (e.g. a particular ship). The left pane mirrors this.

Below that are the per-chest assignments. For each storage container:

- **NAME** — chest's in-game name (free text).
- **BUCKETS** — which bucket(s) of items go in this chest. Multi-select; you can route two buckets into one chest.
- **CAP** — visible only; the chest's slot capacity.

Below the per-chest section:

- **OPERATIONAL RESERVES** — items kept in their original location regardless of the plan (e.g. fuel cells in your ship). Predefined common items in a dropdown; custom IDs welcome.
- **EXCLUSIONS** — ships you want left alone entirely.

Click `▶ GENERATE PLAN` to build the plan. The validator runs immediately — `APPLY PLAN` is gated on it passing.

## Preview — verify before committing

Two view modes: **TABLES** for the summary, **GRIDS** for the visual diff.

### Tables view

![Preview tab — TABLES view showing 7/7 validation checks passed and summary metrics](assets/preview_1.png)

Top section is the dry-run validator's checklist. Seven checks:

1. **Item totals balance** (in = out + overflow) — nothing destroyed
2. **Per-item invariant** — every individual item id balances (catches one item compensating another's loss)
3. **Slot positions within container grid** — no out-of-bounds writes
4. **No duplicate slot positions** — no two items at the same coordinate
5. **Stack sizes respect per-item maximums** — no over-stacked slots
6. **Skipped items never placed** — Uncategorized / InstalledTech truly stay in source
7. **Every overflow entry has a documented resolution** — accounting is complete

ALL seven must pass for `APPLY PLAN` to enable. If any fails, the validator tells you exactly which items / containers caused it.

Below the validation: summary stats — sources walked, slots pulled / kept, destinations used, stacks placed, overflow, amount in / out / left in source.

Below that: warnings (e.g. "2 item(s) skipped — uncategorized or untouchable").

### Grids view

![Preview tab — GRIDS view showing per-chest before/after diffs with diff coloring](assets/preview_2.png)

Per-container side-by-side BEFORE / AFTER cell grids. Containers are sorted by most-changed first; unchanged containers don't appear.

Diff colors per cell:

- **Green** — added (empty before, filled after)
- **Red** — removed (filled before, empty after)
- **Amber** — same item, different amount
- **Blue** — different item at the same position
- **Dim** — unchanged (same item, same amount)

This is your final check. Anything looks wrong, go back to Layout, tweak, re-generate.

## Apply — commit the changes

![Apply tab — pre-flight checks pass, three output buttons visible](assets/apply_plan_view.png)

Pre-flight panel re-runs the four critical checks one more time:

- Original save bytes retained in memory
- Auto-backup written at load time (refuses to apply without one)
- Plan validation 7/7
- Item-amount invariant balanced

If all green, the three output buttons enable:

### DOWNLOAD BOTH FILES
Browser-downloads `<savename>.organized.<ts>.hg` and the matching `mf_*.hg`. Always safe — your NMS folder is untouched. You manually drop the files into your save folder when ready.

### WRITE NEW SLOT
Finds the next free slot pair in your NMS folder, encrypts the manifest with that slot's key, and writes both files directly. Your existing slots are untouched. Next time you launch NMS, the new save shows up in the load menu.

### OVERWRITE ORIGINAL
Replaces the loaded files in place. A typed-confirm modal asks you to type the filename to enable the button. The pre-overwrite versions are backed up to `backups/` automatically (in addition to the load-time backup).

Either of the latter two writes both files atomically and shows the result panel with paths, byte counts, and SHA-256.

## After apply

The same record goes into the apply audit log under `backups/<name>.<timestamp>.applied.json` — useful for tracking what you changed when.

Launch NMS, load the slot. If you used WRITE NEW SLOT, look for the new entry in your slot list. If you used OVERWRITE ORIGINAL, it's the same slot you started from.

If something looks wrong in-game, restore from `backups/` — every save you load gets backed up before any modification, and overwrite operations also back up the pre-overwrite version.
