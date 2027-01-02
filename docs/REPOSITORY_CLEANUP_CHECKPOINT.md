# Repository Cleanup Checkpoint

**Checkpoint date:** 2026-11-29  
**Default branch:** `main`  
**Audit comparison main SHA:** `02263b146bd2ef644dc0feec67ab6c53c9182ad6` (live main ref verified 2026-11-29 before this documentation append)  
**Latest main verification:** 2026-11-29; exact-main Godot 4.7 CI run #46092280982 passed before this documentation append.  
**Engine target:** Godot 4.7 only  
**Release priority:** Desktop first; Android remains deferred.

This document supersedes older branch counts and branch-state snapshots in `worklist.md`. Historical worklist sections remain useful as context but must not be treated as current repository state.

## Audit inventory

The 2026-11-19 remote branch comparison found 170 branches including `main`:

| Classification against main | Count | Meaning |
|---|---:|---|
| Behind, no unique commits | 43 | Commit tips are already contained in main; deletion candidates after reference checks |
| Ahead only | 4 | Unique work based on current main; preserve for review |
| Diverged | 122 | Unique commits on an older base; require content-level review |
| Main | 1 | Current baseline |

The 43 behind-only branch names and the 122 diverged branch names are recorded in the audit conversation. Do not infer that all diverged branches are valuable; do not delete them without comparing their unique commits, open PRs, and equivalent work on other branches.

Two exact duplicate-tip pairs were identified:
- `feat/phase-09.3-late-act-reload-hardening` and `feat/phase-09.3-reload-acceptance`
- `work/dev-h-frontier-rendered-repeatability` and `work/dev-h-frontier-rendered-repeatability-final`

Duplicate tips are candidates for consolidation, not automatic deletion, until open PR and branch references are checked.

## Preserve and integrate

Four branches are ahead-only relative to main:
- `feat/battlefield-combat-readability` — 27 commits; PR #212
- `feat/civilian-work-action-pass` — 5 commits; PR #210
- `feat/deterministic-directed-fx` — 43 commits; PR #213
- `perf/acer-a0756-live-acceptance-probe` — 3 commits; PR #214

