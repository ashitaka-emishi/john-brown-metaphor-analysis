# Goal 30 - Metaphor and Symbolic-Language Coding

## Objective

Code passages for metaphor, biblical quotation, biblical allusion, typology,
providential claim, role construction, violence, failure, death, alternatives,
and disconfirming evidence.

## Required Inputs

- Verified segmented corpus
- Approved codebook
- `research/data/evidence-matrix.csv`
- Goal 20 carry-forward notes:
  `research/notes/segmentation-notes.md`,
  `research/notes/textual-variant-notes.md`, and
  `research/notes/source-substitution-log.md`

## Required Artifacts

- Populated evidence matrix
- Coding memo
- Coding review

## Completion Criteria

- Every thesis-bearing row separates source text, observation, classification,
  interpretation, alternative reading, and confidence.
- Metaphor classifications identify source and target domains where applicable.
- Biblical allusions and typology are marked as certain or uncertain.
- Disconfirming evidence remains visible.
- `SRC-0010` prison-letter extracts are coded only at the approved
  posthumous/excerpted AASS printed-witness level.
- `SRC-0020` is available as `PASS-0021` for approaching-death coding, with
  exact wording checked against the manuscript image before any claim depends
  on a word-level reading.
- `python -m john_brown_research validate` and `pytest` pass.

## Stop Conditions

Stop at the codebook-approval gate before thesis-bearing coding. Stop later if
a metaphor classification depends only on analyst intuition, a biblical
allusion is uncertain and thesis-bearing, or evidence begins conflating Brown's
self-representation with later martyr reception.

Also stop if a coded claim depends on exact original wording, complete letter
context, or variant sequence for a prison letter that is represented only by
`SRC-0010`; those cases require stronger autograph-image verification or
explicit scholar approval before proceeding.
