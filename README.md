# SkewLayer — Zero-Auth Remote MCP & Dual-Format Prediction Market Terminal

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-ticklayer-skewlayer-b6d1f11e/badge.svg)](https://www.tensorblock.co/mcp/servers/github-ticklayer-skewlayer-b6d1f11e)

[![SkewLayer MCP server](https://glama.ai/mcp/servers/ticklayer/skewlayer/badge)](https://glama.ai/mcp/servers/ticklayer/skewlayer)

Browse tools, inspect the quality score, or test SkewLayer online with MCP Inspector on its [Glama MCP Server listing](https://glama.ai/mcp/servers/ticklayer/skewlayer).

**Live Terminal:** [https://skewlayer.com](https://skewlayer.com) · **Remote MCP:** `https://skewlayer.com/mcp` · **Agent Index:** [llms.txt](https://skewlayer.com/llms.txt) · **Skill:** [skill.md](https://skewlayer.com/skill.md)

Real-time cross-venue prediction market arbitrage across **Kalshi**, **Polymarket**, and **Opinion** — computing exact parabolic fee-adjusted taker & maker-taker spreads, `$100/$1k/$10k/$25k` L2 depth clips, multi-outcome Dutch books, lead-lag stale quotes, empirical Brier calibration, and Settlement Trap clause audits across **4,500+ routes** in sub-50ms from the Cloudflare edge.

- **Zero-Auth Remote MCP (`POST /mcp`)**: Stateless Streamable HTTP JSON-RPC 2.0 (`protocolVersion: "2025-03-26"`), 7 read-only tools, zero authentication required for standard snapshot queries.
- **Native `Accept: text/markdown`**: Every HTML route also serves clean Markdown with typed numeric YAML frontmatter, JSON-LD `@graph` parity, and `ETag` / `304 Not Modified` polling.

---

## Quick Start: Remote MCP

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

### Codex (`~/.codex/config.toml`)
```toml
[mcp_servers.skewlayer]
url = "https://skewlayer.com/mcp"
```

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

### Install the Agent Skill (`skills.sh`)
```bash
npx skills add ticklayer/skewlayer
```

---

## Direct CLI / `curl` Demos

### 1. Call Remote MCP (JSON-RPC 2.0)
```bash
curl -sS -X POST "https://skewlayer.com/mcp" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_top_arbs","arguments":{"mode":"taker","minSafetyGrade":"B","limit":5}}}'
```

### 2. Fetch Dual-Format Markdown via `Accept: text/markdown`
```bash
# Ranked cross-venue binary arbitrage opportunities
curl -sS -H "Accept: text/markdown" https://skewlayer.com/arb

# Multi-outcome Dutch books & monotonicity ladders
curl -sS -H "Accept: text/markdown" https://skewlayer.com/dutch

# Cross-venue lead-lag stale quotes & settlement traps
curl -sS -H "Accept: text/markdown" https://skewlayer.com/skew/stale-quotes
curl -sS -H "Accept: text/markdown" https://skewlayer.com/skew/traps

# Explicit query-string Markdown override
curl -sS "https://skewlayer.com/calibration?format=md"
```

---

## MCP Tools Reference

All 7 tools are read-only and return Markdown content alongside structured data.

| Tool | Required Args | Optional Args | Description |
| :--- | :--- | :--- | :--- |
| `get_top_arbs` | — | `category?`, `mode?`, `minNetArbPct?`, `maxDaysToExpiry?`, `minSafetyGrade?`, `limit?`, `live_sweep?` | Ranked cross-venue binary arbs (taker or maker-taker) with fee drag, depth clips, excess APY vs T-Bills, and rules grades |
| `get_event_arb` | `eventSlug` | `notionalUsd?`, `live_sweep?` | Full pair quotes, `$100/$1k/$10k/$25k` L2 depth clips, APY, and settlement-rule diff |
| `scan_dutch_books` | — | `category?`, `includeMonotonicity?`, `limit?` | Multi-outcome cross-venue Dutch books and numeric monotonicity ladders |
| `get_stale_quotes` | — | `minVelocityPct?`, `limit?` | Cross-venue lead-lag repricing alerts and top-3c book imbalances |
| `get_rules_diff` | `eventSlug` | — | Settlement safety score (0-100), letter grade (`A+` to `F-TRAP`), oracle pair, expiry delta, and danger clauses |
| `compare_venues` | `venueA`, `venueB` | `category?` | Head-to-head spreads, 24h volume, shared arbs, and Brier calibration (`kalshi`, `polymarket`, `opinion`) |
| `simulate_arb_execution` | `eventSlug`, `notionalUsd` | `mode?` | Equal-payout contract counts, per-leg USD splits, fees, payout, and `/execute` deep link |

---

## Key Route Families (`Accept: text/markdown` or `?format=md`)

- **Arbs & Dutch Books:** `/`, `/arb`, `/arb/:eventSlug`, `/dutch`, `/dutch/:eventSlug`
- **Anomalies & Calibration:** `/skew/stale-quotes`, `/skew/movers`, `/skew/traps`, `/calibration`
- **Markets, Categories & Venues:** `/series`, `/series/:slug`, `/market/:venue/:slug`, `/category/:cat`, `/category/:cat/arbs`, `/compare/:pair`, `/venues/:venue`
- **On-Demand Sweeps (5s edge cache):** `/api/sweep/top`, `/api/sweep/:slug`
- **Discovery:** `/llms.txt`, `/llms-full.txt`, `/skill.md`, `/sitemap.xml`

---

## Sibling Terminal

- **[SpreadLayer](https://spreadlayer.com)** ([`ticklayer/spreadlayer`](https://github.com/ticklayer/spreadlayer)) — Real-time crypto perpetual funding rates, cross-venue spreads, DEX liquidity, cross-chain bridge routing, and DeFi yields.

## License

MIT — see [LICENSE](./LICENSE).
