# ADR 0002: ScoreIR is the canonical model, MusicXML is export-only

**Status:** Proposed
**Date:** 2026-11-29
**Serves:** FR-05, FR-08, NFR-02
**Designs:** [docs/architecture/system.md](../architecture/system.md)

## Context

The specification requires a versioned intermediate representation that is independent of MusicXML and Guitar Pro, and that represents uncertainty without inventing a note value [K:file:docs/knowledge/OMR_Feasibility_and_Technical_Specification_Go_v0.2.md#o9]. It requires modules to exchange typed, serializable data [K:…#o3]. It requires that source evidence is not discarded when semantic events are created [K:…#o3]. MusicXML is the interchange format for two target applications, and schema validity is checked separately from musical validity [K:…#o10].

## Decision

`score/` owns the ScoreIR types: document, page and staff, score and part, measure, event, pitch, candidate, issue and correction. Every component exchanges ScoreIR values or its own stage artifact types. Rational timing uses normalized integer numerator and denominator pairs, checked for overflow and zero denominators.

MusicXML is produced only by `internal/export/musicxml`. No component reads or writes MusicXML as a working format, and no component parses a target application's file.

## Alternatives rejected

- **MusicXML as the internal model.** It has no place for candidates, issues, corrections or unresolved regions, so uncertainty would be forced into invented values. It also ties the internal model to the importer limits of two applications, and its `divisions` integer scheme is not the checked rational arithmetic the specification requires [K:…#o9, #o10].
- **Shared mutable structs passed between stages.** Parallel stage work would mutate one structure, which destroys reproducibility (NFR-02) and prevents stage artifacts from being inspectable (FR-09) [K:…#o12].
- **A generic schema-first model generated from a format.** It imports the format's constraints into the semantics, and no requirement asks for code generation.

## Consequences

- `score/` must import no I/O, no vision backend and no exporter. This keeps the model reusable across backends.
- `schema_version` is a release-level commitment. A change to ScoreIR needs a version bump and a migration or a documented incompatibility.
- Export composes the base ScoreIR with the correction log (ADR 0005), so export is not a pure function of `score.json` alone.
- Golden ScoreIR fixtures become the primary regression evidence for interpretation (G2).
