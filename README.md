# token-radar-01

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/andioet/token-radar-01/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/andioet/token-radar-01/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Token launch radar: every pre-token DeFi protocol in the sealed DefiLlama snapshot, ranked by what its token would be worth if the protocol's record stayed as it is — with the value fitted on the market, not asserted.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json>
```

`main.ts` (Node 22, standard library only) reads the snapshot, scores every rankable pre-token protocol, and writes `board.json`, `data.js`, `dashboard/` and `screenshots/` plus `dossier.json` to the output directory. It runs twice and writes the same bytes both times.

## The model (radar-2 "curve-fit")

```
log(market cap) = 6.965 + 0.522 × log(TVL)
implied value   = exp(6.965 + 0.522 × ln TVL)
80% interval    = implied ÷ 11.43 to implied × 11.43
```

Fitted on the snapshot's **128 traded protocols** (every protocol with a market cap). No protocol name is ever special-cased: the same function scores every row.

### Blind validation (the numbers, not the claim)

| Test | Result |
| --- | --- |
| Fit (R²) | 0.194 |
| Leave-one-out, median \|log error\| | **1.223** |
| Walk-forward, 5 listing-date cutoffs, median | **1.125** |
| Flat median multiple (baseline), LOO | 1.582 |
| Flat 0.25× (starter model), LOO | 1.591 |
| Improvement over the baseline | **22.7%** |
| Conformal 80% interval, blind coverage | **103/128 = 0.80** |

### Terms tested and rejected (two-blind test)

Every added term made **both** blind tests worse, so the board prices on the fitted curve alone:

| Term | LOO | Walk-forward |
| --- | --- | --- |
| 7-day growth | 1.325 | 1.166 |
| maturity (age / 1095) | 1.315 | 1.749 |
| growth + maturity | 1.344 | 1.810 |
| chain count | 1.303 | 2.052 |
| log age | 1.345 | 1.614 |
| per-category intercepts | 1.372 | — |

Growth even fits with a negative coefficient (−3.7): recent growth predicts a *lower* market cap, so it is mean reversion, not signal. The category effect is noise. The curve-only row is LOO **1.223**, walk-forward **1.125**.

## The board

- **198 rows**: every rankable pre-token protocol — the 40-protocol watchlist is the floor, never the ceiling (20 more above the $50M floor, 138 below it).
- **416 live-token protocols** set aside with the market's own values, never mixed into the ranking.
- **144 excluded** pre-token protocols, each with its reason: wrapped, staked and bridged products of tokens that already trade (28 Bridge, 15 Canonical Bridge, 38 Liquid Staking, 3 Liquid Restaking, 2 Restaked BTC, 5 wrapped/staked names), 42 centralized exchanges, 11 versioned pools. WBTC is Bitcoin on Ethereum, not a protocol still waiting on a launch — the board never ranks it.
- Coverage: 198 + 416 + 144 = **758**, every protocol in the snapshot accounted for.
- Each row carries its 80% interval, its cohort token rate (context only, never ranked on), a farm/thin/skip verdict from the pessimistic (P10) end of its interval, and a six-step farm plan with costs and times.
- The dashboard recomputes the board's claims in the browser (integrity strip: watchlist coverage, ranks 1..N, sort order, implied value from the formula, coverage total) and shows PASS/FAIL.

## The dashboard

Static page, no network: `dashboard/index.html` + `app.css` + `app.js` read `data.js`. Board (sortable, filterable), detail view per protocol, live-token view, coverage audit, validation panel, and a farm portfolio planner (top N by P10 value, total capital, combined P10).

## Reproduce the validation

`model_harness.py` (in the work directory, not the entry) refits the curve and runs the leave-one-out, walk-forward, conformal and ablation tests against the sealed snapshot. The fitted constants in `lib/model.ts` are its output.

---

<sub>Entered on [make.fun](https://make.fun/?ref=c3aget92&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
