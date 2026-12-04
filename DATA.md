# Data availability statement

## Summary

The study is built on proprietary association-football match-tracking data owned
by **Footovision**. These raw data (player and ball positions, event streams)
**cannot be redistributed**. To support independent verification we release the
**derived per-shot model outputs** that are sufficient to reproduce every
player-evaluation result in the paper, in a **de-identified** form.

This follows standard practice in sports analytics, where raw provider data
(Opta, StatsBomb, Footovision, …) are licensed and papers release derived
quantities plus code rather than the source feed.

## What is released (in `data/`)

For each shot used in the player-evaluation study:

| Column | Meaning | Nature |
|--------|---------|--------|
| `anon_id` | release-local anonymous player id (`P0001`, `G0001`) | de-identified |
| `player` / `gk` | player name | **public information** |
| `eps` | EPS model output (post-shot scoring probability) | model output |
| `advancedXg` | pre-shot expected-goals value | model output |
| `goal` | shot outcome (0/1) | public information |
| `eps_max`, `c1`, `c2`, `eps_knn`, `delta` | derived index inputs | computed |

And the aggregated per-player tables (`*_ratings.csv`, `tram.csv`) with bootstrap
95 % confidence intervals.

## What is withheld

- **Raw tracking / positional data** (coordinates, frames, speeds, goalkeeper
  position) — i.e. the model's input features. None of these appear in any
  released file.
- Footovision's internal player, team and match identifiers.

## De-identification procedure

1. All provider-internal numeric ids are dropped and replaced by sequential,
   release-local anonymous ids. The mapping is not published.
2. No match identifiers are included, so individual games cannot be reconstructed.
3. Player **names are retained**: a player's identity and goal tally are public
   record, and keeping names is what lets a reviewer confirm the published tables.
   The proprietary asset is the *tracking data*, not the identity of the players,
   and the tracking data is not present in this release.

The exact, auditable procedure is the script [`build_release.py`](build_release.py).

## Licence

- **Code** (`*.py`, notebooks): MIT (see `LICENSE`).
- **Released data** (`data/*.csv`): provided solely for **non-commercial academic
  verification** of the accompanying paper. It is derived from proprietary
  Footovision data and must not be redistributed or used commercially.

## Access to more detail

Requests for additional detail needed for peer review (e.g. the trained model
object, or a de-identified feature-level sample for model re-estimation) can be
arranged with the authors under the terms of the data licence; see
[`model/README.md`](model/README.md).
