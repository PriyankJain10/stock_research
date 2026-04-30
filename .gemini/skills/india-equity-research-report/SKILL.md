---
name: india-equity-research-report
description: Use when asked to produce a sourced investment-grade equity research assessment of a public Indian company from only the company name or ticker, with strict source attribution, reporting dates, stale-data flags, and no estimated metrics.
---

# India Equity Research Report

Use this skill to produce a comprehensive investment-grade assessment of a public Indian company from only the company name or ticker. Every numerical figure must include a clear source and reporting date, stale or unavailable data must be flagged, and no metric may be estimated, interpolated, or fabricated.

## Hard Rules

- Every numerical figure must include:
  - source
  - reporting date or as-of date
- If a data point is unavailable, say `Unavailable`.
- If a data point is older than 30 days where freshness matters, flag it clearly as `Stale`.
- Do not estimate, interpolate, or fabricate any metric.
- Prefer consolidated financials.
- If standalone financials differ materially, note the difference explicitly.
- Report all monetary figures in Indian Rupees (`₹`), usually in `₹ crore`, unless filings disclose another unit.

## Preferred MCP Research Tools

Use these read-only MCP tools when available:
- `growwmcp.curate_symbols` to resolve the company, symbol, and exchange
- `growwmcp.fetch_stocks_fundamental_data` for reported financials, ratios, balance-sheet items, and shareholding context
- `growwmcp.get_ltp` or `growwmcp.get_quotes_and_depth` for current price and 52-week context where available
- `growwmcp.fetch_historical_candle_data` for price performance over 1M, 3M, 6M, 1Y, and YTD
- `growwmcp.resolve_market_time_and_calendar` before any date-based market reasoning
- `growwmcp.calculator` for percentage-change math and relative-performance math

If read-only `kite` market-data tools are available, use them only for:
- symbol or instrument lookup
- quotes, LTP, or market depth
- historical price or OHLC data
- instrument metadata

Do not use any order-placement, order-update, order-cancel, margin, or account-position tools.

## Other Useful Tools

- Use `google_web_search` to find official BSE, NSE, SEBI, and investor-relations disclosures when MCP data is incomplete or when exact source citations are required.
- Use `web_fetch` to read and extract exact figures from:
  - BSE or NSE filings
  - annual reports
  - quarterly results
  - shareholding pattern disclosures
  - investor presentations
  - official IR pages
- Prefer official filings, exchange pages, company investor-relations pages, quarterly results, annual reports, and shareholding pattern disclosures over secondary summaries.
- If analyst-consensus data is not accessible through available tools or public sources, mark it as `Unavailable` rather than estimating it.

## When To Use

- "Write an investment-grade report on RELIANCE"
- "Give me a sourced equity research assessment of TCS.NS"
- "Analyze an Indian public company with source and date on every number"

Do not use this skill for:
- Private companies
- Situations where the user wants estimated or speculative metrics
- Unattributed summary memos without source/date discipline

## Workflow

### 1. Resolve The Entity

- Resolve the correct BSE or NSE listed entity from the company name or ticker.
- Use `growwmcp.curate_symbols` first when possible.
- State the selected exchange and ticker clearly.
- If the company is not a public Indian listing, stop and say the skill does not apply.

### 2. Build The Source Base

- Pull the latest reported annual and quarterly financial data.
- Use `growwmcp.fetch_stocks_fundamental_data` for structured financials.
- Use `google_web_search` to locate official disclosures and `web_fetch` to extract the exact data from:
  - BSE or NSE quarterly results
  - annual reports
  - shareholding pattern disclosures
  - investor presentations
  - official IR pages
- Record the exact source and reporting date for every number that will appear in the output.

### 3. Apply Freshness Rules

- Before presenting market-sensitive or current-positioning data, use `growwmcp.resolve_market_time_and_calendar`.
- Flag any stale data older than 30 days where freshness materially matters, especially:
  - current price
  - analyst sentiment
  - institutional positioning changes
  - recent rating changes
- If only stale data exists, report it and flag it clearly.

### 4. Section I: Business Foundation

- Explain the company’s operations in plain language.
- Break down revenue architecture by segment where disclosed.
- Include domestic versus export split when it is significant and disclosed.
- State the company’s primary competitive advantage in one precise sentence.
- Do not invent segment splits that are not disclosed.

### 5. Section II: Core Financial Metrics

- Provide, with source and date for each:
  - revenue: TTM and latest reported quarter, consolidated and standalone
  - net income
  - diluted EPS
  - valuation ratios: P/E, forward P/E, P/S, PEG, P/B
  - total debt
  - debt-to-equity
  - free cash flow TTM
  - year-over-year comparison versus the same quarter last year
- If forward P/E, PEG, or other consensus-driven numbers are unavailable from accessible sources, mark them `Unavailable`.

### 6. Section III: Equity Performance Profile

- Use `growwmcp.fetch_historical_candle_data` and `growwmcp.calculator` for:
  - 1M
  - 3M
  - 6M
  - 1Y
  - YTD
- Provide 52-week high and low with source and date.
- Compare the stock against the Nifty 50 over the same periods.
- If Nifty 50 comparative data cannot be sourced from available tools, mark the missing comparison as `Unavailable`.

### 7. Section IV: Analyst Sentiment

- Provide only source-backed numbers for:
  - analysts covering the stock
  - buy / hold / sell split
  - average / high / low price targets
  - most recent rating change, firm, date, and rationale
- If accessible tools and official or public sources do not provide a reliable number, mark it `Unavailable`.
- Do not infer coverage from media mentions or partial public reports.

### 8. Section V: Institutional Positioning

- Use official shareholding pattern disclosures from BSE, NSE, SEBI, or company IR pages.
- Report:
  - promoter shareholding
  - FII shareholding
  - DII shareholding
  - quarter-over-quarter changes
  - top five institutional shareholders when disclosed
  - notable FII or DII entries or exits when clearly supported by official disclosure
- If hedge-fund style detail is not officially disclosed, mark it `Unavailable`.

## Output Format

Deliver in structured Markdown with tables where relevant.

Required sections:
1. Business Foundation
2. Core Financial Metrics
3. Equity Performance Profile
4. Analyst Sentiment
5. Institutional Positioning
6. Data Gaps and Stale Data Flags

## Response Rules

- Every numerical figure must include:
  - source
  - reporting date or as-of date
- Use explicit stale flags for data older than 30 days where freshness matters.
- Do not estimate, interpolate, or fabricate any metric.
- Prefer consolidated over standalone figures and note material differences.
- Use `Unavailable` for any unsupported number.
- Keep all money figures in `₹`.

## Default Invocation Pattern

When invoked with only a company name or ticker, begin with:

`Build a sourced investment-grade assessment of [COMPANY NAME / TICKER] for a public Indian company. Resolve the correct listed entity yourself, use only available tools and official/public sources, include source and reporting date for every numerical figure, flag anything unavailable or older than 30 days, do not estimate any metric, prefer consolidated financials while noting standalone differences, report all money figures in ₹, and deliver the result in structured markdown with tables where relevant.`
