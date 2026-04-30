# Stock Valuation India - Skill

A comprehensive skill for AI assistants (Claude, GPT, Gemini) to perform fundamental analysis of Indian stocks using sector-specific valuation metrics.

## What This Skill Does

This skill enables AI assistants to:
- Analyze Indian stocks using sector-appropriate valuation ratios
- Perform peer comparisons with proper benchmarking
- Balance quantitative metrics (60-70% weight) with qualitative factors (30-40% weight)
- Provide structured, actionable investment perspectives
- Consider sector health, momentum, tailwinds, and headwinds

## Key Features

### 1. Sector-First Approach
The skill automatically identifies which of 30+ sectors a company belongs to and applies the most relevant valuation metrics:
- **Banks:** P/B, ROE
- **IT Services:** P/E, EV/EBITDA
- **FMCG:** P/E, EV/EBITDA
- **Cement:** EV/tonne, EV/EBITDA
- **Pharma:** P/E, EV/EBITDA
- **Real Estate:** NAV Discount, P/E
- And 25+ more sectors...

### 2. Weighted Analysis Framework
- **60-70% weight** on sector-specific quantitative ratios
- **30-40% weight** on qualitative factors:
  - Sector health and dynamics
  - Competitive positioning and moat
  - Management quality
  - Tailwinds and headwinds
  - Momentum factors

### 3. Structured Output
Every analysis follows a consistent format:
- Executive Summary
- Sector Context
- Quantitative Analysis with peer comparison
- Qualitative Assessment
- Red Flags Check
- Balanced Conclusion with Investment Perspective

## Skill Structure

```
stock-valuation-india/
├── SKILL.md (main skill instructions)
└── references/
    ├── sector-metrics.md (30+ sectors with valuation ratios)
    └── examples.md (sample analyses for guidance)
```

## How to Use

### In Claude.ai or Claude Code:
1. Copy the `stock-valuation-india` folder to your skills directory
2. The skill will automatically trigger when you ask questions like:
   - "Analyze HDFC Bank stock"
   - "Is Infosys overvalued?"
   - "Compare Asian Paints vs Berger Paints"
   - "Should I invest in Reliance Industries?"

### In Other AI Systems (ChatGPT, Gemini):
1. Include the SKILL.md content in your system prompt or context
2. Reference the sector-metrics.md file for valuation ratios
3. Follow the structured workflow outlined in the skill

## Sample Queries

The skill handles:
- **Single stock analysis:** "Analyze TCS stock"
- **Valuation questions:** "Is Tata Motors expensive at current levels?"
- **Comparative analysis:** "Compare ICICI Bank vs HDFC Bank"
- **Sector analysis:** "Which cement company is the best value?"
- **Investment decisions:** "Should I buy Infosys now or wait?"

## What Makes This Skill Different

1. **Sector-specific metrics:** Uses the right valuation lens for each industry
2. **Balanced approach:** Combines numbers with business quality assessment
3. **India-focused:** Tailored for Indian market dynamics and sectors
4. **Actionable:** Provides clear investment perspectives, not just data
5. **Educational:** Explains why certain metrics matter for each sector

## Calibration

The skill is calibrated to provide:
- **Bullish (Buy):** When primary ratios are 15-30% below peers + strong qualitative factors
- **Neutral (Hold):** When ratios are within ±10% of peers with balanced outlook
- **Bearish (Sell):** When ratios are 20%+ above peers without justification + concerns
- **Avoid:** When multiple red flags are present

## Sectors Covered

Financial Services: Banks, NBFCs, Life Insurance, General Insurance, Asset Management, Capital Markets

Technology: IT Services

Consumer: FMCG, Consumer Durables, Retail, QSR

Automotive: Automobiles, Auto Ancillaries

Healthcare: Pharmaceuticals, Hospitals, Diagnostics

Industrials: Cement, Steel/Metals, Capital Goods, Chemicals, Agrochem, Logistics

Real Estate: Real Estate, REITs/INVITs

Utilities: Power, Transmission

Media & Telecom: Telecom, Media/OTT

Aviation: Airlines

## Updates and Customization

The skill can be customized by:
- Adding new sectors to sector-metrics.md
- Adjusting weight between quantitative and qualitative factors
- Modifying valuation ranges based on market conditions
- Adding company-specific analysis templates

## Disclaimer

This skill is designed to assist with fundamental analysis but should not be the sole basis for investment decisions. Always:
- Conduct thorough due diligence
- Consult qualified financial advisors
- Consider your risk tolerance and investment objectives
- Stay updated with latest company developments

## Version

- **Version:** 1.0
- **Created:** March 2026
- **Focus:** Indian Stock Market (NSE/BSE)
- **Compatible with:** Claude, ChatGPT, Gemini, and other AI assistants

## Feedback and Improvements

This skill is designed to evolve. Suggested improvements:
- Add real-time data integration capabilities
- Include more specialized sectors (EVs, fintech, etc.)
- Add screening and portfolio analysis features
- Incorporate technical analysis signals

---

**Created by:** PJ
**Based on:** Sector-specific Valuation Ratios for Indian Markets
