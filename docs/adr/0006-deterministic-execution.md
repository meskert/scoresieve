# ADR 0006: Deterministic execution with bounded pools and stable merge order

**Status:** Proposed
**Date:** 2026-11-29
**Serves:** NFR-02, NFR-03, NFR-08
**Designs:** [docs/architecture/system.md](../architecture/system.md)

## Context

NFR-02 requires identical canonical outputs for repeated identical runs [K:file:docs/knowledge/OMR_Feasibility_and_Technical_Specification_Go_v0.2.md#o12]. NFR-08 bounds concurrent native and Go resource use. NFR-03 bounds CPU, memory, input size and processing time: 25 megapixels, 60 s P95 and 1 GB peak, with a 5 s median target and under 256 MiB RSS [K:…#o12, #o13]. The specification forbids letting map iteration, goroutine scheduling or completion order determine the output, and requires bounded worker pools, reading-order musical state, stable source-coordinate and candidate-ID ordering for merges, and seeds for any unavoidable randomized geometry [K:…#o12].

## Decision

Parallelism is allowed only over independent pages and over staff-level detection. A worker pool with a configured bound does that work. Merge order is source coordinates first, then candidate ID. Cross-measure musical state is resolved in reading order, never in completion order. Floating-point comparisons are controlled at decision boundaries. Any randomized procedure is seeded from configuration and recorded in the configuration digest. Native thread counts and `GOMAXPROCS` are pinned in reproducibility mode.

## Alternatives rejected

- **One goroutine per symbol.** It maximizes throughput on paper, but it breaks the RSS budget, oversubscribes native threads and removes any stable ordering (NFR-08).
- **Strictly sequential execution.** It is trivially deterministic but puts the 60 s P95 page budget at risk on multi-system pages, and forgoes the staff-level parallelism the specification permits.
- **Merging by completion order, then sorting at the end.** Sorting after the fact hides order dependence in intermediate decisions such as accidental context, which is stateful across a measure.
- **Relying on floating-point determinism across platforms.** Byte identity is not promised across architectures; semantic equivalence is tested separately [K:…#o12].

## Consequences

- Determinism is defined only inside a pinned runtime, architecture, algorithm version and configuration. The `manifest.json` records all four.
- The five-run canonical-hash test (QA-1) becomes a release gate and a regression test.
- Bounded pools make the memory budget testable and repeatable, and repeated-job tests can look for native leaks.
- Some work cannot be parallelized: interpretation and validation run in reading order.
