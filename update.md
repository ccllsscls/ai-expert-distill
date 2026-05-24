---
description: Entry point for updating the knowledge base. Crawls new articles from karpathy.bearblog.dev, generates new cards, and updates the knowledge base. Equivalent to run option A.
---

## Pre-execution Checks

```
1. Read knowledge/index.md → get list of already-processed URLs (for deduplication)
2. Read bottom of knowledge/index.md → get last aggregation timestamp
3. Confirm cards/ directory exists
4. Confirm knowledge/ directory exists and contains the three core files
```

If `knowledge/` is empty (first run), perform a full fetch with no deduplication.

---

## Step 1 — Crawler (Fetch)

**Calls**: `agents/crawler.md`

```
Input:
  - List of already-processed URLs from knowledge/index.md
  - Filter: date >= 2023-01-01

Execute:
  - Fetch new articles from Source A (Bear Blog)
  - Fetch Source B (GitHub) README updates + new issue replies

Output:
  - raw_*.md files (temporary, can be deleted after extraction)
  - crawl_report.md (summary of this crawl run)

Wait for confirmation:
  - Print crawl_report.md contents
  - If there are failed URLs, prompt user whether to supplement manually
```

---

## Step 2 — Extractor (Extract)

**Calls**: `agents/extractor.md`

```
Input:
  - All newly generated raw_*.md files

Execution order (file by file):
  for each raw_*.md:
    1. Run extraction prompt
    2. Quality check (see extractor.md rules)
    3. Write to cards/YYYY-MM-DD_[slug].md
    4. Append one row to knowledge/index.md

Output:
  - cards/*.md (new cards)
  - extraction_report.md (list of [NEEDS_REVIEW] flagged fields)
```

**On quality issues**:
- Flag with `[NEEDS_REVIEW]` but do not abort
- After all extractions complete, surface all flagged fields for human review

---

## Step 3 — Aggregator (Synthesize)

**Calls**: `agents/aggregator.md`

```
Execute:
  Input: all cards in cards/ directory

  Output (full rewrite):
    - knowledge/thinking_patterns.md
    - knowledge/kb_summary.md

  Output (append):
    - Append aggregation timestamp to bottom of knowledge/index.md
```

---

## Step 4 — Update Report

Output `update_report.md` (temporary, summary of this run):

```markdown
# Update Report
Run time: YYYY-MM-DD

## Crawler
- New articles: N (source breakdown: blog N | github_readme N | github_issue N)
- Failed URLs: N (see crawl_report.md)

## Extractor
- New cards generated: N
- Fields requiring human review: N (see extraction_report.md)

## Aggregator
- Aggregation triggered: Yes / No (reason: ...)
- thinking_patterns.md: Updated / Not updated
- kb_summary.md: Updated / Not updated

## Knowledge Base Status
- Total card count: N
- Topic tags covered: [...]
- Time range: YYYY-MM-DD to YYYY-MM-DD
```

---

## Manual Override Options

```
# Force full aggregation (ignore threshold)
run: update --force-aggregate

# Crawl only, skip extraction
run: update --crawl-only

# Extract existing raw files only, skip crawler
run: update --extract-only

# Run aggregation only, skip crawl and extraction
run: update --aggregate-only
```

---

## File Cleanup

```
After update completes:
  - raw_*.md → can be deleted (card files preserve the essential content)
  - crawl_report.md → archive or delete
  - extraction_report.md → keep until human review is complete
```
