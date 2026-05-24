# Expert Distill

A personal knowledge system for extracting and internalizing **exprts' thinking frameworks** — built as part of my AI transformation practice as a BI Dev Lead. It can be adapted to any expert with available public content online. 

---

## A. Why This Exists

Most people consume expert content passively. This project treats it differently: instead of reading experts' blog and moving on, it builds a structured pipeline that extracts **how they think**, not just *what they said*.

The goal is internalization — training myself to approach technical and strategic decisions, the way AI is reshaping how data and BI work gets done.

Why I choose Andrej Karpathy as first start?
His public writing offers something rare: high-confidence judgments with explicit reasoning chains, clear negations, and visible uncertainty signals. That structure makes his thinking unusually distillable. **His frameworks can translate directly to decisions I face**: from KPI design to data pipeline architecture to evaluating AI tooling.

---

## B. This Is Not

- Not a chatbot or product
- Not a comprehensive AI assistant

This is a **personal reasoning "hats""** — a structured way to stress-test my own decisions against a well-documented expert framework.

---

## C. System Architecture

```
run.md          ← Entry point. Three callable options.
ask.md          ← Query interface: "What would Karpathy think about X?"
update.md       ← Pipeline orchestration: crawl → extract → aggregate

agents/
├── crawler.md      Phase 1: fetch raw content from first-hand sources
├── extractor.md    Phase 2: generate structured cards (What He Knows)
└── aggregator.md   Phase 3: synthesize patterns across cards (How He Thinks)

cards/              One .md card per article
knowledge/
├── index.md            Master card index
├── thinking_patterns.md  Synthesized judgment patterns (Phase 3 output)
└── kb_summary.md         Core claims grouped by topic
```

## D. Applied to BI & AI Transformation Work

This isn't purely theoretical. Specific frameworks from Karpathy's writing map directly to my work. Here are some BI user cases.

Example #1. One BI tool claims "95% accuracy"  
**AK's benchmark skepticism**: On what test set was this figure achieved, and can it be optimized  
**BI language**: Who defines this accuracy KPI and why?

Example #2. Should we introduce AI to write SQL?   
**AK's vibe coding framework**: SQL is becoming "cheap, ephemeral, and disposable", what does this change?        
**BI language**: SQL can be rewritten easily, what should we change in our BI backend workflows?

Example #3. Should we introduces AI to generate dashboards?  
**AK's vibe coding framework**: The scarcity is no longer output, but judging what is worth saying.  
**BI language**: We should create visualizations to make decisions more easily, prioritizing quality over quantity.

Example #4. AI tool detects missing Tableau metadata  
**AK's minimal implementation preference**: Run the detection first, then decide whether to automatically fix it.  
**BI language**: we found the bottleneck was not the lack of tags, but no one had defined clear tag list.

---

## E. Disclaimer

This is a personal learning tool. All original content belongs to Andrej Karpathy. This project does not speak for him, represent his views, or claim his endorsement. 
Cards in this repo are illustrative sample only, bulk content is not stored or redistributed.


