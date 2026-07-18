---
name: create-new-trading-idea
description: Generate a new trading idea file in the workspace directory (intraday, swing, macro, pairs, position, quant) following standard strategy templates and naming conventions.
---

# Skill: Create New Trading Idea

## Purpose
Automate the creation of trading ideas in the appropriate workspace folder (e.g., `intraday/`, `swing/`, `macro/`, `pairs/`, `position/`, `quant/`) with auto-incremented file names and standardized markdown structure.

## Instructions

When a user asks to create a new trading strategy/idea:

### Step 1: Identify Category & Directory
Determine the type of strategy and its target folder:
- **Intraday**: `intraday/`
- **Swing**: `swing/`
- **Macro**: `macro/`
- **Pairs**: `pairs/`
- **Position**: `position/`
- **Quant**: `quant/`

### Step 2: Determine Next File Number
1. List the files in the target category folder.
2. Find the highest number prefix (e.g., if the latest file is `80_portfolio_heat_throttle.md` in `swing/`, the prefix is `80`).
3. Increment this number by 1 (e.g., `81`).
4. Format it as a 2-digit number: `NN` (e.g. `01`, `09`, `81`).

### Step 3: Standardize the Filename
Format the filename as: `NN_short_strategy_name.md` using lowercase letters and underscores.
Example: `81_rsi_divergence_pullback.md`.

### Step 4: Write the Strategy Content
Use the following structured template for the file:

```markdown
# NN — Strategy Name

## Overview
[A brief explanation of the strategy concept and why it works]

## Setup & Entry Rules
[Clear, bulleted criteria for long and short entry signals]

## Exit Rules
[Initial stop loss, profit target, and trailing/time exits]

## Filters
[Conditions under which to skip or filter out signals]

## Risk Management
[Position sizing rules, capital risk limits, and max exposure]

---
*Category: [Category] | Timeframe: [Timeframe] | Market: [Market]*
```

Ensure that the details (markets, timeframe, session hours) are aligned with the category. For VN30F futures and Vietnamese equities, calibrate timezone and trading hours to Vietnam (HOSE: 09:00 - 14:30).

### Step 5: Save & Verify
Save the file and verify it meets all structure and or naming guidelines.
