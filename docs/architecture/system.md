# scoresieve system design

**Status:** Proposed. The merge of branch `design/system-architecture` is the approval.
**Requirements baseline:** [`docs/knowledge/OMR_Feasibility_and_Technical_Specification_Go_v0.2.md`](../knowledge/OMR_Feasibility_and_Technical_Specification_Go_v0.2.md), Revision 0.2 of 2026-11-28. Its handoff section names it the initial requirements baseline.
**Mode:** One system in one repository. No service registry exists, so this design uses single-system mode. There are no `contracts/` files.

This document designs the deterministic engine, an intermediate milestone for the [V1 app](requirements.md). The build order and diagram cover the engine only. [ADR 0001](../adr/0001-single-local-process.md) proposes a host-only browser UI that calls the same engine in-process. The app's HTTP listener is outside the engine boundary. See [Gaps and open decisions](#gaps-and-open-decisions) for research that remains open.

## Goal and quality attributes

The goal is an offline, deterministic optical music recognition engine. It converts one photograph or scan of a printed page into editable MusicXML [K:file:docs/knowledge/OMR_Feasibility_and_Technical_Specification_Go_v0.2.md#o0]. The supported V1 notation profile is printed Western notation, one instrument, one five-line staff per system, one rhythmic voice, chords and simple ties [K:…#o1]. Exclusions stay excluded until a later gate [K:…#o2].

| ID | Quality attribute as a measurable scenario | Serves |
| --- | --- | --- |
| QA-1 | Five repeated runs of the same fixture under one pinned runtime, architecture, algorithm version and configuration produce the same canonical hash. | NFR-02 [K:…#o12] |
| QA-2 | One accepted page at 2480 x 3508 pixels finishes under 60 s at P95, with a 5 s median target and under 256 MiB peak RSS. Input is rejected above 25 megapixels. | NFR-03 [K:…#o12, #o13] |
| QA-3 | The packaged binary recognizes a page with the network disabled, no model weights, and no outbound socket. Input images stay on local disk. | NFR-01, NFR-05 [K:…#o12] |
| QA-4 | A page with an unresolvable symbol returns issues and a review-required state. It never returns invented pitches or durations, and never declares success. | FR-06, NFR-06 [K:…#o9, #o12] |
| QA-5 | 100 % of approved release fixtures export schema-valid MusicXML and import into both target applications. | FR-08 [K:…#o10, #o15] |
| QA-6 | Native vision handles are bounded per job and released per job. Repeated jobs show no growth in native memory. | NFR-07, NFR-08 [K:…#o5, #o12] |
| QA-7 | Every shipped dependency is MIT, BSD or Apache-2.0, with an SBOM and third-party notices in the release. | NFR-04 [K:…#o17] |

The numeric targets are proposed acceptance criteria. They are not measured results [K:…#o2].

## Container and component design

The engine is a Go library with a standalone CLI, `omr`. It needs no network listener, database, daemon, or external recognition service [K:…#o2, #o4]. The V1 app embeds the same library.

| Container | Kind | Public interface | Version discipline | Consumers |
| --- | --- | --- | --- | --- |
| `omr` | Local CLI plus Go library, one process | `omr recognize`, `omr validate`, `omr export`; typed Go operations (`Recognizer`, `Exporter`, validation and correction functions); a job directory with `manifest.json`, `score.json`, `issues.json`, `overlays/` | `score.json` carries `schema_version`; `manifest.json` carries `engine_version` and `config_digest`; the CLI reports five exit states | A person at a terminal or a shell script; Go programs that import the library; MuseScore Studio and Guitar Pro 8 consume only the exported MusicXML |

The exit states are success, review required, unsupported input, validation failure and execution failure [K:…#o12].

| Component | Go package | Single responsibility | Data it owns | Reads from |
| --- | --- | --- | --- | --- |
| score | `score/` | Canonical model types, named enums, validation methods, checked rational arithmetic | ScoreIR type definitions and `schema_version` | nothing; no I/O, no vision, no exporter |
| pipeline | `internal/pipeline` | Compose the stages, hold the config digest, carry cancellation, write stage artifacts | The job directory and its artifacts | every stage's output |
| ingest | `internal/ingest` | Decode, apply EXIF orientation, enforce size limits, digest the input | Decoded raster, orientation, `input_sha256`, decode diagnostics | image bytes and capture settings |
| vision | `internal/vision`, `internal/vision/purego`, `internal/vision/opencv` | Project-owned pixel types and the backend contract | Pixel buffers and native handle lifetime | decoded raster |
| preprocess | `internal/preprocess` | Rectify, binarize, measure quality | Rectified gray and binary rasters, invertible transforms, quality metrics | raster and orientation |
| geometry | `internal/geometry` | Find staff lines, spacing, systems and barlines | Staff curves, local spacing, system order, barline candidates | rasters and transforms |
| detect | `internal/detect` | Produce primitive candidates with source regions | Candidates, bounding boxes, match scores, detector version | rasters, geometry, template assets |
| associate | `internal/associate` | Build the relationship graph and its alternatives | Graph edges and alternative candidate sets | candidates and geometry |
| interpret | `internal/interpret` | Interpret the graph deterministically under the notation profile | ScoreIR events, unresolved regions, interpretation issues | graph, profile, score types |
| validate | `internal/validate` | Check musical and structural rules, decide export readiness | Validation issues and the readiness verdict | ScoreIR |
| review | `internal/review` | Apply corrections, keep history, trigger revalidation | The corrections revision log and overlay selections | ScoreIR, issues, user corrections |
| export | `internal/export/musicxml` | Write MusicXML and invoke schema validation | The MusicXML document and the diagnostics sidecar | validated ScoreIR and its corrections |

Ownership is package ownership. The repository is one team, so a component's owner is recorded as its package path. No component writes another component's data. A stage returns typed serializable values; it does not mutate a shared structure [K:…#o3].

Stores are not shared. The job directory is written by `pipeline` only. The MusicXML file is written by `export` only. Template assets under `assets/templates/` are read-only and owned by `detect`. Test fixtures and ground truth belong to the test harness, not to a runtime component.

The model stays independent. `score/` imports no I/O, no vision backend and no exporter, so the model outlives any backend choice [K:…#o6]. The optional future `CandidateProvider` seam sits outside `interpret`, and V1 ships no implementation of it [K:…#o16].

## Structure and data flow

```mermaid
flowchart LR
    person(["person or shell script"]) -->|"image path, profile, flags"| cli["cmd/omr"]

    subgraph proc["omr, one local process, no network, no database"]
        direction LR
        ingest["ingest"] -->|"decoded raster, orientation, sha256"| pre["preprocess"]
        pre -->|"rectified gray and binary raster, transforms"| geom["geometry"]
        geom -->|"staff curves, spacing, systems, barlines"| det["detect"]
        det -->|"candidates, bbox, match scores"| assoc["associate"]
        assoc -->|"relationship graph, alternatives"| interp["interpret"]
        interp -->|"ScoreIR events, unresolved regions, issues"| val["validate"]
        val -->|"validation issues, readiness"| rev["review"]
        rev -->|"ScoreIR plus revision log"| exp["export/musicxml"]
        score[["score: ScoreIR types"]]
        score -.->|"typed, serializable values"| interp
        score -.->|"typed, serializable values"| exp
        pipe["pipeline: config digest, cancellation, stage artifacts"]
        pipe -.->|"job directory writes"| exp
    end

    cli -->|"image bytes, RecognitionConfig"| ingest
    exp -->|"manifest.json, score.json, issues.json, overlays/"| job[("job directory")]
    job -->|"score.json"| cli
    exp -->|"score.musicxml"| mx[("MusicXML 4.0 document")]
    mx -->|"direct import"| musescore(["MuseScore Studio"])
    mx -->|"direct import"| guitar(["Guitar Pro 8"])
```

The pipeline is a straight chain of stages. Each arrow carries one typed value, so a stage can be replaced or benchmarked alone. `ingest` owns the only decode, so the 25-megapixel limit is enforced once, before any raster exists. `geometry` runs before `detect` because every detector needs staff-relative scale and rotation. `associate` and `interpret` are separate stages because the specification treats the relationship graph as the evidence and the musical reading as the claim on it [K:…#o3]. A detector error is then inspectable without re-deriving the music.

`score/` appears as one node with two dashed inputs because the model is passed as values, not owned by a stage. `validate` and `review` sit after interpretation for the same reason: rhythm-valid music can still hold a wrong pitch, so validation must be able to say "review required" and hand the case to a person [K:…#o9].

The job directory is the only durable boundary. A finished run leaves `manifest.json`, `score.json`, `issues.json` and overlays, and later `omr validate` and `omr export` read that directory rather than the image. This makes the reproducibility record a file set that a person can inspect and diff [K:…#o9, #o12]. The original image is never overwritten, and stage artifacts stay opt-in and deletable.

MuseScore Studio and Guitar Pro 8 sit outside the system. They consume the exported MusicXML only, so they are interoperability targets, not components. The specification requires a valid import in both, and records their versions with each result [K:…#o10].

The diagram leaves out the native thread pool inside a backend, the test harness and its corpus, the template assets, the future `CandidateProvider`, and the build toolchain. It also leaves out the per-package import graph. It shows the data of one recognition job, not of a batch.

## Cross-cutting principles

**Determinism is a property of a pinned configuration.** Output is reproducible within a pinned toolchain, architecture, algorithm version and configuration. Nondeterministic paths are disabled, threading is controlled, and any unavoidable randomized geometry is seeded (ADR 0006).

**No fabricated music.** Uncertainty is a first-class value. `Candidate`, `Issue` and `Correction` live in ScoreIR, and issue codes such as `UNKNOWN_SYMBOL`, `AMBIGUOUS_PITCH`, `MEASURE_DURATION_MISMATCH`, `UNSUPPORTED_VOICE` and `LOW_IMAGE_QUALITY` are part of the documented output [K:…#o9]. A measure is never completed with invented rests.

**Source evidence is permanent.** Every event keeps `source_refs` back to a region of the source image, and corrections never overwrite detection evidence (ADR 0005).

**Native resources have an owner.** OpenCV types stay inside the vision adapter, `Mat` handles are closed per job, parent buffers outlive their views, and no mutable native buffer is shared between workers [K:…#o5] (ADR 0003).

**Untrusted input, local data.** Images and XML are treated as untrusted: decompression size and temporary paths are bounded, external XML entities are disabled, and no image leaves the machine (QA-3).

**Licences gate code and assets.** MIT, BSD and Apache-2.0 only for the distributed core, with SBOM, third-party notices and an asset manifest. A candidate repository is an algorithm reference until an audit clears it [K:…#o17].

## Build order

Contracts first is not an option here: the system has no inter-service contract. The walking skeleton is therefore the first contract, and it is proven by an import fixture rather than by a schema.

1. **Plan 0 — G0 spike, no design dependency.** Pin the Go toolchain, build the minimal GoCV/OpenCV variant, compare representative image kernels against pure-Go implementations, hand-write a MusicXML fixture that both target applications import, and complete the licence and SBOM audit. Exit evidence: a backend benchmark, licence decisions and a successful import [K:…#o16].
2. **Plan 1 — walking skeleton.** `score/` version 0, `ingest`, a minimal `preprocess` and `geometry` for one straight staff, one notehead class through `detect` and `associate`, `interpret` for a single measure, `validate` for the duration rule, `export` for one measure, the CLI, the job directory and the five exit states. This is the thinnest path from image to an imported MusicXML file. Gate G1 begins here.
3. **Plan 2 — geometry and preprocessing at G1 depth.** Perspective rectification, quality rejection, multi-system segmentation, staff-preserving and staff-removal comparison, overlays and profiles.
4. **Plan 3 — detection and association at G2 depth.** Clefs, noteheads, rests, accidentals, stems, beams and flags from templates, with candidate scores and the relationship graph.
5. **Plan 4 — interpretation and validation.** The notation profile, key-signature state, accidentals, ties, pickups, chords, and the issue model with severity.
6. **Plan 5 — review and corrections.** Overlays, the correction log, revalidation and the review-required exit state.
7. **Plan 6 — export hardening.** The offline XSD validator, guitar written-to-sounding mapping, draft export, and the release import fixtures for both applications.
8. **Plan 7 — harness.** Corpus and ground truth, the matching algorithm and metrics, reproducibility hashes, benchmarks and fuzz targets [K:…#o14, #o15].

Each step after Plan 0 is one `plan-change`. Later gates, the optional extension profile and model assistance stay outside this design [K:…#o16].

## Steps

| id | step | check |
| --- | --- | --- |
| 1 | Record the V1 scope and requirements APP-01 to APP-04 | `grep -q APP-04 docs/architecture/requirements.md` |
| 2 | Revise ADR 0001 to an engine-first order with a host-only browser UI for the app | `grep -q "host-only browser UI" docs/adr/0001-single-local-process.md` |
| 3 | State the engine boundary and keep the V1 app outside it | `metod validate --plan docs/architecture/system.md` |
| 4 | Keep the approved baseline in the branch so citations resolve | `test -f docs/knowledge/OMR_Feasibility_and_Technical_Specification_Go_v0.2.md` |
| 5 | Check every cited path and section heading resolves | `metod validate --docs` |
| 6 | Gate, the plan slices cleanly and every check is one command | `metod validate --plan docs/architecture/system.md` |

This table slices the design work that this branch delivers. It does not slice the engine build order above, which starts after this merge. Each later plan writes its own `## Steps` table and its own check commands at gates G0 to G3. Rows 1 to 3 are one slice and rows 4 to 6 are the next. A row that cannot pass the gate alone takes a partial check, so rows 1, 2, 4 and 5 are not checkpoints.

## Gaps and open decisions

| Gap | What is missing | Reversible? |
| --- | --- | --- |
| No stack ADR | Go is selected in the specification, and the vision backend is provisional by instruction. No ADR records either choice, so ADR 0003 records only the adapter boundary. | Backend: yes, after G1. Language: no. |
| No `profile:` block in `metod.yaml` | No regulatory or shared knowledge unit is selected for this project, so none constrains the design. | Yes |
| Offline XSD validator | The specification requires one without a Python runtime and defers the choice to G0 [K:…#o18]. No candidate is named here, because the licence and packaging are unevaluated. | Yes |
| Deploy targets | Supported operating systems and architectures are undecided, and they set the native build matrix [K:…#o18]. | Yes |
| Target application versions | The MuseScore and Guitar Pro versions for import tests are unspecified, and Guitar Pro access is unconfirmed [K:…#o18]. | Yes |
| Photo quality envelope | Acceptance thresholds for real captures are not derived yet [K:…#o18]. | Yes |
| Asset and dataset rights | The distribution rights of templates, schema files and benchmark scores are unaudited [K:…#o18]. | Yes |
| Hard cancellation | An in-process native call cannot be cancelled. A worker process is a possible future answer; V1 bounds native work instead [K:…#o12]. | Yes |

`docs/architecture/` was added to `approved_dirs` in `metod.yaml` on this branch. The merge therefore approves this document as knowledge.

## What was not checked

- The MusicXML 4.0 specification and its XSD were not fetched from W3C in this pass. Version `4.0` is taken from the approved specification text, not from the official site.
- No diagram was rendered. The Mermaid block is unverified against a renderer.
- The GoCV, OpenCV and validator versions are not pinned. No toolchain or dependency was installed or audited.
- No code was written, and none of the requirements was implemented or measured. Every threshold in QA-1 to QA-7 remains a proposal.
- Cover of the requirements is by reference. FR-01 to FR-09 and NFR-01 to NFR-08 are served by the components above, but coverage is not proven by a test.
