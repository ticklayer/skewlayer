---
name: skewlayer
description: "Real-time multi-venue prediction market arbitrage, Dutch book, stale quote, settlement-rule diff, and equal-payout hedge execution terminal across Kalshi, Polymarket, and Opinion via stateless MCP (/mcp) and dual-format Markdown."
version: "3.0.0"
homepage: "https://skewlayer.com"
mcp_endpoint: "https://skewlayer.com/mcp"
---

# SkewLayer — Prediction Market Arbitrage & Rules-Diff Skill

SkewLayer (`https://skewlayer.com`) monitors live cross-venue prediction market orderbooks across **Kalshi**, **Polymarket**, and **Opinion**, computing exact fee-adjusted taker and maker-taker arbitrage spreads, multi-outcome Dutch books, numeric monotonicity ladder violations, cross-venue lead-lag stale quotes, empirical Brier calibration scores, and settlement-rule divergence audits.

## 1. Zero-Auth Remote MCP Server (`POST /mcp`)

Connect directly over HTTP using JSON-RPC 2.0 (protocol version `2025-03-26`). No API key, OAuth login, or stateful SSE session is required for standard snapshot tools.

### Antigravity (`mcp_config.json`)

```json
{
  "mcpServers": {
    "skewlayer": {
      "serverUrl": "https://skewlayer.com/mcp"
    }
  }
}
```

### Codex (`~/.codex/config.toml`)

```toml
[mcp_servers.skewlayer]
url = "https://skewlayer.com/mcp"
```

### Claude Code

```bash
claude mcp add --transport http skewlayer https://skewlayer.com/mcp
```

### Cursor (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "skewlayer": {
      "url": "https://skewlayer.com/mcp"
    }
  }
}
```

### Direct JSON-RPC 2.0 Connection

- **Endpoint**: `POST https://skewlayer.com/mcp`
- **Headers**: `Content-Type: application/json`, `Accept: application/json`
- **Cache Policy**: `Cache-Control: no-store`, `X-Robots-Tag: noindex, nofollow`

### Available MCP Tools (7)

| Tool | Purpose | Parameters |
| --- | --- | --- |
| `get_top_arbs` | Ranked cross-venue binary arbs (taker or maker-taker) | `category?` (`economics\|politics\|sports\|crypto\|tech\|weather\|culture`), `mode?` (`taker\|maker_taker`), `minNetArbPct?` (number), `maxDaysToExpiry?` (number), `minSafetyGrade?` (`A+\|A\|B\|C\|D\|F-TRAP`), `limit?` (integer, default 10), `live_sweep?` (boolean) |
| `get_event_arb` | Full pair quotes, `$100/$1k/$10k/$25k` L2 depth clips, APY, and rules diff | `eventSlug` (string, required), `notionalUsd?` (number), `live_sweep?` (boolean) |
| `scan_dutch_books` | Multi-outcome cross-venue Dutch books and monotonicity ladders | `category?` (CategoryId), `includeMonotonicity?` (boolean), `limit?` (integer) |
| `get_stale_quotes` | Cross-venue lead-lag repricing alerts and top-3c book imbalances | `minVelocityPct?` (number), `limit?` (integer) |
| `get_rules_diff` | Settlement safety score (0-100), letter grade, oracle pair, expiry delta, danger clauses | `eventSlug` (string, required) |
| `compare_venues` | Head-to-head spreads, 24h volume, shared arbs, and 24h Brier scores | `venueA` (`kalshi\|polymarket\|opinion`, required), `venueB` (required), `category?` (CategoryId) |
| `simulate_arb_execution` | Bot-ready equal-payout contract counts, per-leg USD splits, fees, payout, `/execute` URL, and Polymarket builder hints | `eventSlug` (string, required), `notionalUsd` (number, required), `mode?` (`taker\|maker_taker`) |

### Example Tool Call (`tools/call`)

```bash
curl -sS -X POST https://skewlayer.com/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "tools/call",
    "params": {
      "name": "get_top_arbs",
      "arguments": {
        "mode": "taker",
        "minSafetyGrade": "B",
        "limit": 5
      }
    }
  }'
```

### Example Hedge Simulation (`simulate_arb_execution`)

```bash
curl -sS -X POST https://skewlayer.com/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{
    "jsonrpc": "2.0",
    "id": 4,
    "method": "tools/call",
    "params": {
      "name": "simulate_arb_execution",
      "arguments": {
        "eventSlug": "fomc-rate-cut-jun",
        "notionalUsd": 1000,
        "mode": "taker"
      }
    }
  }'
```

## 2. Dual-Format Markdown Content Negotiation (4,500+ Routes)

Every content route on `skewlayer.com` (`/`, `/arb`, `/arb/:eventSlug`, `/dutch`, `/dutch/:eventSlug`, `/skew/stale-quotes`, `/skew/movers`, `/skew/traps`, `/calibration`, `/series`, `/series/:slug`, `/market/:venue/:slug`, `/category/:cat`, `/category/:cat/arbs`, `/compare/:pair`, `/venues/:venue`) natively supports **RFC 9110 `Accept` negotiation** and **`?format=md`**:

