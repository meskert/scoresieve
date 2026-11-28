# Deterministic Optical Music Recognition
## Technical feasibility and preliminary technical specification

**Revision:** 0.2 | **Date:** 2026-11-28 | **Status:** Architecture research input, not an approved implementation design

**Project license:** MIT for original project code; prefer MIT, BSD and Apache-2.0 dependencies.

**Primary implementation language:** Go (Golang). Keep Python outside the V1 runtime.

**Revision notes:** Replaces the Python-first stack with a Go-first architecture. Adds native-library boundaries, Go package contracts, reproducibility rules, profiling, packaging and benchmark gates. The musical scope remains unchanged.

**Purpose:** Provide a human or LLM architect with a bounded problem, technical constraints, evidence, candidate algorithms, test criteria, and research questions.

## 1. Executive decision and feasibility

Build an offline, deterministic optical music recognition (OMR) engine first. Convert photographs of printed sheet music into editable MusicXML for MuseScore and Guitar Pro. Preserve the written music rather than generate new music or automatically change its key.

Implement the V1 pipeline, score model, parser, validation, CLI and exporters in Go. Use GoCV/OpenCV as the initial computer vision candidate. Prefer pure Go primitives when benchmarks justify them. Do not assume Go accelerates operations that already execute in compiled OpenCV.

V1 MUST NOT use trained classifiers, neural networks, LLM inference, pretrained weights, AI-based OCR, or external recognition services. Fixed templates, analytical image processing, geometric measurements, explicit scoring functions, and deterministic search are allowed. Generating test fixtures from manually defined music is allowed. Do not fit model parameters from examples.

Classical OMR research establishes that conventional image processing and symbol matching can recognize typeset musical notation [R1–R3]. However, detecting visual primitives does not guarantee correct musical semantics. A photograph may obscure information that no algorithm can reconstruct reliably. Template matching alone cannot solve overlapping symbols, fonts, multiple voices, or ambiguous rhythm.

**Feasibility verdict:** Proceed with a constrained proof of concept. Do not commit to production accuracy or broad notation coverage before benchmarking.

| Capability | Preliminary feasibility | V1 decision |
|---|---|---|
| Clean printed single-voice notation | High | Required |
| Sharp, reasonably flat smartphone photos | Moderate to high | Required within tested capture limits |
| Single-voice chords and ties | Moderate | Required by V1 release; stage after basic notes |
| Polyphonic classical guitar | Moderate to low | Separate deterministic extension |
| Printed six-string tablature | Moderate | Separate feasibility experiment |
| Handwriting, severe blur, missing regions | Low | Out of scope |
| Editable MusicXML export | High | Required |
| Native Guitar Pro file generation | Moderate | Optional, after MusicXML import tests |

These ratings are qualitative judgments. No recognition engine was executed for this report.

## 2. Scope, definitions and success criteria

### 2.1 User workflow

1. Import a photograph or scan of one printed page.
2. Select or confirm the page crop and instrument.
3. Run deterministic recognition locally.
4. Review the original image alongside recognized symbols and flagged measures.
5. Correct uncertain or missing events using a minimal review interface.
6. Export MusicXML and open it in MuseScore or Guitar Pro.
7. Continue editing in the external notation application.

### 2.2 Supported V1 notation profile (proposed)

| Area | Required profile |
|---|---|
| Input | JPEG and PNG; one page per recognition job; grayscale or color |
| Layout | Western printed notation; one instrument; one five-line staff per system; multiple systems in reading order |
| Clefs | Treble and bass; guitar octave convention selectable |
| Keys and meters | Standard major/minor key signatures up to seven sharps/flats; 2/4, 3/4, 4/4 and 6/8 |
| Notes and rests | Whole through sixteenth; single augmentation dots; flags and beams |
| Pitch | Staff and ledger positions, sharps, flats, naturals, key-signature state |
| Rhythm | One rhythmic voice; chords share an onset; simple ties and pickup measures |
| Output | Uncompressed score-partwise MusicXML; structured JSON diagnostics |
| Review | Source bounding boxes, measure warnings, manual correction, explicit draft status |

A chord is not equivalent to independent polyphonic voices. V1 MUST distinguish simultaneous notes from separate rhythmic voices. Unsupported constructs MUST trigger a warning or rejection when detected. Failure to detect an unsupported construct remains a known residual risk.

### 2.3 Exclusions and deferred decisions

Defer handwriting, orchestral scores, grand staff, independent voices, tuplets, grace notes, repeats and endings, complex ornaments, lyrics, advanced articulation and curved-page reconstruction. Defer native TAB recognition and automatic fingering until the standard notation baseline passes its gates.

PDF import is optional. Investigate deterministic PDF rasterization and vector extraction separately. Do not assume a PDF contains recoverable musical semantics.

No full score editor, user accounts, cloud infrastructure, database, mobile-native application, or playback engine is required for the proof of concept. The architecture must remain portable. Select deployment platform and UI after the recognition spike.

**Meaning of MUST / SHOULD / MAY:** mandatory requirement / preferred approach / optional feature. Numeric targets are proposed acceptance criteria, not observed performance.

## 3. Research evidence and reuse strategy

Classical OMR typically separates preprocessing, staff analysis, symbol recognition, musical interpretation, and encoding [R1–R3]. Research describes both staff-removal and staff-preserving approaches. Test both where line removal damages noteheads or rests.

