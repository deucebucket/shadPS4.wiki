# shadPS4 Steam Deck development

Last updated: **2026-08-21**

This wiki is the evidence-first development log for the Steam Deck-focused `deucebucket/shadPS4` fork.

Every major result includes an **RR — Really Readable rundown** first, followed by the exact measurements, screenshots, hashes, and engineering links.

## Current status

**The copied-range barrier prototype proved a dramatic scope reduction but no repeatable foreground speedup.** Its barrier covered only 0.420–0.581% of the whole-buffer scope. The first pair was neutral, the apparent A2/C2 gain was invalidated by thermal/order and request-mix differences, and the cooled reverse pair measured candidate median FPS −0.108773% with p95 frame time +22.846051%. [Issue #71](https://github.com/deucebucket/shadPS4/issues/71) is closed not planned and draft [PR #72](https://github.com/deucebucket/shadPS4/pull/72) is closed unmerged. The game is still not playable.

![Rejected copied-range barrier candidate in cooled foreground gameplay](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-range-barrier-a3-hud.png)

The 1,322,900-byte cooled A3 HUD screenshot has SHA-256 `f72326ccaaeaf9c361303007259e8698aa2b0ddf4ad061acfec555f9364834a9`. It proves correct lighting, Delsin, the cannery, movement prompt, objective, and foreground reachability with the candidate active. It does not prove a speedup.

### RR — Really Readable rundown

- **What happened — Proven:** the candidate replaced each whole-buffer transfer-read barrier with one barrier around the smallest contiguous span actually copied. The scope fell below 0.6%, but the foreground benefit did not replicate.
- **What it means:** making the synchronization region much smaller is technically real, yet it is not a useful optimization for this scene by itself. The draft is rejected.
- **Why:** a **barrier** orders GPU memory access; its byte range can be narrowed without necessarily reducing the time the GPU must wait. The run order, thermals, and request mix made the middle pair incomparable, while the cooled reverse pair was slightly slower with worse tail frame time.
- **What the next test proves — Unknown:** a future experiment must target a different part of the readback wait rather than assuming the nominal barrier byte range is the dominant cost.

## Current safe source and runtime selection

### RR — Really Readable rundown

- **What happened — Proven:** accepted source/runtime remains merged [`66b91bb1f97a903987902b0a788f98830beb1c2c`](https://github.com/deucebucket/shadPS4/commit/66b91bb1f97a903987902b0a788f98830beb1c2c). Tested implementation `ebfd1be553df9f6a4cd93b9b297e161af1840360` and docs-only final `4f9c548b` remain only in closed draft PR #72 history.
- **What it means:** the range-barrier selector is absent and normal whole-buffer barrier behavior remains selected.
- **Why:** a smaller synchronization scope did not produce a repeatable foreground benefit, so it does not replace the accepted path.
- **What the next test proves — Unknown:** the next readback design must measure a different source of waiting and beat a cooled reverse-order control.

Issue #71 completion snapshot: `deck-runtime` and `sync-clean` were clean at `66b91bb1f97a903987902b0a788f98830beb1c2c`. Stable `deck-runtime` retained its 374,401,912-byte binary, SHA-256 `9cac47663e8d22958ed4afb72e096b922a5bd8cb0fbd5fb05355c31b11491d9e`; `sync-clean` remained detached at accepted source. The range-barrier selector file was absent, the topic was pruned locally and remotely, GPU state was `auto`, and no emulator remained running. Upstream remained fetch-only and untouched.

Main shortcut identity: `inFAMOUS Second Son (shadPS4 Deck)` → unsigned AppID `4064678006` / Steam launch ID `17457659104574046208`, executing `/home/deck/Projects/shadPS4-deck-runtime/deck_tools/run_second_son.sh` from its stable directory. The VDF backup is retained locally; no shortcut art or controller configuration required migration.

## Where to follow progress

- [Second Son Steam Deck Dev Log](Second-Son-Steam-Deck-Dev-Log) — chronological results, screenshots, benchmarks, rejected experiments, and next steps
- [Milestone issue #4](https://github.com/deucebucket/shadPS4/issues/4) — overall Deck acceptance criteria
- [Readback optimization issue #11](https://github.com/deucebucket/shadPS4/issues/11) — current performance bottleneck
- [Rejected deferred-completion issue #27](https://github.com/deucebucket/shadPS4/issues/27) — closed correctness failure with foreground proof
- [Rejected userfaultfd issue #28](https://github.com/deucebucket/shadPS4/issues/28) — existing optional backend missed read faults and regressed foreground speed
- [Completed timing split issue #29](https://github.com/deucebucket/shadPS4/issues/29) — identifies timeline waiting as the readback target
- [Merged timing counters PR #30](https://github.com/deucebucket/shadPS4/pull/30) — opt-in measurement, behavior-neutral by default
- [Completed queue-depth issue #31](https://github.com/deucebucket/shadPS4/issues/31) — measures overlapping readback demand before batching
- [Merged queue-depth counters PR #32](https://github.com/deucebucket/shadPS4/pull/32) — reviewed opt-in measurement; no behavior change
- [Rejected batch2 issue #33](https://github.com/deucebucket/shadPS4/issues/33) — closed not planned after negligible finish reduction
- [Closed-unmerged draft PR #34](https://github.com/deucebucket/shadPS4/pull/34) — source preserved for the negative experiment
- [Completed GPU-session issue #35](https://github.com/deucebucket/shadPS4/issues/35) — exact alternating A/B and restored-state proof
- [Merged GPU-session guard PR #36](https://github.com/deucebucket/shadPS4/pull/36) — supported Deck-only SteamOS Manager policy
- [Rejected CPU-governor issue #37](https://github.com/deucebucket/shadPS4/issues/37) — 9.97 versus 9.96 FPS; closed not planned with no source change
- [Completed sleep-queue contention issue #25](https://github.com/deucebucket/shadPS4/issues/25) — worker ownership and hot-bucket evidence captured
- [Closed-unmerged sleep-queue A/B PR #26](https://github.com/deucebucket/shadPS4/pull/26) — historical harness; sleeping variants rejected
- [Merged sleep-queue diagnostics PR #38](https://github.com/deucebucket/shadPS4/pull/38) — opt-in counters and automatic summary
- [Completed worker-placement issue #39](https://github.com/deucebucket/shadPS4/issues/39) / [merged PR #40](https://github.com/deucebucket/shadPS4/pull/40) — CPU-3 candidate rejected; safe default retained
- [Rejected 256 KiB readback issue #41](https://github.com/deucebucket/shadPS4/issues/41) — fewer copied bytes, more requests, slower foreground gameplay; closed not planned
- [Completed fault-site issue #42](https://github.com/deucebucket/shadPS4/issues/42) / [merged diagnostic PR #43](https://github.com/deucebucket/shadPS4/pull/43) — repeatable instruction-level readback targets with exact-merge foreground proof
- [Completed operand-context issue #44](https://github.com/deucebucket/shadPS4/issues/44) / [merged diagnostic PR #45](https://github.com/deucebucket/shadPS4/pull/45) — copy bounds and instruction-aware register meaning with foreground proof
- [Rejected site-window issue #46](https://github.com/deucebucket/shadPS4/issues/46) / [closed unmerged draft PR #47](https://github.com/deucebucket/shadPS4/pull/47) — finish time fell, but requests and bytes rose with no median performance gain
- [Completed 256 KiB site-window issue #48](https://github.com/deucebucket/shadPS4/issues/48) / [merged PR #49](https://github.com/deucebucket/shadPS4/pull/49) — repeatable stationary-scene frame-pacing improvement with exact-merge foreground proof
- [Completed main-shortcut integration issue #50](https://github.com/deucebucket/shadPS4/issues/50) — corrected Steam AppID, stable launcher target, and foreground main-library proof; host-only with no source PR
- [Rejected counters-off performance issue #51](https://github.com/deucebucket/shadPS4/issues/51) / [merged launcher PR #52](https://github.com/deucebucket/shadPS4/pull/52) — no speedup; retained validated profile resolution
- [Rejected second-site issue #53](https://github.com/deucebucket/shadPS4/issues/53) / [closed unmerged draft PR #54](https://github.com/deucebucket/shadPS4/pull/54) — correct multi-site mechanism, but no measurable benefit
- [Rejected scoped-barrier issue #55](https://github.com/deucebucket/shadPS4/issues/55) / [closed unmerged draft PR #56](https://github.com/deucebucket/shadPS4/pull/56) — 99.47% smaller scope, but no repeatable gameplay win
- [Completed write-discard coverage issue #57](https://github.com/deucebucket/shadPS4/issues/57) / [merged diagnostic PR #58](https://github.com/deucebucket/shadPS4/pull/58) — broad bypass rejected; disabled behavior-neutral probe retained
- [Completed upstream-sync issue #59](https://github.com/deucebucket/shadPS4/issues/59) / [merged PR #60](https://github.com/deucebucket/shadPS4/pull/60) — controller combo bounds fix included; fork is zero commits behind
- [Completed external-host-memory probe #61](https://github.com/deucebucket/shadPS4/issues/61) / [merged PR #62](https://github.com/deucebucket/shadPS4/pull/62) — coherence passed in isolation; runtime integration remains gated
- [Completed balanced external-host benchmark #63](https://github.com/deucebucket/shadPS4/issues/63) / [merged PR #64](https://github.com/deucebucket/shadPS4/pull/64) — synthetic gate passed; only an opt-in runtime prototype is cleared
- [Rejected selective host-visible runtime issue #65](https://github.com/deucebucket/shadPS4/issues/65) / [closed unmerged draft PR #66](https://github.com/deucebucket/shadPS4/pull/66) — correct foreground path, but 0.157% pacing noise and worse readback timing
- [Completed per-buffer readback counters #67](https://github.com/deucebucket/shadPS4/issues/67) / [merged PR #68](https://github.com/deucebucket/shadPS4/pull/68) — two 21 MiB buffers dominate bytes; finish timing remains associative
- [Rejected byte-dominant host-visible issue #69](https://github.com/deucebucket/shadPS4/issues/69) / [closed unmerged draft PR #70](https://github.com/deucebucket/shadPS4/pull/70) — copy work fell, but final-600 median FPS regressed 5.167774%
- [Rejected copied-range barrier issue #71](https://github.com/deucebucket/shadPS4/issues/71) / [closed unmerged draft PR #72](https://github.com/deucebucket/shadPS4/pull/72) — scope fell below 0.6%, but the cooled reverse pair rejected a speedup

## Snapshot

| Area | State | Evidence |
|---|---|---|
| Rendering | Normal Steam shortcut reaches the correctly lit cannery with Delsin and the objective visible | [Clean main-shortcut proof](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-main-shortcut-clean.png) |
| Performance | **Modest stationary-scene win; still not playable** | Two-pair average: median FPS +8.781%, median frame time −8.063% |
| GPU session policy | Merged: verified `high` during the dedicated run, exact initial value restored afterward | [Issue #35 final proof](https://github.com/deucebucket/shadPS4/issues/35#issuecomment-5373347883) |
| CPU governor | Keep `powersave`; `performance` changed median FPS by only +0.10% | [Issue #37 result](https://github.com/deucebucket/shadPS4/issues/37#issuecomment-5373429526) |
| Foreground launch | Steam Deck and Gamescope runtime detection merged | [PR #18](https://github.com/deucebucket/shadPS4/pull/18) |
| Memory safety | Buffer-cache LRU collection restored | [PR #6](https://github.com/deucebucket/shadPS4/pull/6) |
| Readback evidence | Instrumentation merged; smaller windows rejected | [PR #24](https://github.com/deucebucket/shadPS4/pull/24) |
| Deferred completion | Rejected: almost-black rendering, protection assertion, exit 133 | [Issue #27 result](https://github.com/deucebucket/shadPS4/issues/27#issuecomment-5372158023) |
| Linux `userfaultfd` | Rejected: no recorded read faults, degraded visuals, 2.86 vs 7.50 median FPS | [Issue #28](https://github.com/deucebucket/shadPS4/issues/28) |
| Finish breakdown | 97.92% GPU timeline wait / 2.07% submission across 63 intervals | [PR #30](https://github.com/deucebucket/shadPS4/pull/30) |
| Outstanding depth | 31.66% queued arrivals; average depth 1.713; maximum 6 | [PR #32](https://github.com/deucebucket/shadPS4/pull/32) |
| Bounded batch2 | Rejected: only 1 of 3,905 finishes eliminated (0.026%); 6.66 FPS | [Issue #33](https://github.com/deucebucket/shadPS4/issues/33) / [PR #34](https://github.com/deucebucket/shadPS4/pull/34) |
| Runtime sync | Merged with foreground descendant proof | [PR #23](https://github.com/deucebucket/shadPS4/pull/23) |
| Sleep-queue evidence | Merged opt-in diagnostics: 21.858% contention and 96.373% sampled hold time off CPU in the selected tail | [PR #38 review proof](https://github.com/deucebucket/shadPS4/pull/38#issuecomment-5374210075) |
| Worker placement | CPU-3 candidate rejected: off-CPU rate −64.8%, but median FPS −13.5% | [Issue #39](https://github.com/deucebucket/shadPS4/issues/39) / [PR #40 review](https://github.com/deucebucket/shadPS4/pull/40#issuecomment-5374344030) |
| 256 KiB readback window | Rejected: bytes −52.0%, request rate +45.6%, median FPS −13.2% | [Issue #41 result](https://github.com/deucebucket/shadPS4/issues/41#issuecomment-5374452625) |
| Fault-site diagnosis | Merged: two dominant write sites and one repeated read site; no readback behavior change | [PR #43 review](https://github.com/deucebucket/shadPS4/pull/43#issuecomment-5374656143) |
| Operand context | Merged: libc copy bounded to 176–1,584 bytes; eboot `vmovaps` proves register meaning is instruction-specific | [PR #45 review](https://github.com/deucebucket/shadPS4/pull/45#issuecomment-5374804498) |
| 64 KiB libc-site window | Rejected: finish −30.354%, but bytes +8.776%, request rate +44.611%, median FPS −0.100% | [Issue #46 result](https://github.com/deucebucket/shadPS4/issues/46#issuecomment-5375047532) / [PR #47 review](https://github.com/deucebucket/shadPS4/pull/47#issuecomment-5375049738) |
| 256 KiB libc-site window | Merged: both pairs improved settled median pacing; two-pair median FPS +8.781% | [Issue #48 result](https://github.com/deucebucket/shadPS4/issues/48#issuecomment-5375289102) / [PR #49](https://github.com/deucebucket/shadPS4/pull/49) |
| Main Steam shortcut | Corrected: AppID `4064678006`, launch ID `17457659104574046208`, stable wrapper target | [Issue #50 result](https://github.com/deucebucket/shadPS4/issues/50#issuecomment-5375409110) |
| Readback statistics profile | Launcher fix merged; counters-off performance promotion rejected after identical 8.594 median FPS | [Issue #51 result](https://github.com/deucebucket/shadPS4/issues/51#issuecomment-5375667626) / [PR #52](https://github.com/deucebucket/shadPS4/pull/52) |
| Second caller-specific window | Rejected: +0.027681% median FPS, −0.027699% frame time; finish cost +52.716159% | [Issue #53 result](https://github.com/deucebucket/shadPS4/issues/53#issuecomment-5376029891) / [closed draft PR #54](https://github.com/deucebucket/shadPS4/pull/54) |
| Exact-range readback barrier | Rejected: scope −99.472845%, but candidate finish +13.300994% and the FPS gain did not replicate | [PR #56 result](https://github.com/deucebucket/shadPS4/pull/56#issuecomment-5376228856) |
| Write-discard eligibility | Broad bypass rejected: only 6.477% premerge / 6.977% exact-merge dirty requests were full overwrites | [Issue #57](https://github.com/deucebucket/shadPS4/issues/57) / [PR #58](https://github.com/deucebucket/shadPS4/pull/58) |
| Upstream controller sync | Merged: `keys[3]` → `keys[2]` for a three-element combo array; 68 fork-only / 0 behind | [Issue #59](https://github.com/deucebucket/shadPS4/issues/59) / [PR #60](https://github.com/deucebucket/shadPS4/pull/60) |
| External host-memory import | Synthetic pass: 700/700 checks each direction; compatible type 5 is cached system memory, not device-local | [Issue #61](https://github.com/deucebucket/shadPS4/issues/61) / [PR #62](https://github.com/deucebucket/shadPS4/pull/62) |
| Balanced external-host benchmark | Direct path reduced cross-run median submit-to-fence time at all three sizes; no median GPU-fill regression | [Issue #63](https://github.com/deucebucket/shadPS4/issues/63) / [PR #64](https://github.com/deucebucket/shadPS4/pull/64) |
| Selective host-visible runtime | Rejected: one buffer covered 0.514% of candidate bytes; FPS +0.157% noise, finish +2.868% worse | [Issue #65](https://github.com/deucebucket/shadPS4/issues/65) / [PR #66](https://github.com/deucebucket/shadPS4/pull/66) |
| Per-buffer readback contributions | Merged: two 21 MiB buffers account for 96.022646% of tail-eight bytes; zero table drops | [Issue #67 result](https://github.com/deucebucket/shadPS4/issues/67#issuecomment-5377055153) / [PR #68](https://github.com/deucebucket/shadPS4/pull/68) |
| Byte-dominant host-visible runtime | Rejected: bytes −28.745901% and copies −62.643272%, but median FPS −5.167774% and frame time +4.914525% | [Issue #69](https://github.com/deucebucket/shadPS4/issues/69) / [PR #70](https://github.com/deucebucket/shadPS4/pull/70) |
| Copied-range readback barrier | Rejected: 0.420–0.581% scope, but cooled reverse median FPS −0.108773% and p95 frame time +22.846051% | [Issue #71](https://github.com/deucebucket/shadPS4/issues/71) / [PR #72](https://github.com/deucebucket/shadPS4/pull/72) |

## Next gates

1. Keep `ENABLE_USERFAULTFD=OFF`, synchronous readback completion, the 512 KiB window, the original spin lock, sleep-queue statistics disabled at rest, the CPU `powersave` governor, and the dedicated GPU `high` profile selected; require verified GPU restoration and do not add a CPU-governor override.
2. Before another batch design, instrument whether two overlapping requests retain separate dirty downloads after preparation; simple queue-level batch2 is rejected.
3. Keep worker mask `0,1,6,7`. Do not select the rejected CPU-3 mask; any successor must reduce waiting **and** match or improve the foreground control.
4. Keep the **global** readback window at 512 KiB. Do not continue the global-window tests downward to 128/64 KiB without a new mechanism; global 256 KiB regressed and the earlier global 4 KiB test caused a request storm. The selected 256 KiB **exact-site** override is a separate path.
5. Keep the selected `0x809b1dfe:256` profile and validate it in moving-camera, traversal, combat, and longer-session coverage. Retain the exact 512 KiB control and revert the selector if correctness or pacing regresses.
6. Keep the main shortcut name, executable, and start directory stable. If the name or executable changes, recompute and re-verify the AppID; do not mistake frontend identity work for an emulator speedup.
7. Keep `readback-stats.txt=1` for development evidence. The validated off switch remains available, but do not call it a performance profile without a new comparable A/B that improves more than noise.
8. Do not restore the rejected `0xb49827:256` second-site rule. Any multi-site successor needs a causal target and repeatable foreground benefit before code retention.
9. Keep the scoped-barrier selector at `0`. Before revisiting, instrument why finish/wait cost remains after scope reduction and require both candidate runs to beat the matched controls.
10. Keep the write-discard probe `off` during normal play. Do not implement a broad bypass: more than 93% of dirty requests still needed old GPU data. A future candidate must first prove a narrowly identifiable class of complete overwrites.
11. Keep upstream fetch-only and integrate reviewed changes through the owned fork. The current source graph is zero commits behind; do not mistake source synchronization or a smoke-run median for a performance improvement.
12. Keep the host-visible selector file absent. Do not promote the rejected `0x26cf58000` lineage candidate despite its copy-work reduction. A successor must first isolate remaining wait/queue cost under a matched request mix, then reproduce a foreground FPS/frame-time benefit before profile or code retention.
13. Keep the copied-range barrier selector file absent. Do not interpret the 0.420–0.581% byte scope as elapsed-time savings. A successor must target a different measured component of the readback wait and pass cooled reverse-order foreground controls.

The dev log is updated after material foreground tests, benchmark decisions, and merged changes. Regressions are recorded as evidence instead of being hidden.

### RR — Really Readable rundown

- **What happened — Proven:** the copied-range barrier reduced nominal synchronization scope by more than 99%, but the only cooled reverse-order pair was slightly slower and had 22.846051% worse p95 frame time.
- **What it means:** the draft is rejected, its selector is absent, and stable source/runtime remain selected. Approximately 7–8 FPS in the controlled windows is not playable.
- **Why:** barrier byte coverage and barrier wait duration are not interchangeable. The GPU may still wait for the same dependency even when the ordered range is smaller.
- **What the next test proves — Unknown:** the next bounded experiment must address another measured contributor to `Finish`/wait time and reproduce a win against a cooled control.
