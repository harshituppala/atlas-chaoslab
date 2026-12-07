# Design decisions

## Durable jobs

PostgreSQL leases identify the current worker attempt. Publication checks ownership before committing the result, initial review and audit event together. This prevents an expired worker from publishing over a replacement attempt. Version checks on review writes reject stale edits without appending a misleading audit event.

## Evidence before explanation

Source identity and semantic correctness are separate checks. An excerpt can come from the correct document and still fail to support a requirement. The interface keeps the original source available, while the evaluator scores labels and evidence independently.

## A small public surface

The hosted lab has seeded fictional records, an offline baseline and temporary session state. The private workbench supports document intake and optional provider inference. Those profiles have different trust boundaries and are not presented as interchangeable deployments.

## Independent scoring and replay

Adapters receive inputs without reference labels. Saved observations can be scored again without another provider request. Missing outputs remain in the denominator. Comparisons require matching dataset and scorer identities. The [ContractNLI report](contractnli-evaluation.md) records the frozen protocol and retained failures.

## Bounded input and execution

Archive readers pin a dataset checksum and member name, enforce byte budgets and reject ambiguous JSON. File type checks avoid reading special files or following unexpected links. A second checksum detects changes during the read. These controls support reproducible local benchmark inputs; they are not a claim of general hostile code isolation. Removing them offers little simplification while weakening existing tests and the dataset identity contract.

Trusted adapter processes run with deadlines and bounded outputs. This is a process boundary, not an arbitrary code sandbox. The [security notes](threat-model.md) summarize the remaining assumptions.

## Explicit operational limits

The public lab has bounded activity and capacity. It returns a retry delay when busy; it does not silently retry writes. Saved examples remain inspectable without starting an analysis. Session state can disappear after expiry or restart. No production availability or real user adoption is claimed.

## Keep evidence scoped

Saved reports describe the source revision and environment they exercised. They are historical evidence, not a guarantee that a later branch has passed CI. The repository keeps those records so failures and prior results remain inspectable.
