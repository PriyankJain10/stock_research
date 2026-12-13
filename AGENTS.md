# AGENTS.md — Workspace Rules

## Skills

All agent skills live in `.agents/skills/`. Available skills:

| Skill | Purpose |
|---|---|
| `stock-valuation-india` | Sector-appropriate fundamental analysis and valuation of Indian listed stocks |
| `dcf-valuation` | DCF valuation with bull/base/bear scenarios for public companies |
| `trading-comps` | Comparable companies analysis and peer multiple valuation |
| `india-equity-research-report` | Investment-grade equity research with strict source attribution |
| `india-competitive-landscape` | Side-by-side comparison of named Indian listed companies |
| `investment-committee-memo` | Sponsor-style IC memos and deal recommendations |
| `debt-capacity-analysis` | Leveraged finance credit memos and debt capacity sizing |
| `investment-analysis-orchestrator` | Multi-skill orchestration for consolidated investment verdicts |

## MCP Tools

The skills use two MCP servers. Use them read-only unless the user explicitly asks for order execution:

- **`growwmcp`** — fundamentals, live data, screeners, historical charts for Indian stocks
- **`kite`** — live market data, historical OHLC, instrument metadata, and order execution (Zerodha)

Never use order-placement, order-update, order-cancel, margin, or account-position tools unless the user explicitly requests a trade or order action.

## Output Storage

- Save generated research reports and memos to `reports/`
- Save portfolio or holdings data to `holdings/`

## Analysis Standards

- Cite sources and reporting dates on all numerical inputs
- Label every major input as sourced fact, estimate, or assumption
- Prefer consolidated financials for Indian companies; note material standalone differences
- Currency default for Indian companies: `₹` (crore unless otherwise stated)
- For stock valuation: sector-specific ratios carry 60–70% weight; qualitative factors 30–40%
- Never fabricate metrics — mark unavailable data as `Unavailable` or `N/A — Not Publicly Reported`
