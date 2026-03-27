# LaTeX Source Audit

Use this file when `.tex`, `.bib`, and manuscript source folders are available.

## What to inspect

### Preamble and package hygiene
- package conflicts or suspicious load order
- fragile macro definitions
- hyperref / cleveref / caption interactions
- venue class constraints being violated

### Labels and references
- duplicate labels
- vague label naming
- missing or stale references
- subfigure reference inconsistencies

### Bibliography
- duplicate BibTeX keys
- missing keys
- malformed entries
- capitalization issues in titles where relevant

### Figures and tables
- missing assets
- placeholder or dummy figures
- label before/after caption problems when style matters
- inconsistent caption style

### Hidden human leftovers
- TODO / FIXME / comment leftovers
- manual spacing hacks such as repeated `\\vspace`
- inconsistent macro names for the same concept
- raw notes accidentally left in source

## Output stance

Report source-level risks that may hurt submission quality or cause confusing builds. Do not rewrite everything; highlight the issues that matter.
