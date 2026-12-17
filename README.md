# AWS Data Engineering Starter — Experiment with S3 locally

**Español** | English

This is your workspace to experiment with AWS locally for data engineering.
You start with a local Amazon S3 lab using Floci, without an AWS account, and
from phase 4 you apply it to a small case: Mercado Andino.

- **Working path:** `/workspaces/student-aws-data-engineering-starter`
- **Reference content:** private. TUTOR reads it and guides you; you do not
  need to clone or copy it.

## What this repository contains

- `data/incoming/`: 240 original CSV files from 8 stores over 30 days.
- `data/resend/`: 10 resent files to test deduplication.
- `data/invalid/`: 5 invalid files to test rejection rules.
- `data/fixtures/`: minimal practice dataset with 3 unique orders and 37.00 PEN,
  plus a resend, invalid rows and an invalid header file.
- `README.md` and `README.es.md`: this guide.

You build the local S3 lab, the pipeline code, `compose.yaml`, tests and
configuration yourself during the project with TUTOR and the Developer Docs.
The reference implementation is not distributed here.

## What you will learn

The main goal is to experiment with Amazon S3 locally without an AWS account or
AWS charges, and to understand what still needs validation in the cloud:

1. how an S3 client finds a bucket and an object through a local endpoint;
2. how to start Floci with Docker Compose and create a bucket;
3. how to store, list and recover an object, including after restarting the
   emulator;
4. how to use that lab for a small data flow: raw CSV, validation, Parquet and
   SQL with DuckDB;
5. what to validate in AWS about IAM permissions, durability, performance and
   costs.

## How to start

1. Open the project in TUTOR.
2. Read the first theory section: AWS local, the emulator, and why the project
   uses Floci instead of AWS Emulator.
3. Follow the phases in order: local S3 fundamentals, environment, object
   operations, raw, curated, report and comparison with AWS. The Mercado
   Andino case starts in phase 4.

## Dataset

| Source | Path | Content |
|---|---|---|
| Original orders | `data/incoming/` | 50,000 orders in 240 files |
| Resends | `data/resend/` | 10 duplicate files |
| Invalid files | `data/invalid/` | 5 files with errors |
| Fixtures | `data/fixtures/` | 3 unique orders, 37.00 PEN |

The data is synthetic, deterministic and must not be edited by hand. The
business key is `store_id + order_id`. The 50,000-order dataset is an optional
extension; the guided practice uses the minimal fixtures.

## After the Starter

This free project is a first step. The paid continuation is in preparation:
the advanced Data Engineering project and the Data Engineering roadmap. It will
start from a real AWS account with defined permissions and budget, then work
with incremental processing, failure recovery, orchestration, observability and
real AWS deployment. Subscription and any infrastructure charges are separate.
