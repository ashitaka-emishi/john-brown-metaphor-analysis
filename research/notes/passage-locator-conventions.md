# Passage Locator Conventions

Status: Goal 20 working convention.

Date established: 2026-07-28

## Purpose

Goal 20 assigns stable `PASS-` identifiers and source locators before Goal 30
coding. A passage locator identifies where a passage can be checked in a
preserved source witness. It does not by itself approve interpretation,
symbolic-language classification, thesis claims, or publication.

## Locator Format

- Printed PDF witness: `SRC-ID PDF p. N / printed p. N`, with line anchors from
  local normalized text when useful.
- Manuscript image witness: `SRC-ID image <repository image id>`, with side or
  page number if known.
- Web-discovery witness: `SRC-ID normalized lines N-N`, used only for discovery
  or variant comparison unless a stronger source chain is approved.
- Collection or finding-aid witness: no passage locator unless an item-level
  text or image is acquired.

## Verification Statuses

- `page-image-checked`: wording has been checked against a preserved PDF page
  image or manuscript image during Goal 20.
- `printed-witness-checked`: wording has been checked against a preserved
  printed witness, but not necessarily against an autograph manuscript.
- `variant-witness`: wording is usable for comparison, not as sole
  quotation-final source.
- `discovery-only`: source helped locate or compare wording but should not
  carry a thesis-bearing quotation.
- `deferred-low-relevance`: source is preserved but not segmented because it
  lacks apparent relevance to the research question.
- `blocked-needs-human-approval`: a source substitution, access, or
  transcription decision requires scholar approval before thesis-bearing use.

## Passage Boundaries

Segment at the smallest passage that can support a later observation about
metaphor, biblical quotation, biblical allusion, typology, providence, role,
violence, failure, or death. Do not split a sentence when the surrounding
clause controls meaning. Do not merge unrelated symbolic materials merely
because they occur on the same page.

## Carry-Forward Rule

Goal 30 may code only passages whose wording and source status are adequate for
the planned claim. If a passage is `printed-witness-checked` but the claim
requires Brown's autograph wording, return to Goal 20 before coding.
