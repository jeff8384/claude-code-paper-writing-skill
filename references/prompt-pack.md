# Prompt Pack

Use these prompts as starting points for Claude Code or similar agents. Adjust paths and filenames to match the manuscript workspace.

## 1) Detect-first full-paper proofreading

```text
Please use the claude-code-paper-writing skill.
Run in detect-first audit mode only.
Do not modify any files.

Task:
Proofread `main.tex` against `paper.pdf`.
Follow all included section files if `main.tex` uses `\\input{}` or `\\include{}`.
Also inspect the bibliography context if `.bib` files are present.

Output requirements:
- Return only numbered issues.
- For each issue, include severity, location, diagnosis, why it matters, and suggested fix.
- Separate language/style issues from claim-evidence or reviewer-risk issues when helpful.
- Flag suspicious citations or unsupported claims explicitly.
```

## 2) LaTeX source audit before submission

```text
Please use the claude-code-paper-writing skill.
Run in detect-first audit mode focused on LaTeX source hygiene.
Do not modify files.

Task:
Audit this manuscript source tree for submission-risk issues.
Prioritize `.tex`, `.bib`, figures, labels, references, macros, package hygiene, and hidden leftovers.

Output requirements:
- Return numbered issues only.
- Mark each item as critical, major, or minor.
- Prioritize problems that could break builds, confuse reviewers, or create camera-ready risk.
```

## 3) Rewrite one section conservatively

```text
Please use the claude-code-paper-writing skill.
Run in drafting mode.

Task:
Rewrite the Introduction section conservatively.
Preserve the paper's real contribution, scope, and tone.
Do not invent new experiments, citations, or claims.
If evidence is weak, narrow the wording instead of making it stronger.

Output requirements:
- First give the revised section text.
- Then give 3-5 bullets for risks, missing evidence, or places where author verification is needed.
```

## 4) Abstract tightening with claim calibration

```text
Please use the claude-code-paper-writing skill.
Run in drafting mode with claim-evidence audit awareness.

Task:
Rewrite the abstract so it is tighter, more concrete, and better aligned with the paper's actual evidence.
Avoid inflated phrases unless directly supported.
Keep the full arc: problem, gap, method idea, main evidence, takeaway.

Output requirements:
- Provide 2 candidate abstracts.
- For each candidate, include one short note about its risk profile: safer / balanced / aggressive.
```

## 5) Related work restructuring

```text
Please use the claude-code-paper-writing skill.
Run in drafting mode.

Task:
Restructure the Related Work section.
Cluster prior work into meaningful groups, improve comparison logic, and clarify how this paper differs from the closest baselines.
Do not pad with decorative citations.

Output requirements:
- Provide a proposed outline first.
- Then provide a rewritten section.
- End with a short list of likely missing citations or comparison gaps that still need human verification.
```

## 6) Claim-evidence audit

```text
Please use the claude-code-paper-writing skill.
Run a claim-evidence audit.
Do not rewrite the whole paper yet.

Task:
List the manuscript's strongest claims and map each one to the exact supporting evidence available in the text, equations, tables, figures, or experiments.
Mark each claim as supported, partially supported, unsupported, or unverifiable from current materials.

Output requirements:
- Use a compact table or bullet structure.
- For weak claims, suggest a safer rewrite.
- Flag any claim that sounds stronger than the evidence actually shown.
```

## 7) Reviewer simulation for pre-submission

```text
Please use the claude-code-paper-writing skill.
Run in reviewer simulation mode.

Task:
Act as a demanding but competent reviewer for this paper.
Focus on novelty, rigor, clarity, experimental adequacy, related-work fairness, and overclaiming.
Do not give generic praise unless it materially affects the final judgment.

Output requirements:
- Give a short summary verdict first.
- Then list major concerns and minor concerns separately.
- For each major concern, explain what evidence or revision would most effectively address it.
```

## 8) Rebuttal preparation

```text
Please use the claude-code-paper-writing skill.
Run in reviewer simulation mode plus rebuttal-helper mode.

Task:
Given these reviewer comments and the current manuscript, prepare a rebuttal plan.
Do not draft polished final prose first.
Instead, identify the concern type, whether it is fatal/important/cosmetic, the best response strategy, the evidence needed, and any wording risk to avoid.

Output requirements:
- Organize by reviewer comment.
- Keep strategy concrete.
- Distinguish between points that need new experiments and points that need clearer explanation only.
```

## 9) Experiment section tightening

```text
Please use the claude-code-paper-writing skill.
Run in drafting mode.

Task:
Rewrite the Experiments section so each subsection is tied to a clear experimental question and each table/figure is interpreted explicitly.
Do not exaggerate results.
Separate observed results from interpretation.

Output requirements:
- Provide the rewritten section.
- Then list any places where the evidence still looks thin or the baseline story is incomplete.
```

## 10) Full-paper staged workflow

```text
Please use the claude-code-paper-writing skill.
Set up a staged paper workflow for this manuscript.

Task:
1. Identify the paper type and likely reviewer expectations.
2. Propose a lightweight working tree of markdown files for planning, contribution framing, related-work mapping, evidence mapping, and review issues.
3. Recommend the next best sequence among: drafting, detect-first audit, claim-evidence audit, reviewer simulation, or rebuttal prep.

Output requirements:
- Keep it operational, not philosophical.
- Prefer a concrete file tree and next actions.
- Ask only the minimum questions needed to proceed.
```

## Prompt use notes

- For full-manuscript work, launch the agent from the paper root when possible.
- Attach both source and compiled PDF when available.
- For risky revisions, run detect-first first and approve only selected fixes.
- If the paper is for a specific venue, include that venue in the prompt.
