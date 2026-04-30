---
name: investment-committee-memo
description: Use when asked to build an investment committee memo, deal memo, IC deck outline, or sponsor-style investment recommendation for a public company or public-to-private opportunity from only the deal or company name or minimal input.
---

# Investment Committee Memo

## Overview

Use this skill to produce a Blackstone-style investment committee memo when the user provides only a company name, target name, or sparse deal context. The skill prioritizes clear thesis-driven structure, latest sourced company and market data, explicit assumptions on undeclared deal terms, and a presentation-deck-ready outline.

## Preferred MCP Research Tools

Use these read-only MCP tools when available:
- `growwmcp.curate_symbols` to resolve the target company
- `growwmcp.fetch_stocks_fundamental_data` for company financials, capital structure, and ownership context
- `growwmcp.fetch_fundamentals_screener` to build peer sets and industry sanity checks
- `growwmcp.get_ltp` or `growwmcp.get_quotes_and_depth` for current market-value context
- `growwmcp.fetch_market_movers_and_trending_stocks_funds` only as a secondary source for sector leaders or widely-followed comparables
- `growwmcp.resolve_market_time_and_calendar` before any date-based market reasoning
- `growwmcp.calculator` for valuation and return scenario math

If `kite` read-only market-data tools are available, use them only for:
- symbol or instrument lookup
- quotes, LTP, or market depth
- historical price or OHLC data
- instrument metadata

Do not use any order-placement, order-update, order-cancel, margin, or account-position tools for this skill.

## Other Useful Tools

- Use `web` to gather recent company news, official filings, investor presentations, strategic announcements, industry commentary, and source-backed thesis evidence that is not fully captured in MCP fundamentals.
- Prefer official filings, investor-relations pages, exchange disclosures, and other primary sources first. Use secondary coverage only to fill context gaps and label it clearly.

## When To Use

- "Build an investment committee memo for Hilton"
- "Create an IC memo for a take-private of XYZ"
- "Draft a sponsor-style deal memo from company name only"
- "Summarize the opportunity, valuation, and returns for investment committee"

Do not use this skill for:
- Private-company opportunities with no public-data anchor
- Pure trading-comps, DCF-only, or debt-capacity-only requests
- Situations where no reasonable return or valuation framing can be formed from public information and labeled assumptions

## Workflow

### 1. Resolve The Target And Deal Context

- Identify the correct public company, ticker, exchange, reporting currency, and sector.
- Determine whether the framing is:
  - minority/public investment
  - public-to-private / acquisition opportunity
  - generic sponsor evaluation of a public target
- If the exact deal terms are unknown, say so and proceed with clearly labeled illustrative assumptions.

### 2. Gather Latest Company And Market Inputs

- Use the latest available annual and quarterly financials, investor materials, current market data, and industry context.
- Prefer primary and near-primary sources: annual report, 10-K, 10-Q, results presentation, investor relations site, exchange filings, and current market data tools.
- Use `web` for recent strategic developments, management commentary, industry context, and citation-grade primary sources when MCP data is insufficient.
- Use `growwmcp.curate_symbols` first to resolve the target.
- Prefer `growwmcp.fetch_stocks_fundamental_data` for company financials and balance-sheet context.
- Use `growwmcp.fetch_fundamentals_screener` to identify peer and industry anchors.
- Use `growwmcp.get_ltp` or `growwmcp.get_quotes_and_depth` for current market-value inputs.
- Capture exact dates for:
  - Share price
  - Market capitalization
  - Latest annual and quarterly periods used
  - Any valuation or market multiple inputs used

### 3. Separate Facts From Deal Assumptions

- Label major inputs as:
  - `Sourced fact`
  - `Estimated / inferred`
  - `Deal assumption`
- Never present assumed purchase price, leverage, timing, use of proceeds, or exit multiple as if it were known fact.
- If the opportunity is only loosely specified, build a reasonable sponsor case and label it clearly.

### 4. Build The Executive Summary

- Provide a concise 3-paragraph overview covering:
  - the opportunity
  - why it is attractive
  - main return drivers and risks
- Keep the tone investment-committee ready, not promotional.

### 5. Describe The Deal Overview

- Summarize:
  - deal structure
  - transaction size
  - use of proceeds
  - timeline
- If terms are not public, provide an illustrative structure based on the target and state what is assumed.

### 6. Analyze The Company

- Cover:
  - business model
  - revenue drivers
  - competitive position
  - financial performance
  - margins and cash generation where relevant
- Focus on what matters to an investment decision, not generic company description.

### 7. Analyze The Industry

- Summarize:
  - market size
  - growth
  - structural trends
  - competitive dynamics
  - risks to the thesis
- Tie the industry context directly to returns and downside risk.

### 8. State The Investment Thesis

- Present 3 to 5 key thesis points.
- Each point should explain how value is created, for example:
  - multiple re-rating
  - operational improvement
  - growth acceleration
  - margin expansion
  - strategic repositioning
- Make each thesis point explicit, specific, and economically linked.

### 9. Build The Valuation Summary

- Use multiple methodologies where possible, such as:
  - trading comps
  - DCF
  - precedent transaction logic if relevant and supportable
  - LBO / sponsor return framing if relevant
- Describe the football field chart in words:
  - valuation ranges by method
  - where the current valuation or proposed entry sits
  - what range appears most defensible
- If one method is weak or not meaningful, say so.

### 10. Build The Returns Analysis

- Provide:
  - IRR
  - cash-on-cash multiple
  - exit scenarios
- If exact deal terms are not public, construct a clearly labeled base case and at least one upside and downside scenario.
- Explain the key return drivers:
  - entry valuation
  - leverage
  - EBITDA growth
  - exit multiple
  - holding period

### 11. Surface Risks Clearly

- Highlight underwriting risks, including:
  - macro
  - industry
  - execution
  - leverage or financing
  - valuation risk
- Make the downside case legible, not perfunctory.

## Output Format

Write the output as an investment committee presentation deck outline in Blackstone-style tone. Prefer slide-by-slide sections, compact bullets, and tables where useful.

Required sections:
1. Executive summary
2. Deal overview
3. Company analysis
4. Industry analysis
5. Investment thesis
6. Valuation summary
7. Returns analysis
8. Risks and mitigants
9. Recommendation

## Response Rules

- Use exact dates for unstable inputs.
- Name the source for major inputs when possible.
- Be concise, numeric, and explicit.
- Distinguish sourced facts from estimates and deal assumptions.
- If information is missing, state what is unavailable and how it affects the memo.
- Avoid invented deal terms presented as fact.
- Keep the memo investment-committee oriented, with clear judgment and recommendation.

## Required Metrics

Provide where available:
- Revenue, EBITDA, margins, and growth profile
- Current valuation and relevant market multiples
- Return scenarios with IRR and cash-on-cash
- Valuation ranges by method
- Key deal assumptions such as entry valuation, leverage, and exit multiple when relevant

## Default Invocation Pattern

When invoked with only a deal or company name, begin with:

`Build a complete public-company investment committee memo for [DEAL/COMPANY] using the latest available financials, market data, industry context, and valuation benchmarks. Resolve the correct entity yourself, determine the most reasonable deal framing, label sourced facts versus assumptions, provide an executive summary, deal overview, company and industry analysis, 3 to 5 point investment thesis, multi-method valuation summary with football field chart description, IRR and cash-on-cash return scenarios, and present the result as an investment committee presentation deck outline with a clear recommendation.`
