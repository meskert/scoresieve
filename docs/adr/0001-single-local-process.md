# ADR 0001: Offline engine with a host-only browser UI

**Status:** Proposed
**Date:** 2026-11-29
**Serves:** APP-01–APP-04, NFR-01, NFR-03, NFR-05
**Designs:** [Engine design](../architecture/system.md)
**Requirements:** [Release requirements](../architecture/requirements.md), [OMR specification v0.2](../knowledge/OMR_Feasibility_and_Technical_Specification_Go_v0.2.md#7-requirements-and-interfaces)

## Context

V1 serves one person on one machine. That person uses a containerized app to load a score, review and correct results, and export MusicXML. Login, user management, and public access come after V1.

The engine must work without a network or a trained model. Score images and job data stay on the operator's machine. The earlier CLI-only proposal applied the engine's no-listener rule to the whole app. A host-only browser UI needs a local listener, not a network dependency in the engine.

## Decision

Build and test the offline Go engine first. Keep the `omr` CLI as a way to run it without a UI. The CLI and the app use the same engine operations and local job format. The engine neither listens for requests nor makes network calls.

For the V1 app, ship one container with a Go process that serves a browser UI and calls the engine in-process. HTTP stops at the app boundary. The browser loads the UI from the same app, with no remote assets or services.

Publish the UI port only on the host's loopback interface. The container-side listener and the host port binding are separate settings. Verify that the supported container configuration works from the host and refuses access from other machines. Check the request host and origin at the app boundary, and protect operations that change job data against cross-site requests. Do not treat loopback as authentication.

Keep job files on local storage. V1 does not add a database, a queue, accounts, or login. Do not make the V1 app public by changing its port binding. Internet access requires a separate decision on authentication, authorization, and isolation of each user's scores and jobs.

## Alternatives rejected

- **CLI only.** It is useful for developing and testing the engine, but it does not meet APP-01 or APP-02.
- **Native desktop UI.** It can meet the local access requirement without HTTP. It adds desktop integration work alongside container delivery. The browser UI uses the operator's existing browser instead.
- **Separate local engine service.** A process boundary could support hard cancellation. It also adds a protocol and service lifecycle that the V1 workflow does not require.
- **Hosted app in V1.** It would add account and data isolation requirements before the local workflow works. It does not meet APP-03.

## Consequences

- The CLI, job format, and recognition behavior stay independent of the UI. The app does not change the job boundary described in [ADR 0004](0004-job-directory-boundary.md).
- An in-process native call may not stop when a browser request ends. Bound native work and keep a worker process as an option if tests show that hard deadlines are required.
- Run the engine with network access disabled. Separately, test the packaged app: complete the V1 workflow with internet access blocked, and check that the UI is unreachable from another machine on the LAN.
- Supported host platforms, container runtimes, and retention of unfinished jobs remain open. No runtime checks have been run for this proposal.
