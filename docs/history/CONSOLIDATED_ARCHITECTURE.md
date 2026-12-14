# Public AI Builder distribution
**Architecture reconciliation — 2026-12-13.** Target design, not a production audit. Historical references are not competing product requirements. Current owner decisions and framework v1.1 govern.

Public v0.1.0-preview lineage, independent local Windows software authoring, installer and checksums, optional provider interfaces. Preserve existing MIT source terms and reviewed public features. Private source, installer mismatch work and unpublished features remain in private repo. AOC supervision and Deploy release integration optional; not mandatory Cortex dependency.

## Recovered architecture (Mermaid reconstruction)
```mermaid
flowchart TD
 A[Independent developer] --> B[Public AI Builder preview]
 B --> C[Local model and project workbench]
 C --> D[Reviewed authoring and tests]
 D --> E[Public release checksums]
 E --> F[Verified distribution]
 D --> G[Optional Deploy adapter]
```

## Historical register references
- P015 — AI Builder (historical status: PARTIALLY WORKING)

These are scoped summaries and reconstructed diagrams, not a complete verbatim chat export. Retain original documents and existing repo architecture, test evidence, source, branches and licenses. Recover unavailable files in authorized private staging; never infer a source migration or current runtime readiness from this record. No production writes or paid resources. Product-owned data and independent operation take priority; use versioned authenticated adapters.
