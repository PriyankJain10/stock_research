---
name: trading-comps
description: Builds equity-research-style trading comparable companies analyses and peer multiple valuations for public companies. Use when asked for a comps table, peer valuation, comparable companies analysis, or premium/discount benchmarking against peers — from only a company name or minimal input.
---

# Trading Comps

Produce a Citi-style equity research comparable companies page from a company name alone. Select the right peer group, source latest market and financial data, and deliver a compact comps table with implied valuation ranges.

## MCP Tools (read-only)

Prefer these when available:
- `growwmcp.curate_symbols` — resolve subject company and candidate peers
- `growwmcp.fetch_stocks_fundamental_data` — peer financials and core valuation inputs
- `growwmcp.fetch_fundamentals_screener` — identify 10–15 relevant public peers
- `growwmcp.get_ltp` / `growwmcp.get_quotes_and_depth` — current price, market cap, and quotes
- `growwmcp.fetch_market_movers_and_trending_stocks_funds` — secondary peer-discovery aid for sector leaders
- `growwmcp.resolve_market_time_and_calendar` — before any date-based reasoning
- `growwmcp.calculator` — percentile ranges, implied valuations, bridge math

Use read-only `kite` tools for symbol lookup, quotes, OHLC, and instrument metadata. Never use order-placement, margin, or account-position tools.

## Do Not Use For

- Private-company valuation
- Transaction comps or precedent transactions
- DCF-only or LBO work
- Cases where no credible public peers exist

## Workflow

### 1. Resolve the entity
Confirm listed company, ticker, exchange, reporting currency, and sector. If not public, stop.

### 2. Gather inputs
Latest reported financials and market data. Capture exact dates for: share price, market cap, enterprise value inputs, latest financial periods used.

### 3. Build a defensible peer group
Identify 10–15 public peers using `growwmcp.fetch_fundamentals_screener`. Prioritize: business model similarity, end market, margin structure, growth profile, geography, capital intensity. State why peers belong in the set. Flag weaker comparables.

### 4. Label every input
- `Sourced fact`
- `Estimated / inferred`
- `Valuation assumption`

If a peer metric is unavailable, say so — do not fabricate it.

### 5. Build the comparable companies table
For subject and each peer, include where available:
- Company name, ticker, share price, market cap, enterprise value
- Revenue, EBITDA, EBITDA margin
- EV/Revenue, EV/EBITDA, P/E
- Revenue growth

Use the latest consistent period across the table; note the period used.

### 6. Calculate trading ranges
For EV/Revenue, EV/EBITDA, and P/E (where meaningful):
- 25th percentile, median, 75th percentile

If a multiple is not meaningful for this peer set, exclude it with a brief reason.

### 7. Apply multiples to the subject company
Show: multiple × subject metric = implied EV (or equity value). Bridge to implied share price using debt and cash where available.

### 8. Premium or discount factors
Explain whether the subject deserves a premium, parity, or discount based on: growth, margins, scale, business mix, capital intensity, geography, cyclicality, governance, balance sheet.

### 9. Identify the best peers
Call out the most comparable names and distinguish the core comp set from broader reference names. Note if outliers should be excluded and explain the judgment.

## Output Format

Comparable companies valuation page, compact tables. Sections:
1. Company overview
2. Data summary and source audit
3. Peer group selection and rationale
4. Comparable companies table
5. Percentile valuation ranges
6. Implied valuation of subject company
7. Premium / discount considerations
8. Growth comparison
9. Quality screen and closest peers
10. Key takeaways

## Required Metrics Per Peer (where available)
- EV/EBITDA, EV/Revenue, P/E
- Revenue, EBITDA, EBITDA margin
- Revenue growth or closest available growth metric

## Rules
- Exact dates on all unstable inputs
- Distinguish sourced facts from estimates
- If a multiple is not meaningful, say so and exclude it
- Never invent peer metrics
