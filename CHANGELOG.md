# A+ Confluence Engine [Crypto] — Changelog

Engine B (Structure + Entry + Score). Pair with TFO ICT Killzones for the
Time/Liquidity engine if you want both layers visible separately.

## v2.5.1 — "Review Fixes"

- **APPROACHING alert wired**: the "Alert on APPROACHING setup" toggle was dead
  code in v2.5.0 — it only had an `alertcondition`, never an `alert()` call, so
  the dynamic-alert path never fired. Now fires on close, rising edge.
- **iFVG retention fixed**: pruning kept the *oldest* iFVGs and deleted the
  newest (insertion order was inverted vs the prune direction). Now keeps the
  newest, matching every other zone array.
- **Killzone boxes per-session**: each session store tracks its own box.
  Previously, overlapping enabled sessions resized each other's boxes (the
  "ongoing" update blindly grabbed the most recently created box).
- **OB detection decoupled from display**: Order Blocks are always detected and
  feed the score / targets / breakers; "Show Order Blocks" only draws the
  boxes. Previously turning the visual off silently degraded scoring.
- **MTF dashboard lower-TF guard**: columns whose TF is below the chart TF show
  "n/a" — `request.security` to a lower TF returns one arbitrary intrabar
  sample and is not a valid bias read.
- **MSS CHoCH-only filter** (optional, group 15, default OFF): veto 3
  historically stamped on ANY internal break (BOS included) while the docs said
  CHoCH. Default keeps prior behaviour; turn ON to require a true reversal.
- **Entry picker side check**: the entry FVG must be on the pullback side of
  current price (below close for longs, above for shorts). Previously a long
  could be assigned a resting limit above market.
- **OB fallback guarded**: removed the raw `high[offset]`/`low[offset]`
  fallback that could throw beyond available history — the OB is skipped
  instead.
- **Regime warmup**: `na` ADX (warmup bars) no longer reads as chop/BLOCKED.
- **Stop-width cap is an input** (group 9, default 2.0×ATR — was hardcoded).
- **JSON v2**: schema version field (`"v"`), `at_071` / `at_ote` / `add_ok`,
  `vetoes` / `boosters` counts, `sweep_bars_ago`. Do not mix v2.5.0 and v2.5.1
  rows in one analysis — filter on `"v"`.
- Dead code removed: unused HTF tuple slots (`time[3]`), `Trailing.barIdx`.

## v2.5.0 — "Correctness + Measurement"

Correctness release, NO scoring-logic changes.

- **Lookahead idiom unified**: daily/weekly refs, HTF bias reads, and the MTF
  dashboard now use `lookahead_on + [1]` (= last COMPLETED HTF bar) — the same
  idiom the HTF FVG calls already used. Under the old `lookahead_off + [1]`,
  historical bars read a value one HTF bar STALER than realtime, so bar replay
  disagreed with live behaviour for the daily-sweep veto and the HTF bias gate.
  Live behaviour is unchanged; history now matches it. ⚠ Historical signals MAY
  change vs v2.4.2 — that is the fix working.
- **HTF ATR leak fixed**: the HTF FVG size filter read the still-forming HTF
  bar's FINAL ATR on historical bars (lookahead leak) but a drifting value in
  realtime. Now `[1]`-offset: last completed HTF bar's ATR in both.
- **Breaker state expiry**: a RETESTED breaker now also dies on a full close
  back through it, and every breaker expires `sweepLookback` bars after it
  formed. Fixes the latched veto-3 pin where a stale retested breaker could
  keep a setup "valid" indefinitely.
- **JSON alerts** (opt-in, group 11): machine-readable confirmed-setup payload
  with the full component breakdown — point it at a webhook and every fire
  lands in a database. This is the forward-test dataset.
- **Candle-pattern tags** (metadata only, NOT scored): the trigger bar is
  tagged engulfing / hammer / shooting-star / tweezer in the JSON payload.
  Promote a pattern to the score only if the forward-test data earns it.

## v2.4.2

Review fixes (no scoring-logic changes):

- **Bias-filter TFs decoupled**: the optional HTF bias gate follows the mode
  preset on its own TFs (`effBiasHtf*`), so editing the FVG TF dropdowns no
  longer silently moves the bias gate.
- **Perf**: the two HTF-FVG layers use ONE tuple security call each (was 3).
- **Memory**: parsed H/L/T arrays are capped (front-pruned) so they no longer
  grow unbounded on long histories.
- **Doc**: corrected the stale SMT tooltip (score is fixed /7, not /11).

## v2.4.1

- HTF FVG TF dropdowns were ignored in preset modes (they only applied in
  Manual). Added "HTF FVG TFs follow the mode preset" toggle — turn it OFF to
  use your own HTF FVG 1/2 timeframes while staying in any mode.

