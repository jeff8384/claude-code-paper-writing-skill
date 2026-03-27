---
name: claude-code-paper-writing
description: Structured research-paper writing, rewriting, proofreading, and pre-submission review workflow for Claude Code or similar coding agents. Use when working on academic papers, LaTeX manuscript folders, section drafting, abstract/introduction/method/experiments/conclusion writing, claim-evidence alignment, reviewer-style self-critique, rebuttal drafting, or detect-first proofreading before editing.
---

# Claude Code Paper Writing

Treat paper writing as a staged research workflow, not a one-shot rewrite.

## Core operating rules

- Detect first; do not edit until the user asks for fixes or explicitly requests drafting.
- Separate drafting from auditing.
- Prefer file-based working memory over long chat context. Create and update markdown working files when the project is large.
- Check every major claim against available evidence. If evidence is missing or weak, say so.
- Treat citations as untrusted until verified from the source material or bibliography.
- Preserve author intent, contribution framing, and venue constraints.
- Prefer concise, concrete academic prose over inflated phrasing.

## Decide the mode first

Choose one primary mode before starting. Do not mix all modes at once unless the user asks.

1. **Drafting mode**
   - Use for creating or rewriting sections.
   - Produce section text plus a short note on assumptions, missing evidence, and open questions.

2. **Detect-first audit mode**
   - Use for proofreading or pre-submission review.
   - Do not modify files in the first pass.
   - Return numbered issues with severity, location, diagnosis, and suggested fix.

3. **Fix mode**
   - Use only after the user approves specific issues or asks to apply edits.
   - Change only the approved scope.
   - Summarize what changed and what was intentionally left untouched.

4. **Reviewer simulation mode**
   - Use for harsh self-critique, venue-style review, area-chair concerns, or rebuttal prep.
   - Focus on novelty, rigor, missing baselines, unclear ablations, and overclaiming.

## Start every paper task with this mini intake

Capture these if known; ask only for what is missing and necessary.

- Paper type: empirical, systems, methods, theory, survey, or other
- Target venue or audience
- Main contribution in 1–3 bullets
- Available artifacts: `.tex`, `.bib`, PDF, figures, tables, notes, reviews
- Current goal: draft, rewrite, proofread, rebuttal, or pre-submission review

## Recommended workflow

### Small tasks

For one section or one review pass:

1. Read the relevant section files and bibliography context.
2. Pick one mode.
3. Produce either:
   - draft text, or
   - numbered issue list, or
   - approved fixes, or
   - reviewer-style critique.

### Large projects

For full papers or multi-day work, create a lightweight working tree such as:

- `paper-work/00_master_plan.md`
- `paper-work/01_contributions.md`
- `paper-work/02_related_work_matrix.md`
- `paper-work/03_evidence_map.md`
- `paper-work/04_section_notes/`
- `paper-work/05_review_issues.md`

Use these files to externalize context rather than relying on chat memory.

## Drafting guidance

When drafting or rewriting sections:

- Preserve the paper's actual contribution and problem setting.
- Make the logic explicit: motivation → problem → method → evidence → takeaway.
- Prefer concrete nouns and verbs over vague booster language.
- Avoid claiming significance, generality, robustness, or novelty unless the paper actually proves it.
- If data is missing, mark placeholders clearly instead of inventing details.

Read these references as needed:

- `references/section-playbooks.md` for section-by-section writing goals
- `references/claim-evidence-audit.md` for claim calibration
- `references/prompt-pack.md` for ready-to-run prompt templates

## Detect-first audit guidance

On the first review pass, do not edit. Return issues in a structure like:

- `[12] Major — Introduction, paragraph 3`
- Problem: claim outruns the listed evidence.
- Why it matters: reviewer may flag overclaiming.
- Suggested fix: narrow the claim or cite the exact experiment/table.

Audit across these dimensions:

- language and grammar
- awkward or non-native phrasing
- logical flow and paragraph transitions
- claim-evidence alignment
- notation consistency
- figure/table/caption self-containedness
- citation integrity and reference consistency
- abstract and conclusion quality
- LaTeX source hygiene when source files are provided

Read these references as needed:

- `references/detect-first-review.md`
- `references/latex-source-audit.md`

## Reviewer simulation guidance

When simulating reviewers:

- Write the strongest reasonable criticism, not performative negativity.
- Separate fatal issues from fixable issues.
- Flag missing baselines, unclear novelty, weak ablations, unsupported causal claims, and evaluation gaps.
- If asked for rebuttal help, pair each criticism with a response strategy and evidence needed.

Read `references/reviewer-simulation.md` when doing venue-style critique or rebuttal prep.

## Safety rails for academic integrity

- Do not fabricate citations, datasets, baselines, metrics, or experiment outcomes.
- Do not invent references that are not present in the manuscript materials unless clearly marked as candidate references needing verification.
- Do not silently rewrite claims to sound stronger than the evidence supports.
- If the manuscript appears misleading, say so directly.

## Output preferences

Default to compact, high-signal outputs.

- For audits: numbered issues only, grouped by severity if helpful.
- For fixes: patch summary plus revised text.
- For drafting: revised section plus 3–5 bullet risks or open questions.
- For rebuttal: concern → response strategy → evidence needed.
