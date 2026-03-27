# Claim-Evidence Audit

Use this file when checking whether manuscript claims are properly supported.

## Core rule

Every nontrivial claim should map to one of these:
- a citation
- an equation or derivation
- a theorem/lemma/proof
- a figure or table
- an ablation or experiment
- a clearly marked limitation or hypothesis

## Audit steps

1. List the paper's top claims.
2. For each claim, identify the exact supporting evidence.
3. Mark one of:
   - supported
   - partially supported
   - unsupported
   - unverifiable from current materials
4. Suggest one of:
   - narrow the claim
   - add missing evidence
   - cite the exact source
   - move the statement to future work / hypothesis / intuition

## High-risk claim patterns

Watch these phrases closely:
- significantly outperforms
- robust
- generalizable
- efficient
- scalable
- interpretable
- real-world ready
- theoretically grounded
- first / novel / state of the art

These often need tighter wording or explicit evidence.

## Useful output format

- Claim:
- Current wording:
- Evidence cited:
- Judgment:
- Safer rewrite:

## Citation integrity reminders

- Do not assume a cited work says what the sentence claims.
- If only bibliography/source files are available, treat semantic citation verification as incomplete.
- If a citation seems invented, mismatched, or too convenient, flag it directly.
