---
source: blog
url: "https://karpathy.bearblog.dev/year-in-review-2025/"
date: 2025-12-19
repo: ""
topic_tag:
  - ai_nature
  - benchmarks
  - agents
  - vibe_coding
  - training

extraction:
  core_claim: "In 2025, LLMs underwent six paradigm-level shifts — intelligence form, training paradigm, and interaction model were all fundamentally restructured."

  key_judgments:
    - "RLVR is the fourth formal training stage after pretraining/SFT/RLHF; the capability gains of 2025 came primarily from this."
    - "LLMs are 'summoned ghosts,' not 'raised animals' — using an animal framework to understand LLMs is fundamentally wrong."
    - "Benchmarks are almost inherently vulnerable to RLVR exploitation; by 2025 they have largely lost credibility."
    - "Claude Code is the first genuinely convincing Agent demo; localhost-first is correct, cloud-deployment-first is wrong."
    - "Vibe coding means programming is no longer exclusive to professionals; code has become cheap, transient, and disposable."
    - "LLM labs produce generalist graduates; LLM apps organize those generalists into vertically specialized teams."

  negations:
    - "Rejects the 'animal evolution' framework for understanding LLM intelligence."
    - "Rejects benchmark credibility: 'almost inherently vulnerable to attack; training on the test set is the new art form'."
    - "Rejects OpenAI's agent strategy: cloud container-first is wrong; localhost is the correct priority."
    - "Rejects the idea that LLMs have realized their potential: 'not even at 10% yet'."

  confidence_level: high
  confidence_signal: "Direct assertions throughout, almost no hedging; 'Anthropic got this order of precedence correct'"

  representative_quote: "This is a new, distinct paradigm of interaction with an AI."

  thinking_move:
    - type: "Reframe the problem definition"
      description: "Rather than asking 'how much smarter did LLMs get', he first asks 'what kind of entity is an LLM' — prioritizing the epistemological question over the technical one."
    - type: "Build a minimal analogy"
      description: "'Ghosts vs. animals', '1980s command line vs. GUI' — he builds an analogy the reader can feel before deriving any principles from it."
    - type: "Infer principles from specific cases"
      description: "Rather than stating 'how agents should be designed', he says 'Claude Code got it right, OpenAI got it wrong' — inverting from instance to principle."
    - type: "Draw explicit negation boundaries"
      description: "Every topic comes with an explicit negation: reject benchmarks, reject OpenAI's path, reject the animal framework — he anchors judgments through elimination."

content_summary: |
  Karpathy characterizes 2025 as a paradigm-shift year for LLMs — defined by structural changes across six domains, not incremental progress.

  On the training side, the emergence of RLVR is the most important development. It didn't just add a new training stage; it changed the compute allocation logic. Resources that previously went to pretraining were absorbed by RLVR, introducing "thinking time" as a new dial for tuning capability. This also made benchmarks almost inherently exploitable by RLVR, leading Karpathy to declare them essentially untrustworthy by 2025.

  On the nature of intelligence, he formally established the "ghosts vs. animals" framework: LLMs' training pressures, architecture, and data are entirely unlike human neural networks, producing a fundamentally different form of intelligence — one that can simultaneously perform at genius level and elementary school level, with performance cliffs between adjacent domains. This "jagged" intelligence profile is the key framework for understanding LLM capability ceilings.

  On the application layer, Cursor revealed a new LLM application paradigm (context engineering + multi-LLM orchestration + vertical GUI + autonomy slider), while Claude Code established the correct agent interaction model: not cloud containers, but a "small ghost" running on the user's local machine. He explicitly named OpenAI as having gotten the priority order wrong.
---
