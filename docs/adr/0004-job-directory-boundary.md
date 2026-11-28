# ADR 0004: The job directory is the stage and persistence boundary

**Status:** Proposed
**Date:** 2026-11-29
**Serves:** FR-09, NFR-02, NFR-05
**Designs:** [docs/architecture/system.md](../architecture/system.md)

## Context

A job must leave `manifest.json`, `score.json`, `issues.json`, `overlays/` and optional stage artifacts, with distinct exit states and without overwriting the original input [K:file:docs/knowledge/OMR_Feasibility_and_Technical_Specification_Go_v0.2.md#o12]. FR-09 requires inspectable stage artifacts in diagnostic mode [K:…#o12]. Reproducibility is compared by canonical hash, with timestamps and telemetry kept outside that digest [K:…#o9]. The proof of concept excludes a database [K:…#o2].

## Decision

The pipeline writes one job directory per run on local disk. `manifest.json` holds the engine version, the configuration digest, the input digest and the artifact list. `score.json` holds ScoreIR. `issues.json` holds the issue set. `overlays/` holds source-region images. Stage artifacts are opt-in, deletable, and named by stage and ordinal.

The directory is the unit that later `omr validate` and `omr export` read. Canonical hashing excludes timestamps, telemetry and artifact paths, so repeated identical runs hash identically.

## Alternatives rejected

- **An embedded database for artifacts.** It adds a store to own, migrate and back up, for data that is read once by the next command. No requirement asks for queries, and it would put a non-MIT dependency class into the distributed core for no gain (NFR-04) [K:…#o17].
- **In-memory only, with logs as the only trace.** FR-09 and the review stage both need the evidence after the run, and a person must be able to inspect it.
- **One consolidated JSON file.** Overlays are images. Mixing binaries into a JSON container would need an encoding that the specification does not ask for.

## Consequences

- The directory layout is a public contract. A layout change needs a `schema_version` bump and a reader that accepts the earlier version.
- Artifact writing is opt-in, so a normal run stays inside the memory and time budgets (QA-2).
- Deletion of artifacts is a supported operation, which satisfies the local-privacy requirement (NFR-05).
- Stage artifacts give the benchmark harness its inputs without a second recognition run.