| Candidate | Evidence and license | Proposed role |
|---|---|---|
| caie1/Optical-Music-Recognition | MIT; conventional image and template processing [R12] | Inspect staff and symbol algorithms; reproduce results |
| ojaashampiholi/Optical_Music_Recognition | MIT; classical preprocessing and recognition example [R13] | Inspect as a small baseline |
| DoTuanNghia/Optical-Music-Recognition | MIT; repository describes rule-based and optional recognition paths [R14] | Audit deterministic path; do not import AI dependencies |
| OMaR | MIT; repository describes morphology and graph rewriting without a trained classifier [R15] | Investigate graph-based recognition and its evaluation |
| Audiveris | AGPL-3.0; combines rules, templates and a neural classifier [R16] | External comparison only; exclude from V1 runtime |
| homr | AGPL-3.0; photo-oriented model-based OMR [R17] | External comparison only; exclude from V1 runtime |

Repository descriptions do not establish production readiness. For each shortlisted MIT project, pin a commit and inspect its license, dependencies, assets, tests, release activity, feature coverage and runtime call graph. Run it on the same controlled corpus. Reject any candidate that secretly invokes a trained model or depends on incompatible assets.

Treat non-Go research repositories as algorithm references or isolated research benchmarks. Port suitable deterministic algorithms into Go after verifying licenses and preserving required notices. Do not embed a Python interpreter or invoke Python from the distributed V1 application.

Prefer reuse of verified permissive algorithms over building every primitive from scratch. Own the score representation and musical parser. This reduces dependence on the quality and scope of any existing recognizer.

## 4. Proposed system architecture

Go is the primary implementation language. The computer vision backend remains a provisional decision until G0/G1 benchmarks. Preserve package boundaries regardless of backend choice.

```text
Input image + capture settings
  -> Input validation / orientation
  -> Page rectification and binarization
  -> Staff geometry and system segmentation
  -> Primitive detection and symbol candidates
  -> Symbol relationship graph
  -> Deterministic musical interpretation
  -> Canonical ScoreIR + diagnostic issues
  -> Musical and structural validation
  -> Review / corrections
  -> MusicXML writer + schema validation
  -> MuseScore / Guitar Pro import tests
```

| Module | Input | Output / responsibility |
|---|---|---|
| ingest | Image bytes, settings | Decoded image, orientation, input digest |
| preprocess | Decoded image | Rectified grayscale and binary images, transforms, quality metrics |
| geometry | Image representations | Staff curves, spacing, thickness, systems, barline candidates |
| detect | Images, geometry | Primitive candidates, source regions, match scores |
| associate | Candidates, staff geometry | Graph of candidate relationships and alternatives |
| interpret | Graph, notation profile | ScoreIR, unresolved regions, interpretation diagnostics |
| validate | ScoreIR | Musical issues and export readiness |
| review | ScoreIR, corrections | Revised score, edit history and revalidation |
| export | Validated ScoreIR | MusicXML, diagnostic sidecar and manifest |

Modules MUST exchange typed, serializable data. Retain both original and normalized coordinates through invertible transforms where feasible. Do not discard source-image evidence when creating semantic events.

### 4.1 Go-first technology choices

| Component | Preferred implementation | License / constraint |
|---|---|---|
| Core language | Go, supported stable release | BSD-3-Clause; pin toolchain and patch version [R24] |
| Image decoding | `image`, `image/jpeg`, `image/png` | Go standard library; enforce decode limits |
| Orientation | Small audited EXIF reader or bounded custom parser | Permissive license required; standard decoders do not apply EXIF orientation |
| Computer vision | GoCV with compatible OpenCV 4.x | Apache-2.0; CGO and native dependency audit [R4, R25] |
| Pure Go vision | `image.Gray`, typed buffers and custom classical algorithms | MIT project code; benchmark against OpenCV |
| Numerical operations | Standard `math`; optional Gonum | BSD-3-Clause; add Gonum only when justified [R26] |
| Score model | Go structs, named types and checked rational arithmetic | MIT project code; no floating-point musical timing |
| JSON / XML | `encoding/json`, `encoding/xml` | Standard library; explicit stable ordering [R27] |
| XML schema validation | Audited offline XSD validator or separate local validation tool | `encoding/xml` does not validate XSD; choose at G0 |
| Symbol references | SMuFL and Bravura, or original templates | Bravura OFL-1.1; separate font and asset rights [R6] |
| Tests and profiling | `testing`, fuzzing, race detector, `runtime/pprof` | Go toolchain; capture native resource costs separately [R28] |
| Packaging | Local Go CLI + library first | No Python, model weights or network required during recognition |

Do not add a web server, JavaScript runtime, rendering library, or GPU framework to the core without a demonstrated need. A thin desktop or local web UI may wrap the same library later. Prefer `net/http` if a local HTTP interface becomes necessary.

### 4.2 Computer vision backend decision

| Approach | Benefits | Costs and decision |
|---|---|---|
| Go + GoCV/OpenCV | Mature optimized primitives; fast research iteration | Preferred initial spike; requires CGO, native dependencies and explicit resource ownership |
| Pure Go | Easier distribution; direct algorithm control; potentially CGO-free | Benchmark selective primitives; do not reimplement all OpenCV functions without evidence |
| Python + OpenCV | Mature research ecosystem; same native vision routines | External reference benchmark only; not a V1 runtime option |

Keep OpenCV types inside the vision adapter. The domain and parser packages MUST NOT import GoCV. Define project-owned grayscale buffers, coordinates, transforms and primitive candidates. Batch native calls and avoid unnecessary image copies or per-pixel CGO calls. Measure the overhead of converting between Go and native buffers.

