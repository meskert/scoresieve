# ADR 0003: Native vision behind an adapter, backend choice kept open

**Status:** Proposed
**Date:** 2026-11-29
**Serves:** NFR-04, NFR-07, NFR-08
**Designs:** [docs/architecture/system.md](../architecture/system.md)

## Context

The specification keeps the computer vision backend provisional until the G0 and G1 benchmarks, and requires the package boundaries to hold whichever backend wins [K:file:docs/knowledge/OMR_Feasibility_and_Technical_Specification_Go_v0.2.md#o3]. It requires the domain and parser packages never to import GoCV, and project-owned grayscale buffers, coordinates, transforms and primitive candidates [K:…#o5]. GoCV allocates native memory that the Go garbage collector cannot fully reclaim, so ownership of every native handle must be explicit [K:…#o5]. Only classical OpenCV functions are allowed: no DNN, no learned OCR, no trained classifiers [K:…#o5]. Which primitives benefit from pure Go is an open decision for the architect [K:…#o18].

## Decision

`internal/vision` defines the backend contract and the project-owned types: `GrayImage`, `BinaryImage`, `Coordinate`, `Transform` and `Primitive`. Two implementations sit behind it: `internal/vision/opencv` is the only package that imports GoCV, and `internal/vision/purego` holds Go primitives. Selection is by build tag or by an explicit configuration value, decided at G1 on measured evidence.

Native ownership rules apply inside the adapter: close a `Mat` or buffer when its stage ends, keep a parent buffer alive while views are in use, never share a mutable native buffer between workers, and disable OpenCL and uncontrolled threading in reproducibility mode [K:…#o5].

## Alternatives rejected

- **Pure Go only from the start.** The specification forbids reimplementing OpenCV functions without evidence, and asks for a measured comparison first [K:…#o5].
- **Direct GoCV use inside the stages.** It would make every stage CGO-dependent, break the `CGO_ENABLED=0` audit path, and spread native lifetime bugs across nine packages [K:…#o5].
- **A separate vision subprocess now.** It buys hard cancellation, which is not a V1 requirement, at the cost of an IPC protocol and image copies (ADR 0001).
- **Fixing the backend in this ADR.** The evidence that decides it does not exist yet, so a fixed choice would be a guess recorded as a decision.

## Consequences

- Any primitive used through the contract needs up to two implementations, and the benchmark decides which one ships.
- The domain and parser dependency graph must stay free of GoCV; this is checkable in the build.
- This ADR records the boundary, not the backend. A later ADR records the backend choice with the G0 and G1 measurements.
- Licence and native distribution work belongs to the G0 spike: AUDIT of OpenCV modules, compiler and library pinning, and clean-machine build tests.
