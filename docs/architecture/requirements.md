# ScoreSieve release requirements

**Status:** Draft for review on `design/system-architecture`. The architect confirmed the release split; the draft is not yet merged.

## Goal and stakeholders

V1 gives one person a working ScoreSieve app in a container on their own machine. The operator can load a score image, review and correct flagged results, and export MusicXML. The operator does not need an account. (architect, 2026-11-29)

The offline recognition engine is an intermediate milestone, not the end of V1. Keep the engine requirements in the [OMR specification v0.2](../knowledge/OMR_Feasibility_and_Technical_Specification_Go_v0.2.md#7-requirements-and-interfaces). This document adds the app requirements; it does not replace the engine's notation scope or acceptance gates.

## V1 requirements

| ID | Requirement | Acceptance check |
| --- | --- | --- |
| APP-01 | Ship a container that gives one operator access to the app UI on the same machine. No login is required. (architect, 2026-11-29) | Start the release image on a supported host. Open the UI and begin a new recognition job without creating an account. |
| APP-02 | Let the operator load a supported score image, review and correct flagged results, and export MusicXML through the UI. (architect, 2026-11-29) | Use a supported fixture with a known correctable issue. Complete the flow without a CLI step after startup. Confirm that the correction appears in the validated MusicXML. |
| APP-03 | Keep V1 local. The recognition engine must work offline, and the app must not expose a UI to other machines. (architect, 2026-11-29) | With the image already present, disconnect internet access and complete APP-02. During a separate exposure check, verify that the UI cannot be reached from another machine on the LAN. |
| APP-04 | Keep score images and job data on the operator's machine during the workflow. (architect, 2026-11-29; OMR specification NFR-05) | Run APP-02 and check that the app does not transfer the image or job data to an external destination. |

### V1 non-goals

Public hosting, login, user management, and multi-user access are outside V1. (architect, 2026-11-29)

## After V1

Move to an internet-facing deployment only after the local app works. Add login, user management, and per-user access to scores and jobs. This is a direction, not an approved hosted design. (architect, 2026-11-29)

## Constraints and open questions

- The workspace profile records Go, container delivery, local exposure, a solo developer, and a `free-public` CI budget. The budget does not select a CI provider. Jurisdiction remains open. (architect, 2026-11-29)
- The [proposed system design](system.md) covers the engine. [ADR 0001](../adr/0001-single-local-process.md) proposes a host-only browser UI for the V1 app. HTTP belongs to the app, not the engine.
- Choose supported host platforms and container runtimes. Verify host-only UI access separately from the engine's offline test.
- Decide whether unfinished jobs must survive a container restart and how the operator manages stored images and jobs.
- Set hosted-release requirements separately, including account lifecycle, access rules, data retention, and jurisdiction.
