# one21labs

**Empirical evaluation for AI coding agents — measuring whether skills, `CLAUDE.md` rules, and multi-agent workflows actually earn their context cost.**

Most AI agent tooling is built on intuition. We built an elaborate Lean/PDCA plugin suite for Claude Code, wrote a pre-registered measurement harness to test it, discovered that most of it did not beat a bare prompt on blind evaluations, and **deleted ~90% of it**—keeping only the four small skills (~13 KB total) that the evidence supports.

Everything—the harness, the surviving skills, and all 34 raw experiments—is open.

---

## Repositories

| Repository | What it is |
|---|---|
| **[experiment-design](https://github.com/one21labs/experiment-design)** | **The measurement harness.** Claude Code plugin (`/skill-test`, `/compare`) with a machine-checked pre-registration guard (`prereg_guard.py`), blind schema normalization, a downgrade-only adversarial prosecutor, and verified cross-family judging. Includes the narrative synthesis of all runs under `evidence/`. |
| **[one21tools](https://github.com/one21labs/one21tools)** | **The surviving skills.** Four small Claude Code skills (`code-standards`, `engineering-principles`, `/advise`, `/fresh-check`) — ~13 KB total, zero hooks or ceremony — kept strictly to what controlled ablations support. |
| **[one21tools-benchmarks](https://github.com/one21labs/one21tools-benchmarks)** | **The open data & audit archive.** 34 frozen experiments (July–October 2026), raw transcripts, and a normalized dataset (`dataset/runs.csv` + `dataset/judgments.jsonl` — 2,478 blinded cell-level evaluations across Claude Sonnet, Claude Opus 5.5, and Grok 4.5). |

---

## Key Empirical Findings

1. **Eval circularity dominates skill gains:** Across shipped skills, evals authored *with the skill in view* showed `+0.37` over bare (`95% CI [+0.23, +0.50]`). Blind-authored evals showed `+0.04` (`[-0.03, +0.11]`), with the bare model already at `0.82`.
2. **Operational rules move behavior; conceptual prose does not:** Splitting `engineering-principles` into operational rules (what to do, when) vs. conceptual definitions showed the operational half reproduced the full effect (`+0.21`) while the conceptual half was inert (`+0.06`).
3. **Multi-agent panels did not beat one careful prompt on decision quality:** `+0.01` (`[-0.18, +0.20]`) at ~4x token cost—though independent advisors anticipated real failure modes more often (`0.42` vs. `0.25` bare vs. `0.08` self-debate).
4. **Controlled-English (STE100) rewrites inflated tokens (+33%) and overfit dev prompts:** `+17.4%` on tuning prompts dropped to `-2.1%` on held-out prompts.
5. **Cross-family judging changes verdicts:** Re-grading 414 blinded cells from Claude Sonnet to Grok 4.5 flipped 1 of 10 primary verdicts and exposed a ~20pp same-family leniency gap on decision-panel runs.

Full write-ups: [`experiment-design/evidence/README.md`](https://github.com/one21labs/experiment-design/blob/main/evidence/README.md) · Normalized dataset: [`one21tools-benchmarks/dataset/`](https://github.com/one21labs/one21tools-benchmarks/tree/main/dataset)
