# Last Train

**Close a track segment — the chain exhaustively re-plans the timetable and stores the best result on-chain.**

![Last Train cover: Morning Junction baseline vs after closure, weighted service 125 to 107](docs/cover.svg)

| Weighted service | Search vs first-fit | Trains | On-chain cost |
|---|---|---|---|
| **125 → 107** after North Bridge closes 09:00–11:00 | **42 vs 40** on Single Track; **96 vs 85** on Harbor Peak | 6/6 → 5/6, delay 0 → 4 slots | ~5.5–14.5M gas per transaction on Onyx |

- Showcase (live from Onyx, snapshot fallback): https://2002111hhj.github.io/lasttrain/
- Realm board: https://onyx.testnets.gno.land/r/g1j4nfar6caugqaf7jw3zcewpytkj0rghsu07vv0/lasttrain/v2
- Demo video: https://youtu.be/E8jtexu4em8
- Realm path: `gno.land/r/g1j4nfar6caugqaf7jw3zcewpytkj0rghsu07vv0/lasttrain/v2`

Last Train is an on-chain timetable optimizer built as a Gno realm on the Gno.land Onyx testnet.
A scenario holds up to 6 trains sharing 2 track segments over a 12-slot day (slot 0 = 06:00, hourly).
Each train publishes up to 3 itineraries plus cancellation. When you run a baseline or close a
segment, the realm exhaustively searches every assignment of published itineraries (at most
4^6 = 4,096), rejects slot conflicts and closed segment-slots, and stores the best timetable:
most served weight first, then least total delay, then a stable train/itinerary order.

The claim is deliberately narrow: **best among the published itineraries** — not a full network
optimizer. Every result on the showcase page is a real Onyx testnet transaction you can re-run.

## Seeded scenarios (fictional dispatch exercises, real transactions)

| Scenario | Baseline | After closure |
|---|---|---|
| Morning Junction — North Bridge closed 09:00–11:00 | 6/6 trains, weight 125, delay 0 | 5/6 trains (RE 204 cancelled, IC 305 + IC 507 shifted), weight 107, delay 4 |
| Single Track — Single Track East closed 07:00–08:00 | weight 42 (first-fit dispatch scores 40; the search cancels Local A to protect Express B + Local C) | weight 30, delay 1 |
| Late Service — River Viaduct closed 08:00–09:00 | 3/3 trains, weight 60, delay 1 | 3/3 trains, weight 60, delay 3 (delay absorbed, nobody cancelled) |
| Harbor Peak — Ferry Link closed 09:00–12:00 (added 2026-12-12) | 5/5 trains, weight 113, delay 0 | 4/5 trains (RE 815 cancelled to protect heavier IC 902; IC 902, RB 640, RE 733 shifted), weight 96, delay 7 — first-fit dispatch scores 85 |

## How it works

Realm functions (`realm/lasttrain.gno`):

- `CreateScenario(name, segmentA, segmentB, trains)` — trains encoded as
  `label|weight|preferredStart|itin1[|itin2[|itin3]]` rows split by `;`,
  each itinerary a comma list of `segment:slot`. Validates bounds, charset, duplicate
  occupancies, and strictly increasing slots. Returns the scenario ID.
- `RunBaseline(scenarioID)` — owner only. Solves with no closure, stores the run.
- `ApplyClosure(scenarioID, segment, fromSlot, toSlot)` — owner only. Solves with the
  segment closed for slots `fromSlot..toSlot`, stores the disrupted run.
- `BoardData()` / `Render("data")` — machine-readable lines the showcase parses.
- `Render("")` — human board with per-scenario grids.

Solver: depth-first enumeration over bitmask occupancies, options ordered itinerary 0, 1, 2, then
cancel; branches that conflict, hit the closure, or cannot beat the incumbent (branch-and-bound on
remaining weight and delay) are pruned. `evaluated` counts complete assignments reached after
pruning. A 6-train, 3-itinerary stress scenario has 4,096 possible assignments; bound pruning
keeps the on-chain search small (gas figures below).
Delay per train is `max(0, firstSlot - preferredStart)`; cancelled trains add nothing.
All-cancel is always a valid result.

## Run it yourself

Needs `gnokey` and a faucet-funded Onyx testnet key.

