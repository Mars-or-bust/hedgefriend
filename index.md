---
layout: default
title: "HedgeFriend — Financial Data APIs for Quants and Builders"
description: "Developer-friendly REST APIs for SEC EDGAR, XBRL financials, Form 4 insider trades, 13-F holdings, CFTC COT, FRED macro, congressional trades, lobbying, WARN Act layoffs, hiring velocity, GitHub activity, and news sentiment. One bearer token. Free tier."
permalink: /
---

<section class="hero">
  <h1>Financial Data APIs, served as REST.</h1>
  <p class="lede">
    HedgeFriend is a developer-friendly financial data API for quants, indie
    traders, and ML pipelines — pulling SEC filings, XBRL financials, insider
    trades, futures positioning, congressional trades, macro indicators, and
    alternative signals through a single bearer token.
  </p>

  <div class="cta-row">
    <a class="btn primary" href="{{ site.project_url }}">Visit hedgefriend.dev →</a>
    <a class="btn" href="{{ site.docs_url }}">Read the API docs</a>
    <a class="btn" href="{{ site.data_sources_url }}">Browse data sources</a>
  </div>

  <p class="muted">
    Free tier: 500 requests/day. Paid plans from $9/mo. No enterprise contracts.
  </p>
</section>

## Why HedgeFriend

Most retail finance APIs reshuffle the same OHLCV price feed. HedgeFriend is
built around the **alternative data** that academic literature has repeatedly
shown to be predictive — and that public agencies already publish for free.

<div class="grid">
  <div class="card">
    <div class="tag">Primary sources</div>
    <h3>Straight from the agency</h3>
    <p>SEC EDGAR, CFTC, FRED, FEMA, the Federal Register, state WARN registries. We don't scrape secondhand aggregators — we pull from the source.</p>
  </div>
  <div class="card">
    <div class="tag">One shape</div>
    <h3>Predictable JSON envelopes</h3>
    <p>A single bearer token. Consistent <code>{data, meta}</code> shape. <code>X-RateLimit-*</code> headers. ISO-8601 UTC dates. No SOAP, no XBRL parsing on your side.</p>
  </div>
  <div class="card">
    <div class="tag">Indie-friendly</div>
    <h3>Free tier, no contracts</h3>
    <p>500 requests/day free, forever. Starter at $9/mo, Pro at $29/mo. Built for solo quants and small teams, not procurement departments.</p>
  </div>
</div>

## Data sources

HedgeFriend exposes 18+ alternative and fundamental data feeds behind one API key:

