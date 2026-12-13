---
name: debt-capacity-analysis
description: Builds leveraged-finance credit memos and debt capacity analyses for public companies. Use when asked how much debt a company can support, for a credit memo, leverage review, refinancing risk assessment, or covenant-style debt sizing — from only a company name or minimal input.
---

# Debt Capacity Analysis

Produce a Credit Suisse-style leveraged finance credit memo from a company name alone. Source the latest earnings and debt data, benchmark leverage and coverage against peers, and deliver a defensible capacity recommendation.

## MCP Tools (read-only)

Prefer these when available:
- `growwmcp.curate_symbols` — resolve correct listed entity
- `growwmcp.fetch_stocks_fundamental_data` — income statement, balance sheet, debt, cash, cash flow
- `growwmcp.fetch_fundamentals_screener` — peer leverage and coverage benchmarks
- `growwmcp.get_ltp` / `growwmcp.get_quotes_and_depth` — current market-value context
- `growwmcp.resolve_market_time_and_calendar` — before any date-based reasoning
- `growwmcp.calculator` — leverage, coverage, capacity, and pricing-grid math

Use read-only `kite` tools for symbol lookup, quotes, historical OHLC, and instrument metadata. Never use order-placement, margin, or account-position tools.

## Do Not Use For

- Private-company credit analysis
- Project finance or asset-backed structures
- Situations where debt data is too incomplete for a responsible assessment

## Workflow

### 1. Resolve the entity
Confirm listed company, ticker, exchange, reporting currency, and sector. If not public, stop.

### 2. Gather financial and debt inputs
Latest annual and quarterly financials, debt disclosures, maturity schedules, interest expense. Capture exact dates for: reported periods, debt balances, cash, interest expense, any maturity or refinancing dates.

### 3. Label every input
- `Sourced fact`
- `Estimated / inferred`
- `Credit assumption`

Never present assumed debt terms or covenants as reported fact.

### 4. EBITDA profile
Last 3 years reported + 3-year projection. Explain drivers: revenue growth, margin trend, cyclicality, cost structure, normalizations.

### 5. Leverage and coverage benchmarks
Report and project:
- Total Debt / EBITDA
- Net Debt / EBITDA (if useful)
- EBITDA / Interest Expense

Compare to industry norms and 3–5 public peers. State which leverage levels appear supportable.

### 6. Debt structure
Outline current or assumed layers (senior secured, senior unsecured, subordinated). Note what is disclosed vs assumed. Comment on collateral, ranking, and maturity profile.

### 7. Covenant capacity
Discuss reasonable maintenance-style tests (maximum leverage, minimum coverage, liquidity). If covenants are not public, present illustrative lender thresholds — labeled clearly.

### 8. Maximum responsible debt capacity
Estimate supportable debt based on EBITDA scale, leverage tolerance, coverage, cyclicality, existing debt, and cash. Give a range, not a single number. Distinguish theoretical maximum from prudent recommendation.

### 9. Indicative pricing grid
Show indicative spreads or interest-rate ranges by leverage band. If live pricing is unavailable, provide a labeled indicative grid. Explain how pricing changes with leverage, collateral, tenor, and market conditions.

### 10. Refinancing and maturity risk
Summarize the maturity schedule. Identify refinancing windows and concentration risk. Rate refinancing risk as low / manageable / elevated with reasoning.

## Output Format

Credit memo with compact tables. Sections:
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

## Required Metrics (where available)
- EBITDA: last 3 years + 3-year projection
- Total Debt / EBITDA, Net Debt / EBITDA
- EBITDA / Interest Expense
- Debt maturity profile
- Existing debt by instrument or layer

## Rules
- Exact dates on all unstable inputs
- Distinguish sourced facts from estimates and credit assumptions
- Never invent debt terms or covenant packages as fact
- Present a recommendation with judgment, not just a mechanical leverage output
