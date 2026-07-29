# Local Ignored Corpus Files

Status: master inventory for local corpus artifacts excluded by `.gitignore`.

Date: 2026-07-29

## Purpose

The repository intentionally ignores files under `research/corpus/**/raw/` and
`research/corpus/**/normalized/` unless they have been force-added. This keeps
large scans, downloaded pages, OCR derivatives, and rights-sensitive artifacts
out of ordinary commits. The source register and this note document what is
present locally, how the files relate to source IDs, and where to reacquire
them.

To see the exact current local ignored-file list:

```bash
git status --ignored --short research/corpus/primary
```

To see which `.gitignore` rule applies to each local ignored corpus file:

```bash
find research/corpus/primary -type f | sort | git check-ignore --stdin -v
```

## Master List

| source_id | ignored local files or directories | public source / reacquisition pointer | notes |
|---|---|---|---|
| SRC-0002 | `research/corpus/primary/raw/SRC-0002-provisional-constitution-docsteach.html`; `research/corpus/primary/raw/SRC-0002-provisional-constitution-docsteach-media.json`; `research/corpus/primary/raw/SRC-0002-provisional-constitution-docsteach-image.jpg`; `research/corpus/primary/raw/SRC-0002-provisional-constitution-page-01.webp` through `page-09.webp`; `research/corpus/primary/raw/SRC-0002-provisional-constitution-manifest.sha256`; `research/corpus/primary/normalized/SRC-0002-provisional-constitution-ocr.txt`; `research/corpus/primary/normalized/SRC-0002-ocr-pages/` | DocsTeach/National Archives URL in `research/data/source-register.csv` | Selected page-image anchors were checked in Goal 20; full OCR remains noisy. |
| SRC-0003 | `research/corpus/primary/raw/SRC-0003-extractsfromlett00mays-metadata.json`; `research/corpus/primary/raw/SRC-0003-extractsfromlett00mays.pdf`; `research/corpus/primary/raw/SRC-0003-extractsfromlett00mays-djvu.txt`; `research/corpus/primary/raw/SRC-0003-extractsfromlett00mays-djvu.xml`; `research/corpus/primary/raw/SRC-0003-extractsfromlett00mays-manifest.sha256`; `research/corpus/primary/normalized/SRC-0003-extractsfromlett00mays-ocr.txt` | Internet Archive URL in `research/data/source-register.csv` | Manuscript-copy OCR is discovery-only until manually checked. |
| SRC-0004 | `research/corpus/primary/raw/SRC-0004-house-divided-john-brown-statement.html`; `research/corpus/primary/raw/SRC-0004-house-divided-john-brown-statement-manifest.sha256`; `research/corpus/primary/normalized/SRC-0004-house-divided-john-brown-statement.txt` | House Divided URL in `research/data/source-register.csv` | Modern derivative transcription retained only for discovery and comparison. |
| SRC-0005 | `research/corpus/primary/raw/SRC-0005-famous-trials-brown-speech.html`; `research/corpus/primary/raw/SRC-0005-famous-trials-brown-speech-manifest.sha256`; `research/corpus/primary/normalized/SRC-0005-famous-trials-brown-speech.txt` | Famous Trials URL in `research/data/source-register.csv` | Modern derivative/source-guide transcription retained only for discovery and comparison. |
| SRC-0006 | `research/corpus/primary/raw/SRC-0006-nara-senate-guide.html`; `research/corpus/primary/raw/SRC-0006-nara-senate-guide-manifest.sha256`; `research/corpus/primary/normalized/SRC-0006-nara-senate-guide.txt` | National Archives URL in `research/data/source-register.csv` | Finding-aid pointer only. |
| SRC-0007 | `research/corpus/primary/raw/SRC-0007-auc-john-brown-collection.html`; `research/corpus/primary/raw/SRC-0007-auc-john-brown-collection-inventory.html`; `research/corpus/primary/raw/SRC-0007-auc-john-brown-collection-digitized.html`; `research/corpus/primary/raw/SRC-0007-auc-john-brown-collection-manifest.sha256`; `research/corpus/primary/normalized/SRC-0007-auc-john-brown-collection-finding-aid.txt` | AUC finding-aid URL in `research/data/source-register.csv` | Public finding-aid files only; underlying item acquisition remains rights/access-gated unless separately resolved. |
| SRC-0008 | `research/corpus/primary/raw/SRC-0008-digitalcommonwealth-dv143964q-metadata.json`; `research/corpus/primary/raw/SRC-0008-digitalcommonwealth-dv143964q-manifest.json`; `research/corpus/primary/raw/SRC-0008-digitalcommonwealth-dv143964q-manifest.sha256`; `research/corpus/primary/raw/SRC-0008-digitalcommonwealth-8p58s2051-transcription.json`; `research/corpus/primary/raw/SRC-0008-digitalcommonwealth-8p58s2051-text-plain.txt`; `research/corpus/primary/raw/SRC-0008-digitalcommonwealth-dv1439650.jpg` through `dv143968t.jpg`; `research/corpus/primary/normalized/SRC-0008-digitalcommonwealth-dv143964q-transcription.txt` | Digital Commonwealth URL in `research/data/source-register.csv` | Copy/transcription witness; not Brown autograph. |
| SRC-0009 | `research/corpus/primary/raw/SRC-0009-senate-harpers-ferry-investigation-1860.pdf`; `research/corpus/primary/raw/SRC-0009-senate-harpers-ferry-investigation-1860-manifest.sha256`; `research/corpus/primary/normalized/SRC-0009-senate-harpers-ferry-investigation-1860.txt` | Senate PDF URL in `research/data/source-register.csv` | Government report/context witness; OCR-like extraction requires PDF check. |
| SRC-0010 | `research/corpus/primary/raw/SRC-0010-testimonies-capt-john-brown-metadata.json`; `research/corpus/primary/raw/SRC-0010-testimonies-capt-john-brown.pdf`; `research/corpus/primary/raw/SRC-0010-testimonies-capt-john-brown-djvu.txt`; `research/corpus/primary/raw/SRC-0010-testimonies-capt-john-brown-djvu.xml`; `research/corpus/primary/raw/SRC-0010-testimonies-capt-john-brown-manifest.sha256`; `research/corpus/primary/normalized/SRC-0010-testimonies-capt-john-brown-ocr.txt` | Internet Archive URL in `research/data/source-register.csv` | Approved working quotation witness for prison-letter extracts with explicit posthumous printed excerpt caveat. |
| SRC-0011 | `research/corpus/primary/raw/SRC-0011-digitalcommonwealth-dz0115893-metadata.json`; `research/corpus/primary/raw/SRC-0011-digitalcommonwealth-dz0115893-manifest.json`; `research/corpus/primary/raw/SRC-0011-digitalcommonwealth-dz0115893-manifest.sha256`; `research/corpus/primary/raw/SRC-0011-digitalcommonwealth-dz011590v.jpg`; `research/corpus/primary/raw/SRC-0011-digitalcommonwealth-dz0115914.jpg`; `research/corpus/primary/normalized/SRC-0011-digitalcommonwealth-dz0115893-ocr.txt`; `research/corpus/primary/normalized/SRC-0011-ocr-pages/` | Digital Commonwealth URL in `research/data/source-register.csv` | Autograph-letter images preserved locally; OCR is noisy/discovery-only. |
| SRC-0012 | `research/corpus/primary/raw/SRC-0012-digitalcommonwealth-dz011584q-metadata.json`; `research/corpus/primary/raw/SRC-0012-digitalcommonwealth-dz011584q-manifest.json`; `research/corpus/primary/raw/SRC-0012-digitalcommonwealth-dz011584q-manifest.sha256`; `research/corpus/primary/raw/SRC-0012-digitalcommonwealth-dz0115850.jpg` through `dz011588t.jpg`; `research/corpus/primary/normalized/SRC-0012-digitalcommonwealth-dz011584q-ocr.txt`; `research/corpus/primary/normalized/SRC-0012-ocr-pages/` | Digital Commonwealth URL in `research/data/source-register.csv` | Autograph-letter images preserved locally; OCR is noisy/discovery-only. |
| SRC-0013 | `research/corpus/primary/raw/SRC-0013-nyt-1859-11-03-metadata.json`; `research/corpus/primary/raw/SRC-0013-nyt-1859-11-03.pdf`; `research/corpus/primary/raw/SRC-0013-nyt-1859-11-03-djvu.txt`; `research/corpus/primary/raw/SRC-0013-nyt-1859-11-03-djvu.xml`; `research/corpus/primary/raw/SRC-0013-nyt-1859-11-03-manifest.sha256`; `research/corpus/primary/normalized/SRC-0013-nyt-1859-11-03-ocr.txt` | Internet Archive URL in `research/data/source-register.csv` | Contemporary newspaper variant witness; page/column check required before quotation use. |
| SRC-0014 | `research/corpus/primary/raw/SRC-0014-digitalcommonwealth-dz0119065-metadata.json`; `research/corpus/primary/raw/SRC-0014-digitalcommonwealth-dz0119065-manifest.json`; `research/corpus/primary/raw/SRC-0014-digitalcommonwealth-dz0119065-manifest.sha256`; `research/corpus/primary/raw/SRC-0014-digitalcommonwealth-dz011907f.jpg` through `dz011910r.jpg`; `research/corpus/primary/normalized/SRC-0014-digitalcommonwealth-dz0119065-ocr.txt`; `research/corpus/primary/normalized/SRC-0014-ocr-pages/` | Digital Commonwealth URL in `research/data/source-register.csv` | Autograph prison-letter images preserved locally; OCR is noisy/discovery-only. |
| SRC-0015 | `research/corpus/primary/raw/SRC-0015-avalon-life-trial-execution-john-brown.html`; `research/corpus/primary/raw/SRC-0015-avalon-life-trial-execution-john-brown-manifest.sha256`; `research/corpus/primary/normalized/SRC-0015-avalon-life-trial-execution-john-brown.txt` | Avalon Project URL in `research/data/source-register.csv` | Hosted transcription retained only for discovery and comparison. |
| SRC-0016 | `research/corpus/primary/raw/SRC-0016-dewitt-life-trial-execution-metadata.json`; `research/corpus/primary/raw/SRC-0016-dewitt-life-trial-execution.pdf`; `research/corpus/primary/raw/SRC-0016-dewitt-life-trial-execution-djvu.txt`; `research/corpus/primary/raw/SRC-0016-dewitt-life-trial-execution-djvu.xml`; `research/corpus/primary/raw/SRC-0016-dewitt-life-trial-execution-manifest.sha256`; `research/corpus/primary/normalized/SRC-0016-dewitt-life-trial-execution-ocr.txt` | Internet Archive URL in `research/data/source-register.csv` | De Witt variant witness; selected last-speech pages located. |
| SRC-0017 | `research/corpus/primary/raw/SRC-0017-milwaukee-daily-sentinel-1859-11-03-metadata.json`; `research/corpus/primary/raw/SRC-0017-milwaukee-daily-sentinel-1859-11-03.pdf`; `research/corpus/primary/raw/SRC-0017-milwaukee-daily-sentinel-1859-11-03-djvu.xml`; `research/corpus/primary/raw/SRC-0017-milwaukee-daily-sentinel-1859-11-03-manifest.sha256`; `research/corpus/primary/normalized/SRC-0017-milwaukee-daily-sentinel-1859-11-03-ocr.txt` | Internet Archive URL in `research/data/source-register.csv` | Contemporary newspaper variant witness; OCR/page layout remains noisy. |
| SRC-0018 | `research/corpus/primary/raw/SRC-0018-digitalcommonwealth-dz011592d-metadata.json`; `research/corpus/primary/raw/SRC-0018-digitalcommonwealth-dz011592d-manifest.json`; `research/corpus/primary/raw/SRC-0018-digitalcommonwealth-dz011592d-manifest.sha256`; `research/corpus/primary/raw/SRC-0018-digitalcommonwealth-dz011593p.jpg`; `research/corpus/primary/raw/SRC-0018-digitalcommonwealth-dz011594z.jpg`; `research/corpus/primary/normalized/SRC-0018-digitalcommonwealth-dz011592d-ocr.txt`; `research/corpus/primary/normalized/SRC-0018-ocr-pages/` | Digital Commonwealth URL in `research/data/source-register.csv` | Autograph pre-raid/family letter images preserved locally; OCR is noisy/discovery-only. |
| SRC-0019 | `research/corpus/primary/normalized/SRC-0019-auc-028-0053-correspondence-map-brown-thompson-1836.txt` | AUC RADAR handle in `research/data/source-register.csv` | This extra normalized file is ignored. The raw PDF, raw manifest, OCR text, and OCR checksum are force-tracked by prior human rights/publication decision. |
| SRC-0020 | `research/corpus/primary/raw/SRC-0020-tufts-john-brown-mary-stearns-1859-11-29.html`; `research/corpus/primary/raw/SRC-0020-tufts-john-brown-mary-stearns-1859-11-29-iiif-info.json`; `research/corpus/primary/raw/SRC-0020-tufts-john-brown-mary-stearns-1859-11-29.jpg`; `research/corpus/primary/raw/SRC-0020-tufts-john-brown-mary-stearns-1859-11-29-manifest.sha256`; `research/corpus/primary/normalized/SRC-0020-tufts-john-brown-mary-stearns-1859-11-29-transcription.txt`; `research/corpus/primary/normalized/SRC-0020-tufts-john-brown-mary-stearns-1859-11-29-transcription.sha256` | Tufts exhibit URL in `research/data/source-register.csv`; IIIF image endpoint preserved in local raw info JSON | Newly acquired Stearns letter. Do not force-track image or derivative without a separate rights/publication decision. |
| AUC candidate | `research/corpus/primary/raw/SRC-AUC-CAND-6800-digital-object.html` | Local candidate capture only; no registered `SRC-` row | Retain as discovery residue only until matched to a registered source or discarded after audit. |

## Tracked Exceptions

Some corpus files match ignore rules but are already tracked because the
scholar explicitly approved tracking them:

- `research/corpus/primary/raw/SRC-0019-auc-028-0053-correspondence-map-brown-thompson-1836.pdf`
- `research/corpus/primary/raw/SRC-0019-auc-028-0053-correspondence-map-brown-thompson-1836-manifest.sha256`
- `research/corpus/primary/normalized/SRC-0019-auc-028-0053-correspondence-map-brown-thompson-1836-ocr.txt`
- `research/corpus/primary/normalized/SRC-0019-auc-028-0053-correspondence-map-brown-thompson-1836-ocr.sha256`

Do not use tracked-exception status as precedent for other raw or normalized
corpus artifacts. Each forced-add decision requires item-level rights review
and scholar approval.

## Reacquisition Rule

For fresh clones or missing local artifacts, use `research/data/source-register.csv`
as the primary pointer to canonical URLs, acquisition method, rights status,
hashes, and local manifest paths. Use this note to identify the expected local
filenames and whether a file was intentionally left local-only.
