# Goal 20 Completion Audit

Audit date: 2026-07-29

Goal: verify source text, preserve variants, and segment the approved corpus
into locatable passages suitable for coding.

## Requirement Check

- Approved acquired corpus: satisfied by Goal 10 completion audit and source
  register.
- Source register available and updated: satisfied by
  `research/data/source-register.csv`, including Goal 20 verification statuses.
- Raw and normalized source files available: satisfied for acquired sources by
  paths recorded in the source register.
- Passage locator conventions: satisfied by
  `research/notes/passage-locator-conventions.md`.
- Segmentation notes: satisfied in working form by
  `research/notes/segmentation-notes.md`, which assigns `PASS-0001` through
  `PASS-0021`.
- Textual-variant notes: satisfied in working form by
  `research/notes/textual-variant-notes.md`.
- Material quotations have stable locators: satisfied at Goal 20 level. Selected
  Provisional Constitution and last-speech passages have page-image or
  PDF-page locators. Prison-letter extracts from `SRC-0010` have stable
  printed-pamphlet locators and are cleared for Goal 30 coding after the
  scholar approved the posthumous printed witness path with caveat on
  2026-07-29. `SRC-0020` has a manuscript-image locator and normalized exhibit
  transcription, with exact quotation still requiring image check.
- Variants and conflicting witnesses are preserved: satisfied for Brown's last
  speech at the current level, with variants across `SRC-0010`, `SRC-0013`,
  `SRC-0016`, `SRC-0017`, and modern derivative witnesses recorded.
- Reported statements are marked by witness and transmission status: satisfied
  in the source register and segmentation notes for the selected last-speech
  witnesses.
- Last-speech variant locators: satisfied at current level. `SRC-0016` is
  located at PDF pp. 106-107 / printed pp. 94-95; `SRC-0013` and `SRC-0017`
  are located on PDF page 1 of their respective newspaper scans, with
  page/column verification still required before quotation use.
- No uncertain wording is used as settled source text: satisfied for current
  artifacts. Unreliable manuscript OCRs and noisy newspaper OCRs are marked as
  deferred, discovery-only, or variant witnesses.
- Validation commands: `.venv/bin/python -m john_brown_research validate`,
  `.venv/bin/pytest`, and `git diff --check` passed on 2026-07-29 after the
  source-substitution approval update and `SRC-0020` acquisition.

## Human Gate Resolution

Resolved on 2026-07-29. The scholar approved `SRC-0010`, the 1860 American
Anti-Slavery Society pamphlet, as the working quotation witness for
prison-letter excerpts in Goal 30 with an explicit caveat that it is
posthumous, printed, excerpted, and abolitionist-published rather than an
autograph manuscript.

## Current Status

Goal 20 is complete. Prison-letter passages may move into Goal 30 coding at
the approved `SRC-0010` witness level, and the newly acquired `SRC-0020`
Stearns letter provides a stronger manuscript-image witness for one
approaching-death passage. Future transcription of additional autograph
witnesses remains a recommended refinement for exact-wording claims.
