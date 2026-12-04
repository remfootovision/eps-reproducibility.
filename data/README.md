# data/

De-identified per-shot EPS outputs and per-player index tables. **No raw
tracking data is present** (see ../DATA.md). Player names are public; provider
ids are removed and replaced by anonymous ids (`P0001`, `G0001`).

Per-shot files (one row per shot):

- `shots_strikers.csv` — `anon_id, player, advancedXg, eps, goal, eps_max, c1, c2`
- `shots_goalkeepers.csv` — `anon_id, gk, eps, goal, c`
- `shots_tram.csv` — `anon_id, player, advancedXg, goal, eps, eps_knn, delta`

Per-player tables (with bootstrap 95 % CIs):

- `striker_ratings.csv` — STR1, STR2
- `gk_ratings.csv` — GKR
- `tram.csv` — TRAM

Run `python ../reproduce_tables.py` to rebuild the per-player tables from the
per-shot files and check them against Tables 3-6 of the paper.
