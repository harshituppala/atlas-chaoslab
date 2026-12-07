# ATLAS and CHAOSLAB

[![CI](https://github.com/harshituppala/atlas-chaoslab/actions/workflows/ci.yaml/badge.svg)](https://github.com/harshituppala/atlas-chaoslab/actions/workflows/ci.yaml)
![Python 3.12+](https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi&logoColor=white)
![React + TypeScript](https://img.shields.io/badge/React-TypeScript-61DAFB?logo=react&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-pgvector-336791?logo=postgresql&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

A request for proposal (RFP) asks for recovery within four hours. The supplier's capability register promises eight. Finding the related paragraph is easy; deciding whether it meets the requirement and proving why is a different problem.

- **[ATLAS](src/atlas/README.md)** brings the requirement, source passage, and human review decision into one complete workspace (`Python`, `FastAPI`, `React`, `TypeScript`, `PostgreSQL`, `LangGraph`, optional `Amazon Bedrock`). It runs leased PostgreSQL jobs, transactional result publication, and version checked review updates to handle retries and concurrent edits safely.
- **[CHAOSLAB](src/chaoslab/README.md)** independently evaluates and regression tests those workflows (`Python`, `pytest`). It scores extraction labels, evidence relations, citation spans, and missing predictions across saved runs and ships as a standalone evaluator usable without ATLAS.

**[Try ATLAS Live](https://atlas-review-lab.onrender.com)** · **[Inspect Recorded Failures](https://atlas-review-lab.onrender.com/?view=evaluation)** · **[Read the Case Study](docs/case-study.md)** · **[Reviewer Guide](docs/reviewer-guide.md)**

---

## Architecture Overview

```mermaid
flowchart LR
    Doc["PDF / DOCX / Text Input"] --> API["FastAPI Service\n(Auth, Validation, Leases)"]
    API --> PG[("PostgreSQL + pgvector\nLeased Jobs & Versioned Reviews")]
    PG --> Worker["Background Worker\nBM25 + pgvector Hybrid Retrieval\n(Reciprocal-Rank Fusion)"]
    Worker -->|"Optional Model Path"| Bedrock["Amazon Bedrock / LangGraph\n(or Offline Extractive Baseline)"]
    Bedrock --> PG
    PG --> UI["React + TypeScript Workbench\nSide-by-Side Excerpts & Decisions"]
    PG --> Chaos["CHAOSLAB Evaluator\nSaved-Run Diffs & Failure Reports"]
```

## Measured evaluation

| Benchmark / Check | Scope | Result | Notes |
| --- | --- | --- | --- |
| **Hybrid Retrieval (Dev Eval)** | 10 authored development queries | **Recall@3: 0.70 → 1.00** | BM25 + `pgvector` with reciprocal-rank fusion (small dev check, not a prod benchmark) |
| **ContractNLI Dev Cohort** | 61 contracts, 1,037 claims (Claude Haiku 4.5) | **77.4%** label / **48.7%** joint exact-evidence | [Full report](docs/contractnli-evaluation.md); contradiction failures preserved |
| **ContractNLI Frozen Test** | 123 contracts, 2,091 claims | **77.5%** label / **49.4%** joint exact-evidence | [Frozen test result](docs/contractnli-evaluation.md#frozen-test-result--october-26) (NDA benchmark, not end-to-end RFP accuracy) |
| **Automated CI** | Backend API, PostgreSQL, Browser UI | **Revision scoped checks** | [CI workflow](.github/workflows/ci.yaml), [architecture](docs/architecture.md), [threat model](docs/threat-model.md) |

---

## Run ATLAS Locally

Requires Python 3.12+, Node 24, and pnpm 11.25.0. The baseline local mode needs no AWS account, Docker or model credentials:

```sh
python3.12 -m venv .runtime
.runtime/bin/python -m pip install -r requirements.lock
pnpm --dir apps/web install --frozen-lockfile
pnpm --dir apps/web build
make local
```

Open `http://127.0.0.1:8000` and copy the workspace token from `var/local-workbench/credentials.json` into **Workspace token** (keep that file off camera). Uploaded originals, reviews, and audit history persist locally. See the [operator guide](docs/deployment.md) for PostgreSQL and separate API, worker, and migration roles.

## Run CHAOSLAB

With the project environment installed:

```sh
PYTHONPATH=src .runtime/bin/python -m chaoslab --output var/evaluation.json
PYTHONPATH=src .runtime/bin/python -m chaoslab.recovery --output var/recovery.json
PYTHONPATH=src .runtime/bin/python -m pytest -q --basetemp=var/pytest-local
```

- **Standalone reading-comprehension example:** [examples/reading-qa/README.md](examples/reading-qa/README.md) (SQuAD-style source-span checks without ATLAS or live model calls).
- **Minimal fixture comparison:** [examples/review-regression/README.md](examples/review-regression/README.md) (compares four fixtures: correct, wrong decision, broken citation, and missing attempt).

---

## Public Demo Scope & Tradeoffs

- **Public ATLAS Lab (`atlas-review-lab.onrender.com`):** Runs a restricted public profile with fictional sample documents and an offline extractive baseline (no file uploads or model credentials; session state resets on expiry/restart).
- **Private Local Workbench:** Adds PDF/DOCX uploads, saved reviews, job history, audit events, optional Amazon Bedrock assessment, and locally verified Cognito sign-in.
- **Why one repository?** ATLAS and CHAOSLAB are separate Python packages sharing fixtures and CI so application changes are regression-tested in the same commit. CHAOSLAB also builds as a dependency-free wheel.

[Architecture](docs/architecture.md) · [Security Assumptions](docs/threat-model.md) · [Verification History](docs/STATUS.md)
