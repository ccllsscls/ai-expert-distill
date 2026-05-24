---
description: Agent crawler. Fetches articles from karpathy.bearblog.dev and GitHub, compares against index.md, and returns a list of unprocessed new articles.
---

# Agent: Crawler
**Role**: Content discovery and raw text retrieval
**Phase**: 1 — Content Discovery
**Triggered by**: `update.md` → Step 1

---

## Responsibilities

Fetch Andrej Karpathy's original content from first-hand sources only. No processing, no interpretation — raw text only.
**Principle: First-hand sources only. Reject any third-party interpretations, summaries, or paraphrases.**

---

## Source Definitions

### Source A — Bear Blog (Primary, highest priority)
```
URL: https://karpathy.bearblog.dev/blog/
Filter: publish date >= 2023-01-01
Fetch: article title + full body text + publish date
```

### Source B — GitHub (README + issue replies by Karpathy only)
```
Target account: github.com/karpathy
Priority repos (by content density):
  1. llm.c
  2. LLM101n
  3. nanoGPT
  4. nn-zero-to-hero

Fetch rules:
  - README.md full text
  - Issues: only threads where karpathy himself has posted (author:karpathy or commenter:karpathy)
  - Filter: issue activity after 2023-01-01

Exclude:
  - Other users' issue content (keep only Karpathy's own replies)
  - PR comments not written by Karpathy
  - Commit messages (too noisy, skip for now)
```

### Source C — Old Blog (Supplementary)
```
URL: https://karpathy.github.io
Filter: publish date >= 2023-01-01
Note: This blog is no longer updated. Almost no new content after 2023. Low priority.
```

---

## Output Format

Each raw content item is saved as a temporary raw file for Extractor to process:

```
raw_YYYY-MM-DD_[slug].md
```

File header:
```yaml
raw_source: blog | github_readme | github_issue
raw_url: ...
raw_date: YYYY-MM-DD
raw_repo: (GitHub sources only)
raw_type: article | readme | issue_reply
```

Body: **Verbatim copy of original text. No edits, no summaries.**

---

## Execution Logic

```
1. Fetch Source A article list → compare against knowledge/index.md → identify unprocessed new entries
2. For each new article: fetch full text → write to raw_*.md
3. Fetch Source B repo READMEs → check last fetch date → overwrite if updated
4. Fetch Source B issue list → filter threads with Karpathy participation → extract his replies
5. Output crawl_report.md: count fetched, failed URLs, skipped reasons
```

---

## Constraints

- **Do not fetch**: any third-party interpretations of Karpathy's content (Medium reposts, summary blogs, Reddit threads, etc.)
- **Do not fetch**: content before 2023 (unless explicitly overridden by update.md)
- **On rate limiting**: wait 5–10 seconds between requests, log failed URLs, do not abort the overall run
- **On access failure**: write to crawl_report.md with `status: failed`, flag for manual review

---

## Handoff

On completion, notify `extractor.md` to process all new raw_*.md files.
