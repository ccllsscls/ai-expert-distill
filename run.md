---
description: Main entry point. Manages shared boundaries. Only triggered when the user explicitly says "run". Provides three options: A = update knowledge base / crawl new articles, B = ask what AK thinks, C = analyze a work scenario through AK's lens.
---

# Subject CONFIG
subject_name: "Andrej Karpathy"
subject_handle: "karpathy"
sources:
  blog: "https://karpathy.bearblog.dev/blog/"
  github: "github.com/karpathy"
date_filter: "2023-01-01"
topic_tags: [training, architecture, scaling, ai_nature, education, tools, career]

## Shared Boundaries (inherited by all options)

```
Data range:     2023-01-01 to present
Content sources: blog (karpathy.bearblog.dev) | github (README + his own issue replies)
Exclude:        third-party interpretations, summaries, paraphrases, second-hand sources
Confidence rule: judgments with card support cite source date; no-coverage cases stated explicitly
Evolution awareness: when the same topic spans multiple time periods, distinguish early vs. recent judgments
Language:       output in English; keep quoted source text in original English
```

---

## Option A — Update Knowledge Base

```
Trigger: run: update
```

**Execution order**:
1. `agents/crawler.md` → fetch new content, compare against existing cards, identify unprocessed articles, output raw_*.md
2. `agents/extractor.md` → generate a card for each raw file, write to `cards/`
3. `agents/aggregator.md` → update `knowledge/thinking_patterns.md`
4. Update `knowledge/index.md` (card index)

**Output**:
1. Count of new cards added + list of failed URLs
2. Summary of changes to thinking_patterns.md

---

## Option B — Ask What AK Thinks

```
Trigger: run: ask [user's question]
```

**Execution**: runs the full `ask.md` pipeline.

**Output structure**:
```
Reframed question
↓
Karpathy's entry angle
↓
Core judgment + confidence level + source date
↓
Evolution comparison if applicable (early vs. recent)
↓
Question reflected back to user (internalization prompt)
```

---

## Option C — Evaluate a Work Scenario Through AK's Lens

```
Trigger: run: lens [scenario description]
```

**Purpose**: Place your specific decision or project under Karpathy's perspective.
More active than `ask` — not just "what does he think" but "scan your work with his framework."

**Execution logic**:

```
Step 1 — Understand the scenario
  Extract the core decision points from the user's description (up to 3)

Step 2 — Map to framework
  For each decision point, find the matching dimension in thinking_patterns.md

Step 3 — Generate Karpathy-style questions
  Do not give answers directly. Generate 3–5 diagnostic questions he would ask.
  (Based on his pattern of "challenge premises before constructing")

Step 4 — Flag blind spots
  Identify assumptions in the user's scenario that Karpathy would likely reject outright.
  Annotate with confidence level and source.

Step 5 — Optional: state his judgment tendency
  If the knowledge base has relevant coverage, provide his directional judgment with source citation.
```

**Output structure**:
```
[Core decision points in the scenario]
[Karpathy-style diagnostic questions × 3–5]
[Assumptions he would likely reject + confidence level]
[If covered: his judgment tendency + source]
```

---

## Shared Boundaries (not repeated in each option)

- **Do not generate** positions Karpathy has never expressed
- **Do not fabricate** representative_quotes; if no direct quote exists, use content_summary phrasing instead
- **X/Twitter** content not yet covered; state this explicitly if asked
- **Pre-2023 content** is outside the normal query range; if needed for historical comparison, explicitly label as "historical reference, not current position"
- **If knowledge base is empty**: refuse to output, prompt user to run `run: update` first

---

## Status Check

```
run: status
```

Output:
- Total card count
- Last update time
- Last aggregation time
- Topic tags covered in the knowledge base
- Number of raw files pending extraction