```sh
KEY=your-key-name  # your faucet-funded Onyx key

# 1. Create the Morning Junction scenario; note the ID it returns
gnokey maketx call -pkgpath gno.land/r/g1j4nfar6caugqaf7jw3zcewpytkj0rghsu07vv0/lasttrain/v2 \
  -func CreateScenario \
  -args 'Morning Junction' -args 'North Bridge' -args 'Harbor Tunnel' \
  -args 'IC 101|30|1|0:1,1:2|0:2,1:3|0:3,1:4;RE 204|18|3|1:3,0:4|1:4,0:5;IC 305|26|3|0:3,1:4|0:5,1:6|0:6,1:7;RB 412|12|5|1:5,0:6|1:6,0:7;IC 507|24|5|0:5,1:6|0:7,1:8;RE 618|15|7|1:7,0:8|1:8,0:9' \
  -gas-fee 60000ugnot -gas-wanted 45000000 \
  -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 \
  -broadcast "$KEY"

ID=1  # replace with the ID returned above

# 2. Baseline, then close North Bridge slots 3..4 (09:00-11:00) and re-plan
gnokey maketx call -pkgpath gno.land/r/g1j4nfar6caugqaf7jw3zcewpytkj0rghsu07vv0/lasttrain/v2 \
  -func RunBaseline -args "$ID" \
  -gas-fee 60000ugnot -gas-wanted 45000000 \
  -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 \
  -broadcast "$KEY"

gnokey maketx call -pkgpath gno.land/r/g1j4nfar6caugqaf7jw3zcewpytkj0rghsu07vv0/lasttrain/v2 \
  -func ApplyClosure -args "$ID" -args '0' -args '3' -args '4' \
  -gas-fee 60000ugnot -gas-wanted 45000000 \
  -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 \
  -broadcast "$KEY"
```

## Seed transactions (Onyx, heights around 1,788,5xx)

Realm deploy: `9u8RfLRakrmr6DmiStD7/3+lTtPE3G2k1rKMftdU4Yo=`

| Step | Tx hash | Gas used |
|---|---|---|
| Morning Junction create | `Lyx4eEv3zTwakBntWmBzIS3K6oSudeykkTeuyNRhGes=` | 14,539,874 |
| Morning Junction baseline | `4hhbbD5mBz86uV8Ug+MpimnonyTnNtLpEFDDi7shK1I=` | 8,599,369 |
| Morning Junction closure | `7zQM9kCr7wI4XuiCbGXstSKFoM537n2JNsircXhKbsM=` | 9,199,280 |
| Single Track create / baseline / closure | `kETuKt8eOomCYVc/Zp+CchIZQdBIFYJdvo+kgeaHvNY=` / `tQxJsMyFC6wBoUxNxt3abbEEruQF1M0O+0lFs+V2L28=` / `1uS7a2f9GDc9y2YYoOBowzos6DO5FbvGiy2/gZJFjZ0=` | 7,483,896 / 5,585,024 / 5,518,701 |
| Late Service create / baseline / closure | `bC3HYFTK10HeRfJQoG4LjWaSH+abHDr4Uyu/9+aSaw4=` / `t79LHGrndwrrHOfBeOr+YJPgiQitfxVndMQPEdZec+Q=` / `yF955rK/ejwErFn6RzmyXWvysI26gDKvJcKvrlya9Xo=` | 8,591,641 / 6,599,665 / 6,634,942 |
| Stress Check (6 trains x 3 itineraries, 4,096 possible assignments) baseline | `hJlsmSCj6cjP1BwnPQZuZNA2ukGHcEhXqYcCFdLhKe4=` | 10,870,705 |
| Harbor Peak create / baseline / closure (2026-12-12, heights 1,789,885–1,789,889) | `Uh50/TU8jJhTNrXtnBcEOT6rU8chKs30PXvu7WTriDA=` / `0Ulf5CTvnmundXoLxi/Hj8CNZoqmbZP69Qw7KbobL/g=` / `+U+/mPm+vp9DuO+uRvXXccCrKx2VJVSLK8T1k/1CskE=` | 13,563,411 / 9,602,719 / 9,866,921 |

## Tests

```sh
cd realm && gno test .
```

Covers the three seeded outcomes, all-cancel validity, invalid-input rejection,
owner-only writes, and deterministic tie-breaking.

## Limits, stated plainly

- Itineraries are published in advance; the realm picks among them, it does not invent routes.
- Two segments, 12 hourly slots, 6 trains — sized so exhaustive search stays bounded on-chain.
- Scenarios are fictional. The point is a verifiable decision record: inputs, closure, and the
  chosen timetable are all stored on-chain, so anyone can check the solver kept its word.
