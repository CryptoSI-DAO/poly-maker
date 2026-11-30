# poly-maker

A maker-only market-making bot for **Polymarket CLOB V2**, focused on political
markets. Single async process, local-file config, typed and
tested.

> [!NOTE]
> **Project status (2026-11-30, CryptoSI-DAO fork-in-place):** This repository is
> cloned for evaluation and is **planned to be used at a later date**. It is NOT
> currently deployed — no keys configured, no live orders. Evaluation plan: run
> `--paper` mode alongside our in-house Phase 0 harness (`/root/mm-paper/`),
> cross-check the two datasets for 1–2 weeks, then decide on a micro-live Phase 1
> with a dedicated burner wallet. See **"Deployment roadmap & capital guide"** below.

---

## Deployment roadmap & capital guide (CryptoSI-DAO)

How we intend to apply this bot — from pure paper to mainnet — with realistic
capital requirements. **Nothing here is a profit promise; every dollar figure is
a sizing suggestion, and the ladder is climbed only when the previous rung's
data justifies it.**

### Stage 0 — Paper (running now, $0 at risk)

Two independent paper harnesses feed each other sanity checks:

1. **This repo's engine:** `uv sync` → `uv run polymaker scan` → `uv run
   polymaker markets-add <slug>` → `uv run polymaker run --paper`.
   Full pipeline against the live feed, zero orders posted.
2. **Our in-house micro-harness** (`/root/mm-paper/`, systemd `mm-paper.service`):
   simple dual-book fair + tape-crossing fill simulation on 2 markets.

Cross-check rule: if the two disagree wildly about fills/fair value, the bug is
ours, not the market's. **Gate to Stage 1: 1–2 weeks of paper data showing
positive spread-capture after assumed fees, and the regime machine demonstrably
pulling quotes during news.**

### Stage 1 — Wallet proof (~$20–50 USDC)

Fund a **burner wallet** (fresh key, nothing else ever stored there) with a
small USDC balance on Polygon, wire `.env` (`PK`, `BROWSER_ADDRESS`), then:

```bash
uv run polymaker doctor       # wallet/env preflight — free
uv run polymaker livetest     # deep post-only order + cancel — free (no fill)
uv run polymaker moneydoctor  # rest + fill round-trip, auto-flattens — costs cents
```

This proves signing, order placement, and settlement end-to-end for pocket
change. **Gate to Stage 2: every check green, funds reconciled to the cent.**

### Stage 2 — Micro-live (~$200–500 USDC)

One or two liquid political markets, small quote sizes (`config.toml` caps),
daily-loss kill switch set to **2–3% of capital**. Expectation band for this
stage: **cents to a few dollars per day** from spread + rewards — the purpose
is process validation (fills, skew behavior, regime transitions, our own
reaction to a news EVENT), not income. Run for 2–4 weeks.
**Gate to Stage 3: sustained positive P&L including at least one survived
EVENT-regime drawdown, no kill-switch trips from bugs.**

### Stage 3 — Working scale (~$2,000–5,000 USDC)

5–10 liquid markets via the scanner's reward/rebate ranking. This is where
liquidity-rewards farming becomes measurable instead of anecdotal — practitioners
generally report meaningful daily rewards income **only** above this size, and
the pool share dilutes as more makers compete (rates are not guaranteed and
change over time — never extrapolate a good week).

### Stage 4 — Full deployment ($10,000+ USDC)

Neg-risk event-group caps become material; quoting a whole election board
delta-neutrally (the structural YES+NO pair-merge exit is the elegant part of
this engine) needs real collateral across correlated markets. Size so a worst-case
EVENT drawdown across all markets is survivable without emotional intervention.

### Capital mechanics (what the money actually does)

- All quotes are **USDC-collateralized bids** — working capital = the sum of
  posted bid notional. Quoting $50 YES + $50 NO on 8 markets commits ~$800.
- Trading on the CLOB is **gasless**; you only pay Polygon gas to fund/withdraw
  the wallet.
- Income = locked pair-edge (`1 − p − q` on merged fills) + spread capture +
  liquidity-rewards + maker rebates. Costs = adverse selection (the real one),
  rewards dilution, and the occasionally wrong fair value.
- **Undercapitalization failure mode:** caps bind → quotes fall out of the
  rewards band → you earn nothing. **Overcapitalization failure mode:** a news
  EVENT picks you off across every market at once. The ladder exists to find
  your real numbers between those two walls.

### Non-negotiables (any stage)

- Burner wallet only; keys never touch a machine that matters.
- `uv run polymaker cancel-all` is the panic button — know it before you need it.
- Jurisdiction/ToS check for bot trading on YOUR account before Stage 1.
- If the daily report surprises you, stop trading and read the journal before
  restarting. Surprise = model error, not noise.

---

> [!WARNING]
> Market making on Polymarket is competitive and can lose money. This is a
> reference implementation and a research harness, not a guaranteed-profitable
> product. Test in `--paper` mode first; go live with small size.

## What it does

- Discovers political markets via the **Gamma API** (seconds) and ranks them by
  reward + rebate income vs. volatility/spread risk.
- Maintains a live order book per token from the **market WebSocket**.
- Quotes **maker-only** — every order is post-only. Fair-value + inventory-skew
  strategy that posts BUY-YES and BUY-NO as a two-sided quote, with live
  volatility/toxicity estimation and a regime machine that pulls quotes during
  news events (see [Strategy](#strategy)).
- Reconciles a target quote set against live orders with churn tolerances; runs
  the exchange **heartbeat** dead-man switch; enforces risk caps and a daily-loss
  kill switch.
- Config, market selection, and state are **local files + SQLite**. An operator
  with the repo, a `.env`, and a funded wallet is a complete deployment.

## Install

Uses [uv](https://docs.astral.sh/uv/) and Python 3.12+.

```bash
uv sync --extra dev          # install deps + dev tools
uv run polymaker --help
```

## Configure

```bash
cp .env.example .env         # then edit two values:
```

- `PK` — the private key of your signer wallet
- `BROWSER_ADDRESS` — your Polymarket address (shown on the profile / developer page)

Everything else is TOML under [`config/`](config/):

- `config.toml` — wallet/engine/risk/execution settings
- `strategy.toml` — named parameter profiles (`political-longdated`, `political-hot`)
- `markets.toml` — the trade list (populated via the CLI below)

## Use

```bash
# 1. discover + rank political markets (writes to state.db)
uv run polymaker scan
uv run polymaker markets

