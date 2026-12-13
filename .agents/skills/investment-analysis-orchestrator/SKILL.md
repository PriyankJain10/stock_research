---
name: investment-analysis-orchestrator
description: Orchestrates multi-workstream public-company investment analysis by selecting relevant finance skills, running them in parallel via subagents, and synthesizing a single consolidated verdict. Use when asked for a full investment view, comprehensive company analysis, or when the question spans valuation, credit, comps, and recommendation — and the work should be split across subagents.
---

# Investment Analysis Orchestrator

Meta-orchestrator for public-company analysis. Decides which finance skills are relevant, spawns one subagent per skill, then reconciles the outputs into a single decision-ready verdict.

## Tools

Use `web` when downstream work needs official filings, IR pages, exchange disclosures, or recent developments — especially to resolve conflicts between workstreams.

Downstream skills should prefer read-only `growwmcp` tools: `curate_symbols`, `fetch_stocks_fundamental_data`, `fetch_fundamentals_screener`, `get_ltp`, `get_quotes_and_depth`, `fetch_market_movers_and_trending_stocks_funds`, `resolve_market_time_and_calendar`, `calculator`. Read-only `kite` tools are acceptable for quotes, OHLC, and instrument metadata. Never delegate order-placement, margin, or account-position tools.

## Do Not Use For

- Single-workstream requests that clearly map to one skill
- Private companies
- Situations where subagent/delegation capability is unavailable

## Available Downstream Skills

| Skill | Use when |
|---|---|
| `dcf-valuation` | Intrinsic value or long-term valuation matters |
| `trading-comps` | Peer benchmarking or market multiples matter |
| `debt-capacity-analysis` | Leverage, financing, or refinancing matters |
| `investment-committee-memo` | Recommendation framing or sponsor view matters |
| `india-equity-research-report` | Indian company, strict filing-grade sourcing needed |
| `india-competitive-landscape` | User named specific Indian companies to compare |
| `stock-valuation-india` | Indian company, sector-specific fundamental analysis needed |

Default to 2–4 skills. Do not run all skills by default. Briefly state why each selected skill is relevant.

## Recommended Bundles

- **Quick valuation:** `dcf-valuation` + `trading-comps`
- **India sourced fact pack:** `india-equity-research-report`
- **India sector valuation:** `stock-valuation-india` + `trading-comps`
- **India peer comparison:** `india-competitive-landscape`
- **Full fundamental view:** `dcf-valuation` + `trading-comps`
- **India full fundamental:** `india-equity-research-report` + `stock-valuation-india` + `dcf-valuation` + `trading-comps`
- **Sponsor / leveraged lens:** `trading-comps` + `debt-capacity-analysis` + `investment-committee-memo`
- **Full IC-style verdict:** `dcf-valuation` + `trading-comps` + `debt-capacity-analysis` + `investment-committee-memo`

## Workflow

### 1. Resolve entity and intent
Confirm public company, ticker, exchange, and sector. Determine what the user actually wants: intrinsic valuation, relative valuation, credit view, recommendation, or full synthesis. If not public, stop.

### 2. Select skills
Apply the routing table and guardrails above. State selection rationale.

### 3. Spawn subagents in parallel
One subagent per skill. Give each a bounded, specific task. Each subagent should: use only its assigned skill, prefer read-only growwmcp and kite tools, avoid order/margin/position tools, separate sourced facts from assumptions, return a compact decision-useful summary.

**Subagent prompt templates:**

`dcf-valuation`: Build a complete DCF valuation for [COMPANY]. Return: valuation range, key assumptions, main sensitivities, primary value drivers, biggest DCF weakness. Label facts vs assumptions.

`trading-comps`: Build a trading comps analysis for [COMPANY]. Return: peer set quality, valuation range from multiples, closest peers, premium/discount reasoning, biggest caveat. Label facts vs assumptions.

`debt-capacity-analysis`: Analyze debt capacity for [COMPANY]. Return: EBITDA profile, leverage/coverage tolerance, prudent capacity range, refinancing risk, biggest credit constraint. Label facts vs assumptions.

`investment-committee-memo`: Build an IC-style view for [COMPANY]. Return: core thesis, valuation framing, return logic, key risks, bottom-line recommendation. Label facts vs assumptions.

`india-equity-research-report`: Build a sourced assessment of [COMPANY/TICKER]. Return: key business, financial, price-performance, and shareholding findings. Source-backed figures only, flag stale data, mark unavailable metrics explicitly.

`india-competitive-landscape`: Compare the specified Indian listed companies. Return: key comparative metrics, strategic ranking, competitive differences, main risks, stale or unreported metrics flagged.

`stock-valuation-india`: Perform fundamental analysis of [COMPANY]. Return: sector, primary valuation ratios vs peers, qualitative assessment, red flags, valuation verdict (Undervalued/Fairly Valued/Overvalued). Label facts vs assumptions.

### 4. Normalize subagent outputs
Convert each workstream to: `workstream`, `resolved_entity`, `sources_used`, `sourced_findings`, `assumption_heavy_findings`, `core_conclusion`, `numerical_range`, `top_risks`, `confidence_level`, `main_caveat`.

If a subagent returns weak output, say so and reduce its influence.

### 5. Reconcile
Identify agreement and conflict. Explain whether conflicts stem from methodology, assumptions, source periods, or low-confidence data. Prefer better-sourced, lower-assumption evidence. Do not mechanically average conclusions.

### 6. Issue consolidated verdict

Required outputs:
- Overall recommendation
- Valuation stance
- Financing stance (if relevant)
- Confidence level
- What must be true for the thesis to work
- Biggest unresolved risk
- Next diligence priorities

Verdict labels: `Strong Positive` / `Positive with Key Risks` / `Mixed — Needs More Diligence` / `Negative` / `Not Underwritable on Current Facts`

## Output Format

Synthesis report with sections:
1. Selected analyses and rationale
2. Workstream findings
3. Cross-checks and contradictions
4. Consolidated verdict
5. Next diligence priorities

## Rules
- If subagents are unavailable, explain the limitation and either fall back to the most relevant single skill or ask the user how to proceed
- Never hide disagreement between workstreams
- Exact dates on unstable inputs
- Rank evidence quality; don't count conclusions
