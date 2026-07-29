# Goal 70 - Final Publication Package

## Objective

Prepare a reproducible publication-review package without publishing or
claiming finality before human approval.

## Required Inputs

- Reviewed draft
- Claims and evidence tables
- Review reports
- Source audit

## Required Artifacts

- Rendered paper outputs
- Publication audit
- Reproducibility report
- Evidence appendix
- Publication readme

## Completion Criteria

- HTML and PDF render successfully where Quarto and TeX are available.
- Source, quotation, citation, claim, and review audits have no unresolved
  critical failures.
- The publication audit confirms that any local-only ignored corpus artifacts
  used for verification are documented in
  `research/notes/local-ignored-corpus-files.md` and are not copied into
  public outputs without item-level rights approval.
- Restricted or unapproved source files are not copied into public outputs.
- `python -m john_brown_research validate`, `pytest`, and publication renders
  pass or blocks are reported.

## Stop Conditions

Stop at the publication-approval human gate. Do not publish, upload, or push
externally without explicit instruction.
