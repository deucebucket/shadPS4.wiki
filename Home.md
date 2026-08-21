# shadPS4 Steam Deck development

Last updated: **2026-08-21**

This wiki is the evidence-first development log for the Steam Deck-focused `deucebucket/shadPS4` fork.

Every major result includes an **RR — Really Readable rundown** first, followed by the exact measurements, screenshots, hashes, and engineering links.

## Current status

**inFAMOUS Second Son reaches correctly rendered, controllable cannery gameplay in foreground Gamescope on this fork. It is still not playable.** The first site-specific 64 KiB readback-window experiment has been rejected: the candidate preserved correct rendering and cut tail-eight finish time by 30.354%, but increased downloaded bytes by 8.776%, raised request rate by 44.611%, and produced no median FPS or frame-time improvement. Draft PR #47 closed unmerged, so merged PR #45 remains the stable diagnostic source.

![Foreground 512 KiB control with Delsin rendered](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-site-window-control-foreground.jpg)

The exact-binary control reached the visible Fish Cannery checkpoint with Delsin, geometry, lighting, and UI rendered correctly. The screenshot above is 120,075 bytes with SHA-256 `d8736451f3e5916cfb988bba45ada078cad0051328c82ce9c551e5c1bdb839ef`. It proves foreground correctness and reachability—not an FPS improvement.

### RR — Really Readable rundown

- **What happened — Proven:** [issue #46](https://github.com/deucebucket/shadPS4/issues/46) tested the exact `0x809b1dfe` write site with a 64 KiB window. Median FPS was 9.97 for the control and 9.96 for the candidate; both settled final-600 windows had the same 8.586 median FPS.
- **What it means:** a lower readback-finish total did **not** make the game faster. [Draft PR #47](https://github.com/deucebucket/shadPS4/pull/47) is closed unmerged, and the selector is restored to `off`.
- **Why:** a **site window** narrows the GPU-to-CPU download around one faulting instruction. Here it made individual completion work cheaper, but created enough extra faults to raise request frequency and total downloaded bytes.
- **What the next test proves — Unknown:** any successor must lower completion cost **and** avoid extra requests/bytes, then beat the same 512 KiB foreground control. Repeating this 64 KiB candidate is ruled out.

## Current merged runtime and safe selection

### RR — Really Readable rundown

- **What happened — Proven:** [PR #45](https://github.com/deucebucket/shadPS4/pull/45) merged source commit `ca779318dd78d80202a01a9bbef7d9fffeecaa5e` and result commit `106e3890510bacf5f18a700b8dc86fc61d9d8279` at [`d200dd494e20a1bf222112f6f42a2ba4cb95574b`](https://github.com/deucebucket/shadPS4/commit/d200dd494e20a1bf222112f6f42a2ba4cb95574b). Issue #44 is closed completed.
- **What it means:** `deck-second-son` now contains behavior-neutral, opt-in fault-register accounting and a legacy-compatible parser. Readback semantics and statistics-off behavior remain unchanged.
- **Why:** the signal handler reads registers only from the supplied host fault-context structure. It does not dereference guest memory or allocate, format, or log; bounded accounting and output happen later on `shadPS4:GpuComm`.
- **What the next test proves — Unknown:** a different site-specific design must use instruction-correct operands, avoid the rejected candidate's extra requests and bytes, and beat a matched 512 KiB foreground control before it can change behavior.

Post-test completion record: stable `deck-second-son` and both source worktrees were restored clean at `d200dd494e20a1bf222112f6f42a2ba4cb95574b`; the candidate branch was pruned locally and remotely. The installed stable binary is 374,302,576 bytes with SHA-256 `ca9b7cd61c072b9114f47b0ace62a0595b676e1102204c76d11a153930da734b`. The site selector is `off`; the global window is 512 KiB; workers are `0,1,6,7`; sleep-queue statistics are `0`; the live GPU property is `auto`; and no emulator is running. Upstream remains fetch-only and untouched.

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

## Snapshot

| Area | State | Evidence |
|---|---|---|
| Rendering | Both exact-binary site-window runs show the same correct lit cannery and Delsin | [Control](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-site-window-control-foreground.jpg) / [Candidate](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-site-window-candidate-foreground.jpg) |
| Performance | **8–10 FPS class; still not playable** | 9.97 control vs 9.96 candidate median FPS; no win |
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

## Next gates

1. Keep `ENABLE_USERFAULTFD=OFF`, synchronous readback completion, the 512 KiB window, the original spin lock, sleep-queue statistics disabled at rest, the CPU `powersave` governor, and the dedicated GPU `high` profile selected; require verified GPU restoration and do not add a CPU-governor override.
2. Before another batch design, instrument whether two overlapping requests retain separate dirty downloads after preparation; simple queue-level batch2 is rejected.
3. Keep worker mask `0,1,6,7`. Do not select the rejected CPU-3 mask; any successor must reduce waiting **and** match or improve the foreground control.
4. Keep the readback window at 512 KiB. Do not continue downward to 128/64 KiB without a new mechanism; 256 KiB regressed and the earlier 4 KiB test caused a request storm.
5. Keep the write-site selector `off`. Do not repeat the rejected `0x809b1dfe:64` candidate; any successor must reduce finish work without increasing request rate or downloaded bytes, then improve a matched 512 KiB foreground control.

The dev log is updated after material foreground tests, benchmark decisions, and merged changes. Regressions are recorded as evidence instead of being hidden.

### RR — Really Readable rundown

- **What happened — Proven:** the fork now has merged fault-PC/page and register-context diagnostics, a protected 512 KiB/spin control, and a rejected 64 KiB exact-site result showing that cheaper finishes can still create more total work.
- **What it means:** the operand evidence helped form a safe bounded test, but the first site-window mechanism did not improve gameplay and remains unmerged.
- **Why:** performance is the whole path, not one counter. A 30.354% drop in finish time was outweighed by a 44.611% higher request rate and 8.776% more downloaded bytes.
- **What the next test proves — Unknown:** a different site-specific design must reduce both waiting and repeated fault/download work while preserving the same cannery rendering, audio, controls, memory, and tracker correctness.
