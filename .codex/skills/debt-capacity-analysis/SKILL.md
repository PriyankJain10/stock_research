---
name: debt-capacity-analysis
description: Use when asked to build a public-company debt capacity analysis, credit memo, leverage capacity recommendation, refinancing review, or covenant-style debt sizing analysis from only the company name or minimal company input.
---

# Debt Capacity Analysis

## Overview

Use this skill to produce a leveraged finance style debt capacity analysis when the user provides only a company name or sparse context. The skill prioritizes latest sourced debt and earnings data, explicit credit assumptions, defensible leverage and coverage benchmarks, and a credit-memo style recommendation.

## Preferred MCP Research Tools

Use these read-only MCP tools when available:
- `growwmcp.curate_symbols` to resolve the correct listed entity
- `growwmcp.fetch_stocks_fundamental_data` for income statement, balance sheet, debt, cash, and cash-flow context
- `growwmcp.fetch_fundamentals_screener` to find relevant peer or industry comparables for leverage and coverage benchmarking
- `growwmcp.get_ltp` or `growwmcp.get_quotes_and_depth` for current market-value context
- `growwmcp.resolve_market_time_and_calendar` before any date-based market reasoning
- `growwmcp.calculator` for leverage, coverage, debt-capacity, and pricing-grid math

If `kite` read-only market-data tools are available, use them only for:
- symbol or instrument lookup
- quotes, LTP, or market depth
- historical price or OHLC data
- instrument metadata

Do not use any order-placement, order-update, order-cancel, margin, or account-position tools for this skill.

## Other Useful Tools

- Use `web` to pull debt footnotes, maturity schedules, credit-rating commentary, refinancing disclosures, and investor-presentation details when MCP data does not fully expose the capital structure.
- Prefer official filings, investor-relations materials, rating-agency commentary, and exchange disclosures over secondary summaries when browsing.

## When To Use

- "Build a debt capacity analysis for Netflix"
- "Create a credit memo for Reliance"
- "How much debt can this public company responsibly borrow?"
- "Review leverage, coverage, maturities, and refinancing risk from company name only"

Do not use this skill for:
- Private-company credit analysis
- Project finance or asset-backed structures
- DCF-only or trading comps work
- Situations where debt data is so incomplete that no responsible public-credit assessment can be formed

## Workflow

### 1. Resolve The Entity

- Identify the correct listed company, ticker, exchange, reporting currency, and sector.
- If multiple entities or listings exist, choose one and state why.
- If the company is not public, stop and say the skill does not apply.

### 2. Gather Latest Financial And Debt Inputs

- Use the latest available annual and quarterly financials, debt disclosures, maturity schedules, and interest expense data.
- Prefer primary and near-primary sources: annual report, 10-K, 10-Q, results presentation, debt footnotes, investor relations materials, ratings commentary if available, and current market data tools.
- Use `web` when you need official debt-footnote detail, maturity buckets, covenant disclosures, or refinancing context beyond MCP coverage.
- Use `growwmcp.curate_symbols` first to resolve the company.
- Prefer `growwmcp.fetch_stocks_fundamental_data` for historical financials, debt, and cash items.
- Use `growwmcp.fetch_fundamentals_screener` to assemble peer leverage and quality benchmarks.
- Use `growwmcp.get_ltp` or `growwmcp.get_quotes_and_depth` for live market context when relevant.
- Capture exact dates for:
  - Latest reported annual and quarterly periods
  - Debt balances
  - Cash balances
  - Interest expense period used
  - Any maturity schedule or refinancing dates used

### 3. Separate Facts From Assumptions

- Label major inputs as:
  - `Sourced fact`
  - `Estimated / inferred`
  - `Credit assumption`
- Never present estimated debt terms, pricing, or covenants as if they were reported fact.
- If debt-stack detail is incomplete, state the limitation and use clearly labeled assumptions only where necessary.

### 4. Analyze EBITDA: Historical And Forward