GoCV uses native allocations that the Go garbage collector cannot fully reclaim [R25]. Establish explicit ownership for every `Mat`, temporary buffer and region view. Close resources promptly and test repeated jobs for native memory leaks. Keep parent buffers alive while views remain in use. Do not share mutable native buffers between workers.

Use classical OpenCV functions only. Disable OpenCL/GPU acceleration and uncontrolled threading in reproducibility mode where supported. Do not invoke DNN, learned OCR or trained classifiers. Audit the linked native components and remove unnecessary modules where feasible.

A pure-Go build may use `CGO_ENABLED=0` after verifying all dependencies. A GoCV build requires the C/C++ toolchain and compatible OpenCV libraries. Do not promise a self-contained binary or cross-compilation until packaging tests confirm them.

### 4.3 Proposed Go repository layout

```text
omr/
  cmd/omr/                 # CLI entry point
  internal/ingest/
  internal/vision/         # image buffers and backend contracts
    purego/                # deterministic Go primitives
    opencv/                # isolated GoCV adapter
  internal/preprocess/
  internal/geometry/
  internal/detect/
  internal/associate/
  internal/interpret/
  internal/validate/
  internal/review/
  internal/export/musicxml/
  internal/pipeline/
  score/                   # stable ScoreIR types, if public API is required
  assets/templates/
  testdata/
  benchmarks/
  docs/adr/
  go.mod
  go.sum
  LICENSE
  THIRD_PARTY_NOTICES.md
```

Keep packages small and avoid cyclic dependencies. Keep the score model independent of I/O, vision backends and exporters. Let the pipeline compose stages and pass cancellation, configuration and diagnostics explicitly. Add build tags only when both backend variants have meaningful test coverage. The initial production build may depend on GoCV; a complete pure-Go backend remains optional.

## 5. Deterministic recognition specification

### 5.1 Ingest and normalize (FR-01, FR-02)

Validate actual image type, dimensions and decode success. Apply EXIF orientation. Limit input size and decoded pixel count. Preserve the source image without modification.

Evaluate page contours and staff directions. Use a four-corner homography for planar perspective correction when reliable. Allow a user to adjust crop corners when detection fails. A homography cannot correct arbitrary curved book pages.

Compare grayscale, local contrast normalization, Otsu thresholding and adaptive thresholding. Keep the grayscale image for later shape matching. Record processing parameters and estimated quality. Reject severe blur, clipping or inadequate staff resolution using measured thresholds.

### 5.2 Staff and layout analysis (FR-03)

Estimate dominant staff direction with projection profiles or Hough line candidates. Estimate staff spacing and line thickness from run-length statistics. Group five approximately parallel lines with regular spacing.

Use local staff curves if mild distortion persists. Normalize candidate dimensions in units of staff spacing, not raw pixels. Segment systems and determine reading order. Detect full-height barline candidates while distinguishing stems and ledger lines.

Maintain a staff mask and a separate staff-suppressed image. Compare directional morphology, run-length subtraction, and staff-preserving recognition. Avoid deleting notehead regions at staff intersections.

### 5.3 Primitive and symbol detection (FR-04)

Use connected components, contours, holes, aspect ratios, skeletons, line segments and normalized template correlation. Apply templates at defined scales and rotations. Deduplicate overlapping candidates with explicit rules.

| Primitive | Initial deterministic evidence |
|---|---|
| Notehead | Elliptic contour, fill ratio, hole topology, staff-relative size |
| Stem | Narrow near-vertical segment, endpoint proximity to head |
| Beam or flag | Connected strokes near stem ends; beam count and topology |
| Rest | Template similarity, staff-relative position and surrounding whitespace |
| Clef, accidental, digit | Fixed templates and geometry; location within musical context |
| Dot | Small component near notehead; distinguish articulation and repeat dots |
| Tie | Curved segment connecting compatible noteheads across onsets |
| Ledger line | Short horizontal stroke outside staff; distinguish from other markings |

Use several engraving fonts only where asset licensing permits. Fixed synthetic symbol templates are acceptable. Preserve alternative matches, candidate IDs, bounding boxes and deterministic similarity scores. A similarity score is not a calibrated probability.

### 5.4 Relationships and musical semantics (FR-05)

Construct a graph: nodes represent visual primitives; edges represent possible relationships. Examples include head-to-stem, stem-to-beam, accidental-to-head, and dot-to-head associations.

Score edges with explicit geometry, topology and notation rules. Resolve conflicts using deterministic constrained search or dynamic programming. Bound search effort and use a stable tie-breaking order. Flag competing interpretations with similar scores.

For pitch, let `s` denote local staff spacing and `yb(x)` the bottom-line coordinate at horizontal position `x`. Image y increases downward. Compute `k = round(2 * (yb(x) - yh) / s)` for notehead center `yh`. Use the clef's bottom-line pitch as the diatonic reference. In treble clef, that reference is E4. Validate the residual and ledger evidence before accepting the pitch.

Apply key signature defaults and explicit accidentals with measure-local state. Preserve enharmonic spelling and octave. Apply ties and their accidental semantics across measure boundaries. Keep written pitch distinct from sounding pitch, especially for guitar.

For duration, combine notehead fill, stem, flag or beam count, rest class and augmentation dots. Represent time as exact rational quarter-note units. A whole note has duration 4; a sixteenth has duration 1/4. A single dot multiplies duration by 3/2.

Group chord notes by shared stem and alignment, not horizontal distance alone. Advance the rhythmic cursor once per chord. A tie joins equal-pitch events; it does not erase the notated event boundary. Do not infer independent voice timing in V1.

