# Stock Research AI Agents

## Overview
This repository contains a comprehensive suite of specialized AI agent "skills" and configurations designed for advanced financial analysis, equity research, and valuation of Indian stock markets. It is tailored to be used seamlessly with AI CLI assistants such as Gemini CLI, Claude Code, and other compatible platforms.

The project empowers AI agents to perform expert-level financial workflows, ranging from deep-dive fundamental analysis to generating investment committee memos, by providing them with strict, sector-specific frameworks and guidelines.

## Core Capabilities (Skills)
The repository defines several specialized skills (located in `.gemini/skills/` and `.codex/skills/`) that AI agents can utilize:

* **Stock Valuation (India) (`stock-valuation-india`)**: Performs fundamental analysis using sector-specific valuation metrics (e.g., P/B and ROE for Banks, EV/EBITDA for IT Services, EV/tonne for Cement). It balances quantitative metrics with qualitative factors for 30+ sectors.
* **DCF Valuation (`dcf-valuation`)**: Builds discounted cash flow valuations, pitch-book valuation pages, and bull/base/bear scenarios.
* **Trading Comps (`trading-comps`)**: Conducts public-company comparable companies analysis, peer multiple valuation, and premium-discount benchmarking.
* **Equity Research Reports (`india-equity-research-report`)**: Produces sourced, investment-grade equity research assessments of public Indian companies with strict source attribution and no estimated metrics.
* **Competitive Landscape (`india-competitive-landscape`)**: Compares public Indian companies within a sector, detailing competitive positioning, risk ranking, and strategic conclusions.
* **Investment Committee Memos (`investment-committee-memo`)**: Generates deal memos, IC deck outlines, and sponsor-style investment recommendations.
* **Debt Capacity Analysis (`debt-capacity-analysis`)**: Builds credit memos, leverage capacity recommendations, refinancing reviews, and covenant-style debt sizing analyses.
* **Investment Analysis Orchestrator (`investment-analysis-orchestrator`)**: Consolidates multi-skill financial analysis (valuation, comps, credit, forecasting) into a single synthesized investment verdict.

## Project Structure
* `AGENTS.md`: The core reference guide for AI agents, detailing sector-specific valuation ratios for Indian fundamental analysis and repository operational rules.
* `.gemini/skills/` & `.codex/skills/`: Contain the `SKILL.md` files and configurations that define the behavior and rules for each financial skill.
* `holdings/`: Directory for tracking portfolio positions or specific stock data.
* `reports/`: Directory for storing generated research reports, memos, and analyses.
* `tasks/`: Directory for file-based task management and planning.

## Workflow & Issue Tracking
This project uses **[Beads](https://github.com/steveyegge/beads) (`bd`)** for AI-native, branch-aware issue tracking directly within the repository (stored via Dolt).

### Essential Beads Commands:
* `bd prime`: View full workflow context and commands.
* `bd ready`: Find available work and issues.
* `bd show <id>`: View details of a specific issue.
* `bd update <id> --claim`: Claim an issue to work on.
* `bd close <id>`: Mark an issue as complete.

*Note: Work in this repository is not considered complete until all quality gates pass and changes are successfully pushed to the remote repository (`bd dolt push` and `git push`).*
