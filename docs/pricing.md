# Otto AI Pricing

Pricing for the Otto AI x402 endpoints in these skills.

## Payment Networks

All prices are in **USDC**. Base is accepted on every route; Solana only where that route's own `accepts[]` lists it:

| Network | Chain ID | Status |
|---------|----------|--------|
| Base | 8453 | Accepted on every route (recommended) |
| Solana | solana:5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp | Only the routes whose 402 lists it |

---

## Market Intelligence (otto-intel)

| Endpoint | Price | Description |
|----------|-------|-------------|
| `/crypto-news` | $0.001 | Hourly ranked headlines w/ source links + sentiment |
| `/twitter-summary` | $0.001 | Curated crypto Twitter digest |
| `/token-details` | $0.001 | Token price and metrics |
| `/yield-alpha` | $0.002 | DeFi yield opportunities |
| `/token-security` | $0.001 | Token contract security check (GoPlus) |
| `/funding-rates` | $0.001 | Derivatives dashboard (funding, OI, long/short) |
| `/tradfi-data` | $0.003 | TradFi macro intelligence (VIX, DXY, yields) |
| `/filtered-news` | $0.001 | Topic-filtered news |
| `/token-alpha` | $0.005 | Premium token intelligence |
| `/kol-sentiment` | $0.003 | KOL sentiment analysis |
| `/trending-altcoins` | $0.002 | Top trending tokens |
| `/mega-report` | $0.05 | Comprehensive daily briefing |

---

## Image and video generation (retired)

Otto's image generation (`/generate-meme`) and video generation (`/video-gen`) were retired on 3 November 2026 and are no longer sold. A request to either route answers `410 Gone`, and nothing is charged for it.

---

## Research (otto-research)

| Endpoint | Price | Description |
|----------|-------|-------------|
| `/llm-research` | $0.10 | AI research assistant |

---

## Hyperliquid trading retired

Otto's Hyperliquid trading is retired. If you hold a Hyperliquid account with Otto, see [Hyperliquid accounts](https://docs.useotto.xyz/acp-swarm/hyperliquid) or contact admin@useotto.xyz.

---

## Cost Examples

### Daily Market Research
| Task | Endpoints | Cost |
|------|-----------|------|
| News check | `/crypto-news` | $0.001 |
| KOL signals | `/kol-sentiment` | $0.003 |
| Token deep dive | `/token-alpha` | $0.005 |
| **Total** | | **$0.009** |

### Full Daily Briefing
| Task | Endpoints | Cost |
|------|-----------|------|
| Complete briefing | `/mega-report` | $0.05 |
| **Total** | | **$0.05** |

---

## Free Resources

These read-only endpoints are free (no x402 payment required):

| Endpoint | Description |
|----------|-------------|
| `GET /.well-known/x402` | Discovery document |
