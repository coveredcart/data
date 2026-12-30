# Covered Cart — data

The WIC dataset for [Covered Cart](https://coveredcart.com/): per-state food
packs (`browse-<state>.json`), barcode lists (`<state>-apl.json`), the state
index (`states.json`), and `manifest.json` (schema version, current import
tag, per-pack row counts).

Served by GitHub Pages at **https://coveredcart.com/data/** — the app fetches
its packs from there. Data only; no app code lives in this repo.

Imports land on a short-lived `import/<date>-<name>` branch, are verified,
then merged to `main` and tagged `import-<date>-<name>`. Rollback = revert
the merge commit on `main`.

