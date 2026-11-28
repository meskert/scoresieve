# ADR 0001: One local process, no service and no database

**Status:** Proposed
**Date:** 2026-11-29
**Serves:** NFR-01, NFR-03, NFR-05
**Designs:** [docs/architecture/system.md](../architecture/system.md)

## Context

The workflow is one person recognizing one page on one machine [K:file:docs/knowledge/OMR_Feasibility_and_Technical_Specification_Go_v0.2.md#o1]. The specification forbids a network or a model at run time (NFR-01), keeps user images local (NFR-05) and bounds process resources (NFR-03). It excludes accounts, cloud infrastructure, a database, a mobile application and a playback engine from the proof of concept [K:…#o2]. It also forbids adding a web server, a JavaScript runtime, a rendering library or a GPU framework to the core without a demonstrated need [K:…#o4].

## Decision

The system is one deployable: the `omr` binary, which is also a Go library. All stages are packages in that process. The only interfaces are the CLI, the Go library operations, and a job directory on local disk. There is no network listener, no daemon, no database and no queue. The model and the parser live in the same process as the vision code, separated by package boundary (ADR 0003).

## Alternatives rejected

- **A local HTTP service.** It adds a socket, a supervisory concern and version coupling between caller and engine, for a workflow that has no second client. The specification prefers `net/http` only if a local HTTP interface later becomes necessary [K:…#o4].
- **A desktop GUI as the first deliverable.** The specification defers platform and user-interface selection until after the recognition spike [K:…#o2]. A GUI first would freeze component contracts before they are proven, against its own instruction to freeze contracts before adding the UI [K:…#o12].
- **A hosted recognition service.** It contradicts NFR-01 and NFR-05 directly.

## Consequences

- A hard deadline cannot be enforced across a call into native code. V1 bounds native work instead, and a worker process stays an open option [K:…#o12].
- The CLI and the job directory are the only stable external interfaces, so their version discipline carries the compatibility burden (ADR 0004).
- Batch processing and a future thin UI wrap the same library, and require no change to this decision.
- Cancellation, configuration and diagnostics are passed explicitly through the pipeline, because no process boundary supplies them.
