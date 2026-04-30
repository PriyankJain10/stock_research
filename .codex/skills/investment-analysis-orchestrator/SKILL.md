---
name: investment-analysis-orchestrator
description: Use when asked for a consolidated public-company investment view that may require multiple finance skills, such as valuation, comps, credit, forecasting, or investment-committee analysis, and the work should be split across subagents and synthesized into one verdict.
---

# Investment Analysis Orchestrator

## Overview

Use this skill as a meta-orchestrator for public-company analysis when one workstream is not enough. It decides which finance skills are relevant, runs them in parallel via subagents, then reconciles the results into a single decision-ready conclusion.

## Preferred MCP Research Tools

The downstream skills should prefer these read-only `growwmcp` tools wherever relevant:
- `curate_symbols`
- `fetch_stocks_fundamental_data`
- `fetch_fundamentals_screener`
- `get_ltp`
- `get_quotes_and_depth`
- `fetch_historical_candle_data`
- `fetch_technical_screener`
- `get_historical_technical_indicators`
- `fetch_market_movers_and_trending_stocks_funds`
- `resolve_market_time_and_calendar`
- `calculator`

If `kite` read-only market-data tools are available, downstream skills may use them only for:
- symbol or instrument lookup
- quotes, LTP, or market depth
- historical price or OHLC data
- instrument metadata

Do not delegate any order-placement, order-update, order-cancel, margin, or account-position tools.

## Other Useful Tools And Skills

- Use `web` when downstream work needs corroboration from official filings, investor-relations pages, exchange disclosures, or recent company and industry developments.
- Prefer primary sources and exact-date citations when reconciling conflicts across workstreams.
- When delegation is available, follow the `dispatching-parallel-agents` pattern: one focused subagent per independent workstream, bounded prompts, isolated scope, and parallel execution.

## When To Use

- "Give me a full investment view on Microsoft"
- "Analyze this public company and tell me whether it is attractive"
- "Run the relevant valuation, credit, and IC workstreams and consolidate the result"
- "Figure out which finance analyses matter here and synthesize the answer"

Do not use this skill for:
- Single-workstream requests that obviously map to one analysis skill
- Private-company requests
- Situations where no subagent or delegation capability is available

## Known Downstream Skills

- `dcf-valuation`
- `three-statement-model`
- `trading-comps`
- `debt-capacity-analysis`
- `investment-committee-memo`
- `stock-valuation-india`
- `india-equity-research-report`
- `india-competitive-landscape`

Select only the skills that materially improve the answer. Do not invoke all skills by default.

## Workflow

### 1. Resolve The Entity And Intent

- Resolve the correct public company, ticker, exchange, and sector.
- Determine the actual user intent:
  - intrinsic valuation
  - relative valuation
  - operating forecast
  - leverage / refinancing / credit view
  - overall investment recommendation
  - full diligence-style synthesis
- If the company is not public, stop and say the skill does not apply.

### 2. Select The Relevant Skills

Default routing logic:
- Use `dcf-valuation` when intrinsic value, fair value, or long-term valuation matters.
- Use `trading-comps` when peer benchmarking or market valuation matters.
- Use `three-statement-model` when forecast mechanics, statement linkage, or operating build matters.
- Use `debt-capacity-analysis` when leverage, financing, refinancing, or buyout feasibility matters.
- Use `investment-committee-memo` when the user wants a recommendation, sponsor framing, or a full investment case.
- Use `stock-valuation-india` when the company is an Indian listed stock and the user wants a sector-aware valuation verdict, overvalued/undervalued call, buy-hold-sell framing, peer-relative multiple analysis, or a practical single-stock fundamental assessment.
- Use `india-equity-research-report` when the company is an Indian listed company and the user wants strict source-by-source reporting, stale-data flags, shareholding analysis, equity-performance breakdown, or a citation-heavy research note.
- Use `india-competitive-landscape` when the user wants a multi-company Indian sector comparison, competitive landscape, peer ranking, or source-backed comparative table across specified Indian listed companies.

Recommended bundles:
- Quick valuation:
  - `dcf-valuation`
  - `trading-comps`
- India sourced fact pack:
  - `india-equity-research-report`
- India single-stock valuation:
  - `stock-valuation-india`
- India peer comparison:
  - `india-competitive-landscape`
- Full fundamental view:
  - `dcf-valuation`
  - `trading-comps`
  - `three-statement-model`
- India practical valuation view:
  - `stock-valuation-india`
  - `india-equity-research-report`
- India full fundamental view:
  - `stock-valuation-india`
  - `india-equity-research-report`
  - `dcf-valuation`
  - `trading-comps`
- India comparison plus valuation:
  - `stock-valuation-india`
  - `india-competitive-landscape`
  - `trading-comps`
  - `dcf-valuation`
- Sponsor / leveraged lens:
  - `trading-comps`
  - `debt-capacity-analysis`
  - `investment-committee-memo`
- Full IC-style verdict:
  - `dcf-valuation`
  - `trading-comps`
  - `debt-capacity-analysis`
  - `investment-committee-memo`
  - add `three-statement-model` only if forecast mechanics matter

Guardrails:
- Default to 2 to 4 subagents, not all skills.
- Do not add `three-statement-model` unless forecast mechanics matter.
- Do not add `investment-committee-memo` unless recommendation framing matters.
- For a single Indian listed-company valuation or buy-hold-sell request, prefer `stock-valuation-india` before generic multi-market valuation skills.
- Do not add `india-equity-research-report` unless the company is an Indian listed company or the user explicitly wants strict filing-grade sourcing and stale-data flags.
- Do not add `india-competitive-landscape` unless the user has provided a specific Indian comparison set or explicitly wants a comparative sector landscape across named Indian listed companies.
- Briefly state why each selected skill is relevant.