## v2.4

Three OPTIONAL anti-fakeout filters (default OFF; backtest each one solo):

- **Displacement-confirmed MSS**: the CHoCH/breaker break candle must have a
  body > N×ATR (momentum / institutional intent), or the MSS doesn't count.
- **Regime / no-chop**: suppresses validity when ADX is below a threshold
  (ranging market) — fakeouts cluster in consolidation. Shows BLOCKED·chop.
- **Sweep-rejection quality**: the sweep candle must show a real rejection wick
  (wick ≥ N×body) or the sweep isn't counted.
- All three are in group 15 and are gates, not score points.

## v2.3

Coverage / "never miss":

- **MTF dashboard**: separate, toggleable table showing bias + a "watch" flag
  per timeframe (default 5m/15m/1h/4h). Lightweight per-TF read, not the full
  engine.
- **Auto-mode**: optionally auto-selects the preset (Scalp/Day/1H/Swing) from
  the chart's timeframe.
- **APPROACHING alert**: fires when a setup is one confluence away (2 of 3
  vetoes) so you can pre-place the limit.

## v2.2

Multi-timeframe structure:

- **HTF FVG-2**: a second higher-TF FVG layer (e.g. 15m chart shows 1H + 4H
  FVGs), own color, fed into the entry picker + FVG↔OB booster.
- **Optional dual-HTF bias filter**: Off / 4H required / 1H & 4H required /
  1H or 4H. Non-repainting; gates V1 on top of the chart bias. Default Off.
- **Presets**: added "Scalp (5m)" and "1H (fast swing)" to the mode dropdown.
- MSS (entry trigger) stays on the chart TF by design; OB unchanged.

## v2.1

Per-feature color customization (group "10b"): chart FVG, HTF FVG, iFVG, OB,
breaker, premium/discount/equilibrium/OTE, killzones, and daily/weekly levels
all get their own colors. Transparency still via "Box transparency". No
logic/scoring changes.

## v2.0

LEAN model: fewer, higher-signal confluences.

- **Score is /7**: 3 vetoes (bias · sweep-of-pool · MSS) + 4 boosters
  (FVG↔OB · location · directional · session timing).
- **R:R and stop are filters** (gate the TAKE action), not score points.
- **Hybrid BTC guard** (ETH/SOL): opposed = hard veto; neutral = allowed;
  aligned = feeds the directional booster. Auto-off when charting BTC.
- **Mode-aware**: Day → bias TF 4H, R:R≥2; Swing → 1D, R:R≥3; Manual → inputs.
- **Session timing**: booster fires on the FULL session of the sweep, not only
  the narrow killzone.
- Grades: A++ =7 · A+ =6 · A =5 · B =valid-but-weak · WAITING / BLOCKED.

## v1.9

Score reads as a letter grade (A++ / A+ / A / B / WAITING). Underlying math
unchanged — purely a relabel.

## v1.8

Setup Card cleanup: "Compact" (default, 6 rows) vs "Full" (11-row breakdown).

## v1.7

SMT divergence booster: bullish/bearish divergence vs a correlated asset
(default BTC). Non-repainting (rolling window uses [1], stamped on confirmed
bars). Score scale was dynamic /12 with SMT on, /11 off (superseded by v2.0's
fixed /7).

## v1.6

- B7 R:R targets the opposing daily/weekly level too (PDH/PWH for longs, etc.).
- B9 discount/premium satisfied by EITHER the swing equilibrium OR the
  prior-day 50%.
- Breaker retest must penetrate to the breaker midpoint (was: touch the edge).
- Card "Target" row tags the target source (swing / OB / daily).

## v1.5

- **Breaker block**: an OB that price closes through flips polarity; its retest
  is an alternate satisfier of veto 4 alongside CHoCH. BRK stops sit at the far
  side of the breaker.
- **Daily/weekly reference levels**: PDH/PDL/PWH/PWL + prior-day 50% drawn and
  wired into the score (pools + sweep sources).
- **Strong-daily-close bias**: optional veto-1 mode.
- **0.71 anchor** (FMES) and **-0.27 TP1 extension** (display only).

## v1.4

- Killzone decoupled from confluence: V3 became a pure liquidity-sweep veto;
  the KZ stamp demoted to a booster.
- Premium/discount and OTE scored; FVG entry picker made PD/OTE-aware.
- Stack/add-on gate; score rescaled to /11 (superseded).

## v1.3 and earlier

Rising-edge alert guard, HTF-ATR FVG size filter, per-side OB caps, iFVG
mitigation, direction-aware OTE band.
