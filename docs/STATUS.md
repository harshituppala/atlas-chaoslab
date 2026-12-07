# Project status

ATLAS provides a working document review workflow. The restricted hosted lab is available at https://atlas-review-lab.onrender.com. The private local workbench adds document uploads, audit history, database backed jobs and optional provider inference.

CHAOSLAB provides independent scoring, saved observation replay and regression comparison. It includes synthetic fixtures and a frozen ContractNLI test run on 123 contracts and 2,091 claims. The benchmark result is 77.5% label accuracy and 49.4% correct label with the exact evidence set. Complete evidence alone was selected for 398 of 1,188 evidence bearing claims, or 33.5%.

The [evaluation report](contractnli-evaluation.md) retains the protocol and failure analysis. The [architecture](architecture.md) explains application boundaries. The [security notes](threat-model.md) describe implemented controls and remaining limits.

Real user adoption, general production accuracy, durable hosted workbench storage and an independently replicated benchmark are not claimed. Historical reports remain available under reports with their original source and dataset provenance. A prior report does not establish that the latest commit has passed CI.
