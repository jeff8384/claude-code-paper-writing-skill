# Claude Code Paper Writing Skill

A structured academic-paper writing skill for Claude Code or similar coding agents.

Instead of treating paper writing as a one-shot rewrite task, this skill breaks the work into modes such as drafting, detect-first auditing, claim-evidence checking, reviewer simulation, and rebuttal preparation.

## Why this exists

Most AI writing setups are good at producing fluent text, but much weaker at:
- preserving the real contribution of a paper
- calibrating claims against actual evidence
- separating proofreading from rewriting
- finding reviewer-risk issues before submission
- working safely in LaTeX manuscript folders

This skill is designed to make an agent more useful for real paper workflows, not just better at sounding academic.

## What the skill covers

- conservative section drafting and rewriting
- detect-first proofreading before any edits
- claim-evidence audits
- reviewer-style self-critique
- rebuttal planning
- LaTeX source audits for submission-risk issues

## Design principles

- **Detect first, fix later**
- **Separate drafting from auditing**
- **Prefer file-based working memory for long projects**
- **Treat citations as untrusted until verified**
- **Do not strengthen claims beyond the evidence**
- **Preserve author intent, contribution framing, and venue constraints**

## Repository layout

```text
.
├── README.md
├── SKILL.md
└── references/
    ├── claim-evidence-audit.md
    ├── detect-first-review.md
    ├── latex-source-audit.md
    ├── prompt-pack.md
    ├── reviewer-simulation.md
    └── section-playbooks.md
```

## Included references

- `SKILL.md` — core workflow and operating rules
- `references/section-playbooks.md` — section-by-section writing goals
- `references/claim-evidence-audit.md` — claim calibration rules
- `references/detect-first-review.md` — proofreading issue schema
- `references/latex-source-audit.md` — LaTeX submission-risk checks
- `references/reviewer-simulation.md` — reviewer and rebuttal lens
- `references/prompt-pack.md` — ready-to-run prompt templates

## Example prompt patterns

### Detect-first proofreading

```text
Please use the claude-code-paper-writing skill.
Run in detect-first audit mode only.
Do not modify any files.

Proofread `main.tex` against `paper.pdf`.
Follow included section files and inspect bibliography context if available.
Return numbered issues only.
```

### Conservative section rewrite

```text
Please use the claude-code-paper-writing skill.
Run in drafting mode.

Rewrite the Introduction conservatively.
Preserve the paper's real contribution and tone.
Do not invent new citations, experiments, or claims.
```

### Reviewer simulation

```text
Please use the claude-code-paper-writing skill.
Run in reviewer simulation mode.

Act as a demanding but competent reviewer.
Focus on novelty, rigor, clarity, experimental adequacy, and overclaiming.
```

More copy-paste prompts are included in `references/prompt-pack.md`.

## Best use cases

Use this skill when working on:
- conference or journal papers in LaTeX
- submission polishing before a deadline
- section rewrites that must stay faithful to the evidence
- pre-submission self-review from a reviewer mindset
- rebuttal preparation after review comments arrive

## Limits

This skill does **not** guarantee:
- citation correctness without source verification
- novelty by itself
- methodological rigor where the paper lacks it
- safe automatic rewriting if the user skips the detect-first stage

It is a workflow improvement layer, not a substitute for domain expertise.

## Installation

### Option 1: Download the packaged skill

Download the latest `.skill` file from the [Releases page](https://github.com/jeff8384/claude-code-paper-writing-skill/releases).

Current release:
- [v0.1.0](https://github.com/jeff8384/claude-code-paper-writing-skill/releases/tag/v0.1.0)

### Option 2: Use the source files directly

Clone this repository and place the skill in the appropriate local skills directory for your agent environment.

## Packaging

If you want to package this as a distributable `.skill` artifact yourself, do that from your local skill tooling workflow.

## License

MIT
