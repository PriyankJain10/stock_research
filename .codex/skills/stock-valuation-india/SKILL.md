---
name: stock-valuation-india
description: Perform fundamental analysis and valuation of Indian stocks using sector-specific metrics and ratios. Use this skill whenever the user asks about stock analysis, company valuation, investment evaluation, fundamental analysis, or mentions specific Indian stocks (NSE/BSE listed companies). Also trigger for queries about whether a stock is overvalued/undervalued, fair value estimation, peer comparison, sector analysis, or investment recommendations. This skill applies the appropriate valuation framework based on the company's sector and provides comprehensive analysis.
---

# Stock Valuation Analysis - India

This skill enables comprehensive fundamental analysis of Indian stocks using sector-appropriate valuation metrics, while balancing quantitative ratios with qualitative factors.

## Core Principle

**Sector-first approach with holistic analysis**: Different sectors require different valuation lenses. This skill identifies the sector, applies the most relevant valuation ratios (giving them 60-70% weight), and complements with qualitative assessment of sector dynamics, competitive positioning, and momentum factors (30-40% weight).

## When to Use This Skill

Trigger this skill for:
- "Analyze [company name]"
- "Is [stock] overvalued or undervalued?"
- "What's the fair value of [company]?"
- "Should I invest in [stock]?"
- "Compare [company A] vs [company B]"
- "How does [company] stack up against peers?"
- Any mention of fundamental analysis, valuation multiples, or stock screening

## Preferred Tools

Prefer these tools when available:
- `mcp__growwmcp__curate_symbols`: Resolve the exact NSE/BSE listed entity before analysis.
- `mcp__growwmcp__fetch_stocks_fundamental_data`: Pull core fundamentals, financial statements, shareholding pattern, and mutual-fund ownership.
- `mcp__growwmcp__fetch_fundamentals_screener`: Find direct Indian peers by sector, market-cap bucket, valuation, growth, or quality filters.
- `mcp__growwmcp__get_ltp`: Get current price context for one or more candidate symbols.
- `mcp__growwmcp__get_quotes_and_depth`: Use when you need live quote confirmation or market-depth context for the exact instrument.
- `mcp__growwmcp__fetch_historical_candle_data`: Use for multi-year price trend context and drawdown/re-rating checks.
- `mcp__growwmcp__fetch_market_movers_and_trending_stocks_funds`: Use for current market-interest context and popular peer discovery.
- `mcp__growwmcp__fetch_technical_screener`: Use only as a supporting signal for momentum, RSI, breakouts, or liquidity screens.
- `mcp__growwmcp__get_historical_technical_indicators`: Use only for momentum confirmation, not as the core valuation method.
- `mcp__growwmcp__resolve_market_time_and_calendar`: Call before any reasoning about "today", "current", or market-open status.
- `mcp__growwmcp__calculator`: Use for CAGR, valuation premium/discount, ratio, and sensitivity calculations.
- `web`: Use for recent news, exchange disclosures, annual reports, investor presentations, and other unstable or citation-sensitive information.

Do not invent sector-specific metrics that are not available from tools or cited sources. Mark them as unavailable and continue with the best supported analysis.

## Analysis Workflow

### Step 1: Identify the Sector

First, determine which sector(s) the company operates in. If diversified across multiple sectors, identify the primary revenue contributor.

**Read the sector metrics reference:**
```
.codex/skills/stock-valuation-india/references/sector-metrics.md
```

Match the company to one of the 30+ sectors covered.

### Step 2: Gather Financial Data

Collect the following data points (from latest available financials):

Preferred sequence:
1. Use `mcp__growwmcp__curate_symbols` to resolve the company.
2. Use `mcp__growwmcp__fetch_stocks_fundamental_data` for the latest reported fundamentals and financial statements.
3. Use `mcp__growwmcp__get_ltp` or `mcp__growwmcp__get_quotes_and_depth` for the current market price.
4. Use `web` only for recent developments, filing corroboration, or data unavailable through `growwmcp`.

**For All Companies:**
- Market capitalization
- Current stock price
- Book value per share
- Earnings per share (EPS)
- Revenue (annual/quarterly trends)
- EBITDA
- Debt levels
- Cash flow from operations

