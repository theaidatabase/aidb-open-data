---
license: cc-by-4.0
pretty_name: "AIDb: The AI Database"
language:
- en
size_categories:
- 10K<n<100K
tags:
- ai-models
- llm
- model-catalog
- model-lifecycle
- tabular
configs:
- config_name: default
  data_files:
  - split: train
    path: data/aidb-models.jsonl
---

# AIDb: The AI Database (open-data mirror)

A source-backed directory of 11,379 AI models, products and platforms from 2,312 makers, from 1950 to 2026, including retired systems. Each record gives the maker, status (including Deprecated and Retired), release date, capabilities, licence, pricing, deployment, a plain-language bottom line and the date AIDb last checked it against the maker's own pages.

This is a mirror of the public dataset at [TheAIDatabase.com](https://theaidatabase.com). Release `v2026.12.25a`, generated 2026-12-25.

## Files

| File | What it is |
|---|---|
| `data/aidb-models.json` | All records, one JSON array |
| `data/aidb-models.jsonl` | All records, one JSON object per line |
| `data/aidb-models.csv` | All records as CSV; `capabilities` joined with `;`, nulls empty |
| `schema.json` | JSON Schema for one record |
| `CITATION.cff` | How to cite AIDb |

## Contents

- Entry kinds: 11,003 AI model, 334 AI product, 42 Platform
- Status: 10,939 Released, 272 Retired, 64 Deprecated, 63 Preview, 33 Restricted Preview, 8 Early Access

## Fields

| Field | Type | Meaning |
|---|---|---|
| `id` | string | Stable AIDb id; the model page is https://theaidatabase.com/m/{id}.html |
| `name` | string | Name as the maker writes it |
| `status` | string | Released, Preview, Restricted Preview, Early Access, Deprecated (maker announced retirement; still works) or Retired (shut down, withdrawn or no longer maintained) |
| `vendor` | string | The maker |
| `type` | string | AIDb category (LLM, Multimodal LLM, Image Generation and others) |
| `entry_kind` | string | AI model, AI product or Platform |
| `jurisdiction` | string|null | Where the maker is based |
| `release_year` | integer | Release year |
| `release_date` | string|null | Release date as the maker published it (YYYY-MM-DD); null when no maker page gives one |
| `context_window` | integer|null | Context window in tokens as the maker documents it |
| `knowledge_cutoff` | string|null | Training-data cutoff the maker states (YYYY, YYYY-MM or YYYY-MM-DD) |
| `ceo` | string|null | The maker's chief executive or stated leader |
| `key_staffers` | string|null | Named leadership as published by the maker |
| `description` | string | What the maker documents the model does, with the maker's own figures (up to 500 characters) |
| `capabilities` | array of strings | Any of: app, image_generation, video_generation, audio_generation, music_generation, voice_chat, dictation, pdf_generation, spreadsheet_generation |
| `open_source` | boolean | True when weights or code are released (fully or partly) |
| `open_source_detail` | string | Yes, Partial (part open, or a research-only licence) or No; empty when unchecked |
| `license` | string|null | Licence of the model or product (SPDX id, the maker's own licence name, or Proprietary) |
| `free_tier` | boolean | True when the maker offers free use |
| `free_tier_detail` | string|null | Yes, Yes (limited), No, Unknown or N/A (research or internal model) |
| `stock_status` | string|null | Listed share status with ticker, or private status |
| `subscription_cost` | string|null | Current pricing in the maker's own units, as of last_verified |
| `deployment` | string | Cloud, self-hosted or on-device, and where |
| `x_handle` | string|null | The maker's X account |
| `aidb_rating` | integer | AIDb's editorial rating 1-10: Capability 50%, Currency 20%, Access 15%, Significance 15%, rounded half-up |
| `score_basis` | string | The four component scores behind the rating |
| `data_completeness` | number | Share of the row filled from sources (0-1) |
| `last_verified` | string | Date AIDb last checked the row against the maker's pages (YYYY-MM-DD) |
| `primary_source` | string | The maker page the row rests on |
| `vendor_founded` | integer|null | Year the maker was founded, from its own pages |
| `bottom_line` | string | AIDb's one-line summary, written only from the facts in the row (up to 170 characters) |

## How the data is made

Current facts come from maker announcements, documentation, model cards and retirement notices. Historical facts come from the original paper plus an independent check. When a fact can't be confirmed from a source, the field is left empty (or a release date is given as a year only). Every record links its primary source, and `last_verified` says when it was last checked. The full method is at https://theaidatabase.com/methodology.html.

Ratings (`aidb_rating`, `score_basis`) and `bottom_line` are AIDb's editorial judgments, not measurements.

## License

The dataset is released under the [Creative Commons Attribution 4.0 International license (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may share and adapt it, including commercially, as long as you credit **TheAIDatabase.com (AIDb)**, link to the license and say if you made changes.

Suggested credit: "Data: AIDb, The AI Database (TheAIDatabase.com), CC BY 4.0."

## Credits

Discovery data credit: Epoch AI, "Data on AI models", published online at epoch.ai, used under the Creative Commons Attribution 4.0 (CC BY 4.0) license. AIDb uses Epoch's list to find models worth adding; the facts in each record are taken from the makers' own sources.

## Citation

See `CITATION.cff`, or:

> AIDb: The AI Database. TheAIDatabase.com, 2026. Release v2026.12.25a. https://theaidatabase.com

## Updates

The live site and its MCP server (https://aidb-mcp.theaidatabase.workers.dev/mcp) are updated more often than this mirror. The changelog is at https://theaidatabase.com/changelog.html.
