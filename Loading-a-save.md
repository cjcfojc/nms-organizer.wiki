# Loading a save

## The slot picker

Click `OPEN SAVE` in the top bar:

![Slot picker modal showing 3 saves with summaries](assets/main_app_open_save.png)

The picker lists every save slot the server found in your NMS folder. Each row shows the slot number, the in-game location summary (decoded from the manifest's `SaveSummary` field), the file name + size, whether it's an auto or manual save, and how long ago it was written.

Click any slot. The app reads BOTH `save<N>.hg` and `mf_save<N>.hg` together (they're a pair — one is the data, one is the integrity manifest), auto-backs up the bytes to `backups/`, decodes the LZ4 chunks, parses the JSON, walks every container.

If you want to load a save from somewhere else (a backup, a friend's save, a copy on a USB stick), click `Open from disk instead…` in the picker. That falls back to the OS file picker. **Select both files at once** (Ctrl-click) — without the manifest, the apply step will refuse to run.

## The Audit tab

After loading, the Audit tab shows a grid of every container in your save:

![Audit grid showing storage containers populated with items + icons](assets/main_app_open_save_audit_view.png)

Each panel is one container — storage containers, freighter inventory + cargo, every owned ship's inventory + cargo, exocrafts, exosuit. Cells inside each panel are positioned at their actual in-game (x, y) coordinates and colored by the bucket the item belongs to.

The colored badges at the top of the Audit pane are the legend — hover any badge for examples of what items go in that bucket.

The text input at the top filters by item ID. Useful for spot-checking specific items before/after applying a plan.

Click any cell → the right-side `ITEM DETAIL` pane shows the full taxonomy record for that item: its display name, type (Substance/Product/Technology), category, classification reason, source MBIN file, and any procedural metadata.

## Reading the colors

The bucket colors are consistent across all tabs. From the legend:

- **Raw — Common** (warm brown) — Carbon, Oxygen, Sodium, Cobalt, Ferrite Dust, Tritium, Di-hydrogen
- **Stellar Metals** (silver) — Copper, Cadmium, Emeril, Indium and their activated variants
- **Atmospheric** (cyan) — Sulphurine, Radon, Nitrogen, Dioxite, Phosphorus, etc.
- **Exotic / Organic** (magenta) — Star Bulb, Solanium, Frost Crystal, Pearls, Quicksilver
- **Components** (green) — Glass, Aronium, Living Glass, Stasis Device, Antimatter
- **Curios** (purple) — Storm Crystal, Vent Gem, eggs, exhibit bones
- **Cooking** (orange) — Cooked dishes, ingredients, fish, fishing bait
- **Trade** (yellow) — Pure trade commodities (TRA_*)
- **Tech Modules** (blue) — Procedural upgrade modules
- **Salvage & Charts** (teal) — Nav Data, salvaged frigate modules, atlas passes
- **Contraband** (red) — NipNip, stolen items, faction tokens
- **Uncategorized** (grey) — Items the taxonomy doesn't recognize. Never auto-moved.

When you generate a plan, items keep their bucket color across the Preview's diff view, so you can see at a glance what kind of stuff moved where.

## What's NOT in the audit

Tech inventories (ships' Tech, exosuit Tech, freighter Tech, multi-tool weapons) are deliberately omitted. They hold installed equipment, not loose items the organizer can move.