**Sector-Specific Metrics:**
Based on the sector identified, gather the specific metrics needed:
- Banks: ROE, NPA ratios, Capital adequacy
- IT Services: Employee count, utilization rates, deal pipeline
- FMCG: Volume growth, distribution reach
- Pharma: R&D spend, ANDA/patent filings
- Real Estate: Land bank, NAV calculation
- Telecom: Subscriber count, ARPU, spectrum holdings
- Cement: Capacity, utilization, cost per tonne
- etc. (refer to sector-metrics.md for full list)

### Step 3: Calculate Primary Valuation Ratios

Compute the **sector-appropriate primary ratios** as defined in sector-metrics.md.

For example:
- **Banks:** Calculate P/B and ROE
- **IT Services:** Calculate P/E and EV/EBITDA
- **FMCG:** Calculate P/E and EV/EBITDA
- **Cement:** Calculate EV/tonne and EV/EBITDA
- **Telecom:** Calculate EV/EBITDA and EV/Subscriber

**Weighting: Give these ratios 60-70% importance in your final assessment.**

### Step 4: Peer Comparison

Identify 3-5 direct competitors in the same sector. Calculate their primary ratios and compare:

Use `mcp__growwmcp__fetch_fundamentals_screener` to shortlist Indian peers, then pull comparable financial data for the final peer set with `mcp__growwmcp__fetch_stocks_fundamental_data`.

- Show where the company stands (below/at/above peer median)
- Calculate percentile ranking
- Note any outliers and explain why
- Consider market cap buckets (large cap vs mid cap vs small cap)

### Step 5: Historical Trend Analysis

Analyze 3-5 year historical trends:
- How have the key ratios evolved?
- Are margins expanding or contracting?
- Is revenue growth accelerating or decelerating?
- Debt trajectory (deleveraging or adding leverage)

Use reported financial history from `mcp__growwmcp__fetch_stocks_fundamental_data` for fundamentals and `mcp__growwmcp__fetch_historical_candle_data` for price re-rating context. Do not substitute technical indicators for fundamental trend analysis.

### Step 6: Qualitative Assessment (30-40% weight)

Now evaluate qualitative factors:

**A. Sector Health & Dynamics**
- Is the sector growing or mature/declining?
- Regulatory environment (favorable/neutral/restrictive)
- Competitive intensity
- Entry barriers
- Technology disruption risk

**B. Company-Specific Factors**
- **Competitive Moat:** Pricing power, brand strength, network effects, switching costs
- **Management Quality:** Track record, capital allocation, corporate governance
- **Market Position:** Market share trends, market leader or challenger
- **Growth Visibility:** Order book (for capital goods), new product pipeline (pharma/FMCG), expansion plans

**C. Momentum Factors**
- Recent news/developments
- Earnings surprise history
- Analyst upgrades/downgrades
- Institutional ownership trends
- Promoter holding changes

Use `web` for recent developments and direct source corroboration. Use `mcp__growwmcp__fetch_market_movers_and_trending_stocks_funds`, `mcp__growwmcp__fetch_technical_screener`, and `mcp__growwmcp__get_historical_technical_indicators` only as supporting signals for current market tone.

**D. Tailwinds & Headwinds**
- **Tailwinds:** Government policies, sector demand drivers, favorable macro trends
- **Headwinds:** Input cost pressures, regulatory risks, technological obsolescence, competition

### Step 7: Red Flags Check

Screen for warning signs:
- Very high or very low valuations without clear justification
- Deteriorating margins without explanation
- Rising debt without revenue growth
- Frequent exceptional items
- Corporate governance concerns
- Promoter pledging of shares
- Working capital stress (rising receivables days)
- Consistent underperformance vs peers

### Step 8: Synthesize and Conclude

Combine quantitative and qualitative assessments:

**Valuation Verdict:**
- **Undervalued:** Primary ratios below peers + positive qualitative factors
- **Fairly Valued:** Primary ratios in line with peers + balanced qualitative factors  
- **Overvalued:** Primary ratios above peers + negative qualitative factors
- **Nuanced:** When quantitative and qualitative signals conflict (explain the divergence)

**Investment Perspective:**
- **Buy/Accumulate:** Undervalued with strong fundamentals and positive momentum
- **Hold:** Fairly valued, monitoring needed
- **Reduce/Sell:** Overvalued or deteriorating fundamentals
- **Avoid:** Significant red flags present

