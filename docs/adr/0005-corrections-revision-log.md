# ADR 0005: Corrections are a revision log over immutable detection evidence

**Status:** Proposed
**Date:** 2026-11-29
**Serves:** FR-07, NFR-06
**Designs:** [docs/architecture/system.md](../architecture/system.md)

## Context

The review workflow lets a person correct pitch, duration, rest, onset, accidental, clef, meter and measure boundaries [K:file:docs/knowledge/OMR_Feasibility_and_Technical_Specification_Go_v0.2.md#o9]. FR-07 requires corrections with provenance. NFR-06 requires no silent completion of missing music, and the risk register names false confidence in rule validity as a high risk [K:…#o17]. The specification also requires that original detection evidence is not changed by an edit [K:…#o9].

## Decision

`internal/review` appends `Correction` records. A record names the event or issue, the previous value, the new value, a revision number and a reason. The base ScoreIR from interpretation is immutable. `validate` runs again over the composed result, and export composes base plus corrections in canonical order.

Candidate records, `source_refs` and overlays are never rewritten by a correction.

## Alternatives rejected

- **Editing events in place.** It destroys the difference between what the engine detected and what a person decided, which is exactly the evidence needed to measure silent errors and to reproduce a run (NFR-02).
- **Re-running recognition after a correction.** It costs a full pipeline run per edit, may produce different candidates, and can discard the person's work.
- **Storing only the final score, without a log.** FR-07 requires provenance, and a merge would be unable to audit how a page was corrected.

## Consequences

- Export is a function of the base ScoreIR, the correction log and the export options. The same triple produces the same bytes.
- The correction log is small and diffable, so it fits the job-directory record (ADR 0004).
- Validation must be re-runnable and side-effect free on the composed score.
- A later model-assisted `CandidateProvider` may propose alternatives but cannot overwrite a confirmed correction [K:…#o16].
