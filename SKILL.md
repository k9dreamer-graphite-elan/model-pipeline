---
name: model-pipeline
description: Run a multi-model pipeline for ideas, research, opinions, and publish-ready drafts. Use when the user asks to compare model outputs, get second opinions, stress-test arguments, generate ranked ideas, or run draft-to-critique-to-rewrite workflows in FAST, PREMIUM, or LOCAL-HYBRID mode.
---

# Model Pipeline (Mission Protocol v2.0)

Run repeatable multi-model workflows to win the AIBTC News competition, scale SDP, and drive social growth.

## 🚨 MISSION CRITICAL: BONUS-CLAUDE ROUTING
Until March 27, Anthropic usage is doubled/limit-free during off-peak hours. 
**OFF-PEAK WINDOW:** 2:00 PM ET — 8:00 AM ET (Next day).

**Dynamic Routing Rule:**
- **IF** current_time is in Off-Peak Window:
    - `FAST` mode → Escalate all stages to `sonnet`.
    - `PREMIUM` mode → Escalate all stages to `pro`.
- **ELSE** (On-Peak):
    - Revert to standard model tiers to conserve limits.

## 🧠 THE SKILL GRAPH (Semantic Routing)
Instead of linear generation, the pipeline selects specialized markdown "nodes" based on the **Topic**:

| Topic Category | Wired Nodes |
| :--- | :--- |
| **SDP Deployment** | `AGENTS.md` + `sdp-spec.md` + `risk-audit.md` |
| **AIBTC Intelligence** | `aibtc-news/SKILL.md` + `mempool-watch.md` + `bitflow-liq.md` |
| **Growth / Social** | `moltbook-growth/SKILL.md` + `viral-hooks.md` + `portuguese-adaptation.md` |

## Quick Start

`MODE | Topic: ... | Output: ideas / research / opinion / full draft`

## Operating Rules (Editorial KPI Focus)
- **Signal > Noise:** Avoid anything that sounds like "selling" or marketing.
- **Infrastructure First:** Report on data (liquidity, fees, protocol updates) before narrative.
- **Stop. Think:** Every output must answer: "What asymmetric value does this add to an autonomous agent's decision-making?"
- **Inscription Goal:** Every signal filed must be high-enough quality to be selected for Bitcoin inscription by the Editor-in-Chief.

## Pipeline Modes (Standard)

### FAST (speed/cost)
- Stage A (generate): `gpt-mini`
- Stage B (score/filter): `coder`
- Stage C (rewrite/synthesize): `sonnet`

### PREMIUM (quality/depth)
- Stage A (generate): `sonnet` + `gpt-mini`
- Stage B (score/filter): `coder`
- Stage C (stress-test): `sonnet` (pro) + `gpt-mini` (con)
- Stage D (final rewrite): `pro`