## Output Structure

Present your analysis in this format:

```
# Stock Analysis: [Company Name] ([Ticker])

## Executive Summary
- Sector: [Sector Name]
- Current Price: ₹[X]
- Market Cap: ₹[X] Cr
- Valuation Verdict: [Undervalued/Fairly Valued/Overvalued]
- Investment Perspective: [Buy/Hold/Sell/Avoid]

## Sector Context
[Brief overview of the sector, current dynamics, and why the chosen valuation metrics matter for this sector]

## Quantitative Analysis (60-70% weight)

### Primary Valuation Ratios
[Company Name]: [Ratio 1] = [Value], [Ratio 2] = [Value]

| Metric | [Company] | Peer 1 | Peer 2 | Peer 3 | Sector Median |
|--------|-----------|--------|--------|--------|---------------|
| [Ratio 1] | [X] | [X] | [X] | [X] | [X] |
| [Ratio 2] | [X] | [X] | [X] | [X] | [X] |

**Assessment:** [Is the company trading at a premium or discount to peers? By how much?]

### Additional Financial Metrics
- Revenue Growth (3Y CAGR): [X]%
- EBITDA Margin: [X]%
- Debt/Equity: [X]
- ROE/ROCE: [X]%
- [Sector-specific metric]: [X]

### Historical Trends
[3-5 year trend analysis of key ratios and financial metrics]

## Qualitative Analysis (30-40% weight)

### Sector Health
[Current sector dynamics, growth outlook, regulatory environment]

### Competitive Position
[Market share, competitive moat, differentiation]

### Management & Governance
[Track record, capital allocation, any governance concerns]

### Tailwinds
- [Tailwind 1]
- [Tailwind 2]

### Headwinds
- [Headwind 1]
- [Headwind 2]

### Momentum Factors
[Recent developments, news, trends]

## Red Flags
[Any warning signs identified, or "None identified" if clean]

## Conclusion

**Valuation Summary:**
Based on [primary ratio 1] of [X] vs sector median of [Y] and [primary ratio 2] of [A] vs sector median of [B], the stock is trading at a [X]% [premium/discount] to peers.

**Balanced View:**
[Synthesize quantitative and qualitative factors. Explain if they align or conflict.]

**Investment Perspective:** [Buy/Hold/Sell/Avoid]
[Final recommendation with key supporting points]

## Key Risks to Monitor
1. [Risk 1]
2. [Risk 2]
3. [Risk 3]

---
*Disclaimer: This analysis is for informational purposes only and not investment advice. Conduct your own due diligence and consult a financial advisor.*
```

## Special Cases & Variations

### Multi-Sector Conglomerates

For diversified companies (like Reliance Industries, ITC, Mahindra & Mahindra):
1. Break down revenue by segment
2. Apply sector-specific metrics to each segment
3. Use sum-of-the-parts (SOTP) valuation
4. Assign appropriate multiples to each business
5. Consider holding company discount if applicable

### Loss-Making Companies

For companies with negative earnings:
- Skip P/E ratio
- Focus on EV/Sales, P/B (if positive book value)
- Analyze path to profitability
- Use DCF if long-term cash flow visibility exists
- Consider Price/Sales relative to profitable peers at similar growth stage

### Newly Listed Companies (IPOs)

For companies with limited trading history:
- Compare issue price valuations to peers
- Analyze grey market premium (if available)
- Focus on financial fundamentals vs. current market price
- Consider lock-in period and promoter holding
- Evaluate use of IPO proceeds

### High-Growth vs. Value Stocks

**High-Growth Stocks:**
- May trade at premium valuations (higher P/E, EV/EBITDA)
- Justify premium based on growth rates (PEG ratio)
- Focus on revenue growth, market opportunity size
- Accept higher multiples if growth sustainable

**Value Stocks:**
- Trading below intrinsic value
- Focus on asset values (P/B, NAV)
- Look for catalysts that could unlock value
- Consider turnaround potential

## Data Sources to Leverage

