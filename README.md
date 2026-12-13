# Stock Research AI Agents

> **Disclaimer:** This repository is entirely vibe-coded with Codex and Gemini CLI, with sloppy code-reviews at best.

## Overview
This repository contains a comprehensive suite of specialized AI agent "skills" and configurations designed for advanced financial analysis, equity research, and valuation of Indian stock markets. It is tailored to be used seamlessly with AI CLI assistants such as Gemini CLI, Claude Code, and other compatible platforms.

The project empowers AI agents to perform expert-level financial workflows, ranging from deep-dive fundamental analysis to generating investment committee memos, by providing them with strict, sector-specific frameworks and guidelines.

## Core Capabilities (Skills)
The repository defines several specialized skills (located in `.agents/skills/`) that AI agents can utilize:

* **Stock Valuation (India) (`stock-valuation-india`)**: Performs fundamental analysis using sector-specific valuation metrics (e.g., P/B and ROE for Banks, EV/EBITDA for IT Services, EV/tonne for Cement). It balances quantitative metrics with qualitative factors for 30+ sectors.
* **DCF Valuation (`dcf-valuation`)**: Builds discounted cash flow valuations, pitch-book valuation pages, and bull/base/bear scenarios.
* **Trading Comps (`trading-comps`)**: Conducts public-company comparable companies analysis, peer multiple valuation, and premium-discount benchmarking.
* **Equity Research Reports (`india-equity-research-report`)**: Produces sourced, investment-grade equity research assessments of public Indian companies with strict source attribution and no estimated metrics.
* **Competitive Landscape (`india-competitive-landscape`)**: Compares public Indian companies within a sector, detailing competitive positioning, risk ranking, and strategic conclusions.
* **Investment Committee Memos (`investment-committee-memo`)**: Generates deal memos, IC deck outlines, and sponsor-style investment recommendations.
* **Debt Capacity Analysis (`debt-capacity-analysis`)**: Builds credit memos, leverage capacity recommendations, refinancing reviews, and covenant-style debt sizing analyses.
* **Investment Analysis Orchestrator (`investment-analysis-orchestrator`)**: Consolidates multi-skill financial analysis (valuation, comps, credit, forecasting) into a single synthesized investment verdict.

## Required MCP Servers
To fully utilize the capabilities of these AI agents (fetching live market data, executing trades, getting holdings, etc.), you must configure the following Model Context Protocol (MCP) servers with your AI CLI:

1. **Groww MCP (`growwmcp`)**: Provides fundamental data, live option chain analysis, historical charts, technical indicators, and portfolio holdings for Indian stocks via the Groww platform.
2. **Kite MCP (`kite`)**: Provides live market data, historical OHLC data, and order execution capabilities via the Zerodha Kite API.

### Steps to Add MCPs
Depending on your AI CLI (e.g., Gemini CLI, Claude Code), you need to add these servers to your MCP configuration file.

For **Gemini CLI** (typically in `~/.gemini/mcp.json`):
```json
{
  "mcpServers": {
    "growwmcp": {
      "command": "npx",
      "args": ["-y", "growwmcp"]
    },
    "kite": {
      "command": "npx",
      "args": ["-y", "kitemcp"]
    }
  }
}
```
*(Note: Replace the command/args with the actual paths or execution commands for your specific MCP server installations. Ensure you have the respective packages installed and configured with your credentials/API keys.)*

## Project Structure
* `AGENTS.md`: Workspace rules for AI agents — skill index, MCP tool guidance, output conventions, and analysis standards.
* `.agents/skills/`: All skill `SKILL.md` files and reference materials.
* `holdings/`: Directory for portfolio positions and stock data.
* `reports/`: Directory for generated research reports and memos.
