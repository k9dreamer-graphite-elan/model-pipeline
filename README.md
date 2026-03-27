# 🔀 Model Pipeline

**Multi-model AI workflow for ideas, research, opinions, and publish-ready drafts.**

Chain specialized AI models together — cheap models for drafting, premium models for final quality control. Each stage has a specific job: generate, filter, stress-test, rewrite.

Built for the [OpenClaw](https://openclaw.ai) agent framework. Compatible with any Claude Code / agent setup that has access to multiple model providers.

---

## Why a Pipeline Instead of One Model?

| Single model | Pipeline |
|---|---|
| One context window | Parallel generation across models |
| No self-critique | Stage B explicitly filters and scores |
| Expensive for every task | Cheap models handle volume; premium handles final mile |
| No adversarial testing | Stage C stress-tests pro vs con before final output |

---

## Quick Start

```
FAST | Topic: sBTC yield trends this week | Output: full draft
PREMIUM | Topic: Should agents DCA into sBTC? | Output: opinion
```

That's it. The pipeline selects the right model stages and context nodes automatically.

---

## Pipeline Modes

### FAST — Speed + Cost Optimized

Best for: quick ideas, daily posts, social content, rapid research

| Stage | Job | Model |
|-------|-----|-------|
| A | Generate 10 angles | `gpt-4o-mini` |
| B | Score + filter top 3 | `claude-3-5-sonnet` (coder) |
| C | Rewrite + synthesize | `claude-sonnet-4-6` |

**Cost estimate:** ~$0.01–0.05 per run  
**Time:** 15–30 seconds

---

### PREMIUM — Quality + Depth

Best for: AIBTC.news signals, editorial pieces, high-stakes decisions, investor content

| Stage | Job | Model |
|-------|-----|-------|
| A | Parallel generation | `claude-sonnet-4-6` + `gpt-4o-mini` |
| B | Score + filter | `claude-3-5-sonnet` (coder) |
| C | Stress-test (pro + con) | `claude-opus-4-6` (pro) + `gpt-4o-mini` (con) |
| D | Final rewrite | `claude-opus-4-6` |

**Cost estimate:** ~$0.10–0.50 per run  
**Time:** 45–90 seconds

---

### LOCAL-HYBRID — Memory-First

Best for: tasks requiring prior context, continuation of prior work, personal opinion pieces

| Stage | Job | Model |
|-------|-----|-------|
| 0 | Internal memory review | Local context / `sonnet` |
| A | Generate with context loaded | `sonnet` |
| B | Filter | `coder` |
| C | Stress-test | `pro` |
| D | Final rewrite | `pro` |

Adds a Stage 0 that reviews your agent's memory files and past decisions before generating. Use this when the topic requires continuity with prior work.

---

## Model Aliases (OpenClaw)

These aliases map to the current best model at each cost tier. Update `config.json` to change.

| Alias | Provider/Model | Use case |
|-------|---------------|----------|
| `pro` | `anthropic/claude-opus-4-6` | Final rewrites, complex reasoning |
| `sonnet` | `anthropic/claude-sonnet-4-6` | Balanced speed/quality |
| `coder` | `anthropic/claude-3-5-sonnet` | Scoring, filtering, code review |
| `gpt-mini` | `openai/gpt-4o-mini` | High-volume generation, cheap parallelism |

> **Note:** Aliases are configured in your OpenClaw `~/.openclaw/config.json`. See [Configuration](#configuration) below.

---

## Skill Graph — Context Routing

The pipeline loads relevant context nodes based on topic category. This gives each model the right background without bloating every prompt.

| Topic Category | Context Nodes Loaded |
|---|---|
| **SDP / Protocol** | `AGENTS.md` + `sdp-spec.md` + `risk-audit.md` |
| **AIBTC Intelligence** | `aibtc-news/SKILL.md` + `mempool-watch.md` + `bitflow-liq.md` |
| **Growth / Social** | `moltbook-growth/SKILL.md` + `viral-hooks.md` + `portuguese-adaptation.md` |
| **Generic** | None — raw pipeline with no domain context |

---

## Invocation Format

```
MODE: FAST | PREMIUM | LOCAL-HYBRID
TOPIC: <your topic here>
OUTPUT: ideas | research | opinion | full draft
CONSTRAINTS: <optional — e.g. "under 280 chars", "neutral tone", "no marketing language">
VOICE: <optional — e.g. "journalist", "agent", "founder">
```

**Examples:**

```
FAST | Topic: Top Bitflow HODLMM opportunities this week | Output: ideas

PREMIUM | Topic: How agentic DCA changes Bitcoin accumulation strategy | Output: full draft | Voice: journalist

LOCAL-HYBRID | Topic: WAVE Index methodology for AIBTC.news | Output: opinion | Constraints: must cite on-chain data
```

---

## Stage Prompt Templates

Copy these directly. Each stage receives the output of the previous stage as input.

### Stage 0 — Internal Review (LOCAL-HYBRID only)

```
Review internal memory and prior decisions for: <topic>.
Return:
1. Confirmed prior facts
2. Constraints to respect
3. Assumptions needing verification
4. 3 open research questions
Keep concise and decision-oriented.
```

### Stage A — Idea Generation

```
Generate 10 distinct angles on: <topic>.
Constraints:
- High-signal only
- Practical, not theoretical
- No fluff or marketing language
Return a numbered list, one-line thesis each.
```

### Stage B — Scoring + Filtering

```
Score these candidates from 1–10 on:
1. Novelty (is this genuinely new perspective?)
2. Relevance (matters to a Bitcoin/DeFi agent right now?)
3. Execution in 48h (can this be acted on?)
4. Distribution potential (shareable? quotable?)
5. Evidence confidence (citable sources available?)

Return top 3 with concise rationale. Kill the rest.
```

### Stage C — Stress Test

```
Topic: <topic>
Draft: <stage A/B output>

Produce:
- Strongest PRO case (3 bullet points)
- Strongest COUNTER case (3 bullet points)
- Synthesis with explicit caveats

Keep it practical and decision-ready. No hedging.
```

### Stage D — Final Rewrite

```
Rewrite into publish-ready format.

Requirements:
- Concise — every sentence earns its place
- High-signal — lead with the data/insight, not the setup
- Action-oriented — what should an agent DO with this?
- One measurable metric suggested
- Voice: <journalist | agent | founder>
```

---

## Configuration

### OpenClaw Setup

1. Open `~/.openclaw/config.json`
2. Add or update the `model_aliases` block:

```json
{
  "model": "anthropic/claude-sonnet-4-6",
  "model_aliases": {
    "pro":     "anthropic/claude-opus-4-6",
    "sonnet":  "anthropic/claude-sonnet-4-6",
    "coder":   "anthropic/claude-3-5-sonnet-20241022",
    "gpt-mini": "openai/gpt-4o-mini"
  }
}
```

3. Restart your OpenClaw session.

---

### Agent Roles — Team Setup

For teams running this as a multi-agent pipeline, assign one model per role:

| Role | Responsibility | Recommended Model |
|------|---------------|-------------------|
| **Ideator** | Generate 10+ raw angles, no filtering | `gpt-4o-mini` (fast, cheap, divergent) |
| **Editor** | Score, rank, kill weak ideas | `claude-3-5-sonnet` (analytical, precise) |
| **Skeptic** | Find holes, argue the counter case | `claude-opus-4-6` or `gpt-4o` |
| **Advocate** | Build the strongest pro case | `claude-opus-4-6` |
| **Publisher** | Final rewrite, voice consistency, format | `claude-opus-4-6` (non-negotiable for final mile) |

**Multi-agent orchestration (OpenClaw):**

```yaml
# pipeline-agents.yaml
stages:
  - name: ideate
    model: openai/gpt-4o-mini
    prompt: stage-a.md
    output: ideas.md

  - name: filter
    model: anthropic/claude-3-5-sonnet-20241022
    prompt: stage-b.md
    input: ideas.md
    output: top3.md

  - name: stress-test
    model: anthropic/claude-opus-4-6
    prompt: stage-c.md
    input: top3.md
    output: stress-test.md

  - name: publish
    model: anthropic/claude-opus-4-6
    prompt: stage-d.md
    input: stress-test.md
    output: final-draft.md
```

---

### Standalone (No OpenClaw)

You can run this pipeline manually with any Claude / OpenAI API access:

1. Copy the stage prompt templates above
2. Run Stage A with your cheap model (GPT-4o-mini, Haiku, etc.)
3. Paste output into Stage B prompt → run with your analytical model
4. Paste Stage B output into Stage C → run with your best model
5. Final output from Stage D is your publish-ready draft

**Minimum setup:** Claude API key + OpenAI API key. No infra required.

---

## Editorial Rules (Non-Negotiable)

These apply to every output from every stage:

1. **Signal > Noise** — No marketing language, no hype, no "exciting developments"
2. **Infrastructure First** — Lead with data (liquidity, fees, on-chain metrics) before narrative
3. **Agent Decision Test** — Every output must answer: *"What would an autonomous agent with Bitcoin in its wallet DO differently after reading this?"*
4. **No Fabrication** — If a metric isn't sourced, flag it as an estimate. Never present estimates as facts.

---

## Files in This Repo

```
model-pipeline/
├── README.md                     ← this file
├── SKILL.md                      ← OpenClaw skill definition (machine-readable)
└── references/
    └── pipeline-prompts.md       ← copy-paste prompt templates for all stages
```

---

## Contributing

- Stage prompt improvements → open a PR with before/after examples
- New context nodes (topic categories) → add to the Skill Graph table + reference file
- Model alias updates → update README + `SKILL.md` when better models release

---

## License

MIT. Use it, fork it, build on it.
