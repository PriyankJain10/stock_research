---
name: stock-valuation-india
description: Performs sector-appropriate fundamental analysis and valuation of Indian listed stocks. Use when asked to analyze an Indian stock, determine if it is overvalued or undervalued, estimate fair value, compare it against peers, or produce an investment perspective — using sector-specific ratios and qualitative assessment.
---

# Stock Valuation — India

Sector-first fundamental analysis of Indian listed (NSE/BSE) stocks. Apply the right valuation ratios for the sector (60–70% weight), complement with qualitative assessment (30–40% weight), and deliver a clear valuation verdict.

## MCP Tools (read-only)

Prefer these when available:
- `growwmcp.curate_symbols` — resolve correct listed entity
- `growwmcp.fetch_stocks_fundamental_data` — financials, ratios, shareholding
- `growwmcp.fetch_fundamentals_screener` — find Indian peers by sector and profile
- `growwmcp.get_ltp` / `growwmcp.get_quotes_and_depth` — current price and 52-week context
- `growwmcp.fetch_historical_candle_data` — multi-year price and trend context
- `growwmcp.fetch_market_movers_and_trending_stocks_funds` — sector momentum and peer discovery
- `growwmcp.resolve_market_time_and_calendar` — before any date-based reasoning
- `growwmcp.calculator` — CAGR, ratio, premium/discount, and sensitivity math

Use read-only `kite` tools for symbol lookup, quotes, OHLC, and instrument metadata. Never use order-placement, margin, or account-position tools.

Use `web` for recent news, exchange filings, annual reports, investor presentations, and exact-date citations.

## Reference Files

- `references/sector-metrics.md` — primary valuation ratios and context for 25+ sectors. Read this at Step 1 to identify the correct metrics for the company's sector.

For special cases (conglomerates, loss-makers, IPOs, high-growth vs value), see `references/special-cases.md`.

## Workflow

### Step 1 — Identify the sector
Determine the company's sector. If diversified, identify the primary revenue segment. Read `references/sector-metrics.md` to confirm the correct primary valuation ratios.

### Step 2 — Gather financial data
Preferred sequence:
1. `growwmcp.curate_symbols` to resolve the company
2. `growwmcp.fetch_stocks_fundamental_data` for latest reported fundamentals
3. `growwmcp.get_ltp` or `growwmcp.get_quotes_and_depth` for current price
4. `web` for recent developments, filing corroboration, or data not available in MCP tools

Collect: market cap, price, book value/share, EPS, revenue trends, EBITDA, debt, operating cash flow, plus the sector-specific metrics from the reference.

### Step 3 — Calculate primary valuation ratios
Use the ratios specified in `references/sector-metrics.md` for the company's sector. These form 60–70% of the final assessment.

### Step 4 — Peer comparison
Use `growwmcp.fetch_fundamentals_screener` to find 3–5 direct competitors. Pull their data with `growwmcp.fetch_stocks_fundamental_data`. Show: company value vs peer median, premium or discount, percentile rank. Account for market-cap bucket differences.

### Step 5 — Historical trend analysis
3–5 year trends using reported financial history from `growwmcp.fetch_stocks_fundamental_data` and price context from `growwmcp.fetch_historical_candle_data`: ratio evolution, margin direction, revenue growth trajectory, debt trend.

### Step 6 — Qualitative assessment (30–40% weight)

**Sector health:** growing vs mature, regulatory environment, competitive intensity, entry barriers, disruption risk.

**Company factors:** competitive moat (pricing power, brand, network effects, switching costs), management track record and capital allocation, market position and share trends, growth visibility (order book, pipeline, expansion).

**Momentum:** recent news, earnings surprises, analyst moves, institutional ownership changes, promoter holding changes. Use `web` for recent developments; use `growwmcp.fetch_market_movers_and_trending_stocks_funds` as a supporting signal for market tone.

**Tailwinds / headwinds:** government policy, demand drivers, input costs, regulatory risk, technology risk.

### Step 7 — Red flags check
Screen for: extreme valuations without justification, deteriorating margins, rising debt without revenue growth, frequent exceptional items, governance concerns, promoter share pledging, rising receivables days, persistent peer underperformance.

### Step 8 — Synthesize and conclude

**Valuation verdict:**
- **Undervalued** — primary ratios below peers + positive qualitative factors
- **Fairly Valued** — ratios in line with peers + balanced factors
- **Overvalued** — ratios above peers + negative qualitative factors
- **Nuanced** — quantitative and qualitative signals conflict (explain)

**Investment perspective:**
- **Buy/Accumulate** — undervalued with strong fundamentals and positive momentum
- **Hold** — fairly valued, monitoring needed
- **Reduce/Sell** — overvalued or deteriorating fundamentals
- **Avoid** — significant red flags

**Calibration:**
- Bullish: primary ratios 15–30%+ below peer median + strong qualitative
- Neutral: ratios within ±10% of peer median or mixed signals
- Bearish: ratios 20%+ above peer median without justification, or deteriorating fundamentals
- Avoid: multiple red flags, structural sector decline, or severe governance issues

## Output Format

```
# Stock Analysis: [Company Name] ([Ticker])

## Executive Summary
Sector | Current Price | Market Cap | Valuation Verdict | Investment Perspective

## Sector Context
[Why these valuation metrics apply to this sector]

## Quantitative Analysis (60–70% weight)

### Primary Valuation Ratios
| Metric | [Company] | Peer 1 | Peer 2 | Peer 3 | Sector Median |
| Revenue Growth (3Y CAGR), EBITDA Margin, D/E, ROE/ROCE, [sector-specific metric] |

### Historical Trends
[3–5 year trend of key ratios and financials]

## Qualitative Analysis (30–40% weight)
Sector Health | Competitive Position | Management | Tailwinds | Headwinds | Momentum

## Red Flags
[Identified issues, or "None identified"]

## Conclusion
Valuation summary: [primary ratio] of [X] vs sector median [Y] → [X]% premium/discount.
Balanced view: [synthesize quant + qual, explain any divergence]
Investment Perspective: [Buy/Hold/Sell/Avoid] with supporting rationale

## Key Risks to Monitor

---
*For informational purposes only. Not investment advice. Conduct your own due diligence.*
```

## Rules
- Do not estimate sector-specific metrics that tools or cited filings cannot supply — mark them unavailable
- Prefer tool-backed numbers; do not manually estimate if a reliable source can provide it
- Use exact dates for unstable inputs (price, news, holding changes, market status)
- Always include the disclaimer