<div class="grid">
  <div class="card"><div class="tag">SEC</div><h3>EDGAR filings</h3><p>10-K, 10-Q, 8-K, S-1, and all SEC filings, with primary-document links and structured metadata.</p></div>
  <div class="card"><div class="tag">SEC</div><h3>XBRL financials</h3><p>Tagged fundamentals across all reporting concepts. Revenue, EBITDA, segments — pre-merged across ASC-606 concept changes.</p></div>
  <div class="card"><div class="tag">SEC</div><h3>Form 4 insider trades</h3><p>Real-time insider buys and sells with role, transaction code, shares, and USD value.</p></div>
  <div class="card"><div class="tag">SEC</div><h3>13-F holdings</h3><p>Institutional holdings filings with positions, changes, and concentration metrics.</p></div>
  <div class="card"><div class="tag">CFTC</div><h3>Commitments of Traders</h3><p>Weekly futures positioning across commercials, large specs, and small specs.</p></div>
  <div class="card"><div class="tag">FRED</div><h3>Macro indicators</h3><p>Treasury yields, CPI, unemployment, M2, and any FRED series — normalized and date-aligned.</p></div>
  <div class="card"><div class="tag">CBOE</div><h3>VIX surface</h3><p>VIX futures curve and term structure for volatility regime analysis.</p></div>
  <div class="card"><div class="tag">Congress</div><h3>STOCK Act trades</h3><p>Congressional stock trades from House and Senate disclosures.</p></div>
  <div class="card"><div class="tag">Gov</div><h3>Lobbying (LDA)</h3><p>Lobbying Disclosure Act filings with client, lobbyist, issue, and spend.</p></div>
  <div class="card"><div class="tag">Gov</div><h3>Federal Register</h3><p>Proposed and final rules, with agency, docket, and effective dates.</p></div>
  <div class="card"><div class="tag">Labor</div><h3>WARN Act layoffs</h3><p>State-level WARN Act layoff notices — company, location, and affected workers.</p></div>
  <div class="card"><div class="tag">Labor</div><h3>Hiring velocity</h3><p>Job posting deltas as a forward-looking demand signal.</p></div>
  <div class="card"><div class="tag">Tech</div><h3>GitHub activity</h3><p>Commit, star, and contributor velocity for public repos owned by public companies.</p></div>
  <div class="card"><div class="tag">Alt</div><h3>Wikipedia attention</h3><p>Daily pageview series — a clean retail-attention proxy.</p></div>
  <div class="card"><div class="tag">FEMA</div><h3>Disaster declarations</h3><p>Federal disaster events, dates, and geographies for catastrophe-bond and insurance modeling.</p></div>
  <div class="card"><div class="tag">Census</div><h3>US Census</h3><p>ACS demographics and business patterns indexed for cross-sectional research.</p></div>
  <div class="card"><div class="tag">News</div><h3>News sentiment</h3><p>Aggregate sentiment scores per ticker per day from a curated news corpus.</p></div>
  <div class="card"><div class="tag">Market</div><h3>Symbols & OHLCV</h3><p>Reference data and daily bars for cross-referencing the alternative signals above.</p></div>
</div>

<p><a href="{{ site.data_sources_url }}">See all data sources and endpoints →</a></p>

## Quickstart

```bash
# Register and grab a key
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
  "data": [
    {
      "filing_date": "2026-04-21",
      "reporter": "Huang, Jen-Hsun",
      "role": "CEO, 10% Owner",
      "transaction_code": "S",
      "shares": 120000,
      "price": 982.41,
      "value_usd": 117889200
    }
  ],
  "meta": { "count": 1, "next": "cursor:eyJpZCI6..." }
}
```

## Pricing

| Plan    | Price       | Daily limit          | Best for |
|---------|-------------|----------------------|----------|
| Free    | $0 forever  | 500 requests / day   | Hobby projects, evaluation |
| Starter | $9 / month  | 5,000 requests / day | Indie quants, side projects |
| Pro     | $29 / month | 50,000 requests / day | Production strategies, ML pipelines |

<p><a class="btn primary" href="{{ site.signup_url }}">Get an API key →</a></p>

## FAQ

### What is HedgeFriend?
HedgeFriend is a **REST financial data API** that consolidates SEC filings,
XBRL financials, futures positioning, congressional trades, macro indicators,
and alternative datasets behind one bearer-token endpoint.

### Is there a free tier?
Yes — 500 requests per day, forever, on every endpoint. No credit card needed.

### What makes this different from Polygon, Alpaca, or Finnhub?
Those APIs are primarily **market-data** providers. HedgeFriend focuses on the
**alternative and regulatory data** that price-feed APIs don't cover: SEC
EDGAR, XBRL fundamentals, Form 4 insider trades, 13-F holdings, CFTC COT,
congressional trades (STOCK Act), lobbying, WARN Act layoffs, Federal Register
rules, and more.

### What languages and SDKs are supported?
Any HTTP client. The API is plain REST + JSON, so `curl`, `requests`,
`httpx`, `fetch`, `axios`, Go, Rust, and any other client work natively.

### Can I use this for backtesting and research?
Yes — endpoints support historical date-range queries and cursor pagination
designed for bulk pulls.

### How fresh is the data?
SEC and Federal Register endpoints refresh within minutes of new filings.
CFTC COT refreshes weekly on release. FRED and macro feeds refresh nightly.
See each endpoint's `refresh` metadata in the docs.

---

<p class="muted">
  Looking for the live site? Visit <a href="{{ site.project_url }}"><strong>{{ site.project_url | replace: 'https://', '' }}</strong></a>.
</p>
