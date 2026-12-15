# HedgeFriend — Financial Data APIs for Quants and Builders

> **Developer-friendly REST APIs for SEC EDGAR, XBRL financials, Form 4 insider trades, 13-F holdings, CFTC Commitments of Traders, FRED macro indicators, congressional trades, lobbying, WARN Act layoffs, hiring velocity, GitHub activity, FEMA disasters, Wikipedia attention, and news sentiment — behind one bearer token. Free tier, no contracts.**

🌐 **Website:** [hedgefriend.dev](https://hedgefriend.dev)
📘 **Docs:** [hedgefriend.dev/docs](https://hedgefriend.dev/docs)
📊 **Data sources:** [hedgefriend.dev/data-sources](https://hedgefriend.dev/data-sources)
💵 **Pricing:** [hedgefriend.dev/pricing](https://hedgefriend.dev/pricing) — free tier 1,000 req/day
🔑 **Sign up:** [hedgefriend.dev/signup](https://hedgefriend.dev/signup)

---

## What is HedgeFriend?

**HedgeFriend** is a financial data API designed for quants, indie traders, and
machine-learning pipelines that need **alternative and regulatory data** — the
signals academic literature has shown to be predictive — without the cost and
friction of enterprise Bloomberg / Refinitiv / FactSet contracts.

Most retail finance APIs reshuffle the same OHLCV price feed. HedgeFriend pulls
**directly from primary sources** — SEC EDGAR, the CFTC, FRED, FEMA, the
Federal Register, state WARN registries — and serves them through a single,
predictable REST interface.

## Data sources

| Category | Source | What you get |
|----------|--------|--------------|
| SEC | EDGAR filings | 10-K, 10-Q, 8-K, S-1, and all filing types with primary-document links |
| SEC | XBRL financials | Tagged fundamentals, pre-merged across ASC-606 concept changes |
| SEC | Form 4 insider trades | Real-time insider buys/sells with role and USD value |
| SEC | 13-F holdings | Institutional holdings, positions, concentration |
| CFTC | Commitments of Traders | Weekly futures positioning (commercials, large/small specs) |
| FRED | Macro indicators | Treasury yields, CPI, unemployment, M2, any FRED series |
| CBOE | VIX surface | VIX futures curve and term structure |
| Congress | STOCK Act trades | Congressional stock trades from House/Senate disclosures |
| Gov | Lobbying (LDA) | LDA filings — client, lobbyist, issue, spend |
| Gov | Federal Register | Proposed and final agency rules with effective dates |
| Labor | WARN Act | State-level layoff notices |
| Labor | Hiring velocity | Job-posting deltas as a forward demand signal |
| Tech | GitHub activity | Commit/star/contributor velocity for public-co repos |
| Alt | Wikipedia attention | Daily pageview series as retail-attention proxy |
| FEMA | Disaster declarations | Federal disaster events for cat-bond / insurance modeling |
| Census | US Census | ACS demographics and business patterns |
| News | News sentiment | Aggregate per-ticker daily sentiment |
| Market | Symbols & OHLCV | Reference data and daily bars |

## Quickstart

```bash
# Register, grab a key
curl -s -X POST https://hedgefriend.dev/v1/auth/register \
  -H 'content-type: application/json' \
  -d '{"email":"you@example.com"}'

# 30-day Wikipedia attention for $NVDA
curl -s \
  -H "Authorization: Bearer $HF_KEY" \
  'https://hedgefriend.dev/v1/alt/wiki/NVDA?days=30' | jq
```

Every list endpoint returns the same envelope:

```json
{
  "data": [ /* records */ ],
  "meta": { "count": 1, "next": "cursor:..." }
}
```

- One bearer token. No OAuth dance, no request signing.
- ISO-8601 dates, UTC always, decimal numbers as numbers.
- `X-RateLimit-*` headers on every response.
- Errors as `{ "error": "...", "code": "..." }`.

## Pricing

| Plan    | Price        | Daily limit            |
|---------|--------------|------------------------|
| Free    | $0 forever   | 1,000 requests / day   |
| Starter | $9 / month   | 5,000 requests / day   |
| Pro     | $29 / month  | 50,000 requests / day  |

[**→ Get an API key**](https://hedgefriend.dev/signup)

## FAQ

**Is there a free tier?** Yes, 1,000 req/day forever, all endpoints, no card required.

**How is this different from Polygon / Alpaca / Finnhub?** Those are market-data
providers. HedgeFriend focuses on the alternative + regulatory data that
price-feed APIs don't cover: SEC EDGAR, XBRL fundamentals, Form 4, 13-F, CFTC
COT, congressional trades, lobbying, WARN Act, Federal Register, and more.

**What SDKs?** Any HTTP client — plain REST + JSON. Works with `curl`,
`requests`, `httpx`, `fetch`, `axios`, Go, Rust, etc.

**How fresh is the data?** SEC + Federal Register: minutes after filing.
CFTC COT: weekly on release. FRED + macro: nightly.

## Keywords

`financial data API` · `stock market API` · `SEC EDGAR API` · `XBRL API` ·
`Form 4 API` · `insider trading API` · `13F API` · `CFTC COT API` ·
`alternative data API` · `FRED macro API` · `congressional trades API` ·
`STOCK Act API` · `lobbying API` · `WARN Act API` · `hiring data API` ·
`GitHub activity API` · `FEMA disasters API` · `Wikipedia attention API` ·
`news sentiment API` · `quant data API` · `REST financial API` ·
`free financial API`

## License

This repository contains marketing-site content only. The HedgeFriend API and
underlying code are proprietary. © HedgeFriend.