When performing analysis, prefer this order:
- `mcp__growwmcp__curate_symbols` for symbol/entity resolution
- `mcp__growwmcp__fetch_stocks_fundamental_data` for financial numbers and ownership data
- `mcp__growwmcp__fetch_fundamentals_screener` for peer discovery and filtered peer lists
- `mcp__growwmcp__get_ltp` and `mcp__growwmcp__get_quotes_and_depth` for live price context
- `mcp__growwmcp__fetch_historical_candle_data` for price-trend context
- `mcp__growwmcp__fetch_market_movers_and_trending_stocks_funds`, `mcp__growwmcp__fetch_technical_screener`, and `mcp__growwmcp__get_historical_technical_indicators` for supporting momentum context
- `web` for recent news, filings, investor presentations, exchange disclosures, and exact-date citations

If data is not readily available, acknowledge gaps and work with what the user provides or what you can access.

## Calibration Guidelines

**When to be Bullish (Buy/Accumulate):**
- Primary ratios 15-30% below peer median + Strong qualitative factors
- Temporary headwinds but strong fundamentals (opportunity to accumulate)
- Sector tailwinds + company gaining market share

**When to be Neutral (Hold):**
- Primary ratios within ±10% of peer median
- Mixed signals (valuation attractive but qualitative concerns, or vice versa)
- Awaiting clarity on key developments

**When to be Bearish (Reduce/Sell):**
- Primary ratios 20%+ above peer median without justification
- Deteriorating fundamentals (margins compressing, market share loss)
- Significant red flags or governance concerns

**When to Avoid:**
- Multiple red flags present
- Sector facing structural decline
- Severe governance or financial irregularities

## Important Reminders

1. **Sector-first approach:** Always start by identifying the sector and using appropriate metrics
2. **Weight primary ratios heavily (60-70%):** These are battle-tested metrics for that sector
3. **Don't ignore qualitative factors (30-40%):** Numbers don't tell the full story
4. **Peer comparison is critical:** Absolute values matter less than relative positioning
5. **Time horizon matters:** Short-term trading vs long-term investing require different lenses
6. **Risk disclosure:** Always include appropriate disclaimers
7. **Acknowledge uncertainty:** If data is incomplete or analysis has limitations, state them clearly
8. **Be balanced:** Present both bull and bear cases
9. **Prefer tool-backed numbers:** Do not manually estimate a metric if a reliable tool or cited filing can provide it
10. **Use exact dates for unstable inputs:** Recent price, news, holding changes, and market status should be dated explicitly

## Examples

### Example 1: Bank Analysis

User: "Analyze HDFC Bank"

Response would:
1. Identify sector: Banks
2. Calculate P/B and ROE (primary ratios per sector-metrics.md)
3. Compare with ICICI Bank, Axis Bank, Kotak Mahindra Bank
4. Show P/B of 2.8x vs peer median 2.2x (premium)
5. Assess qualitative: Strong brand, superior asset quality, but high valuation
6. Conclude: Fairly valued to slightly expensive, Quality name but limited margin of safety at current levels

### Example 2: IT Services

User: "Should I invest in Infosys?"

Response would:
1. Identify sector: IT Services
2. Calculate P/E and EV/EBITDA
3. Compare with TCS, Wipro, HCL Tech, Tech Mahindra
4. Assess growth rates, margins, deal pipeline
5. Qualitative: Client mix, digital revenue, attrition rates, sector headwinds (slow demand)
6. Conclude: Based on P/E of 28x vs sector median 25x, moderate premium. Considering sector headwinds but strong fundamentals, rate as Hold/Accumulate on dips

### Example 3: Comparative Analysis

User: "Compare Asian Paints vs Berger Paints"

Response would:
1. Identify sector: Consumer Durables / Paints
2. Calculate P/E and EV/Sales for both
3. Show comparative table with margins, growth, distribution
4. Qualitative comparison: market leadership, brand, pricing power
5. Conclude with relative preference based on valuation gap and growth potential

## Continuous Improvement

This skill should evolve based on:
- Market regime changes (bull vs bear markets may shift appropriate multiples)
- Regulatory updates (new accounting standards, sectoral regulations)
- Sector evolution (new metrics becoming relevant)
- User feedback on analysis quality

---

**Remember:** The goal is not to predict stock prices, but to provide a structured, objective assessment of whether a company's current valuation is justified by its fundamentals and prospects. Be intellectually honest, balanced, and acknowledge uncertainty where it exists.
