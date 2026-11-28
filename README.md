---
pretty_name: "Canada UFO Files: Project Second Storey — Full OCR Text & Index (1952–1969)"
license: cc-by-4.0
language:
  - en
tags:
  - ufo
  - uap
  - declassified-documents
  - ocr
  - canada
  - project-second-storey
  - osint
configs:
  - config_name: records
    default: true
    data_files:
      - split: train
        path: records.csv
  - config_name: source_pages
    data_files:
      - split: train
        path: source-pages.csv
---

# Canada UFO Files: Project Second Storey — Full OCR Text & Index (1952–1969)

**Published by Decoder Ring Labs, LLC · [The Octopus Files](https://theoctopusfiles.com/)**

- **Cabinet history & cited guide:** [https://theoctopusfiles.com/cabinets/second-storey/](https://theoctopusfiles.com/cabinets/second-storey/)
- **How to search declassified documents with AI:** [https://theoctopusfiles.com/guides/research-declassified-documents-with-ai/](https://theoctopusfiles.com/guides/research-declassified-documents-with-ai/)
- **Scale:** 139 full-text documents · 485 pages · 126 dated (1952–1969) · Counts as of Nov 23, 2026 (560,958 characters of cleaned OCR text across 139 records)

Full cleaned OCR text and document-level archival index of all 139 segmented Canadian government records (485 pages) from Library and Archives Canada Access to Information request A-2024-05959 on Project Second Storey, Canada's 1950s flying-saucer study committee.

The same files are published on GitHub (`https://github.com/Decoder-Ring-Labs/canada-project-second-storey-ufo-index`) and Hugging Face (`https://huggingface.co/datasets/jdbillio/canada-project-second-storey-ufo-index`).

## What is inside

This is a **full-text dataset**, not just an index. Each row in `records.csv` and `records.jsonl` contains the full cleaned OCR text (`text`), document ID (`octopus_docid`), descriptive title, document date, page count, source agency, exact PDF filename and page range, and direct link to the official government release. `source-pages.csv` maps every document page back to its exact page number in the official agency PDF.

Want to run **semantic search**, **boolean keyword search (`AND`, `OR`, `NOT`)**, or **Ask Octopus** AI questions with page-level citations across 22 declassified archives (1,253,482 documents including CIA CREST, JFK, RFK, MLK, Pentagon PURSUE UAP, Project Blue Book, Zodiac, and D.B. Cooper)? Visit **[The Octopus Files](https://theoctopusfiles.com/)** — alpha access is free by request.

## Files

| File | Description |
| --- | --- |
| `records.csv` | Full UTF-8 CSV dataset with metadata and full cleaned OCR `text` column. |
| `records.jsonl` | Identical records in newline-delimited JSON. |
| `source-pages.csv` | Page-level provenance mapping each record page to the exact official PDF page. |
| `CITATION.cff` | Citation metadata. |
| `LICENSE` | CC BY 4.0 for the curated segmentation, titles, and cleaned OCR dataset. Underlying U.S. federal government works are public domain (17 U.S.C. § 105). |
| `SHA256SUMS.txt` | SHA-256 checksums for all release files. |

## Provenance & OCR notes

- **Source:** Built from Library and Archives Canada completed Access to Information files `A-2024-05959_04.pdf` (Part 1, 1952–1953, 314 pages, 99 records) and `A-2024-05959_06.pdf` (Part 2, 1953–1969, 171 pages, 40 records), downloaded October 16, 2026.
- **Text notes:** Every record includes cleaned OCR text plus document dates, event dates, exact source PDF page spans, and direct Library and Archives Canada PDF URLs.

## Quickstart (Python / Hugging Face `datasets`)

```python
from datasets import load_dataset

ds = load_dataset("jdbillio/canada-project-second-storey-ufo-index", split="train")
print(ds[0]["title"])
print(ds[0]["text"][:500])
```

## Publisher

Prepared by **Decoder Ring Labs, LLC** for **[The Octopus Files](https://theoctopusfiles.com/)**. Public records only. Contact: `admin@theoctopusfiles.com`.
