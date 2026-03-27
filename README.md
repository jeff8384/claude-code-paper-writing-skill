# Claude Code Paper Writing Skill

Structured research-paper writing, rewriting, proofreading, and pre-submission review workflow for Claude Code or similar coding agents.

## What it does

This skill helps an agent work on academic papers with a staged workflow instead of one-shot rewriting.

It is designed for:
- section drafting and conservative rewriting
- detect-first proofreading before editing
- claim-evidence alignment checks
- reviewer-style self-critique
- rebuttal preparation
- LaTeX manuscript source audits

## Core principles

- Detect first, fix later
- Separate drafting from auditing
- Prefer file-based working memory for long projects
- Calibrate claims against actual evidence
- Treat citations as untrusted until verified
- Preserve author intent and venue constraints

## Included files

- `SKILL.md` — core workflow and operating rules
- `references/section-playbooks.md` — section-by-section writing guidance
- `references/claim-evidence-audit.md` — claim calibration rules
- `references/detect-first-review.md` — proofreading issue schema
- `references/latex-source-audit.md` — LaTeX submission-risk checks
- `references/reviewer-simulation.md` — reviewer/rebuttal lens
- `references/prompt-pack.md` — ready-to-run prompt templates

## Example uses

- “Please use the claude-code-paper-writing skill and proofread `main.tex` against `paper.pdf` in detect-first mode.”
- “Please use the claude-code-paper-writing skill and rewrite the Introduction conservatively.”
- “Please use the claude-code-paper-writing skill and run a claim-evidence audit before submission.”
- “Please use the claude-code-paper-writing skill and simulate a harsh but competent reviewer.”

## Notes

This repository contains the source form of the skill. The packaged `.skill` artifact can be generated separately if needed.
