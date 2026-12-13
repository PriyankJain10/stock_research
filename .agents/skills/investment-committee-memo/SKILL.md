---
name: investment-committee-memo
description: Builds Blackstone-style investment committee memos and sponsor-framed deal recommendations for public companies or public-to-private opportunities. Use when asked for an IC memo, deal memo, IC deck outline, or investment recommendation with return scenarios — from only a company or deal name.
---

# Investment Committee Memo

Produce a Blackstone-style IC memo from a company name or deal concept alone. Source the latest company and market data, label all deal assumptions explicitly, and deliver a presentation-ready investment case with a clear recommendation.

## MCP Tools (read-only)

Prefer these when available:
- `growwmcp.curate_symbols` — resolve the target company
- `growwmcp.fetch_stocks_fundamental_data` — financials, capital structure, ownership context
- `growwmcp.fetch_fundamentals_screener` — peers and industry sanity checks
- `growwmcp.get_ltp` / `growwmcp.get_quotes_and_depth` — current market value
- `growwmcp.fetch_market_movers_and_trending_stocks_funds` — sector leaders and comparables (secondary)
- `growwmcp.resolve_market_time_and_calendar` — before any date-based reasoning
- `growwmcp.calculator` — valuation and return scenario math

Use read-only `kite` tools for symbol lookup, quotes, OHLC, and instrument metadata. Never use order-placement, margin, or account-position tools.

## Do Not Use For

- Private companies with no public-data anchor
- Pure comps-only or DCF-only requests
- Cases where no reasonable return or valuation framing can be built from public data

## Workflow

### 1. Resolve the target and deal context
Identify company, ticker, exchange, reporting currency, and sector. Determine framing: minority/public investment, public-to-private, or sponsor evaluation. If deal terms are unknown, proceed with clearly labeled illustrative assumptions.

### 2. Gather inputs
Latest annual and quarterly financials, investor materials, current market data, and industry context. Capture exact dates for: share price, market cap, latest financial periods, any multiples used.

### 3. Label every input
- `Sourced fact`
- `Estimated / inferred`
- `Deal assumption`

Never present assumed purchase price, leverage, timing, or exit multiple as known fact.

### 4. Executive summary
Three paragraphs: the opportunity, why it is attractive, main return drivers and risks. IC-ready tone — not promotional.

### 5. Deal overview
Structure, transaction size, use of proceeds, timeline. If terms are not public, present an illustrative structure labeled clearly.

### 6. Company analysis
Business model, revenue drivers, competitive position, financial performance, margins, and cash generation. Focus on what matters to the investment decision.

### 7. Industry analysis
Market size, growth, structural trends, competitive dynamics, risks to the thesis. Tie directly to returns and downside risk.

### 8. Investment thesis
3–5 specific thesis points, each explaining how value is created: multiple re-rating, operational improvement, growth acceleration, margin expansion, or strategic repositioning. Make each point explicit and economically linked.

### 9. Valuation summary
Use multiple methods where possible: trading comps, DCF, precedent transaction logic, LBO/sponsor return framing. Describe the football-field ranges in words: valuation by method, where entry sits, most defensible range. If a method is weak, say so.

### 10. Returns analysis
IRR, cash-on-cash multiple, exit scenarios. If deal terms are not public, construct a labeled base case plus at least one upside and one downside scenario. Explain key return drivers: entry valuation, leverage, EBITDA growth, exit multiple, holding period.

### 11. Risks
Underwriting risks: macro, industry, execution, leverage/financing, valuation. Make the downside case legible, not perfunctory.

## Output Format

IC presentation deck outline, Blackstone-style tone. Slide-by-slide sections, compact bullets, tables where useful. Sections:
1. Executive summary
2. Deal overview
3. Company analysis
4. Industry analysis
5. Investment thesis
6. Valuation summary
7. Returns analysis
8. Risks and mitigants
9. Recommendation

## Required Metrics (where available)
- Revenue, EBITDA, margins, growth profile
- Current valuation and market multiples
- Return scenarios: IRR and cash-on-cash
- Valuation ranges by method
- Key deal assumptions: entry valuation, leverage, exit multiple

## Rules
- Exact dates on all unstable inputs
- Distinguish sourced facts from estimates and deal assumptions
- Never present invented deal terms as fact
- Clear judgment and recommendation — not just a data summary
