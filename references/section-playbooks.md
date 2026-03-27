# Section Playbooks

Use this file when drafting or rewriting paper sections.

## Abstract

Goal: compress the whole paper into a tight evidence-backed arc.

Preferred flow:
1. problem context
2. precise gap or limitation
3. method idea
4. concrete evidence/results
5. takeaway or implication

Checks:
- State what is actually new.
- Include at least one concrete result when available.
- Avoid vague claims like "significantly improves" without numbers or evidence.
- Keep every sentence essential.

## Introduction

Goal: make the reader care, understand the gap, and trust the contribution framing.

Preferred flow:
1. area and stakes
2. concrete problem and why current methods fall short
3. main idea or approach intuition
4. contributions in scoped bullets or clearly separated claims
5. roadmap if venue/style expects it

Checks:
- Do not oversell novelty.
- Ensure each contribution is later supported by experiments or theory.
- Distinguish problem importance from method effectiveness.

## Related Work

Goal: position the paper honestly and strategically.

Preferred flow:
1. cluster prior work into 2–4 meaningful groups
2. explain what each group solves and where it falls short for this problem
3. locate this paper relative to those groups

Checks:
- Compare against the closest baselines, not only weaker or older work.
- Avoid citation-as-decoration.
- Keep tense and comparison logic consistent.

## Method

Goal: explain what was designed, why it was designed that way, and what assumptions matter.

Preferred flow:
1. setup and notation
2. high-level intuition
3. components or algorithm steps
4. design rationale / complexity / assumptions

Checks:
- Define symbols before heavy use.
- Keep notation consistent across text, equations, and figures.
- Explain why components exist, not only how they connect.

## Experiments / Results

Goal: show evidence that supports the contributions.

Preferred flow:
1. experimental questions
2. setup and baselines
3. main quantitative results
4. ablations / analysis / robustness / failure cases
5. takeaway for each table or figure

Checks:
- Tie every subsection to a question.
- Do not let tables stand without interpretation.
- Distinguish observed facts from interpretations.
- Make sure all strong claims can point to exact evidence.

## Conclusion

Goal: close cleanly without introducing unsupported new claims.

Preferred flow:
1. restate problem and approach briefly
2. summarize supported findings
3. mention limitations or next step if appropriate

Checks:
- Do not simply repeat the abstract.
- Do not inflate impact at the end.
- Keep the final sentence grounded.
