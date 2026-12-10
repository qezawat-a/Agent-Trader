# Agent Trader

[فارسی](README_FA.md) · [Releases](https://github.com/qezawat-a/Agent-Trader/releases) · [Report an issue](https://github.com/qezawat-a/Agent-Trader/issues)

**An agentic AI futures-trading app for Android.**
A chat brain (any OpenAI-compatible LLM) that talks like a human, feels the market, and can
actually pull the trigger on a real Bitunix USDT-M futures account — paper trading by default,
live trading behind an explicit, armed-only switch.

[![Release](https://img.shields.io/github/v/release/qezawat-a/Agent-Trader?style=flat-square&label=release)](https://github.com/qezawat-a/Agent-Trader/releases/latest)
[![CI](https://github.com/qezawat-a/Agent-Trader/actions/workflows/release.yml/badge.svg)](https://github.com/qezawat-a/Agent-Trader/actions/workflows/release.yml)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.2.21-7F52FF?style=flat-square&logo=kotlin&logoColor=white)](https://kotlinlang.org)
[![Android](https://img.shields.io/badge/Android-23%2B-3DDC84?style=flat-square&logo=android&logoColor=white)](https://developer.android.com)
[![Bitunix](https://img.shields.io/badge/Bitunix-USD%E2%80%93M%20futures-F7931E?style=flat-square)](https://www.bitunix.com/api-docs/futures/)

---

## What it is

Agent Trader is a self-contained Android app (Kotlin + Jetpack Compose) that puts an LLM in
front of a real futures engine. You talk to it; it answers with numbers, notices when you are
stressed, and — when you ask — it inspects the account, runs the engine's tools and comes back
with what actually happened.

The trading side is not a toy: 37 strategies across six groups (Classic, Risk, Reversal,
Breakout, Trend, Additional) plus the exact-spec names from the strategy spec, a 15m + 1h
consensus gate, a TP/SL plan built around the **official** liquidation formula
(`Liq = Entry × (1 − 1/Leverage + MMR)`, MMR read from the tier table), signed REST calls
verified against the live Bitunix API, and a private WebSocket feed that streams balance,
position, order and TP/SL updates into the chat,
and a keyless public WebSocket market feed (tickers + price) that keeps engine prices live.

## Product preview

Agent Trader is designed as a dark, information-dense mobile cockpit:

- **Chat** turns natural-language requests into verified read-only facts or confirmation-gated actions.
- **Trade** exposes paper/live entries, position boards, orders, TP/SL and liquidation context.
- **Signals** explains strategy agreement, confidence and the exact gate that blocked a trade.
- **Control** manages engine lifecycle, scanning, reports, risk exits and notifications.
- **Settings** keeps provider, model, Bitunix credentials and PAPER/LIVE configuration in private app storage.

The release workflow produces installable debug and release APKs, an Android App Bundle when signing secrets are configured, and SHA-256 checksums. See [Releases](https://github.com/qezawat-a/Agent-Trader/releases) for published packages.

### Screenshots

| Control and risk | Signals |
|---|---|
| ![Control screen](docs/screenshots/control-paper.jpg) | ![Signals screen](docs/screenshots/signals.jpg) |

![Risk controls](docs/screenshots/control-risk.jpg)

These are real application screenshots from the packaged app. Values shown are illustrative PAPER-mode state, not trading advice.

## The four screens

| Screen | What it does |
|---|---|
| **Chat** | The brain. Ask anything or type a slash command — "why is there no signal?", "what is the confidence?" — and it answers with the real rows, not a guess. Live position/order/TP-SL events from the WebSocket feed arrive in the same thread. |
| **Trade** | One-tap entries: symbol chips, size slider, LONG/SHORT, per-position close, live price refresh. |
| **Signals** | The live signal board: every symbol's 15m and 1h verdict, how many independent signals agree, the confidence, and — when a symbol does not qualify — the exact gate that blocked it, with the per-strategy votes one tap away. |
| **Control** | Every switch and slider in one place: engine, trading, scanner, periodic report, **notifications**, leverage (1–200x, clamped per symbol), margin per trade (1–100%), report interval — plus scan / signals / funding / tiers / close-all / cancel-all / diagnose / repair. |
| **Settings** | LLM provider, key and model, the persona ("soul"), Bitunix API keys, margin and position mode, PAPER/LIVE switch. *Auto pick model* fetches what the key can see and chooses a default — free-tier (`:free`) models first, so it works with a zero-credit key. Any model id is accepted (nothing hard-capped); *List models* shows what the key can use. Every setting persists across restarts. |

Bottom navigation, a back arrow in the top bar, and the Android back button all work — the
start menu is never more than one tap away.

## What makes it different

1. **It acts, it doesn't just answer.** The model can call the engine with
   `<tool>status</tool>`, `<tool>funding</tool>`, `<tool>scan once</tool>` and friends. The
   app runs the command, feeds the real output back, and the model answers with facts.
2. **It has a sense of the market's stress.** Volatility, distance from the recent high,
   funding crowding and your own unrealized P&L are combined into a stress score
   (CALM → WATCH → STRESSED → PANIC) with plain-language drivers.
3. **It reads you.** Anxious, angry, exhausted, discouraged, euphoric, confused or focused
   — it acknowledges it once, briefly and honestly, then gets precise. No fake cheerleading.
4. **It repairs itself.** `/diagnose` ranks what is broken; `/repair` applies only the safe
   fixes (re-pick a working model, restart the trading loop, reconnect the feed, clamp
   leverage) and reports exactly what it changed.
5. **It was built against the real API.** Every endpoint was re-checked against the official
   Bitunix docs and the live exchange — which is how the app knows that `tickers` silently
   ignores symbol filters and that `mark_price` is not served at all.

## Install

Grab the APKs from the [Releases](https://github.com/qezawat-a/Agent-Trader/releases) page:

| Asset | What it is |
|---|---|
| `Agent-Trader-debug.apk` | Installable debug build (recommended for sideloading) |
| `Agent-Trader-release.apk` | Signed release build |
| `SHA256SUMS.txt` | Checksums — verify with `sha256sum -c SHA256SUMS.txt` |

## Quick start

1. **Settings → provider** — paste your LLM base URL and API key, then *Test provider*
   (it auto-picks a model the first time) or *Auto pick model* any time.
2. `/models` — the app probes the provider and picks a working model automatically
   (or `/set_model <name>`).
3. **Control → Engine on, Trading on** — paper mode. Watch the loop scan every 30s.
4. Optional: save your Bitunix API key + secret in Settings, then try
   `status`, `positions`, `funding`, `tiers`.
5. Only when you are confident: the **LIVE** switch. It refuses to arm without keys, and no
   live order is ever sent without it.

## Commands

**Agent (slash) commands**

| Command | Purpose |
|---|---|
| `/help` | Full command list |
| `/models` | List and auto-pick a working model |
| `/set_model <name>` | Choose the model |
| `/connect_provider <url> <key>` | Point the app at a provider |
| `/check_ai` | Provider reachability + model round-trip |
| `/price <symbol>` | Live Bitunix last price |
| `/soul`, `/add_soul <text>` | Show / set the persona |
| `/diagnose`, `/repair` | Self-diagnosis and safe auto-repair |
| `/autopsy`, `/verify` | Last failure analysis, engine health |
| `/code_review`, `/bug_fix`, `/simplify` | LLM-assisted engineering help |
| `/add_skill`, `/skill`, `/add_mcp`, `/mcp` | Skills and MCP servers |
| `/think`, `/memory`, `/clear` | Plan, notes, reset |

**Trader commands** (type them in chat, or use the Control/Trade screens)

`engine on|off` · `start trading` · `stop trading` · `scan on|off|once` · `status` ·
`balance` · `positions` · `positions history` · `orders` · `history orders` ·
`cancel orders` · `close position <SYMBOL>` · `close all` · `pnl` · `trades_history` ·
`funding` · `tiers` · `signals` · `settings trade` · `tpsl` · `mid management` ·
`report on|off|interval <min>` ·
`set leverage <1-200>` · `set risk <1-100>` ·
`set universe <BTCUSDT,ETHUSDT,…>` · `set timeframes <15m,1h,…>` (1m–1w, max 5) ·
`set scan top <3-50>` · `set min agree <1-21>` · `set min tf <1-100>` · `set min conf <1-100>` · `manual entry <SYMBOL> <long|short> <pct>`

**Risk manager & exits**

`set breakeven <pct>` (0 = off) · `set trail trigger <pct>` (0 = off) · `set trail distance <pct>` · `set sl <pct>` (0 = none) · `set max positions <1-20>` · `set guard <sec>` (0 = off) ·
`fire breakeven [SYMBOL]` · `fire trailing [SYMBOL]` (fire the stop move NOW — the ROI trigger is bypassed, but a stop is never widened)

Stop-loss is the user's own setting: `set sl <pct>` attaches a stop that many percent from the entry; `0` attaches none (a plain market order) — the app never invents a stop, a fraction of liquidation, or a volatility floor. The take-profit ladder (1R..4R) is sized on this distance and only exists when a stop is set.

The Control screen (the fourth window) holds every gate and exit control in one place: **Timeframes** (TF), **TF min %** (confidence per timeframe), **Min conf %** (combined confidence), **Auto TP/SL** (on/off — persisted), and the **Fire breakeven** / **Fire trailing** buttons. The Fire buttons act on the open position immediately: they bypass the ROI trigger only; the stop still never widens and the exchange still has to accept the trigger side of the current mark. The general **Settings** navigation stays in the bottom bar — it is not duplicated in Control.

The leverage an entry may use is checked against the symbol's **live tiered risk-limit table** (`get_position_tiers`): the tier the selected leverage maps to is the highest tier whose maximum leverage covers the selection, and the position value must stay within that tier's nominal cap — otherwise the entry is refused (fail-closed). PAPER mode simulates at the configured leverage.

## How the brain works

```
user message
   ├─ mood detection (anxious / angry / exhausted / ...)
   ├─ live context: mode, balance, positions, market mood
   └─ system prompt = persona + context + capabilities + tool protocol
            ↓
        LLM reply ─── contains <tool>…</tool>? ──► engine runs the command
            ↑                                                 │
            └──────────── second pass with the results ───────┘
```

The second pass is what makes it agentic: the model does not guess the balance or the open
positions, it asks the engine.

In LIVE mode the position context is read from REST on every turn, not from the private
WebSocket cache. The feed pushes only *changes*, so a position that closes while the socket
reconnects sends no removal and used to linger in the prompt. The cache is now reconciled
from every REST snapshot (reconnect, tick, `positions`, and the chat itself), the context
carries only the exchange's own fields, and the prompt forbids inventing a leverage, stop,
take-profit or PnL. `positions history` is explicitly labelled CLOSED — it never lists an
open position.

## Bitunix integration

Verified against the live API and the official docs (2026-11):

- **Signed REST** — `digest = SHA256(nonce + timestamp + apiKey + sortedQueryParams + body)`,
  `sign = SHA256(digest + secretKey)`; 8 req/s global throttle plus the per-endpoint
  limits the docs state; retries on 10001 / 10005 / 10006 / 10009 / 40007; keys never logged.
- **Orders** — `place_order` always sends the required `marginCoin`; `side` names the
  *position* (BUY opens long); `tradeSide` only in hedge mode; TP/SL attached with
  `MARK_PRICE` stop type and `MARKET` order type per project rule.
- **Market data** — kline (closed candles only, `endTime`+`limit` paging backwards, LAST/MARK
  price), tickers, trading pairs (precision, min volume, max leverage), funding rate and
  batch funding rates, depth (fixed gears `1|5|15|50|max`).
- **Account & risk** — account, available balance, per-symbol trading settings (margin mode
  and leverage are synced to the account before a live order), position tiers (risk bands),
  isolated-margin adjustment, leverage/margin/position mode.
- **Positions & orders** — pending/history positions, pending/history orders, order detail,
  flash close, close-all, cancel one / cancel all, batch orders, modify order.
- **TP/SL** — position-level and partial TP/SL (place, modify, cancel, pending, history).
  Of the four methods Bitunix documents (Position · Partial · Trailing · Account), the API
  exposes the first two: position TP/SL via `tpsl/position/place_order` and partial TP/SL
  via `tpsl/place_order` with `tpQty`/`slQty`. Trailing is implemented app-side (the risk
  manager rewrites the exchange SL), and account-level TP/SL has no endpoint.
- **Notifications** — autonomous events reach the status bar: positions opening/closing,
  SL/TP moves, breakeven steps, order updates and the periodic report. The Control screen
  has a toggle; Android 13+ asks for the permission at first launch (and again from the
  toggle). WS balance pushes and connection noise stay silent.
- **WebSocket** — `wss://fapi.bitunix.com/public/` for market channels and
  `wss://fapi.bitunix.com/private/` for account channels, app-level ping (Unix seconds)
  every 3s, one rate gate for every outgoing frame (≥210 ms apart, under the 5 msg/s cap),
  reconnect with backoff and resubscribe.
  In LIVE mode the app subscribes to `balance`, `position`, `order` and `tpsl` in a single frame.
  The public market feed runs in every mode (no keys needed): `tickers` (24h stats, last
  price) and `price` (market/index price + funding rate) for the whole universe, cached
  silently — public channels never spam the chat, and the engine prefers WS prices over
  REST quotes. All documented channel names are wired and ready:
  `tickers` / `ticker` / `price` / `trade` / `depth_books` / `depth_book1` / `depth_book5` /
  `depth_book15` on the public socket, and klines as `market_kline_*`
  (e.g. `1m→market_kline_1min`, `1h→market_kline_60min`, `1d→market_kline_1day`,
  `1w→market_kline_1week`, `1M→market_kline_1month`, `mark_kline_*` for MARK_PRICE).
  Push frames carry **no `op` field** — only `ch`/`ts`/`data` — so only a real `ping`/`pong`
  counts as a heartbeat; treating "no op" as a heartbeat silently drops the whole feed.

### Endpoint ↔ documentation parity

Every endpoint of the official OpenAPI set is implemented in
`bitunix/BitunixRest.kt` / `bitunix/BitunixWs.kt`, and every request carries the
parameter set the docs list for it — no more, no less.

| Group | Endpoints | Documented parameters, all sent |
|---|---|---|
| Market | `tickers`, `trading_pairs`, `depth`, `funding_rate`, `funding_rate/batch`, `get_funding_rate_history`, `kline` | `symbols`; `symbol`+`limit`; `symbol`; `symbol`+`startTime`+`endTime`+`limit`; `symbol`+`interval`+`limit`+`endTime`+`type` |
| Account | `account`, `change_leverage`, `change_margin_mode`, `change_position_mode`, `get_leverage_margin_mode`, `position_mode`, `trading_settings`, `adjust_position_margin` | `marginCoin`; `symbol`+`leverage`; `marginMode`; `positionMode`; `symbol`+`marginCoin`; `symbols`; `symbol`+`marginCoin`+`amount`+`side`/`positionId` |
| Position | `get_pending_positions`, `get_history_positions`, `get_position_tiers` | `symbol`+`positionId`+`subAccountId`+`includeSubAccounts`; `+startTime`+`endTime`+`skip`+`limit`; `symbol` |
| Trade | `place_order`, `batch_order`, `cancel_orders`, `cancel_all_orders`, `close_all_position`, `flash_close_position`, `get_order_detail`, `get_pending_orders`, `get_history_orders`, `get_history_trades`, `modify_order` | see `placeOrder` / `batchOrderItem` / `OrderRef` — every documented field, incl. `positionId`, `price`, `tpOrderPrice`, `slOrderPrice`, `clientId`, `queryCanceled`, `subAccountId`, `type` |
| TP/SL | `tpsl/place_order`, `tpsl/modify_order`, `tpsl/position/place_order`, `tpsl/position/modify_order`, `tpsl/cancel_order`, `tpsl/get_pending_orders`, `tpsl/get_history_orders` | `symbol`+`positionId`+`tp*`+`sl*` (+`tpQty`/`slQty` for partial); `orderId`; `side`/`positionMode` as int32; `startTime`/`endTime`/`skip`/`limit` |
| CopyTrading | `cp/asset/query`, `cp/asset/transfer-to-sub-account`, `cp/asset/transfer-to-main-account` | `amount`+`assetType` |
| WebSocket | `ping`, `subscribe`, `unsubscribe`, `login` + public/private channels | `op`+`args[{ch,symbol}]`; `apiKey`+`timestamp` (seconds)+`nonce`+`sign` |

Guards that mirror the docs: `place_order` needs `positionId` when `tradeSide` is
`CLOSE`, `get_order_detail` / `modify_order` need an `orderId` or `clientId`,
`cancel_orders` entries need one of the two, `batch_order` takes at most 5 orders and
`cancel_orders` at most 20, `depth` only accepts the documented gears, and every paged
endpoint clamps `limit` to the documented maximum.

### Quirks worth knowing (found by testing, not by reading)

| Quirk | Consequence |
|---|---|
| `tickers` used to ignore the `symbols` filter | Results are still filtered client-side, so `/price BTCUSDT` can never return another symbol's price (the filter is honoured again as of 2026-11) |
| `mark_price` / `index_price` are not served (404) | Mark and index price come from the single-symbol funding endpoint |
| Get Kline dropped `startTime` (changelog 2026-10-27) | The endpoint silently ignores it, so history pages backwards with `endTime` + `limit` only |
| `depth` only accepts `1`, `5`, `15`, `50`, `max` | Any other gear is rejected with 10008, so it is validated before the call |
| `trade` pushes carry the side in `s` | The symbol comes from the frame header — only `tickers` carries it per element |
| Push frames have no `op` field | Only a real `ping`/`pong` is a heartbeat; "no op" is a data push, not an ack |
| History positions return `{positionList:[…]}` | The array reader falls back to `positionList` / `list` |
| `realizedPNL` excludes fees and funding | Net result is `realizedPNL − fee + funding` |
| Quantities below the exchange minimum | Skipped, never silently upsized |
| Kline returns closed candles only | The forming candle is excluded by design |
| Leverage has no single account-wide max | The authority is each symbol's `maxLeverage` (up to 200x) |
| `Unable to resolve host "fapi.bitunix.com"` | This device has no DNS/connection, not a broken model. The loop retries and `/diagnose` says so; no model switch is needed |
| `Loop error: EOFException` | The connection dropped mid-response — the request was fine, the stream was cut. Reported once per window, not every cycle |
| `SKIP scan: the futures wallet is empty` | The Futures wallet holds nothing (funds in the Funding wallet do not pay for futures orders). Transfer funds, or trade paper: `set live off` |
| The chat stops replying and the balance stops updating | Two engine methods held the same monitor while doing HTTP — the signal board across ~30 REST calls, the balance across one. The chat and the balance queued behind each other. No lock is held across a network call any more, and the chat reads the cached board instead of triggering a sweep |
| The chat described a position that was already closed, with invented leverage/SL/PnL | The LIVE context now reads REST and carries only exchange-reported fields; the feed cache is reconciled from every snapshot, and `positions history` is labelled CLOSED |

## Trading logic

- 37 strategies: trend, reversion, breakout, reversal, risk filters plus the exact-spec names — Golden Cross 50/200 Enhanced Long, Death Cross 50/200 Enhanced Short, Vegas Tunnel Trend-Confirmed Bearish/Bullish, VWAP Breakdown Alert, Hammer Oversold Bounce, Morning Star Bullish Divergence, Shooting Star Overbought Alert, Dark Cloud Cover Death Cross, Bollinger Upper Band Breakout, Mid-Band MACD Cross, MA200 Cross MACD Confirm, TEMA Cross Above VWAP Confirm, DEMA55 Bullish Trend Follow, VWAP Bullish Confirmation, Three White Soldiers Trend Confirm.
- Trader commands typed in chat (`set universe …`, `set timeframes …`, …) are routed
  straight to the engine — they never depend on the LLM being alive. When the brain does
  call a tool, the chat shows a receipt line (`⚙️ set universe … → Universe set (3): …`),
  so a model can never fake a "Done".
- With the scanner on, the universe you set **is** the candidate pool: it is ranked by
  24h volume internally — exchange-wide top-volume names never leak into the board.
- Nothing is hard-capped: the scanner universe, the timeframes (the official docs
  list exactly 1m/5m/15m/30m/1h/2h/4h/6h/8h/12h/1d/3d/1w/1M — max 5, case-sensitive:
  `1M` is one MONTH — plus `3m`, undocumented but verified live on the endpoint),
  the scan depth and all three
  signal gates are yours to change — in chat (`set …`), on the Control screen, or by
  asking the agent (it can read the config with `settings trade` and edit it for you).
  Everything persists across restarts.
- A **signal** is the verdict of 37 strategies over your configured timeframes
  (default 15m + 1h): each timeframe needs at least **3 independent signals
  agreeing at ≥60%**, both timeframes must point the same way, and their combined
  confidence must be **≥70%** (all three gates are configurable). "Independent" means
  the *market view*, not the name: a hammer and a "hammer oversold bounce" read the same
  candle, so together they count once — three copies of one view cannot open the gate.
  Anything less is reported as *no trade*, with the failing
  gate named (both in chat and on the Signals screen).
- The periodic report includes the top signals, not just balance and P&L.
- TP/SL plan: partial TP ladder 1R–4R at 25% each (sized on the configured SL distance, and
  only built when one is set), plus a user-configured risk manager: SL (`set sl <pct>`, none by
  default), breakeven (SL moves to entry) and a trailing stop behind the best price.

### Risk manager

Every value is user-changeable — in chat, on the Control screen ("Risk manager & exits"),
or by asking the agent:

| Setting | Default | What it does |
|---|---|---|
| `set breakeven <pct>` | 25% | Once ROI reaches it, the stop moves to entry (0 = off) |
| `set trail trigger <pct>` | 40% | Trailing starts once ROI reaches it (0 = off) |
| `set trail distance <pct>` | 25% | Trailing keeps this much ROI behind the best price |
| `set sl <pct>` | **0 (none)** | Stop distance from the entry, % of price. 0 = no stop (a plain market order) |
| `set max positions <1-20>` | 3 | Blocks new paper entries at the cap |
| `set guard <sec>` | 300s | Minimum seconds between two entries (0 = off) |

The risk manager gates **every** entry path: the scanner, manual entry and one-tap live
orders. When a stop moves, it **only ever tightens** (paper and live), and both paper
and live moves announce themselves in chat and in the status-bar notifications
(`Breakeven BTCUSDT: SL moved to entry …`, `SL moved to 100.3060 — Trailing BTCUSDT (ROI 8.1%)`).
Live positions are managed mid-trade every tick (`mid management`): the engine reads each
position's mark price, applies breakeven/trailing, and updates the exchange stop with
`modify_position_tpsl`. Management keeps running while the engine is on — switching
**trading** off stops new entries, it does not abandon the positions that are already open.
`riskBlock()` checks guard interval → max open positions before any entry; `tpsl_history`
and `settings trade` always show the current configured values.
- **The position size is the size you set.** `set risk <pct>` (or the "Margin per trade"
  slider) is the share of the **free** balance one position may use — the balance minus the
  margin the open positions hold, which is the exchange's own `available` field. PAPER and
  LIVE use the same rule, the paper book reserves the margin like the exchange does, and
  nothing shrinks the size behind your back: the number of open positions is capped
  separately (`set max positions`), and every entry line prints the margin it committed.
- LIVE entries check the selected leverage against the symbol's own tiered risk-limit table
  (`get_position_tiers`), which carries per tier: the nominal-value range, the **maximum
  leverage** the tier allows and the **maintenance margin rate** that applies there:

  | tier | notional | max leverage | MMR |
  | --- | --- | --- | --- |
  | 1 | 0 – 100 000 | 200x | 0.30% |
  | 2 | 100 000 – 400 000 | 150x | 0.40% |
  | 3 | 400 000 – 1 000 000 | 100x | 0.50% |
  | 4 | 1 000 000 – 4 000 000 | 75x | 0.65% |
  | 5 | 4 000 000 – 10 000 000 | 50x | 1.00% |

  Per the official rules, the tier of a position is **calculated from the leverage the user
  selects** — the highest tier whose maximum leverage covers the selection. The engine reads
  that tier from the live table, so the MMR used for the liquidation math is the tier's rate,
  and the position value must stay within the tier's nominal cap or the entry is refused
  (fail-closed — the exchange would reject such an order anyway). There is no clamp the app
  derives by itself and no volatility-based leverage derivation: the selected leverage stands
  unless the tiered risk limit says otherwise.
- **The liquidation math is the exchange's own.** Bitunix liquidates at
  `Liq = Entry × (1 − 1/Leverage + MMR)`, so the maintenance margin rate is read from
  `get_position_tiers` and subtracted from the room — at 75x with MMR 0.65% the real room is
  0.68%, not the 1.33% a naive `entry/leverage` suggests. The stop is triggered on
  **MARK_PRICE** (the same series the exchange liquidates against), so a fast move cannot
  jump past the stop to the liquidation price.

## Development

The repo builds with standard Gradle (no wrapper checked in; CI installs Gradle 8.14.3):

```bash
gradle :app:testDebugUnitTest   # JVM unit tests
gradle :app:assembleDebug       # app/build/outputs/apk/debug/app-debug.apk
gradle :app:assembleRelease     # signed when KEYSTORE_* env/secrets are set
```

Versions: AGP 8.13.2 · Kotlin 2.2.21 · Compose 1.11.2 · Material3 1.4.0 · compileSdk 36 ·
minSdk 23 · JDK 17.

Two workflows run on GitHub: **CI** (every push and pull request) checks that the root
`src/` mirror is in sync with `app/src/main` and runs the unit tests; **Release APK**
(tag `v*`) additionally builds and publishes the signed APKs with checksums.

Release signing uses repository secrets: `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`,
`KEY_PASSWORD`. Pushing a tag `v*` (or running the *Release APK* workflow) builds the APKs,
runs the unit tests and publishes a GitHub release with checksums.

## Project layout

```
app/src/main/kotlin/com/bitunix/agenttrader/
├── agent/      AgentBrain (prompt, mood, tools) · SelfRepair · ModelClient · CommandRouter
├── bitunix/    BitunixRest (signed REST) · BitunixWs (public + private feed)
├── trader/     Engine (paper/live) · Signals (37 strategies) · MarketMood
├── ui/         Control + Trade surfaces
├── util/       Format (locale-independent number formatting)
└── MainActivity.kt
```

The project is carried twice on purpose: the canonical module lives in `app/` (what Gradle and
CI build), and the root `src/` mirrors it byte-for-byte for on-device CodeAssist builds
(`module.toml` points there). Keep both in sync when editing — CI fails the build when they
drift.

## Safety

- Paper mode is the default; LIVE requires real Bitunix keys **and** an explicit toggle.
- The LIVE switch refuses to arm without credentials.
- LIVE never shows the paper balance: every account line reads the exchange (WS push or
  30s REST refresh) and says `unavailable (exchange)` until it answers. Paper values are
  always labelled `(paper)`, so the two accounts cannot be confused.
- No live order is sent without the LIVE toggle, and the brain is instructed never to open or
  close a position that the user did not explicitly ask for.
- The brain's authority is enforced in code, not in the prompt (`ToolPolicy`): read-only
  tools run freely; every tool that moves money, changes risk or starts/stops the engine
  opens a one-tap confirmation before anything is executed, and the engine answers with a
  receipt (`⚙️` ran, `⚠️` failed, `🔒` blocked) — a model can never report an action it
  was not granted.
- Quantities below the exchange minimum are skipped, never upsized.
- API keys are never printed, logged or written into the chat.

## Persistence

Your setup survives restarts: provider URL/key, model, soul, Bitunix keys, PAPER/LIVE,
leverage, margin per trade, engine/scanner/report switches and the report interval are
stored in the app's private SharedPreferences. The only thing that is deliberately NOT
restored is the trading loop — after a restart you tap *Trading* to start trading again.

## Roadmap

- Place the 1R–4R ladder as real partial TP/SL orders after a live fill.
- Persistent agent tasks, schedules, alerts and a searchable trade journal.
- Generated typed tools for every documented Bitunix endpoint with schema-drift tests.
- Strategy backtesting harness over the paged kline history.
- Optional sandboxed on-device code editing: the brain proposes a patch, applies it and runs
  the build + tests before accepting it.

## Disclaimer

Trading futures is risky. This is an experiment, not financial advice, and it comes with no
warranty of any kind. Verify every endpoint and parameter yourself before sending real orders.