### 3. Spawn One Subagent Per Selected Skill

- Use one subagent per chosen skill.
- Run them in parallel when possible.
- If available, follow the `dispatching-parallel-agents` skill pattern rather than giving broad shared-context tasks.
- Give each subagent a bounded task, not a vague request to "analyze everything."
- Tell each subagent to:
  - use only its assigned skill
  - prefer read-only `growwmcp` research tools and read-only `kite` market-data tools where applicable
  - avoid any order, margin, or account-position tools
  - separate sourced facts from assumptions
  - return a compact, decision-useful summary

### 4. Use These Subagent Prompt Templates

For `dcf-valuation`:

```text
Use $dcf-valuation to build a complete DCF valuation for [COMPANY NAME]. Resolve the correct public entity if needed. Return a compact analyst summary with valuation range, key assumptions, major sensitivities, main drivers of value, and the biggest weakness in the DCF. Separate sourced facts from assumptions.
```

For `trading-comps`:

```text
Use $trading-comps to build a public-company trading comps analysis for [COMPANY NAME]. Return a compact summary with peer set quality, valuation range from trading multiples, closest peers, premium or discount explanation, and the biggest caveat in the peer set. Separate sourced facts from assumptions.
```

For `three-statement-model`:

```text
Use $three-statement-model to build a 5-year three-statement model for [COMPANY NAME]. Return a compact summary with revenue and EBITDA trajectory, key balance sheet and cash flow linkages, working capital and capex drivers, and the main forecast risk. Separate sourced facts from assumptions.
```

For `debt-capacity-analysis`:

```text
Use $debt-capacity-analysis to analyze debt capacity for [COMPANY NAME]. Return a compact summary with EBITDA profile, leverage and coverage tolerance, prudent debt capacity range, refinancing risk, and the biggest credit constraint. Separate sourced facts from assumptions.
```

For `investment-committee-memo`:

```text
Use $investment-committee-memo to build an investment committee style view for [COMPANY NAME]. Return a compact summary with core investment thesis, valuation framing, return logic, key risks, and bottom-line recommendation. Separate sourced facts from assumptions.
```

For `stock-valuation-india`:

```text
Use $stock-valuation-india to analyze [COMPANY NAME / TICKER] as an Indian listed stock. Resolve the exact listed entity first. Return a compact summary with sector, primary valuation metrics for that sector, peer-relative premium or discount, the most important qualitative factors, the valuation verdict, the investment stance, and any unsupported metrics that had to be left unavailable. Separate sourced facts from assumptions.
```

For `india-equity-research-report`:

```text
Use $india-equity-research-report to build a sourced investment-grade assessment of [COMPANY NAME / TICKER]. Return a compact summary with the most important business, financial, price-performance, and shareholding findings. Include only source-backed figures, flag stale data clearly, mark unavailable metrics explicitly, and separate sourced findings from unavailable or unsupported items.
```

For `india-competitive-landscape`:

```text
Use $india-competitive-landscape to compare the specified Indian listed companies. Return a compact summary with the most important comparative metrics, strategic ranking, key competitive differences, main risks, and any metrics that are stale or not publicly reported. Include only source-backed figures and separate sourced findings from unavailable items.
```

### 5. Normalize Each Subagent Output

Convert each workstream into this schema:
- `workstream`
- `resolved_entity`
- `sources_used`
- `sourced_findings`
- `assumption_heavy_findings`
- `core_conclusion`
- `numerical_range`
- `top_risks`
- `confidence_level`
- `main_caveat`

If a subagent returns weak output, say so and reduce its influence in the synthesis.

### 6. Reconcile The Workstreams

- Identify where outputs agree.
- Identify where outputs conflict.
- Use `web` to resolve unstable or disputed facts from primary sources when workstreams disagree on current-period inputs or recent developments.
- Use `web` to resolve disputed or stale Indian filing data when the `india-equity-research-report` workstream is selected.
- Explain whether conflicts come from:
  - different methodologies
  - different assumptions
  - different source periods
  - low-confidence data
- Prefer better-sourced, lower-assumption evidence over noisier outputs.
- Do not mechanically average conclusions.

### 7. Issue The Consolidated Verdict

Provide:
- overall recommendation
- valuation stance
- financing stance if relevant
- confidence level
- what must be true for the thesis to work
- biggest unresolved risk
- next diligence priorities

Recommended verdict labels:
- `Strong Positive`
- `Positive with Key Risks`
- `Mixed / Needs More Diligence`
- `Negative`
- `Not Underwritable on Current Facts`

## Output Format

Return a synthesis report with these sections:
1. Selected analyses and why
2. Workstream findings
3. Cross-checks and contradictions
4. Consolidated verdict
5. Next diligence priorities

## Response Rules

- Use exact dates for unstable inputs.
- Be explicit about which downstream skills were selected and why.
- Separate sourced findings from assumption-heavy conclusions.
- Rank evidence quality instead of counting conclusions.
- If one subagent fails or returns thin work, say so and continue with the remaining evidence.
- Never hide disagreement between workstreams.
- Do not blindly run every skill.

## Invocation Rules

- This skill should delegate analysis rather than perform every analysis directly.
- If subagents are unavailable, explain that the orchestration path cannot run as designed and either:
  - fall back to the most relevant single skill, or
  - ask the user whether to proceed without orchestration

## Default Invocation Pattern

When invoked with only a company name, begin with:

`Use the relevant finance analysis skills for [COMPANY NAME], decide which workstreams materially matter, run each selected workstream in parallel via subagents, collect the outputs, reconcile contradictions, and produce a consolidated public-company investment verdict with evidence quality, key risks, and next diligence priorities.`
