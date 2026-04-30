---
name: trading-comps
description: Use when asked to build a public-company comparable companies analysis, trading comps table, peer multiple valuation, or premium-discount peer benchmarking from only the company name or minimal company input.
---

# Trading Comps

## Overview

Use this skill to produce an equity-research-style trading comps analysis when the user provides only a company name or sparse context. The skill prioritizes correct peer selection, latest market and financial data, explicit valuation bridges, and a compact comps-table presentation.

## Preferred MCP Research Tools

Use these read-only MCP tools when available:
- `growwmcp.curate_symbols` to resolve the subject company and candidate peers
- `growwmcp.fetch_stocks_fundamental_data` for peer financials and core valuation inputs
- `growwmcp.fetch_fundamentals_screener` to identify 10 to 15 relevant public peers
- `growwmcp.get_ltp` or `growwmcp.get_quotes_and_depth` for current price, market cap, and quote context
- `growwmcp.fetch_market_movers_and_trending_stocks_funds` only as a secondary peer-discovery aid when sector leaders or common comps need triangulation
- `growwmcp.resolve_market_time_and_calendar` before any date-based market reasoning
- `growwmcp.calculator` for percentile ranges, implied valuations, and bridge math

If `kite` read-only market-data tools are available, use them only for:
- symbol or instrument lookup
- quotes, LTP, or market depth
- historical price or OHLC data
- instrument metadata

Do not use any order-placement, order-update, order-cancel, margin, or account-position tools for this skill.

## Other Useful Tools

- Use `web` to verify peer membership, pull official company financial disclosures, and corroborate sector classification or business-model fit when MCP data alone is insufficient.
- Prefer official company filings, exchange disclosures, and investor-relations sources over generic market summaries when browsing.

## When To Use

- "Build trading comps for Microsoft"
- "Create a comparable company table for Reliance"
- "Give me a public comps valuation from company name only"
- "Find peers and value the company off trading multiples"

Do not use this skill for:
- Private-company valuation
- Transaction comps / precedent transactions
- DCF-only or LBO valuation work
- Situations where no credible public peers exist

## Workflow

### 1. Resolve The Entity

- Identify the correct listed company, ticker, exchange, reporting currency, and sector.
- If multiple listings or entities exist, choose one and state why.
- If the company is not public, stop and say the skill does not apply.

### 2. Gather Latest Financial And Market Inputs

- Use the latest available reported financials and market data.
- Prefer primary and near-primary sources: annual report, 10-K, 10-Q, results presentation, investor relations site, exchange filings, and current market data tools.
- Use `web` when you need to confirm peer fit, period consistency, or exact cited financial metrics from official disclosures.
- Use `growwmcp.curate_symbols` to resolve both the subject and candidate peers.
- Prefer `growwmcp.fetch_fundamentals_screener` to build the peer universe.
- Prefer `growwmcp.fetch_stocks_fundamental_data` for reported peer financials.
- Use `growwmcp.get_ltp` or `growwmcp.get_quotes_and_depth` for live valuation inputs.
- Capture exact dates for:
  - Share price
  - Market capitalization
  - Enterprise value inputs
  - Latest annual and quarterly periods used

### 3. Build A Defensible Peer Group

- Identify 10 to 15 public peers in the same or closest adjacent industry.
- Use `growwmcp.fetch_fundamentals_screener` as the primary peer-finding tool.
- Prioritize business model similarity, end market, margin structure, growth profile, geography, and capital intensity.
- State why the selected peers belong in the set.
- Flag weaker comparables and explain why they are included or excluded.

### 4. Separate Facts From Estimates

- Label major inputs as:
  - `Sourced fact`
  - `Estimated / inferred`
  - `Valuation assumption`
- Never present estimated market or financial data as if it were reported fact.
- If a peer metric is unavailable, state that clearly instead of fabricating it.

### 5. Build The Comparable Companies Table

For the subject company and each peer, include where available:
- Company name
- Ticker
- Share price
- Market cap
- Enterprise value
- Revenue
- EBITDA
- EBITDA margin
- EV / Revenue
- EV / EBITDA
- P / E
- Revenue growth if available

Use the latest consistent period basis possible across the table and note the period used.

### 6. Calculate Trading Ranges

- Compute at minimum:
  - 25th percentile
  - Median
  - 75th percentile
- Do this for:
  - EV / Revenue
  - EV / EBITDA
  - P / E where meaningful
- If a multiple is not meaningful for the company or peer set, say so and exclude it with a short reason.

### 7. Apply Multiples To The Subject Company

- Apply the peer range multiples to the subject company's relevant financial metrics.
- Show implied enterprise value and, where possible, implied equity value and implied share price.
- State the bridge clearly:
  - multiple x subject metric = implied enterprise value or equity value
  - less debt / add cash where required to move from enterprise value to equity value

### 8. Explain Premium Or Discount Factors

- Explain whether the subject deserves a premium, parity, or discount versus peers based on:
  - Growth
  - Margins
  - Scale
  - Business mix
  - Capital intensity
  - Geography
  - Cyclicality
  - Governance or balance sheet profile

### 9. Identify The Best Peers

- Call out which peers are most comparable and why.
- Distinguish the core comp set from broader reference names.
- Note if outliers should be excluded from the primary valuation range and explain the judgment.

## Output Format

Write the output as a Citi-style equity research comparable companies valuation page. Prefer compact tables over long prose and highlight the key multiples and valuation ranges.

Required sections:
1. Company overview
2. Data summary and source audit
3. Peer group selection
4. Comparable companies table
5. Percentile valuation ranges
6. Implied valuation of the subject company
7. Premium / discount considerations
8. Growth comparison
9. Quality screen and closest peers
10. Key takeaways

## Response Rules

- Use exact dates for unstable inputs.
- Name the source for major inputs when possible.
- Be concise, numeric, and explicit.
- Distinguish sourced facts from estimates.
- If data is missing, state what is unavailable and how that affects the output.
- Avoid invented peer metrics.
- If a multiple is not meaningful, say so and exclude it.

## Required Metrics

For each peer where available, provide:
- EV / EBITDA
- EV / Revenue
- P / E
- Revenue
- EBITDA
- EBITDA margin
- Revenue growth or nearest practical growth metric

## Default Invocation Pattern

When invoked with only a company name, begin with:

`Build a complete public-company trading comps analysis for [COMPANY NAME] using the latest available financials, market data, and peer benchmarks. Resolve the correct entity yourself, identify 10 to 15 relevant public peers, label sourced facts versus assumptions, calculate EV/Revenue, EV/EBITDA, and P/E where meaningful, show 25th percentile, median, and 75th percentile trading ranges, and present the result as a compact comparable company valuation table with implied valuation, premium-discount commentary, growth comparison, and a quality screen of the closest peers.`
