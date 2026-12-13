---
name: india-competitive-landscape
description: Builds sourced competitive landscape reports comparing user-specified public Indian companies. Use when asked to compare named Indian listed companies side-by-side on financials, valuation, competitive positioning, or risk — with strict source attribution and no estimated metrics.
---

# India Competitive Landscape

Compare user-named Indian listed companies with sourced metrics only. Every number needs a source and reporting date. Missing metrics are `N/A — Not Publicly Reported`. Nothing is estimated or interpolated.

## Hard Rules

- Compare only the companies the user explicitly names.
- Every metric must include source and reporting date.
- Use only the latest reported quarterly or annual data.
- Missing metrics: `N/A — Not Publicly Reported` — never estimate.
- Flag any metric older than one reporting quarter as stale.
- Currency: `₹` unless the filing states otherwise.

## MCP Tools (read-only)

Prefer these when available:
- `growwmcp.curate_symbols` — resolve each company and exchange
- `growwmcp.fetch_stocks_fundamental_data` — reported financials, ratios, debt, return metrics
- `growwmcp.get_ltp` / `growwmcp.get_quotes_and_depth` — current price and market cap
- `growwmcp.fetch_historical_candle_data` — performance windows
- `growwmcp.resolve_market_time_and_calendar` — before date-based reasoning
- `growwmcp.calculator` — percentage-change, relative ranking, comparison math

Use read-only `kite` tools for symbol lookup, quotes, OHLC, and instrument metadata. Never use order-placement, margin, or account-position tools.

Use `web` to locate official BSE, NSE, SEBI, annual reports, investor presentations, and earnings transcripts when structured MCP data is incomplete or when sector-specific operating metrics require official filings.

## Do Not Use For

- Companies the user has not named
- Private companies
- Requests requiring estimated or interpolated metrics

## Workflow

### 1. Resolve the comparison set
Resolve each named company to the correct NSE/BSE entity using `growwmcp.curate_symbols`. If a company cannot be confidently resolved, say so rather than guessing.

### 2. Build the source base
Pull the latest reported quarterly or annual figures. Use `web` for annual reports, investor presentations, earnings transcripts, BSE/NSE disclosures, and sector-specific operating metrics not available in structured tools. Attach source and reporting date to every number.

### 3. Apply freshness rules
Call `growwmcp.resolve_market_time_and_calendar` before presenting market-sensitive metrics. Flag anything older than one reporting quarter. Use `N/A — Not Publicly Reported` if the latest figure is unavailable.

### 4. Build the quantitative comparison table
For each company, include where publicly reported:
- Market cap, TTM revenue, YoY growth
- EBITDA and EBITDA margin
- Gross, operating, and net margins
- P/E, forward P/E, P/B, EV/EBITDA, EV/Sales, PEG
- ROE and ROCE
- Debt-to-equity and net debt
- Interest coverage ratio
- FCF (TTM) and FCF yield
- Dividend yield
- One sector-specific key metric

### 5. Competitive positioning
State the core economic moat for each company. Report market-share rankings only when source-backed. Identify share gainers vs decliners from reported recent periods.

### 6. Risk assessment
State the primary 12-month risk per company. Include regulatory risk (SEBI, RBI, government policy) where relevant. Identify highest leverage risk and highest competitive disruption risk. Tie each risk to reported facts.

### 7. Strategic ranking
Rank companies on: best valuation relative to growth, highest growth trajectory, strongest balance sheet, most efficient capital allocator (by ROCE/ROE trend). Provide overall ranking with source-backed justification.

## Output Format

Structured Markdown tables with full sourcing. Sections:
1. Quantitative Comparison Table
2. Competitive Positioning
3. Risk Assessment
4. Strategic Ranking
5. Data Gaps and Stale Flags
