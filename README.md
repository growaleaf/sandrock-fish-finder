# My Time at Sandrock: Fish, Bait & Fishing Spot Finder

Static page. A filterable, sortable, searchable table of all 27 fish and variants: number, name, variant (Base/Large/King), the bait(s) that work, and the fishing spot(s) with the bait each needs there. A "By spot" view picks a fishing spot and lists which fish and bait to bring. A "By bait" view picks a bait and lists which fish it catches and where.

## Data

Parsed from `../source_bloxodes.html` (bloxodes.com, "My Time at Sandrock Fish", https://bloxodes.com/wiki/my-time-at-sandrock/fish, fetched 2026-12-05) via `../parse.py` into `../parsed.json`, then embedded in `data.js`.

27 fish total: 10 Base, 8 Large, 9 King, matching the page's own section counts (Base 0/10, Large 0/8, King 0/9). Zero parse anomalies (no stray HTML entities, no "Read more" truncation markers, no duplicate names). There is no sell price field in the source; none is invented here. Several fish are also catchable with Royal Bait at all seven fishing spots; that is kept as a separate note rather than folded into the per-spot bait list, since it is not tied to a named spot.

## Files

- `index.html` — the page (three views: All fish, By spot, By bait)
- `data.js` — the 27 fish's data (also usable from Node via `module.exports`)
- `test.js` — known-answer tests, run with `node test.js`

## Caveat

Single source. Verify in game.