```bash
# Via RFC 9110 Accept header
curl -sS -H 'Accept: text/markdown' https://skewlayer.com/

# Via explicit query override
curl -sS 'https://skewlayer.com/arb?format=md'
```

### Markdown Contract & Caching

- **Numeric YAML Frontmatter**: Every Markdown response begins with valid YAML frontmatter containing unquoted numeric fields (`net_arb_pct`, `net_arb_taker_pct`, `net_arb_maker_taker_pct`, `annualized_apy_pct`, `excess_apy_vs_tbill_pct`, `fee_drag_pct`, `executable_depth_usd`, `rules_risk_score`, `rules_safety_score`, `expiry_delta_hours`, `cache_ttl_sec`), `rules_grade`, `indexable`, and `execution_hints`.
- **JSON-LD Parity**: Every Markdown response ends with a fenced ```` ```json ```` block whose `@graph` is deeply identical to the HTML page's `<script type="application/ld+json">`.
- **Conditional Polling**: Responses emit distinct weak `ETag` values per format (`Vary: Accept`) and `Cache-Control: public, max-age=30, stale-while-revalidate=300, stale-if-error=600`. Send `If-None-Match: <etag>` to receive `304 Not Modified`.
- **On-Demand L2 Sweeps**: `GET /api/sweep/top` and `GET /api/sweep/:slug` return 5-second edge-cached JSON sweeps (`max-age=5`).

## 3. Paid Live Sweeps: x402 Base USDC, MPP & Pro API Auth

Real-time uncached orderbook sweep endpoints (`GET /api/v1/live/*`) and `paidTool` MCP calls with `"live_sweep": true` support **Pro API Bearer keys**, **x402 Base USDC micropayments** (`eip155:8453`), and **MPP (Machine Payments Protocol)**:

```bash
curl -sS https://skewlayer.com/api/v1/live/top \
  -H 'Authorization: Bearer <pro_key>'
```

When paywall enforcement is active and no valid credentials are supplied, SkewLayer returns `HTTP 402 Payment Required` with `WWW-Authenticate: Payment ...`, x402, and MPP challenge headers. Retry with `X-PAYMENT` / `PAYMENT-SIGNATURE` (x402) or `Authorization: Payment <token>` / `X-MPP-RECEIPT` (MPP).

## 4. Equal-Payout Hedge Execution (`/execute` & `/go/:venue`)

Cross-venue binary arbitrage requires buying equal contract counts `N` on complementary legs (e.g., `YES` on Venue A at `p_A` and `NO` on Venue B at `p_B`) so guaranteed settlement payout is `$1.00 * N` regardless of outcome:

- **Total Cost**: `C = N * (p_A + p_B) + F_A(N, p_A) + F_B(N, p_B)`
- **Kalshi Taker Fee**: `ceil(0.07 * N * p * (1 - p) * 10000) / 10000` (Maker = `0`)
- **Polymarket Global CLOB Taker Fee**: `N * r_market * p * (1 - p)` read from live per-market `feeSchedule` metadata (Maker = `0`; category fallback: Crypto `0.07`, Sports/Macro/Weather/Culture `0.05`, Politics/Tech `0.04`).
- **Net Arbitrage %**: `(N - C) / C * 100`
- **Annualized APY**: `NetArb% * 365 / max(daysToExpiry, 0.25)`

### Execution Routes (Isolated `no-store`, `noindex, nofollow`)

- **Interactive Hedge Ticket**: `https://skewlayer.com/execute?event=<eventSlug>&notional=1000&mode=taker`
- **Venue Deep Links**: `https://skewlayer.com/go/kalshi?slug=<slug>`, `https://skewlayer.com/go/polymarket?slug=<slug>`, `https://skewlayer.com/go/opinion?slug=<slug>`

## 5. Agent Safety Checklist Before Sizing

1. Check `rules_grade` and `rules_safety_score` via `get_rules_diff` or frontmatter before executing; avoid `D` / `F-TRAP` pairs where oracle divergence (`OFFICIAL_GOV` vs `UMA_OPTIMISTIC`) or `expiry_delta_hours` creates settlement mismatch risk.
2. Verify `executable_depth_usd` and `fillPct` at your target clip size (`$100`, `$1k`, `$10k`, `$25k`) via `simulate_arb_execution`.
3. Never assume missing values (`—`) equal zero; treat `indexable: false` or stale snapshots (`> 300s`) as degraded and trigger a fresh sweep before routing orders.

## 6. Sibling Terminal — SpreadLayer (Crypto Perps & Bridges)

For real-time crypto perpetual futures funding rates, cross-exchange spreads, DEX liquidity, and cross-chain bridge routing with identical dual-format Markdown + MCP conventions, see **SpreadLayer**: [https://spreadlayer.com](https://spreadlayer.com).