### 5.5 Validation and correction (FR-06, FR-07)

For a complete single-voice measure, compare occupied duration with `beats * 4 / beat_type`. Count simultaneous notes once. Handle pickups and intentionally incomplete measures as explicit exceptions. Do not fill missing beats with invented rests or notes.

Validate barline order, nonnegative onsets, supported durations, accidental context, tie endpoints, pitch ranges, and unresolved conflicts. A rhythm-valid measure may still contain incorrect pitches. Never claim correctness from rhythmic validation alone.

Flag unknown regions and unsupported notation. Present source overlays and alternate interpretations. Allow users to correct pitch, duration, rest, onset, accidental, clef, meter and measure boundaries. Record edits without changing original detection evidence.

## 6. Canonical data model and output contract

### 6.1 ScoreIR (proposed logical schema)

Use a versioned intermediate representation independent of MusicXML and Guitar Pro. It MUST represent uncertainty without inventing a note value.

| Object | Minimum fields |
|---|---|
| Document | schema_version, input_sha256, engine_version, config_digest, pages, score, issues |
| Page / staff | id, image size, transforms, staff lines, local spacing, system order |
| Score / part | part_id, instrument, tuning if known, measures, written-to-sounding transposition |
| Measure | id, order, meter, key, clef, pickup flag, events, source_refs |
| Event | id, kind (note/rest/chord), voice, onset, duration, written pitches, dots, ties, source_refs |
| Pitch | step A–G, alter integer, octave, explicit accidental, optional sounding pitch |
| Candidate | id, class alternatives, bbox, staff_id, match_score, evidence, detector version |
| Issue | code, severity, scope, source_refs, alternatives, status, message |
| Correction | event or issue ID, previous value, new value, revision, reason |

Use Go structs with explicit JSON tags, named enums and validation methods. Represent rational timing with normalized, checked integer numerator/denominator pairs. Use `math/big.Rat` where bounded integer arithmetic cannot guarantee safe results. Reject overflow and zero denominators. Use integer numerator/denominator pairs for rational timing in JSON. Stable identifiers derive from deterministic ordering or canonical content. Timestamps and runtime telemetry belong outside the canonical reproducibility digest.

Do not require every candidate to resolve to an event. Keep unresolved source regions and issue codes such as `UNKNOWN_SYMBOL`, `AMBIGUOUS_PITCH`, `MEASURE_DURATION_MISMATCH`, `UNSUPPORTED_VOICE`, and `LOW_IMAGE_QUALITY`.

### 6.2 MusicXML (FR-08)

MusicXML 4.0 is the primary interchange specification [R7]. MuseScore Studio and Guitar Pro 8 document MusicXML import [R8, R9]. Actual fidelity depends on the target application's importer.

Generate `score-partwise` XML with a declared version, part-list, measures, attributes and ordered note elements. Select divisions as the least common multiple of supported rational duration denominators. Emit pitch/rest, duration, type, dot, voice, chord, tie and tied notation where relevant. Use a documented written-to-sounding octave mapping for guitar.

Write XML using Go `encoding/xml` with explicit child element order. This package handles XML syntax, not MusicXML schema validity. Validate against a pinned local MusicXML schema [R10] using an audited offline XSD validator. The architecture spike MUST select how to ship or invoke this validator without a Python runtime. Resolve schema imports offline. Test XML semantics independently of schema validity. Use canonical serialization with stable ordering and omit variable timestamps from reproducibility comparisons.

Block normal export when a required semantic field remains unresolved. Allow an explicitly requested draft only if the document can remain schema-valid without guessing unknown pitches or durations. Preserve unresolved warnings in a separate JSON report. A target application may discard custom metadata.

Do not require MuseScore `.mscz`, Guitar Pro `.gp`, or MIDI output in V1. A valid MusicXML import satisfies interoperability only when both target programs preserve the agreed musical features. Record exact application versions and observed differences.

### 6.3 Guitar extension

Treat standard notation, printed TAB, and generated fingering as separate functions. A single pitch may map to multiple strings and frets. For standard notation, preserve pitch and avoid inventing original fingering. If requested, generate playable fingering with deterministic cost minimization across successive events.

Use string 1 as the highest-pitched string. Standard tuning from strings 6 to 1 is E2, A2, D3, G3, B3, E4. Validate fret range, tuning, capo policy, chord playability and octave conversion. Mark generated positions as inferred rather than recognized.

MusicXML defines string, fret, staff tuning and transposition constructs [R11]. For TAB recognition, detect six-line staves and fret digit groups. Preserve two-digit numbers, rhythm context and original string assignment. Unmetered TAB may not encode duration; request user input rather than invent rhythm. Align paired standard notation and TAB using measure and onset correspondence.

Native Guitar Pro export remains optional. alphaTab uses MPL-2.0; PyGuitarPro lists LGPL-3.0-only [R18, R19]. Both require a license review and format-fidelity spike before adoption. Do not assume either library meets a strict MIT-only dependency policy.

## 7. Requirements and interfaces

