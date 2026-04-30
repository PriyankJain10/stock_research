---
name: india-competitive-landscape
description: Use when asked to compare specified public Indian companies in a sector or industry with sourced metrics, competitive positioning, risk ranking, and strategic conclusions, without estimating any missing data.
---

# India Competitive Landscape

Use this skill to build a competitive landscape report for user-specified Indian listed companies. Every metric must be source-backed with a reporting date, stale figures older than one reporting quarter must be flagged, and any undisclosed metric must be reported as `N/A - Not Publicly Reported`.

## Hard Rules

- Compare only the companies the user explicitly names.
- Every metric must include:
  - source
  - reporting date or as-of date
- Use only the latest reported quarterly or annual data.
- If a metric is unavailable, report `N/A - Not Publicly Reported`.
- Do not estimate, interpolate, or fabricate any metric.
- Flag any metric older than one reporting quarter.
- Use `₹` for currency unless the filing states otherwise.

## Preferred MCP Research Tools

Use these read-only MCP tools when available:
- `growwmcp.curate_symbols` to resolve each company and exchange
- `growwmcp.fetch_stocks_fundamental_data` for reported financials, ratios, debt, and return metrics
- `growwmcp.get_ltp` or `growwmcp.get_quotes_and_depth` for current price and market-cap context
- `growwmcp.fetch_historical_candle_data` for performance windows
- `growwmcp.resolve_market_time_and_calendar` before date-based market reasoning
- `growwmcp.calculator` for percentage-change math, relative ranking, and comparison math

If read-only `kite` market-data tools are available, use them only for:
- symbol or instrument lookup
- quotes, LTP, or market depth
- historical price or OHLC data
- instrument metadata

Do not use any order-placement, order-update, order-cancel, margin, or account-position tools.

## Other Useful Tools

- Use `google_web_search` to locate official BSE, NSE, SEBI, annual reports, investor presentations, and earnings transcripts.
- Use `web_fetch` to extract exact figures and competitive commentary from official URLs.
- Prefer official company filings, BSE/NSE disclosures, and SEBI-linked documents over secondary summaries.
- Use these tools when sector-specific metrics, market-share references, or earnings-call commentary are not exposed by MCP tools.

## When To Use

- "Compare RELIANCE vs ONGC vs IOC"
- "Create a competitive landscape for Indian telecom listed players"
- "Rank three Indian listed companies on valuation, growth, and balance-sheet strength"

Do not use this skill for:
- cases where the user has not provided the comparison companies
- private companies
- requests that require estimated or interpolated metrics

## Workflow

### 1. Resolve The Comparison Set

- Resolve each named company to the correct NSE or BSE listed entity.
- Use `growwmcp.curate_symbols` first when possible.
- If a company cannot be resolved confidently, say so and stop rather than guessing.

### 2. Build The Source Base

- Pull the latest reported quarterly or annual figures for each company.
- Use `growwmcp.fetch_stocks_fundamental_data` for structured metrics.
- Use `google_web_search` to locate and `web_fetch` to read:
  - annual reports
  - investor presentations
  - earnings call transcripts
  - BSE/NSE disclosures
  - shareholding data when relevant
  - sector-specific operating metrics from official filings
- Attach a source and reporting date to every number.

### 3. Apply Freshness Rules

- Use `growwmcp.resolve_market_time_and_calendar` before presenting market-sensitive metrics.
- Flag any metric older than one reporting quarter.
- If the latest number is unavailable, use `N/A - Not Publicly Reported`.

### 4. Build The Quantitative Comparison Table

For each company include where publicly reported:
- market capitalization
- TTM revenue and YoY growth
- EBITDA and EBITDA margin
- gross, operating, and net margins
- P/E, forward P/E, P/B, EV / EBITDA, EV / Sales, PEG
- ROE and ROCE
- debt-to-equity and net debt
- interest coverage ratio
- free cash flow TTM and FCF yield
- dividend yield
- sector-specific key metric

If a metric is not publicly reported, write `N/A - Not Publicly Reported`.

### 5. Competitive Positioning

- State the core economic moat for each company.
- Report market-share ranking within India only when source-backed.
- Identify share gainers versus decliners based on reported recent periods.
- If market share is not publicly disclosed or not credibly sourceable, report `N/A - Not Publicly Reported`.

### 6. Risk Assessment

- State the primary 12-month risk per company.
- Include regulatory risk where relevant:
  - SEBI
  - RBI
  - government policy exposure
- Identify:
  - highest leverage risk
  - highest competitive disruption risk
- Tie each risk call to reported facts or credible official disclosures.

### 7. Strategic Ranking

- Rank:
  - best valuation relative to growth
  - highest growth trajectory
  - strongest balance sheet
  - most efficient capital allocator based on ROCE / ROE trends
- Provide an overall recommendation with source-backed justification.
- Do not overstate certainty where data is mixed or incomplete.

## Output Format

Deliver in structured Markdown tables with full sourcing.

Required sections:
1. Quantitative Comparison Table
2. Competitive Positioning
3. Risk Assessment
4. Strategic Ranking
5. Data Gaps and Stale Flags

## Response Rules

- Every metric must include source and reporting date.
- Use only the latest reported quarterly or annual data.
- Flag any metric older than one reporting quarter.
- Use `N/A - Not Publicly Reported` for unavailable metrics.
- Do not estimate or interpolate.
- Keep all currency in `₹` unless otherwise stated in filings.

## Default Invocation Pattern

When invoked, begin with:

`Build a sourced competitive landscape report for the specified Indian listed companies in the stated industry or sector. Resolve each company to the correct listed entity, use only the most recently reported quarterly or annual data, cite every metric with source and reporting date, mark unavailable metrics as N/A - Not Publicly Reported, flag anything older than one reporting quarter, do not estimate anything, and deliver the result in structured markdown tables with strategic ranking and risk assessment.`
