---
name: dcf-valuation
description: Builds analyst-style DCF valuations with bull/base/bear scenarios for public companies. Use when asked for a discounted cash flow valuation, pitch-book valuation page, intrinsic value estimate, or fair value with sensitivity analysis — from only a company name or minimal input.
---

# DCF Valuation

Produce a Goldman Sachs-style pitch-book DCF from a company name alone. Source the latest financials, label every input as fact or assumption, build the model explicitly, and deliver a compact pitch-book page.

## MCP Tools (read-only)

Prefer these when available:
- `growwmcp.curate_symbols` — resolve correct listed entity and exchange
- `growwmcp.fetch_stocks_fundamental_data` — financials, ratios, debt, cash
- `growwmcp.fetch_fundamentals_screener` — peers for sanity-checking assumptions
- `growwmcp.get_ltp` / `growwmcp.get_quotes_and_depth` — current price and market cap
- `growwmcp.resolve_market_time_and_calendar` — before any date-based reasoning
- `growwmcp.calculator` — valuation bridges, sensitivities, derived metrics

For symbol lookup, quotes, historical OHLC, and instrument metadata, use read-only `kite` tools if available. Never use order-placement, margin, or account-position tools.

Use `web` for official filings, investor-relations materials, and earnings presentations when MCP data is incomplete.

## Do Not Use For

- Pure comps-only or LBO work
- Private companies with no credible financial data (unless user asks for illustrative only)

## Workflow

### 1. Resolve the entity
Identify ticker, exchange, reporting currency, and fiscal year-end. If multiple listings exist, pick one and state why. If not public, say so.

### 2. Gather inputs
Pull latest annual and quarterly results. Capture exact dates for: financial period, share price, market cap, debt/cash, risk-free rate.

### 3. Label every input
- `Sourced fact` — from reported data
- `Estimated / inferred` — derived or approximated
- `Valuation assumption` — judgment call

Never present an estimate as reported fact.

### 4. Build the 5-year UFCF forecast
Forecast and justify: revenue growth, EBITDA margin, tax rate, D&A, capex, NWC.

Required lines: Revenue → EBITDA → EBIT → Taxes on EBIT → NOPAT → D&A → Capex → ΔNWC → UFCF

Formulas:
- `EBIT = EBITDA − D&A`
- `NOPAT = EBIT × (1 − tax rate)`
- `UFCF = NOPAT + D&A − Capex − ΔNWC`

### 5. Build WACC explicitly
Show: risk-free rate, beta, ERP, cost of equity (CAPM), pre-tax cost of debt, tax-adjusted cost of debt, D/E weights, final WACC. Add one-line justification.

### 6. Terminal value — two methods
- Perpetuity growth: state rate, show formula
- Exit multiple: state metric (usually EV/EBITDA), justify vs peers

### 7. Bridge to equity value
Show discount factors, PV of each FCF year, PV of terminal value. Bridge EV → equity value using debt and cash. Produce implied share price if shares outstanding are available.

### 8. Sensitivity analysis
- WACC × terminal growth rate
- WACC × exit multiple
- Bull / Base / Bear cases with driver narrative

### 9. Peer cross-check
3–5 peers: compare revenue growth, EBITDA margin, trading EV/EBITDA. Use to sanity-check margins and exit multiple.

## Output Format

Pitch-book valuation page with compact tables. Sections:
1. Company overview
2. Data summary and source audit
3. Executive valuation summary
4. Key operating assumptions
5. 5-year UFCF forecast
6. WACC build
7. Terminal value
8. PV bridge
9. Sensitivity tables
10. Peer cross-check
11. Key value drivers and risks
12. Bull / Base / Bear scenarios

## Rules
- Exact dates on all unstable inputs
- Show formulas inline
- If data is missing: list what's missing, state the assumption used, describe valuation impact
- Skip textbook explanations unless they directly support the model
