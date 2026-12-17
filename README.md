# AWS Data Engineering Starter — Student workspace

**Español** | English

This is your workspace to build your first local Data Lake with emulated AWS:
Mercado Andino.

- **Working path:** `/workspaces/student-aws-data-engineering-starter`
- **Reference content:** private. TUTOR reads it and guides you; you do not
  need to clone or copy it.

## What this repository contains

- `data/incoming/`: 240 original CSV files from 8 stores over 30 days.
- `data/resend/`: 10 resent files to test deduplication.
- `data/invalid/`: 5 invalid files to test rejection rules.
- `data/fixtures/`: minimal dataset with 3 unique orders and 37.00 PEN.
- `README.md` and `README.es.md`: this guide.

You build the pipeline code, `compose.yaml`, tests and configuration yourself
during the project with TUTOR and the Developer Docs. The reference
implementation is not distributed here.

## How to start

1. Open the project in TUTOR.
2. Read the first theory section and the Mercado Andino case.
3. Follow the phases in order: local environment, data exploration, raw,
   curated, report and verification.

## Dataset

| Source | Path | Content |
|---|---|---|
| Original orders | `data/incoming/` | 50,000 orders in 240 files |
| Resends | `data/resend/` | 10 duplicate files |
| Invalid files | `data/invalid/` | 5 files with errors |
| Fixtures | `data/fixtures/` | 3 unique orders, 37.00 PEN |

The data is synthetic, deterministic and must not be edited by hand. The
business key is `store_id + order_id`.

## After the Starter

This free project is a first step. The paid continuation is the advanced Data
Engineering project and the Data Engineering roadmap, where you work with
incremental processing, failure recovery, orchestration, observability and
real AWS deployment.