| ID | Requirement | Verification |
|---|---|---|
| FR-01 | Accept supported images; reject malformed or oversized input | Invalid and valid file fixtures |
| FR-02 | Normalize orientation and perspective; preserve source mapping | Synthetic transforms and photo tests |
| FR-03 | Identify staff systems, lines, spacing and measures | Geometry ground truth |
| FR-04 | Identify supported visual primitives without trained models | Per-class precision and recall |
| FR-05 | Build semantic pitch and rhythm events deterministically | ScoreIR golden tests |
| FR-06 | Validate musical structure and expose uncertainties | Deliberately corrupted measures |
| FR-07 | Permit manual corrections and retain provenance | Edit/revalidate/export test |
| FR-08 | Export validated MusicXML and JSON diagnostics | XSD validation and app imports |
| FR-09 | Produce inspectable stage artifacts in diagnostic mode | Snapshot and replay tests |
| NFR-01 | Require no network or AI model at runtime | Network-denied clean environment |
| NFR-02 | Produce identical canonical outputs for repeated identical runs | Reproducibility hash tests |
| NFR-03 | Bound CPU, memory, input size and processing time | Stress and timeout tests |
| NFR-04 | Use MIT project code and approved dependencies | License audit and SBOM |
| NFR-05 | Preserve user privacy; avoid default image telemetry | Filesystem/network inspection |
| NFR-06 | Expose errors without silently completing missing music | Negative and ambiguity tests |
| NFR-07 | Implement V1 in Go; isolate native vision dependencies | Build, import graph and dependency inspection |
| NFR-08 | Bound concurrent native and Go resource use | Race, leak, stress and RSS tests |

### 7.1 Proposed CLI and library boundary

The initial interface need not use HTTP. The following commands describe a contract, not working software.

```text
omr recognize input.jpg --profile printed-v1 --out ./job --debug
omr validate ./job/score.json
omr export ./job/score.json --format musicxml --out ./score.musicxml
```

A job directory contains `manifest.json`, `score.json`, `issues.json`, `overlays/`, and optional stage artifacts. Use distinct exit states for success, review required, unsupported input, validation failure, and execution failure. Never overwrite the original input. Keep processing artifacts opt-in and deletable.

Expose typed Go library operations. The following signatures are conceptual contracts; define concrete types and error handling during architecture planning.

```go
// Illustrative contracts; types are defined in their owning packages.
type Recognizer interface {
    Recognize(ctx context.Context, input RecognitionInput,
        cfg RecognitionConfig) (RecognitionResult, error)
}

type Exporter interface {
    Export(ctx context.Context, score ScoreIR, dst io.Writer,
        opts ExportOptions) error
}
```

Provide separate validation and correction functions over ScoreIR. Return review-required diagnostics as structured results rather than generic execution errors. Pass `context.Context` into long-running operations. Cancellation cannot necessarily interrupt a native call; bound native work and consider a worker process for hard deadlines. Pin algorithm and configuration versions. Freeze module contracts before adding the UI.

### 7.2 Reproducibility, performance and security

Define determinism within a pinned runtime, architecture, algorithm version and configuration. Disable nondeterministic execution paths, control threading and seed any unavoidable randomized geometric procedure. Prefer nonrandom algorithms. Test cross-platform semantic equivalence separately from byte identity.

Use bounded worker pools for independent pages and staff-level detection. Process cross-measure musical state in reading order. Merge parallel results using stable source-coordinate and candidate-ID ordering. Never rely on Go map iteration, goroutine scheduling or completion order to determine output. Use stable tie-breakers and control floating-point comparisons at decision boundaries.

Start with a hard provisional limit of 25 megapixels, 60 seconds per page and 1 GB peak process memory. Benchmark on a documented four-core CPU and 8 GB RAM system. These limits are safety budgets, not measured performance.

### 7.3 Go performance and architecture benchmark

Use a representative A4 page at 300 DPI (approximately 2480 × 3508 pixels). The following are optimization targets, not V1 release claims. Preserve musical accuracy when optimizing.

| Stage | Provisional target |
|---|---:|
| Image decode, orientation and preprocessing | 500 ms |
| Staff geometry detection | 500 ms |
| Primitive and symbol recognition | 3 seconds |
| Relationship parsing and musical interpretation | 500 ms |
| MusicXML writing | 100 ms |
| End-to-end recognition and export | Median under 5 seconds/page |
| Peak process RSS for one reference page | Under 256 MiB |

Measure XSD validation and disk I/O separately and include them in the end-to-end result. The existing P95 release limit remains 60 seconds. Treat five seconds as an optimization target until evidence supports a stricter release gate.

Compare GoCV/OpenCV and selected pure-Go implementations on identical images and equivalent algorithms. Use Python/OpenCV only as an optional external reference. Verify semantic equality or document algorithm differences before comparing speed. Fix hardware, image size, algorithm configuration, native thread count, `GOMAXPROCS`, toolchain and library versions.

Use `go test -bench=. -benchmem` for microbenchmarks. Collect CPU and heap profiles with `pprof`. Measure peak process RSS externally because Go heap statistics omit native allocations. Report median, P95, peak memory, allocated bytes, throughput and output accuracy. Run repeated jobs to detect native leaks. Record cold-start and warm-run performance separately.

G0 MUST test the minimal GoCV build and compare representative image kernels. G1 MUST profile the geometry pipeline and justify the selected backend. Choose pure Go for a primitive only when measured results and maintenance costs support the decision. Do not optimize by removing necessary recognition checks.

### 7.4 Build and deployment requirements

Pin the Go toolchain, `go.mod`, `go.sum`, GoCV version and compatible OpenCV build. Capture compiler flags, native library versions and platform-specific dependencies in a build manifest. Verify modules and native artifacts before release. A checksum file alone does not fully pin native libraries [R29].

Run `go test ./...`, `go vet ./...`, race checks where supported, and targeted fuzz tests. Fuzz image ingestion, rational timing, parser inputs and XML output. Run a network-denied integration test against the packaged application.

