---
name: dcf-valuation
description: Use when asked to build a discounted cash flow valuation, pitch-book valuation page, or bull/base/bear valuation for a public company from only the company name or minimal company input.
---

# DCF Valuation

## Overview

Use this skill to produce an analyst-style DCF when the user provides only a company name or sparse context. The skill prioritizes latest sourced financial data, explicit assumptions, clear formulas, and a pitch-book-ready output structure.

## Preferred MCP Research Tools

Use these read-only MCP tools when available:
- `growwmcp.curate_symbols` to resolve the correct listed entity and exchange
- `growwmcp.fetch_stocks_fundamental_data` for financial statements, ratios, debt, cash, and shareholding context
- `growwmcp.fetch_fundamentals_screener` to find peer companies and sanity-check valuation and operating assumptions
- `growwmcp.get_ltp` or `growwmcp.get_quotes_and_depth` for current price and market-value inputs
- `growwmcp.resolve_market_time_and_calendar` before any date-based market reasoning
- `growwmcp.calculator` for valuation bridges, sensitivities, and derived metrics

If `kite` read-only market-data tools are available, use them only for:
- symbol or instrument lookup
- quotes, LTP, or market depth
- historical price or OHLC data
- instrument metadata

Do not use any order-placement, order-update, order-cancel, margin, or account-position tools for this skill.

## Other Useful Tools

- Use `web` to verify unstable facts and to pull official filings, investor relations materials, earnings presentations, exchange disclosures, and recent management guidance when the MCP data is incomplete or needs source corroboration.
- Prefer official company, exchange, and regulatory sources over secondary summaries when browsing.

## When To Use

- "Build a DCF for Apple"
- "Create a Goldman-style valuation page for Reliance"
- "Give me a bull/base/bear valuation from company name only"
- "Fetch the inputs and figure out the rest"

Do not use this skill for:
- Pure comps-only valuation work
- LBO or merger model requests
- Private-company valuation when no credible financial data is available and the user has not asked for illustrative assumptions

## Workflow

### 1. Resolve The Entity

- Identify the correct listed company, ticker, exchange, reporting currency, and fiscal year-end.
- If multiple entities or listings exist, choose one and state why.
- If the company is not public, say so immediately and either stop or proceed with clearly illustrative assumptions only if the user wants that.

### 2. Gather Inputs From Primary Sources

- Use the latest available reported annual and quarterly results, filings, earnings materials, and current market data.
- Prefer primary and near-primary sources: annual report, 10-K, 10-Q, results presentation, investor relations site, exchange filings, and current market data tools.
- Use `web` for official filings and investor-relations documents when exact reported inputs or citations are missing from MCP data.
- Use `growwmcp.curate_symbols` first to resolve the correct public company.
- Prefer `growwmcp.fetch_stocks_fundamental_data` for core company financials and ratios.
- Use `growwmcp.get_ltp` or `growwmcp.get_quotes_and_depth` for live price inputs.
- Use `growwmcp.fetch_fundamentals_screener` to assemble the peer sanity-check set.
- Capture exact dates for:
  - Latest financial period used
  - Share price
  - Market cap
  - Debt and cash figures where available
  - Risk-free rate and any market inputs

### 3. Separate Facts From Assumptions

- Label every major input as one of:
  - `Sourced fact`
  - `Estimated / inferred`
  - `Valuation assumption`
- If an input is missing, state what is unavailable and use a reasonable assumption only when necessary.
- Never present an estimate as if it were reported data.

### 4. Build The Operating Forecast

- Forecast 5 years of unlevered free cash flow.
- Include and justify:
  - Revenue growth
  - EBITDA margin
  - Tax rate
  - D&A
  - Capex
  - Net working capital
- Keep assumptions consistent with company history, management guidance, sector dynamics, and peers.

Required forecast lines:
- Revenue
- EBITDA
- EBIT
- Taxes on EBIT
- NOPAT
- D&A
- Capex
- Change in NWC
- UFCF

Required formulas:
- `EBIT = EBITDA - D&A`
- `NOPAT = EBIT × (1 - tax rate)`
- `UFCF = NOPAT + D&A - Capex - Change in NWC`

### 5. Build WACC Explicitly

- Show:
  - Risk-free rate
  - Beta
  - Equity risk premium
  - Cost of equity via CAPM
  - Pre-tax cost of debt
  - Tax-adjusted cost of debt
  - Debt / equity weights
  - Final WACC
- Add a short justification for why the selected WACC is appropriate.

### 6. Calculate Terminal Value Two Ways

- Perpetuity growth method:
  - State terminal growth rate
  - Show formula
- Exit multiple method:
  - State the metric used, usually EV/EBITDA
  - State the exit multiple
  - Justify it against peers

### 7. Bridge To Equity Value

- Show discount factors and present values for each year.
- Show present value of terminal value.
- Bridge enterprise value to equity value using debt, cash, and any clear adjustments.
- If shares outstanding are available, produce implied value per share.

### 8. Pressure-Test The Valuation

- Include:
  - WACC vs terminal growth sensitivity
  - WACC vs exit multiple sensitivity
  - Bull / Base / Bear cases
- Explain the main drivers of the range:
  - Growth
  - Margins
  - Capex intensity
  - Working capital needs
  - Cost of capital
  - Terminal assumptions

### 9. Cross-Check Against Peers

- Identify a relevant comp set.
- Compare at minimum:
  - Revenue growth
  - EBITDA margin
  - Trading EV/EBITDA, and EV/EBIT if available
- Use peers to sanity-check margins, terminal assumptions, and exit multiple.
- If exact peer data is unavailable, say so and use clearly labeled estimates.

## Output Format

Write the result as a clean investment banking pitch-book valuation page. Prefer compact tables over long prose.

Required sections:
1. Company overview
2. Data summary and source audit
3. Executive valuation summary
4. Key operating assumptions
5. 5-year UFCF forecast
6. WACC
7. Terminal value
8. Present value bridge
9. Sensitivity analysis
10. Comparable companies cross-check
11. Key value drivers and risks
12. Bull / Base / Bear scenarios

## Response Rules

- Use exact dates for unstable data.
- Cite or name the source for each major input when possible.
- Be concise, numeric, and explicit.
- Show formulas directly.
- Distinguish clearly between sourced facts and assumptions.
- If information is incomplete, first list:
  - Missing inputs
  - Assumptions used
  - Likely valuation impact
- Avoid generic textbook explanations unless they directly support the model.

## Default Invocation Pattern

When invoked with only a company name, begin with:

`Build a complete DCF valuation for [COMPANY NAME] using the latest available reported financials, market data, and peer benchmarks. Resolve the correct entity yourself, fetch the required inputs, label sourced facts versus assumptions, and present the result as a Goldman Sachs-style pitch-book valuation page with formulas, sensitivity tables, and bull/base/bear scenarios.`
