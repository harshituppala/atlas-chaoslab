# Security notes

ATLAS is a document review application with a restricted public lab and a separate private workbench. The controls below describe implemented boundaries, not a security certification.

## Data and access

The public lab accepts seeded fictional records rather than arbitrary uploads. Private document intake uses immutable source snapshots and exact source locations. Tenant checks and scoped database access protect review, job and audit operations. Managed mode validates a configured token profile and resolves workspace membership on the server. Local bearer mode is intended for private development.

## Jobs and review writes

Worker leases fence stale attempts. Result publication is transactional. Review updates require the expected version, and the review and audit insert commit together. Cancellation, retry and recovery scenarios are exercised by focused tests and saved reports.

## Untrusted inputs

Document parsing and trusted adapter execution use bounded child processes. Dataset and observation loaders validate schema, byte limits and source identity. Retrieved text is evidence, not authority to change execution policy. Citation validation does not prove that the cited statement supports the proposed answer.

## Model calls

Provider calls are optional. The public lab uses an offline baseline. The private model path validates structured outputs, records usage reservations and avoids automatic retries after ambiguous paid failures. Model mistakes and hostile evidence failures remain in the evaluation reports.

## Remaining limits

The process boundary is not a sandbox for arbitrary hostile code. The free public deployment has temporary storage and process local session state. Production identity provisioning, durable hosted storage, multi instance session management, production monitoring and representative domain validation are not established. Scanned document OCR is outside the current implementation.

## Verification

The [architecture](architecture.md), [deployment guide](deployment.md), [design decisions](design-decisions.md) and [ContractNLI evaluation](contractnli-evaluation.md) provide implementation and measurement details. Historical reports identify their own revisions. Reproduce the relevant checks before making claims about a new release.
