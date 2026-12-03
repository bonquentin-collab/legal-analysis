# Legal Analysis — Claude Code multi-agent pipeline

A jurisdiction-agnostic legal analysis pipeline built around the specific failure mode that matters most in AI-assisted legal work: not "does the citation exist," but "does the reasoning from that citation to the conclusion actually hold" — and, separately, "is the citation still good law." Both get their own dedicated agent, on top of a genuine adversarial round (not a single polite critique pass).

## Architecture

```
.claude/
  agents/
    jurisdiction-scoper.md          → identifies jurisdiction(s), legal tradition, source hierarchy — stops and asks if ambiguous
    legal-researcher.md             → gathers primary/secondary sources in the scoped jurisdiction
    legal-analyst.md                → IRAC/CREAC analysis; revised through the two round-based exchanges below
    reasoning-auditor.md            → checks internal logical validity — round-based exchange with legal-analyst
    opposing-counsel.md             → moot-court adversarial challenge — round-based exchange with legal-analyst
    citation-authority-verifier.md  → confirms every citation exists AND is still good law, with a persistent cache
    legal-explainer.md              → plain-language translation, with a mandatory scope note
    comparative-law-agent.md        → only invoked for multi-jurisdiction questions, keeps systems separate
  commands/
    legal-analysis.md               → orchestrates the full sequence, including both round-based exchanges
  data/
    citation-cache.json             → persistent cache of previously verified citations
case/                                → analysis draft and debate transcripts generated per session
```

## Why rounds, not single-pass critique

A subagent runs to completion and returns a result — it can't have a live back-and-forth with another subagent. What this pipeline does instead: the parent command invokes each side of a debate repeatedly, each time handing it the accumulated transcript so far, so each round genuinely responds to the previous one rather than restating a fixed position. Two exchanges use this, capped at 3 rounds each to bound cost:

- **`legal-analyst` ↔ `reasoning-auditor`** — the auditor flags a logical gap, the analyst either fixes it or defends it with an actual counter-argument, not by repeating the original conclusion louder.
- **`legal-analyst` ↔ `opposing-counsel`** — real moot-court exchange: strongest opposing argument, response, counter-response, until one side concedes or the cap is hit.

This is why `reasoning-auditor` and `citation-authority-verifier` are two separate agents rather than one "verification" step: an analysis can cite entirely real, correctly-quoted law and still reason invalidly from it — checking that the sources exist doesn't catch that.

## Hooks and evals

- `.claude/hooks/` — before any write, refuse content that looks like a credential; after any edit, refuse a `.json` file that no longer parses (this protects `citation-cache.json`, which later analyses trust to skip re-verification).
- `evals/` and `/run-evals` — a few cases with a known correct outcome (an overruled case, a repealed directive, a renumbered article, an invented ruling, the jurisdiction stop). Run `/run-evals before …` and `/run-evals after …` around any change to an agent, a command or a model, and keep the change only if the score holds.

## Installation

1. Copy `.claude/` to your project root (or `~/.claude/` for global use).
2. Run Claude Code in an **interactive** session — `jurisdiction-scoper` may need to stop and ask a real question.
3. Type `/legal-analysis` and describe your question.

## Watch out for

- **This produces legal research and analysis, not legal advice for a specific real matter.** `legal-explainer` always ends with a scope note; it's there deliberately and shouldn't be removed if this pipeline's output will inform an actual decision.
- **`citation-authority-verifier` is the highest-stakes agent in this pack.** Fabricated or superseded citations are the most damaging and most publicized failure mode in AI-assisted legal work — treat any non-"CONFIRMED — GOOD LAW" flag from it as something to check yourself before relying on the analysis.
- **The adversarial and reasoning-audit agents are themselves LLMs.** A serious vigilance layer, genuinely more rigorous than a single self-review pass, but not equivalent to a real opposing counsel or a human reviewing court.
- Same `model:` frontmatter caveat as the other packs — verify which model actually ran if it matters for a given session.
