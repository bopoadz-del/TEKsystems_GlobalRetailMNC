# Official-source seeds

Committed copies of official source text. With `--profile full` the
loader reads these files first and downloads the same sources only if the
files are missing.

| File | Provenance |
|------|------------|
| `fda_food_code_2022.pdf` | FDA Food Code 2022 PDF (`media/164194`), acquired via Internet Archive Wayback `if_` mirror of the official FDA media URL when direct `fda.gov` returned abuse-detection HTML. SHA-256 recorded at ingest time. |
| `fda_food_code_2022.pages.jsonl` | Page-extracted text from the same PDF (NUL-stripped) for memory-safe streaming ingest on starter jobs. One JSON object per page: `{"page":N,"text":"..."}`. |
| `ftc_advertising_faqs.txt` | Cleaned main-content text extracted from the official FTC Advertising FAQs HTML page (nav/chrome removed, capped). |

FDA ingest reads the pages JSONL made from the official PDF, in every profile. OSHA text has no seed here; the full profile downloads it.
