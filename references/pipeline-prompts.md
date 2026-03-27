# Pipeline Prompt Templates

## Master Invocation

Use this template when starting a run:

```text
MODE: FAST|PREMIUM|LOCAL-HYBRID|FALLBACK
TOPIC: <topic>
OUTPUT: ideas|research|opinion|full draft
CONSTRAINTS: <optional>
VOICE: <optional>
```

## Stage 0 — Internal Review (LOCAL-HYBRID)

```text
Review internal memory and prior decisions for: <topic>.
Return:
1) confirmed prior facts
2) constraints to respect
3) assumptions needing verification
4) 3 open research questions
Keep concise and decision-oriented.
```

## Stage A — Idea Generation

```text
Generate 10 distinct angles on: <topic>.
Constraints:
- high-signal
- practical
- no fluff
Return a numbered list with one-line thesis each.
```

## Stage B — Ranking

```text
Score these candidates from 1-10 on:
1) Novelty
2) Relevance
3) Execution in 48h
4) Distribution potential
5) Evidence confidence
Return top 3 with concise rationale.
```

## Stage C — Opinion Stress Test

```text
Topic: <topic>
Produce:
- strongest pro case
- strongest counter case
- synthesis with caveats
Keep it practical and decision-ready.
```

## Stage D — Final Rewrite

```text
Rewrite into publish-ready format.
Requirements:
- concise
- high-signal
- action-oriented
- include one measurable metric suggestion
```
