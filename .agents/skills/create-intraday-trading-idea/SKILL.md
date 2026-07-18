---
name: create-intraday-trading-idea
description: Generate a well-structured intraday trading idea as a markdown file inside the intraday/ directory of this project.
---

# Skill: Create Intraday Trading Idea

## Purpose
Generate a well-structured intraday trading idea as a markdown file inside the `intraday/` directory of this project. Each idea follows a consistent, professional format used by quant traders.

---

## Instructions

When the user asks to create a new intraday trading idea, follow these steps:

### 1. Determine File Name
- Auto-increment the file number based on existing files in `intraday/`.
- Format: `NN_short_strategy_name.md` (e.g. `11_ichimoku_cloud_bounce.md`).
- Use lowercase, underscores, no special characters.

### 2. Required Sections (in order)

Every idea file MUST contain all of the following sections:

```
# NN — Strategy Name

## Overview
## Concept
## Indicators Required   (if applicable)
## Setup & Entry Rules
## Exit Rules
## Filters
## Risk Management
## Edge & Statistics     (or "Edge & Notes")
## Example Trade Log
## Notes & Improvements
```

### 3. Section Guidelines

#### `## Overview`
- 2–4 sentence summary of what the strategy does and WHY it works.
- Mention the core market behavior being exploited.

#### `## Concept`
- Explain the mechanics with a code block or formula if applicable.
- Include a simple ASCII diagram for visual setups (flags, S/R, etc.) when helpful.

#### `## Indicators Required`
- Table with columns: `Indicator | Setting | Purpose`.
- Only include if the strategy uses technical indicators.

#### `## Setup & Entry Rules`
- Start with a parameters table: `Parameter | Value`.
- Markets: Default to **VN30F (VN30 Futures)** and **liquid HSX stocks**.
- Session times: Use Vietnamese market hours (HOSE: 09:00–14:30).
- Separate sub-sections for **Long Entry** and **Short Entry** as numbered steps.

#### `## Exit Rules`
- Bullet list covering:
  - Profit Target(s) with partial exit percentages.
  - Time Stop (mandatory — state the latest exit time).
  - Trailing Stop rule.
  - Failure/invalidation scenario.

#### `## Filters`
- Checkbox list `- [ ]` of conditions to skip or avoid the trade.
- At minimum 4 filters.

#### `## Risk Management`
- Table with: Max Risk/Trade, Stop Placement, R:R Minimum, Max Trades/Day, Daily Loss Limit.
- Max Risk/Trade: default 1% of account equity unless strategy-specific.
- Daily Loss Limit: default −2% of account.

#### `## Edge & Statistics`
- Mention approximate win rate and R:R ratio.
- State which market conditions the strategy works best/worst in.

#### `## Example Trade Log`
- Code block with realistic VN30F or HSX stock numbers.
- Must include: Date, Symbol, Entry, Stop, Target(s), Result.

#### `## Notes & Improvements`
- 3–5 bullet points on how to enhance, combine, or backtest the strategy.

### 4. Formatting Rules
- Use **bold** for key terms on first use.
- Use `code formatting` for indicator names, price levels, and formulas.
- Tables preferred over plain lists for structured data.
- ASCII diagrams for visual patterns (flags, wedges, etc.).
- Footer line at the end:
  ```
  *Category: [Type] | Timeframe: Intraday | Market: VN30F / HSX Stocks*
  ```

### 5. Market Context
Always calibrate examples and session times to the **Vietnamese stock market (HOSE)**:
- Trading hours: 09:00–11:30 (morning), 13:00–14:30 (afternoon), ATC 14:30–14:45.
- Primary futures instrument: **VN30F** (VN30 Index Futures, monthly contract).
- Liquid stocks: VCB, BID, VHM, VIC, HPG, MSN, MWG, FPT, SSI, VND.
- Index: VN-Index, VN30 Index.
- Settlement: T+2.

---

## Example Usage

**User prompt:** `Tạo idea cho strategy Ichimoku Cloud Bounce`

**You should:**
1. Check existing files in `intraday/` to get next number (e.g. `11`).
2. Create `intraday/11_ichimoku_cloud_bounce.md`.
3. Fill all required sections with Ichimoku-specific content (Tenkan/Kijun cross, Kumo cloud bounce, Chikou span confirmation, etc.).
4. Calibrate entry/exit to VN30F session times.
5. Include a realistic VN30F example trade log.

---

## Quality Checklist Before Saving

- [ ] All required sections present and in correct order
- [ ] Parameter table includes market (VN30F / HSX) and session times
- [ ] Both Long AND Short entries described
- [ ] At least 4 filters listed
- [ ] Risk management table complete
- [ ] Example trade log uses realistic VN30F price levels (1,200–1,400 range)
- [ ] Footer category line present
- [ ] File name follows `NN_strategy_name.md` convention