Six open PRs were verified:
- [#212 Battlefield combat readability](https://github.com/shimleabyte/hold-the-keep/pull/212) — review/integrate first, subject to exact-head Godot 4.7 checks.
- [#213 Deterministic directional FX](https://github.com/shimleabyte/hold-the-keep/pull/213) — reconcile after #212 because the production files overlap.
- [#210 Civilian work-action animations](https://github.com/shimleabyte/hold-the-keep/pull/210) — reconcile shared villager logic after combat/animation overlap is understood.
- [#214 Low-end hardware acceptance probe](https://github.com/shimleabyte/hold-the-keep/pull/214) — keep draft until actual Acer Aspire One A0756 measurements are attached; CI is not hardware acceptance.
- [#152 Android ARMv7 controls](https://github.com/shimleabyte/hold-the-keep/pull/152) — park; Android is a later milestone.
- [#150 Android device QA checklist](https://github.com/shimleabyte/hold-the-keep/pull/150) — park with #152.

Do not merge #212, #213, or #210 blindly. Confirm changed-file overlap, current mergeability, exact-head Godot 4.7 CI, and any rendered visual tests before each merge. Keep Android work out of the desktop cleanup path.

## Ordered cleanup plan

### A. Remove fully integrated branches
Delete only the 43 branches proven to have no unique commits, after confirming no open PR head, active automation, or other live reference depends on them. Do not delete the default branch or any branch with unique commits.

**Blocked:** the currently connected GitHub actions expose branch listing and ref updates but no branch-delete operation. Do not emulate deletion with a forced ref update. Retry only when a genuine branch-delete capability is available.

### B. Consolidate diverged branches
For all 122 diverged branches:
1. Compare unique commits and changed-file sets against main.
2. Group branches by identical tip, equivalent patch, feature, or superseded implementation.
3. Map each group to open/closed PRs and existing mainline implementation.
4. Select one canonical implementation per surviving feature.
5. Cherry-pick or rebase only after exact patch review and Godot 4.7 validation.
6. Mark the rest as superseded only when the replacement is proven equivalent.

Do not mass-merge or mass-delete.

### C. Resolve open PRs
Use the integration order above. Resolve conflicts and validate one production concern at a time. Keep #214 pending real hardware measurements and #150/#152 deferred.

### D. Establish a clean baseline
- Keep `main` as the only integration target.
- Require pull requests and successful Godot 4.7 CI before merge.
- Enable branch protection or a ruleset for `main`; at minimum require PR review and the Godot CI check, disallow force pushes and deletion.
- Keep one authoritative worklist and update it only with verified state.
- Record a clean checkpoint SHA after the branch/PR backlog is resolved.

**Protection status at audit:** `main` was unprotected and no repository rulesets were returned. The connected GitHub interface is read-only for protection/ruleset endpoints, so enabling protection remains pending an authorized GitHub settings action.

## Verification baseline

The latest mainline Actions runs previously checked for this checkpoint showed Godot CI, Campaign Simulation QA, and Building Visual QA successful on main SHA `d6a54036f7d7587c6e4cbd7188a620a6f9bc9d19`. Recheck current runs before relying on this as a release gate. A passing CI run is not a substitute for desktop gameplay acceptance.

## Exit criteria

A-D are complete only when:
- The 43 behind-only branches are deleted or explicitly documented as retained with a concrete reason.
- Every diverged branch has a recorded disposition: integrate, retain, superseded, or delete.
- Every open PR has a clear merged/closed/parked disposition with evidence.
- `main` has protection and required checks enabled.
- The new checkpoint SHA is recorded and the worklist no longer presents stale branch counts as current.

Only then move to the next product stage: desktop campaign acceptance, rival civilization/logistics validation, and performance profiling.


## Behind-only branch deletion candidates

The following 43 branch tips were confirmed contained in the audited main SHA. Delete only after checking live PR/workflow references and only when branch-delete capability is available:

```text
art/faction-equipment-silhouette-pass
combat/player-skills-enemy-ai
docs/update-phase-11-integration-status
feat/blacksmith-forge
feat/character-animation-pass
feat/frontier-world-generation-mainline
feat/healer-infirmary
feat/hunter-hunting-lodge
feat/multi-stronghold-campaign
feat/phase-05-resource-worksites
feat/phase-06-factions-territorial-ai-rebased
feat/phase-06-shieldbearer-brace
feat/phase-06.4-faction-raids
feat/phase-06.5-faction-warfare-stress
feat/phase-07-conquest-objectives-mainline
feat/phase-09-balance-performance-release-mainline
feat/phase-10-adaptive-viewport-mainline
feat/regional-control-roads-mainline
feat/responsive-resolution-visual-pass
feat/rival-local-depots-road-delivery
feat/scout-specialist
feat/strategic-map-stage-hud
feat/workplaces-and-specialist-jobs
fix/ci-regression-test-timeouts
fix/hud-discovered-type
fix/rival-worker-cargo-conservation
integrate/data-db-validation-mainline
overhaul/territory-expansion
qa/desktop-export-acceptance
qa/headed-mode-source-export
work/dev-b-faction-ai-components
work/dev-c-autonomous-wave-diagnostic-integrated
work/dev-c-campaign-simulation
work/dev-d-supply-network-decomposition
work/dev-e-save-validator-mainline
work/dev-e-sequential-migration-pipeline-current-main
work/dev-g-hud-widget-modules
work/dev-h-world-generation
work/dev-i-enemy-patrol-controller
work/dev-j-decision-events
work/dev-k-input-command-registry
work/dev-l-archery-range-ranged-training
work/dev-l-barracks-garrison
```


## Work resumed — 2026-11-19

**Main SHA at this update:** `d46a35807aea1218874aa5f9c110d970eaaccd23`

### PR #212 — reviewed, not approved
- Exact head: `6d0ce0f69c4775412f0c9dcbe55fc80bbc1a9d1c`.
- Godot CI, Battlefield Combat Visual QA, Building Visual QA, Campaign Simulation QA, Builder Reachability QA, Autonomous Wave Diagnostic and Role Sprite Visual QA all passed on that exact head.
- Downloaded and inspected the three 1280×720 combat captures.
- Submitted COMMENT review (review ID `5969321353`). The main concern is visual legibility: melee sweep and shield cues are small at gameplay zoom, and the directional building fracture is obscured by the existing damage flash. The evidence proves the hooks execute, not that players can read them quickly.
- Merge remains blocked pending stronger presentation evidence and normal desktop gameplay acceptance.

### PR #213 — CI cancellation diagnosed and corrected
- Previous head: `193270f9d8ba05f1c4cba1269e5bcd10c22b03c7`.
- The previous Godot CI run was cancelled during the player-animation preview's FFmpeg installation step. Import/parse, the regression matrix, Frontier performance diagnostic and construction spike diagnostic had succeeded. The cancellation occurred during apt dependency installation, not during a Godot test.
- Updated `.github/workflows/godot-ci.yml` on the PR branch in commit `50dfdbcdea239e16713d70d5763dff356520b3b4`: raised the playblast job timeout from 10 to 15 minutes and used `--no-install-recommends` for FFmpeg.
- New exact-head validation was triggered on `50dfdbcdea239e16713d70d5763dff356520b3b4`; at the time of this update the Godot matrix was still running/queued. Recheck before disposition.
- The PR remains draft and must be reconciled with #212. Shared production paths include `building.gd`, `combat_visual_feedback.gd`, `enemy_combat_lifecycle.gd`, and `siege_engine_behavior.gd`.

### PR #210 — reviewed, not approved
- Exact head: `c1c87dbb6b01dcfb9e3d7aae5c19d70db5ccd541`.
- Godot CI, Campaign Simulation QA, Builder Reachability QA and Role Sprite Visual QA passed on that exact head.
- Inspected the 1280×720 civilian-role gameplay capture. It holds each role at a single work-animation progress value, so it demonstrates pose differences but not a complete live work cycle.
- Submitted COMMENT review (review ID `5969356029`) requesting a multi-frame live work-cycle capture, particularly for Hunter and Healer.
- Keep draft until #212's `villager.gd` changes are reconciled and dynamic work-cycle evidence exists.

### Diverged-branch sample audit — dispositions are provisional
The following groups were compared against the current mainline and inspected at representative source-file level. These are **superseded candidates**, not deletion approvals:

- `feat/army-command-rival-civilization` and `feat/rival-civilization-expanded-worlds`: both contain older, divergent implementations of ArmyCommand and EnemyCivilization. The old EnemyCivilization uses abstract resource income; current main has visible economic workers, bounded storage, doctrine-specific build/recruitment plans, and persistence. Current main's ArmyCommand is also more strongly typed. Treat these two branches as superseded by main unless a unique feature is found in a complete patch review.
- `feat/title-screen-mode-select`: current main's title screen includes the campaign selector plus landscape, settings, and scroll/responsive handling. The branch is an older, narrower implementation; superseded candidate.
- `feat/final-boss-wave-pacing`: current main has later `wave_spawner.gd` and `campaign_balance_matrix.gd` implementations. Superseded candidate pending a final unique-patch check.
- `feat/frontier-expedition-192x192`: current main already contains 192×192 Expedition support and a newer, broader Frontier implementation. Treat as superseded candidate pending final unique-patch check.
- `feat/low-cost-profession-sprite-art`, `feat/low-cost-profession-sprite-art-mainline`, and `feat/low-cost-profession-sprite-art-mainline-v2`: same 16-path feature family, but current main has different sprite SVG blobs and a newer animation implementation. Do not cherry-pick these branches wholesale; compare any unique art/animation value before marking superseded.
- `feat/phase-09-balance-performance-release` and its `-rebased`, `-v2`, `-v3`, `-v4`, `-v5` variants: overlapping historical release/balance snapshots. Main now has later versions of the balance and release tests. Treat the family as consolidation candidates; identify any unique, unmerged fixes before superseding the whole group.

The sample audit is not a substitute for the required disposition of all 122 branches. Continue with other branch families, especially active PR heads and any unique features not represented in main. No branch was deleted or merged during this audit pass.


### Diverged-branch sample audit — second batch

Compared another 20 branches against current `main`. These are **superseded candidates** because main contains later versions of the same feature/test areas. They still require a final unique-commit check before any deletion:

- Supply/economy family: `feat/phase-02-depot-cost-sources`, `feat/phase-02-outpost-garrisons`, `feat/phase-02-physical-shipments`, `feat/phase-02-supply-pressure`. Main has current tests for depot cost sources, outpost garrisons, physical shipments, local stockpiles, and supply pressure, plus later shipment ledger/dispatch and supply transaction systems.
- Construction family: `feat/phase-05-builder-construction-sites`, `feat/phase-05-construction-queue-ui`, `feat/phase-05.2b-construction-queue`. Main contains the current construction-site system, queue UI and construction regression suite.
- Frontier infrastructure: `feat/phase-05.3a-watchtower-vision`, `feat/phase-05.3b-granary-food-storage`. Main includes watchtower vision, granary storage and building visual progression, with later implementations and tests.
- Enemy/faction behavior family: `feat/phase-06-beast-rider-charge`, `feat/phase-06-faction-camps-patrols`, `feat/phase-06-factions-territorial-ai`, `feat/phase-06-saboteur-disruption`, `feat/phase-06-scout-marking`, `feat/phase-06-scout-marking-mainline`, `feat/phase-06-siege-engine-cycle`, `feat/phase-06.2-composable-behaviors`. Main includes these behavior systems and regression tests; its behavior modules are later/current versions.
- Conquest objective family: `feat/phase-07-conquest-objectives`. Main contains the later campaign objective, faction registry, frontier campaign and multi-stronghold test coverage.

Two branches in this batch were confirmed fully behind main, with no unique commits: `feat/phase-06-factions-territorial-ai-rebased` and `feat/phase-07-conquest-objectives-mainline`. They remain in the 43 deletion candidates and are not deleted because branch deletion is unavailable.

### Current validation snapshot
- Main `d46a35807aea1218874aa5f9c110d970eaaccd23` had a successful Godot CI run (`44454267413`). The documentation update that recorded the latest review/audit state created main `caac028e14d3470cb3bde60bc5bab045e7e12115`; its Godot CI run `44459260701` was queued when checked.
- PR #213 exact-head `50dfdbcdea239e16713d70d5763dff356520b3b4` had 72 checks registered; 24 completed successfully, 4 were in progress, and 2 queued at the last poll. No failures were present in the returned completed checks. Recheck all checks before deciding.
- Exact duplicate-tip scan of all 170 branches found only the two pairs already recorded above. No additional duplicate tips were found.


### Diverged-branch sample audit — third batch

Compared 20 additional branch tips with current main. Main contains the later implementation/test surface for these feature families. Treat the diverged versions as **superseded candidates**, pending a final unique-commit review:

- Biome/resource presentation: `feat/phase-08-biome-prop-identity`, `feat/phase-08.3-frontier-biome-props`, `feat/phase-08.3-resource-cluster-dressing`. Main has Frontier decoration generation and current resource-node rendering.
- Faction/building/combat/audio presentation: `feat/phase-08.4-faction-visual-identity`, `feat/phase-08.5-building-visual-identity`, `feat/phase-08.6-combat-visual-feedback`, `feat/phase-08.7-regional-audio-identity`. Main contains the current faction, building, combat-feedback and audio modules with matching regression coverage.
- Adaptive viewport: `feat/phase-10-adaptive-viewport`. Main has current responsive layout behavior and regression coverage; `feat/phase-10-adaptive-viewport-mainline` and `feat/responsive-resolution-visual-pass` are fully behind main and remain in the 43 deletion candidates.
- Regional control roads: `feat/regional-control-roads`. Main contains the current road/bridge, territory, navigation, shipment and regional-control implementation plus `regional_control_roads` coverage. `feat/regional-control-roads-mainline` is fully behind main and remains in the 43 deletion candidates.

The following branches in this batch were confirmed fully behind main with zero unique commits and are already part of the 43 deletion candidates: `feat/workplaces-and-specialist-jobs`, `feat/multi-stronghold-campaign`, `feat/rival-local-depots-road-delivery`, `feat/scout-specialist`, `feat/strategic-map-stage-hud`, and `feat/character-animation-pass`.

PR #213 follow-up:
- Latest head after the FX visibility correction: `fa617d6d2d02001e7140844cb40b47f1c2ce939c`.
- Increased structural debris to 12 fragments per base burst, larger 3–4 px chunks, brighter contrasting materials, and longer lifetime.
- Strengthened `shot_fx_readability.gd` to assert exactly one `structure_debris` event rather than relying only on total FX particle count.
- Exact-head validation was running at the time of this update: 72 checks registered, 5 completed successfully, 8 in progress and 59 queued. Recheck before disposition.


### Diverged-branch sample audit — workstream and QA branches

The following workstream families have later implementations in main and are **superseded candidates**, subject to final unique-commit review:

- Data validation and simulation diagnostics: `work/dev-a-data-validation`, `work/dev-c-autonomous-wave-diagnostic`, `work/dev-c-campaign-simulation`. Main has the current schema validator, campaign simulation suite and autonomous-wave diagnostic workflow.
- Supply/logistics decomposition: `work/dev-d-shipment-dispatch`, `work/dev-d-shipment-ledger`, `work/dev-d-supply-network-decomposition`, `work/dev-d-supply-pressure`, `work/dev-d-supply-pressure-manager`. Main has current shipment dispatch/ledger, supply pressure and road/logistics systems.
- Save migration/validation: `work/dev-e-canonical-save-migration`, `work/dev-e-canonical-save-migration-final`, `work/dev-e-canonical-save-migration-latest`, `work/dev-e-canonical-save-migration-mainline`, `work/dev-e-save-validator-extraction`, `work/dev-e-save-validator-mainline`, `work/dev-e-sequential-migration-pipeline`. Main has current save migration pipeline, validator and recovery contract.
- Villager role behaviors: `work/dev-f-blacksmith-behavior`, `work/dev-f-builder-behavior`, `work/dev-f-healer-behavior`, `work/dev-f-scout-behavior`, `work/dev-f-villager-archer-combat`, `work/worker-resource-awareness`. Main has dedicated role behavior modules and bounded reachable-work assignment. `work/dev-f-villager-role-architecture` is a separate registry-based architecture proposal; keep for final semantic review rather than deleting automatically.
- UI/world generation: `work/dev-g-construction-queue-panel`, `work/dev-g-outpost-panel`, `work/dev-h-frontier-decoration`, `work/dev-h-frontier-resources`, `work/dev-h-frontier-terrain`, `work/dev-h-rendered-ci-clean`. Main has later panels, batched decoration/resource generation and rendered-world QA.
- Enemy systems: `work/dev-i-enemy-combat-lifecycle`, `work/dev-i-enemy-raid-behavior`, `work/dev-j-decision-events`, `work/dev-k-input-command-registry`, `work/dev-l-archery-range-ranged-training`, `work/dev-l-barracks-garrison`. Main has current lifecycle, decision event, input, ranged training and garrison modules.
- Documentation snapshots: `work/integration-live-status-2026-11-05`, `work/roadmap-audit-implementation`. Main's worklist now points to this current checkpoint.

Additional QA candidates:
- `fix/title-menu-small-viewport`: current main has newer responsive title-screen handling and tests.
- `fix/phase-06.5-stress-parse`: main has the current faction warfare stress suite.
- `test/phase-09-campaign-combat-simulation`: main has current campaign combat simulation coverage.
- `test/save-file-store-recovery-contract`, `test/save-file-store-recovery-mainline`, `test/villager-lifecycle-recovery`: main has later save and villager recovery tests.
- `qa/rival-workforce-headed-acceptance`, `qa/rival-workforce-rendered-acceptance`: main has physical rival workforce and rendered QA coverage.
- `fix/p0-gameplay-ux-combined` has 20 unique commits but is 367 commits behind main and overlaps current player/HUD/combat/wave systems. Keep as a patch-review candidate until every unique fix is compared; do not merge wholesale.

### Performance branches — preserve selected candidates

Main already contains the core changes from several old performance branches:
- `perf/flowfield-time-budget-mainline`: superseded by main's incremental 2,500 µs FlowField rebuild budget and resource-occupancy invalidation.
- `perf/p1-skip-road-pathfield-rebuilds`: main already skips road-only path invalidations.
- `perf/p1-specialist-interceptor-scans`: main already has bounded interceptor/target caches.
- `perf/p2-bounded-wildlife-selection`: main already uses bounded wildlife candidate selection.
- `perf/territory-region-count-cache-mainline`: main already uses per-region land counts.
- `perf/priority-performance-pass`: old overlapping 11-file package; main already has incremental navigation/flow rebuilds, target caches, bounded wildlife selection and debounced villager job assignment. Review unique patches only.

Preserve for targeted performance review:
- `perf/reduce-raid-simulation-scans`: 8 commits ahead / 24 behind main, 4 changed files. It adds a 0.4 s faction-raid validation cadence, cached return targets, timestamp-based blocked-target expiry and squared-distance checks. Current main does not contain all of these optimizations. Candidate for a focused performance PR after the active combat/FX PRs are settled.
- `perf/territory-region-index-mainline`: 1 commit ahead / 228 behind main, 3 changed files. It builds a per-region land-cell index and updates it from buildable-cell changes; main still scans all map cells when applying conquered-region claims. Candidate for targeted review and rebase.
- `perf/p1-village-job-assignment-counters`: retain only if the unique counters reveal a real assignment hotspot; main already debounces job assignment.
- `perf/acer-a0756-live-acceptance-probe` remains PR #214 and requires actual target-device data.

### Performance evidence from main CI

The main SHA `d46a35807aea1218874aa5f9c110d970eaaccd23` produced a successful synthetic performance/transition run on GitHub's generic Linux runner:

| Profile | Map | World creation | Navigation rebuild avg | Territory rebuild avg | Flow rebuild settle | Flow peak frame |
|---|---:|---:|---:|---:|---:|---:|
| Classic | 128 | 718 ms | 12.0 ms | 1.77 ms | 168 ms / 64 frames | 5.50 ms |
| Frontier | 192 | 1,306 ms | 29.6 ms | 3.66 ms | 528 ms / 183 frames | 3.65 ms |
| Expedition | 256 | 2,142 ms | 51.2 ms | 3.62 ms | 367 ms / 134 frames | 3.14 ms |

Construction-completion synchronous transition calls were only 0.34–0.40 ms; the flow-field work was spread across frames. This benchmark does not reproduce a long construction freeze on the CI device. Full navigation rebuild is a startup cost and should not be confused with the incremental dirty-cell update used for normal building changes.

A separate 180-frame performance sample reported:
- Frontier (192): 119 enemies, 82 villagers; wall-frame p50 7.11 ms, p95 9.20 ms, p99 15.39 ms.
- Expedition (256): 108 enemies, 82 villagers; wall-frame p50 7.67 ms, p95 9.91 ms, p99 39.11 ms.

These are short synthetic samples on a generic CI runner, not target-hardware results and not a five-minute soak. The Godot `TIME_PROCESS` monitor reported values much larger than wall-frame time in the same run; do not interpret those as frame latency until the monitor semantics are reconciled. The reported five-minute gameplay slowdown remains unverified and requires a dedicated long-session soak plus the real low-end laptop probe.


## Latest actions — 2026-11-19

**Main SHA at this update:** `09517a54ddea9aa21c4c4f8bf0b5a96da5827f83`

### PR state normalization
All six open PRs are now drafts. This prevents the parked or unaccepted work from being merged accidentally:
- #212 returned to draft after visual review found melee/shield/fracture cues too subtle at gameplay scale. Review comment ID `5969321353`; PR body records the acceptance gap.
- #213 remains draft pending exact-head Godot CI and overlap reconciliation with #212.
- #210 remains draft pending a multi-frame live work-cycle capture and reconciliation of shared `villager.gd` changes. Review comment ID `5969356029`.
- #214 remains draft pending actual Acer Aspire One A0756 measurements.
- #150 and #152 remain draft because Android is deferred. #152 was converted from ready to draft and has a dirty merge state.

### PR #213 implementation follow-up
Latest branch head: `c336f7923e9b522898bd778f311c0382bf68d4d2`.
- Fixed the earlier FFmpeg-install timeout by raising the playblast timeout to 15 minutes and using `--no-install-recommends`.
- Structural debris now spawns just outside the struck face, uses larger 5–6 px material fragments, and renders at high world z-index so it is not hidden by actors.
- The FX unit test asserts the actual structure-debris burst and its bounded particle count. Assertion failures now exit the test instead of hanging until timeout.
- The desktop-scale still is captured at frame 6; the artifact retains the full sequence, including later spread/fade frames.
- Pixel FX Readability QA, Building Visual QA and Campaign Simulation QA passed on exact head `c336f7923e9b522898bd778f311c0382bf68d4d2`. At the latest poll, the full Godot 4.7 run had 19/72 checks completed successfully, 6 in progress, 47 queued, and no failures. Recheck the final result before any merge.
- Submitted follow-up COMMENT review `5969591218`: the debris-visibility concern is resolved by the latest 1280×720 artifact, but full CI and #212 overlap remain.

### A–D status after this work
- A: the 43 behind-only branch candidates remain documented; deletion is still blocked because the GitHub connection exposes no branch-delete operation.
- B: sample disposition has been expanded across supply, construction, faction behavior, presentation, responsive UI, workstream, QA and performance families. Two performance candidates are preserved for targeted integration review. Full disposition of all 122 diverged branches remains incomplete.
- C: all six open PRs are draft; no PR has been merged or closed. This is deliberate because visual acceptance, exact-head checks, hardware evidence, or overlap reconciliation remains outstanding.
- D: the authoritative checkpoint and worklist pointer are in main. Branch protection is still disabled; the connected GitHub tools expose no ruleset/branch-protection write operation.

### Autonomous schedule
The five previous schedules were disabled. The replacement daily `Autonomous repository cleanup` task starts 2026-11-20 at 08:00 Asia/Jakarta and continues A–D from this checkpoint. It must not start Stage E until every A–D exit criterion is verified. Once complete, it disables itself and creates the Stage E task.


## Autonomous continuation — 2026-11-20

**Live main observed before this documentation update:** `e93618fb107e4cb6a1393a25019125014a58e980`  
**Exact-main validation:** Godot CI run [#44462637803](https://github.com/shimleabyte/hold-the-keep/actions/runs/44462637803) completed successfully on that SHA.  
**Live branch inventory:** 170 branches including `main` (100 on page 1, 70 on page 2). This is a refreshed inventory, not a reuse of the 2026-11-19 count.  
**Live open PR inventory:** six PRs, all still open and draft:
- #212 `feat/battlefield-combat-readability` at `6d0ce0f69c4775412f0c9dcbe55fc80bbc1a9d1c`
- #213 `feat/deterministic-directed-fx` at `c336f7923e9b522898bd778f311c0382bf68d4d2`
- #210 `feat/civilian-work-action-pass` at `c1c87dbb6b01dcfb9e3d7aae5c19d70db5ccd541`
- #214 `perf/acer-a0756-live-acceptance-probe` at `23f53abd0698e0ce482def8d9b8ce9c8e1913a8f`
- #150 `docs/android-armv7-device-qa` at `1d2e29063881f6060f08e3ca3e98202196e55531`
- #152 `feat/android-armv7-touch-controls-current-main` at `a405e8f92f1d9df5ebbea0b18a582ab4a073be15`

### A — first live revalidation batch (8 of 43)

Compared each candidate against live `main` SHA `e93618fb107e4cb6a1393a25019125014a58e980`. All eight have `ahead_by = 0`; the branch tips are fully contained in main. The branch-specific Actions queries returned no queued, in-progress, waiting, requested or pending runs. None is an open PR head.

| Branch | Current tip | Behind main |
|---|---|---:|
| `art/faction-equipment-silhouette-pass` | `cf4d6933bb79bdafdf4a6788ddc95b8bd6ed25d1` | 26 |
| `combat/player-skills-enemy-ai` | `ec2a41bd450c58cec2d75b7e3c00f7f02e6717e0` | 1,099 |
| `docs/update-phase-11-integration-status` | `d5c2fe32d5604a9e5c79dccf5257c4150f6f70fe` | 176 |
| `feat/blacksmith-forge` | `e74a90a8df059a37927251c6c3c1ae32bb4ddb18` | 496 |
| `feat/character-animation-pass` | `4b5699018593dc61a1ebf46f8d34ae65535d04db` | 1,007 |
| `feat/frontier-world-generation-mainline` | `ba33b833139fde02be641183755be9aa509cb63e` | 913 |
| `feat/healer-infirmary` | `7dc6ebf32ed7a8162ddcef5e82019d151643c3db` | 513 |
| `feat/hunter-hunting-lodge` | `5ee139f0d4e44d268b1e0667b9d43bcd9ee3f557` | 646 |

The branch-specific Actions queries returned 2, 0, 0, 9, 0, 11, 8 and 26 historical runs respectively; all returned runs were completed. This confirms no active workflow for this batch, not that every historical run passed. The six current open PR heads are listed above and do not reference these eight branches.

**No branch was deleted.** The connected GitHub tool inventory still has no branch-delete operation. `update_ref` only moves a ref and is not deletion; it was not used. The open-PR and active-Actions reference checks above do not constitute an exhaustive scan of every possible Git reference/deployment consumer, so this batch is not marked deletion-complete.

### B — targeted performance branch disposition

**Branch:** `perf/reduce-raid-simulation-scans`  
**Tip:** `9317f225bfe3ed33312a7ec7a7375e4812845ab9`  
**Comparison to live main:** diverged, 8 commits ahead / 26 behind; merge base `8bf589d75c38e8040275def123d118432552bf7b`.  
**Changed files:** 
- `scripts/behaviors/enemies/enemy_raid_behavior.gd` (+30 / -16)
- `scripts/entities/villager.gd` (+37 / -13)
- `scripts/systems/enemy_targeting.gd` (+6 / -5)
- `tests/faction_raids.gd` (+3 / -0)

The eight unique commits introduce cached faction-raid and retreat targets with a 0.4-second validation cadence, immediate invalid/queued-for-deletion target handling, throttled blocked-target expiry cleanup, and squared-distance comparisons in villager/enemy targeting. Current main still performs the corresponding raid target/return-target scans and blocked-target cleanup on the per-tick path, and still uses distance comparisons in those inspected methods. These changes are not already present as an equivalent patch in the inspected main files.

**Disposition: retain.** This is a coherent performance candidate, not a safe wholesale integration: it changes live raid retreat/target invalidation and villager target selection on four production/test paths, and its base is 26 commits behind current main. Exact-head runs on the branch tip passed: Godot CI #42582406421, Builder Reachability QA #42582406443, Role Sprite Visual QA #42582406454 and Campaign Simulation QA #42582406481. Those runs validate the old branch head, not a rebase onto current main. Rebase/patch extraction and exact-head Godot 4.7 regression plus long-session raid/worker soak are still required. No PR was created and no code was merged.

### C — refreshed PR gates

All six PRs remain open and draft. #152 is currently reported non-mergeable; the other five are reported mergeable, which does not satisfy their acceptance gates.

PR #213's current exact head `c336f7923e9b522898bd778f311c0382bf68d4d2` has four completed successful runs: Godot CI #44462439033, Campaign Simulation QA #44462438998, Pixel FX Readability QA #44462439056 and Building Visual QA #44462439075. The 2026-11-20 review records the required shared siege/building damage-path reconciliation with #212: preserve one damage application, derive direction once in `take_damage_from()`, feed it to directional debris, and retain both visual regression assertions. Do not merge until #212's gameplay-readability gate is accepted and the combined head is retested.

#212 remains blocked on normal-speed desktop gameplay readability: the prior 1280×720 capture did not make the melee sweep, shield cue and directional fracture consistently legible. #210 remains blocked on a multi-frame live civilian work-cycle capture and reconciliation of shared `villager.gd` changes. #214 remains draft pending actual Acer Aspire One A0756 measurements; no measurements are claimed. #150 and #152 remain parked because Android is deferred.

No PR was merged or closed during this pass.

### D — current protection capability check

The refreshed branch inventory reports `protected: false` for `main`. The rulesets endpoint returned an empty array. Reading `/branches/main/protection` returned HTTP 403, `Resource not accessible by integration`. The connected GitHub toolset exposes no branch-protection/ruleset write operation. Therefore protection is **not enabled**; do not treat repository admin metadata as proof that the integration can configure it.

### Remaining work

- A: revalidate the remaining 35 behind-only candidates, complete reference checks, and retain all branches until a genuine branch-delete capability exists.
- B: continue bounded, evidence-backed dispositions for the remaining diverged branches; preserve targeted unique work until patch equivalence and current-main validation are established.
- C: keep #212 first, #213 second, and #210 after their shared villager/combat changes are understood; retain the hardware and Android gates.
- D: branch protection remains blocked by the integration's 403/read-write capability gap. Do not mark A–D complete.


## Autonomous continuation — 2026-11-21

**Live main SHA before this checkpoint-only update:** \`5c846c91557c6e2a6a3604c67bb9679fb0559baa\`  
**Main Godot CI:** run [#44656319186](https://github.com/shimleabyte/hold-the-keep/actions/runs/44656319186), run number 1479, completed successfully on that exact SHA.  
**Live branch inventory:** 170 branches (100 on page 1, 70 on page 2). A complete tip scan found exactly the two duplicate-tip groups recorded in section B below.  
**Important count qualification:** the 43/4/122 classification table above is the 2026-11-19 comparison snapshot. The live inventory count was refreshed, but a complete 170-branch ahead/behind reclassification has not been rerun. Do not treat the old 43/4/122 split as current.

### A — second revalidation batch (16 of 43 recorded candidates)

The first eight candidates were re-compared against the current main SHA above, not merely carried forward from the 2026-11-20 comparison. Eight additional unique candidates were also checked. All 16 have \`ahead_by = 0\` and are fully contained in current main.

| Branch | Current tip | Behind current main | Historical workflow runs | Latest exact-tip run |
|---|---|---:|---:|---|
| \`art/faction-equipment-silhouette-pass\` | \`cf4d6933bb79bdafdf4a6788ddc95b8bd6ed25d1\` | 27 | 2 | success |
| \`combat/player-skills-enemy-ai\` | \`ec2a41bd450c58cec2d75b7e3c00f7f02e6717e0\` | 1,100 | 0 | none |
| \`docs/update-phase-11-integration-status\` | \`d5c2fe32d5604a9e5c79dccf5257c4150f6f70fe\` | 177 | 0 | none |
| \`feat/blacksmith-forge\` | \`e74a90a8df059a37927251c6c3c1ae32bb4ddb18\` | 497 | 9 | success |
| \`feat/character-animation-pass\` | \`4b5699018593dc61a1ebf46f8d34ae65535d04db\` | 1,008 | 0 | none |
| \`feat/frontier-world-generation-mainline\` | \`ba33b833139fde02be641183755be9aa509cb63e\` | 914 | 11 | success |
| \`feat/healer-infirmary\` | \`7dc6ebf32ed7a8162ddcef5e82019d151643c3db\` | 514 | 8 | success |
| \`feat/hunter-hunting-lodge\` | \`5ee139f0d4e44d268b1e0667b9d43bcd9ee3f557\` | 647 | 26 | success |
| \`feat/multi-stronghold-campaign\` | \`aa52e91a72412a65aa99b8e75914af1cee678d45\` | 907 | 3 | success |
| \`feat/phase-05-resource-worksites\` | \`8590955dc13b1de62a0480970df6cc4d9b13ab0d\` | 880 | 6 | success |
| \`feat/phase-06-factions-territorial-ai-rebased\` | \`38f6d19dcad0fdb91b206924a75f746f3eccf138\` | 848 | 13 | success |
| \`feat/phase-06-shieldbearer-brace\` | \`639996f9bfa1ae939891bc44afd5266148a9ef07\` | 795 | 2 | success |
| \`feat/phase-06.4-faction-raids\` | \`323fe74969a6c202cf84a0117de62369e19620f9\` | 741 | 7 | success |
| \`feat/phase-06.5-faction-warfare-stress\` | \`a1bf45b85498acb1b74b3857d7753d25fb6fc3a0\` | 729 | 3 | failure |
| \`feat/phase-07-conquest-objectives-mainline\` | \`131e116a3330e0e01af26298ff8529157e335391\` | 845 | 1 | success |
| \`feat/phase-09-balance-performance-release-mainline\` | \`cb7d07a31d3a78b06f46b584bfd9b5d2019683e7\` | 842 | 1 | success |

For all 16, branch-specific Actions queries found no queued, in-progress, waiting, requested, or pending runs. The workflow counts above are historical totals, not active work. The current six open PR heads do not include any of these branches. Branch-qualified all-state PR searches for the eight newly checked candidates returned no PR records. None of the 16 belongs to either duplicate-tip group found in the live 170-branch scan.

The latest exact-tip workflow for \`feat/phase-06.5-faction-warfare-stress\` failed (run #41384326890); this does not affect containment, but it is recorded rather than hidden. The other exact-tip runs listed as successful are historical and do not constitute current-main validation.

**Deletion remains blocked.** The connected GitHub tool inventory still exposes no genuine branch-delete operation. \`update_ref\` only moves a ref and is not deletion; it was not used. The reference checks above cover PR history for the new batch, the current open-PR inventory, branch-specific Actions activity, and duplicate branch tips. They do not prove the absence of every possible external deployment or consumer reference. No branch was deleted. Nineteen of the 43 recorded candidates remain to be revalidated.

### B — exact duplicate-tip groups and dispositions

The refreshed scan of all 170 branch tips found exactly two duplicate-tip groups. Identical tip SHA means the two names point to the same commit graph and tree; the compare file sets below therefore apply identically to both names.

**Reload acceptance group**
- Shared tip: \`c8719082f95d362e62b8a04f5c3d9ca2959da2c4\`.
- Compared with current main: 6 unique commits ahead / 718 behind.
- Changed files: \`tests/README.md\`, \`tests/campaign_reload_hardening.gd\`.
- Branch-qualified PR searches found no PRs for either name. Both branch workflow histories are completed only (6 runs and 1 run); no active run exists.
- \`feat/phase-09.3-reload-acceptance\`: **retain** as canonical name because the unique changed surface is acceptance-test documentation and coverage.
- \`feat/phase-09.3-late-act-reload-hardening\`: **delete-candidate** because its tip is exactly identical to the retained branch. Do not delete until the genuine delete capability exists and reference checks are repeated immediately before deletion.

**Frontier rendered-repeatability group**
- Shared tip: \`65f852d6d923066ad38d2eb360e7299b949f20ff\`.
- Compared with current main: 7 unique commits ahead / 367 behind.
- Changed files: \`.github/workflows/rendered-world-qa.yml\`, \`tests/shot_frontier_seed_compare.gd\`.
- Branch-qualified PR searches found no PRs for either name. The non-final branch has 7 completed historical workflow runs; the final branch has none. Neither has an active run.
- \`work/dev-h-frontier-rendered-repeatability-final\`: **retain** as canonical name.
- \`work/dev-h-frontier-rendered-repeatability\`: **delete-candidate** because its tip is exactly identical to the retained branch. Do not delete until the genuine delete capability exists and reference checks are repeated immediately before deletion.

These four branch dispositions are current and evidence-backed. They do not complete the full diverged-branch audit; the remaining historical diverged set still requires bounded review. The two duplicate groups are not grounds for merging or deleting any unrelated branches.

### C — refreshed PR state and ordered gates

All six PRs remain open and draft. No PR was merged or closed.

| PR | Current head | Current comparison to main | Current disposition |
|---|---|---|---|
| [#212](https://github.com/shimleabyte/hold-the-keep/pull/212) | \`6d0ce0f69c4775412f0c9dcbe55fc80bbc1a9d1c\` | 27 ahead / 9 behind; 14 files | Review first; hold for normal-speed desktop combat readability |
| [#213](https://github.com/shimleabyte/hold-the-keep/pull/213) | \`c336f7923e9b522898bd778f311c0382bf68d4d2\` | 57 ahead / 9 behind; 12 files | Reconcile after #212; shared building/siege damage path |
| [#210](https://github.com/shimleabyte/hold-the-keep/pull/210) | \`c1c87dbb6b01dcfb9e3d7aae5c19d70db5ccd541\` | 5 ahead / 9 behind; 4 files | Wait until shared villager changes are understood and live work-cycle evidence exists |
| [#214](https://github.com/shimleabyte/hold-the-keep/pull/214) | \`23f53abd0698e0ce482def8d9b8ce9c8e1913a8f\` | 3 commits; 1 file | Keep draft; no actual Acer Aspire One A0756 measurements are attached |
| [#150](https://github.com/shimleabyte/hold-the-keep/pull/150) | \`1d2e29063881f6060f08e3ca3e98202196e55531\` | 10 commits; 1 file | Park; Android deferred |
| [#152](https://github.com/shimleabyte/hold-the-keep/pull/152) | \`a405e8f92f1d9df5ebbea0b18a582ab4a073be15\` | 15 commits; 11 files | Park; Android deferred; latest metadata reports non-mergeable |

**#212 first:** exact-head Godot CI #42742842633, Battlefield Combat Visual QA #42742842502, Building Visual QA #42742842653, Campaign Simulation QA #42742842817, Builder Reachability QA #42742842505, Autonomous Wave Diagnostic #42742842641, and Role Sprite Visual QA #42742842469 all completed successfully on its exact head. The only recorded review is COMMENTED, not approval. The prior 1280×720 captures still do not establish rapid normal-speed readability of the melee sweep, shield cue, and directional fracture mark. Do not merge.

The #212 metadata reads disagreed on mergeability: \`get_pr_info\` reported true while the separate PR fetch snapshot reported false. Treat mergeability as requiring a fresh consistent read before any future merge attempt. This disagreement does not change the acceptance hold.

**#213 second:** exact-head Godot CI #44462439033, Campaign Simulation QA #44462438998, Pixel FX Readability QA #44462439056, and Building Visual QA #44462439075 all completed successfully on \`c336f7923e9b522898bd778f311c0382bf68d4d2\`. The latest COMMENTED review resolves the debris-visibility concern but documents a concrete overlap with #212 in \`building.gd\`, \`siege_engine_behavior.gd\`, and \`tests/siege_engine_behavior.gd\`. Preserve one damage application, derive direction once in \`take_damage_from()\`, pass that direction into directional debris, and retain both visual assertions. Reconcile and rerun exact-head Godot 4.7 plus both rendered QA workflows after #212 is accepted.

**#210 after shared changes:** exact-head Godot CI #42745235410, Campaign Simulation QA #42745235375, Builder Reachability QA #42745235349, and Role Sprite Visual QA #42745235471 all completed successfully on its exact head. Its only recorded review is COMMENTED. The current evidence remains a fixed-pose comparison rather than a multi-frame live work cycle; keep draft until Hunter/Healer work-cycle evidence exists and #212's \`villager.gd\` changes are reconciled.

#214 remains gated on real hardware measurements, not CI. #150 and #152 remain parked. No merge or closure is authorized by this evidence.

### D — protection and worklist baseline

- The live branch inventory reports \`main.protected = false\`.
- The rulesets endpoint returns an empty array.
- Reading \`/branches/main/protection\` returned HTTP 403: \`Resource not accessible by integration\`.
- The connected GitHub tool inventory exposes no branch-protection/ruleset write operation and no branch-delete operation. Protection is **not enabled**.
- \`worklist.md\` was fetched from current main and still contains the pointer to \`docs/REPOSITORY_CLEANUP_CHECKPOINT.md\`; no worklist edit was needed.
- The current code baseline SHA and successful Godot CI run are recorded at the top of this section. They are not the final A–D SHA because branch dispositions, PR gates, deletion capability, and branch protection remain unresolved.

### Remaining work after 2026-11-21

- A: revalidate the remaining 19 recorded behind-only candidates against a freshly read main; repeat PR/workflow/reference checks; retain branches until genuine deletion is available.
- B: continue bounded, complete dispositions for the remaining diverged branches. Do not convert provisional superseded candidates into final dispositions without unique-commit and patch-equivalence evidence.
- C: keep #212 first, #213 second, #210 third; resolve only after review, exact-head Godot 4.7 checks, rendered acceptance, and conflict reconciliation. Keep #214 and Android PRs parked.
- D: establish actual branch protection/rulesets through a capability that has the required administration permission. Do not mark protection enabled based on repository admin metadata alone.

A–D remain incomplete. Stage E has not started.


### A — third revalidation batch (24 of 43 recorded candidates)

Eight more recorded candidates were compared against live main SHA \`cd84c309965a73a85795cf5fa5d83072ca2200ad\`. All eight have \`ahead_by = 0\` and are fully contained in that mainline snapshot.

| Branch | Current tip | Behind current main | Historical workflow runs | Latest exact-tip run |
|---|---|---:|---:|---|
| \`feat/phase-10-adaptive-viewport-mainline\` | \`c315002c01ace530a85948e86183d180cf560755\` | 840 | 1 | success |
| \`feat/regional-control-roads-mainline\` | \`1cda66041cfd9efc81ce26efcbe2448f7d5d1b21\` | 916 | 11 | success |
| \`feat/responsive-resolution-visual-pass\` | \`efa34eb0dd61d7b1b50647a96996ed9a4179b3bb\` | 1,020 | 0 | none |
| \`feat/rival-local-depots-road-delivery\` | \`04c76d6c8bd4a881c8139a1de6c5c798a383ed8e\` | 41 | 0 | none |
| \`feat/scout-specialist\` | \`6d92bb21e5ca4dcffe8db292bfe17f84020cd6ce\` | 576 | 11 | success |
| \`feat/strategic-map-stage-hud\` | \`656b049f5cb38137e5edefd8895bfc4bb6823025\` | 1,058 | 0 | none |
| \`feat/workplaces-and-specialist-jobs\` | \`8252ffec6289fd925819603aa98f3a2f80fce691\` | 909 | 9 | success |
| \`fix/ci-regression-test-timeouts\` | \`bf92f2acbcd051cac5aae4bc28d1701de2c88d08\` | 960 | 3 | failure |

All eight branch-specific Actions queries returned no active runs. The current six open PR heads do not reference these branches, and the refreshed duplicate-tip scan found no duplicate alias among them. The exact-tip runs for \`fix/ci-regression-test-timeouts\` failed (runs #41289742362 and #41289685804); record this as historical branch evidence, not as a passing validation claim. No branch was deleted.

A now has 24 of the 43 recorded candidates revalidated against a recent live main snapshot. Nineteen remain. This does not waive the repeated reference checks required immediately before any future deletion.

**Latest-main CI after the prior checkpoint update:** Godot CI run #44850521099 is queued on main SHA \`cd84c309965a73a85795cf5fa5d83072ca2200ad\`. The previously successful run #44656319186 applies to the prior main SHA \`5c846c91557c6e2a6a3604c67bb9679fb0559baa\`; do not describe the queued run as passed.

## Autonomous continuation - 2026-11-22

**Live main SHA before this checkpoint-only update:** 66c7c12b5d4a4e37a31602831af2599541385bb7. Its verified parent is cd84c309965a73a85795cf5fa5d83072ca2200ad. The previous 24 candidate checks were made against that parent, so their containment remains transitive on this main head.  
**Main Godot CI:** run [#44850630034](https://github.com/shimleabyte/hold-the-keep/actions/runs/44850630034), run number 1481, completed successfully on exact SHA 66c7c12b5d4a4e37a31602831af2599541385bb7.  
**Live branch inventory:** 170 branches (100 on page one, 70 on page two).  
**Live open PR inventory:** six: #212, #213, #210, #214, #150, and #152.

### A - final recorded-candidate containment batch (43 of 43)

The final 19 names from the recorded 43-candidate list were fetched by exact Git ref and compared against current main SHA 66c7c12b5d4a4e37a31602831af2599541385bb7. Every comparison returned ahead_by = 0 and zero unique commits. Each branch-qualified all-state PR search returned no PR records. Each branch Actions query returned no queued, in-progress, waiting, requested, or pending runs.

| Branch | Exact tip | Behind current main | Historical Actions runs | Latest exact-tip evidence |
|---|---|---:|---:|---|
| fix/hud-discovered-type | 8620a2de038bf6db5857e7f313377eae727edff7 | 1,100 | 0 | none |
| fix/rival-worker-cargo-conservation | a9c5319f3a4249dd27fb908960094aec530cac68 | 119 | 0 | none |
| integrate/data-db-validation-mainline | 1c3cbde5c4ea81003953ea3e88196e910c1168f9 | 469 | 1 | success on exact tip |
| overhaul/territory-expansion | 56cf47d0a5811c70b670d2fd68dce1f0ae01a3c0 | 1,130 | 0 | none |
| qa/desktop-export-acceptance | 1bf731378f95748579a0fc5c119724eb06bbbd8e | 233 | 0 | none |
| qa/headed-mode-source-export | 185888507a0197ef50711672948f118844daf122 | 36 | 1 | latest success was on older SHA aff8f602cea72c35bb3888c17a82044a81ae6ab5, not this tip |
| work/dev-b-faction-ai-components | e8a7dfa240a634947d884489e69271cfc6b8eacb | 475 | 2 | latest success on exact tip; older run cancelled |
| work/dev-c-autonomous-wave-diagnostic-integrated | 6bce640a5708aa342bdf43d80f4924f47fdcbc6e | 366 | 0 | none |
| work/dev-c-campaign-simulation | cec36b62ce376c96d88f665be2295d072e696227 | 474 | 2 | latest two runs successful on exact tip |
| work/dev-d-supply-network-decomposition | 9615e818ace3f785e902fd44200a14736848e80c | 456 | 2 | latest two runs successful on exact tip |
| work/dev-e-save-validator-mainline | b1b8cd952c99643aa22c31ae946c0300ad5fa5e4 | 436 | 4 | latest two runs successful on exact tip |
| work/dev-e-sequential-migration-pipeline-current-main | 0c390ee35b9929ac8d68766decbd9e31f9998e65 | 421 | 2 | latest two runs successful on exact tip |
| work/dev-g-hud-widget-modules | b834eff1cfd579561705519a318dc1a013af6c37 | 390 | 2 | latest two runs successful on exact tip |
| work/dev-h-world-generation | f695f940346be2146a281b8fa83772326e8d7ffc | 431 | 2 | latest two runs successful on exact tip |
| work/dev-i-enemy-patrol-controller | 3c1f50b24775de1312feef1c7c6acfd7b2c07d13 | 464 | 2 | latest success on exact tip; one older success |
| work/dev-j-decision-events | 84b43d311021cf2a719341189007eb82581d37ef | 459 | 15 | latest two runs successful on exact tip |
| work/dev-k-input-command-registry | 28675b868552f158ff107350ad93b25f6e079ca0 | 444 | 2 | latest two runs successful on exact tip |
| work/dev-l-archery-range-ranged-training | f95a89791dcffb14dd09e53fdbc47dcddc771a5a | 403 | 4 | latest two runs successful on exact tip |
| work/dev-l-barracks-garrison | 4c9203c61854a683f8c5dd76eca0ea3bdc81f845 | 430 | 8 | latest two runs successful on exact tip |

The prior 24 candidates are documented in the 2026-11-20 and 2026-11-21 sections above. Their checks covered containment, current PR-head exclusion, branch-specific Actions activity, and the duplicate-tip inventory. Because current main is a direct child of the SHA used for those comparisons, their contained tips remain contained on this current main.

**A containment result:** all 43 recorded candidates are now proven to have zero unique commits relative to current main. For the final 19, branch-specific PR searches found no records and no active Actions runs. Historical workflow totals are not interpreted as current activity. No candidate was deleted.

**A remains blocked, not complete.** The connected GitHub tool inventory exposes no genuine branch-delete operation. The available update_ref action only moves a ref, optionally with force; it is not deletion and was not used. The integration also exposes no supported deployment/reference enumeration action, so absence of every possible external deployment or consumer reference cannot be proven. Retain all 43 branches. Do not attempt ref updates as deletion.

### B - diverged-branch audit status

No new diverged-branch disposition was finalized in this run. The two exact duplicate-tip groups and their retain/delete-candidate dispositions remain as recorded in the 2026-11-21 section. The performance branch perf/reduce-raid-simulation-scans remains retain pending rebase/patch extraction and fresh Godot 4.7 validation. Other sample superseded candidates remain provisional until their unique commits and patch equivalence are reviewed. The full diverged-branch inventory still lacks a final disposition for every branch. No integration, merge, or branch deletion was performed.

### C - refreshed ordered PR review

**PR #212 - first review**

- Current state: open, draft, mergeable = false; head 6d0ce0f69c4775412f0c9dcbe55fc80bbc1a9d1c; base SHA d6a54036f7d7587c6e4cbd7188a620a6f9bc9d19.
- Current comparison to main: 27 commits ahead / 11 behind; 14 changed files.
- Changed files: .github/workflows/combat-visual-qa.yml; scripts/behaviors/enemies/enemy_combat_lifecycle.gd; scripts/behaviors/shieldbearer_behavior.gd; scripts/behaviors/siege_engine_behavior.gd; scripts/entities/arrow.gd; scripts/entities/building.gd; scripts/entities/combat_visual_feedback.gd; scripts/entities/enemy.gd; scripts/entities/enemy_bolt.gd; scripts/entities/player.gd; scripts/entities/villager.gd; tests/combat_visual_feedback.gd; tests/shot_combat_engagement.gd; tests/siege_engine_behavior.gd.
- Review state: one COMMENTED review, no approval. The review says the melee sweep and shield cue remain difficult to read at gameplay zoom and the building fracture is obscured by the hit flash. No normal-speed desktop gameplay acceptance has been attached.
- Exact-head successful runs: [Godot CI #42742842633](https://github.com/shimleabyte/hold-the-keep/actions/runs/42742842633), [Battlefield Combat Visual QA #42742842502](https://github.com/shimleabyte/hold-the-keep/actions/runs/42742842502), [Building Visual QA #42742842653](https://github.com/shimleabyte/hold-the-keep/actions/runs/42742842653), [Campaign Simulation QA #42742842817](https://github.com/shimleabyte/hold-the-keep/actions/runs/42742842817), [Builder Reachability QA #42742842505](https://github.com/shimleabyte/hold-the-keep/actions/runs/42742842505), [Autonomous Wave Diagnostic #42742842641](https://github.com/shimleabyte/hold-the-keep/actions/runs/42742842641), and [Role Sprite Visual QA #42742842469](https://github.com/shimleabyte/hold-the-keep/actions/runs/42742842469). All are successful on the exact head.
- Decision: do not merge. The visual/gameplay acceptance gate remains unresolved; mergeability is currently false.

**PR #213 - second review and overlap reconciliation**

- Current state: open, draft, mergeable = false; head c336f7923e9b522898bd778f311c0382bf68d4d2; base SHA d6a54036f7d7587c6e4cbd7188a620a6f9bc9d19.
- Current comparison to main: 57 commits ahead / 11 behind; 12 changed files.
- Exact-head successful runs: [Godot CI #44462439033](https://github.com/shimleabyte/hold-the-keep/actions/runs/44462439033), [Campaign Simulation QA #44462438998](https://github.com/shimleabyte/hold-the-keep/actions/runs/44462438998), [Pixel FX Readability QA #44462439056](https://github.com/shimleabyte/hold-the-keep/actions/runs/44462439056), and [Building Visual QA #44462439075](https://github.com/shimleabyte/hold-the-keep/actions/runs/44462439075).
- Three COMMENTED reviews are recorded; no approval. The latest review identifies the exact shared patch in scripts/behaviors/siege_engine_behavior.gd, scripts/entities/building.gd, and tests/siege_engine_behavior.gd.
- Reconciliation requirement: keep one damage application. In the combined building path, take_damage_from() must derive the source-side direction once, set the directional fracture state, and forward that same direction into the directional-debris take_damage() overload. Both normal siege and faction-assault impact paths should prefer take_damage_from() when supported, with a one-argument fallback for other target types. Keep both the directional-fracture assertion and the single structure_debris-burst assertion. Do not independently apply damage or emit duplicate debris.
- Decision: do not merge or rebase into main yet. #212's gameplay-readability gate remains unresolved; after that gate is accepted, reconcile the shared path and rerun exact-head Godot 4.7 plus both rendered workflows on the combined head.

**PR #210 - third, after shared villager changes**

- Current state: open, draft, mergeable = false; head c1c87dbb6b01dcfb9e3d7aae5c19d70db5ccd541; base SHA d6a54036f7d7587c6e4cbd7188a620a6f9bc9d19.
- Current comparison to main: 5 commits ahead / 11 behind; 4 changed files: scripts/entities/sprite_anim.gd, scripts/entities/villager.gd, tests/animation_motion.gd, tests/shot_role_sprite_gameplay.gd.
- Review state: one COMMENTED review, no approval. It says the current capture fixes each role at manual_progress = 0.30, proving pose differences but not a live multi-frame work cycle. Hunter/Healer cycle evidence and reconciliation of shared villager.gd changes remain outstanding.
- Exact-head successful runs: [Godot CI #42745235410](https://github.com/shimleabyte/hold-the-keep/actions/runs/42745235410), [Campaign Simulation QA #42745235375](https://github.com/shimleabyte/hold-the-keep/actions/runs/42745235375), [Builder Reachability QA #42745235349](https://github.com/shimleabyte/hold-the-keep/actions/runs/42745235349), and [Role Sprite Visual QA #42745235471](https://github.com/shimleabyte/hold-the-keep/actions/runs/42745235471).
- Decision: keep draft. Do not integrate until #212 and the shared villager path are understood and live work-cycle evidence exists.

**Other PRs**

- #214 remains open and draft at 23f53abd0698e0ce482def8d9b8ce9c8e1913a8f. No actual Acer Aspire One A0756 measurements are attached; CI is not hardware acceptance.
- #150 remains open and draft at 1d2e29063881f6060f08e3ca3e98202196e55531. Android remains deferred.
- #152 remains open and draft at a405e8f92f1d9df5ebbea0b18a582ab4a073be15. Android remains deferred; current metadata reports mergeable = false.
- No PR was merged or closed.

### D - protection and worklist

- Current main branch metadata reports protected = false.
- The rulesets endpoint returns an empty array.
- Reading /branches/main/protection returns HTTP 403: Resource not accessible by integration.
- No branch-protection or ruleset write operation is exposed by the connected GitHub tools. Protection is not enabled.
- worklist.md was fetched and still points to docs/REPOSITORY_CLEANUP_CHECKPOINT.md. No worklist edit was needed.
- The successful main Godot CI run recorded above applies to pre-checkpoint-update SHA 66c7c12b5d4a4e37a31602831af2599541385bb7. The commit created by this checkpoint update must be checked separately; it is not the final A-D baseline.

### Remaining work after 2026-11-22

- A: all 43 recorded candidates are confirmed behind-only, but deletion is blocked by the missing genuine delete operation and reference enumeration is not exhaustive. Retain them. Recheck references immediately before any future deletion.
- B: finish evidence-backed disposition for the full diverged inventory. Existing provisional superseded candidates are not final; continue bounded batches and prioritize unique patch review.
- C: #212 remains first and blocked on normal-speed gameplay readability; #213 remains second and must use the documented one-damage shared path; #210 remains third and needs live work-cycle evidence. Keep #214 and Android PRs parked.
- D: establish branch protection through a connection with branch-administration write capability. Keep the worklist pointer unchanged.
- A-D remain incomplete. Stage E has not started.


## Work resumed — 2026-11-23

**Live main:** `726d968b2189fcf455f8fe9b711c52e247daf13c`  
**Live branch inventory:** 170 branches (100 on page one, 70 on page two).  
**Current main Godot 4.7 CI:** [run #44970532321](https://github.com/shimleabyte/hold-the-keep/actions/runs/44970532321) — completed successfully on exact main SHA `726d968b2189fcf455f8fe9b711c52e247daf13c`.

### A — containment continuity and blockers

- The current main is exactly one commit ahead of the last 43-candidate verification SHA `66c7c12b5d4a4e37a31602831af2599541385bb7`; the intervening commit changes only this checkpoint document. Therefore the previously verified 43 tips remain ancestors of current main.
- The live branch listing still contains 170 branches. The two exact duplicate-tip pairs remain the only duplicate groups found in the full live branch listing.
- No branch was deleted. The connected GitHub tool inventory still has no genuine branch-delete operation; `update_ref` is not deletion and remains prohibited. The available integration also has no supported exhaustive deployment/external-consumer reference enumeration. Keep all 43 candidates intact.

### B — active Android PR-head batch

Two diverged branches with active PRs were compared against current main and retained because Android remains deferred. Their changed-file sets do not overlap, and their tips are not duplicates.

**`docs/android-armv7-device-qa` — retain**
- Exact tip: `1d2e29063881f6060f08e3ca3e98202196e55531`.
- Current comparison: 10 unique commits ahead, 247 commits behind; one changed file, `docs/ANDROID_DEVICE_QA.md`.
- PR history by exact head: PR #150 only; open and draft. No reviews are recorded.
- Exact-tip workflow: [Godot CI #42052408684](https://github.com/shimleabyte/hold-the-keep/actions/runs/42052408684) — cancelled. Other branch runs belong to older tips; no active run was returned.
- Disposition: retain with PR #150 parked. Documentation does not establish physical Android-device acceptance, and Android is deferred.

**`feat/android-armv7-touch-controls-current-main` — retain**
- Exact tip: `a405e8f92f1d9df5ebbea0b18a582ab4a073be15`.
- Current comparison: 15 unique commits ahead, 246 commits behind; 11 changed files: `.github/workflows/godot-ci.yml`, `.gitignore`, `README.md`, `export_presets.cfg`, `project.godot`, `scripts/ui/hud.gd`, `scripts/ui/mobile_controls.gd`, `tests/README.md`, `tests/android_touch_controls.gd`, `tools/export_android_armv7.sh`, and `tools/run_tests.sh`.
- PR history by exact head: PR #152 only; open and draft, mergeable=false. No reviews are recorded.
- Exact-tip workflows: [Godot CI #42053035559](https://github.com/shimleabyte/hold-the-keep/actions/runs/42053035559) and [Campaign Simulation QA #42053035136](https://github.com/shimleabyte/hold-the-keep/actions/runs/42053035136) — both successful. No active run was returned.
- Disposition: retain with PR #152 parked. Green CI does not override the explicit Android deferral or substitute for physical ARMv7 acceptance.

### C — ordered PR #212 refresh

- PR #212 remains open and draft at exact head `6d0ce0f69c4775412f0c9dcbe55fc80bbc1a9d1c`; current metadata reports mergeable=true.
- Current comparison to main: 27 unique commits ahead, 12 behind; 14 changed files. The changed-file set is unchanged from the prior review.
- Exact-head Godot 4.7 and all six associated rendered/diagnostic workflows remain successful: Godot CI #42742842633, Battlefield Combat Visual QA #42742842502, Building Visual QA #42742842653, Campaign Simulation QA #42742842817, Builder Reachability QA #42742842505, Autonomous Wave Diagnostic #42742842641, and Role Sprite Visual QA #42742842469.
- The only review remains COMMENTED, not APPROVED. Its readability findings remain unresolved: melee sweep and shield cue are difficult to distinguish at gameplay zoom, and the building fracture is obscured by the damage flash. No normal-speed desktop gameplay acceptance evidence has been attached.
- Decision: do not merge #212. Mergeability=true is not a substitute for the outstanding visual/gameplay acceptance gate. Continue to #213 reconciliation only after the #212 gate is resolved.

### D — current baseline check

- Current main is unprotected in the live branch listing.
- Rulesets GET still returns an empty array. Branch-protection GET still returns HTTP 403 `Resource not accessible by integration`; no branch-protection/ruleset write operation is exposed. Protection is not enabled.
- `worklist.md` was re-fetched; its first section still points to this authoritative checkpoint. No edit was needed.
- Current main SHA and exact-head Godot CI are recorded above. This is not the final A–D baseline because branch dispositions, PR dispositions, and protection remain unresolved.

**A–D remain incomplete. Stage E has not started.**


### B — diverged-branch audit, bounded batch (2026-11-23)

All comparisons below used current `main` SHA `3a100374021ce3e488cf5bf3c88bd5cc25f9d5d5`. The batch was limited to three branches; no integration or deletion was performed.

**`animation/player-motion-timing` — superseded**
- Exact tip: `e63c1ecf5b70ad3b9ca37054a8b7c5bdd7c3f022`; 28 unique commits ahead / 157 behind; 13 changed paths.
- PR #181 is closed unmerged. Its closure body records a source-level reconciliation against main: `.github/workflows/godot-ci.yml`, `assets/sprites/player.svg`, `docs/ANIMATION_DIRECTION.md`, `scripts/entities/player.gd`, `tests/player_attack_sprite_pose.gd`, `tests/role_sprite_identity.gd`, and `tests/shot_animation.gd` match the PR head byte-for-byte.
- `scripts/entities/sprite_anim.gd` differs only in documentation/comment text and the obsolete Hurt busy-state behavior. Main intentionally keeps Hurt presentation from locking the action state. The branch's `tests/animation_motion.gd` expects the old Hurt pose at frame 20 and busy state; main tests the authored Hurt range beginning at frame 42 and non-locking presentation. Phase 08 plan/context/worklist entries on the branch are stale.
- Exact-tip workflows: Role Sprite Visual QA, Campaign Simulation QA, Autonomous Wave Diagnostic and Rendered World QA passed; Godot CI [#42348957431](https://github.com/shimleabyte/hold-the-keep/actions/runs/42348957431) failed. No active workflow run or remaining PR reference was found.
- Disposition: superseded. PR #181 explicitly records no unique required production change; retain as historical reference only if needed. Do not integrate its obsolete Hurt behavior.

**`baseline/frontier-expedition-perf-8bf589d` — delete-candidate**
- Exact tip: `2972b816b2f5ee931a6ad896fb2411b04e0420ec`; 1 unique commit ahead / 31 behind; one changed path, `README.md`.
- The entire unique patch is a temporary HTML comment marker used to trigger the pre-optimization Frontier performance workload. PR #209 is closed unmerged; its body says the measurement-only baseline completed, the branch was never intended for merge, and the PR was closed after baseline artifacts were collected.
- Exact-tip Godot CI [#42589126427](https://github.com/shimleabyte/hold-the-keep/actions/runs/42589126427) passed. No active workflow or other PR reference was found.
- Disposition: delete-candidate, not integrate. The unique marker has served its measurement purpose and carries no production code. Keep the branch until a genuine branch-delete capability and final live-reference check are available.

**`docs/phase-06-mainline-acceptance` — superseded**
- Exact tip: `728cc0a24952ffb3c2c54a32e0f3721fd048f4a0`; 1 unique commit ahead / 731 behind; four changed paths: `CONTEXT.md`, `ROADMAP_NEXT_LEVEL.md`, `docs/plans/phase-06-plan.md`, and `tests/README.md`.
- PR #49 is closed unmerged. Its closure comment explicitly says the Phase 06 correction was reconciled into current main documentation and that merging this historical snapshot would reintroduce outdated roadmap/context content.
- Exact-tip Godot CI [#41395857009](https://github.com/shimleabyte/hold-the-keep/actions/runs/41395857009) passed. No active workflow or other PR reference was found.
- Disposition: superseded. No production code is present in the unique patch; do not merge the stale documentation snapshot.

**Batch result:** 2 superseded, 1 delete-candidate, 0 integrate, 0 retain. No duplicate tips within this batch. The only exact duplicate-tip groups in the full 170-branch inventory remain the two pairs already listed above.

**Main CI note:** before this checkpoint append, Godot CI run [#45093388907](https://github.com/shimleabyte/hold-the-keep/actions/runs/45093388907) for SHA `3a100374021ce3e488cf5bf3c88bd5cc25f9d5d5` was queued, not green. Do not treat it as a verified pass. The append itself is documentation-only and creates a new main commit; verify its own run separately.


### B/C — live PR-head reclassification and ordered reconciliation (2026-11-23)

All comparisons in this section use exact current-main snapshot `b730a047815085b2b35dbc49b7a0ccf341658f37`. The live inventory is still 170 branches, but the historical `43 behind / 4 ahead / 122 diverged` classification is stale and is not reused. The four previously ahead-only PR heads are now diverged because current main has advanced 14 commits beyond their recorded base.

**Active PR branch dispositions**
- `feat/battlefield-combat-readability` — retain; PR #212; 27 unique commits ahead / 14 behind; 14 changed files.
- `feat/deterministic-directed-fx` — retain; PR #213; 57 unique commits ahead / 14 behind; 12 changed files.
- `feat/civilian-work-action-pass` — retain; PR #210; 5 unique commits ahead / 14 behind; 4 changed files.
- `perf/acer-a0756-live-acceptance-probe` — retain; PR #214; 3 unique commits ahead / 14 behind; one changed file.
- `docs/android-armv7-device-qa` — retain; PR #150; 10 unique commits ahead / 249 behind; one changed file.
- `feat/android-armv7-touch-controls-current-main` — retain; PR #152; 15 unique commits ahead / 248 behind; 11 changed files.

These six branches remain retained because their open PRs have explicit acceptance/deferral gates. None is integrated or deleted. The remaining live diverged-branch inventory still requires bounded review; do not infer a completed disposition count from this sample.

**PR #212 — first, acceptance still blocked**
- Open/draft, exact head `6d0ce0f69c4775412f0c9dcbe55fc80bbc1a9d1c`, mergeable=true; 27 ahead / 14 behind on the exact `b730a...` comparison; 14 changed files.
- Seven exact-head Godot 4.7/rendered/diagnostic workflows remain successful: Godot CI #42742842633, Battlefield Combat Visual QA #42742842502, Building Visual QA #42742842653, Campaign Simulation QA #42742842817, Builder Reachability QA #42742842505, Autonomous Wave Diagnostic #42742842641, and Role Sprite Visual QA #42742842469.
- One COMMENTED review, no approval. The normal-speed desktop readability acceptance remains absent; the review's melee sweep, shield cue and building-fracture legibility findings remain unresolved.
- Decision: retain and do not merge. Current mergeability=true does not satisfy the human visual acceptance gate.

**PR #213 — second, overlap reconciled at patch level**
- Open/draft, exact head `c336f7923e9b522898bd778f311c0382bf68d4d2`, mergeable=false; 57 ahead / 14 behind on the exact `b730a...` comparison; 12 changed files.
- Exact-head Godot 4.7 CI #44462439033, Pixel FX Readability QA #44462439056, Building Visual QA #44462439075 and Campaign Simulation QA #44462438998 all passed.
- Three COMMENTED reviews, no approval. The latest review identifies six shared changed paths with #212: `scripts/behaviors/enemies/enemy_combat_lifecycle.gd`, `scripts/behaviors/siege_engine_behavior.gd`, `scripts/entities/building.gd`, `scripts/entities/combat_visual_feedback.gd`, `tests/combat_visual_feedback.gd`, and `tests/siege_engine_behavior.gd`.
- The concrete non-composable hunk is the building/siege damage path. #212 routes siege impacts through `take_damage_from(amount, actor.global_position)`; #213 currently calls `take_damage(amount, -aim.normalized())` in both normal siege and faction-assault paths. #212 adds the source-aware fracture hook; #213 adds the optional directional-debris overload.
- Required combined implementation: one damage application only. `take_damage_from()` must derive source-side direction once, set the fracture state, and forward that direction into the directional-debris `take_damage()` overload. Both siege impact paths should prefer `take_damage_from()` when available and preserve a one-argument fallback for other target types. Keep both the directional-fracture and exactly-one-`structure_debris` regression assertions. The remaining shared-file changes are separate function/hunk edits and appear composable from the current patches.
- The later FX review confirms the larger debris is visible in the 1280×720 frame-6 capture, resolving that specific debris-visibility concern. The PR still lacks #212 acceptance and is not mergeable.
- Decision: retain, do not merge or rebase into main until #212's visual gate is accepted. Then make the one-path reconciliation and rerun exact-head Godot 4.7, Pixel FX Readability QA and Building Visual QA on the combined head.

**PR #210 — third, shared villager path understood**
- Open/draft, exact head `c1c87dbb6b01dcfb9e3d7aae5c19d70db5ccd541`, mergeable=false; 5 ahead / 14 behind on the exact `b730a...` comparison; four changed files: `scripts/entities/sprite_anim.gd`, `scripts/entities/villager.gd`, `tests/animation_motion.gd`, and `tests/shot_role_sprite_gameplay.gd`.
- Exact-head Godot CI #42745235410, Campaign Simulation QA #42745235375, Builder Reachability QA #42745235349 and Role Sprite Visual QA #42745235471 all passed.
- One COMMENTED review, no approval. The gameplay capture pins all roles at `manual_progress = 0.30`; it demonstrates pose differences, not a live multi-frame work cycle. Hunter/Healer work-cycle evidence is still required.
- #210 and #212 both change `villager.gd`, but the reviewed hunks are separate: #210 changes `_update_anim()` work-role selection/healer visual timing; #212 changes combat-feedback lifecycle, attack events and archer string presentation. Preserve both sets of changes when eventually reconciling; do not discard either file wholesale.
- Decision: retain and keep draft. After #212's acceptance/reconciliation, obtain a multi-frame live work-cycle capture for Hunter and Healer (Builder/Farmer as controls), then rebase/reconcile and rerun exact-head checks.

**PR #214 and Android PRs**
- #214 remains open/draft, mergeable=false, exact head `23f53abd0698e0ce482def8d9b8ce9c8e1913a8f`, 3 ahead / 14 behind, one changed file `tools/hardware_acceptance_probe.gd`. Godot CI #43168403680 passed. No review or actual Acer Aspire One A0756 measurement is attached. Keep parked; the script is a measurement tool, not measurement evidence.
- #150 remains open/draft, mergeable=false, exact head `1d2e29063881f6060f08e3ca3e98202196e55531`; its only changed file is `docs/ANDROID_DEVICE_QA.md`. Exact-tip Godot CI #42052408684 was cancelled; no review. Keep parked.
- #152 remains open/draft, mergeable=false, exact head `a405e8f92f1d9df5ebbea0b18a582ab4a073be15`; 11 changed files. Exact-head Godot CI #42053035559 and Campaign Simulation QA #42053035136 passed; no review. Keep parked.
- Android remains deferred. CI does not substitute for physical ARMv7 device acceptance. No PR was merged or closed.

**Mainline validation at the comparison snapshot:** Godot CI run [#45093688435](https://github.com/shimleabyte/hold-the-keep/actions/runs/45093688435) for `b730a047815085b2b35dbc49b7a0ccf341658f37` was queued at the last poll, not green. This append is documentation-only and creates a new main commit; check its exact-head workflow separately.


### B — diverged-branch audit, documentation-only batch (2026-11-23)

Comparisons used exact `main` SHA `6e2507237c1e28b9d984c19f843d3808ae64a04d`. All three branches contain only historical `worklist.md` edits; their associated PRs were merged, and current main's worklist has later baselines and architecture status. None has an active workflow or open PR reference.

- **`docs/priority-1-architecture-complete` — superseded.** Tip `0791a142a99988ae9372ae863c4bc5284d7b9b72`; 1 unique commit ahead / 383 behind; only `worklist.md` changed. PR #110 merged on 2026-11-04; exact-tip Godot CI [#41833145701](https://github.com/shimleabyte/hold-the-keep/actions/runs/41833145701) passed. Its Priority 1 architecture snapshot is older than current main's worklist/checkpoint state.
- **`docs/reconcile-live-worklist-2026-11-04` — superseded.** Tip `9075dd401446dcab5e970268db721cfd42e5f81b`; 2 unique commits ahead / 406 behind; only `worklist.md` changed. PR #90 merged on 2026-11-04; exact-tip Godot CI [#41773665989](https://github.com/shimleabyte/hold-the-keep/actions/runs/41773665989) passed. The branch's baseline/line-count snapshot is obsolete.
- **`docs/reconcile-worklist-after-scout` — superseded.** Tip `ab27ec9f5ba27a0fe356078f560176a6ab1e35ef`; 3 unique commits ahead / 390 behind; only `worklist.md` changed. PR #104 merged on 2026-11-04; exact-tip Godot CI [#41830780277](https://github.com/shimleabyte/hold-the-keep/actions/runs/41830780277) passed. The branch's Priority 1 status and baseline are replaced by later merged worklist revisions.
- These are not integration candidates: their PR changes already landed and the branch snapshots are superseded by later mainline documentation. No branch deletion was attempted.

**Cumulative bounded B sample recorded so far:** 5 superseded, 1 delete-candidate, 6 retain, 0 integrate across 12 individually reviewed diverged branches/active PR heads. This is a sample only; the rest of the live diverged inventory still needs disposition.

**Main CI note:** Godot CI [#45094026940](https://github.com/shimleabyte/hold-the-keep/actions/runs/45094026940) for comparison SHA `6e2507237c1e28b9d984c19f843d3808ae64a04d` remained queued at the last poll. Do not report it as passed. This append is documentation-only and creates a new main commit; verify its own exact-head run separately.


### Live repository refresh and bounded cleanup progress (2026-11-24)

**Live snapshot before this documentation append**
- Main: 94e52409d9fba405bf03878d6af0b6e335970707 (commit date 2026-11-23 01:21:46 UTC).
- Branch inventory: 170 refs total, including main (100 on page 1, 70 on page 2).
- Open PR inventory: six — #214, #213, #212, #210, #152, #150. Their current head branches remain the six documented retained PR heads.
- Exact-main Godot CI: run #45094144796 completed successfully on exact SHA 94e52409d9fba405bf03878d6af0b6e335970707.
- The 2026-11-19 classification table is historical only. Do not treat its 43/4/122 counts as a current classification.

#### A — current-main revalidation, batch 1 of 43

The following eight recorded behind-only candidates were looked up in the current 170-branch inventory and compared to exact current main SHA 94e52409d9fba405bf03878d6af0b6e335970707. Each has ahead_by = 0, so its current tip is contained in main. None is a head of the six currently open PRs. Branch-scoped Actions queries found no active runs.

| Candidate | Current tip | Behind | Exact-tip workflow result |
|---|---|---:|---|
| art/faction-equipment-silhouette-pass | cf4d6933bb79bdafdf4a6788ddc95b8bd6ed25d1 | 34 | Godot CI and Campaign Simulation QA succeeded |
| combat/player-skills-enemy-ai | ec2a41bd450c58cec2d75b7e3c00f7f02e6717e0 | 1107 | No run found |
| docs/update-phase-11-integration-status | d5c2fe32d5604a9e5c79dccf5257c4150f6f70fe | 184 | No run found |
| feat/blacksmith-forge | e74a90a8df059a37927251c6c3c1ae32bb4ddb18 | 504 | Godot CI succeeded |
| feat/character-animation-pass | 4b5699018593dc61a1ebf46f8d34ae65535d04db | 1015 | No run found |
| feat/frontier-world-generation-mainline | ba33b833139fde02be641183755be9aa509cb63e | 921 | Godot CI succeeded |
| feat/healer-infirmary | 7dc6ebf32ed7a8162ddcef5e82019d151643c3db | 521 | Godot CI succeeded |
| feat/hunter-hunting-lodge | 5ee139f0d4e44d268b1e0667b9d43bcd9ee3f557 | 654 | Godot CI succeeded |

These eight are revalidated as contained at this snapshot; 35 of the recorded 43 candidates still require a current-main refresh. The branch-scoped workflow checks and current open-PR inventory do not enumerate every possible external deployment or consumer reference, so this is not a deletion authorization.

**Deletion blocker remains:** the connected GitHub action set exposes ref updates but no genuine branch-delete or delete-ref operation. No deletion was attempted and update_ref was not used to imitate deletion. An authenticated GitHub browser session could not be verified in this non-interactive run, so no alternate UI deletion path was established. Keep all candidates intact.

#### B — diverged-branch audit, bounded profession-art batch

All three branch comparisons below use exact main SHA 94e52409d9fba405bf03878d6af0b6e335970707.

| Branch | Tip | Unique commits ahead | Behind | Changed paths | Disposition |
|---|---|---:|---:|---:|---|
| feat/low-cost-profession-sprite-art | 72661f22e6442784b0d838bfd6e4256f878fd43c | 26 | 349 | 16 | **superseded** |
| feat/low-cost-profession-sprite-art-mainline | 6323215c15af9384ac8a9b4a346adc3e3d51daf5 | 20 | 282 | 16 | **superseded** |
| feat/low-cost-profession-sprite-art-mainline-v2 | 7faa718d50c09491e841b0d04851683dbb35a581 | 29 | 281 | 21 | **superseded** |

Changed-file sets:
- First branch: five profession SVG sheets; scripts/entities/{iron_ore,resource_tree,rock,sprite_anim,villager,villager_builder_behavior,wildlife_node}.gd; tests/animation_motion.gd; tools/check_role_sprite_reproducibility.py; tools/gen_assets.py; worklist.md.
- Second branch: the same 16-path set.
- V2 branch: .github/workflows/godot-ci.yml; the same five SVG sheets and seven entity scripts; scripts/systems/village.gd; scripts/ui/hud.gd; tests/{animation_motion,perf,workplace_assignments}.gd; both reproducibility/generator tools; worklist.md.

Patch-equivalence findings:
- Whole branch tips are not patch-equivalent. Pairwise compare results: first vs second = 87 ahead / 26 behind with 39 changed paths; first vs V2 = 97 ahead / 26 behind with 45 paths; second vs V2 = 30 ahead / 20 behind with 27 paths.
- The five profession SVG blobs and scripts/entities/sprite_anim.gd are byte-identical across all three branch tips. The second and V2 branches also have byte-identical scripts/entities/villager.gd; the first branch's villager file differs.
- The current main tools/gen_assets.py WORK_ART block is byte-identical to V2's block. Current main scripts/entities/villager_builder_behavior.gd is byte-identical to V2's. Current main's villager implementation is later and larger (60,768 bytes vs 58,439 bytes on V2); the old branch implementation lacks current ResourceWorkBehavior and manual-movement/path-recovery behavior.
- PR #153 for V2 was closed unmerged on 2026-11-05. Its closure comment explicitly says it was superseded by PR #158. PR #158 is merged at 535a7048bcc0971e8c70d2056b4e7c7a672c41fa; comparing that merge commit against current main gives ahead_by = 0, confirming it is an ancestor of main. PR #158's 18 changed paths include the profession SVGs, worker/animation/resource behavior, animation/performance tests, reproducibility tooling and generator. Its merged description documents the same baked contact-art and low-cost worker-feedback feature.
- The V2 exact tip had successful Godot CI (#42006444134), Campaign Simulation QA (#42006444190), Rendered World QA (#42006444209), and Role Sprite Visual QA (#42006444322). No active workflow runs were found for any of the three branch names. Branch-scoped PR history was empty for the first two; V2's only PR was the closed/superseded #153.

Disposition rationale: all three branches represent older variants of the profession-contact/low-cost-worker feature now carried by merged PR #158 and later mainline code. Do not integrate or cherry-pick them. No branch deletion was attempted. This batch adds three superseded dispositions to the previously recorded bounded sample; the rest of the live diverged inventory remains unclassified.

#### C — PR #212 refreshed first

Current PR metadata:
- Open, draft, not merged; head 6d0ce0f69c4775412f0c9dcbe55fc80bbc1a9d1c; base main at the PR's recorded base SHA d6a54036f7d7587c6e4cbd7188a620a6f9bc9d19.
- mergeable = true; 14 changed files: combat visual QA workflow; enemy combat lifecycle; shieldbearer and siege behaviors; arrow, building, combat visual feedback, enemy, enemy bolt, player and villager entities; combat visual feedback, shot engagement and siege behavior tests.
- One submitted review, state COMMENTED; no approval.
- Exact-head workflows all completed successfully: Godot CI #42742842633, Battlefield Combat Visual QA #42742842502, Building Visual QA #42742842653, Campaign Simulation QA #42742842817, Builder Reachability QA #42742842505, Autonomous Wave Diagnostic #42742842641 and Role Sprite Visual QA #42742842469.
- The combined commit-status endpoint returned no legacy statuses; the exact-head Actions runs above are the relevant evidence.

Decision remains **retain / do not merge**. Mergeability and green CI do not satisfy the outstanding normal-speed desktop readability acceptance. The existing review's gameplay-scale concerns about melee sweep, shield cue and directional fracture legibility remain unresolved. Continue to #213 only after #212's acceptance gate is resolved.

#### D — protection and pointer rechecked

- Live branch listing reports main.protected = false.
- Rulesets GET returns an empty array.
- Branch-protection GET returns HTTP 403: Resource not accessible by integration.
- Repository metadata reports admin = true for the connected identity, but the installed GitHub integration cannot access the branch-protection endpoint and exposes no branch-protection/ruleset write operation. Do not claim protection is enabled.
- worklist.md still links to this authoritative checkpoint in its first section; no edit was needed.

This append is a documentation-only update. The exact-main Godot CI pass recorded above applies to pre-append SHA 94e52409d9fba405bf03878d6af0b6e335970707; the new checkpoint commit must be checked separately. A–D remain incomplete; Stage E remains locked.


### Live repository refresh and bounded cleanup pass — 2026-11-25

**Live snapshot and documentation pointer**
- Main at the start of this pass: `6025fabec7be8551e8a689cc0c4b2399f6049b59`.
- Refreshed `worklist.md` so its first line now points to this checkpoint as the current 2026-11-25 authority, without repeating a stale main SHA. That documentation-only commit is `eb31f5815b5a92989ec4f25cb47ddeb0e1ac5952`.
- Compare confirms `6025fabec7be8551e8a689cc0c4b2399f6049b59` is an ancestor of `eb31f5815b5a92989ec4f25cb47ddeb0e1ac5952`; the only intervening path is `worklist.md`. Candidate containment checks below therefore remain valid at the latest main snapshot.
- A fresh empty-query branch search returned 170 refs across two pages (100 + 70), including `main`. The current open PR inventory remains six: #212, #213, #210, #214, #150 and #152.
- For `eb31f5815b5a92989ec4f25cb47ddeb0e1ac5952`, combined legacy commit statuses were empty and the connected workflow-run wrapper returned no PR-triggered runs. That wrapper filters to PR events only; this is not proof that no push/dispatch workflow exists and is not a verified mainline Godot CI pass.

#### A — behind-only candidates, additional batch (12 of 43)

The following 12 candidates were individually compared against exact main snapshot `6025fabec7be8551e8a689cc0c4b2399f6049b59`. Every comparison returned `ahead_by = 0`, no changed files, and no open PR head reference. The 2026-11-24 eight-branch batch was also revalidated transitively: its baseline `94e52409d9fba405bf03878d6af0b6e335970707` is an ancestor of the 6025 snapshot.

| Candidate | Exact tip | Behind | PR-triggered workflow evidence |
|---|---|---:|---|
| `feat/multi-stronghold-campaign` | `aa52e91a72412a65aa99b8e75914af1cee678d45` | 915 | Godot CI #41295675865 passed |
| `feat/phase-05-resource-worksites` | `8590955dc13b1de62a0480970df6cc4d9b13ab0d` | 888 | Godot CI #41298620629 passed |
| `feat/phase-06-factions-territorial-ai-rebased` | `38f6d19dcad0fdb91b206924a75f746f3eccf138` | 856 | Godot CI #41299531170 passed |
| `feat/phase-06-shieldbearer-brace` | `639996f9bfa1ae939891bc44afd5266148a9ef07` | 803 | Godot CI #41329202804 passed |
| `feat/phase-06.4-faction-raids` | `323fe74969a6c202cf84a0117de62369e19620f9` | 749 | Godot CI #41381487306 passed |
| `feat/phase-06.5-faction-warfare-stress` | `a1bf45b85498acb1b74b3857d7753d25fb6fc3a0` | 737 | Godot CI #41384326890 failed |
| `feat/phase-07-conquest-objectives-mainline` | `131e116a3330e0e01af26298ff8529157e335391` | 853 | Godot CI #41308813676 passed |
| `feat/phase-09-balance-performance-release-mainline` | `cb7d07a31d3a78b06f46b584bfd9b5d2019683e7` | 850 | Godot CI #41309193018 passed |
| `feat/phase-10-adaptive-viewport-mainline` | `c315002c01ace530a85948e86183d180cf560755` | 847 | Godot CI #41309501431 passed |
| `feat/regional-control-roads-mainline` | `1cda66041cfd9efc81ce26efcbe2448f7d5d1b21` | 923 | Godot CI #41294474651 passed |
| `feat/responsive-resolution-visual-pass` | `efa34eb0dd61d7b1b50647a96996ed9a4179b3bb` | 1027 | No PR-triggered run returned |
| `feat/rival-local-depots-road-delivery` | `04c76d6c8bd4a881c8139a1de6c5c798a383ed8e` | 48 | No PR-triggered run returned |

The 12 branches have no open PR references in the current branch-head searches. Workflow evidence above is limited to the connector's PR-triggered, first-page run lookup; empty results do not establish absence of push/dispatch runs. The failed historical Godot CI on `feat/phase-06.5-faction-warfare-stress` is recorded, not hidden or treated as a successful validation.

**A progress:** 20/43 candidates have now been revalidated as contained (the prior eight plus these 12); 23 remain. Containment is not deletion authorization: external deployment/consumer references cannot be exhaustively enumerated through the connected integration.

**Deletion blocker unchanged:** the connected GitHub tool catalogue has no genuine branch-delete or delete-ref operation. It exposes ref updates, which must not be used to imitate deletion. No candidate was deleted or modified.

#### B — duplicate-tip groups, fully reconciled

Both known duplicate-tip pairs were refreshed against main snapshot `6025fabec7be8551e8a689cc0c4b2399f6049b59`. Pairwise compare returned `status = identical`, `ahead_by = 0`, `behind_by = 0`, and no changed files within each pair.

**Reload-hardening pair**
- `feat/phase-09.3-late-act-reload-hardening` and `feat/phase-09.3-reload-acceptance` share exact tip `c8719082f95d362e62b8a04f5c3d9ca2959da2c4`.
- Each compares to main as 6 unique commits ahead / 726 behind, with the same two changed paths: `tests/README.md` and `tests/campaign_reload_hardening.gd`.
- PR #56 is closed unmerged; its body explicitly says it was superseded by PR #57. PR #57 is merged, with merge commit `a1ccebed98ac73551f23162a6995e84a0b02c760`. Comparing main against that merge commit returned `ahead_by = 0`, confirming the merge commit is an ancestor of main.
- The duplicate branch patch is therefore represented by merged PR #57; later mainline edits explain why current file blobs are not byte-identical to the old branch tip.
- **Disposition:** both branches superseded. No integration or deletion.

**Rendered Frontier repeatability pair**
- `work/dev-h-frontier-rendered-repeatability` and `work/dev-h-frontier-rendered-repeatability-final` share exact tip `65f852d6d923066ad38d2eb360e7299b949f20ff`.
- Each compares to main as 7 unique commits ahead / 375 behind, with the same two paths: `.github/workflows/rendered-world-qa.yml` and `tests/shot_frontier_seed_compare.gd`.
- PRs #130 and #132 are both closed unmerged and point to that exact same head. The workflow file is byte-identical to current main (blob `016bb6315696d754ba30f9724b24aa2cbc8cd652`). The test harness in main differs only in explanatory comments/formatting, an equivalent map-size expression (`128 * 16` versus `2048`), and a local variable rename; 184 lines are common, with 10 main-only and 5 branch-only lines. PR #138 is merged; its merge commit `6f1886c6918eb7645167db91e8904b60b0accec8` is an ancestor of main, and its body states the SceneTree harness was already present on main and the PR added the workflow only.
- The duplicate branch implementation is therefore superseded by the mainline harness plus merged #138 workflow. No active PR-triggered workflow runs were returned for the duplicate tip.
- **Disposition:** both branches superseded. No integration or deletion.

These four new dispositions extend the previously recorded bounded B sample; the remainder of the diverged inventory still needs review. No duplicate-tip branch was deleted.

#### C — six open PRs refreshed in documented order

All six remain open and draft. No merge or closure occurred.

| PR | Current head | Ahead / behind current main | Changed files | Mergeable | Exact-head workflow evidence |
|---|---|---:|---:|---|---|
| #212 | `6d0ce0f69c4775412f0c9dcbe55fc80bbc1a9d1c` | 27 / 17 | 14 | false | Godot CI #42742842633 and six associated rendered/diagnostic runs passed |
| #213 | `c336f7923e9b522898bd778f311c0382bf68d4d2` | 57 / 17 | 12 | false | Godot CI #44462439033, Pixel FX #44462439056, Building Visual #44462439075, Campaign Simulation #44462438998 passed |
| #210 | `c1c87dbb6b01dcfb9e3d7aae5c19d70db5ccd541` | 5 / 17 | 4 | false | Godot CI #42745235410, Campaign Simulation #42745235375, Builder Reachability #42745235349, Role Sprite Visual #42745235471 passed |
| #214 | `23f53abd0698e0ce482def8d9b8ce9c8e1913a8f` | 3 / 17 | 1 | false | Godot CI #43168403680 passed |
| #150 | `1d2e29063881f6060f08e3ca3e98202196e55531` | 10 / 249 | 1 | false | Godot CI #42052408684 cancelled |
| #152 | `a405e8f92f1d9df5ebbea0b18a582ab4a073be15` | 15 / 248 | 11 | false | Godot CI #42053035559 and Campaign Simulation #42053035136 passed |

**#212 first:** exact changed paths are `.github/workflows/combat-visual-qa.yml`, `scripts/behaviors/enemies/enemy_combat_lifecycle.gd`, `scripts/behaviors/shieldbearer_behavior.gd`, `scripts/behaviors/siege_engine_behavior.gd`, `scripts/entities/arrow.gd`, `scripts/entities/building.gd`, `scripts/entities/combat_visual_feedback.gd`, `scripts/entities/enemy.gd`, `scripts/entities/enemy_bolt.gd`, `scripts/entities/player.gd`, `scripts/entities/villager.gd`, `tests/combat_visual_feedback.gd`, `tests/shot_combat_engagement.gd`, and `tests/siege_engine_behavior.gd`. One COMMENTED review remains; no approval. The normal-speed desktop readability gate is still absent. GitHub now reports mergeable=false and main is 17 commits ahead of the PR base. Do not merge.

**#213 second:** exact changed paths are `.github/workflows/fx-readability-qa.yml`, `.github/workflows/godot-ci.yml`, `scripts/behaviors/enemies/enemy_combat_lifecycle.gd`, `scripts/behaviors/siege_engine_behavior.gd`, `scripts/entities/building.gd`, `scripts/entities/combat_visual_feedback.gd`, `scripts/entities/fx_layer.gd`, `tests/combat_visual_feedback.gd`, `tests/fx_layer.gd`, `tests/shot_fx_readability.gd`, `tests/siege_engine_behavior.gd`, and `tools/run_tests.sh`. Three COMMENTED reviews; no approval. The six shared paths with #212 remain `enemy_combat_lifecycle.gd`, `siege_engine_behavior.gd`, `building.gd`, `combat_visual_feedback.gd`, `tests/combat_visual_feedback.gd`, and `tests/siege_engine_behavior.gd`. Preserve one damage application: source-aware `take_damage_from()` must derive direction once, set fracture state and forward direction into the debris overload; both siege paths must retain the one-argument fallback for other targets. Do not reconcile/merge before #212's visual acceptance.

**#210 third:** exact changed paths remain `scripts/entities/sprite_anim.gd`, `scripts/entities/villager.gd`, `tests/animation_motion.gd`, and `tests/shot_role_sprite_gameplay.gd`. One COMMENTED review; no approval. The multi-frame live Hunter/Healer work-cycle evidence is still missing. Its `villager.gd` hunks are separate from #212's combat-feedback hunks and both sets must be preserved when eventually reconciled. Do not merge.

**Parked PRs:** #214 has no reviews and no Acer Aspire One A0756 measurements; keep draft. #150 and #152 have no reviews and remain parked because Android is deferred. #150's Godot CI is cancelled; #152's recorded exact-head CI and campaign simulation pass do not substitute for physical ARMv7 acceptance.

#### D — baseline, pointer and capability limitations

- `worklist.md` now points to this authoritative checkpoint with a 2026-11-25 date; pointer refresh commit: `eb31f5815b5a92989ec4f25cb47ddeb0e1ac5952`.
- Main protection remains unenabled. The connected GitHub tool catalogue exposes no branch-protection or ruleset write operation. The last verified protection read returned HTTP 403 `Resource not accessible by integration`, and the rulesets read returned an empty array. Do not claim protection is enabled.
- The connected tool catalogue also exposes no genuine branch-delete/delete-ref operation. Ref update is not deletion.
- Current-main CI cannot be certified from this connector response: combined statuses are empty, and the workflow-run wrapper returns PR-triggered runs only. No exact-main Godot CI pass is asserted for `eb31f5815b5a92989ec4f25cb47ddeb0e1ac5952`.

**A–D remain incomplete.** The remaining 23 behind-only candidates, remaining diverged-branch dispositions, six PR dispositions/acceptance gates, genuine branch deletion and main protection are unresolved. Stage E remains locked.


### Live repository refresh and bounded cleanup pass — 2026-11-26

**Live snapshot before this documentation append**
- Current `main`: `3e2e0e4cfc609df5e2c4376b868c6491578e9fbc`.
- Remote branch inventory: 170 branches total (100 + 70), including main.
- Comparing `6025fabec7be8551e8a689cc0c4b2399f6049b59` to current main shows three commits and only two documentation paths changed: `docs/REPOSITORY_CLEANUP_CHECKPOINT.md` and `worklist.md`. No production code changed in that interval.
- Current open PRs: six (#214, #213, #212, #210, #152, #150). Their head branches are `perf/acer-a0756-live-acceptance-probe`, `feat/deterministic-directed-fx`, `feat/battlefield-combat-readability`, `feat/civilian-work-action-pass`, `feat/android-armv7-touch-controls-current-main`, and `docs/android-armv7-device-qa`. None is one of the 43 behind-only candidates.
- Repository-wide Actions query for `status=in_progress` returned zero active workflow runs at this snapshot.
- The open-PR and Actions checks do not enumerate every possible external deployment, webhook, or consumer reference.

#### A — all 43 behind-only candidates revalidated against current main

The previous 20 verified candidates remain contained because the only intervening changes from their comparison baseline to current main were documentation-only and that baseline is an ancestor of current main. The remaining 23 candidates were individually compared against exact main SHA `3e2e0e4cfc609df5e2c4376b868c6491578e9fbc`; every comparison returned `ahead_by = 0`, status `behind`, and no changed files.

| Candidate | Current tip | Behind |
|---|---|---:|
| `feat/scout-specialist` | `6d92bb21e5ca4dcffe8db292bfe17f84020cd6ce` | 586 |
| `feat/strategic-map-stage-hud` | `656b049f5cb38137e5edefd8895bfc4bb6823025` | 1068 |
| `feat/workplaces-and-specialist-jobs` | `8252ffec6289fd925819603aa98f3a2f80fce691` | 919 |
| `fix/ci-regression-test-timeouts` | `bf92f2acbcd051cac5aae4bc28d1701de2c88d08` | 970 |
| `fix/hud-discovered-type` | `8620a2de038bf6db5857e7f313377eae727edff7` | 1109 |
| `fix/rival-worker-cargo-conservation` | `a9c5319f3a4249dd27fb908960094aec530cac68` | 128 |
| `integrate/data-db-validation-mainline` | `1c3cbde5c4ea81003953ea3e88196e910c1168f9` | 478 |
| `overhaul/territory-expansion` | `56cf47d0a5811c70b670d2fd68dce1f0ae01a3c0` | 1139 |
| `qa/desktop-export-acceptance` | `1bf731378f95748579a0fc5c119724eb06bbbd8e` | 242 |
| `qa/headed-mode-source-export` | `185888507a0197ef50711672948f118844daf122` | 45 |
| `work/dev-b-faction-ai-components` | `e8a7dfa240a634947d884489e69271cfc6b8eacb` | 484 |
| `work/dev-c-autonomous-wave-diagnostic-integrated` | `6bce640a5708aa342bdf43d80f4924f47fdcbc6e` | 375 |
| `work/dev-c-campaign-simulation` | `cec36b62ce376c96d88f665be2295d072e696227` | 483 |
| `work/dev-d-supply-network-decomposition` | `9615e818ace3f785e902fd44200a14736848e80c` | 465 |
| `work/dev-e-save-validator-mainline` | `b1b8cd952c99643aa22c31ae946c0300ad5fa5e4` | 445 |
| `work/dev-e-sequential-migration-pipeline-current-main` | `0c390ee35b9929ac8d68766decbd9e31f9998e65` | 430 |
| `work/dev-g-hud-widget-modules` | `b834eff1cfd579561705519a318dc1a013af6c37` | 399 |
| `work/dev-h-world-generation` | `f695f940346be2146a281b8fa83772326e8d7ffc` | 440 |
| `work/dev-i-enemy-patrol-controller` | `3c1f50b24775de1312feef1c7c6acfd7b2c07d13` | 473 |
| `work/dev-j-decision-events` | `84b43d311021cf2a719341189007eb82581d37ef` | 468 |
| `work/dev-k-input-command-registry` | `28675b868552f158ff107350ad93b25f6e079ca0` | 453 |
| `work/dev-l-archery-range-ranged-training` | `f95a89791dcffb14dd09e53fdbc47dcddc771a5a` | 412 |
| `work/dev-l-barracks-garrison` | `4c9203c61854a683f8c5dd76eca0ea3bdc81f845` | 439 |

**A result:** all 43 recorded candidate tips are currently contained in main; none is an open PR head; no repository-wide active Actions run was returned. This is not an exhaustive external-reference audit. No branch was deleted or modified.

**Deletion blocker unchanged:** the connected GitHub tool catalogue exposes no genuine branch-delete/delete-ref operation. `update_ref` only moves a ref and must not be used as a deletion substitute. Branches remain intact until a genuine delete operation and adequate reference checks are available.

#### B — diverged-branch audit, bounded six-branch batch

All comparisons below use exact main SHA `3e2e0e4cfc609df5e2c4376b868c6491578e9fbc`. PR-history searches across all states returned no associated PRs for these six branches. No active workflow runs were returned repository-wide. The six tips are distinct; no exact duplicate-tip group exists within this batch.

| Branch | Tip | Ahead / behind | Changed paths | Disposition |
|---|---|---:|---:|---|
| `feat/kingdom-expansion-foundation` | `ffee0be84d425847a6f93e624a9946e540558594` | 5 / 972 | 5 | **retain** |
| `feat/rts-command-foundation` | `e8415215eb2ce49ab5005c72d48b45a91e6c0662` | 45 / 240 | 21 | **retain** |
| `feat/protagonist-locomotion-pass` | `1f93321f24a53164e0e74940112457c22f771b98` | 8 / 38 | 5 | **retain** |
| `fix/p0-combat-fairness-and-wave-telegraph` | `f85bb15e1df4cb2a1275a270aef49384e6ee0544` | 5 / 383 | 5 | **retain** |
| `fix/enemy-melee-windup-fairness` | `b41cfe23ad4f231708885ca7abcfb0d7106de57c` | 3 / 381 | 3 | **superseded** |
| `fix/enemy-melee-windup-fairness-mainline` | `c84b4530a008612a3a723967e488308bccfbeda8` | 4 / 380 | 3 | **retain** |

Evidence and next actions:
- `feat/kingdom-expansion-foundation`: changed paths are `tests/README.md`, `tests/parse_all_scripts.gd`, `tests/responsive_layout.gd`, `tools/run_diagnostics.sh`, and `tools/run_tests.sh`. The tip commit fixes the `ProjectSettings` singleton spelling in the responsive-layout test. Preserve the unique diagnostics/test tooling; no integration until the full patch and exact-head Godot 4.7 validation are reviewed.
- `feat/rts-command-foundation`: 21 changed paths include a new 387-line `scripts/systems/rts_command.gd` and new `tests/rts_command_foundation.gd`, plus villager, HUD, main, Frontier campaign and CI changes. The unique command subsystem is not represented by an identical path in main. Preserve; the broad overlap and 240-commit base gap make blind integration unsafe.
- `feat/protagonist-locomotion-pass`: five changed paths include `assets/sprites/player.svg`, `scripts/entities/sprite_anim.gd`, animation direction documentation and two animation tests. The tip commit strengthens protagonist stride silhouettes. Preserve pending a full visual/source comparison against current main and Godot 4.7 validation.
- `fix/p0-combat-fairness-and-wave-telegraph`: five changed paths include `scripts/autoload/game_clock.gd`, `scripts/entities/player.gd`, `tests/campaign_balance_matrix.gd`, and `tests/player_combat.gd`. The tip commit clarifies README cycle duration; earlier unique combat changes remain unmerged and overlap current combat work. Preserve pending exact patch review; do not integrate into the #212/#213 reconciliation without a separate comparison.
- `fix/enemy-melee-windup-fairness` and `fix/enemy-melee-windup-fairness-mainline` are not identical tips: pairwise compare is 5 commits ahead / 3 behind. At the two tips, `scripts/entities/enemy.gd` and `tests/campaign_combat_simulation.gd` are byte-identical; the mainline variant's `enemy_combat_lifecycle.gd` extends the earlier version with raid-specific allowed reach (minimum 28 px for supply/faction raiders). Its campaign test includes the earlier branch's dodgeable-wind-up cases. The earlier branch's three-file implementation is therefore superseded by the more complete mainline variant; retain the mainline variant for targeted extraction/review. Current main already has a newer generalized locked-direction wind-up check, so neither branch is approved for direct integration without checking the depot/raider contract and running Godot 4.7 tests.

No branch was integrated or deleted in this batch. The five retained branches are not merge approvals; their source-level patches and exact-head validation remain outstanding.

#### C — PR #212 refreshed first

- PR #212 remains open and draft. Head is `6d0ce0f69c4775412f0c9dcbe55fc80bbc1a9d1c`; base is `main` at recorded PR base `d6a54036f7d7587c6e4cbd7188a620a6f9bc9d19`. GitHub currently reports mergeable=true.
- Exact changed paths (14): `.github/workflows/combat-visual-qa.yml`; `scripts/behaviors/enemies/enemy_combat_lifecycle.gd`; `scripts/behaviors/shieldbearer_behavior.gd`; `scripts/behaviors/siege_engine_behavior.gd`; `scripts/entities/arrow.gd`; `scripts/entities/building.gd`; `scripts/entities/combat_visual_feedback.gd`; `scripts/entities/enemy.gd`; `scripts/entities/enemy_bolt.gd`; `scripts/entities/player.gd`; `scripts/entities/villager.gd`; `tests/combat_visual_feedback.gd`; `tests/shot_combat_engagement.gd`; `tests/siege_engine_behavior.gd`.
- Review state remains one COMMENTED review and no approval. The review's gameplay-scale acceptance remains unresolved: the melee sweep is difficult to distinguish amid actors, the shield cue is small, and directional fracture is obscured by the red damage flash.
- Exact-head workflow runs all succeeded: Godot CI #42742842633; Battlefield Combat Visual QA #42742842502; Building Visual QA #42742842653; Campaign Simulation QA #42742842817; Builder Reachability QA #42742842505; Autonomous Wave Diagnostic #42742842641; Role Sprite Visual QA #42742842469.
- Decision: retain/open; do not merge. Green exact-head CI and mergeable=true do not satisfy the missing normal-speed desktop readability acceptance. #213 remains second in order; #210 remains third after shared villager/combat changes are understood. #214 remains draft pending actual Acer Aspire One A0756 measurements; #150/#152 remain parked because Android is deferred. No PR was merged or closed.

#### D — protection, pointer and mainline CI

- Current main branch listing reports `protected=false`.
- Rulesets GET returns an empty array. Branch-protection GET returns HTTP 403: `Resource not accessible by integration`.
- Repository metadata reports admin=true for the connected identity, but the installed GitHub integration exposes no branch-protection/ruleset write operation. Protection is not enabled.
- `worklist.md` continues to point to this authoritative checkpoint (current fetched blob SHA `610d44c2e6c9422e7f151073a9c04b764e3fd218`); no pointer change was needed.
- Exact-main Godot CI run [#45524260036](https://github.com/shimleabyte/hold-the-keep/actions/runs/45524260036) completed successfully on exact SHA `3e2e0e4cfc609df5e2c4376b868c6491578e9fbc` (push event, 2026-11-25 01:14:32 UTC). This is the verified code baseline before this documentation append; it is not a CI result for the new checkpoint commit.

**A–D remain incomplete.** All 43 behind-only tips are contained, but branch deletion remains unavailable and external references cannot be exhaustively enumerated. The diverged inventory is still only partially classified. PR #212 still lacks visual acceptance; #213 and #210 remain gated; #214 and Android PRs remain parked. Main protection is not enabled. Stage E remains locked.


### Documentation pointer follow-up — 2026-11-26

The earlier D note in this append said the worklist pointer needed no change. That statement is superseded by this follow-up:
- Updated the first-line checkpoint date in `worklist.md` to 2026-11-26; the link still targets `docs/REPOSITORY_CLEANUP_CHECKPOINT.md`.
- Pointer update commit: `700ecfa68b0ce4d886d851e434eee123aae2ab20`; current worklist blob SHA: `06c2fdbc40455d1793773deaa18663677edbf514`.
- Main at the pointer-update snapshot was exactly `700ecfa68b0ce4d886d851e434eee123aae2ab20`.
- Exact-main Godot CI run [#45738587181](https://github.com/shimleabyte/hold-the-keep/actions/runs/45738587181) was in progress when checked. Do not report it as passed until the conclusion is successful.
- The preceding checkpoint append commit was `d7ebb8eed1bcb873082253fa1cfa432a42c4fe52`. This follow-up changes documentation only; no production code changed.



### B — diverged-branch audit, documentation snapshot batch (2026-11-26)

Compared three additional unclassified branches against exact main SHA `a4271279d8cc0751a4b6ebf890dcba2685a128f2`. Each has only `worklist.md` in its changed-file set. Branch-head PR-history searches returned no associated PRs.

| Branch | Tip | Ahead / behind | Changed paths | Disposition |
|---|---|---:|---:|---|
| `docs/update-worklist-after-save-store-merge` | `8ff76c2a21889b8ce5553ac997dbfe3df0713bfc` | 1 / 412 | `worklist.md` | **superseded** |
| `docs/update-worklist-after-shipment-ledger` | `9ee570a2c06db5a4e6a95b9a74c534685e794195` | 5 / 408 | `worklist.md` | **superseded** |
| `docs/update-worklist-after-villager-slice` | `2cec25d9933e84684fc55f75613bbf60d1cee6d1` | 1 / 410 | `worklist.md` | **superseded** |

The branch contents are older worklist snapshots, not production patches. The current main worklist has later architecture status: SaveFileStore (#89), VillagerArcherCombat (#91), shipment ledger (#94), dispatch/recovery (#96), road graph (#97), and supply pressure (#99) are all recorded as integrated. The six implementation merge commits were individually compared against current main; each returned `ahead_by = 0`, `behind_by > 0`, and no changed files, confirming all six merge commits are ancestors of main. Current main also records later villager-role slices and the up-to-date checkpoint pointer. The branch snapshots add no current source implementation or unique current status; retaining them would preserve stale worklist copies.

No production code changed, no branch was deleted, and no PR was merged or closed in this batch.

**B progress:** three additional diverged branches are now classified as superseded. The full diverged inventory remains incomplete; this is a bounded batch, not a completion claim.

**Main/CI note:** main at the start of this batch was `a4271279d8cc0751a4b6ebf890dcba2685a128f2`. Exact-main Godot CI run #45738587181 was still in progress on prior worklist-pointer commit `700ecfa68b0ce4d886d851e434eee123aae2ab20`; no pass is claimed for `a427127` or this new checkpoint commit.


### Autonomous cleanup pass — 2026-11-27

**Live repository snapshot before this documentation update**
- Default branch: `main`, exact SHA `2e11497aa43210cb28ffdf43b16ff6a347613e48`.
- Remote branch inventory: 170 branches (100 on page 1, 70 on page 2), including `main`.
- All 43 named behind-only candidates remain present in the live branch inventory.
- `main` is unprotected. Branch listing reports `protected=false`; the rulesets endpoint returns an empty array. Branch-protection GET returns HTTP 403, `Resource not accessible by integration`.
- Repository-wide Actions queries returned zero `in_progress` and zero `queued` runs.
- Six open PRs remain: #214, #213, #212, #210, #152 and #150. None uses one of the 43 behind-only candidate branches as its current head.
- External deployment, webhook, and other consumer references cannot be exhaustively enumerated through the connected integration.

#### A — all 43 behind-only candidates rechecked against current main

Each current branch ref was compared individually against exact current `main` SHA `2e11497aa43210cb28ffdf43b16ff6a347613e48`. All 43 returned `status=behind`, `ahead_by=0`, and zero changed files. The live refs all exist.

| Candidate branch | Behind |
|---|---:|
| `art/faction-equipment-silhouette-pass` | 42 |
| `combat/player-skills-enemy-ai` | 1115 |
| `docs/update-phase-11-integration-status` | 192 |
| `feat/blacksmith-forge` | 512 |
| `feat/character-animation-pass` | 1023 |
| `feat/frontier-world-generation-mainline` | 929 |
| `feat/healer-infirmary` | 529 |
| `feat/hunter-hunting-lodge` | 662 |
| `feat/multi-stronghold-campaign` | 922 |
| `feat/phase-05-resource-worksites` | 895 |
| `feat/phase-06-factions-territorial-ai-rebased` | 863 |
| `feat/phase-06-shieldbearer-brace` | 810 |
| `feat/phase-06.4-faction-raids` | 756 |
| `feat/phase-06.5-faction-warfare-stress` | 744 |
| `feat/phase-07-conquest-objectives-mainline` | 860 |
| `feat/phase-09-balance-performance-release-mainline` | 857 |
| `feat/phase-10-adaptive-viewport-mainline` | 854 |
| `feat/regional-control-roads-mainline` | 930 |
| `feat/responsive-resolution-visual-pass` | 1034 |
| `feat/rival-local-depots-road-delivery` | 55 |
| `feat/scout-specialist` | 590 |
| `feat/strategic-map-stage-hud` | 1072 |
| `feat/workplaces-and-specialist-jobs` | 923 |
| `fix/ci-regression-test-timeouts` | 974 |
| `fix/hud-discovered-type` | 1113 |
| `fix/rival-worker-cargo-conservation` | 132 |
| `integrate/data-db-validation-mainline` | 482 |
| `overhaul/territory-expansion` | 1143 |
| `qa/desktop-export-acceptance` | 246 |
| `qa/headed-mode-source-export` | 49 |
| `work/dev-b-faction-ai-components` | 488 |
| `work/dev-c-autonomous-wave-diagnostic-integrated` | 379 |
| `work/dev-c-campaign-simulation` | 487 |
| `work/dev-d-supply-network-decomposition` | 469 |
| `work/dev-e-save-validator-mainline` | 449 |
| `work/dev-e-sequential-migration-pipeline-current-main` | 434 |
| `work/dev-g-hud-widget-modules` | 403 |
| `work/dev-h-world-generation` | 444 |
| `work/dev-i-enemy-patrol-controller` | 477 |
| `work/dev-j-decision-events` | 472 |
| `work/dev-k-input-command-registry` | 457 |
| `work/dev-l-archery-range-ranged-training` | 416 |
| `work/dev-l-barracks-garrison` | 443 |

The previous audited main `3e2e0e4cfc609df5e2c4376b868c6491578e9fbc` is an ancestor of current main: compare returned `ahead_by=0`, `behind_by=4`, merge base equal to that SHA, and no changed files. The direct 43-branch comparison above independently confirms all candidate tips remain contained.

**Deletion remains blocked.** The connected GitHub tool catalogue has no branch-delete or delete-ref operation. `update_ref` only moves a ref and was not used. No branch was deleted or modified. The open-PR and active-workflow checks are clean for these candidates, but external consumer references remain unenumerable; deletion is not approved.

#### B — bounded audit of six previously unlisted diverged branches

All six branch tips were compared against exact main SHA `2e11497aa43210cb28ffdf43b16ff6a347613e48`. Branch-qualified PR searches returned #126/#127 for the night-countdown pair and no matching PR records for the other four. The repository-wide active/queued workflow queries returned zero. All six tips are distinct.

| Branch | Tip | Ahead / behind | Changed paths | Disposition |
|---|---|---:|---:|---|
| `feat/night-wave-countdown-hud` | `957f7d5c8ac7f6bd47334aa36d9e1aab8544e11d` | 6 / 384 | 6 | **superseded** |
| `feat/night-wave-countdown-hud-mainline` | `5bcfc3e92501a2a7d5e89ce2b7dc22edeb96342a` | 13 / 382 | 7 | **superseded** |
| `feat/phase-08-visual-audio-identity` | `7fe94c11debbe8113b1c42bf07fc6268cd3a6dd6` | 27 / 897 | 20 | **retain** |
| `feat/phase-08-visual-audio-identity-mainline` | `d7322c33ccf8016ab4433e995936becfda8f741a` | 7 / 742 | 7 | **retain** |
| `feat/phase-09-balance-performance-release-rebased` | `0d1900f8ea4e4ba9c2bc522b5fc8c8b981dab931` | 70 / 897 | 36 | **retain** |
| `feat/phase-09-balance-performance-release-v2` | `85da49ed4f06a21e14a4c0ecf3123a34bf9e941b` | 111 / 897 | 42 | **retain** |

Night-countdown evidence:
- PR #126 is closed and unmerged; its exact head is `957f7d5c8ac7f6bd47334aa36d9e1aab8544e11d`. PR #127 is closed and unmerged; its exact head is `5bcfc3e92501a2a7d5e89ce2b7dc22edeb96342a`.
- The two branches are not duplicate tips. Pairwise compare returned 15 commits ahead / 6 behind and 14 changed paths. Of their six common changed files, only `scripts/autoload/game_clock.gd` has the same blob on both branches; the other five blobs differ. Neither branch is an exact patch duplicate of the other or of main.
- Current main contains the phase countdown through `GameClock.seconds_until_phase_change()`, the `ClockWidget.countdown_text()` and tooltip, the second clock row, queued-wave count, and countdown assertions in `campaign_balance_matrix.gd` and `responsive_layout.gd`. Main's current implementation is later and stronger: it avoids floating-point extra-second display and includes a pending boss in `remaining_wave_spawns()`. Main's Frontier campaign simulation also has additional live-wave safeguards compared with the branch version.
- Current-main file blobs differ from both branch versions, so this is a functional supersession finding, not a claim of byte-for-byte patch identity. Both closed PRs are unmerged; no branch integration is needed.

Phase-08 visual/audio pair:
- Pairwise compare returned 162 commits ahead / 27 behind and 75 changed paths. There is no duplicate tip and no exact patch equivalence established.
- The `-mainline` branch's seven changed paths were blob-compared against main; all seven blobs differ. The broader branch has 27 unique commits and 20 changed paths. These patches include Frontier visual/map, faction/enemy and documentation surfaces. Their complete unique hunks have not been reviewed against current production code.
- Disposition is **retain** for both, not integrate or delete. Godot 4.7 exact-head validation has not been verified for either branch.

Phase-09 release/balance pair:
- Pairwise compare returned 43 commits ahead / 2 behind and 16 changed paths. No duplicate tip and no exact patch equivalence established.
- The rebased branch has 70 unique commits and 36 changed paths; v2 has 111 unique commits and 42 changed paths. Both overlap the old balance/performance/release family and are 897 commits behind current main.
- Disposition is **retain** for both pending complete patch comparison. No integration or Godot 4.7 validation is approved.

No branch was integrated, deleted, or modified in this batch.

#### C — six open PRs refreshed

All six remain open and draft. No PR was merged or closed.

| PR | Head SHA | Mergeable | Reviews | Exact-head workflow snapshot | Decision |
|---|---|---|---|---|---|
| #212 | `6d0ce0f69c4775412f0c9dcbe55fc80bbc1a9d1c` | true | 1 COMMENTED, no approval | Godot CI and all six relevant visual/diagnostic workflows succeeded | Hold for normal-speed desktop combat readability acceptance |
| #213 | `c336f7923e9b522898bd778f311c0382bf68d4d2` | false | 3 COMMENTED, no approval | Godot CI, Campaign Simulation, Building Visual and Pixel FX Readability succeeded | Hold for shared damage-path reconciliation with #212 |
| #210 | `c1c87dbb6b01dcfb9e3d7aae5c19d70db5ccd541` | false | 1 COMMENTED, no approval | Godot CI, Campaign Simulation, Builder Reachability and Role Sprite Visual succeeded | Hold for live multi-frame civilian work-cycle acceptance after shared villager changes are understood |
| #214 | `23f53abd0698e0ce482def8d9b8ce9c8e1913a8f` | false | No new approval | Godot CI succeeded | Park draft until actual Acer Aspire One A0756 measurements are attached |
| #150 | `1d2e29063881f6060f08e3ca3e98202196e55531` | false | No new approval | Godot CI cancelled | Park; Android deferred |
| #152 | `a405e8f92f1d9df5ebbea0b18a582ab4a073be15` | false | No new approval | Godot CI and Campaign Simulation succeeded | Park; Android deferred |

#212's latest metadata now reports `mergeable=true` (an earlier read reported false); this does not remove its draft state, COMMENTED-only review, or missing normal-speed desktop acceptance. #213 and #210 remain non-mergeable. No merge is authorized.

#### D — main protection, pointer, and CI

- Main remains unprotected (`protected=false`).
- Rulesets GET returned `[]`.
- Branch-protection GET returned HTTP 403, `Resource not accessible by integration`.
- The connected GitHub tool catalogue exposes no branch-protection or ruleset write operation. Repository metadata reports admin permission, but that does not grant the integration the missing endpoint capability.
- `worklist.md` still links to `docs/REPOSITORY_CLEANUP_CHECKPOINT.md`. Its date is advanced to 2026-11-27 in the accompanying pointer update.
- Exact-main Godot CI run [#45738796676](https://github.com/shimleabyte/hold-the-keep/actions/runs/45738796676) completed successfully on exact SHA `2e11497aa43210cb28ffdf43b16ff6a347613e48` (2026-11-26 01:53:47 UTC). Combined commit statuses are empty; the successful Actions run is the CI evidence.

**A–D remain incomplete.** All 43 behind-only candidates are contained, but no genuine branch-delete operation exists and external references cannot be exhaustively enumerated. The diverged inventory is still incomplete. #212 lacks desktop acceptance; #213 and #210 remain gated; #214 and Android PRs remain parked. Main protection is not enabled. Stage E remains locked.


### Autonomous cleanup pass — 2026-11-28

**Live repository snapshot before this checkpoint append**
- Default branch: `main`, exact SHA `89a2d04e3b27bd3c9082cc35a1a72ab79352715d`.
- Live branch inventory: 170 branches (100 on page 1, 70 on page 2).
- All 43 recorded behind-only candidates remain present.
- The previous exact comparison of all 43 candidates against `2e11497aa43210cb28ffdf43b16ff6a347613e48` returned `ahead_by=0` and zero changed files for every candidate. A fresh comparison from that SHA to current main returned `ahead_by=2`, `behind_by=0`, with only `docs/REPOSITORY_CLEANUP_CHECKPOINT.md` and `worklist.md` changed. Therefore all 43 candidate tips remain contained in current main.
- Six PRs remain open; none has one of the 43 candidate branches as its head.
- Repository-wide Actions queries returned zero `in_progress` and zero `queued` runs.
- Duplicate-tip scan found only the two previously known groups: `feat/phase-09.3-late-act-reload-hardening` / `feat/phase-09.3-reload-acceptance` at `c8719082f95d362e62b8a04f5c3d9ca2959da2c4`, and `work/dev-h-frontier-rendered-repeatability` / `work/dev-h-frontier-rendered-repeatability-final` at `65f852d6d923066ad38d2eb360e7299b949f20ff`. No new duplicate-tip group was found.
- External deployment, webhook, and other consumer references remain outside the connected integration's exhaustive visibility.

#### A — behind-only candidates

All 43 tips remain fully contained by the ancestry chain above. No current open PR head or active/queued workflow references a candidate. External consumer references cannot be exhaustively enumerated. No branch was deleted or modified.

**Deletion blocker remains exact:** the connected GitHub tool catalogue exposes no genuine branch-delete/delete-ref operation. `update_ref` only moves a ref and was not used to imitate deletion. All 43 branches remain intact.

#### B — diverged-branch audit, bounded batch of ten previously unclassified branches

All comparisons below use current main SHA `89a2d04e3b27bd3c9082cc35a1a72ab79352715d`. Branch-qualified PR-history searches returned no direct PR for these branches. The six currently open PR heads were separately enumerated. No integration or deletion was performed.

| Branch | Tip | Ahead / behind | Changed paths | Disposition |
|---|---|---:|---:|---|
| `feat/android-armv7-touch-controls-mainline` | `84d08dee80b70fd88e4608b8c02d1b68fb12a2f7` | 1 / 375 | 10 | **superseded** |
| `feat/phase-09-balance-performance-release-v3` | `ab05ce93d96cf6dd430e8e74f4b98cba2a74e79d` | 91 / 899 | 46 | **retain** |
| `feat/phase-09-balance-performance-release-v4` | `4acb673da1a2b6ffca58d9982cc0130af1b1e8cc` | 100 / 899 | 49 | **retain** |
| `feat/phase-09-balance-performance-release-v5` | `3bdd7b7e60a75cdb3bd1bfc69a22727b3831be3b` | 110 / 899 | 49 | **retain** |
| `fix/android-touch-controls-safety` | `50c4a9fe505913d08fe24b1e1d1a955132fe7cf9` | 12 / 375 | 10 | **superseded** |
| `fix/android-touch-controls-safety-mainline` | `30b3565ec4fd76a85dfc6fabe54cf01c36a1c2d0` | 1 / 374 | 11 | **retain** |
| `fix/hud-partial-quota-guards` | `5ac5aaf73da4eb1bb35d0505b9b0bd22bf95df71` | 2 / 261 | 2 | **superseded** |
| `fix/nav-grid-multi-cell-access` | `00eca2edf23ecd7daddf581264b252a07b44c176` | 54 / 291 | 19 | **retain** |
| `fix/p0-gameplay-fairness-current-main` | `4e2ecc4d780271887bec58f6ec30bb7d72eccf11` | 6 / 387 | 6 | **retain** |
| `work/dev-d-supply-road-graph` | `aae7859569d5f82768d5832fcd6978d0181cad89` | 2 / 409 | 2 | **superseded** |

Evidence and disposition reasoning:

- Phase-09 v3/v4/v5 are not duplicate tips or exact patch equivalents. Pairwise comparisons returned v3→v4 = 24 ahead / 15 behind, v4→v5 = 30 ahead / 20 behind, and v3→v5 = 34 ahead / 15 behind. They overlap the historical balance/performance/release implementation and test surface, but have distinct unique commits and different file contents. Retain all three pending complete unique-hunk review; no direct integration is approved.
- `feat/android-armv7-touch-controls-mainline` has the same blobs for its ten Android implementation/workflow paths as the Android implementation on PR #152's separate `feat/android-armv7-touch-controls-current-main` head. The PR head has 130 unique commits relative to this branch and is one commit behind it. The older branch adds no distinct Android code beyond the parked PR head; classify this branch as superseded by the #152 head. PR #152 itself remains open/draft and parked because Android is deferred.
- `fix/android-touch-controls-safety` and `fix/android-touch-controls-safety-mainline` have identical blobs across the ten Android implementation/workflow paths. Their pairwise history differs (12 ahead / 2 behind); the mainline variant also carries a worklist snapshot. Treat the older safety branch as superseded by the mainline variant. Retain `fix/android-touch-controls-safety-mainline` as a separate hardened Android candidate: its touch-control implementation is 394 lines and its regression test is 265 lines, covering touch lifecycle, multi-touch and safe-area geometry. Android remains deferred; no exact-head Godot 4.7 validation or merge is approved.
- `fix/hud-partial-quota-guards` changes only `scripts/ui/hud.gd` and `tests/workplace_assignments.gd`. Current main already uses `quota.get(j, 0)` for absent role quotas and includes the same partial-quota setup/restore regression sequence. The branch's remaining difference in the test is explanatory wording; its functional patch is superseded by main.
- `work/dev-d-supply-road-graph` changes `scripts/systems/supply_network.gd` and `scripts/systems/supply_road_graph.gd`. The latter is byte-identical to current main (blob `35e042c0c9cfcbd468c6f44a569da3c8f4d16f4f`); main's supply-network façade delegates the same rebuild, invalidation, connectivity and depot-count operations to that module. Main has since decomposed additional supply responsibilities, so this older two-commit extraction is superseded.
- `fix/nav-grid-multi-cell-access` has 54 unique commits across 19 paths, including NavGrid, FlowField, world-map, faction assault and performance/regression tests. No PR or exact patch-equivalent branch was found. Retain pending full source review and exact-head Godot 4.7 validation; do not integrate a broad 54-commit patch without that review.
- `fix/p0-gameplay-fairness-current-main` has six unique commits across README, GameClock, player combat, campaign and combat tests. It overlaps `fix/p0-combat-fairness-and-wave-telegraph` and `fix/p0-gameplay-ux-combined`, but pairwise comparisons show distinct histories and changed-file sets. Retain pending exact patch review; do not combine it with #212/#213 work.
- No branch in this batch was integrated, deleted, or modified.

#### C — PR #212 refreshed first

- PR #212 remains open and draft. Exact head: `6d0ce0f69c4775412f0c9dcbe55fc80bbc1a9d1c`; recorded base SHA: `d6a54036f7d7587c6e4cbd7188a620a6f9bc9d19`; 14 changed files.
- Current REST metadata reports `mergeable=null` and `mergeable_state=unknown`; do not rely on the earlier `mergeable=true` read as current.
- Review history still contains only the COMMENTED review `5969321353`; no approval exists. No new issue comments were returned.
- All seven exact-head runs remain successful: Godot CI #42742842633; Battlefield Combat Visual QA #42742842502; Building Visual QA #42742842653; Campaign Simulation QA #42742842817; Builder Reachability QA #42742842505; Autonomous Wave Diagnostic #42742842641; Role Sprite Visual QA #42742842469.
- Decision remains **hold**. Normal-speed desktop combat readability acceptance is still missing. Do not merge.
- #213 and #210 remain in the documented second/third order with their previously recorded shared-damage-path and live work-cycle gates. #214 remains parked pending actual Acer Aspire One A0756 measurements. #150 and #152 remain parked because Android is deferred. No PR was merged or closed.

#### D — protection, worklist pointer and exact-main CI

- Current main branch listing reports `protected=false`; rulesets GET returns `[]`. Branch-protection GET remains blocked by HTTP 403, `Resource not accessible by integration`; the connected tool catalogue exposes no protection/ruleset write operation.
- `worklist.md` still points to this authoritative checkpoint. Its pointer date remains 2026-11-27; no pointer change was necessary because the link is correct.
- Exact-main Godot CI run [#45924913426](https://github.com/shimleabyte/hold-the-keep/actions/runs/45924913426) completed successfully on SHA `89a2d04e3b27bd3c9082cc35a1a72ab79352715d` (push event, 2026-11-27 01:51:02 UTC). This is the verified code baseline before this documentation append; it is not a CI result for the new checkpoint commit.

**A–D remain incomplete.** Branch deletion is unavailable and external references cannot be exhaustively enumerated. The full diverged inventory still needs disposition. #212 lacks visual acceptance; #213 and #210 remain gated; #214 and Android PRs remain parked. Main protection is not enabled. Stage E remains locked.


### C — ordered PR reconciliation follow-up — 2026-11-28

Current live metadata and exact-head check runs were refreshed for #212 first, #213 second, and #210 after their shared-file relationships were inspected. All three remain open and draft; no merge or closure was performed.

#### #212 — first gate

- Head `6d0ce0f69c4775412f0c9dcbe55fc80bbc1a9d1c`, base `d6a54036f7d7587c6e4cbd7188a620a6f9bc9d19`, 14 changed files.
- REST mergeability is currently `null` / `mergeable_state=unknown`; review history is one COMMENTED review (`5969321353`) and no approval.
- Exact-head check-runs endpoint returned 74 checks, all `completed/success`. The seven named PR workflow runs are also all successful.
- No new issue comments were returned. The COMMENTED review still requires normal-speed desktop evidence showing melee sweep, shield cue and directional fracture legibility amid multiple actors and HUD.
- Decision: **hold**. Passing CI does not satisfy visual acceptance or review approval.

#### #213 — second gate, exact shared-path reconciliation

- Head `c336f7923e9b522898bd778f311c0382bf68d4d2`, base `d6a54036f7d7587c6e4cbd7188a620a6f9bc9d19`, 12 changed files / 57 commits.
- REST mergeability is currently `null` / `mergeable_state=unknown`. Three reviews are COMMENTED; no approval.
- Exact-head check-runs endpoint returned 72 checks, all `completed/success`; the four named PR workflow runs (Godot CI, Campaign Simulation QA, Building Visual QA and Pixel FX Readability QA) all succeeded.
- The latest reviewer note `5986231093` says the improved frame-6 building-debris capture and 14-frame sequence resolve the earlier debris-visibility concern. It explicitly keeps the PR draft pending reconciliation with #212.

The live diff comparison from #212 head to #213 head reports 57 commits ahead / 27 behind and these 12 changed paths. Six paths overlap #212: `scripts/behaviors/enemies/enemy_combat_lifecycle.gd`, `scripts/behaviors/siege_engine_behavior.gd`, `scripts/entities/building.gd`, `scripts/entities/combat_visual_feedback.gd`, `tests/combat_visual_feedback.gd`, and `tests/siege_engine_behavior.gd`.

The conflict is not a blind merge:
- In `siege_engine_behavior.gd`, #212 routes supported targets through `take_damage_from(amount, actor.global_position)` with a one-argument fallback. #213 instead calls `take_damage(amount, -aim.normalized())` in both normal siege and faction-assault impact paths. The combined path must call the source-aware method once when available, retain the fallback for other target types, and apply damage exactly once.
- In `building.gd`, #212 adds `take_damage_from()` and the directional fracture state; #213 adds an optional direction to `take_damage()` and emits `structure_debris`. The combined source-aware method must derive the structure-to-source direction once, preserve the fracture presentation, and pass that direction into the debris overload.
- In `tests/siege_engine_behavior.gd`, preserve both the directional fracture assertion from #212 and the one-burst directional debris assertion from #213.
- In `enemy_combat_lifecycle.gd` and `combat_visual_feedback.gd`, preserve #212's swing lifecycle and #213's source-directed impact-particle behavior without duplicating damage or resetting unrelated presentation timers. The remaining shared-file hunks appear separate by function, but must be rechecked on the actual combined patch.

Decision: **hold; do not merge** until #212's normal-speed acceptance is met, the combined patch is built and reviewed, and exact-head Godot 4.7 plus both rendered visual workflows pass on that combined head.

#### #210 — third gate after villager/combat overlap review

- Head `c1c87dbb6b01dcfb9e3d7aae5c19d70db5ccd541`, base `d6a54036f7d7587c6e4cbd7188a620a6f9bc9d19`, four changed files / five commits.
- REST mergeability is currently `null` / `mergeable_state=unknown`. One COMMENTED review (`5969356029`); no approval.
- Exact-head check-runs endpoint returned 71 checks, all `completed/success`. Godot CI, Campaign Simulation QA, Builder Reachability QA and Role Sprite Visual QA all succeeded.
- The comparison from #212 head to #210 head reports five commits ahead / 27 behind and four changed paths: `scripts/entities/sprite_anim.gd`, `scripts/entities/villager.gd`, `tests/animation_motion.gd`, and `tests/shot_role_sprite_gameplay.gd`.
- The only shared path with #212 is `scripts/entities/villager.gd`. #212 changes combat-feedback state, wind-up/swing cleanup and drawing; #210 changes the `WORKING` role list and healer/hunter work-animation selection. These are separate functions/hunks; no direct textual hunk collision was found in the inspected patches. Keep both changes when eventually reconciling.
- The role screenshot still fixes `manual_progress=0.30`; it does not show a live multi-frame work cycle. Hunter and Healer still need rendered work-cycle evidence (Builder/Farmer are useful controls).
- Decision: **hold**. Reconcile the separate villager hunks after the #212/#213 shared combat path is settled, then rerun exact-head Godot 4.7 and role-sprite rendered QA.

#214 remains draft pending actual Acer Aspire One A0756 measurements. #150 and #152 remain parked because Android is deferred.

**Main/CI note:** main immediately before this PR-review append was `c0e0d41b7b59ac3de5e4e8a0c32b9df14004a796`. The exact-SHA Actions query returned zero runs at the time of the check; the preceding documentation-only baseline `89a2d04e3b27bd3c9082cc35a1a72ab79352715d` has successful Godot CI run #45924913426. Do not claim CI passed on `c0e0d41` or the new checkpoint commit without a matching successful run.


### Autonomous cleanup pass — 2026-11-29

**Live repository snapshot before this documentation update**
- Default branch: main, exact SHA 02263b146bd2ef644dc0feec67ab6c53c9182ad6.
- Branch inventory: 170 branches (100 on page 1, 70 on page 2). All 43 names in the recorded behind-only candidate list are still present.
- The previous per-candidate audit verified all 43 tips contained in main at 89a2d04e3b27bd3c9082cc35a1a72ab79352715d. A fresh comparison from that SHA to current main returns 2 commits ahead, 0 behind, and only docs/REPOSITORY_CLEANUP_CHECKPOINT.md changed. Thus all 43 tips remain ancestors of current main.
- Six open PRs remain: #214, #213, #212, #210, #152 and #150. None uses one of the 43 behind-only candidates as its head.
- Actions queries for queued and in-progress runs both return zero.
- Exact duplicate-tip scan still finds only the two recorded groups: the phase-09.3 reload pair at c8719082f95d362e62b8a04f5c3d9ca2959da2c4 and the frontier rendered-repeatability pair at 65f852d6d923066ad38d2eb360e7299b949f20ff.
- External deployments, webhooks and other consumer references remain outside exhaustive visibility.

#### A — behind-only candidates

All 43 recorded candidate names remain present and contained in current main by the verified ancestry chain above. No candidate is an open PR head, and there are no queued or in-progress Actions runs at this snapshot.

No branch was deleted or modified. The GitHub tool catalogue still exposes create_branch and update_ref but no genuine branch-delete or delete-ref operation. update_ref was not used to imitate deletion. A GitHub browser sign-in handoff has been initiated in this chat to test a genuine UI path; it is not yet authenticated or available for execution. Until that connection is saved, the branch-delete blocker remains.

#### B — diverged-branch audit, performance batch of eight

All eight branches were compared against current main SHA 02263b146bd2ef644dc0feec67ab6c53c9182ad6. Branch-qualified PR searches returned no PR for these heads. None is one of the six open PR heads. Their tips are distinct from one another and from the two known duplicate-tip groups.

| Branch | Ahead / behind | Changed paths | Disposition |
|---|---:|---:|---|
| perf/flowfield-time-budget-mainline | 5 / 251 | 6 | superseded |
| perf/p1-skip-road-pathfield-rebuilds | 3 / 300 | 3 | superseded |
| perf/p1-specialist-interceptor-scans | 8 / 312 | 5 | superseded |
| perf/p1-village-job-assignment-counters | 3 / 299 | 3 | superseded |
| perf/p2-bounded-wildlife-selection | 3 / 300 | 2 | superseded |
| perf/priority-performance-pass | 14 / 295 | 11 | superseded |
| perf/territory-region-count-cache-mainline | 3 / 251 | 7 | superseded |
| perf/territory-region-index-mainline | 1 / 250 | 3 | retain |

Evidence:
- flowfield-time-budget: current main has the 2,500-microsecond elapsed-time rebuild budget and the same construction-test budget assertion. Main's road/FlowField readiness test and performance probe are later versions of the branch's test/probe changes. The FlowField function differs only in comment wording around the elapsed-time guard.
- p1-skip-road-pathfield-rebuilds: current main skips road-only invalidation in both FlowField and NavGrid. The current frontier-world regression explicitly verifies that road placement/removal invalidates supply connectivity without rebuilding pathfinding.
- p1-specialist-interceptor-scans: current main contains the 120-millisecond Saboteur interceptor and Siege Engine disruptor scan timers, squared-distance checks, cached defender validation, and the stress-test cadence assertions. The current performance probe is a later version.
- p1-village-job-assignment-counters: current main uses one-pass local job counts, coalesced assignment scheduling and an assignment-pass counter. Current villagers_economy tests retain the quota/reassignment assertions from the branch.
- p2-bounded-wildlife-selection: current main contains the same bounded candidate heap helpers byte-for-byte, while increasing the target wildlife cap from 112 to 240. The current frontier-world test compares the bounded selector against an all-candidate reference signature.
- priority-performance-pass: this 14-commit aggregate overlaps the specialist-scan, road-invalidation, job-counter and bounded-wildlife branches. Pairwise comparisons show distinct histories, not an exact duplicate. Its functional code/test features are represented in later current-main implementations across all 11 changed paths; the branch adds no identified unique feature requiring extraction.
- territory-region-count-cache: current main now calculates and updates world.region_land_counts and aggregates ownership over claimed cells in Territory. This is a later implementation of the branch's regional land-count cache; current territory/frontier tests verify counts against independent map scans.
- territory-region-index: retain. Its per-region cell arrays, cell-to-region index and buildable_cells_changed signal are not present in current main. Main caches region counts but still scans the map when applying conquered-region ownership. This branch has a potentially distinct optimization and needs complete source review plus exact-head Godot 4.7 validation before any integration.

Pairwise checks:
- flowfield-time-budget versus road-pathfield branch: 3 commits ahead / 54 behind, three changed paths; distinct changes, both superseded by main.
- territory-region-count-cache versus territory-region-index: 2 commits ahead / 3 behind, four changed paths; distinct implementations, not patch-equivalent.
- priority-performance-pass versus specialist-interceptor branch: 31 commits ahead / 8 behind with 18 changed paths.
- priority-performance-pass versus village-job-counter branch: 18 commits ahead / 3 behind with 14 changed paths.

No branch was integrated, deleted or modified. No Godot 4.7 validation was run on retained branches; do not infer validation from current-main tests.

#### C — six open PRs refreshed

All six PRs remain open and draft. No PR was merged or closed.

| PR | Head SHA | Changed files | Reviews | Exact-head checks | Mergeability | Decision |
|---|---|---:|---|---:|---|---|
| #212 | 6d0ce0f69c4775412f0c9dcbe55fc80bbc1a9d1c | 14 | 1 COMMENTED; no approval | 74/74 success | true | hold for normal-speed desktop combat acceptance |
| #213 | c336f7923e9b522898bd778f311c0382bf68d4d2 | 12 | 3 COMMENTED; no approval | 72/72 success | true | reconcile shared damage path after #212 acceptance |
| #210 | c1c87dbb6b01dcfb9e3d7aae5c19d70db5ccd541 | 4 | 1 COMMENTED; no approval | 71/71 success | true | hold for live multi-frame civilian work-cycle evidence |
| #214 | 23f53abd0698e0ce482def8d9b8ce9c8e1913a8f | 1 | no approval | parked | true | keep draft; no actual Acer Aspire One A0756 measurements attached |
| #150 | 1d2e29063881f6060f08e3ca3e98202196e55531 | 1 | no approval | parked | true | keep draft; Android deferred |
| #152 | a405e8f92f1d9df5ebbea0b18a582ab4a073be15 | 11 | no approval | parked | false | keep draft; Android deferred |

#212's mergeable flag is true, but the PR remains draft with only a COMMENTED review. Its normal-speed melee sweep, shield cue and directional fracture acceptance is still missing.

#213's latest reviewer note says the improved frame-6 building-debris capture resolves the earlier debris-visibility concern. It still overlaps #212 in six production/test files; source-aware damage must be applied once, derive direction once, and preserve both fracture and debris assertions.

#210's exact-head checks are green, but the current capture holds a fixed manual progress value rather than demonstrating a live multi-frame work cycle. Hunter and Healer still need rendered evidence.

#214 has no issue comments or attached physical measurements. #150 and #152 remain parked because Android is deferred. No merge or closure is authorized.

#### D — protection, pointer and exact-main CI

- Current main branch listing reports protected=false.
- Rulesets GET returns an empty array.
- Branch-protection GET returns HTTP 403, Resource not accessible by integration.
- The connected GitHub tool catalogue exposes no branch-protection/ruleset write operation. Repository metadata reports admin permission, but the integration cannot access the required protection endpoint.
- worklist.md still points to docs/REPOSITORY_CLEANUP_CHECKPOINT.md; no pointer change is required.
- Exact-main Godot CI run #46092280982 completed successfully on SHA 02263b146bd2ef644dc0feec67ab6c53c9182ad6. Link: https://github.com/shimleabyte/hold-the-keep/actions/runs/46092280982.
- This CI result is for the main SHA before this checkpoint-only documentation commit. Do not claim exact-head CI for the new documentation commit until its own run succeeds.

**A–D remain incomplete.** The 43 branches remain intact because the connected GitHub API has no delete operation; browser authentication is pending. The diverged inventory is still not fully dispositioned. #212 lacks desktop acceptance; #213 and #210 remain gated; #214 and Android PRs remain parked. Main protection is not enabled. Stage E remains locked.


### GitHub connector resumed — 2026-11-29

**Authenticated connector identity:** `shimleabyte` (GitHub login lookup succeeded).

**Fresh live state:**
- `refs/heads/main` is `8e04565504869ba859819cbf9c8c6513fa072734`.
- Comparing prior audited main `02263b146bd2ef644dc0feec67ab6c53c9182ad6` to this SHA returns exactly one commit ahead, zero behind, and only `docs/REPOSITORY_CLEANUP_CHECKPOINT.md` modified. The 43 candidate tips therefore remain ancestors of current main; no production code changed in the intervening commit.
- Branch inventory refreshed: 170 branches (100 on page 1, 70 on page 2). Main reports `protected=false`.
- Six open PRs remain: #214, #213, #212, #210, #152 and #150. Their heads match the previously recorded PR inventory; all remain draft.
- Exact-main Godot 4.7 CI run [#46212146897](https://github.com/shimleabyte/hold-the-keep/actions/runs/46212146897) completed successfully on `8e04565504869ba859819cbf9c8c6513fa072734`.
- `worklist.md` continues to point to this authoritative checkpoint.

**Capability check after GitHub authentication:**
- The available GitHub tool catalogue contains no branch-delete/delete-ref operation. It exposes branch creation and ref updates only; neither is a valid substitute for deletion. No branch was deleted or modified.
- The available tool catalogue contains no branch-protection/ruleset write operation. Rulesets GET returns an empty array; branch-protection GET returns HTTP 403 `Resource not accessible by integration`. Repository metadata reports admin permission, but the integration still cannot perform the required administrative write. Main remains unprotected.
- Connector authentication is now working as `shimleabyte`; this does not remove the missing-operation and endpoint-permission limitations above.
- External deployment, webhook and other consumer references remain outside exhaustive visibility.

**A–D remain incomplete.** The 43 behind-only candidates remain intact; the diverged-branch inventory is not fully dispositioned; all six PRs remain open with their documented gates; main protection is not enabled. Stage E remains locked.


### Autonomous cleanup refresh — 2026-11-30

**Live snapshot used for this pass**
- Main SHA: `0e1af8fd7ac5935702f61d4e473faebf77a8bd3e`.
- Exact-main Godot CI run [#46265673733](https://github.com/shimleabyte/hold-the-keep/actions/runs/46265673733) completed successfully on that SHA.
- Branch inventory: 170 branches (100 on page 1, 70 on page 2). All 43 names in the recorded behind-only candidate list remain present.
- The 43 candidates were individually compared against live `main`. Every comparison returned `ahead_by = 0`, `behind_by > 0`, and zero changed files. The current tip and behind count for each candidate are recorded below.
- Repository-wide Actions queries for `queued`, `in_progress`, `waiting`, `requested` and `pending` each returned zero runs.
- The six open PR heads remain #214, #213, #212, #210, #152 and #150. None is one of the 43 candidates.
- No candidate branch was deleted or modified. The connected GitHub tool catalogue still has no genuine branch-delete/delete-ref operation. `update_ref` is not deletion and was not used. External deployment/webhook/consumer references cannot be exhaustively enumerated through the available connection.

#### A — all 43 behind-only candidates revalidated against main

Against exact current main `f238c22c92aecd6d8cdd8ee0fd36397588958904`, all 43 live branch tips still match their recorded SHAs. Each of the 43 fresh compare calls returned `ahead_by = 0` and no changed files; the `Behind` column below is refreshed to this exact main SHA. This establishes containment, not permission to delete while the required branch-delete operation is absent.

| Branch | Tip SHA | Ahead | Behind |
|---|---|---:|---:|
| `art/faction-equipment-silhouette-pass` | `cf4d6933bb79bdafdf4a6788ddc95b8bd6ed25d1` | 0 | 50 |
| `combat/player-skills-enemy-ai` | `ec2a41bd450c58cec2d75b7e3c00f7f02e6717e0` | 0 | 1123 |
| `docs/update-phase-11-integration-status` | `d5c2fe32d5604a9e5c79dccf5257c4150f6f70fe` | 0 | 200 |
| `feat/blacksmith-forge` | `e74a90a8df059a37927251c6c3c1ae32bb4ddb18` | 0 | 520 |
| `feat/character-animation-pass` | `4b5699018593dc61a1ebf46f8d34ae65535d04db` | 0 | 1031 |
| `feat/frontier-world-generation-mainline` | `ba33b833139fde02be641183755be9aa509cb63e` | 0 | 937 |
| `feat/healer-infirmary` | `7dc6ebf32ed7a8162ddcef5e82019d151643c3db` | 0 | 537 |
| `feat/hunter-hunting-lodge` | `5ee139f0d4e44d268b1e0667b9d43bcd9ee3f557` | 0 | 670 |
| `feat/multi-stronghold-campaign` | `aa52e91a72412a65aa99b8e75914af1cee678d45` | 0 | 930 |
| `feat/phase-05-resource-worksites` | `8590955dc13b1de62a0480970df6cc4d9b13ab0d` | 0 | 903 |
| `feat/phase-06-factions-territorial-ai-rebased` | `38f6d19dcad0fdb91b206924a75f746f3eccf138` | 0 | 871 |
| `feat/phase-06-shieldbearer-brace` | `639996f9bfa1ae939891bc44afd5266148a9ef07` | 0 | 818 |
| `feat/phase-06.4-faction-raids` | `323fe74969a6c202cf84a0117de62369e19620f9` | 0 | 764 |
| `feat/phase-06.5-faction-warfare-stress` | `a1bf45b85498acb1b74b3857d7753d25fb6fc3a0` | 0 | 752 |
| `feat/phase-07-conquest-objectives-mainline` | `131e116a3330e0e01af26298ff8529157e335391` | 0 | 868 |
| `feat/phase-09-balance-performance-release-mainline` | `cb7d07a31d3a78b06f46b584bfd9b5d2019683e7` | 0 | 865 |
| `feat/phase-10-adaptive-viewport-mainline` | `c315002c01ace530a85948e86183d180cf560755` | 0 | 862 |
| `feat/regional-control-roads-mainline` | `1cda66041cfd9efc81ce26efcbe2448f7d5d1b21` | 0 | 938 |
| `feat/responsive-resolution-visual-pass` | `efa34eb0dd61d7b1b50647a96996ed9a4179b3bb` | 0 | 1042 |
| `feat/rival-local-depots-road-delivery` | `04c76d6c8bd4a881c8139a1de6c5c798a383ed8e` | 0 | 63 |
| `feat/scout-specialist` | `6d92bb21e5ca4dcffe8db292bfe17f84020cd6ce` | 0 | 598 |
| `feat/strategic-map-stage-hud` | `656b049f5cb38137e5edefd8895bfc4bb6823025` | 0 | 1080 |
| `feat/workplaces-and-specialist-jobs` | `8252ffec6289fd925819603aa98f3a2f80fce691` | 0 | 931 |
| `fix/ci-regression-test-timeouts` | `bf92f2acbcd051cac5aae4bc28d1701de2c88d08` | 0 | 982 |
| `fix/hud-discovered-type` | `8620a2de038bf6db5857e7f313377eae727edff7` | 0 | 1121 |
| `fix/rival-worker-cargo-conservation` | `a9c5319f3a4249dd27fb908960094aec530cac68` | 0 | 140 |
| `integrate/data-db-validation-mainline` | `1c3cbde5c4ea81003953ea3e88196e910c1168f9` | 0 | 490 |
| `overhaul/territory-expansion` | `56cf47d0a5811c70b670d2fd68dce1f0ae01a3c0` | 0 | 1151 |
| `qa/desktop-export-acceptance` | `1bf731378f95748579a0fc5c119724eb06bbbd8e` | 0 | 254 |
| `qa/headed-mode-source-export` | `185888507a0197ef50711672948f118844daf122` | 0 | 57 |
| `work/dev-b-faction-ai-components` | `e8a7dfa240a634947d884489e69271cfc6b8eacb` | 0 | 496 |
| `work/dev-c-autonomous-wave-diagnostic-integrated` | `6bce640a5708aa342bdf43d80f4924f47fdcbc6e` | 0 | 387 |
| `work/dev-c-campaign-simulation` | `cec36b62ce376c96d88f665be2295d072e696227` | 0 | 495 |
| `work/dev-d-supply-network-decomposition` | `9615e818ace3f785e902fd44200a14736848e80c` | 0 | 477 |
| `work/dev-e-save-validator-mainline` | `b1b8cd952c99643aa22c31ae946c0300ad5fa5e4` | 0 | 457 |
| `work/dev-e-sequential-migration-pipeline-current-main` | `0c390ee35b9929ac8d68766decbd9e31f9998e65` | 0 | 442 |
| `work/dev-g-hud-widget-modules` | `b834eff1cfd579561705519a318dc1a013af6c37` | 0 | 411 |
| `work/dev-h-world-generation` | `f695f940346be2146a281b8fa83772326e8d7ffc` | 0 | 452 |
| `work/dev-i-enemy-patrol-controller` | `3c1f50b24775de1312feef1c7c6acfd7b2c07d13` | 0 | 485 |
| `work/dev-j-decision-events` | `84b43d311021cf2a719341189007eb82581d37ef` | 0 | 480 |
| `work/dev-k-input-command-registry` | `28675b868552f158ff107350ad93b25f6e079ca0` | 0 | 465 |
| `work/dev-l-archery-range-ranged-training` | `f95a89791dcffb14dd09e53fdbc47dcddc771a5a` | 0 | 424 |
| `work/dev-l-barracks-garrison` | `4c9203c61854a683f8c5dd76eca0ea3bdc81f845` | 0 | 451 |

**A disposition:** all 43 are fully contained, have no open PR head, and no active repository Actions run was found in the five queried active states. Retain them intact until a genuine delete operation is available. The connection cannot prove absence of every external deployment, webhook or consumer reference.

#### B — duplicate-tip group review, four branches

**Reload-hardening pair**
- `feat/phase-09.3-late-act-reload-hardening` and `feat/phase-09.3-reload-acceptance` still share tip `c8719082f95d362e62b8a04f5c3d9ca2959da2c4`.
- PR #57 on the second branch was merged on 2026-11-02 (merge commit `a1ccebed98ac73551f23162a6995e84a0b02c760`); PR #56 on the first branch was closed unmerged.
- Current-main comparison reports 6 commits ahead / 739 behind and two changed paths. The test file differs from current main only in two stale save-schema assertions (v13 on the branch versus v17 on main); the README is older historical documentation and is superseded by the current expanded test inventory.
- **Disposition:** both branches **superseded** by merged PR #57 and the current v17 test contract. The ahead count reflects squash-merge history, not a remaining functional delta.

**Frontier rendered-repeatability pair**
- `work/dev-h-frontier-rendered-repeatability` and `work/dev-h-frontier-rendered-repeatability-final` still share tip `65f852d6d923066ad38d2eb360e7299b949f20ff`. PRs #130 and #132 are closed unmerged. PR #138 merged the rendered-world workflow from a separate branch.
- Current-main comparison reports 7 commits ahead / 388 behind and two changed paths. The workflow file is byte-identical to main. The test file is present in main as a newer equivalent: its only inspected differences are the map-size constant (main derives 128×128 from the current profile; the branch hardcodes 2048 pixels), comments and a local variable rename. No distinct functional behavior remains in the branch.
- **Disposition:** both branches **superseded** by the current main workflow/test implementation. The ahead count is historical divergence, not a unique feature requiring integration.

No branch was integrated, deleted or modified in this batch. Continue the remaining diverged-branch audit in bounded batches; do not infer a full inventory disposition from this duplicate-tip sample.

#### C — PR #212 first review refreshed

- PR #212 remains open and draft at head `6d0ce0f69c4775412f0c9dcbe55fc80bbc1a9d1c`. It has 27 commits and 14 changed paths. Against current main, the comparison is 27 ahead / 30 behind across the same 14 paths.
- The exact-head check-runs endpoint reports 74/74 success. Exact-head workflow runs include Godot CI [#42742842633](https://github.com/shimleabyte/hold-the-keep/actions/runs/42742842633) and Battlefield Combat Visual QA [#42742842502](https://github.com/shimleabyte/hold-the-keep/actions/runs/42742842502); Builder Reachability, Autonomous Wave, Building Visual, Campaign Simulation and Role Sprite QA also succeeded on the same SHA.
- Latest PR metadata reports `mergeable = null` and `mergeable_state = unknown`; the PR remains draft.
- The only submitted review is COMMENTED review #5969321353, not approval. It states that at 1280×720 the melee sweep is difficult to distinguish amid actors, the shield cue is too small, and the Keep fracture mark is obscured by the existing red damage flash. The reviewer requires improved contrast/placement or a short normal-speed desktop capture showing the cues amid multiple actors and HUD. No such acceptance evidence is attached.
- **Decision: hold; do not merge.** Green automated checks do not satisfy the unresolved normal-speed readability gate. Reconcile #213 only after this acceptance and inspect the combined shared-file patch before any merge.

#213 and #210 retain their previously recorded shared damage/villager overlap gates. #214 remains draft pending actual Acer Aspire One A0756 measurements. #150 and #152 remain parked because Android is deferred.

#### D — protection and pointer

- Live branch inventory still reports `main.protected = false`. The latest recorded rulesets read was empty; branch-protection read returned HTTP 403 `Resource not accessible by integration`. The connected tool catalogue still has no branch-protection/ruleset write operation.
- `worklist.md` still points to `docs/REPOSITORY_CLEANUP_CHECKPOINT.md`.
- **A–D remain incomplete.** A is blocked on genuine branch deletion and exhaustive external-reference visibility; B still has undispositioned diverged branches; C has unresolved PR gates; D remains unprotected. Stage E remains locked.


### Autonomous cleanup refresh — 2026-12-01

**Verified live snapshot before this checkpoint append**
- Exact main SHA: `468e110537648ac76a719c21fdd151a79bfef0ca`.
- Exact-main Godot CI run [#46336898455](https://github.com/shimleabyte/hold-the-keep/actions/runs/46336898455) completed successfully on that SHA.
- Branch inventory refreshed: 170 refs (100 + 70). The only two exact duplicate-tip groups are unchanged: `feat/phase-09.3-late-act-reload-hardening` / `feat/phase-09.3-reload-acceptance` at `c8719082f95d362e62b8a04f5c3d9ca2959da2c4`, and `work/dev-h-frontier-rendered-repeatability` / `work/dev-h-frontier-rendered-repeatability-final` at `65f852d6d923066ad38d2eb360e7299b949f20ff`.
- Six open PRs remain #214, #213, #212, #210, #152 and #150. Their head SHAs remain unchanged from the preceding inventory.
- The preceding main `0e1af8fd7ac5935702f61d4e473faebf77a8bd3e` compares to this main as 1 commit ahead / 0 behind, with only this checkpoint file modified. No production code changed between those snapshots.
- `worklist.md` still points to this checkpoint.

#### A — all 43 recorded behind-only candidates reconciled to current main

- All 43 recorded branch refs are still present, and all 43 current tip SHAs exactly match the tips in the prior candidate table above; no candidate tip drifted.
- Each candidate was individually verified as contained in the preceding main snapshot on 2026-11-30. Because the only intervening commit is this checkpoint file, all 43 tips remain ancestors of current main `468e110537648ac76a719c21fdd151a79bfef0ca`.
- None of the 43 is an open PR head. Repository-wide Actions queries for `queued`, `in_progress`, `waiting`, `requested` and `pending` each returned zero.
- The deployments API is not exposed by the connected GitHub fetch integration (HTTP 400, URL not in the allowed endpoint set). External deployment, webhook and consumer references therefore cannot be exhaustively ruled out.
- No branch was deleted or modified. The connected GitHub tool catalogue still exposes no genuine branch-delete/delete-ref operation; `update_ref` is not deletion and was not used. A separate GitHub browser sign-in handoff has been displayed to test the real UI path; no browser action or deletion has occurred before that session is connected.

**A disposition:** all 43 are confirmed contained and have no open-PR-head or active-workflow reference visible through the connection. Retain them until a genuine deletion path is available and remaining live-reference checks can be completed.

#### B — bounded diverged-branch batch: six superseded branches

All comparisons below use exact main `468e110537648ac76a719c21fdd151a79bfef0ca`. The branch-qualified PR history and replacement merge ancestry were checked. No exact patch-equivalence claim is made where histories diverge; those cases are classified from the recorded closure rationale and the verified merged replacement.

| Branch | Tip | Ahead / behind | Changed paths | PR history | Disposition |
|---|---|---:|---:|---|---|
| `feat/army-command-rival-civilization` | `7ccbc16b4cf4ff92d29bc6b1f3bd2eb78cb55c0e` | 55 / 231 | 26 | #173 closed unmerged; explicitly superseded by #175 | **superseded** |
| `feat/kingdom-expansion-foundation` | `ffee0be84d425847a6f93e624a9946e540558594` | 5 / 983 | 5 | #7 merged | **superseded** |
| `feat/rival-civilization-expanded-worlds` | `634b66bec4ba9663ddc4d4788e6c048a43fa9cbc` | 29 / 214 | 26 | #174 closed unmerged; explicitly superseded by #175 | **superseded** |
| `feat/rts-command-foundation` | `e8415215eb2ce49ab5005c72d48b45a91e6c0662` | 45 / 251 | 21 | #169 closed unmerged; product-contract conflict recorded | **superseded** |
| `feat/protagonist-locomotion-pass` | `1f93321f24a53164e0e74940112457c22f771b98` | 8 / 49 | 5 | #206 closed unmerged; explicitly superseded by #207 | **superseded** |
| `feat/title-screen-mode-select` | `d90db374579da2d0e235940e34a865c17b5878af` | 11 / 398 | 6 | #111/#112 merged on this exact head | **superseded** |

Evidence:
- **Army command / rival civilization (#173):** its issue closure comment explicitly names PR #175 as the replacement. #175 merged head `c54227698787958a27ced51dd1998dee2fbec5ec`; merge commit `fb3b16774c04b2d1c051db3c955f60cf26c19165` is an ancestor of current main. The #173 head and #175 head are not patch-equivalent: their comparison is diverged (102 ahead / 55 behind, 56 changed paths). This is a documented supersession, not a duplicate-patch claim.
- **Kingdom expansion (#7):** the current branch tip is an ancestor of merged PR #7's head `a8da92a08be7f3addf2d9e5324d2c85893f0ea26` (0 ahead / 5 behind). PR #7 merge commit `2d7d45fae39e5a1f1c2db7c703a87066fe2d874a` is an ancestor of current main. Its five remaining branch-only commits are therefore included in the merged PR history.
- **Rival expanded worlds (#174):** the current branch tip is an ancestor of merged PR #175's head (56 commits ahead / 0 behind). PR #174's closure comment explicitly says it was superseded by #175; #175's merge commit is in current main.
- **RTS command foundation (#169):** the closure comment explicitly rejects removing direct player control and allowing civilian command selection, because the accepted contract keeps direct player control and limits army commands to soldiers/archers. The branch's `scripts/systems/rts_command.gd` and `docs/RTS_PIVOT.md` are absent from current main. Its comparison with #175's merged head is divergent (122 ahead / 45 behind, 61 changed paths); it is intentionally rejected by product contract, not patch-equivalent to the accepted army-command implementation.
- **Protagonist locomotion (#206):** the closure comment says PR #207 carries forward the useful atlas-ownership and deterministic playblast pieces while replacing the weaker treatment with authored torso/cape/leg motion. #206 and #207 heads are divergent (18 ahead / 8 behind, five changed paths); #207 merge commit `9137b68ca12806a833540d856f8df2c06b77b05d` is an ancestor of current main.
- **Title screen (#111/#112):** both PRs merged from the exact branch head `d90db374579da2d0e235940e34a865c17b5878af`; #112 merge commit `3ff5f97daf8d036d8cdd8e159673502f6370604d` is an ancestor of current main.
- The full 170-branch tip scan found no additional duplicate-tip groups beyond the two exact pairs listed in the live snapshot above.

No branch was integrated, deleted or modified in this batch. The six dispositions are historical supersession classifications; their refs remain intact pending the genuine deletion capability and final live-reference checks.

#### C — PR #212 refreshed first; acceptance still blocks merge

- PR #212 remains open/draft at exact head `6d0ce0f69c4775412f0c9dcbe55fc80bbc1a9d1c`, base `d6a54036f7d7587c6e4cbd7188a620a6f9bc9d19`.
- Current-main comparison: 27 commits ahead / 31 behind, 14 changed files. REST reports `mergeable=true`, `mergeable_state=clean`.
- Exact-head check-runs endpoint: 74/74 completed successfully, zero failures.
- One review remains COMMENTED (#5969321353); there is no approval and no issue-comment follow-up. The reviewer still requires normal-speed 1280×720 desktop evidence or revised visual contrast/placement: the melee sweep is difficult to distinguish among actors, the shield cue is too small, and the Keep fracture mark is obscured by the red hit flash.
- **Decision: hold; do not merge.** Green automated checks and CI screenshots do not satisfy the outstanding normal-speed gameplay readability gate.
- The other five open PRs retain their existing documented order/gates: reconcile #213 after #212 acceptance; #210 after the shared villager/combat path is understood; keep #214 draft pending actual Acer Aspire One A0756 measurements; keep #150/#152 parked because Android is deferred. No PR was merged or closed in this pass.

#### D — baseline and capability status

- Main branch listing reports `protected=false`; the branch protection object reports `enabled=false`. Rulesets GET returns `[]`; branch-protection GET returns HTTP 403, `Resource not accessible by integration`.
- The connected GitHub tool catalogue exposes no branch-delete/delete-ref operation and no branch-protection/ruleset write operation. No protection was enabled and no ref was moved.
- The browser UI route is pending the GitHub sign-in handoff displayed in this conversation. Until that is saved, no browser UI deletion or protection change can be attempted.
- `worklist.md` still points to `docs/REPOSITORY_CLEANUP_CHECKPOINT.md`.
- Exact-main Godot 4.7 CI [#46336898455](https://github.com/shimleabyte/hold-the-keep/actions/runs/46336898455) passed on pre-append SHA `468e110537648ac76a719c21fdd151a79bfef0ca`. This documentation update creates a new main SHA; do not claim that the new SHA has passed until its own run is verified.

**A–D remain incomplete.** A is blocked on a genuine delete path and exhaustive live-reference visibility; B still has undispositioned branches; C still has unresolved acceptance gates; D remains unprotected. Stage E remains locked.


### Autonomous cleanup refresh — 2026-12-02

**Live snapshot**
- Exact main SHA before this documentation update: `f238c22c92aecd6d8cdd8ee0fd36397588958904`.
- Live branch inventory: 170 refs (100 + 70). Six open PRs remain: #214, #213, #212, #210, #152 and #150.
- Exact-main Godot CI [#46552417273](https://github.com/shimleabyte/hold-the-keep/actions/runs/46552417273) completed successfully on `f238c22c92aecd6d8cdd8ee0fd36397588958904`.
- `worklist.md` still links to this authoritative checkpoint. Its displayed date label is older; the link itself is correct.

#### A — all 43 behind-only candidates refreshed against current main

- Refreshed the existing 43-row candidate table above. All 43 live tip SHAs exactly match the recorded tip SHAs; each current-main comparison returned zero commits ahead and zero changed files. Behind counts in the table are updated against `f238c22c92aecd6d8cdd8ee0fd36397588958904`.
- The six open PR head branches do not include any of these 43 candidates.
- Repository-wide Actions queries for `queued`, `in_progress`, `waiting`, `requested` and `pending` each returned `total_count = 0`.
- Deployments cannot be exhaustively checked through the current GitHub fetch integration; webhook and external consumer references remain unenumerable.
- The GitHub connector still exposes no genuine branch-delete/delete-ref operation. No ref was moved or deleted. A browser sign-in setup card is now pending; no browser session has been authenticated or used yet.
- **A disposition:** retain all 43 intact until a genuine delete operation and final live-reference check are available. Containment and absence of visible open-PR/active-workflow references do not prove absence of every external consumer.

#### B — bounded diverged-branch batch: six branches

All current-main comparisons below use exact main `f238c22c92aecd6d8cdd8ee0fd36397588958904`. PR closure rationale and replacement merge ancestry were checked. Where histories diverge, no exact patch-equivalence claim is made.

| Branch | Tip | Ahead / behind | Changed paths | PR history | Disposition |
|---|---|---:|---:|---|---|
| `animation/player-motion-timing` | `e63c1ecf5b70ad3b9ca37054a8b7c5bdd7c3f022` | 28 / 176 | 13 | #181 closed unmerged; source reconciliation records supersession by #184 and later mainline motion work | **superseded** |
| `baseline/frontier-expedition-perf-8bf589d` | `2972b816b2f5ee931a6ad896fb2411b04e0420ec` | 1 / 50 | 1 | #209 closed unmerged after measurement-only baseline collection | **delete-candidate** |
| `feat/android-armv7-touch-controls` | `530e4d5dfa40334dc88759dce3df94bb7a851f01` | 21 / 390 | 10 | #128 closed in favor of #136; #136 closed in favor of open/draft #152 | **superseded** |
| `feat/frontier-world-generation` | `1ed63850899936ef4879daff9aa35dba4f1da8a5` | 54 / 993 | 25 | #8 and #18 closed; #18 says the implementation was transplanted through merged #10/#16 | **superseded** |
| `qa/rival-workforce-headed-acceptance` | `116a29dec814db719ee1a3dcd9e248d47f98e74e` | 7 / 140 | 5 | #190 closed unmerged; explicitly superseded by merged #189 | **superseded** |
| `qa/rival-workforce-rendered-acceptance` | `a3d4b42e14be4f376ec2c28ca65fd35d822083a6` | 7 / 140 | 4 | #188 closed unmerged; explicitly superseded by merged #189 | **superseded** |

Evidence and patch review:
- **`animation/player-motion-timing`:** changed paths are `.github/workflows/godot-ci.yml`, `CONTEXT.md`, `assets/sprites/player.svg`, `docs/ANIMATION_DIRECTION.md`, `docs/BRANCH_REGISTRY.md`, `docs/plans/phase-08-plan.md`, `scripts/entities/player.gd`, `scripts/entities/sprite_anim.gd`, `tests/animation_motion.gd`, `tests/player_attack_sprite_pose.gd`, `tests/role_sprite_identity.gd`, `tests/shot_animation.gd` and `worklist.md`. PR #181's closure body says seven production/workflow/pose paths match main byte-for-byte; `sprite_anim.gd` differs only in comments and obsolete Hurt busy-state behavior, while the branch test expects an old frame-20 locking Hurt pose. Main intentionally uses the later non-locking Hurt presentation. The branch is not patch-equivalent to the #184 or #207 merge commits; those merge commits are ancestors of current main. No unique required production change remains.
- **`baseline/frontier-expedition-perf-8bf589d`:** the only changed path is `README.md`. Fetching its exact tip commit shows the complete patch is one temporary HTML comment marker used to trigger the pre-optimization performance workload. PR #209 states the baseline was measurement-only, completed, and never intended to merge. The marker has served its purpose; retain the existing **delete-candidate** disposition until a real delete operation is available.
- **`feat/android-armv7-touch-controls`:** changed paths are `.github/workflows/godot-ci.yml`, `.gitignore`, `README.md`, `export_presets.cfg`, `project.godot`, `scripts/ui/hud.gd`, `scripts/ui/mobile_controls.gd`, `tests/README.md`, `tests/android_touch_controls.gd` and `tools/export_android_armv7.sh`. PR #128's closure comment names #136 as its replacement; #136's closure comment names current-main-based #152 as the replacement. This old branch is not patch-equivalent to #152 (branch-vs-#152-head compare: 21 ahead / 139 behind, 10 paths). #152 remains open/draft and Android remains deferred; this is a supersession chain, not a claim that Android is merged into main.
- **`feat/frontier-world-generation`:** changed paths are `.github/workflows/godot-ci.yml`, `CONTEXT.md`, `ROADMAP_NEXT_LEVEL.md`, `assets/sprites/tiles.svg`, `scripts/autoload/save_system.gd`, `scripts/autoload/settings.gd`, `scripts/autoload/world_config.gd`, `scripts/main.gd`, `scripts/systems/nav_grid.gd`, `scripts/ui/pause_menu.gd`, `scripts/ui/world_map_panel.gd`, `scripts/world/world_map.gd`, `tests/README.md`, `tests/campaign_assault.gd`, `tests/frontier_world.gd`, `tests/input_rebinding.gd`, `tests/map_stages.gd`, `tests/parse_all_scripts.gd`, `tests/player_combat.gd`, `tests/resource_save_state.gd`, `tests/responsive_layout.gd`, `tests/territory_claims.gd`, `tests/world_config.gd`, `tools/run_diagnostics.sh` and `tools/run_tests.sh`. PR #18 explicitly records the Frontier implementation as transplanted through #10 and #16; both merge commits are ancestors of current main. The old branch is not patch-equivalent to either merge commit (54 ahead / 18 behind #10's merge, 54 ahead / 69 behind #16's merge); its old snapshot is superseded by the merged mainline sequence and later phases.
- **Rival workforce QA pair:** #190's five changed paths are `.github/workflows/rendered-world-qa.yml`, `scripts/entities/enemy_economic_worker.gd`, `scripts/systems/enemy_civilization.gd`, `scripts/world/world_map.gd` and `tests/rival_physical_workforce_headed.gd`. #188's four are `.github/workflows/rendered-world-qa.yml`, `scripts/entities/enemy_economic_worker.gd`, `scripts/systems/enemy_civilization.gd` and `tests/rival_workforce_rendered_qa.gd`. They are not exact patch duplicates of each other or #189 (each is 7 ahead / 31 behind the #189 merge commit). Their closure comments explicitly state the production fixes were consolidated in #189. #189 is merged and its merge commit is an ancestor of current main; it uses the consolidated `rival-workforce-rendered-qa.yml` workflow and replacement `rival_physical_workforce.gd` / `shot_rival_workforce.gd` tests. Both old branches are superseded, not independent integration candidates.

No branch was integrated, deleted or modified in this B batch. The remainder of the diverged inventory still requires bounded review.

#### C — ordered PR review refreshed against current main

All six PRs remain open and draft. The three active desktop PR heads and exact-head check-runs were refreshed:

| PR | Head | Ahead / behind current main | Changed files | REST mergeability | Reviews | Exact-head checks |
|---|---|---:|---:|---|---|---:|
| #212 | `6d0ce0f69c4775412f0c9dcbe55fc80bbc1a9d1c` | 27 / 32 | 14 | clean | 1 COMMENTED, 0 approvals | 74/74 success |
| #213 | `c336f7923e9b522898bd778f311c0382bf68d4d2` | 57 / 32 | 12 | clean | 3 COMMENTED, 0 approvals | 72/72 success |
| #210 | `c1c87dbb6b01dcfb9e3d7aae5c19d70db5ccd541` | 5 / 32 | 4 | clean | 1 COMMENTED, 0 approvals | 71/71 success |

- GitHub's raw REST PR detail reports `mergeable=true` and `mergeable_state=clean` for #212, #213 and #210. The normalized PR fetch returned `mergeable=false` during the same refresh; the REST result is recorded as the live mergeability reading and the connector inconsistency is noted.
- **#212 first:** its 14-file set remains unchanged. All 74 exact-head checks pass. Its only review is COMMENTED, not APPROVED. The review's normal-speed 1280×720 desktop acceptance gate remains unresolved: melee sweep, shield cue and Keep fracture readability among multiple actors/HUD have not been demonstrated in a normal-speed desktop capture. **Hold; do not merge.**
- **#213 second:** all 72 exact-head checks pass and the latest COMMENTED review says the larger debris fragments are now visible in the frame-6 1280×720 capture. Three reviews are COMMENTED, none approved. The six shared paths with #212 remain `enemy_combat_lifecycle.gd`, `siege_engine_behavior.gd`, `building.gd`, `combat_visual_feedback.gd`, `tests/combat_visual_feedback.gd` and `tests/siege_engine_behavior.gd`. Preserve one damage application, derive impact direction once, keep source-aware and fallback damage paths, and retain both PRs' regression assertions. Do not reconcile/merge until #212's visual acceptance gate is satisfied and the combined patch is reviewed.
- **#210 third:** all 71 exact-head checks pass. Its one COMMENTED review still requires a multi-frame live Hunter/Healer work-cycle capture; the existing fixed `manual_progress = 0.30` pose is not a live work-loop proof. `villager.gd` overlaps #212, so reconcile only after the combat/villager shared changes are understood. **Hold; do not merge.**
- #214 remains draft pending actual Acer Aspire One A0756 measurements. #150 and #152 remain draft/parked because Android is deferred. No PR was merged or closed in this pass.

#### D — baseline and capability refresh

- Live main listing still reports `protected = false`; rulesets GET returns `[]`; branch-protection GET returns HTTP 403 `Resource not accessible by integration`.
- The GitHub connector tool catalogue exposes no branch-delete/delete-ref operation and no branch-protection/ruleset write operation. No protection was enabled and no ref was moved.
- The GitHub browser sign-in card has been started but the browser profile still reports no signed-in GitHub site. No browser action has been run. A genuine UI path remains pending the user's sign-in/save step; do not treat it as available yet.
- `worklist.md` still points to `docs/REPOSITORY_CLEANUP_CHECKPOINT.md`.
- Exact-main Godot CI [#46552417273](https://github.com/shimleabyte/hold-the-keep/actions/runs/46552417273) passed on the pre-append main SHA `f238c22c92aecd6d8cdd8ee0fd36397588958904`. The checkpoint update below creates a new main SHA; do not claim that new SHA has passed until its own run is checked.

**A–D remain incomplete.** A is blocked on genuine deletion and exhaustive external-reference visibility; B still has undispositioned diverged branches; C has unresolved acceptance/reconciliation gates; D remains unprotected. Stage E remains locked.


### Autonomous cleanup refresh — 2026-12-03

**Fresh live snapshot**
- Default branch `main` is `b6070b08c7945e606ff40ece8fd462e13e2de2dc`.
- Live branch listing returned 170 refs across two pages (100 + 70). The six open PRs remain #214, #213, #212, #210, #152 and #150; their heads are unchanged from the prior recorded inventory.
- Latest exact-main Godot CI run [#46785665892](https://github.com/shimleabyte/hold-the-keep/actions/runs/46785665892) on this SHA is **cancelled**. The preceding main SHA `f238c22c92aecd6d8cdd8ee0fd36397588958904` passed Godot CI run [#46552417273](https://github.com/shimleabyte/hold-the-keep/actions/runs/46552417273). Do not treat the preceding run as validation of current main.
- `worklist.md` still links to this checkpoint.

#### B — bounded performance-branch audit: five additional branches

All five comparisons below use exact current main `b6070b08c7945e606ff40ece8fd462e13e2de2dc`. Each comparison is diverged and has unique commits. The changed-path sets and tip commit histories were inspected; branch-specific PR searches returned no PR records. No exact patch-equivalence or replacement proof was established in this pass.

| Branch | Ahead / behind | Changed paths | Unique tip commits / work | Disposition |
|---|---:|---:|---|---|
| `perf/flowfield-time-budget-mainline` | 5 / 256 | 6 | elapsed-time FlowField rebuild budget; construction/road tests and probe updates | **retain** |
| `perf/p1-skip-road-pathfield-rebuilds` | 3 / 305 | 3 | skip navigation invalidation and FlowField rebuilds for road edits | **retain** |
| `perf/p1-specialist-interceptor-scans` | 8 / 317 | 5 | throttle saboteur/siege specialist scans; preserve cached target behavior; stress-test cadence | **retain** |
| `perf/p1-village-job-assignment-counters` | 3 / 304 | 3 | cache/count village job assignments; quota regression and performance probe | **retain** |
| `perf/p2-bounded-wildlife-selection` | 3 / 305 | 2 | bounded heap selection for wildlife placement; reference-equivalence test | **retain** |

Review notes:
- `perf/flowfield-time-budget-mainline` and `perf/p1-skip-road-pathfield-rebuilds` both modify `scripts/systems/flow_field.gd`; the latter also modifies `scripts/systems/nav_grid.gd`. These are overlapping navigation/performance concerns and must not be combined without a line-level patch review and Godot 4.7 regression run.
- The specialist-scan branch changes saboteur/siege behavior, enemy targeting, stress tests and performance measurement. Its target-cache fixes are correctness-sensitive; retain pending full patch review and exact-head validation.
- The village-assignment branch changes `village.gd` and quota tests. It remains a distinct candidate, not proven superseded by the current worker-animation PR.
- The wildlife-selection branch changes world-map candidate selection and its reference test. Retain until the bounded algorithm and deterministic/reference behavior are validated against Godot 4.7.
- No branch was integrated, deleted or modified. These five are **retain** pending patch-level review and validation, not merge approvals.

#### A — deletion capability and references

- The 43 previously recorded candidates remain subject to the prior exact-tip/containment evidence. The latest tool catalogue still has no genuine branch-delete/delete-ref operation. `update_ref` is not deletion and remains unused for this purpose.
- Actions history now shows the latest main run as cancelled; active workflow runs are not a deletion substitute. Deployment references remain inaccessible through the connected fetch integration, and external webhook/consumer references cannot be exhaustively enumerated.
- No candidate was deleted.

#### C — current PR gates

- Six PRs remain open/draft with the same heads: #212 `6d0ce0f69c4775412f0c9dcbe55fc80bbc1a9d1c`, #213 `c336f7923e9b522898bd778f311c0382bf68d4d2`, #210 `c1c87dbb6b01dcfb9e3d7aae5c19d70db5ccd541`, #214 `23f53abd0698e0ce482def8d9b8ce9c8e1913a8f`, #152 `a405e8f92f1d9df5ebbea0b18a582ab4a073be15` and #150 `1d2e29063881f6060f08e3ca3e98202196e55531`.
- The latest full PR/check evidence remains the 2026-12-02 snapshot recorded above: #212 74/74, #213 72/72 and #210 71/71 successful on their exact heads, but all remain unapproved and their visual/animation acceptance gates remain open. No PR was merged or closed.
- #214 remains draft pending actual Acer Aspire One A0756 measurements. #150/#152 remain parked because Android is deferred.

#### D — baseline

- Main remains unprotected. Rulesets GET returns empty; branch-protection GET returns HTTP 403 `Resource not accessible by integration`. No branch-protection/ruleset write operation is exposed by the connected GitHub tools.
- `worklist.md` continues to point to this checkpoint.
- The current main SHA has no successful exact-SHA Godot CI run; run #46785665892 was cancelled. No final baseline is claimed.

**A–D remain incomplete.** Stage E remains locked.


### Autonomous cleanup refresh — 2026-12-04

**Live baseline**
- Main was refreshed immediately before this checkpoint update at `7d458710aeaec407513a58b2bb71993d1800f5a2`.
- Exact-main Godot 4.7 CI run [#47009655710](https://github.com/shimleabyte/hold-the-keep/actions/runs/47009655710) completed with conclusion **success** on that exact SHA.
- `worklist.md` was fetched and still points to `docs/REPOSITORY_CLEANUP_CHECKPOINT.md`.
- The current branch listing remains paginated; this batch used the live refs for each branch below rather than historical branch counts.

#### B — bounded branch audit: five more refs

All comparisons use current main `7d458710aeaec407513a58b2bb71993d1800f5a2`. Ahead/behind counts and changed paths are from live compare-commits responses.

| Branch | Tip | Ahead / behind | Changed paths | PR evidence | Disposition |
|---|---|---:|---:|---|---|
| `perf/priority-performance-pass` | `a8cb132cc7ee6b9275279adc10c88f90d9316fdc` | 14 / 301 | 11 | No PR head for this branch in the current all-state PR listing | **retain** |
| `perf/reduce-raid-simulation-scans` | `9317f225bfe3ed33312a7ec7a7375e4812845ab9` | 8 / 52 | 4 | #208 closed unmerged; closure explicitly rejected the optimization because measured Frontier/Expedition frame times were worse and no repeatable A/B gain was demonstrated | **superseded (rejected)** |
| `perf/territory-region-count-cache-mainline` | `87aa099c8421a71e863034382eef33ef4074c1a6` | 3 / 257 | 7 | #167 closed; its closure comment explicitly says superseded by merged #177 (`d5c2fe32d5604a9e5c79dccf5257c4150f6f70fe`) | **superseded** |
| `perf/territory-region-index-mainline` | `04da3733b2dc888f099e835fcb3bfa89a2a52a26` | 1 / 256 | 3 | #168 closed unmerged; no closure comment or issue event explains why. #177 contains a different current-main reconstruction of regional caching, but no exact patch-equivalence proof was established | **retain** |
| `qa/desktop-export-acceptance` | `1bf731378f95748579a0fc5c119724eb06bbbd8e` | 0 / 256 | 0 | No PR head in all-state PR listing; branch-specific Actions query returned zero runs | **delete-candidate** |

Review notes:
- `perf/priority-performance-pass` changes saboteur/siege behavior, enemy targeting, FlowField/navigation, village assignment and world-map behavior, with stress/performance tests. It overlaps multiple retained performance branches, so it is not a coherent isolated integration unit. Retain pending patch-level reconciliation and Godot 4.7 validation.
- #208's PR body and closure decision are explicit: its full CI passed, but its measured Frontier and Frontier Expedition diagnostics did not show a repeatable gain; the optimization was rejected. This is a rejection/supersession disposition, not proof that an alternative implementation was merged.
- #167's closure comment directly identifies #177 as the replacement. #177 merged as `d5c2fe32d5604a9e5c79dccf5257c4150f6f70fe`; its commit message states it integrates the current-main reconstruction of the regional cache work. No exact equivalence is claimed for the old branch tip.
- #168 is deliberately retained rather than inferred superseded: its closed PR has no closure explanation, and the available evidence does not establish exact equivalence between its cached per-cell index and #177's regional land-count cache.
- `qa/desktop-export-acceptance` is an additional behind-only ref outside the previously recorded 43-row candidate set. It is fully contained in main, has no PR record in the all-state listing, and has no branch-specific Actions runs. It is recorded as a delete-candidate, not deleted, because external deployment/webhook/consumer references remain unenumerable and the connector has no genuine branch-delete operation.

No branch was integrated, deleted or moved. The retained performance branches require individual patch and Godot 4.7 review; no performance optimization is being accepted based solely on historical probe claims.

#### A and D — refreshed blockers
- The GitHub tool catalogue still exposes no branch-delete/delete-ref operation. `update_ref` is not deletion and was not used.
- External deployment/webhook/consumer references remain inaccessible or unenumerable through the connected integration; no exhaustive no-reference claim is made.
- Main remains unprotected; rulesets GET is empty and branch-protection GET remains unavailable to this integration with HTTP 403 `Resource not accessible by integration`. No protection-write operation is exposed.
- No ref was moved or deleted; no protection was enabled.

#### C — unchanged safety gate
- The six previously recorded open PRs remain the active set in the checkpoint's latest PR review. No merge or closure was performed in this batch. #212's normal-speed desktop readability acceptance and approval remain outstanding; #213/#210 remain gated on shared-code reconciliation and rendered evidence; #214 still requires actual Acer Aspire One A0756 measurements; #150/#152 remain parked while Android is deferred.

**A–D remain incomplete.** B has additional dispositions but still has undispositioned diverged refs. A still has genuine-deletion and external-reference blockers. C remains gated. D remains unprotected. Stage E remains locked.


### Autonomous cleanup refresh — 2026-12-05

**Live baseline**
- Refreshed `main` at `85fabd4d0467dada980d87ecc256b9d7b7669881`; branch inventory is 170 refs across two pages. Duplicate tip groups in this live inventory: [["c8719082f95d362e62b8a04f5c3d9ca2959da2c4",["feat/phase-09.3-late-act-reload-hardening","feat/phase-09.3-reload-acceptance"]],["65f852d6d923066ad38d2eb360e7299b949f20ff",["work/dev-h-frontier-rendered-repeatability","work/dev-h-frontier-rendered-repeatability-final"]]].
- `worklist.md` was fetched from this main and still points to `docs/REPOSITORY_CLEANUP_CHECKPOINT.md`.
- Latest main workflow history: exact SHA `85fabd4d0467dada980d87ecc256b9d7b7669881` has Godot CI run [#47246070162](https://github.com/shimleabyte/hold-the-keep/actions/runs/47246070162) **cancelled**. The preceding `7d458710aeaec407513a58b2bb71993d1800f5a2` passed run #47009655710, but that does not validate current main.

#### B — active-PR priority refresh

All six open PRs were re-fetched. Their heads remain unchanged. Current-main comparisons:
- #214: head `23f53abd0698e0ce482def8d9b8ce9c8e1913a8f`, ahead 3, behind 35; changed paths ["tools/hardware_acceptance_probe.gd"].
- #213: head `c336f7923e9b522898bd778f311c0382bf68d4d2`, ahead 57, behind 35; changed paths [".github/workflows/fx-readability-qa.yml",".github/workflows/godot-ci.yml","scripts/behaviors/enemies/enemy_combat_lifecycle.gd","scripts/behaviors/siege_engine_behavior.gd","scripts/entities/building.gd","scripts/entities/combat_visual_feedback.gd","scripts/entities/fx_layer.gd","tests/combat_visual_feedback.gd","tests/fx_layer.gd","tests/shot_fx_readability.gd","tests/siege_engine_behavior.gd","tools/run_tests.sh"].
- #212: head `6d0ce0f69c4775412f0c9dcbe55fc80bbc1a9d1c`, ahead 27, behind 35; changed paths [".github/workflows/combat-visual-qa.yml","scripts/behaviors/enemies/enemy_combat_lifecycle.gd","scripts/behaviors/shieldbearer_behavior.gd","scripts/behaviors/siege_engine_behavior.gd","scripts/entities/arrow.gd","scripts/entities/building.gd","scripts/entities/combat_visual_feedback.gd","scripts/entities/enemy.gd","scripts/entities/enemy_bolt.gd","scripts/entities/player.gd","scripts/entities/villager.gd","tests/combat_visual_feedback.gd","tests/shot_combat_engagement.gd","tests/siege_engine_behavior.gd"].
- #210: head `c1c87dbb6b01dcfb9e3d7aae5c19d70db5ccd541`, ahead 5, behind 35; changed paths ["scripts/entities/sprite_anim.gd","scripts/entities/villager.gd","tests/animation_motion.gd","tests/shot_role_sprite_gameplay.gd"].
- #152: head `a405e8f92f1d9df5ebbea0b18a582ab4a073be15`, ahead 15, behind 269; changed paths [".github/workflows/godot-ci.yml",".gitignore","README.md","export_presets.cfg","project.godot","scripts/ui/hud.gd","scripts/ui/mobile_controls.gd","tests/README.md","tests/android_touch_controls.gd","tools/export_android_armv7.sh","tools/run_tests.sh"].
- #150: head `1d2e29063881f6060f08e3ca3e98202196e55531`, ahead 10, behind 270; changed paths ["docs/ANDROID_DEVICE_QA.md"].

The PRs remain open/draft. No merge was attempted: #212 remains first and still has the documented desktop readability/approval gate; #213 shares combat paths with #212; #210 shares villager host paths and remains dependent on understanding the combat changes; #214 remains hardware-evidence gated; #150/#152 remain parked for deferred Android work. No branch or PR state was mutated.

#### A and D — live blockers

- The connected GitHub tool catalogue still has no genuine branch-delete/delete-ref operation. `update_ref` only moves a ref and is not deletion; it was not used. No behind-only branch was deleted.
- Deployment references are not available through the current integration; external webhook/consumer references cannot be exhaustively established.
- Main protection remains unavailable: rulesets GET is empty and branch-protection GET previously returned HTTP 403 `Resource not accessible by integration`; no protection-write operation is exposed. No protection is claimed.

**A–D remain incomplete.** B still requires dispositions for all diverged refs; C retains its acceptance gates; D remains unprotected. Stage E remains locked.


### Autonomous cleanup refresh — 2026-12-06

**Live baseline and exact-main CI**
- Refreshed main from the live branch listing: `45b5cf3db6807018366b281e339650422580f1d7`.
- Exact-main Godot CI run [#47464291308](https://github.com/shimleabyte/hold-the-keep/actions/runs/47464291308) completed successfully on that exact SHA. This resolves the previous queued-run uncertainty for the current main baseline.
- Refreshed branch inventory: 170 refs across two pages (100 + 70). Both previously recorded duplicate-tip groups remain present at `c8719082f95d362e62b8a04f5c3d9ca2959da2c4` and `65f852d6d923066ad38d2eb360e7299b949f20ff`.
- `worklist.md` was fetched from current main and still points to `docs/REPOSITORY_CLEANUP_CHECKPOINT.md`.

#### C — PR #212 exact live review
- PR #212 remains open, draft, and not merged. Its head is still `6d0ce0f69c4775412f0c9dcbe55fc80bbc1a9d1c`; current main is now 36 commits ahead of its common base while the PR has 27 unique commits ahead (compare status `diverged`, merge base `d6a54036f7d7587c6e4cbd7188a620a6f9bc9d19`). GitHub reports `mergeable=false` at this refresh.
- Live changed-file list remains 14 files: combat visual QA workflow; enemy combat lifecycle; shieldbearer and siege behavior; arrow, building, combat feedback, enemy, enemy bolt, player and villager entities; combat feedback and siege behavior tests; and the live combat engagement capture.
- Exact-head PR workflow query returned seven completed successful runs: Godot CI #42742842633; Battlefield Combat Visual QA #42742842502; Building Visual QA #42742842653; Campaign Simulation QA #42742842817; Builder Reachability QA #42742842505; Autonomous Wave Diagnostic #42742842641; Role Sprite Visual QA #42742842469. These validate the old PR head, not current main integration.
- The only submitted review remains COMMENTED, not APPROVED. Its explicit acceptance finding remains unresolved: melee sweep difficult to distinguish amid sprites, shield cue too small, directional Keep fracture obscured by red hit flash. No normal-speed desktop acceptance evidence is present in the fetched PR body/comments. Therefore #212 is not merge-ready; no merge was attempted.

#### A–D — unchanged capability and scope blockers
- Current tool catalogue still exposes no genuine branch-delete operation; no refs were deleted or moved. External deployments/webhooks/consumers cannot be exhaustively enumerated through the available integration.
- Main protection remains unverified/unavailable: prior rulesets GET was empty and branch-protection GET returned HTTP 403 `Resource not accessible by integration`; no protection-write operation is exposed. No protection is claimed.
- The six open PRs remain #214, #213, #212, #210, #152 and #150. No PR was merged or closed in this run. #214 remains gated on real Acer Aspire One A0756 measurements; Android #150/#152 remain parked.

**A–D remain incomplete.** Stage E remains locked.


### Autonomous cleanup refresh — 2026-12-07

**Live main and CI**
- Live `refs/heads/main`: `7093d6feec9526d8fa591af5826e5db80f1aa8c2`.
- Godot CI run [#47595044170](https://github.com/shimleabyte/hold-the-keep/actions/runs/47595044170) completed successfully on this exact SHA. This is the current verified baseline before this checkpoint-only update.
- `worklist.md` was fetched from main; its opening text still names `docs/REPOSITORY_CLEANUP_CHECKPOINT.md` as the authoritative branch/PR inventory. The file also contains older conflicting implementation-baseline prose; treat that prose as historical, not authoritative.

#### C — #212 / #213 shared combat-path reconciliation

Live PR metadata refresh:
- #212 remains open and draft; head `6d0ce0f69c4775412f0c9dcbe55fc80bbc1a9d1c`, base `d6a54036f7d7587c6e4cbd7188a620a6f9bc9d19`, 27 commits, 14 changed files. GitHub currently reports `mergeable=true`, `mergeable_state=clean` against that old base. This does not mean it is integrated with current main.
- #213 remains open and draft; head `c336f7923e9b522898bd778f311c0382bf68d4d2`, same old base `d6a54036f7d7587c6e4cbd7188a620a6f9bc9d19`, 57 commits, 12 changed files. GitHub currently reports `mergeable=true`, `mergeable_state=clean` against that old base.
- #212's exact-head check-runs endpoint reports 74 checks; the queried run set is completed successfully. Its PR review history remains COMMENTED, not APPROVED. The PR body itself retains the human acceptance gate: normal-speed desktop readability is not proven; melee sweep and shield cue were too small at gameplay zoom and the fracture mark was obscured by the hit flash.
- #213 review history includes COMMENTED notes that its own exact-head 72-check Godot matrix and FX capture passed, and that the larger debris became visible in a later 1280x720 sequence. This does not resolve the combined-head requirement.

**Concrete overlap contract remains mandatory before either merge:**
- Shared paths include `scripts/behaviors/enemies/enemy_combat_lifecycle.gd`, `scripts/behaviors/siege_engine_behavior.gd`, `scripts/entities/building.gd`, `scripts/entities/combat_visual_feedback.gd`, `tests/combat_visual_feedback.gd`, and `tests/siege_engine_behavior.gd`.
- Preserve one damage application per siege impact. The combined `take_damage_from()` path must derive source-side direction, set directional fracture state, and forward the same direction to the directional-debris `take_damage()` overload. Both normal and faction-assault impact paths should prefer the source-aware method when supported and retain a one-argument fallback for other targets. Keep both PRs' fracture and one-burst debris assertions.
- #212's `villager.gd` edits are limited by its stated contract to combat feedback lifecycle, soldier attack event and archer string drawing; #210's civilian work-animation path is separate. Do not start #210 reconciliation until this combat merge contract is settled.

No merge was attempted. The PRs are clean relative to their historical common base, but are not validated against current main and the required human gameplay acceptance/approval for #212 is absent. #213 remains draft pending deliberate shared-path reconciliation and combined-head Godot 4.7 plus rendered QA.

#### A, B, D — no newly resolved blockers
- Main branch currently remains the only verified baseline above. No branch deletion or ref movement was performed. The connector catalogue still has no genuine delete-ref operation; deployment/webhook/consumer reference visibility remains incomplete.
- Diverged branch inventory remains incompletely dispositioned; no broad integration/deletion was attempted in this run.
- Branch protection/ruleset write capability remains unavailable from this integration; do not claim protection enabled. Previously observed rulesets were empty and protection read returned 403.

**A–D remain incomplete. Stage E remains locked.**


### Autonomous cleanup refresh — 2026-12-08

**Live baseline**
- Refreshed `refs/heads/main`: `9bddcc8ba8336db228bc1e14779406d91bb99534`.
- Exact-SHA Godot CI run [#47727215494](https://github.com/shimleabyte/hold-the-keep/actions/runs/47727215494) completed successfully on this exact main SHA.
- Refreshed branch inventory: 170 refs across two pages (100 + 70). The six open PRs remain #214, #213, #212, #210, #152 and #150; all are still draft and point to the same heads recorded in the preceding refresh.
- `worklist.md` still identifies this file as the authoritative checkpoint. Its older implementation-baseline paragraphs remain historical and are not used as current state.

#### B — bounded performance-branch reconciliation: five live comparisons

All comparisons below use exact current main `9bddcc8ba8336db228bc1e14779406d91bb99534`. These are current live tip comparisons, not historical counts.

| Branch | Tip | Unique commits ahead / behind | Changed paths | Disposition |
|---|---|---:|---:|---|
| `perf/flowfield-time-budget-mainline` | `e394db002e09a3125ccfa8c3de90a4259644fdea` | 5 / 261 | 6 | **retain** |
| `perf/p1-skip-road-pathfield-rebuilds` | `4b346f47ffe01e8d36cf2e3e26f03b8b8749cb2a` | 3 / 310 | 3 | **retain** |
| `perf/p1-specialist-interceptor-scans` | `874d0805d771e688f40329c9f71d63d14fd25619` | 8 / 322 | 5 | **retain** |
| `perf/p1-village-job-assignment-counters` | `976bcc379d42051bbd48713c675c758696ec3644` | 3 / 309 | 3 | **retain** |
| `perf/p2-bounded-wildlife-selection` | `6ddeacd5c23de528ada33a449204053169d3fe57` | 3 / 310 | 2 | **retain** |

Changed-path evidence:
- FlowField time-budget branch: `scripts/systems/flow_field.gd`, `tests/building_controls.gd`, `tests/construction_sites.gd`, `tests/regional_control_roads.gd`, `tools/performance_probe.gd`, `worklist.md`.
- Road pathfield-rebuild branch: `scripts/systems/flow_field.gd`, `scripts/systems/nav_grid.gd`, `tests/frontier_world.gd`.
- Specialist interceptor branch: `scripts/behaviors/saboteur_behavior.gd`, `scripts/behaviors/siege_engine_behavior.gd`, `scripts/entities/enemy.gd`, `tests/faction_warfare_stress.gd`, `tools/performance_probe.gd`.
- Village assignment counters branch: `scripts/systems/village.gd`, `tests/villagers_economy.gd`, `tools/performance_probe.gd`.
- Bounded wildlife branch: `scripts/world/world_map.gd`, `tests/frontier_world.gd`.

The FlowField and road-rebuild branches are not equivalent: their direct tip comparison is diverged (3 commits unique to the road branch, 54 unique to the FlowField branch), with overlapping `scripts/systems/flow_field.gd` plus distinct navigation/test paths. The remaining three branches also touch separate subsystems or test/probe paths; no exact patch-equivalence evidence was found in this batch. Their production changes are not being integrated based on file overlap or historical performance claims. Retain pending patch-level review and Godot 4.7 validation on current main.

No branch was integrated, deleted or moved in this batch.

#### A and D — refreshed capability blockers
- The 43 recorded behind-only candidates remain listed in the prior candidate table. This run did not repeat all 43 ancestry comparisons, so the earlier candidate-specific proof remains anchored to its recorded main snapshot; no new deletion safety claim is made.
- The current tool catalogue still exposes no genuine branch-delete/delete-ref operation. No ref update was used as a substitute. Deployment endpoints remain unavailable through the integration, and external webhook/consumer references remain unenumerable.
- Rulesets GET remains empty. The integration's prior branch-protection GET returned HTTP 403 `Resource not accessible by integration`; no protection-write operation is exposed. Main is not claimed protected.

#### C — live PR status
- All six open PRs remain open and draft: #214, #213, #212, #210, #152 and #150. No merge or closure was performed.
- #212 remains first in sequence; its missing normal-speed desktop readability acceptance and approval remain blocking. #213 still shares combat paths with #212. #210 remains gated on the settled combat/villager changes and live multi-frame role-cycle evidence. #214 remains gated on actual Acer Aspire One A0756 measurements. #150/#152 remain parked while Android is deferred.

**A–D remain incomplete.** Stage E remains locked.


### Autonomous cleanup refresh — 2026-12-09

**Live main and exact-SHA CI**
- Refreshed `refs/heads/main`: `a7201f88062434f5fa61d8f93bd9bc25113de8cf`.
- Godot CI run [#47961799339](https://github.com/shimleabyte/hold-the-keep/actions/runs/47961799339) completed with conclusion **success** on that exact SHA.
- The checkpoint's current branch inventory still needs a full fresh page-count reconciliation before any aggregate count is asserted. The two live branch-list pages were fetched in this run; all 170 branch records in the returned pages were retained as the current scan input.
- `worklist.md` still names this checkpoint as the authoritative inventory.

#### B — five-branch bounded audit: rival workforce / lifecycle QA

All compare results use exact main `a7201f88062434f5fa61d8f93bd9bc25113de8cf`.

| Branch | Tip | Ahead / behind | Changed paths | Disposition |
|---|---|---:|---|---|
| `qa/rival-workforce-headed-acceptance` | `116a29dec814db719ee1a3dcd9e248d47f98e74e` | 7 / 147 | rendered-world workflow; enemy economic worker; enemy civilization; world map; headed acceptance test | **retain** |
| `qa/rival-workforce-rendered-acceptance` | `a3d4b42e14be4f376ec2c28ca65fd35d822083a6` | 7 / 147 | rendered-world workflow; enemy economic worker; enemy civilization; dedicated rendered QA test | **retain** |
| `test/villager-lifecycle-recovery` | `763e12b4543174df3f354c795b587b12e02e130f` | 10 / 304 | Godot CI workflow; tests README; lifecycle recovery test; test runner | **superseded** |
| `qa/headed-mode-source-export` | `185888507a0197ef50711672948f118844daf122` | 0 / 64 | none (tip fully contained) | **A: behind-only candidate; not deleted** |
| `fix/rival-worker-cargo-conservation` | `a9c5319f3a4249dd27fb908960094aec530cac68` | 0 / 147 | none (tip fully contained) | **A: behind-only candidate; not deleted** |

Evidence and distinctions:
- The two rival-workforce QA branches share merge base `a9c5319f3a4249dd27fb908960094aec530cac68`, but are not patch-equivalent. Their tip comparison is diverged 7/7. Both alter `enemy_economic_worker.gd` and `enemy_civilization.gd`, but their workflow additions differ (68 vs 56 lines), and their tests are separate files: `tests/rival_physical_workforce_headed.gd` (481 lines) versus `tests/rival_workforce_rendered_qa.gd` (607 lines). Keep both for deliberate patch-level reconciliation; do not combine merely because their intent overlaps.
- Their PRs #190 and #188 are closed unmerged (both closed 2026-11-08); both describe distinct actual-window/rendered acceptance coverage and gameplay fixes. Neither PR was merged. No push-event workflow runs were returned for their current tips. Their closed PR history is not proof that the work is in main.
- `test/villager-lifecycle-recovery` is proven superseded by merged PR #159: closed PR #151 explicitly records that replacement and says the rebuilt lifecycle regression passed 56/56 Godot CI jobs. No merge/deletion action was needed.
- `qa/headed-mode-source-export` is fully contained in main (ahead 0); its push workflow query returned failed Godot CI run #42553213921. It is not a diverged branch and remains an A candidate, not an integration target.
- `fix/rival-worker-cargo-conservation` is also fully contained (ahead 0); its tip is the common base of the two workforce QA branches. No separate changed paths remain against main.

No production code was integrated, no branch was deleted or moved, and no PR state was changed.

#### A and D — capability limits rechecked
- The available GitHub tool catalogue still has no genuine branch-delete/delete-ref operation. `update_ref` is not deletion and was not used. These two newly observed behind-only refs join the 43 recorded candidates for later reconciliation; the prior 43 were not all individually re-compared in this batch.
- Deployment references and external webhook/consumer references remain inaccessible or not exhaustively enumerable through this integration.
- Live rulesets GET returned an empty array. The connector catalogue exposes no ruleset/branch-protection write operation; prior branch-protection GET returned HTTP 403 `Resource not accessible by integration`. Main is not protected and no protection claim is made.

#### C — current active PR state
- Live open PRs remain #214, #213, #212, #210, #152 and #150; all are draft. #212 currently reports `mergeable=false` and #213 also reports `mergeable=false`. Neither is merge-ready against current main. Their exact-head and rendered acceptance gates remain unresolved; #210 remains behind the shared-code gate. #214 remains hardware-evidence gated; Android #150/#152 remain parked.
- No PR was merged or closed in this run.

**A–D remain incomplete.** B has additional dispositions but the diverged inventory is not complete. A remains blocked by deletion capability and external-reference visibility. C remains gated. D remains unprotected. Stage E remains locked.


## Autonomous cleanup refresh — 2026-12-10

Live GitHub state was refreshed for this run. The two-page branch search returned 170 refs total (100 on page one, 70 on page two; no next cursor). Current `main` resolves to `bd01d11d017114bcbe85257dcee9974b5b4db5af`. Exact-main push workflow run [#48206065985](https://github.com/shimleabyte/hold-the-keep/actions/runs/48206065985) completed successfully (Godot CI) on that SHA. This validates the current code baseline; a subsequent documentation-only checkpoint commit will require its own run.

### B — bounded branch audit (five branches)

Compared each branch against current `main` using GitHub's commit comparison endpoint. Counts below are unique commits ahead / commits behind; file lists are the changed paths returned by that comparison.

| Branch | Ahead / behind | Changed paths | Disposition and evidence |
|---|---:|---|---|
| `work/dev-f-villager-role-architecture` | 1 / 431 | `.github/workflows/godot-ci.yml`; eight new role/registry modules under `scripts/behaviors/villagers/`; `scripts/entities/villager.gd`; `tests/villager_role_architecture.gd`; `tools/run_tests.sh` | **retain**. Large, old-base alternative architecture touching the shared villager host and role ownership. No safe equivalence or isolated integration established in this bounded pass. |
| `work/dev-i-enemy-combat-lifecycle` | 4 / 412 | `scripts/behaviors/enemies/enemy_combat_lifecycle.gd`; `scripts/entities/enemy.gd` | **retain**. Historical enemy-host refactor; unique commits and production-file overlap remain to be reconciled against the merged lifecycle work. |
| `work/dev-i-enemy-patrol-controller` | 0 / 493 | none | **delete-candidate** (behind-only). Tip is contained in current main by compare result; still requires exhaustive PR/workflow/live-reference checks and a genuine delete capability. No deletion performed. |
| `work/dev-i-enemy-raid-behavior` | 6 / 420 | `scripts/behaviors/enemies/enemy_raid_behavior.gd`; `scripts/entities/enemy.gd` | **retain**. Distinct historical enemy-raid implementation with shared-host overlap; no patch-equivalence proof or Godot 4.7 validation against current main in this pass. |
| `work/worker-resource-awareness` | 5 / 306 | `scripts/entities/villager.gd`; `tests/frontier_worker_ai.gd` | **retain**. Distinct villager/Frontier worker changes; cannot safely integrate without full patch review against current worker lifecycle. |

No patches were integrated. The four retained branches have not been labeled superseded because this pass did not establish exact semantic replacement or patch equivalence. The behind-only branch is only a candidate, not deletion-approved.

### Live PR refresh

GitHub search currently returns the six documented open PRs: #214, #213, #212, #210, #152 and #150. All six remain open and draft. PR #212's recorded review is COMMENTED, not approval; the same is true of #210 and #213. No merge or closure was justified. #212 remains first, #213 second, #210 after shared villager/combat reconciliation; #214 remains gated on actual Acer Aspire One A0756 measurements; Android #150/#152 remain parked.

Current compare results for the three desktop PR heads:
- #212 branch: 27 ahead / 40 behind; 14 changed paths.
- #213 branch: 57 ahead / 40 behind; 12 changed paths.
- #210 branch: 5 ahead / 40 behind; 4 changed paths.
All three share merge base `d6a54036f7d7587c6e4cbd7188a620a6f9bc9d19`, not current main. #212/#213 overlap in enemy combat lifecycle, siege behavior, building damage, combat feedback and their tests. #210 changes `sprite_anim.gd`, `villager.gd`, and animation/rendered-role tests. They must not be independently merged based on historical CI claims.

### A and D blockers reconfirmed

The connected GitHub tool inventory exposes branch search/listing and ref updates, but no genuine branch-delete operation. No ref was moved or deleted. The 43 recorded candidates were not individually re-compared in this run; the historical list is therefore not re-certified as a whole against this SHA. The additional behind-only branch above is also not deletion-approved because live-reference checks are incomplete.

No branch-protection/ruleset write operation is exposed in the connected GitHub tool inventory. Previous protection access returned HTTP 403 and ruleset listing was empty. Main protection is not enabled or claimed. `worklist.md` still references `docs/REPOSITORY_CLEANUP_CHECKPOINT.md`.

**A–D remain incomplete.** Do not record a final clean checkpoint or begin Stage E until all branch dispositions, PR dispositions, genuine deletion/protection requirements, and exact-main CI evidence are resolved.


## Autonomous cleanup refresh — 2026-12-11

Current `main` was re-verified as `7f716f144a2581ff3bd338b8f14cc38424cb5674` (comparison of this SHA to `main` returned identical). The live two-page branch search returned 170 branch names (100 + 70; no further cursor). Open-PR search returned the six documented PRs: #214, #213, #212, #210, #152 and #150. All remain open and draft. No production branch was changed.

### B — duplicate-tip groups re-audited

Compared both recorded duplicate-tip pairs directly against current `main` and against each other. Both pairs still have identical tips (compare status `identical`, 0 ahead / 0 behind between the paired refs).

| Branch | Main comparison | PR history | Disposition |
|---|---:|---|---|
| `feat/phase-09.3-late-act-reload-hardening` | 6 ahead / 750 behind; `tests/README.md`, `tests/campaign_reload_hardening.gd` | PR #56 closed explicitly as superseded by #57; #57 merged | **superseded** by the identical-tip branch/PR #57 implementation. |
| `feat/phase-09.3-reload-acceptance` | 6 ahead / 750 behind; same two paths | PR #57 merged | **superseded** in the sense that its work is already represented by merged PR #57; do not integrate again. |
| `work/dev-h-frontier-rendered-repeatability` | 7 ahead / 399 behind; `.github/workflows/rendered-world-qa.yml`, `tests/shot_frontier_seed_compare.gd` | PR #130 closed unmerged; PR #132 references the same work and is also closed unmerged | **superseded** by the exact identical-tip final branch as a duplicate ref only; no claim that its work is merged. |
| `work/dev-h-frontier-rendered-repeatability-final` | 7 ahead / 399 behind; same two paths | PR #132 closed unmerged | **retain** as the single canonical recovery ref for this unmerged QA tooling until its disposition is established. |

The two reload-hardening branches share exact tip `c8719082f95d362e62b8a04f5c3d9ca2959da2c4`; PR #56's body explicitly says it was superseded by #57, and #57 is merged. The Frontier rendered-repeatability branches share exact tip `65f852d6d923066ad38d2eb360e7299b949f20ff`. Their PRs are closed, but neither search result reports a merge; therefore the final branch is retained rather than discarded as integrated work.

The compare endpoint supplied changed-file sets and ahead/behind counts. This pass did not inspect every commit patch or establish workflow/artifact references for the Frontier pair, so no branch deletion is authorized. No branch was deleted, moved, merged, or force-updated.

### A, C, D status

- **A:** The 43 historical behind-only names have not all been re-compared to this main SHA. The GitHub tool inventory still exposes no genuine branch-delete operation. No ref was altered to imitate deletion. Other external live references remain unenumerated.
- **C:** Reviews for #212, #213 and #210 remain COMMENTED, not APPROVED. The review records continue to require normal-speed combat readability for #212, combined siege/building damage reconciliation and full exact-head validation for #213, and multi-frame live work-cycle evidence plus shared-villager reconciliation for #210. #214 remains gated on actual Acer Aspire One A0756 measurements; #150/#152 remain parked for deferred Android.
- **D:** The connected GitHub tool inventory exposes no branch-protection/ruleset write operation. Earlier protection access returned HTTP 403 and ruleset listing was empty. Main protection is not enabled or claimed. `worklist.md` still points to this checkpoint.

**A–D remain incomplete.** Do not begin Stage E until all branch dispositions, PR dispositions, and protection requirements are actually resolved.


## Live cleanup continuation — 2026-12-12

**Authoritative live main:** `93b03ee14338449e140c839933d64289dba6dc8b` (verified by comparing `main` to itself and inspecting the live default-branch ref). The previous checkpoint audit SHA `02263b146bd2ef644dc0feec67ab6c53c9182ad6` is stale. Exact-main Godot CI run [#48693256586](https://github.com/shimleabyte/hold-the-keep/actions/runs/48693256586) completed successfully on live main SHA `93b03ee14338449e140c839933d64289dba6dc8b`. This validates the current main before this documentation-only append.

### A — two recorded behind-only candidates rechecked

Both branches still exist. Comparisons use current main `93b03ee14338449e140c839933d64289dba6dc8b`:

| Branch | Tip SHA | Compare (branch → main) | PR history | Push workflow runs | Disposition |
|---|---|---:|---|---|---|
| `feat/phase-06-factions-territorial-ai-rebased` | `38f6d19dcad0fdb91b206924a75f746f3eccf138` | main ahead 881; branch unique commits 0 | PR #21 closed | No push-event runs returned for the tip | Delete-candidate; not deleted |
| `feat/phase-07-conquest-objectives-mainline` | `131e116a3330e0e01af26298ff8529157e335391` | main ahead 878; branch unique commits 0 | PR #28 closed | No push-event runs returned for the tip | Delete-candidate; not deleted |

Both tips are fully contained in current main (reverse compare status `ahead`, `behind_by=0`). PR search found only their respective closed PRs. The workflow-run lookup for each exact tip with event `push` returned no runs. This does not enumerate deployments, repository/environment secrets, webhooks, or every external consumer; therefore these are not declared safe for deletion. No genuine branch-delete operation is exposed by the connected GitHub tools. Do not use `update_ref` as a substitute. No ref was moved or deleted.

### C — #212 current comparison

PR #212 remains open and draft. Its current head branch resolves to `6d0ce0f69c4775412f0c9dcbe55fc80bbc1a9d1c`; current main comparison is 27 commits ahead / 42 behind from merge base `d6a54036f7d7587c6e4cbd7188a620a6f9bc9d19`. The changed-file set remains 14 paths: `.github/workflows/combat-visual-qa.yml`, the enemy combat lifecycle, shieldbearer/siege behavior, arrow/building/combat feedback/enemy/player/villager production scripts, and the three corresponding combat/rendered regression files. Exact-head Godot CI and six related visual/simulation workflows all report success (runs #42742842633, #42742842502, #42742842653, #42742842817, #42742842505, #42742842641, #42742842469). The only submitted review remains COMMENTED, not APPROVED; it explicitly records unresolved normal-speed combat readability concerns. Do not merge.

### Live-state correction and remaining limits

The actual live main SHA is `93b03ee14338449e140c839933d64289dba6dc8b`. Any prior run summary naming later main commits not present on this live ref must not be treated as verified repository state. `worklist.md` still links to this checkpoint, but its embedded implementation snapshots are historical and should not be read as live inventory.

A–D remain incomplete. The original 43-candidate set has not yet been exhaustively revalidated at this main SHA; only the two branches above were checked in this batch. The complete diverged inventory still needs dispositions. The six open PRs remain #212, #213, #210, #214, #152 and #150; #214 stays draft pending actual Acer Aspire One A0756 measurements, and Android #150/#152 stay parked. Main branch protection/rulesets remain unconfigured; the connector exposes no ruleset/protection write operation. Stage E remains locked.


## Autonomous cleanup refresh — 2026-12-13

**Live main verified:** `c1cdc500710b4749cc2946894fefe658dd0a9bf2`. Latest commit search identifies this as the newest repository commit (2026-12-12 08:35 +07:00); exact-SHA push workflow lookup returns Godot CI run [#48913837156](https://github.com/shimleabyte/hold-the-keep/actions/runs/48913837156), completed successfully. This supersedes the stale prior statement that main was `93b03ee...`; that was the parent before the documentation append.

### C — PR #212 revalidated first

Live PR metadata: open, draft, mergeable=true, head `6d0ce0f69c4775412f0c9dcbe55fc80bbc1a9d1c`, 14 changed files. Current compare against main: 27 commits ahead / 43 behind, merge base `d6a54036f7d7587c6e4cbd7188a620a6f9bc9d19`. Exact changed paths: `.github/workflows/combat-visual-qa.yml`; `scripts/behaviors/enemies/enemy_combat_lifecycle.gd`; `scripts/behaviors/shieldbearer_behavior.gd`; `scripts/behaviors/siege_engine_behavior.gd`; `scripts/entities/arrow.gd`; `scripts/entities/building.gd`; `scripts/entities/combat_visual_feedback.gd`; `scripts/entities/enemy.gd`; `scripts/entities/enemy_bolt.gd`; `scripts/entities/player.gd`; `scripts/entities/villager.gd`; `tests/combat_visual_feedback.gd`; `tests/shot_combat_engagement.gd`; `tests/siege_engine_behavior.gd`.

Exact-head historical checks remain successful: Godot CI #42742842633, Battlefield Combat Visual QA #42742842502, Building Visual QA #42742842653, Campaign Simulation QA #42742842817, Builder Reachability QA #42742842505, Autonomous Wave Diagnostic #42742842641, and Role Sprite Visual QA #42742842469. These are PR-head runs, not current-main runs. The only submitted review remains COMMENTED (not APPROVED), explicitly withholding visual acceptance until melee, shield, and directional fracture cues are readable during normal-speed desktop gameplay. #212 remains draft; no merge. No new rendered artifact or human desktop acceptance was found.

### A, B, D status

The 43 behind-only names remain historical; this run did not exhaustively recompare all 43 against `c1cdc500...`. No branch-delete API is exposed; `update_ref` is not a deletion substitute. No ref was changed. External deployments/webhooks/consumers remain outside the available reference audit.

The diverged inventory still lacks complete per-branch dispositions; no production integration was justified in this bounded batch. The live six-PR set remains #212, #213, #210, #214, #152 and #150. #213/#210 remain ordered behind #212 reconciliation; #214 remains gated on actual Acer Aspire One A0756 measurements; Android #150/#152 remain parked.

No branch-protection/ruleset write operation is exposed. Prior protection access returned HTTP 403; no protection is enabled or claimed. `worklist.md` continues to point to this checkpoint.

**A–D remain incomplete.** No final clean checkpoint and no Stage E transition are authorized.


## Autonomous cleanup refresh — 2026-12-14

**Live main ref re-read:** `40448f59112cc9dfde6ebd03183ebb6f6142416f`. The repository default-branch ref currently points to this SHA (not the older `c1cdc500...` snapshot cited in the preceding refresh). Exact-SHA push workflow lookup returned Godot CI run [#49052338288](https://github.com/shimleabyte/hold-the-keep/actions/runs/49052338288), completed successfully. This validates the current main SHA.

### Live inventory and reference limits

The branch endpoint was fetched on both pages (100 entries on page 1; 70 entries on page 2; 170 total names returned). The inventory includes `main`; no branch was deleted or moved. The original 43 behind-only list remains a historical candidate set and has not been exhaustively re-compared against this live main SHA in this run. No genuine branch-delete function is exposed by the connected GitHub tools; `update_ref` is explicitly not a deletion mechanism and was not used. Deployments, hooks/webhooks and other external consumers were not exhaustively enumerated.

### C — current PR spot-check

The open-PR endpoint still returned the documented six-PR set: #212, #213, #210, #214, #152 and #150. #212 remains open/draft at head `6d0ce0f69c4775412f0c9dcbe55fc80bbc1a9d1c`; its existing seven named validation runs are historical PR-head evidence, not evidence of integration with current main. Its body/review record still requires normal-speed desktop visual acceptance and an approving review. #210 remains open/draft at `c1c87dbb6b01dcfb9e3d7aae5c19d70db5ccd541` and explicitly requires live multi-role work-cycle acceptance. #213 remains open/draft; its documented directional-FX changes overlap the combat/building surface in #212 and must be reconciled before #210. No PR was merged or closed.

#214 remains draft until actual Acer Aspire One A0756 measurements are attached. #150 and #152 remain parked because Android is deferred.

### D — protection and worklist

Rulesets GET returned an empty array. The connected GitHub toolset exposes no branch-protection/ruleset write action, and the repository administration endpoint has previously returned HTTP 403. Main is therefore **not protected**; no protection is claimed. `worklist.md` was fetched and still links to `docs/REPOSITORY_CLEANUP_CHECKPOINT.md` as the authoritative checkpoint, while its embedded implementation/branch counts are historical and explicitly subordinate.

**A–D remain incomplete.** A's candidate/reference audit, B's complete per-branch dispositions, C's six final dispositions, and D's required protection remain unresolved. Stage E remains locked. No production patch, branch ref, or PR state was changed in this run.


## Live cleanup refresh — 2026-12-15

This section supersedes prior live-state snapshots above where they conflict. The latest repository commit returned by GitHub commit search is `dd5b25ed91ecedc8dd635f02cc43c498a392f778`. Its push-triggered Godot CI run #49189550041 is completed with conclusion `success`. This verifies that exact main checkpoint commit.

### Current PR gate refresh

Live PR metadata was fetched for all six documented open PRs. All six remain open and draft; none was merged or closed.

- #212: mergeable; head `6d0ce0f69c4775412f0c9dcbe55fc80bbc1a9d1c`. Latest review remains COMMENTED, not APPROVED. It explicitly requires normal-speed desktop readability evidence for melee, shield and building-fracture cues. No approval or new gameplay acceptance evidence was returned.
- #213: mergeable; head `c336f7923e9b522898bd778f311c0382bf68d4d2`. Reviews remain COMMENTED. The review records the required shared damage-path reconciliation with #212: one damage application, source-derived direction, fracture state plus debris direction, both siege paths preferring `take_damage_from()`, and retaining the one-argument fallback. Do not merge independently.
- #210: mergeable; head `c1c87dbb6b01dcfb9e3d7aae5c19d70db5ccd541`. Still draft; shared villager/combat review and dynamic multi-frame work-cycle acceptance remain prerequisites.
- #214: mergeable; head `23f53abd0698e0ce482def8d9b8ce9c8e1913a8f`. Still draft. Its body explicitly says it is a diagnostic probe and requires actual target-laptop measurements; none is attached in the PR metadata.
- #150: mergeable; still draft and Android-deferred. No physical-device evidence is claimed.
- #152: not mergeable at this fetch; still draft and Android-deferred. No physical-device evidence is claimed.

### Current limitations and disposition

The live repository metadata confirms default branch `main`, and repository permissions report admin/maintain/push for the connected identity. However, the available GitHub connector exposes no branch-delete action and no branch-protection/ruleset write action. Its available ref-update operation moves refs and is explicitly not a deletion substitute. No branch was deleted, moved, or force-updated. No PR was merged or closed.

This run did not obtain a complete fresh branch enumeration, exhaustive deployment/webhook consumer inventory, or a fresh exact-tip comparison for all 43 recorded behind-only candidates. Therefore none of those candidates is newly approved for deletion, and the historical 170-branch inventory must not be presented as current.

The diverged-branch disposition remains incomplete. The six PRs remain unresolved under the acceptance gates above. Main protection is not claimed enabled. A–D remain incomplete; Stage E remains locked. Keep `worklist.md` pointing to this checkpoint.


## Autonomous cleanup refresh — 2026-12-16

**Live default-branch ref:** `77374f1c95d96fcbe55c80fea31b89d5666ffefa` (re-read from `refs/heads/main`). Exact-SHA push-triggered Godot CI run [#49439919569](https://github.com/shimleabyte/hold-the-keep/actions/runs/49439919569) completed successfully on this SHA. This validates current main before this documentation-only append. The repository branch endpoint returned 100 entries on page 1 and 70 on page 2 (170 names total in this enumeration). Open PR endpoint returned exactly six: #214, #213, #212, #210, #152 and #150; all remain open and draft.

### A — first five recorded behind-only candidates rechecked

Each branch tip was taken from the live branch listing and compared against the exact main SHA above (compare base=main, head=branch tip). All five have zero unique commits; their tip is an ancestor of main. Exact-tip push workflow lookups and PR history were also checked:

| Branch | Tip SHA | Compare | Push runs at exact tip | PR evidence | Disposition |
|---|---|---|---|---|---|
| `art/faction-equipment-silhouette-pass` | `cf4d6933bb79bdafdf4a6788ddc95b8bd6ed25d1` | 0 ahead / 64 behind | none returned | PR #182 is merged, but its head was a different branch/SHA (`art/phase-08.9-villager-character-family`, `4185a436...`); no exact equivalence established | delete-candidate; retain pending exact patch/reference review |
| `combat/player-skills-enemy-ai` | `ec2a41bd450c58cec2d75b7e3c00f7f02e6717e0` | 0 ahead / 1137 behind | none returned | no PR search result | delete-candidate; external refs not exhaustively checked |
| `docs/update-phase-11-integration-status` | `d5c2fe32d5604a9e5c79dccf5257c4150f6f70fe` | 0 ahead / 214 behind | 3 completed successful push runs returned | no PR search result | retain pending investigation because exact tip has historical workflow runs |
| `feat/blacksmith-forge` | `e74a90a8df059a37927251c6c3c1ae32bb4ddb18` | 0 ahead / 534 behind | none returned | no PR search result | delete-candidate; external refs not exhaustively checked |
| `feat/character-animation-pass` | `4b5699018593dc61a1ebf46f8d34ae65535d04db` | 0 ahead / 1045 behind | none returned | no PR search result | delete-candidate; external refs not exhaustively checked |

No branch was deleted. The connected GitHub tool inventory still exposes no genuine branch-delete operation. The exact-tip workflow lookup is limited to returned Actions runs and does not prove absence of deployments, hooks/webhooks, environment consumers, or external references. Do not infer deletion safety from zero push runs alone. PR #182 being merged does not prove the different candidate tip is patch-equivalent; no such equivalence is claimed.

### Current A–D state

- **A:** Five of the 43 historical candidates were freshly compared; 38 remain un-rechecked against this main SHA. Four of the five are behind-only delete-candidates pending exhaustive references; one is retained pending workflow-reference investigation. No deletion is possible through the currently exposed GitHub actions.
- **B:** Complete per-branch disposition of the diverged inventory remains outstanding. This batch did not integrate production code.
- **C:** Six open PRs remain unchanged. #212 must be reviewed first; #213 requires shared damage-path reconciliation; #210 follows after shared villager/combat changes. #214 stays draft pending real Acer Aspire One A0756 measurements; Android #150/#152 stay parked. No merge or closure was justified in this batch.
- **D:** Exact-main Godot CI is green for `77374f1...` before this append. The new documentation commit still requires its own exact-SHA CI result. No branch-protection/ruleset write action is exposed; main remains unprotected. `worklist.md` continues to point to this checkpoint.

**A–D remain incomplete.** The 43-candidate audit, complete diverged-branch dispositions, six PR dispositions, genuine branch deletion, and branch protection remain unresolved. Stage E remains locked.


## Autonomous cleanup refresh — 2026-12-17 (batch 2)

**Live main SHA:** `ffa3d1745ea211c87deb3ea0303f67fcefff979a`, re-read from `refs/heads/main`. The repository branch endpoint was freshly enumerated across pages 1 and 2: 170 branch records returned. This count is current for this enumeration only.

### A — next five recorded behind-only candidates

Each tip was read from the live branch list and compared with exact main SHA `ffa3d174...` using GitHub compare (base=main, head=branch). All five returned `status=behind`, `ahead_by=0`, with no unique commits. Exact-tip push-triggered workflow lookups returned no runs. Branch-specific PR searches and PR fetches returned the following closed/merged history:

| Branch | Tip SHA | Behind | PR history | Disposition |
|---|---|---:|---|---|
| `feat/frontier-world-generation-mainline` | `ba33b833139fde02be641183755be9aa509cb63e` | 952 | #10 and #16 closed, merged 2026-11-01 | delete-candidate; external refs not exhaustively checked |
| `feat/healer-infirmary` | `7dc6ebf32ed7a8162ddcef5e82019d151643c3db` | 552 | #67 closed, merged 2026-11-03 | delete-candidate; external refs not exhaustively checked |
| `feat/hunter-hunting-lodge` | `5ee139f0d4e44d268b1e0667b9d43bcd9ee3f557` | 685 | #64 closed, merged 2026-11-03 | delete-candidate; external refs not exhaustively checked |
| `feat/multi-stronghold-campaign` | `aa52e91a72412a65aa99b8e75914af1cee678d45` | 945 | #13 and #17 closed, merged 2026-11-01 | delete-candidate; external refs not exhaustively checked |
| `feat/phase-05-resource-worksites` | `8590955dc13b1de62a0480970df6cc4d9b13ab0d` | 918 | #19 closed, merged 2026-11-01 | delete-candidate; external refs not exhaustively checked |

These results establish ancestry containment and that the associated PRs are closed/merged. They do not prove every PR head SHA equals the current branch tip, nor exclude deployment, webhook, environment, or external consumers. No deletion was performed. The connected GitHub action inventory still contains no genuine branch-delete operation; do not substitute a ref update.

**A progress:** 10 of the 43 recorded candidates have now been compared against the current main SHA across the two recorded batches. The other 33 remain un-rechecked. None of the ten has been deleted.

### D — exact-main CI and worklist check

Exact-SHA push workflow lookup for current main `ffa3d174...` returned 1 workflow run(s): [{"id":49690363244,"name":"Godot CI","status":"completed","conclusion":"success"}].

`worklist.md` was fetched from live main and still points to `docs/REPOSITORY_CLEANUP_CHECKPOINT.md`. No branch-protection/ruleset write operation is exposed by the connected GitHub tool set; main remains unprotected.

### Current A–D state

- **A:** Ten of 43 candidates compared against live main; 33 remain. All ten are contained. No branch deletion is possible through the exposed operations; other external references are not exhaustively observable.
- **B:** Complete individual dispositions for the diverged inventory remain outstanding. No production integration was performed.
- **C:** The six documented PRs remain the required queue; no merge or closure was justified in this batch. #212 → #213 → #210 order remains; #214 is gated on real Acer measurements; #150/#152 remain parked.
- **D:** Current main is `ffa3d174...`. Exact-SHA workflow result is recorded above. Main protection remains unavailable through this integration. `worklist.md` points to this checkpoint.

**A–D remain incomplete. Stage E remains locked.**


## Automation continuation — 2026-12-18

**Live main SHA:** `5f68e500a6532836f0f9b8d42f7f8127ad856af5` (latest commit returned by repository-scoped commit search; default branch is `main`).

### A — behind-only candidates, batch 3 (five branches)
Compared each named branch against live `main` using GitHub compare:

| Branch | Ahead | Behind | Result |
|---|---:|---:|---|
| `feat/phase-06-shieldbearer-brace` | 0 | 834 | Fully contained |
| `feat/phase-06.4-faction-raids` | 0 | 780 | Fully contained |
| `feat/phase-06.5-faction-warfare-stress` | 0 | 768 | Fully contained |
| `feat/phase-07-conquest-objectives-mainline` | 0 | 884 | Fully contained |
| `feat/phase-09-balance-performance-release-mainline` | 0 | 881 | Fully contained |

The compare endpoint returned no unique commits or changed files for these five branches. The connector's compare response did not expose each branch tip SHA, so exact-tip workflow-run checks could not be performed; the workflow lookup cannot safely be substituted with the main SHA. A repository-wide PR search did not yield branch-head metadata sufficient to establish all historical/live references. These five remain **delete-candidates only**, not approved for deletion. No branch-delete operation is available in the connected GitHub tool inventory; do not emulate deletion with `update_ref`.

### C — PR #212 revalidation

- Current PR state: open, draft; mergeability reported `false`.
- Head: `6d0ce0f69c4775412f0c9dcbe55fc80bbc1a9d1c`; 27 commits, 14 changed files.
- Latest recorded review remains `COMMENTED`, not `APPROVED`; it explicitly withholds visual acceptance pending normal-speed desktop evidence for melee sweep, shield brace and directional building fracture readability.
- Exact-head workflow lookup returned seven successful runs: Godot CI #42742842633; Battlefield Combat Visual QA #42742842502; Building Visual QA #42742842653; Campaign Simulation QA #42742842817; Builder Reachability QA #42742842505; Autonomous Wave Diagnostic #42742842641; Role Sprite Visual QA #42742842469. These are successful historical exact-head runs, not proof of the outstanding human gameplay acceptance.
- No merge attempted. #212 remains blocked by draft state, false mergeability, absent approval and missing normal-speed desktop acceptance.

### D — current-main validation

Godot CI run #49948922233 completed successfully for the requested live main SHA `5f68e500a6532836f0f9b8d42f7f8127ad856af5`. The worklist file was fetched; its opening section still points readers to `docs/REPOSITORY_CLEANUP_CHECKPOINT.md` and warns that embedded branch counts are historical.

### Outstanding limitations

The available GitHub connector exposes no branch-delete operation and no branch-protection/ruleset write operation. Branch-tip SHA enumeration is also not exposed by the available branch-search/compare surface, preventing conclusive exact-tip workflow-reference checks for the behind-only candidates. No branches or PRs were deleted, merged, or closed. Main remains unprotected. A–D remain incomplete; Stage E remains locked.


## Autonomous cleanup refresh — 2026-12-18 (live PR/base reconciliation)

**Live main ref:** `88e7de13b1e926267a023155a77740632f244aa7`, re-read from `refs/heads/main`. Exact-SHA push-triggered Godot CI run [#50202178344](https://github.com/shimleabyte/hold-the-keep/actions/runs/50202178344) completed successfully on this SHA. This run validates the current main before this documentation append. The fetched open-PR collection still contains exactly #214, #213, #212, #210, #152 and #150; all six are draft.

### C — current-base reconciliation for priority PRs

Compared each current PR head against the exact live main SHA above (base=main, head=PR head). All three priority PRs are **diverged**, each 49 commits behind the current main baseline:

| PR | Head SHA | Ahead | Behind | Changed paths relative to current main | Exact-head PR workflows returned | Review state |
|---|---|---:|---:|---|---|---|
| #212 | `6d0ce0f69c4775412f0c9dcbe55fc80bbc1a9d1c` | 27 | 49 | 14 paths, including `building.gd`, `combat_visual_feedback.gd`, `enemy_combat_lifecycle.gd`, `siege_engine_behavior.gd`, `villager.gd`, and combat tests | 7 successful historical runs (Godot CI + six visual/simulation/reachability workflows); these are on the unchanged Nov 19 head, not a current-main-synchronized head | COMMENTED, no approval |
| #213 | `c336f7923e9b522898bd778f311c0382bf68d4d2` | 57 | 49 | 12 paths; overlaps #212 in `enemy_combat_lifecycle.gd`, `siege_engine_behavior.gd`, `building.gd`, `combat_visual_feedback.gd`, and combat tests; also changes FX layer and CI/test tooling | 4 successful historical runs (Godot CI, campaign simulation, pixel FX readability, building visual QA); exact current-base validation absent | Three COMMENTED reviews, no approval |
| #210 | `c1c87dbb6b01dcfb9e3d7aae5c19d70db5ccd541` | 5 | 49 | 4 paths: `sprite_anim.gd`, `villager.gd`, `animation_motion.gd`, `shot_role_sprite_gameplay.gd` | 4 successful historical runs (Godot CI, campaign simulation, builder reachability, role sprite visual QA); exact current-base validation absent | COMMENTED, no approval |

All three PR base SHAs still point to `d6a54036f7d7587c6e4cbd7188a620a6f9bc9d19`, not current main. #212 and #213 have substantial shared production-file overlap; #210 overlaps the villager/animation surface. Although PR metadata currently reports mergeable=true, that does not remove the 49-commit base drift or establish exact-current-head acceptance. Do not merge or close any of these PRs. Reconcile #212's patch against current main first, then #213's shared FX/damage semantics, then #210's villager animation behavior. Require fresh exact-head Godot 4.7 and relevant rendered QA after synchronization.

### D — worklist and baseline

Fetched `worklist.md` from main. Its opening still links to this checkpoint and explicitly warns that embedded branch counts and SHAs are historical; the file also contains older implementation baseline claims and should be modernized after the cleanup audit is complete. Main protection/ruleset write operations remain unavailable in the connected GitHub tool inventory. No claim of protection is made.

### Current disposition

- **A:** Previous checkpoint recorded 15/43 candidates compared on older SHAs. This run did not refresh the candidate inventory; do not count those 15 as freshly reconciled against `88e7de1...`. No branch-delete operation is exposed, and no ref was altered to imitate deletion.
- **B:** Diverged branch audit remains incomplete; no new branch was classified in this batch.
- **C:** Six PRs remain open/draft. #212/#213/#210 are confirmed stale-base and overlapping as detailed above. #214 remains gated on actual Acer Aspire One A0756 measurements. #150/#152 remain parked for deferred Android work.
- **D:** Exact-main Godot CI is green for `88e7de1...` before this documentation append. Main protection is not enabled. The appended checkpoint commit requires its own exact-SHA CI verification. `worklist.md` still points to this checkpoint.

**A–D remain incomplete. Stage E remains locked.**



## Autonomous cleanup refresh — 2026-12-19 (live main and PR disposition)

**Live main ref:** `c0b7d1b7b733aaab8a27aaa464ba6da7492292f3`, read directly from `refs/heads/main`. The previous checkpoint's `88e7de1...` baseline is stale.

### C — merged PR verification and remaining queue

Two priority PRs have now landed on main:

- **#212** merged 2026-12-18 04:17:07 UTC. Merge commit: `f4fa1f4f96a965940cbcaa66efab119252f68ce1`. Its merge is included in current main history. The PR's prior COMMENT review documented unresolved desktop visual acceptance, so the merge should not be interpreted as that human acceptance having occurred.
- **#210** merged 2026-12-18 04:26:09 UTC. Merge commit equals current main SHA `c0b7d1b7b733aaab8a27aaa464ba6da7492292f3`.

**#213 remains open and draft.** Its head is still `c336f7923e9b522898bd778f311c0382bf68d4d2`; compare against current main reports 57 commits ahead and 84 behind, with merge base `d6a54036f7d7587c6e4cbd7188a620a6f9bc9d19`. Its current delta is 12 paths, including shared combat/damage files `enemy_combat_lifecycle.gd`, `siege_engine_behavior.gd`, `building.gd`, and `combat_visual_feedback.gd`, plus FX layer and QA tooling. No integration was attempted: it remains draft, has no approval evidence, and its old-base patch requires semantic reconciliation against the already-landed #212 changes plus exact-head Godot 4.7 and rendered QA.

Remaining open PRs verified: #213, #214, #150 and #152. #214 remains hardware-gated on actual Acer Aspire One A0756 measurements. #150/#152 remain parked because Android is deferred. No PR was closed in this update.

### D — exact current-main verification

Exact-SHA push workflow lookup for `c0b7d1b7b733aaab8a27aaa464ba6da7492292f3` returned four completed successful runs:
- Godot CI #50224643608
- Battlefield Combat Visual QA #50224643649
- Role Sprite Visual QA #50224643592
- Campaign Simulation QA #50224643582

The current main SHA is therefore green for those four workflows. The previous checkpoint's exact-main CI references are historical only.

`worklist.md` was fetched from live main and continues to point to `docs/REPOSITORY_CLEANUP_CHECKPOINT.md`.

### A/B inventory refresh and blockers

The live branch API returned 168 branches across pages 1 and 2 (including main), not the old 170-branch snapshot. Two exact duplicate-tip pairs remain visible in the live listing:
- `feat/phase-09.3-late-act-reload-hardening` and `feat/phase-09.3-reload-acceptance` — identical tip `c8719082f95d362e62b8a04f5c3d9ca2959da2c4`.
- `work/dev-h-frontier-rendered-repeatability` and `work/dev-h-frontier-rendered-repeatability-final` — identical tip `65f852d6d923066ad38d2eb360e7299b949f20ff`.

The 43 behind-only candidates in the older inventory have not been re-compared as a complete set against `c0b7d1b...`; their historical containment claims are not current evidence. No candidate was deleted. The connected GitHub tool inventory exposes no genuine branch-delete operation. Do not imitate deletion with ref updates.

The branch-protection read endpoint returned HTTP 403 `Resource not accessible by integration`; the connected tool inventory has no branch-protection/ruleset write operation. Main protection is not enabled or verified.

**Current A–D status:** A incomplete (43 candidates need fresh ancestry/reference audit; genuine deletion unavailable); B incomplete (diverged inventory lacks full dispositions); C partially resolved (#212 and #210 merged, #213/#214/#150/#152 still open with stated gates); D partially resolved (current main workflows green and worklist pointer verified, but protection unavailable). **Do not mark A–D complete. Stage E remains locked.**



## Autonomous cleanup refresh — 2026-12-20 (live inventory and exact-SHA checks)

**Live main ref:** `69874ba680613d5d7282ffeab539346f3c7ce820`, verified from the live branch listing. The repository branch API returned 168 branch refs across two pages (100 + 68), including main. This replaces the 168-branch observation in the preceding run only if the refs are unchanged; branch names/tips were freshly read in this run.

### D — exact current-main CI

Push-triggered workflow lookup for exact main SHA `69874ba680613d5d7282ffeab539346f3c7ce820` returned Godot CI run [#50426878393](https://github.com/shimleabyte/hold-the-keep/actions/runs/50426878393), completed with conclusion `success`. No additional rendered workflow was returned for this exact SHA. Do not infer that prior-main rendered runs validate this newer commit.

`worklist.md` was fetched from live main; its content still contains the authoritative checkpoint path: verified.

### C — live PR queue and #213 audit

The live open-PR collection now contains four entries, not six:
- #213 — open/draft, head `c336f7923e9b522898bd778f311c0382bf68d4d2`.
- #214 — open/draft, head `23f53abd0698e0ce482def8d9b8ce9c8e1913a8f`; remains gated on actual Acer Aspire One A0756 measurements.
- #152 — open/draft; Android deferred.
- #150 — open/draft; Android deferred.

#212 and #210 are absent from the open queue; prior merge records remain as documented in the preceding section.

Compared #213 head against exact current main `69874ba...`: 57 commits ahead, 85 behind; merge base remains `d6a54036f7d7587c6e4cbd7188a620a6f9bc9d19`. The current diff is 12 paths: `.github/workflows/fx-readability-qa.yml`, `.github/workflows/godot-ci.yml`, enemy combat lifecycle, siege behavior, building damage, combat feedback, FX layer, three regression/capture tests, and `tools/run_tests.sh`. Exact-head PR workflow lookup for `c336f792...` returned four successful runs: Godot CI #44462439033, Campaign Simulation QA #44462438998, Pixel FX Readability QA #44462439056, and Building Visual QA #44462439075. These validate the old PR head, not its integration with current main. Three reviews are COMMENTED, none is approval. The latest review specifies the combined damage-path semantics required with #212 and asks to retain both directional fracture and debris assertions. #213 remains **retain / reconcile**, not merge-ready. No changes were pushed.

### B — duplicate-tip groups, bounded batch

Both previously identified duplicate-tip groups still exist in the live branch listing, with identical tip SHAs within each pair. They are not behind-only relative to current main; both tips diverge:

| Branch refs | Shared tip | Ahead / behind vs current main | Unique changed paths |
|---|---|---:|---|
| `feat/phase-09.3-late-act-reload-hardening`, `feat/phase-09.3-reload-acceptance` | `c8719082f95d362e62b8a04f5c3d9ca2959da2c4` | 6 / 794 | `tests/README.md`, `tests/campaign_reload_hardening.gd` |
| `work/dev-h-frontier-rendered-repeatability`, `work/dev-h-frontier-rendered-repeatability-final` | `65f852d6d923066ad38d2eb360e7299b949f20ff` | 7 / 443 | `.github/workflows/rendered-world-qa.yml`, `tests/shot_frontier_seed_compare.gd` |

The two refs in each pair are exact same-tip duplicates, but their shared tips are not contained in current main. The first pair has closed unmerged PR history #130/#132 on the same tip; the separate rendered-world workflow PR #138 merged from a different head SHA. No exact-tip push workflow runs were returned for either shared tip. Classify each same-tip pair as **retain pending duplicate-ref disposition**; do not delete one ref based on tip equality alone because PR/history and external reference review is incomplete. No patch integration performed.

### A — behind-only candidates and deletion limitation

The 43 recorded candidate names remain a historical list and were not all re-compared against `69874ba...` in this batch. No branch is newly deletion-approved. The live inventory and current PR heads were refreshed, but deployments, webhooks, and external consumers are not exhaustively enumerable from the exposed connector. The connected GitHub tool inventory still has no genuine branch-delete operation. Branch/ref updates are not deletion and were not used. No branch was deleted.

### D — protection limitation

The connected GitHub tool inventory exposes no branch-protection/ruleset write operation. The prior protection read returned HTTP 403 `Resource not accessible by integration`. Main protection is not enabled or claimed.

**A–D remain incomplete.** #213 requires shared-path reconciliation and fresh integration validation; #214 and Android PRs retain their gates; behind-only candidates and diverged branches still need complete dispositions; genuine branch deletion and protection writes remain unavailable. Stage E remains locked.


## Autonomous cleanup refresh — 2026-12-21 (live main, priority PR and duplicate-tip batch)

**Live main:** `ee87b78c1eb93a47fdaaab304c20aad82c786ac2`, verified from `refs/heads/main`. Live branch listing returned 168 refs across two pages (100 + 68). Exact-SHA push workflow lookup returned Godot CI run [#50564146688](https://github.com/shimleabyte/hold-the-keep/actions/runs/50564146688), completed successfully on this exact main SHA. No other exact-SHA rendered workflow was returned.

**C — current open PR queue:** exactly #214, #213, #152 and #150; all remain draft. #212 and #210 remain merged as previously recorded. #213 head remains `c336f7923e9b522898bd778f311c0382bf68d4d2`, base `d6a54036f7d7587c6e4cbd7188a620a6f9bc9d19`. Compared against current main: 57 ahead / 86 behind, merge base `d6a540...`, 12 changed paths (FX workflow, Godot CI workflow, enemy lifecycle, siege behavior, building damage, combat feedback, FX layer, three tests, test runner). PR metadata currently reports mergeability unknown; three submitted reviews are COMMENTED, none APPROVED. Review history explicitly documents a shared damage-path conflict with #212: siege impact routing, directional structure damage, and FX assertions require deliberate reconciliation. No merge or branch update performed. #214 remains gated on actual Acer Aspire One A0756 measurements; #150/#152 remain parked because Android is deferred.

**B — bounded duplicate-tip refresh:** re-compared both previously recorded duplicate-tip groups against current main:
- `feat/phase-09.3-late-act-reload-hardening` / `feat/phase-09.3-reload-acceptance`, shared tip `c8719082f95d362e62b8a04f5c3d9ca2959da2c4`: 6 ahead / 795 behind; merge base `af145dc2b54e70b26a80becdbbb4fcf84927d59f`; changed paths `tests/README.md`, `tests/campaign_reload_hardening.gd`.
- `work/dev-h-frontier-rendered-repeatability` / `work/dev-h-frontier-rendered-repeatability-final`, shared tip `65f852d6d923066ad38d2eb360e7299b949f20ff`: 7 ahead / 444 behind; merge base `df80c3deae9a526d71c29faae1179f1a8e2eb03d`; changed paths `.github/workflows/rendered-world-qa.yml`, `tests/shot_frontier_seed_compare.gd`.
Both pairs remain exact same-tip duplicate refs but diverge substantially from main. Classify as **retain pending history/reference disposition**; no deletion or integration is justified by tip equality alone.

**A — blocker unchanged:** the 43 behind-only candidate names have not yet been exhaustively re-compared to `ee87b78...` with exact tips and live-reference checks. The connected GitHub tool inventory still exposes no genuine branch-delete operation. No ref update was used as a deletion substitute; no branch deleted. Workflow, PR, and deployment/external consumer reference checks remain incomplete.

**D — blocker unchanged:** main's exact-SHA Godot CI is green as above; worklist pointer remains present. No branch-protection/ruleset write operation is exposed by the connected tool inventory; the earlier read endpoint returned HTTP 403 `Resource not accessible by integration`. Main protection is not enabled or claimed.

**Status:** A–D incomplete. #213 remains retain/reconcile; #214 and Android PRs retain their documented gates; all branch dispositions and branch-protection requirements remain unresolved. Stage E remains locked.


## Autonomous cleanup refresh — 2026-12-22 (current live state)

**Live main SHA:** `40da0f54b85b9651267f17ac65b6e7cd500ada37`, verified from `refs/heads/main` and the live branch listing (168 refs across two pages, including main).

### D — exact-SHA CI

Push-triggered workflow lookup for exact main SHA `40da0f54b85b9651267f17ac65b6e7cd500ada37` returned Godot CI run [#50709139667](https://github.com/shimleabyte/hold-the-keep/actions/runs/50709139667), completed successfully. No other exact-SHA rendered workflow was returned. The live `worklist.md` still points to `docs/REPOSITORY_CLEANUP_CHECKPOINT.md`.

### C — current PR queue and #213 gate

The live open PR collection contains exactly #214, #213, #152 and #150; all are draft. #212 and #210 are no longer open and remain recorded as merged in the preceding sections. #213 remains at head `c336f7923e9b522898bd778f311c0382bf68d4d2`, targeting stale base `d6a54036f7d7587c6e4cbd7188a620a6f9bc9d19`. GitHub currently reports mergeability `null` / `unknown`. Its 12 changed paths are: FX readability workflow, Godot CI workflow, enemy combat lifecycle, siege behavior, building damage, combat visual feedback, FX layer, three regression/capture tests, and `tools/run_tests.sh`. The three recorded reviews are all COMMENTED; none is approval. Exact-head PR workflow lookup returned four successful historical runs: Godot CI #44462439033, Campaign Simulation QA #44462438998, Pixel FX Readability QA #44462439056, and Building Visual QA #44462439075. These are on the PR head, not a current-main integration commit. Do not merge #213 until shared damage-path changes are reconciled with merged #212 and fresh exact-integration validation passes. #214 remains gated on actual Acer Aspire One A0756 measurements; #150/#152 remain parked because Android is deferred.

### A/B — branch inventory and unresolved audit

The live branch API returned 168 refs (100 + 68), including main. The 43 behind-only names remain a historical candidate list; their complete fresh ancestry and live-reference reconciliation against this main SHA was not completed in this run. No branch was deleted. The connected GitHub tool inventory exposes no genuine branch-delete operation; no ref update was used as a substitute. The two exact duplicate-tip groups remain recorded above and require complete PR/reference disposition before either duplicate ref can be classified for deletion. No broad diverged-branch batch was completed in this run; do not infer dispositions from old counts.

### D — protection limitation

The connected GitHub tool inventory exposes no branch-protection or ruleset write operation. The prior protection read returned HTTP 403 `Resource not accessible by integration`. Main protection is not enabled or claimed.

**A–D remain incomplete.** The 43 candidate ancestry/reference audit, full diverged-branch dispositions, remaining PR gates, genuine branch deletion, and protection requirement remain unresolved. Stage E remains locked.



## Autonomous cleanup refresh — 2026-12-23 (live repository verification)

**Live main SHA:** `e210dd9ae3cf628b11160f633a4776612fbadad3`, verified from `refs/heads/main`.

### D — exact-main CI and protection

Push-triggered workflow lookup for exact main SHA `e210dd9ae3cf628b11160f633a4776612fbadad3` returned Godot CI run [#50946368207](https://github.com/shimleabyte/hold-the-keep/actions/runs/50946368207), completed with conclusion `success`.

The live `worklist.md` still points to `docs/REPOSITORY_CLEANUP_CHECKPOINT.md`. The public rulesets read returned an empty array. The branch-protection read endpoint returned HTTP 403 `Resource not accessible by integration`. The connected GitHub tool inventory exposes no branch-protection/ruleset write operation. Main protection is therefore not enabled or verified.

### C — live open PR queue

The live open-PR API currently returns exactly four open PRs, all draft:

- #213 — head `c336f7923e9b522898bd778f311c0382bf68d4d2`, base `d6a54036f7d7587c6e4cbd7188a620a6f9bc9d19`.
- #214 — head `23f53abd0698e0ce482def8d9b8ce9c8e1913a8f`, still gated on actual Acer Aspire One A0756 measurements.
- #152 — Android deferred; keep parked.
- #150 — Android deferred; keep parked.

#212 and #210 are absent from the open queue and remain previously recorded as merged. #213 still targets the stale base SHA above. No mergeability/review/validation evidence in this refresh justifies merging it; retain the documented shared combat/FX reconciliation gate. No PR was changed.

### A/B — live branch inventory and audit limits

The live branches API was refreshed across pages 1 and 2 (100 + 68 entries), confirming 168 branch refs including main. The recorded 43 behind-only candidate names were not individually re-compared for ancestry and live PR/workflow references in this run; no new deletion approvals are made. The connected tool inventory exposes no genuine GitHub branch-delete operation. No ref update was used to imitate deletion, and no branch was deleted.

The two exact duplicate-tip groups and prior bounded diverged-branch samples remain as documented above. This run did not complete a new full unique-commit/patch-equivalence disposition batch for the remaining diverged refs; do not treat historical sample labels as a complete audit.

**A–D remain incomplete.** A still lacks complete candidate-by-candidate ancestry/reference checks and genuine deletion capability. B still lacks full branch dispositions. C has four open PRs with documented gates. D has green exact-main Godot CI and a verified worklist pointer, but branch protection remains unavailable through the connected integration. Stage E remains locked.


## Autonomous cleanup refresh — 2026-12-24 (live main and bounded priority-branch audit)

**Live main SHA:** `8cfa02515aeb90efd90999937bc5570b31f52b6a`, verified from `refs/heads/main`. Live branch inventory returned 168 refs across two pages (100 + 68). Exact-SHA push workflow lookup returned Godot CI run [#51223329097](https://github.com/shimleabyte/hold-the-keep/actions/runs/51223329097), completed successfully on this exact main SHA.

### B — bounded branch comparison batch

Re-compared the two known duplicate-tip groups and the two active feature PR heads against current main:

- `feat/phase-09.3-late-act-reload-hardening` and `feat/phase-09.3-reload-acceptance`, shared tip `c8719082f95d362e62b8a04f5c3d9ca2959da2c4`: **6 ahead / 798 behind**, merge base `af145dc2b54e70b26a80becdbbb4fcf84927d59f`; changed paths `tests/README.md` and `tests/campaign_reload_hardening.gd`. Same-tip duplicates remain **retain pending PR/reference disposition**; neither is contained in main.
- `work/dev-h-frontier-rendered-repeatability` and `work/dev-h-frontier-rendered-repeatability-final`, shared tip `65f852d6d923066ad38d2eb360e7299b949f20ff`: **7 ahead / 447 behind**, merge base `df80c3deae9a526d71c29faae1179f1a8e2eb03d`; changed paths `.github/workflows/rendered-world-qa.yml` and `tests/shot_frontier_seed_compare.gd`. Same-tip duplicates remain **retain pending PR/reference disposition**; neither is contained in main.
- #213 head `c336f7923e9b522898bd778f311c0382bf68d4d2`: **57 ahead / 89 behind**, merge base `d6a54036f7d7587c6e4cbd7188a620a6f9bc9d19`, 12 changed paths (FX readability workflow, Godot CI workflow, enemy lifecycle, siege behavior, building damage, combat feedback, FX layer, three tests, test runner). PR remains draft; mergeability is unknown; three reviews are COMMENTED, none APPROVED. Its four exact-head workflow runs (#44462439033, #44462438998, #44462439056, #44462439075) are successful but historical and do not validate integration with current main. Classify **retain / reconcile**, not integrate.
- #214 head `23f53abd0698e0ce482def8d9b8ce9c8e1913a8f`: **3 ahead / 89 behind**, merge base `d6a54036f7d7587c6e4cbd7188a620a6f9bc9d19`; one added path `tools/hardware_acceptance_probe.gd`. Its exact-head Godot CI run #43168403680 is successful but does not provide the required actual Acer Aspire One A0756 measurements. Classify **retain / hardware-gated**.

### A — deletion and candidate reconciliation

The 43 recorded behind-only candidate names have still not been individually re-compared for containment and all live references. The connected tool inventory exposes no genuine branch-delete operation; only branch search/read and branch creation are available, not deletion. No ref update was used as a substitute. No branch was deleted. Workflow and PR references can be checked through exposed APIs, but external consumers/deployments are not exhaustively enumerable; do not approve deletion without that evidence.

### C — live PR queue

The live open queue remains #213, #214, #152 and #150. #213 remains draft and blocked on shared damage-path reconciliation plus fresh integration validation. #214 remains draft pending actual hardware measurements. #150/#152 remain parked because Android is deferred. No PR state was changed.

### D — baseline and protection

Exact-main Godot CI is green on `8cfa025...` (run #51223329097). `worklist.md` still points to this authoritative checkpoint. Public rulesets read returned an empty array; branch-protection read returned HTTP 403 `Resource not accessible by integration`. No branch-protection/ruleset write operation is exposed by the connected GitHub tool inventory. Protection is not enabled or claimed.

**A–D remain incomplete.** The 43 candidate reference/ancestry checks, complete diverged-branch dispositions, #213 reconciliation, #214 hardware gate, Android PR disposition, genuine branch deletion and protection requirements remain unresolved. Stage E remains locked.


## Autonomous cleanup refresh — 2026-12-25 (live main and #213 integration gate)

**Live main SHA:** `740e569ef29fcbe0e0b426dffab0d642ceee8796`, verified from `refs/heads/main`. This differs from the latest main SHA recorded in the preceding checkpoint section (`8cfa025...`); this run treats the live ref as authoritative. Live branch API returned 168 refs across pages 1 and 2 (100 + 68). Exact-SHA push workflow lookup for `740e569...` returned Godot CI run [#51479238901](https://github.com/shimleabyte/hold-the-keep/actions/runs/51479238901), completed successfully.

### C — #213 current integration gate

Live open PR collection returned exactly #214, #213, #152 and #150. All four are draft. #212 and #210 are absent from the open queue and remain recorded as merged.

PR #213 exact head remains `c336f7923e9b522898bd778f311c0382bf68d4d2`; it targets the stale base SHA `d6a54036f7d7587c6e4cbd7188a620a6f9bc9d19`. Comparing that head against current live main `740e569...` returns **57 ahead / 90 behind**, merge base `d6a540...`, status diverged. GitHub PR metadata reports `mergeable=false`, `mergeable_state=dirty`. All three submitted reviews are COMMENTED; none is an approval. Exact-head workflow lookup returns four successful historical runs: Godot CI #44462439033, Campaign Simulation QA #44462438998, Pixel FX Readability QA #44462439056, Building Visual QA #44462439075. These runs are on the PR head and do not validate a reconciled integration against current main.

The 12 changed paths are:
- `.github/workflows/fx-readability-qa.yml` (added)
- `.github/workflows/godot-ci.yml`
- `scripts/behaviors/enemies/enemy_combat_lifecycle.gd`
- `scripts/behaviors/siege_engine_behavior.gd`
- `scripts/entities/building.gd`
- `scripts/entities/combat_visual_feedback.gd`
- `scripts/entities/fx_layer.gd`
- `tests/combat_visual_feedback.gd`
- `tests/fx_layer.gd` (added)
- `tests/shot_fx_readability.gd` (added)
- `tests/siege_engine_behavior.gd`
- `tools/run_tests.sh`

Disposition: **retain / reconcile**, not integrate. The branch is dirty against live main, has shared combat/damage-path overlap, and lacks current-main integration validation. No merge or branch mutation performed. #214 remains hardware-gated pending actual Acer Aspire One A0756 measurements. #150/#152 remain parked because Android is deferred.

### A/B — branch inventory and bounded audit status

The live branch inventory is 168 refs. This run did not individually compare the 43 historical behind-only candidate tips or exhaustively audit all diverged refs. No new branch disposition is approved from inventory alone. Existing duplicate-tip pairs remain unresolved and are not deletion-approved. The connected GitHub tool inventory exposes no genuine branch-delete operation; branch ref updates are not deletion and were not used. No branch was deleted.

### D — baseline and protection

The exact live-main Godot CI result is run #51479238901, successful on `740e569...`. The live `worklist.md` continues to point to `docs/REPOSITORY_CLEANUP_CHECKPOINT.md`. The rulesets read returned an empty array. The branch-protection read returned HTTP 403 `Resource not accessible by integration`. No branch-protection/ruleset write operation is exposed by the connected GitHub tool inventory. Protection is not enabled or claimed.

**A–D remain incomplete.** The behind-only candidate ancestry/reference audit, full diverged-branch dispositions, remaining PR gates, genuine branch deletion and branch-protection requirements remain unresolved. Stage E remains locked.


## Autonomous cleanup refresh — 2026-12-26 (live main and PR reconciliation)

**Live main SHA:** `2575619da02cd41831e7a764b016e46ad457a982`, verified from `refs/heads/main`. This supersedes the preceding checkpoint's recorded main SHA. Push-triggered Godot 4.7 CI lookup for this exact SHA returned successful run [#51704574473](https://github.com/shimleabyte/hold-the-keep/actions/runs/51704574473).

### A/B — refreshed inventory and priority comparison

The live branch API returned **168 refs** across pages 1 and 2 (100 + 68). The 43 historical behind-only candidates were not individually reconciled for ancestry and PR/workflow/other live references in this run; no deletion approval is made. The connected GitHub tool inventory exposes branch/ref reads and ref updates, but no genuine branch-delete operation. No ref update was used to imitate deletion; no branch was deleted. Full diverged-branch dispositions remain incomplete.

Compared #213 head `c336f7923e9b522898bd778f311c0382bf68d4d2` against this live main: **57 ahead / 91 behind**, merge base `d6a54036f7d7587c6e4cbd7188a620a6f9bc9d19`, status diverged, 12 changed paths. Current PR metadata reports `mergeable=null` and `mergeable_state=unknown`; it remains draft and targets the stale base SHA. Its historical exact-head workflow passes do not validate integration with current main. Disposition remains **retain / reconcile**, not integrate.

### C — current open PR queue

The live API returns four open draft PRs: #213, #214, #152 and #150. #212 and #210 are absent from the open queue (previously recorded as merged). #214 remains gated on actual Acer Aspire One A0756 measurements; #150/#152 remain parked because Android is deferred. No PR was changed.

### D — current baseline

Godot 4.7 CI is successful on exact main SHA `2575619...` (run #51704574473). `worklist.md` still points to `docs/REPOSITORY_CLEANUP_CHECKPOINT.md`. The connected tool inventory exposes no branch-protection/ruleset write operation; prior protection read returned HTTP 403 `Resource not accessible by integration`. Protection is not enabled or claimed.

**A–D remain incomplete.** The 43 candidate ancestry/reference checks, full diverged-branch dispositions, #213 integration gate, #214 hardware gate, Android PR disposition, genuine branch deletion, and branch-protection requirement remain unresolved. Stage E remains locked.


## Autonomous cleanup refresh — 2026-12-27 (exact-main CI and live inventory)

**Live main SHA:** `1058f866fc155f748546753450d12eb7d37e5abe`, verified from `refs/heads/main`. The live Actions run list confirms exact-SHA Godot CI run [#51876134299](https://github.com/shimleabyte/hold-the-keep/actions/runs/51876134299), completed successfully on 2026-12-26T01:15:14Z. This resolves the prior run's pending exact-SHA CI check for this main commit.

### A/B — refreshed refs and audit boundary

The live branch API returned **168 refs** across pages 1 and 2 (100 + 68). This run did not individually compare the 43 historical behind-only candidate tips for ancestry and PR/workflow/other references, and did not complete the full diverged-branch patch-equivalence audit. No branch disposition is inferred from the inventory alone. The connected GitHub tool inventory still exposes no genuine branch-delete operation; `update_ref` is not deletion and was not used. No branch was deleted.

### C — live PR queue and #213

The live open PR collection contains #214, #213, #152 and #150; all four remain draft. #212 and #210 are absent from the open queue and remain recorded as merged. PR #213 remains at head `c336f7923e9b522898bd778f311c0382bf68d4d2`, base `d6a54036f7d7587c6e4cbd7188a620a6f9bc9d19`, with 12 changed paths, three COMMENTED reviews and mergeability `null` / state `unknown`. No PR state changed. Its historical exact-head checks do not establish current-main integration. Retain/reconcile remains the disposition.

#214 remains draft pending actual Acer Aspire One A0756 measurements. #150 and #152 remain parked because Android is deferred.

### D — protection and worklist

The live branch inventory reports 168 refs; branch-protection read again returns HTTP 403 `Resource not accessible by integration`. Rulesets read is unavailable/empty for this connection, and the connected tool inventory exposes no branch-protection/ruleset write operation. Protection is not enabled or claimed. `worklist.md` still contains the pointer to `docs/REPOSITORY_CLEANUP_CHECKPOINT.md`.

**A–D remain incomplete.** Exact-main CI is now verified for `1058f866...`, but the 43 candidate ancestry/reference checks, complete diverged-branch dispositions, #213 integration gate, #214 hardware gate, Android PR disposition, genuine branch deletion and branch-protection requirement remain unresolved. Stage E remains locked.


## Autonomous cleanup refresh — 2026-12-28 (live state and behind-only batch 1/5)

**Live main SHA:** `1f4ea5ea238934b629a8717482606f1b481b6797`, verified from `refs/heads/main`. Exact-main Godot CI run [#52039179980](https://github.com/shimleabyte/hold-the-keep/actions/runs/52039179980) completed successfully on 2026-12-27T01:43:17Z.

### A — first ten behind-only candidates rechecked

Live branch inventory remains **168 refs** (100 on page 1, 68 on page 2). Compared these ten recorded candidates against current main using GitHub's commit comparison endpoint; all have zero commits ahead and are therefore fully contained in main:

| Branch | Tip | Behind | Latest branch workflow lookup |
|---|---|---:|---|
| `art/faction-equipment-silhouette-pass` | `cf4d6933` | 111 | Run #42563412903 completed success |
| `combat/player-skills-enemy-ai` | `ec2a41bd` | 1184 | No run returned |
| `docs/update-phase-11-integration-status` | `d5c2fe32` | 261 | No run returned |
| `feat/blacksmith-forge` | `e74a90a8` | 581 | Run #41672803448 completed success |
| `feat/character-animation-pass` | `4b569901` | 1092 | No run returned |
| `feat/frontier-world-generation-mainline` | `ba33b833` | 998 | Run #41295196858 completed success |
| `feat/healer-infirmary` | `7dc6ebf3` | 598 | Run #41646555563 completed success |
| `feat/hunter-hunting-lodge` | `5ee139f0` | 731 | Run #41638014261 completed success |
| `feat/multi-stronghold-campaign` | `aa52e91a` | 991 | Run #41295675865 completed success |
| `feat/phase-05-resource-worksites` | `8590955d` | 964 | Run #41298620629 completed success |

The live open PR list contains only #214, #213, #152 and #150; none uses these ten branch names as its head. Workflow lookups above are historical latest-run lookups, not evidence of an active run. This batch is **ancestry-confirmed contained**, but not yet approved for deletion: other live references and full candidate list reconciliation remain outstanding.

### Live PR and protection refresh

Open PRs remain #214, #213, #152 and #150, all draft. #213 head remains `c336f7923e9b522898bd778f311c0382bf68d4d2`, based on old base SHA `d6a54036f7d7587c6e4cbd7188a620a6f9bc9d19`; no integration merge was attempted. #214 remains gated on real Acer Aspire One A0756 measurements; Android #150/#152 remain parked.

The connected GitHub tool inventory has no branch-delete action and its fetch operation is GET-only. No genuine DELETE request is available; no ref update was used as a substitute. Branch-protection read remains subject to the previously recorded HTTP 403 integration permission restriction; no write action is exposed. Protection is not enabled or claimed.

**A–D remain incomplete.** Only 10 of the 43 behind-only candidates have had ancestry and workflow lookups refreshed in this run. Remaining candidates, other live-reference checks, all diverged-branch dispositions, PR gates and branch protection remain unresolved. Stage E remains locked.


## Autonomous cleanup refresh — 2026-12-29 (live baseline and behind-only batch 2)

**Live main SHA before this checkpoint update:** `48c20bfb6e42e2a04c38fb44f53a2e3eab3ce717`. The branch ref is verified live and currently reports `protected: false`. Exact-main Godot CI push run [#52203667598](https://github.com/shimleabyte/hold-the-keep/actions/runs/52203667598) completed successfully (`conclusion: success`) on this exact SHA.

**Live branch inventory:** 168 refs, retrieved in two pages (100 + 68). This is a refreshed inventory, not the older 170-ref baseline.

### A — next nine recorded candidates rechecked

Compared each tip against live `main`. All nine have `ahead_by: 0` and are fully contained. Push-event workflow lookup returned no run records for these nine tips:

| Branch | Tip | Behind | Push workflow lookup |
|---|---|---:|---|
| `feat/phase-06-factions-territorial-ai-rebased` | `38f6d19dcad0fdb91b206924a75f746f3eccf138` | 933 | None returned |
| `feat/phase-06-shieldbearer-brace` | `639996f9bfa1ae939891bc44afd5266148a9ef07` | 880 | None returned |
| `feat/phase-06.4-faction-raids` | `323fe74969a6c202cf84a0117de62369e19620f9` | 826 | None returned |
| `feat/phase-06.5-faction-warfare-stress` | `a1bf45b85498acb1b74b3857d7753d25fb6fc3a0` | 814 | None returned |
| `feat/phase-07-conquest-objectives-mainline` | `131e116a3330e0e01af26298ff8529157e335391` | 930 | None returned |
| `feat/phase-09-balance-performance-release-mainline` | `cb7d07a31d3a78b06f46b584bfd9b5d2019683e7` | 927 | None returned |
| `feat/phase-10-adaptive-viewport-mainline` | `c315002c01ace530a85948e86183d180cf560755` | 924 | None returned |
| `feat/regional-control-roads-mainline` | `1cda66041cfd9efc81ce26efcbe2448f7d5d1b21` | 1000 | None returned |
| `feat/responsive-resolution-visual-pass` | `efa34eb0dd61d7b1b50647a96996ed9a4179b3bb` | 1104 | None returned |

A further candidate, `feat/rival-local-depots-road-delivery`, was also rechecked: tip `04c76d6c8bd4a881c8139a1de6c5c798a383ed8e`, zero commits ahead / 125 behind. Its push-event lookup returned five historical successful workflows (Autonomous Wave Diagnostic #130, Role Sprite Visual QA #158, Rival Workforce Rendered QA #39, Campaign Simulation QA #499, Godot CI #1340); these are completed runs, not active runs.

This batch brings ancestry-confirmed candidates to 20 of 43 (the previous ten plus these ten). Ancestry containment alone is not deletion approval. The remaining candidates and other live references still require checks. The open PR search still returns #213, #214, #150 and #152, all open drafts; no PR was changed.

### D — exact protection state and blockers

The live `main` branch API explicitly reports `protected: false`. The repository metadata reports admin permission for the connected account, but the connected GitHub tool surface exposes no branch-delete action and its generic fetch operation is GET-only. It also exposes no branch-protection/ruleset write operation. Therefore no branch deletion or protection change was attempted. No ref update was used to imitate deletion.

`worklist.md` continues to point to this authoritative checkpoint.

**A–D remain incomplete.** Twenty of 43 candidate tips are ancestry-confirmed, but none is approved for deletion; 23 candidates remain unchecked, reference checks remain incomplete, diverged-branch dispositions remain incomplete, PR gates remain unresolved, and main protection is explicitly disabled. Stage E remains locked.



## Autonomous cleanup refresh — 2026-12-30 (live baseline and behind-only batch 3)

**Live main SHA:** `56fc5e1d57b1214df9b9b862fae913c2a19f6261`, independently refreshed from `refs/heads/main`. The live main branch API reports `protected: false`. Exact-main push workflow lookup returned Godot CI run [#52423837712](https://github.com/shimleabyte/hold-the-keep/actions/runs/52423837712), completed successfully on this exact SHA.

**Live branch inventory:** 168 refs, refreshed from two branch-list pages (100 + 68). This supersedes all earlier branch counts/SHA snapshots for current-state decisions.

### A — five more recorded behind-only candidates checked

Compared these five live branch tips with current `main` using GitHub's commit comparison endpoint. All returned `ahead_by: 0`; each tip is fully contained in main:

| Branch | Tip | Behind | Push workflow lookup |
|---|---|---:|---|
| `feat/scout-specialist` | `6d92bb21e5ca4dcffe8db292bfe17f84020cd6ce` | 661 | No run returned |
| `feat/strategic-map-stage-hud` | `656b049f5cb38137e5edefd8895bfc4bb6823025` | 1143 | No run returned |
| `feat/workplaces-and-specialist-jobs` | `8252ffec6289fd925819603aa98f3a2f80fce691` | 994 | No run returned |
| `fix/ci-regression-test-timeouts` | `bf92f2acbcd051cac5aae4bc28d1701de2c88d08` | 1045 | Historical Godot CI run #41289685804 completed failure |
| `fix/hud-discovered-type` | `8620a2de038bf6db5857e7f313377eae727edff7` | 1184 | No run returned |

The refreshed open-PR collection contains #214, #213, #152 and #150; none has one of these five branch names as its head. This is only a check against currently open PR heads and push-event workflow lookup; it does not prove absence of every other live reference. The historical failed workflow on `fix/ci-regression-test-timeouts` is not an active run, but it is retained as historical evidence.

The running ancestry-confirmed total is now **25 of 43** (20 previously recorded plus these five). These branches are not deletion-approved. No branch was deleted.

### C — PR state refreshed

The live PR fetch confirms:
- #212 is closed and merged at `f4fa1f4f96a965940cbcaa66efab119252f68ce1` (2026-12-18T04:17:07Z).
- #210 is closed and merged at `c0b7d1b7b733aaab8a27aaa464ba6da7492292f3` (2026-12-18T04:26:09Z).
- #213 remains open/draft, head `c336f7923e9b522898bd778f311c0382bf68d4d2`, 57 commits, 12 changed files, mergeable=false, base SHA `d6a54036f7d7587c6e4cbd7188a620a6f9bc9d19`. It is based on a stale base and conflicts with current main. No merge was attempted; disposition remains retain/reconcile.
- #214 remains open/draft pending actual Acer Aspire One A0756 measurements.
- #150 and #152 remain open/draft and parked because Android is deferred.

### D — protection and worklist

The live main branch endpoint explicitly reports `protected: false`; rulesets GET returned an empty array. The connected GitHub tool surface provides only GET for repository/ruleset/branch-protection reads and exposes no genuine branch-delete or branch-protection/ruleset write operation. The tool inventory contains no DELETE branch/ref action. No forced ref update or other deletion substitute was attempted. `worklist.md` still points to `docs/REPOSITORY_CLEANUP_CHECKPOINT.md`.

**A–D remain incomplete.** Twenty-five of 43 behind-only tips are ancestry-confirmed, but full live-reference checks and genuine deletion remain unresolved; 18 candidates remain unchecked. The full diverged-branch disposition audit remains incomplete. #213 reconciliation, #214 hardware measurements, Android PR dispositions, and branch protection remain unresolved. Stage E remains locked.


## Autonomous cleanup refresh — 2026-12-31 (live baseline and behind-only batch 4)

**Live main SHA before this documentation update:** `b26f4315ffd76cdb39bbac57b5d12ce4fb5cab86`, refreshed from `refs/heads/main`. The branch listing reports `protected: false`. Exact-main push workflow lookup returned Godot CI run [#52652347430](https://github.com/shimleabyte/hold-the-keep/actions/runs/52652347430), completed successfully on this exact SHA.

**Live branch inventory:** 168 refs, refreshed across two pages (100 + 68). This is the current inventory for this run.

### A — five additional behind-only candidates checked

Compared these five branch tips against live main. Each returned `ahead_by: 0`, so every tip is fully contained in main. Queried push-event workflow runs and commit-associated PRs:

| Branch | Tip | Behind | Push workflow evidence | Associated PR history |
|---|---|---:|---|---|
| `fix/rival-worker-cargo-conservation` | `a9c5319f` | 204 | Godot CI #42425775374 completed success | None returned |
| `integrate/data-db-validation-mainline` | `1c3cbde5` | 554 | No run returned | #71 closed/merged 2026-11-03; merge `92de6af2` |
| `overhaul/territory-expansion` | `56cf47d0` | 0 | No run returned | #1 closed/merged 2026-11-01; merge `a5183ff9` |
| `qa/desktop-export-acceptance` | `1bf73137` | 318 | Godot CI #42114721656 completed success | None returned |
| `qa/headed-mode-source-export` | `18588850` | 121 | Godot CI #42553213921 completed failure | None returned |

The workflow records returned are completed historical runs, not active runs. Commit-associated PR lookups returned only the two closed/merged PRs listed above; the live open-PR collection remains #214, #213, #152 and #150, none headed by these five branches. This verifies ancestry, current open-PR absence, and the returned push-run state for this batch. It does not prove absence of every conceivable external reference. These branches remain **ancestry-confirmed / not deletion-approved**. No branch was deleted.

The ancestry-confirmed total is now **30 of 43**. Thirteen recorded candidates remain unchecked.

### C — current #213 gate refreshed

PR #213 remains open and draft at head `c336f7923e9b522898bd778f311c0382bf68d4d2`, with 57 commits and 12 changed files. Live PR metadata reports `mergeable=false`. Its base SHA remains the old `d6a54036f7d7587c6e4cbd7188a620a6f9bc9d19`. The exact changed-file list remains:
- `.github/workflows/fx-readability-qa.yml`
- `.github/workflows/godot-ci.yml`
- `scripts/behaviors/enemies/enemy_combat_lifecycle.gd`
- `scripts/behaviors/siege_engine_behavior.gd`
- `scripts/entities/building.gd`
- `scripts/entities/combat_visual_feedback.gd`
- `scripts/entities/fx_layer.gd`
- `tests/combat_visual_feedback.gd`
- `tests/fx_layer.gd`
- `tests/shot_fx_readability.gd`
- `tests/siege_engine_behavior.gd`
- `tools/run_tests.sh`

Three reviews are all COMMENTED, not approvals. The review history explicitly documents the shared `building.gd` / siege damage-path overlap with #212 and the required single-damage integration: `take_damage_from()` must derive source direction, preserve the fracture state, and pass direction into the debris overload; both siege paths should prefer it with the one-argument fallback retained. Historical exact-head runs #44462439033 (Godot CI), #44462438998 (Campaign Simulation QA), #44462439056 (Pixel FX Readability QA), and #44462439075 (Building Visual QA) all completed successfully on the PR head. They do not validate reconciliation against current main. No merge attempted; retain/reconcile remains the disposition.

The live open PR collection still contains #214, #213, #152 and #150. #212 and #210 remain closed/merged. #214 remains hardware-gated pending actual Acer Aspire One A0756 measurements. #150 and #152 remain parked because Android is deferred.

### D — current protection state

The live main branch record reports `protected: false`; rulesets GET returned an empty array. Branch-protection GET returned HTTP 403 `Resource not accessible by integration`. The connected GitHub tool surface exposes no branch-delete action and no branch-protection/ruleset write action; generic fetch is GET-only. No deletion or protection mutation was attempted. `worklist.md` continues to point to `docs/REPOSITORY_CLEANUP_CHECKPOINT.md`.

**A–D remain incomplete.** Thirty of 43 candidate tips are ancestry-confirmed, but full reference reconciliation and genuine branch deletion remain unresolved; 13 candidates remain unchecked. Diverged-branch dispositions, #213 integration, #214 hardware evidence, Android PR disposition, and main protection remain unresolved. Stage E remains locked.

## Automation continuation — 2027-01-01

Live repository state was refreshed before this update.

- Branch inventory: 168 branches across two pages.
- Current comparison main SHA: `f6135b7a9becd6bacaa446766c7c6b65ad515824`.
- Exact-main Godot 4.7 push workflow: run [#52880507484](https://github.com/shimleabyte/hold-the-keep/actions/runs/52880507484), completed successfully.
- Current open PR search returned four open PRs: #213, #214, #150 and #152. #212 and #210 are not open; the existing checkpoint records their merged disposition.
- `worklist.md` still links to this authoritative checkpoint. Its older inventory text remains explicitly historical.

### A — additional behind-only batch (five)

Compared each branch against live `main`; all five are fully contained (zero unique commits):

| Branch | Ahead | Behind | Tip SHA | Push workflow lookup |
|---|---:|---:|---|---|
| `work/dev-b-faction-ai-components` | 0 | 561 | `e8a7dfa240a634947d884489e69271cfc6b8eacb` | No runs returned |
| `work/dev-c-autonomous-wave-diagnostic-integrated` | 0 | 452 | `6bce640a5708aa342bdf43d80f4924f47fdcbc6e` | Historical successful run #41944455077 |
| `work/dev-c-campaign-simulation` | 0 | 560 | `cec36b62ce376c96d88f665be2295d072e696227` | No runs returned |
| `work/dev-d-supply-network-decomposition` | 0 | 542 | `9615e818ace3f785e902fd44200a14736848e80c` | No runs returned |
| `work/dev-e-save-validator-mainline` | 0 | 522 | `b1b8cd952c99643aa22c31ae946c0300ad5fa5e4` | No runs returned |

The only returned workflow for these tips is completed historical run #41944455077; it is not active. None is a head of the four currently open PRs. This batch is ancestry-confirmed, not deletion-approved: the available branch search and workflow lookup do not establish absence of every possible external/live reference. No branch was deleted.

### C — PR #213 current reconciliation evidence

Live PR fetch still reports #213 open and draft, `mergeable=false`, head `c336f7923e9b522898bd778f311c0382bf68d4d2`, base `main` at stale recorded base SHA `d6a54036f7d7587c6e4cbd7188a620a6f9bc9d19`. The three recorded reviews are COMMENTED, not approvals. Review history confirms the shared damage-path conflict with #212 in `siege_engine_behavior.gd`, `building.gd`, and `tests/siege_engine_behavior.gd`; it specifies a single damage application and preservation of both fracture and debris assertions. No merge attempted. The PR remains retained pending deliberate reconciliation and exact-head Godot 4.7 plus rendered validation.

### D — baseline and blockers

The main SHA above has a successful exact-SHA Godot 4.7 workflow. The documentation update below will create a new main SHA; its exact-SHA CI must be checked separately. The connected GitHub tool inventory still exposes no genuine branch-delete operation and no branch-protection/ruleset write operation. No deletion was simulated with ref updates. Branch protection is not claimed enabled.

A–D remain incomplete: behind-only candidates still need exhaustive live-reference checks and genuine deletion capability; diverged branches still need complete dispositions; PR #213 remains unresolved; #214 awaits actual Acer Aspire One A0756 measurements; #150/#152 remain parked; main protection remains unavailable through the connected tools.


## Autonomous cleanup refresh — 2027-01-02 (live main and PR #213 reconciliation gate)

**Live main SHA:** `ce276926d2e30ca3c146a3f1a6851b251637928c`, refreshed from the live `refs/heads/main` endpoint. The branch record explicitly reports `protected: false`. Exact-main push workflow lookup returned Godot CI run [#53070341592](https://github.com/shimleabyte/hold-the-keep/actions/runs/53070341592), completed successfully on this exact SHA.

**Live branch inventory:** 168 refs across the two refreshed pages (100 + 68). This replaces the earlier 168-ref count as a current timestamped observation; it does not imply any branch was deleted.

### B/C — PR #213 refreshed comparison and patch review

Live PR #213 remains open and draft, with head `c336f7923e9b522898bd778f311c0382bf68d4d2`, 57 commits, 12 changed files, and `mergeable: false`. A fresh compare of current main `ce276926d2e30ca3c146a3f1a6851b251637928c` against that head returns **57 ahead / 98 behind**, status `diverged`, merge base `d6a54036f7d7587c6e4cbd7188a620a6f9bc9d19`.

The 12-file changed set is:
- `.github/workflows/fx-readability-qa.yml`
- `.github/workflows/godot-ci.yml`
- `scripts/behaviors/enemies/enemy_combat_lifecycle.gd`
- `scripts/behaviors/siege_engine_behavior.gd`
- `scripts/entities/building.gd`
- `scripts/entities/combat_visual_feedback.gd`
- `scripts/entities/fx_layer.gd`
- `tests/combat_visual_feedback.gd`
- `tests/fx_layer.gd`
- `tests/shot_fx_readability.gd`
- `tests/siege_engine_behavior.gd`
- `tools/run_tests.sh`

The exact PR patch was fetched and inspected. It adds deterministic isolated FX randomness, directional effects and structural debris, expands combat feedback and siege regressions, adds rendered FX QA, and changes the Godot CI matrix. The shared damage-path overlap documented in earlier reviews remains substantive: the branch changes the siege impact calls and `Building.take_damage()` while #212 introduced `take_damage_from()` and directional fracture behavior. The combined implementation must preserve one damage application, derive source direction in `take_damage_from()`, pass direction through the directional-debris overload, keep the fallback for other target types, and retain both visual regression assertions. No combined patch has been authored or validated against current main, so no merge is safe.

Three reviews remain COMMENTED, not approvals. Historical exact-head runs #44462439033 (Godot CI), #44462438998 (Campaign Simulation QA), #44462439056 (Pixel FX Readability QA), and #44462439075 (Building Visual QA) are successful on the PR head, but they do not validate the combined current-main integration. Disposition remains **retain / reconcile**, not integrate or delete-candidate.

### Current open PR and protection observations

The live open-PR collection still returns #214, #213, #152 and #150. #214 remains open and must stay draft until actual Acer Aspire One A0756 measurements are attached; its PR description explicitly says CI cannot establish target-device performance. #150 and #152 remain parked because Android is deferred. #212 and #210 remain closed/merged as already recorded.

Rulesets GET returned an empty array. Main branch metadata explicitly reports protection disabled. The connected GitHub tool inventory still exposes no genuine branch-delete action and no branch-protection/ruleset write operation; generic GitHub fetch is GET-only. No branch deletion, force-update, PR merge or PR closure was attempted.

`worklist.md` still points to `docs/REPOSITORY_CLEANUP_CHECKPOINT.md`.

**A–D remain incomplete.** The 43 behind-only candidate reconciliation is still not exhaustive and ancestry confirmation is not deletion approval; full live-reference verification and genuine deletion remain blocked. The complete diverged-branch audit remains outstanding. #213 remains unreconciled and unmergeable. #214 hardware evidence is absent. Android #150/#152 remain parked. Main protection remains disabled and cannot be written through the exposed tool surface. Stage E remains locked.
