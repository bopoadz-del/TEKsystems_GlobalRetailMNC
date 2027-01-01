# retail_core_open_v1

Open retail content pack for RetailOps.

| Field | Value |
|-------|--------|
| `release_id` | `retail_core_open_v1` |
| `rag_pack_id` | `retail_core_rag` |
| `collection_id` | `prebuilt_retail_core` |

## Layers

- **Platform-prebuilt:** FDA / OSHA / FTC text + controlled analytical summaries (tenant `platform`, project `prj_prebuilt_retail_core`)
- **Structured public eval:** FreshRetailNet pilot subset + UCI transactions (`retail_*` tables)
- **Tenant/project:** generic Australia / Global fixtures (no brand names)

## Load

```bash
cd backend
# RETAILOPS_EMBED_BACKEND defaults to fastembed (real ONNX BGE-small vectors);
# set to hash only for deterministic, no-ML-deps unit tests.
# Offline / CI
PYTHONPATH=. python -m app.retailops.packs.load_retail_core_open_v1 --profile mini
# Full: FDA/FTC seed files, HTTPS download of OSHA, FreshRetailNet parquet and UCI zip, then embed
PYTHONPATH=. python -m app.retailops.packs.load_retail_core_open_v1 --profile full --force-text
```

Inspect: `GET /v1/packs/retail_core_open_v1`

Raw transaction/sales rows are **never** embedded. Only controlled summaries enter pgvector.

The FDA Food Code is read from the committed files in `seeds/` in every profile, and the full profile also reads the FTC text from there. With `--profile full`, OSHA text and the two sales datasets are downloaded; FDA and FTC are downloaded only if their seed files are missing. With `--profile mini`, FTC and OSHA text come from short samples in `fixtures_min/text/` and nothing is downloaded.
