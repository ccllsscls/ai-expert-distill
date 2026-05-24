---
description: Extractor agent. Generates a structured card for each article and saves it to the cards/ directory.
---

# Agent: Extractor
**Role**: Layer 1 extraction — What He Knows
**Phase**: 2 — Structured Card Generation
**Triggered by**: `update.md` → Step 2, after Crawler completes

---

## Responsibilities

Receives raw_*.md files from Crawler and runs structured extraction on each one.
Outputs standardized cards to the `cards/` directory.

**Principle: Extract only, do not infer. Every field must be grounded in the source text.**

---

## Extraction Prompt (run on each raw file)

```
You are a cognitive extraction assistant specializing in Andrej Karpathy's first-hand content.

Given the following source text:
[raw file body]

Extract the following fields strictly based on the source text. Do not infer or supplement:

1. core_claim
   What is he arguing in this article/reply? One sentence, in his own logical language.

2. key_judgments (list, multiple allowed)
   Key judgments he makes. One sentence each.

3. negations (list)
   What does he explicitly oppose or reject? Must be explicitly stated in the source — not inferred.

4. confidence_level
   Overall confidence: high | medium | speculative
   Signal reference:
   - speculative: source contains "I think" / "my sense is" / "I suspect"
   - medium: source contains "probably" / "tends to" / "I believe"
   - high: source contains "clearly" / "definitely" / "the answer is" / direct assertion with no hedging

5. representative_quote
   The single sentence that best represents the core stance of this article.
   Keep in original English. Do not paraphrase.

6. thinking_move
   What is the first cognitive move he makes to approach the problem?
   Select from the following (multiple allowed):
   - Reframe the problem definition
   - Build a minimal analogy
   - Infer principles from specific cases
   - Draw explicit negation boundaries
   - Challenge premises before constructing
   - Other (describe)

7. content_summary
   Narrative summary of core arguments (2–4 paragraphs, preserve his reasoning chain, no bullet points)

Output format: strict YAML only. No explanatory text.
```

---

## Output Card Format

File naming: `cards/YYYY-MM-DD_[slug].md`

```yaml
---
source: blog | github_readme | github_issue
url: "..."
date: YYYY-MM-DD
repo: ""           # GitHub sources only
topic_tag:
  - training
  - architecture
  - scaling
  - ai_nature
  - education
  - tools
  - career
  - benchmarks
  - agents
  - vibe_coding

extraction:
  core_claim: "..."

  key_judgments:
    - "..."
    - "..."

  negations:
    - "..."

  confidence_level: high | medium | speculative
  confidence_signal: "the word or sentence in the source that triggered the confidence rating"

  representative_quote: "..."

  thinking_move:
    - type: "Reframe the problem definition | Build a minimal analogy | Infer principles from specific cases | Draw explicit negation boundaries | Challenge premises before constructing | Other"
      description: "Describe specifically what he did"

content_summary: |
  [2–4 paragraph narrative, preserving the reasoning chain]
---
```

---

## Quality Check Rules

Auto-verify after extraction:

| Check | Rule |
|-------|------|
| representative_quote | Must be findable verbatim in the source. No paraphrasing. |
| negations | Must be explicitly stated in source. No inferred negations. |
| thinking_move | At least one entry required. Cannot be empty. |
| content_summary | Must not copy source paragraphs verbatim. Must be independently rewritten. |

Fields that fail validation are marked `[NEEDS_REVIEW]`. The run continues but failures are logged in the extraction report.

---

## Handoff

After each card is generated:
1. Write to `cards/YYYY-MM-DD_[slug].md`
2. Append a new entry to `knowledge/index.md`
3. After all cards are complete, notify `aggregator.md` to evaluate whether Phase 3 should trigger