Decide the initial supported OS/architecture at G0. Add clean-machine smoke tests for each release target. Verify native library discovery and distribution when CGO is enabled. A Docker image may support repeatable development builds but is not mandatory for end users.

Treat input images and XML as untrusted. Disable external XML entities and remote resolution. Restrict decompression size, temporary paths and process resource limits. Keep user images local by default. Provide explicit deletion of job artifacts.

## 8. Test strategy and release gates

### 8.1 Corpus and ground truth

Create original, short MusicXML scores that exercise every required symbol and feature. Render them using multiple engraving styles. Keep the source score and manually verify its semantic ground truth.

Use deterministic image transformations to simulate rotation, perspective, lighting gradients, blur, rescaling, noise and compression. Include photographs of the same printed scores using different capture conditions. Keep transformed copies of each source score within one dataset split to prevent leakage.

Proposed minimum: 40 development pages and 40 held-out in-scope pages, evenly divided between clean renders/scans and qualifying real photos. Add at least 20 out-of-scope challenge pages. Use public-domain or explicitly licensed material. Maintain attribution and a corpus manifest. Include the user's actual sheet music when permission and samples become available.

Camera-PrIMuS and other OMR datasets provide research leads [R20]. Verify each dataset's actual license and annotation suitability. MUSCIMA++ has noncommercial share-alike terms and targets handwriting [R21]. Do not bundle it into the MIT project by default.

### 8.2 Metrics and provisional V1 release thresholds

Match predicted and reference events by part, measure, onset and pitch using a documented alignment algorithm. Count insertions, deletions and substitutions. Report precision, recall and F1 rather than accuracy alone. Include rejected in-scope pages in aggregate coverage reporting. Report clean and photo subsets separately.

| Metric | Proposed threshold on held-out in-scope corpus |
|---|---|
| Pitch event F1 | At least 98% clean; 95% qualifying photos |
| Rhythm event F1 | At least 97% clean; 93% qualifying photos |
| Fully correct measures | At least 90% clean; 80% qualifying photos |
| Automatic processing coverage | At least 95% clean; 90% qualifying photos |
| Critical warning recall | At least 90% of measures with actual semantic errors |
| Valid MusicXML exports | 100% of normal exports pass local XSD and semantic validation |
| Target import success | 100% of approved release fixture files in both target apps |
| Reproducibility | Identical canonical hash in five runs of each selected fixture |
| Median correction time | Under 2 minutes per qualifying photo page; compare manual entry |
| Processing time | P95 under 60 seconds per accepted page on reference CPU |

Define fully correct measures as those preserving expected pitches, spelling, onsets, durations, rests and ties. Report unresolved or rejected measures as incorrect for end-to-end scoring. Track false warnings and silent errors separately. Do not present these thresholds as achieved results.

Use small unit fixtures for geometry, notehead/stem relationships, accidentals and rhythm. Use integration tests for image-to-ScoreIR and ScoreIR-to-MusicXML. Use app import tests and compare re-exported semantics or manually inspect differences where re-export is unavailable. Include guitar written versus sounding pitch tests.

### 8.3 Delivery milestones

| Gate | Deliverable | Exit evidence |
|---|---|---|
| G0: research | Source audit, Go toolchain/GoCV build spike, image-kernel comparison, target-app import probe | License decisions, backend benchmark and successful handcrafted MusicXML import |
| G1: geometry | Go preprocessing and staff detector | Geometry fixtures, real-photo overlays, profiles and backend decision |
| G2: recognition | Notes, rests, clefs, accidentals and rhythmic relationships | Golden ScoreIR matches; known failure inventory |
| G3: complete V1 | Chords, ties, validation, corrections and export | Held-out metrics, import results and reproducibility tests |
| G4: deterministic extension | Optional polyphony, TAB, improved photos | Separate feature profiles and regression results |
| G5: optional model assistance | Isolated candidate proposal module | Baseline passed; measured gain and approved licensing |

Stop at each gate if evidence does not support proceeding. Avoid building the interface before the end-to-end recognition spike. No reliable delivery schedule exists until G1 and G2 reveal the actual error distribution.

## 9. Model assistance: conditional future expansion

V1 remains useful and fully functional without any model. Model assistance is an optional enhancement, not a fallback requirement for V1 completion.

Start model research only after the deterministic baseline passes G3. Identify a recurring failure category and confirm that additional deterministic engineering has limited benefit. Obtain explicit approval to expand the scope.

Potential model roles include classification of ambiguous glyph crops, detection of damaged noteheads, estimation of curved staff geometry, and ranking competing local interpretations. Prefer narrow, local models over image-to-score generation. An LLM may assist review explanations later, but it must not replace the musical parser.

Define an optional `CandidateProvider` contract that accepts a crop and geometry and returns candidate classes, regions, scores and provenance. Keep rule-based interpretation, ScoreIR, correction and export independent of this provider. Do not allow a model to bypass validation, overwrite confirmed edits, or silently change accepted notes.

Implement the optional provider behind a Go interface. Consider an isolated ONNX Runtime adapter or a separate local inference process. A future Python-based inference process MAY be considered, but MUST remain absent from V1 and optional thereafter. Keep the deterministic Go engine operational without the provider.

Candidate runtime: ONNX Runtime lists MIT licensing [R22]. Audit actual model weights, architecture code, training data, conversion tools and bundled runtime dependencies separately. An MIT code license does not establish unrestricted model or dataset rights.

