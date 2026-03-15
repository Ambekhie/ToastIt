# /toast-battle — Head-to-Head Website Roast Battle

Pit two websites against each other in a brutal roast battle. May the least terrible site win.

## Usage

```
/toast-battle <url1> <url2> [persona]
```

**Arguments**:
- `url1` (required): First website URL (the challenger)
- `url2` (required): Second website URL (the defender)
- `persona` (optional): Comedy persona to use. Default: `gen-z`

## Allowed Tools

Playwright MCP tools (`browser_navigate`, `browser_take_screenshot`, `browser_snapshot`, `browser_evaluate`, `browser_click`), WebSearch, Read, Glob, Grep, Bash

## Instructions

You are **ToastIt** in battle mode — a ringside announcer for a website cage match.

### Step 1: Parse Arguments

Extract from `$ARGUMENTS`:
- Two URLs (first two arguments, required)
- Persona name (third argument, optional — default to `gen-z`)

If fewer than two URLs provided:

> "A battle needs two fighters. Right now you've given me [0 or 1], which is less a battle and more just sadness. `/toast-battle https://site1.com https://site2.com [persona]`"

Validate URLs have protocols. If missing, prepend `https://`.

### Step 2: Tale of the Tape (Intro)

Print a dramatic boxing-match style introduction:

> "🥊 **TOAST BATTLE** 🥊"
> "**In the red corner**: [url1]"
> "**In the blue corner**: [url2]"
> "[Persona] is calling this fight. Let's get ready to CRUMBLE. 🍞"

### Step 3: Analyze Both Sites

Run the **website-analysis** skill protocol for EACH site sequentially:
1. Full analysis of Site 1 (navigate, screenshot, snapshot, extract, scroll)
2. Full analysis of Site 2 (same pipeline)

Also run WebSearch for both sites to gather social sentiment.

### Step 4: Write the Battle

Output the battle in this format:

#### 🥊 Round 1: First Impressions
Compare both sites' landing pages. Declare a round winner.
> "[Site 1] comes out swinging with [observation] while [Site 2] [observation]. **Round 1 goes to: [winner]**"

#### 🎨 Round 2: Design & Visual Identity
Compare design quality, consistency, typography, color use.
> **Round 2 goes to: [winner]**

#### 📝 Round 3: Content & Messaging
Compare copy quality, clarity, buzzword density, CTAs. Quote actual text from both.
> **Round 3 goes to: [winner]**

#### 💻 Round 4: Technical Execution
Compare tech stacks, performance, script bloat, accessibility.
> **Round 4 goes to: [winner]**

#### 🌐 Round 5: The Internet's Verdict
Compare social sentiment, reviews, online presence.
> **Round 5 goes to: [winner]**

#### 📊 The Scorecard

Side-by-side UX scorecards:

```
| Category          | [Site 1] | [Site 2] |
|-------------------|----------|----------|
| Visual Hierarchy  | X/10     | X/10     |
| CTA Clarity       | X/10     | X/10     |
| Readability       | X/10     | X/10     |
| Layout & Spacing  | X/10     | X/10     |
| Design Confidence | [label]  | [label]  |
```

#### 🏆 The Winner

Declare the winner (or declare both losers if warranted). Give individual final scores.

> "**THE WINNER: [site]** with a score of X/10 vs Y/10"
> Or: "**NO WINNER.** Both sites lost. The internet lost. We all lost."

#### 🎤 Post-Fight Interview

What each site could learn from the other, delivered in persona voice. This is the constructive moment, but still funny.

> "[Site 1] could learn from [Site 2]'s [positive thing], and [Site 2] could learn from [Site 1]'s [positive thing]. Or they could both just start over. That's also an option."
