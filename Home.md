# shadPS4 inFAMOUS Second Son development

Last updated: **2026-08-24, 8:51 PM CDT**

This wiki is the evidence-first development log for the `deucebucket/shadPS4` fork on the Steam
Deck and the current Bazzite desktop target. The desktop target is a Ryzen 7 5800XT, RTX 3090 with
24 GB VRAM, and 63 GB RAM. The active integration branch is `second-son/perfect-bazzite`.

Every major result includes an **RR — Really Readable rundown** first, followed by the exact measurements, screenshots, hashes, and engineering links.

## Current Bazzite milestone — 2026-08-24

### RR — Really Readable rundown

- **What happened — Proven:** merged [PR #133](https://github.com/deucebucket/shadPS4/pull/133)
  adds a negotiated compressed-1D Vulkan fallback and reached a fully rendered 1920×1080 Second
  Son scene on the RTX 3090. [PR #134](https://github.com/deucebucket/shadPS4/pull/134) makes the
  title's stale pipeline cache regenerate safely; a warm run then preloaded 636 pipelines and
  compiled zero graphics, compute, or guest shaders during the measured gameplay phase. [PR
  #135](https://github.com/deucebucket/shadPS4/pull/135) adds phase-aware MangoHud summaries so
  startup is not mistaken for gameplay. Reviewed [PR
  #138](https://github.com/deucebucket/shadPS4/pull/138) then merged the 128-operation budget as a
  CUSA00223-only setting at integration commit `8086ffb4`. Draft [PR
  #139](https://github.com/deucebucket/shadPS4/pull/139) now also removes filtered logging work from
  the GPU hot path, fixes [issue #142](https://github.com/deucebucket/shadPS4/issues/142) with a
  hash-sealed 633-pipeline project cache, and fixes [issue
  #143](https://github.com/deucebucket/shadPS4/issues/143) with an exact-generation cache for
  repeated no-op partial-image read transitions. Commit
  [`1973a2ee`](https://github.com/deucebucket/shadPS4/commit/1973a2eed62c5d9c99ba847bb04538103ce1c228)
  now addresses [issue #144](https://github.com/deucebucket/shadPS4/issues/144) by reusing an
  already-current persistent buffer instead of repeatedly copying the same small clean read under
  the guest-VMA lock. Its four-run bracket improved 24.3972 to 27.1262 guest FPS (+11.19%).
  Commit [`a8f6e90d`](https://github.com/deucebucket/shadPS4/commit/a8f6e90dc3cb8b706a4368be818764b564ed0d32)
  addresses [issue #147](https://github.com/deucebucket/shadPS4/issues/147) by persisting the ten
  repeat host tiling shaders. A matched warm launch loaded all ten with zero glslang calls while
  retaining 676 preloaded guest pipelines and clean shutdown. Commit
  [`17859ca0`](https://github.com/deucebucket/shadPS4/commit/17859ca0) addresses [issue
  #148](https://github.com/deucebucket/shadPS4/issues/148) with an atomic reader fast path for the
  memory-manager VMA lock. Exact warmed sampling reduced GpuComm `pthread_mutex_unlock` residency
  from 17.00% to 1.57%, a 90.8% normalized reduction. Commit
  [`6c8cdfcf`](https://github.com/deucebucket/shadPS4/commit/6c8cdfcf) addresses [issue
  #149](https://github.com/deucebucket/shadPS4/issues/149) by making same-tick stream-buffer commits
  extend the last valid watch instead of reading the next free slot. The correction matches the
  cursor/wait invariant also present on current upstream `main`. Commit
  [`0155d645`](https://github.com/deucebucket/shadPS4/commit/0155d645) then addresses [issue
  #150](https://github.com/deucebucket/shadPS4/issues/150) by recording each stream buffer's final
  bound once at the exact Vulkan submission tick instead of reading the scheduler timeline and
  touching the watch vector on every commit. Commit
  [`fbc64ee1`](https://github.com/deucebucket/shadPS4/commit/fbc64ee1) follows through on [issue
  #151](https://github.com/deucebucket/shadPS4/issues/151) by removing the duplicate pending-bound
  store and avoiding repeated writes to an already-set pending flag. Its alternating bracket
  measured +1.68% post-load FPS and -1.60% post-load mean frame time without lowering quality.
  Commit [`e54a96d9`](https://github.com/deucebucket/shadPS4/commit/e54a96d9) then addresses [issue
  #152](https://github.com/deucebucket/shadPS4/issues/152) by committing lowered compute
  shared-memory Stream reservations before descriptor binding, fixing an omission also present on
  current upstream `main`. Commit [`e7c03042`](https://github.com/deucebucket/shadPS4/commit/e7c03042)
  addresses [issue #153](https://github.com/deucebucket/shadPS4/issues/153) by moving unchanged
  stream-bound detection completely to submission. The old per-commit leaf fell from 219/1,362
  GpuComm samples (16.08%) to zero while the local Linux gates remained green.
- **What it means:** the desktop path is visually correct in the captured intro/crash-site scene, has a reusable
  same-binary warm cache, applies the measured readback improvement through the normal title
  profile, and now holds about 27 guest FPS in the unattended crash-site scene. This is a meaningful
  platform milestone, not a claim about city performance or that the game is flawless.
- **Why:** repeated texture bindings were walking up to 12,288 per-subresource state entries only
  to prove an identical read transition needed no barrier. An exact generation seal now skips that
  work while retaining writes and every invalidated synchronization path. Repeated small clean
  reads were then recopying data despite an identical current persistent buffer; the guarded reuse
  removes that copy without weakening dirty or write paths. Read-only fallback copies were also
  paying for a host mutex and condition-variable protocol on every VMA reader entry and exit; the
  new atomic fast path retains exclusion and reader-first behavior without that uncontended churn.
- **What happens next — Unknown:** the game has not reached the city in this evidence set. City
  traversal, crowds, combat, smoke/particles, rapid camera movement, long-session, input/QTE,
  audio, and clean exit remain. The cursor-correction bracket measured 27.810 versus 28.395 tail guest FPS and does
  not support a performance claim. High-frequency scheduler-tick reads, resource binding, driver work, and genuinely GPU-dirty
  synchronization are the next attribution gates. A matched desktop A/B has now also rejected the optional Linux
  `userfaultfd` backend: it froze before guest buffer registration while the safe control reached
  frames and exited 0. A follow-up default-off CPU-hot-page prototype was also rejected after its
  threshold-4 leg stopped guest flips for 14 consecutive intervals. A clean Release/O3 plus Zen 3
  tuning bracket measured only +0.6248%; a verified final-flag Zen 3 build then measured −0.4792%.
  Both compiler candidates are rejected and the accepted Steam binary remains selected. The
  observed scene is limited by nearly saturated `Game:Main` and `shadPS4:GpuComm` threads, not by
  the RTX 3090's VRAM. 120 FPS and 8K remain aspirational stress targets, not measured gameplay
  claims.

![Exact final partial-image transition cache proof at 24 FPS](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260824-image-transition-cache-proof.png)

![Bazzite compressed-1D render proof](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260824-bazzite-compressed-1d-proof.png)

This 4,969,832-byte 1920×1080 screenshot has SHA-256
`ca036fc547f15d8bb60dec8083bb117cebb1500424bc04267d79afa0624f85a9`. It proves the PR #133
rendering fallback in the shown crash-site scene. It is **not** visual proof for the later
readback-budget candidate.

| Final matched warm run | Budget 0 control | Title-profile budget 128 | Change |
|---|---:|---:|---:|
| Post-load mean FPS | 13.02 | 17.59 | +35.1% |
| Tail mean FPS | 12.58 | 16.32 | +29.7% |
| Post-load mean frame time | 87.61 ms | 62.32 ms | −28.9% |

The final 75-second pair used the same complete executable, loaded save, isolated profile, and warm
638-pipeline state; both runs compiled zero shaders or pipelines and left the live Steam profile
unchanged. The title log proves Precise readbacks and the per-game value 128 were active. The lower
absolute FPS reflects a heavier save location, so only the matched delta is compared. [Issue
#136](https://github.com/deucebucket/shadPS4/issues/136) retains the remaining interactive gates.

### Current limits and open work

- **Proven:** the current line passes 78 settings tests, 143 `deck_tools` tests, 2 focused
  image-transition-cache tests, 5 focused atomic-lock tests, and 5 focused stream-watch tests locally
  on Linux. The exact logging-fix binary reduced filtered
  thread-name calls by 99.48%; the project-local cache preloads 633 pipelines with zero guest
  compilation; exact-final GpuComm sampling reduced `Image::GetBarriers` from 7/80 to 1/80; and
  issue #144 reduces mutex-unlock top-PC residency from 20/80 to 13/80 while raising the measured
  scene to 27.1262 guest FPS. Issue #148 then reduces exact warmed GpuComm
  `pthread_mutex_unlock` residency from 17.00% to 1.57%. Its alternating bracket improved
  post-load guest FPS by 1.24%, while the settled tail remained neutral.
- **Proven:** issue #149 corrects an upstream stream-watch cursor off-by-one and passes every local
  correctness/build gate. Its concentrated profiler leaf shifted to the adjacent scheduler-tick
  load, and its bracket measured +0.39% post-load but -2.06% tail FPS. It is retained as a bounded
  correctness fix with no performance claim.
- **Proven:** issue #150 removes that per-commit scheduler-tick read and vector access. The exact
  commit binary passed 9/9 focused lock/watch tests, 142/142 Deck tests, the portable Linux build,
  and an isolated title run with 696 preloaded pipelines, zero compilation/regeneration, exit 0,
  and an unchanged live profile. Its bracket measured +0.82% post-load FPS, +0.43% tail FPS, and
  -0.49% tail mean frame time with neutral p95. It is retained as a CPU-efficiency change, not a
  material FPS claim.
- **Proven:** issue #151 removes the duplicate pending upper-bound store and repeated pending-flag
  write. The focused 9/9 and Deck 142/142 suites pass, and all four warmed bracket legs preloaded
  696 pipelines with zero compilation/regeneration and clean exit. Candidate/control averages
  measured +1.68% post-load FPS, -1.60% post-load mean frame time, and +0.43% tail FPS. Hardware
  sampling did not improve, so this remains a small CPU-efficiency cleanup rather than a material
  profiler or throughput claim.
- **Proven:** issue #152 restores the missing `Commit()` after the lowered compute shared-memory
  fallback maps and zeroes a Stream reservation. Its focused test passes 1/1, the Deck suite passes
  143/143, the optimized Linux build passes, and the exact binary smoke preloaded 615 pipelines
  with zero compiles/regenerations and clean exit. A temporary first-hit probe observed zero fallback
  binds in this loaded scene, so no Second Son visual or performance effect is claimed.
- **Proven:** issue #153 moves the remaining unchanged-bound check from every stream-buffer commit
  to submission. Its exact committed binary passes 5/5 focused stream tests and 143/143 Deck tests,
  preloads 633 pipelines with zero compiles/regenerations, exits 0, and leaves the live profile
  unchanged. Hardware sampling removes the old 16.08% GpuComm leaf completely; the warm intro
  bracket moves +1.72% with neutral median/p95, so only a bounded CPU-efficiency claim is retained.
- **Unknown:** all current Bazzite performance captures are from the intro/crash-site workload.
  Performance in the city, crowds, combat, smoke/particles, and rapid camera movement is unproven
  and may shift from CPU-command limits toward driver or GPU limits.
- **Proven:** the Release/O3 tuning candidate averaged 27.050733 guest FPS versus 26.882767 for its
  controls (+0.6248%), while a verified final-flag Zen 3 build averaged 26.534533 versus 26.662300
  (−0.4792%). Neither was deployed; [issue
  #146](https://github.com/deucebucket/shadPS4/issues/146) is closed not planned. A ten-second CPU
  census measured `Game:Main` and `shadPS4:GpuComm` near one saturated core each; the naive ptrace
  Game-thread sample is rejected because it disturbed SIGSEGV tracking.
- **Proven:** the existing optional Linux `userfaultfd` backend is rejected on Bazzite as well as
  Steam Deck. The desktop candidate preloaded all 633 pipelines but produced zero guest cadence
  samples and timed out with status 124; its matched signal-tracking control registered 1920×1080
  buffers, produced 13 cadence samples, and exited 0. `ENABLE_USERFAULTFD` remains off.
- **Proven:** [issue #145](https://github.com/deucebucket/shadPS4/issues/145) tested retaining
  repeatedly CPU-written pages as writable and always-dirty during GPU-read-only use. The same
  binary's threshold-0 control averaged 26.388133 guest FPS over the final 15 intervals; threshold
  4 then produced 14 consecutive 0-FPS intervals. The prototype was removed without commit.
- **Proven:** the synthetic spray/swipe controller helpers are retained. Broader touchpad and QTE
  coverage still needs explicit user-path validation.
- **Proven:** guarded XPPS probing, extraction, classification, DDS export, round-trip checks, and
  receipt-gated overlay tooling exist. A meaningful replacement texture has not yet been visually
  activated in gameplay.
- **Unknown:** the owned local dump is v1.00. The behavior and performance of an owned v1.05+
  update remain untested; [issue #112](https://github.com/deucebucket/shadPS4/issues/112) tracks it.
- **Unknown:** motion-blur and sharpness changes still require controlled visual A/B; [issue
  #113](https://github.com/deucebucket/shadPS4/issues/113) tracks that lane.
- **Active:** [issue #108](https://github.com/deucebucket/shadPS4/issues/108) remains the umbrella
  performance investigation. The goal remains exceptional Bazzite performance, fidelity, input
  completeness, and safe modding—not merely reaching gameplay.

Full measurements and decision history are in the [Second Son Dev
Log](Second-Son-Steam-Deck-Dev-Log#cpu-hot-write-page-retention-rejected--issue-145--2026-08-24-335-pm-cdt).

## Historical Steam Deck status

**A bounded 256-operation early-submit profile now works with phase timing off.** Two corrected phase-off pairs improved settled median FPS by 16.676680% and 17.006888%; the two-run average rose from 8.569275 to 10.012475 FPS. [Issue #81](https://github.com/deucebucket/shadPS4/issues/81) is closed completed and corrective [PR #82](https://github.com/deucebucket/shadPS4/pull/82) is merged at `71cac551`. This is a repeatable stationary-cannery improvement around 10 FPS—not 30 FPS, whole-game proof, or fully playable performance.

![Exact merged independent budget256 foreground proof](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-independent-budget-merged-profile.png)

The 1,318,934-byte screenshot has SHA-256 `2f351c4cf5ece98713f5d20dc8958dc8613d866e37d9b5a596a67f210234274f`. It proves the exact merged binary and normal profile file reached correctly lit cannery gameplay with Delsin, objective, controller prompt, and a visible 10 FPS overlay.

[Issue #87](https://github.com/deucebucket/shadPS4/issues/87) and merged [PR #88](https://github.com/deucebucket/shadPS4/pull/88) completed that sleep-queue-only test. Threshold 4096 reduced measured spin work by 83.369274% and 87.516255% in the two clean comparisons and lowered median CPU load, but median FPS changed only +0.066990% and +0.053432%. The mechanism is accepted off by default; there is no FPS, playability, or battery-life win.

### RR — Really Readable rundown

- **What happened — Proven:** the runtime now submits a Vulkan command buffer after every 256 successfully emitted guest draw/dispatch operations, without waiting. The usual precise-readback finish, copy, writeback, and dirty tracking remain intact.
- **What it means:** readback no longer inherits one very large batch of earlier GPU work. With diagnostics disabled, two matched pairs repeated a roughly 16.8% settled median-FPS improvement.
- **Why:** an **early submit** hands accumulated GPU work to the driver sooner but does not block the CPU. The later readback waits on smaller submitted chunks instead of first carrying the whole backlog in its current command buffer.
- **What the next test proves — Unknown:** a separate multi-scene A/B must show a user-visible performance or battery benefit before any nonzero yield threshold is promoted; broader gameplay must still show whether the current early-submit profile generalizes.

### Build-integrity correction — 2026-08-23, 3:20 AM CDT

- **What happened — Proven:** three recent ~2 FPS binaries had empty C and C++ `RelWithDebInfo` optimization flags. Their source-regression verdicts were invalid and have been corrected on issues #89/#91/#93 and PRs #90/#92/#94; PR #94 closed without merge.
- **What it means:** those runs proved malformed builds were slow, not that the tested upstream source was slow. Closed [issue #95](https://github.com/deucebucket/shadPS4/issues/95) and merged [PR #96](https://github.com/deucebucket/shadPS4/pull/96) add a permanent build guard that requires exact `-O2 -g -DNDEBUG` flags before compilation.
- **Why:** the normal command repaired the existing cache, and exact source `838714e7` produced a 373,149,056-byte binary with SHA-256 `60ebcb95…`. Foreground proof restored settled median pacing from 1.999 to 10.000 FPS with correct rendering, controller slot 0, 48 kHz stereo audio, screenshots, and a separate exit-0 confirmation.
- **What happens next — Unknown:** this restores trustworthy builds but does not make Second Son real-time. PR #96 is merged, issue #95 is closed completed, its topic is pruned, and shad performance work is now parked; the stationary cannery scene is still around 10 FPS.

![Corrected optimized build in foreground gameplay](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260823-relwithdebinfo-hud.png)

The full proof, comparison, negative teardown result, and artifacts are in the [2026-08-23 build-integrity devlog entry](Second-Son-Steam-Deck-Dev-Log#empty-optimization-flags-invalidated-three-source-verdicts--issue-95--pr-96--2026-08-23-320-am-cdt).

## Current safe source and runtime selection

### RR — Really Readable rundown

- **What happened — Proven:** accepted source is merged [`3f2ae03d553cbda2336d9e720fdda5fc19c9c31f`](https://github.com/deucebucket/shadPS4/commit/3f2ae03d553cbda2336d9e720fdda5fc19c9c31f). PR #96 changes build tooling, tests, and documentation only, so the selected runtime binary remains the preserved 374,620,432-byte `4bea1e30` build with SHA-256 `6d926c3354bb997c65a4e9e95c1e539f091585984b7a3ecba5571967ea26a9f9`.
- **What it means:** the stable profile keeps `budget256`, phase timing `0`, spin-lock statistics default `0`, and sleep-queue yield threshold default `0`. The merged selector changes nothing unless explicitly enabled.
- **Why:** PR #86 attributed the spin storm to the sleep queue; PR #88 retained a narrowly scoped selector and yield counter after foreground testing showed large spin-work reduction without an FPS regression.
- **What the next test proves — Unknown:** a separate multi-scene A/B must show a practical speed or battery advantage before threshold 4096 can be considered for promotion.

Issue #81 completion snapshot: issues #79/#81 are closed completed; PRs #80/#82 are merged; both topics are pruned. Exact merged run `20260822-004117-fork` resolved normal-profile budget `256` with phase timing `0`, recorded 3,126 early submits and exactly 800,256 operations, registered controller/audio, dumped cache, exited `0`, and restored GPU `high` to `auto`. Stable source worktrees are clean/synchronized. Upstream remained fetch-only and untouched.

Issue #85 completion snapshot: exact feature source `808a91f6` passed selector-off/on foreground tests; merged source is `a10baafb`; the stable spin-lock statistics profile remains missing/default `0`. The feature topic was pruned after merge.

Issue #87 completion snapshot: exact feature binary `3c492639…` passed four valid foreground cannery runs; exact merged stable source/binary `4bea1e30` / `6d926c33…` passed a separate foreground smoke. Both statistics and yield-threshold files remain missing/default `0`; the topic was pruned.

Issue #95 completion snapshot — 2026-08-23, 3:35 AM CDT: PR #96 merged at `3f2ae03d`; issue #95 closed completed; the topic branch was deleted locally and remotely. The main source worktree is clean/synchronized at the merge while its known-good runtime binary remains byte-identical. The diagnostic binary was restored to SHA-256 `804e7ccd…`; GPU policy is `auto`; no emulator process remains.

Main shortcut identity: `inFAMOUS Second Son (shadPS4 Deck)` → unsigned AppID `4064678006` / Steam launch ID `17457659104574046208`, executing `/home/deck/Projects/shadPS4-deck-runtime/deck_tools/run_second_son.sh` from its stable directory. The VDF backup is retained locally; no shortcut art or controller configuration required migration.

## Where to follow progress

- [Current Bazzite handoff](https://github.com/deucebucket/shadPS4/blob/perf/second-son-fidelity-refresh/deck_tools/SECOND_SON_HANDOFF.md) — exact branch, proof boundaries, deployment gap, and resume order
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
- [Completed bounded early-submit issue #79](https://github.com/deucebucket/shadPS4/issues/79) / [merged PR #80](https://github.com/deucebucket/shadPS4/pull/80) — diagnostic-on A/B remains valid; initial normal-profile selection claim corrected by #81/#82
- [Completed independent-budget issue #81](https://github.com/deucebucket/shadPS4/issues/81) / [merged corrective PR #82](https://github.com/deucebucket/shadPS4/pull/82) — phase-off C-A-A-C repeated about +16.8% settled median FPS; `budget256` now selected safely
- [Closed early-submit calibration #83](https://github.com/deucebucket/shadPS4/issues/83) — 128 and 512 operations were both slightly worse than 256; no source change or PR
- [Completed post-readback profile #84](https://github.com/deucebucket/shadPS4/issues/84) — spin-lock symbol is hot, but its owning lock class remains unknown; diagnostic only
- [Completed spin-lock attribution #85](https://github.com/deucebucket/shadPS4/issues/85) / [merged PR #86](https://github.com/deucebucket/shadPS4/pull/86) — contention attributed to sleep queue; off-default diagnostic, no speedup claim
- [Completed bounded-yield issue #87](https://github.com/deucebucket/shadPS4/issues/87) / [merged PR #88](https://github.com/deucebucket/shadPS4/pull/88) — large spin/CPU reduction, no FPS or battery win; stable threshold remains `0`
- [Completed build-cache issue #95](https://github.com/deucebucket/shadPS4/issues/95) / [merged PR #96](https://github.com/deucebucket/shadPS4/pull/96) — exact optimization flags enforced and foreground-proven; invalid #89–#94 source verdicts corrected

## Snapshot

| Area | State | Evidence |
|---|---|---|
| Rendering | Normal Steam shortcut reaches the correctly lit cannery with Delsin and the objective visible | [Clean main-shortcut proof](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-main-shortcut-clean.png) |
| Performance | **Stationary-scene improvement; still not playable** | Corrected phase-off two-pair average: median FPS +16.841565%, median frame time −14.414302%; around 10 FPS |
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
| Deck build integrity | Three empty-flags source comparisons invalidated; exact `-O2 -g -DNDEBUG` contract now tested and foreground-proven | [Issue #95](https://github.com/deucebucket/shadPS4/issues/95) / [PR #96](https://github.com/deucebucket/shadPS4/pull/96) |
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
| Bounded early submits | PR #80 diagnostic-on A/B valid; profile-selection conclusion superseded because tracking depended on phase timing | [Issue #79 correction](https://github.com/deucebucket/shadPS4/issues/79#issuecomment-5378260563) / [PR #80](https://github.com/deucebucket/shadPS4/pull/80) |
| Independent `budget256` | Corrected phase-off two-pair average: median FPS +16.841565%, frame time −14.414302%; exact merged proof around 10 FPS | [Issue #81](https://github.com/deucebucket/shadPS4/issues/81) / [PR #82](https://github.com/deucebucket/shadPS4/pull/82) |
| Work-budget calibration | Keep 256: 128 changed median FPS −0.068390% and 512 changed it −0.079872%; no adjacent-budget win | [Issue #83 result](https://github.com/deucebucket/shadPS4/issues/83#issuecomment-5378297262) |
| Post-readback CPU profile | 4,889 samples, zero lost; `Common::SpinLock::lock` 27.19%, but caller stacks do not identify the owning lock class | [Issue #84 correction](https://github.com/deucebucket/shadPS4/issues/84#issuecomment-5378333938) |
| Spin-lock class attribution | Sleep queue: 304,531 acquisitions, 70,455 contended (23.135576%), 3,074,155,468 pause iterations; slab contention zero | [Issue #85](https://github.com/deucebucket/shadPS4/issues/85) / [PR #86](https://github.com/deucebucket/shadPS4/pull/86) |
| Sleep-queue bounded yield | Threshold 4096 cut spin work 83–88% and median CPU load 8%, but median FPS moved only +0.05–0.07%; selector retained off | [Issue #87 result](https://github.com/deucebucket/shadPS4/issues/87#issuecomment-5378995102) / [PR #88 review](https://github.com/deucebucket/shadPS4/pull/88#pullrequestreview-4999484999) |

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
17. Keep `budget256` with phase timing `0`, then test moving camera, traversal, combat, and longer sessions. Require correct rendering/input/audio/exit and repeated pacing gains before describing it as whole-game or playable.
18. Keep spin-lock class statistics and the sleep-queue yield threshold default `0`. Do not promote threshold 4096 from lower spin/CPU counters alone; require a separate multi-scene A/B with a user-visible FPS, playability, or battery benefit.

The dev log is updated after material foreground tests, benchmark decisions, and merged changes. Regressions are recorded as evidence instead of being hidden.

### RR — Really Readable rundown

- **What happened — Proven:** after PR #82 removed the hidden phase-timing dependency, two phase-off pairs improved median FPS by 16.676680% and 17.006888%, and the exact merged profile run held about 10 FPS with correct operation accounting.
- **What it means:** `budget256` is now an actual normal-profile optimization, not merely a diagnostic-on result. It is still far from 30 FPS and is not whole-game proof.
- **Why:** 256-operation early submits reduce the GPU backlog carried into precise readback without adding an immediate wait; candidate operation totals exactly equal submit count × 256.
- **What the next test proves — Unknown:** broader scenes and longer runs will show whether the gain survives different workloads and whether any correctness or pacing regressions appear.
