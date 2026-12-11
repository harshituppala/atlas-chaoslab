# ATLAS and CHAOSLAB

[![CI](https://github.com/harshituppala/atlas-chaoslab/actions/workflows/ci.yaml/badge.svg)](https://github.com/harshituppala/atlas-chaoslab/actions/workflows/ci.yaml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Two tools for checking AI answers against evidence. ATLAS helps a reviewer decide whether a supplier's documents actually meet each requirement. CHAOSLAB tests whether an AI's answer is backed by the right evidence, and keeps score.

A request for proposal asks for recovery within four hours. The supplier's document promises eight. Finding the related paragraph is easy. Deciding whether it meets the requirement, and showing why, is the hard part, and it's the part language models get confidently wrong.

This repository has two packages:

- **[ATLAS](src/atlas/README.md)** is a review app. It puts a requirement, the source passage and a reviewer's decision side by side. FastAPI, React, PostgreSQL with pgvector, and an optional Amazon Bedrock path.
- **[CHAOSLAB](src/chaoslab/README.md)** is an evaluation harness. It scores a model's label and its cited evidence separately, keeps every failure, and can compare saved runs without calling the model again. It installs on its own, with no third-party runtime dependencies.

[Try the ATLAS demo](https://atlas-review-lab.onrender.com) or [read the evaluation report](docs/contractnli-evaluation.md).

## The main result

I ran Claude Haiku 4.5 on the ContractNLI benchmark: NDA clauses, each claim labelled entailed, contradicted or not mentioned, with the evidence spans that support it. The model, prompt and scoring were frozen before the test split was opened.

| Split | Contracts | Claims | Label correct | Label and exact evidence |
| --- | ---: | ---: | ---: | ---: |
| Development | 61 | 1,037 | 77.4% | 48.7% |
| Frozen test | 123 | 2,091 | 77.5% | 49.4% |

About a third of the "correct" answers cite the wrong evidence or miss some of it. Contradictions were the weakest category: 90 of 220 were labelled correctly, and 49 were labelled as the opposite. A single accuracy number hides all of that, which is why CHAOSLAB reports the two scores separately.

This is one model on one NDA corpus. It says nothing about RFP accuracy or unseen private documents.

```mermaid
flowchart LR
    Doc["PDF / DOCX / text"] --> API["FastAPI\nauth, validation, leases"]
    API --> PG[("PostgreSQL + pgvector\nleased jobs, versioned reviews")]
    PG --> Worker["Worker\nBM25 + vector retrieval"]
    Worker -->|optional| Bedrock["Amazon Bedrock\nor offline baseline"]
    Bedrock --> PG
    PG --> UI["React review workbench"]
    PG --> Chaos["CHAOSLAB\nsaved-run scoring and diffs"]
```

## Running ATLAS locally

Needs Python 3.12+, Node 24 and pnpm. The local mode needs no AWS account, Docker or model credentials.

```sh
python3.12 -m venv .runtime
.runtime/bin/python -m pip install -r requirements.lock
pnpm --dir apps/web install --frozen-lockfile
pnpm --dir apps/web build
make local
```

Open http://127.0.0.1:8000 and paste the workspace token from `var/local-workbench/credentials.json`. Uploads, reviews and audit history persist locally. [docs/deployment.md](docs/deployment.md) covers running the API, worker and migrations against a separate PostgreSQL.

## Running CHAOSLAB

```sh
PYTHONPATH=src .runtime/bin/python -m chaoslab --output var/evaluation.json
PYTHONPATH=src .runtime/bin/python -m chaoslab.recovery --output var/recovery.json
PYTHONPATH=src .runtime/bin/python -m pytest -q --basetemp=var/pytest-local
```

Two small examples run without ATLAS or any model calls: [a reading-comprehension check](examples/reading-qa/README.md) and [a four-answer regression comparison](examples/review-regression/README.md) covering a correct answer, a wrong decision, a broken citation and a missing attempt.

## Notes

- **The public demo** uses fictional documents and the offline extractive baseline. It has no uploads and no model calls, and sessions reset. Uploads, saved reviews and the Bedrock path are in the local workbench.
- **Retrieval:** on ten authored paraphrase queries, keyword search alone (BM25) put the right excerpt in the top three for 7 of 10. Adding pgvector embeddings, merged with reciprocal rank fusion, found all ten. Embeddings alone also found all ten; the fusion keeps exact-term matches in play for queries where precise wording matters. Ten queries is only a smoke test: [report](reports/retrieval.json).
- **Why one repository?** The packages share fixtures and CI, so every change to ATLAS is regression-tested by CHAOSLAB in the same commit.
- **More detail:** [architecture](docs/architecture.md), [threat model](docs/threat-model.md), [design decisions](docs/design-decisions.md).