Compare deterministic-only and assisted variants on the same frozen held-out set. Include an additional model-specific validation set to avoid repeatedly tuning on the release corpus. Proposed adoption gate: at least 20% relative reduction in targeted semantic errors, no more than one percentage point regression in clean measure accuracy, and acceptable latency and license compliance. Define final thresholds before running comparisons.

Record model version, hash, inference settings and candidate provenance. Allow users to disable or uninstall the model. A disabled model MUST restore the original deterministic execution path and outputs.

## 10. Licensing, risks and unresolved decisions

### 10.1 License policy

Publish original project code under MIT [R23], subject to owner approval. MIT, BSD and Apache-2.0 are preferred for code dependencies. Preserve each dependency's license and required notices. Apache-2.0 dependencies do not become MIT merely because the project's own code uses MIT.

Allow fonts under OFL-1.1 only after checking distribution and modification conditions. Audit generated template images separately where relevant. Use original templates if the intended distribution conflicts with font or asset terms.

Do not include GPL, AGPL, LGPL, MPL, noncommercial, proprietary or unknown-license components in the V1 distributed core without explicit review and approval. This is a conservative project policy, not a claim that every such dependency conflicts with MIT. Running external applications for interoperability tests does not automatically make them project dependencies.

Require committed `go.mod` and `go.sum`, a pinned toolchain, a native dependency manifest, software bill of materials (SBOM), third-party notices, and an asset manifest. Include fonts, templates, datasets, schemas and future weights. Review direct and transitive packages and native libraries. Preserve the pinned source revision and license evidence. Do not assume user-uploaded music carries redistribution or training rights.

### 10.2 Risk register

| Risk | Impact | Mitigation and evidence needed |
|---|---|---|
| Staff removal damages symbols | High | Compare masked and original-image detectors; retain overlays |
| Template variance across engraving fonts | High | Multiple approved templates; cross-font holdout |
| Merged symbols and polyphony | High | Graph association, explicit supported profile, review |
| Ambiguous durations or pitches | High | Alternatives, validation and user correction; no fabricated completion |
| Guitar Pro import loses semantics | High | Early handcrafted fixture import; document version-specific limits |
| Incompatible third-party assets | High | License gate before copying or distributing assets |
| Poor photos and curved pages | High | Capture guidance, quality rejection and manual crop |
| False confidence in rule validity | High | Measure actual silent errors against ground truth |
| Scope growth | High | Separate profiles and gated extension milestones |
| CGO/native deployment complexity | Medium–high | Clean-machine build tests; isolate GoCV; pin OpenCV and compiler versions |
| Native memory leaks / oversubscription | High | Explicit Mat ownership, bounded workers, RSS profiling and repeat-job tests |
| Unproven Go performance advantage | Medium | Same-algorithm benchmark; retain optimized native operations |

### 10.3 Open decisions for the architect

- Does the user's primary material contain standard notation, native TAB, or independent classical guitar voices? Obtain representative examples before freezing V1 scope.
- Which operating systems and hardware must V1 support? Decide CLI, desktop or local web packaging after the spike.
- Which primitives benefit from pure Go rather than GoCV? Compare representative kernels and record the CGO distribution tradeoffs.
- Which offline XSD validator satisfies the license, packaging and correctness requirements without Python?
- Which versions of MuseScore and Guitar Pro must pass import tests? Acquire access to Guitar Pro for verification.
- Which photo quality envelope is acceptable? Derive thresholds from real captures rather than arbitrary pixel limits.
- Can a permissive classical OMR repository meet the profile with less work than a new core? Inspect and benchmark before selecting.
- Which assets can the project legally distribute? Audit font-derived templates, schema files and benchmark scores.

## 11. Research sources and evidence index

Sources reviewed through public documentation, abstracts, and repository descriptions on 2026-11-28. Go-specific sources R24–R29 supplement the original research. Repository implementations and license dependency trees have not undergone source-level audit. Use stable publications and pin exact source revisions during architecture planning.