- Show last 3 years of EBITDA where available.
- Project the next 3 years of EBITDA using stated assumptions.
- Explain the main EBITDA drivers:
  - Revenue growth
  - Margin trend
  - Cyclicality
  - Cost structure
  - One-time normalization items if relevant

### 5. Benchmark Leverage And Coverage

- Show current and projected leverage using:
  - Total Debt / EBITDA
  - Net Debt / EBITDA if useful
- Show interest coverage using:
  - EBITDA / Interest Expense
- Compare the company against:
  - Industry norms
  - Relevant public peers if available
  - Reasonable minimum coverage thresholds
- State clearly which leverage and coverage levels appear supportable.

### 6. Assess Debt Structure

- Outline the current or assumed debt structure using:
  - Senior secured
  - Senior unsecured
  - Subordinated or hybrid layers where relevant
- If the actual structure is only partially disclosed, say what is known and what is assumed.
- Comment on how collateral, ranking, and maturity profile affect capacity.

### 7. Frame Covenant Capacity

- Discuss reasonable financial maintenance or lender-style tests, such as:
  - Maximum leverage
  - Minimum interest coverage
  - Liquidity cushion where relevant
- Do not invent actual covenant packages unless they are disclosed.
- If covenants are not public, present illustrative lender thresholds and label them clearly.

### 8. Estimate Maximum Responsible Debt Capacity

- Estimate how much debt the company can responsibly support based on:
  - EBITDA scale
  - Leverage tolerance
  - Interest coverage
  - Cyclicality and downside resilience
  - Existing debt and cash
- Present a recommended capacity range, not a single unqualified number.
- Distinguish between theoretical maximum and prudent recommended capacity.

### 9. Build An Indicative Pricing Grid

- Show indicative pricing or interest-rate ranges by leverage band.
- If live market debt pricing is unavailable, provide a labeled indicative grid based on credit risk and leverage level.
- Explain how pricing would worsen or improve with leverage, collateral, tenor, and market conditions.

### 10. Analyze Refinancing Risk

- Summarize the debt maturity schedule and identify refinancing windows or maturity walls.
- Explain when major debt tranches may need rollover.
- Highlight concentration risk, near-term maturities, and market-access risk.
- Note if refinancing risk is low, manageable, or elevated and why.

## Output Format

Write the output as a Credit Suisse style leveraged finance credit memo with a clear debt capacity recommendation. Prefer compact tables over long prose.

Required sections:
1. Company overview
2. Debt and EBITDA summary
3. Historical and projected EBITDA
4. Leverage ratio analysis
5. Interest coverage analysis
6. Debt structure
7. Covenant framework
8. Maximum debt capacity recommendation
9. Indicative pricing grid
10. Refinancing and maturity analysis
11. Key risks and lender considerations
12. Credit conclusion

## Response Rules

- Use exact dates for unstable inputs.
- Name the source for major inputs when possible.
- Be concise, numeric, and explicit.
- Distinguish sourced facts from estimates and credit assumptions.
- If data is missing, state what is unavailable and how it affects the recommendation.
- Avoid invented debt terms or covenant packages presented as fact.
- Present a recommendation with prudent judgment, not only a mechanical leverage output.

## Required Metrics

Provide where available:
- EBITDA for last 3 years
- EBITDA projection for next 3 years
- Total Debt / EBITDA
- Net Debt / EBITDA if useful
- EBITDA / Interest Expense
- Debt maturity profile
- Existing debt by instrument or layer where disclosed

## Default Invocation Pattern

When invoked with only a company name, begin with:

`Build a complete public-company debt capacity analysis for [COMPANY NAME] using the latest available financials, debt disclosures, market data, and peer benchmarks. Resolve the correct entity yourself, show last 3 years and next 3 years of EBITDA, assess leverage and interest coverage against industry norms, outline the debt structure, discuss reasonable covenant-style thresholds, estimate prudent maximum debt capacity, provide an indicative pricing grid, analyze refinancing and maturity risk, label sourced facts versus assumptions, and present the result as a leveraged finance credit memo with a debt capacity recommendation.`
