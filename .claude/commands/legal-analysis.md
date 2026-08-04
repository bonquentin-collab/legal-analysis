---
description: Runs a full legal analysis on a question — jurisdiction scoping, research, IRAC analysis, capped adversarial rounds against both a reasoning auditor and opposing counsel, citation/currency verification, plain-language explanation.
---

Orchestrate the sequence below. This pipeline runs substantial back-and-forth in steps 4-5 — that's by design, not something to shortcut.

1. Invoke `jurisdiction-scoper`. If it reports the jurisdiction is ambiguous or unspecified, relay its question to the user and ⛔ STOP — wait for an explicit answer before proceeding. Never guess a jurisdiction on the user's behalf; the reasoning method itself depends on it.

2. Invoke `legal-researcher` with the confirmed jurisdiction(s) and source hierarchy.

3. Invoke `legal-analyst` for the initial analysis, written to `case/analysis.md`.

4. **Reasoning-validity rounds** (cap: 3 rounds). Invoke `reasoning-auditor` on `case/analysis.md`. If it reports CLEAN, skip to step 5. Otherwise, invoke `legal-analyst` to respond in `case/reasoning-debate.md`, then `reasoning-auditor` again on the updated transcript. Stop after 3 rounds regardless of outcome, carry forward the current state of the analysis, and flag any unresolved point clearly for the user.

5. **Adversarial rounds** (cap: 3 rounds). Invoke `opposing-counsel` on the analysis as refined by step 4, writing to `case/moot-court.md`. Invoke `legal-analyst` to respond in the same transcript. Repeat up to 3 rounds total, or stop earlier if `opposing-counsel` reports no further non-trivial challenge. Record the final verdict: survives cleanly / survives with qualification / opposing position has the better argument.

6. If `jurisdiction-scoper` flagged `MULTI-JURISDICTION`, invoke `comparative-law-agent` on the settled per-jurisdiction analyses.

7. Invoke `citation-authority-verifier` on the fully settled analysis (including anything `comparative-law-agent` added).

8. Invoke `legal-explainer` on the verified analysis.

9. Present to the user, in this order: the plain-language explanation with its scope note, the full technical analysis, the moot-court verdict from step 5, and any non-"CONFIRMED — GOOD LAW" citation flags from step 7 surfaced prominently — never buried under a clean-looking summary.