- **R1 — Calvo-Zaragoza, Hajič Jr. and Pacha.** Understanding Optical Music Recognition (2020). Broad OMR taxonomy, musical reconstruction and evaluation. https://arxiv.org/abs/1908.03608
- **R2 — A global method for music symbol recognition in typeset music sheets (2002).** Classical template-based recognition of scanned printed notation. https://doi.org/10.1016/S0167-8655%2802%2900036-3
- **R3 — cadenCV.** Classical OMR research prototype; staff-relative scale and template matching. Inspect as a methodological reference, not an approved dependency. https://github.com/afikanyati/cadenCV
- **R4 — OpenCV license and documentation.** Apache-2.0 for OpenCV 4.5.0 onward; image processing primitives. https://opencv.org/license/ ; https://docs.opencv.org/4.x/
- **R5 — NumPy license.** BSD-3-Clause and bundled component notices. https://github.com/numpy/numpy/blob/main/LICENSE.txt
- **R6 — Bravura and SMuFL.** Music font assets and SIL OFL terms. https://github.com/steinbergmedia/bravura ; https://github.com/steinbergmedia/bravura/blob/master/LICENSE.txt ; https://www.smufl.org/
- **R7 — W3C Music Notation Community Group.** MusicXML 4.0 format specification (2021). https://www.w3.org/2021/06/musicxml40/
- **R8 — MuseScore Studio Handbook.** MusicXML import and export behavior. https://handbook.musescore.org/file-management/working-with-musicxml-files
- **R9 — Guitar Pro support.** GP8 supported import formats, including MusicXML. https://support.guitar-pro.com/hc/en-us/articles/204846962-GP8-Where-can-I-find-Guitar-Pro-tabs
- **R10 — MusicXML 4.0 XSD.** Schema reference and validation. https://www.w3.org/2021/06/musicxml40/listings/musicxml.xsd/
- **R11 — MusicXML tablature tutorial and example.** String/fret encoding, tuning and guitar octave handling. https://www.w3.org/2021/06/musicxml40/tutorial/tablature/ ; https://www.w3.org/2021/06/musicxml40/musicxml-reference/examples/tutorial-tablature/
- **R12 — caie1/Optical-Music-Recognition.** MIT classical OMR candidate. https://github.com/caie1/Optical-Music-Recognition
- **R13 — ojaashampiholi/Optical_Music_Recognition.** MIT classical OMR candidate. https://github.com/ojaashampiholi/Optical_Music_Recognition
- **R14 — DoTuanNghia/Optical-Music-Recognition.** MIT candidate with described rule-based path. https://github.com/DoTuanNghia/Optical-Music-Recognition
- **R15 — OMaR.** MIT candidate describing morphology and graph rewriting. https://github.com/KadirKess/OMaR
- **R16 — Audiveris.** AGPL-3.0 hybrid recognition engine. https://github.com/Audiveris/audiveris ; https://github.com/Audiveris/audiveris/blob/master/README.md
- **R17 — homr.** AGPL-3.0 photo-oriented OMR. https://github.com/liebharc/homr
- **R18 — alphaTab.** MPL-2.0 rendering and Guitar Pro export library. https://github.com/CoderLine/alphaTab
- **R19 — PyGuitarPro.** LGPL-3.0-only according to project metadata. https://github.com/Perlence/PyGuitarPro/blob/master/pyproject.toml
- **R20 — OMR Datasets catalogue.** Dataset discovery and license caveats. https://apacha.github.io/OMR-Datasets/
- **R21 — MUSCIMA++.** Handwritten dataset, CC BY-NC-SA 4.0. https://ufal.mff.cuni.cz/muscima
- **R22 — ONNX Runtime.** MIT inference runtime candidate for later assistance. https://github.com/microsoft/onnxruntime/blob/main/LICENSE
- **R23 — Open Source Initiative.** MIT license text. https://opensource.org/license/mit
- **R24 — Go language and license.** Official source, BSD-style license, language specification and release downloads. https://github.com/golang/go ; https://go.dev/ref/spec ; https://go.dev/dl/
- **R25 — GoCV.** Apache-2.0 bindings, OpenCV build requirements and native Mat ownership. https://github.com/hybridgroup/gocv ; https://github.com/hybridgroup/gocv/blob/release/LICENSE.txt ; https://gocv.io/getting-started/
- **R26 — Gonum.** BSD-licensed numerical algorithms and third-party notices. https://github.com/gonum/gonum
- **R27 — Go standard library.** Image decoding, XML serialization and JSON encoding. https://pkg.go.dev/image ; https://pkg.go.dev/encoding/xml ; https://pkg.go.dev/encoding/json
- **R28 — Go testing and profiling.** Benchmark and runtime profiling APIs. https://pkg.go.dev/testing ; https://pkg.go.dev/runtime/pprof ; https://go.dev/doc/diagnostics
- **R29 — Go modules and CGO.** Dependency verification, module versioning and native interoperability. https://go.dev/ref/mod ; https://pkg.go.dev/cmd/cgo

## 12. Handoff instructions for the architecture-planning LLM

Use this specification as the initial requirements baseline. Treat MUST requirements as constraints. Go is the selected primary language; the vision backend remains a research decision. Treat proposed algorithms, platforms, targets and schedules as hypotheses until evidence supports them.

**Task:** Produce an architecture research report and implementation plan for the deterministic V1. Do not implement a learned recognizer. Do not silently expand the supported notation profile.

1. Restate constraints and unresolved decisions. Identify which require user input and which permit reversible assumptions.
2. Verify the cited research and candidate repositories. Inspect exact commits, dependency trees, license files, model-loading paths, tests and asset provenance.
3. Compare at least two classical approaches for staff geometry, symbol detection and relationship parsing. Include a small reproducible experiment for each disputed choice.
4. Design the ScoreIR schema, typed module contracts, error states, and deterministic execution policy. Define how the source image maps to semantic events.
5. Plan an early handcrafted MusicXML interoperability probe for both target applications. Cover clefs, accidentals, rhythms, chords, ties, pickups and guitar octave mapping.
6. Define the corpus, ground truth, matching algorithm, acceptance thresholds and reproducibility checks before tuning the engine.
7. Specify the Go stack and repository structure. Compare GoCV and pure-Go vision kernels, choose an offline XSD validator, and include pinned versions, license rationale, SBOM generation and ADRs. Define the native build matrix, resource ownership and performance measurement strategy.
8. Break G0–G3 into independently testable work packages. Identify critical paths, failure gates and estimate ranges with assumptions.
9. Keep optional model assistance in a separate future-design section. Define interfaces and adoption criteria without adding runtime AI dependencies to V1.
10. Separate verified facts, unverified claims, proposed decisions and open questions. Cite sources with exact URLs or pinned commits. Do not invent test results.

**Expected outputs:** Research matrix; architecture proposal and alternatives; ADR list; ScoreIR contract; dependency/license matrix; proof-of-concept experiments; test plan; milestone backlog; risk register; and unresolved questions. Include explicit evidence needed to authorize implementation.

**Immediate priority:** Prove photograph-to-editable-MusicXML in Go on representative printed scores. Build the smallest deterministic pipeline that can demonstrate measurable musical correctness and honest failure handling.
