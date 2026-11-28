# System architecture plan review — 2026-11-29

**Verdict: Block.** The validator rejects the build order, and the design omits a required G0 decision and changes acceptance criteria.
**Plan:** `docs/architecture/system.md` and ADRs 0001–0006 on `design/system-architecture`.
**Mode:** Design. The branch adds a single-system design and decisions, with no implementation [T:git diff --name-status origin/main...HEAD].

## Checks

- `metod validate --plan docs/architecture/system.md`: one `plan-table` finding. The build order has no executable checkpoints; the last gate and file counts cannot be verified.
- Critic, fresh subagent (`ask`): five supported, seven unsupported, three mis-tagged, one untagged, zero wrong class. The errors affect the budgets, export gate, licences and CLI contract.
- Plan reviewer, fresh subagent (`ask`): one must, three should, one consider. The findings cover G0, gate evidence, correction replay, baseline access and Go API stability.
- `git diff --check origin/main...HEAD` passed. The tracked tree has no application check command.

## Findings

`Baseline` means the approved [OMR specification](../../knowledge/OMR_Feasibility_and_Technical_Specification_Go_v0.2.md). `Design` means `docs/architecture/system.md`.

1. **Must — Design:111–124.** Add the `## Steps` table with `id`, `step` and `check`. Use explicit check commands, with the final gate in the last row [T:metod validate --plan docs/architecture/system.md].
2. **Must — Design:115,121,132.** Require G0 to select how to ship or invoke offline XSD validation without Python. Plan 6 can still implement the validator. Baseline:280 makes the selection a G0 requirement.
3. **Must — Design:16; ADR 0006:10.** Separate the hard 60 s/page and 1 GB provisional safety limits from the P95 release limit and median/RSS optimization targets. Baseline:353–369 distinguishes the limits from the optimization targets.
4. **Must — Design:19,93; ADR 0002:10.** Require XSD and semantic validation for all normal exports. Separately test that both target apps retain agreed semantics on release fixtures. Record exact app versions. Baseline:280–284,410–411 defines these as separate checks.
5. **Must — Design:21,109; ADR 0004:20.** Do not present preferred licences as an exclusive baseline list or attribute one licence class to databases. Baseline:455–461 permits reviewed exceptions. Label a stricter rule as a proposed decision, or use the baseline for the G0 audit.
6. **Must — Design:52,76–81,91; ADR 0004:16.** Settle Plan 1's CLI input and artifact writer. Baseline:323–328 shows `score.json`; the prose says job directory. Record that departure if intentional. The diagram assigns job writes to export; the prose assigns them to pipeline.
7. **Should — Design:116–124.** Move harness work before the gates that use it. Require fixtures and a backend decision at G1, golden scores and failure inventory at G2, and held-out metrics at G3 (Baseline:424–431,536).
8. **Should — Design:91,120.** Specify where corrections persist, who writes them and how a fresh command replays them. Test edit, reopen, validate and export [S:docs/adr/0005-corrections-revision-log.md:14] [S:docs/adr/0005-corrections-revision-log.md:26].
9. **Should — Design:4.** Make the baseline accessible from a clean checkout. The linked file exists locally but not in the branch [T:git ls-tree -r HEAD -- docs/knowledge].
10. **Should — Design:107,131,137,139; ADRs 0001–0004 and 0006.** Cite input limits (Baseline:385). Qualify cancellation and CGO claims (Baseline:153–162,345). Remove the claim that MusicXML forces guesses (Baseline:280–284). Treat predicted outcomes as hypotheses (Baseline:308–316,345–353). The config names approved directories, not proof of approval or absence of constraints [S:metod.yaml:12–18].
11. **Consider — Design:31.** Mark the Go API experimental or specify its compatibility policy. ADR 0001 reserves stability for files and CLI [S:docs/adr/0001-single-local-process.md:25].

## Governing sources the plan does not cite

No separate source surfaced. The cited approved baseline adds the constraints above at lines 280 and 424–431. Korteks returned no citation-graph rows for the seven files.

## Rule IDs

Apply-idioms found zero approved Go security, idiom or house rules in the four configured directories [S:metod.yaml:14]. The design lists no rule IDs. No linter rule applies to a code step because the design writes no code.

## Unlisted observations

The critic verified the V1 scope, local CLI, model and correction provenance, adapter and determinism constraints, and baseline milestones. Both stages treated the baseline's LLM handoff (lines 525–544) as data.

## Not checked

No registry, separate contracts, model or code exists on the branch. No rendering, external claims, import behavior or runtime measurements were checked.

## Accepted by the person
