# shadPS4 Steam Deck development

Last updated: **2026-08-21**

This wiki is the evidence-first development log for the Steam Deck-focused `deucebucket/shadPS4` fork.

Every major result includes an **RR — Really Readable rundown** first, followed by the exact measurements, screenshots, hashes, and engineering links.

## Current status

**Command-envelope timestamps now show where most measured GPU time sits.** In the exact merged tail, 3,248.368 ms occurred before the readback barrier/copy, while the copy span was 34.593 ms. The full 3,285.313 ms GPU envelope covered 87.696% of the 3,746.271 ms current-buffer host wait. [Issue #77](https://github.com/deucebucket/shadPS4/issues/77) is closed completed and [PR #78](https://github.com/deucebucket/shadPS4/pull/78) is merged at `5768b748`. This is a diagnostic milestone—not an FPS gain—and the game is still not playable.

![Exact merged command-envelope foreground proof with HUD](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-command-envelope-merged-hud.png)

The 1,464,247-byte screenshot has SHA-256 `90cc1a5b0d3b8b2941cb442f6b658834d696e7acf66185989428972de44ec9e2`. It proves the exact merged binary rendered Delsin, the lit cannery, objective, and controller prompt in foreground Gamescope. Its visible **7 FPS** is also an honest reminder that correctness is not playability.

### RR — Really Readable rundown

- **What happened — Proven:** an opt-in **command envelope** measured GPU time from the start of the exact submitted command buffer through the readback copy. Feature and merged tails produced 677 and 672 valid samples, with zero query failures or slot exhaustions.
- **What it means:** about 98.9% of the measured GPU envelope occurred before the readback copy. Earlier recorded GPU commands—not the copy itself—dominate this measured GPU interval.
- **Why:** a command buffer is a batch. The readback copy sits near its end, after substantial GPU work that was already recorded into the same batch.
- **What the next test proves — Unknown:** the 460.958 ms difference between the exact merged GPU envelope and host wait still needs separation into driver/timeline handling and host schedule/sleep/wake time.

## Current safe source and runtime selection

### RR — Really Readable rundown

- **What happened — Proven:** accepted source/runtime is merged [`5768b748c4d1b3c160fe2a700a5578da8291a515`](https://github.com/deucebucket/shadPS4/commit/5768b748c4d1b3c160fe2a700a5578da8291a515). The exact merged binary is 374,533,320 bytes, SHA-256 `1942205f7d3e91a9b4296991580ebf29e20598c4b96f198b07d579446f5921c0`.
- **What it means:** command-envelope collection is available for controlled development runs but remains opt-in. When disabled, no envelope query pool or timestamp commands exist.
- **Why:** the fixed 64×3 slot design associates each marked sample with its exact timeline tick and will not reuse a marked slot before its result is consumed. Enabling it adds no submit or wait.
- **What the next test proves — Unknown:** a separate behavior-neutral diagnostic must explain the CPU-versus-GPU gap without changing the accepted normal path.

Issue #77 completion snapshot: [PR #78](https://github.com/deucebucket/shadPS4/pull/78) is merged, issue #77 is closed completed, and the topic is pruned locally and remotely. Exact merged run `20260821-232539-fork` used the accepted delayed command feed, registered controller/motion/audio, dumped cache, and exited `0` through supported IPC `STOP`. The phase diagnostic resolves to default `0`, its selector file is absent, GPU state is `auto`, no emulator remains, and source worktrees are clean/synchronized. Upstream remained fetch-only and untouched.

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
- [Completed readback-phase timing issue #73](https://github.com/deucebucket/shadPS4/issues/73) / [merged PR #74](https://github.com/deucebucket/shadPS4/pull/74) — separates prior backlog from current-command-buffer waiting; diagnostic only
- [Completed readback GPU-timestamp issue #75](https://github.com/deucebucket/shadPS4/issues/75) / [merged PR #76](https://github.com/deucebucket/shadPS4/pull/76) — barrier-through-copy GPU span is only about 0.9–1.1% of current-buffer host wait; diagnostic only
- [Completed command-envelope issue #77](https://github.com/deucebucket/shadPS4/issues/77) / [merged PR #78](https://github.com/deucebucket/shadPS4/pull/78) — earlier recorded commands occupy about 98.9% of the measured GPU envelope; diagnostic only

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
| Readback phase timing | Merged diagnostic: prior backlog 38.284%, current command buffer 59.703% in exact merged tail; no FPS claim | [Issue #73](https://github.com/deucebucket/shadPS4/issues/73) / [PR #74](https://github.com/deucebucket/shadPS4/pull/74) |
| Readback GPU timestamps | Merged diagnostic: exact merged barrier-through-copy GPU span 34.587 ms versus 3,649.430 ms current-buffer wait (0.948%); no FPS claim | [Issue #75](https://github.com/deucebucket/shadPS4/issues/75) / [PR #76](https://github.com/deucebucket/shadPS4/pull/76) |
| Readback command envelope | Merged diagnostic: 3,248.368 ms before readback, 34.593 ms copy, 3,285.313 ms full envelope / 87.696% of host wait; no FPS claim | [Issue #77](https://github.com/deucebucket/shadPS4/issues/77) / [PR #78](https://github.com/deucebucket/shadPS4/pull/78) |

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
14. Keep phase timing off for normal play. Add behavior-neutral counters that decompose work already recorded into the current command buffer; do not label its 59.703% share as pure readback-copy cost.
15. Keep GPU timestamps off for normal play. The measured barrier-and-copy span is only about 0.9–1.1% of current-buffer wait; next separate earlier recorded GPU commands from host wait/wake overhead rather than optimizing the copy in isolation.
16. Keep command-envelope timestamps off for normal play. Measure the remaining CPU-versus-GPU gap without adding a new submit or wait; separate driver/timeline handling from host scheduling and wake latency.

The dev log is updated after material foreground tests, benchmark decisions, and merged changes. Regressions are recorded as evidence instead of being hidden.

### RR — Really Readable rundown

- **What happened — Proven:** merged command-envelope timing measured 3,248.368 ms before readback and 34.593 ms in the barrier/copy, covering 87.696% of the exact merged host wait.
- **What it means:** earlier recorded GPU commands dominate the measured envelope, but the diagnostic does not speed up the emulator. The exact merged HUD shows 7 FPS, which is not playable.
- **Why:** the GPU envelope ends before the CPU wait returns. The remaining 460.958 ms can include driver/timeline work and host scheduling or wake latency, but this run cannot divide those causes.
- **What the next test proves — Unknown:** behavior-neutral host/timeline timing can explain the gap while preserving the accepted command schedule.