# 2. add markets to the trade list
uv run polymaker markets-add <slug> --profile political-longdated

# 3. dry run: full pipeline against the live feed, no orders posted
uv run polymaker run --paper

# 4. preflight the wallet before going live
uv run polymaker doctor

# 5. self-tests: a deep post-only order (free), then a real fill round-trip (~cents)
uv run polymaker livetest      # place a deep post-only order + cancel (no fill)
uv run polymaker moneydoctor   # limit rest + market buy + market sell, auto-flattens

# 6. go live
uv run polymaker run

# ops
uv run polymaker status        # positions / open orders
uv run polymaker cancel-all    # panic button
```

## Architecture

```
market WS ─▶ OrderBook ─▶ (wake) ─▶ Quoter ─▶ strategy (pure) ─▶ reconcile ─▶ ExecutionGateway
user WS   ─▶ StateStore                                         RiskManager ┘   (post-only, heartbeat)
Gamma     ─▶ Catalog/scanner ─▶ SQLite            periodic REST reconcile ┘
```

One async event loop. The strategy layer is a pure function `(book, inventory,
params, clock) → TargetQuotes` — deterministic and unit-tested. The engine owns
all I/O and state around it; the `ExecutionGateway` wraps `py-clob-client-v2`
(which handles the V2 EIP-712 signing) and offloads its blocking calls to a
thread pool so the hot path never stalls. State (positions, orders, PnL, catalog)
lives in one SQLite file; raw WS/order events are journaled to `journal/` for
replay.

## Strategy

Maker-only, quoting both sides of each market as USDC-collateralized bids:

- **Fair value** — depth-weighted microprice off the live book, nudged by an
  EWMA of signed trade flow.
- **Quote construction** — reservation price `r = FV − skew(inventory)`;
  half-spread `δ = base + c_vol·σ + c_tox·toxicity`. Post **BUY-YES at `r − δ`**
  and **BUY-NO at `(1 − r) − δ`**. Because both legs are bids that sum below 1,
  a filled pair merges back to USDC at locked edge `1 − p − q` — a maker-only
  exit that never crosses the spread.
- **Inventory skew** — net position leans both quotes: long YES → bid YES lower,
  bid NO higher (acquire the offsetting leg). Size tapers as inventory approaches
  a soft cap, then the adding side is pulled entirely.
- **Volatility / toxicity** — realized-vol and per-fill markout (adverse
  selection) EWMAs widen the spread and shrink size in markets that pick us off.
- **Regime machine** — per market: `QUIET` (farm rewards in-band), `TRENDING`
  (lean + widen + half size), `EVENT` (sweep/jump detected → pull quotes, cool
  off), `REDUCE_ONLY` (inventory cap / near end date → exits only), `HALTED`
  (stale data / resolved / kill switch → cancel all).
- **Rewards + rebates** — quotes stay inside the liquidity-rewards band in QUIET;
  the market selector also scores the new maker-rebate program (a share of taker
  fees rebated to makers).
- **Risk** — per-market notional cap, neg-risk event-group worst-case cap, total
  exposure cap, daily-loss kill switch, WS-staleness halt.

Tune it all via profiles in `config/strategy.toml`.

## Develop

```bash
uv run pytest                 # unit suite (offline)
POLYMAKER_LIVE=1 uv run pytest tests/test_live_marketdata.py   # live WS integration
uv run ruff check src tests   # lint
uv run mypy src               # types (strict)
```

## Status

Implemented and live-verified end to end (auth → book → strategy → sign → post →
cancel): config, catalog/scanner, order book + analytics, strategy (FV,
vol/toxicity, regime, quoting), state store + lifecycle, execution gateway +
reconciler + heartbeat, market/user websockets, risk manager, merger (EOA path),
engine, CLI, paper mode, journal capture. 83 tests; ruff + mypy strict clean.

Not yet built: a replay backtester over the captured journals, and external data
feeds (polls / news / cross-venue). Merging through a Safe/proxy wallet routes a
tx via the relayer and isn't wired yet — until then inventory exits via limit
sells rather than merging.

## License

MIT
