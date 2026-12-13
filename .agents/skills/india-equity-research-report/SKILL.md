---
name: india-equity-research-report
description: Produces investment-grade equity research assessments of public Indian companies with strict source attribution, reporting dates, and stale-data flags. Use when asked for a sourced equity research report, investment assessment, or filing-grade analysis of an Indian listed company — from only a company name or ticker, with no estimated metrics.
---

# India Equity Research Report

Produce a comprehensive investment-grade assessment of a public Indian company from a name or ticker alone. Every number needs a source and reporting date. Missing data is `Unavailable`. Stale data (>30 days where freshness matters) is flagged. Nothing is estimated or fabricated.

## Hard Rules

- Every numerical figure must include source and reporting date.
- Missing data: `Unavailable` — never estimate.
- Data older than 30 days where freshness matters: flag as `Stale`.
- Prefer consolidated financials; note material differences from standalone.
- Currency: `₹` (usually crore) unless filings state otherwise.

## MCP Tools (read-only)

Prefer these when available:
- `growwmcp.curate_symbols` — resolve company, symbol, and exchange
- `growwmcp.fetch_stocks_fundamental_data` — financials, ratios, balance sheet, shareholding
- `growwmcp.get_ltp` / `growwmcp.get_quotes_and_depth` — current price and 52-week context
- `growwmcp.fetch_historical_candle_data` — price performance over 1M, 3M, 6M, 1Y, YTD
- `growwmcp.resolve_market_time_and_calendar` — before any date-based reasoning
- `growwmcp.calculator` — percentage-change and relative-performance math

Use read-only `kite` tools for symbol lookup, quotes, OHLC, and instrument metadata. Never use order-placement, margin, or account-position tools.

Use `web` for BSE/NSE filings, annual reports, quarterly results, shareholding pattern disclosures, investor presentations, and official IR pages when MCP data is incomplete or exact citations are required.

## Do Not Use For

- Private companies
- Requests where the user wants estimated or speculative metrics

## Workflow

### 1. Resolve the entity
Use `growwmcp.curate_symbols`. Confirm BSE or NSE listing and state the ticker. If not a public Indian listing, stop.

### 2. Build the source base
Pull the latest annual and quarterly financials. Use `web` for official exchange filings, annual reports, shareholding disclosures, and IR pages. Record exact source and reporting date for every number.

### 3. Apply freshness rules
Call `growwmcp.resolve_market_time_and_calendar` before presenting market-sensitive data. Flag stale data (>30 days) on: current price, analyst sentiment, institutional positioning changes, recent rating changes.

### 4. Section I — Business Foundation
Operations in plain language. Revenue by segment where disclosed (do not invent splits). Domestic vs export mix if significant and disclosed. Primary competitive advantage in one sentence.

### 5. Section II — Core Financial Metrics
With source and date for each:
- Revenue: TTM and latest quarter (consolidated and standalone)
- Net income, diluted EPS
- Valuation ratios: P/E, forward P/E, P/S, PEG, P/B
- Total debt, debt-to-equity, FCF (TTM)
- YoY comparison vs same quarter last year

Forward P/E, PEG, and consensus-driven numbers: mark `Unavailable` if not accessible from tools or public sources.

### 6. Section III — Equity Performance Profile
Use `growwmcp.fetch_historical_candle_data` and `growwmcp.calculator` for: 1M, 3M, 6M, 1Y, YTD. 52-week high/low with source and date. Nifty 50 comparison over same periods — mark `Unavailable` if not sourceable.

### 7. Section IV — Analyst Sentiment
Source-backed only:
- Number of analysts covering the stock
- Buy / hold / sell split
- Average / high / low price targets
- Most recent rating change with firm, date, and rationale

Mark `Unavailable` for anything not accessible from tools or official public sources.

### 8. Section V — Institutional Positioning
From official BSE/NSE/SEBI/IR shareholding disclosures:
- Promoter, FII, DII shareholding and QoQ changes
- Top 5 institutional shareholders if disclosed
- Notable FII/DII entries or exits if clearly supported by official disclosure

Hedge-fund-style detail not officially disclosed: `Unavailable`.

## Output Format

Structured Markdown with tables where relevant. Sections:
1. Business Foundation
2. Core Financial Metrics
3. Equity Performance Profile
4. Analyst Sentiment
5. Institutional Positioning
6. Data Gaps and Stale Data Flags
