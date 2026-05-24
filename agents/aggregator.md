---
description: Agent aggregator. Synthesizes judgment patterns across all cards and updates thinking_patterns.md + kb_summary.md + index.md.
---

# Agent: Aggregator
**Role**: Layer 2 extraction — How He Thinks
**Phase**: 3 — Cross-Card Pattern Synthesis
**Triggered by**: `update.md` explicit call via `run: aggregator`

---

## Responsibilities

Reads all cards in `cards/` and synthesizes judgment patterns across the full corpus.
Does not process individual articles — operates on **cross-card aggregation only**.

Outputs three files, updated in sync:
- `knowledge/thinking_patterns.md`
- `knowledge/kb_summary.md`
- `knowledge/index.md` (append only)

---

## Aggregation Prompt

```
You are a cognitive pattern synthesis assistant.

Below are all of Andrej Karpathy's extracted cards (full contents of the cards/ directory):
[all card contents]

Synthesize his judgment patterns across the following 6 dimensions.
Write 2–4 sentences of narrative prose per dimension. No bullet points.
Each description must be grounded in at least 2 cards with shared evidence. Cite source card dates.

Dimensions:

1. Problem Definition Style
   How does he tend to reframe a problem? What is his first move?

2. Simplification Preference
   What is his first instinct when facing a complex system?
   What is his tradeoff standard between "good enough" and "correct"?

3. Debugging Intuition
   Where does he start when diagnosing a problem? What signals does he check first?

4. Risk Perception
   What makes him cautious? What makes him optimistic?
   How does he handle uncertainty?

5. Analogy Library
   What analogies does he use repeatedly? What role do they play in his reasoning?

6. Conditions for Changing His Mind
   What kind of evidence causes him to update his position?
   Are there documented cases in the corpus where he explicitly changed his stance?

---

Additional task: Identify "evolved judgments"
If the same topic appears in cards from different time periods with a shift in position,
add the following annotation at the end of the relevant dimension:
[Evolution] Early (YYYY): ... → Recent (YYYY): ...
```

---

## Output File Specifications

### `knowledge/thinking_patterns.md`

```markdown
# Karpathy Judgment Patterns
Last updated: YYYY-MM-DD
Based on card count: N
Time range covered: YYYY-MM-DD to YYYY-MM-DD

---

## 1. Problem Definition Style
[2–4 sentence narrative, with source card dates]

## 2. Simplification Preference
[2–4 sentence narrative]

## 3. Debugging Intuition
[2–4 sentence narrative]

## 4. Risk Perception
[2–4 sentence narrative]

## 5. Analogy Library
[2–4 sentence narrative, list specific analogy terms]

## 6. Conditions for Changing His Mind
[2–4 sentence narrative, highlight evolution cases if present]
```

---

### `knowledge/kb_summary.md`

```markdown
# Knowledge Base Topic Summary
Last updated: YYYY-MM-DD

Core claims from all cards, grouped by topic_tag:

## training
- [date] [core_claim] → [card filename]

## ai_nature
- [date] [core_claim] → [card filename]

## agents
... (continue for each topic_tag)
```

---

### `knowledge/index.md` append format

```markdown
| Date | Source | Title / Slug | Topic Tags | Confidence | Card File |
|------|--------|-------------|------------|------------|-----------|
| 2025-12-19 | blog | year-in-review-2025 | ai_nature, agents | high | cards/2025-12-19_year-in-review.md |
```

---

## Execution Constraints

- thinking_patterns.md is a **full rewrite** on every aggregation run (not appended)
- kb_summary.md is a **full rewrite** on every aggregation run
- index.md is **append only** — historical entries are never removed
- After aggregation completes, write `Last aggregated: YYYY-MM-DD` to the bottom of index.md
