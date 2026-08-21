# shadPS4 Steam Deck development

Last updated: **2026-08-21**

This wiki is the evidence-first development log for the Steam Deck-focused `deucebucket/shadPS4` fork.

Every major result includes an **RR — Really Readable rundown** first, followed by the exact measurements, screenshots, hashes, and engineering links.

## Current status

**inFAMOUS Second Son reaches correctly rendered, controllable cannery gameplay in foreground Gamescope on this fork. It is still not playable.** A 256 KiB window at the dominant libc write site passed two stationary-cannery foreground A/B pairs and merged in PR #49. Across the two settled final-600 comparisons, median FPS improved by 8.781% and median frame time fell by 8.063%. This is a modest, scene-specific frame-pacing improvement—not a real-time or whole-game claim.

![Exact-merge foreground proof with the correctly lit Fish Cannery](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-site-window-256-postmerge-foreground.jpg)

The exact merged binary reached the same correctly lit stationary Fish Cannery tutorial scene with foreground geometry and the right-stick prompt. The screenshot above is 122,868 bytes with SHA-256 `f00e1752eed2bba1caac6f748a64f99c11b1137b7bd67e1d9f8b3ee232626139`. It proves the selected profile works after merge; it does not prove the rest of the game is faster.

### RR — Really Readable rundown

- **What happened — Proven:** [issue #48](https://github.com/deucebucket/shadPS4/issues/48) repeated the same 256 KiB exact-site candidate in two control/candidate pairs. Both candidates improved settled median FPS and frame time; the two-pair averages were +8.781% median FPS and −8.063% median frame time.
- **What it means:** unlike the rejected 64 KiB attempt, the 256 KiB midpoint delivered a small repeatable benefit in this stationary scene. [PR #49](https://github.com/deucebucket/shadPS4/pull/49) is merged and the profile is selected.
- **Why:** a **site window** narrows the GPU-to-CPU download only around one faulting instruction. At 256 KiB, downloaded bytes and finish time fell in both pairs; request rate still rose, but it did not erase the measured median improvement.
- **What the next test proves — Unknown:** moving-camera, traversal, combat, and longer-session coverage must show that the selected profile stays correct and useful outside this single tutorial view.

## Current merged runtime and safe selection

### RR — Really Readable rundown

- **What happened — Proven:** [PR #49](https://github.com/deucebucket/shadPS4/pull/49) merged the validated exact-site selector at [`26f257707b5c145207e05cba52e1cdf0fe827d34`](https://github.com/deucebucket/shadPS4/commit/26f257707b5c145207e05cba52e1cdf0fe827d34). Issue #48 is closed completed.
- **What it means:** `deck-second-son` retains the 512 KiB global path and selects `0x809b1dfe:256` only for the measured dominant write site.
- **Why:** 256 KiB reduced bytes and finish time in both matched pairs while preserving the correctly rendered foreground scene, 48 kHz stereo main output, and clean exit.
- **What the next test proves — Unknown:** broader scene coverage must establish whether this narrow win generalizes without new correctness or pacing regressions.

Current verified state: stable source and both worktrees are clean and synchronized at `26f257707b5c145207e05cba52e1cdf0fe827d34`; the topic branch is pruned locally and remotely. The exact merged binary is 374,310,072 bytes with SHA-256 `4ae7177664854ac18eb4809fbe305a1f5eaa0b21f07192eeaedccb29157b70fa`. The selected site profile is `0x809b1dfe:256`; the global window is 512 KiB; workers are `0,1,6,7`; sleep-queue statistics are `0`; the live GPU property is `auto`; and no emulator is running. Upstream remains fetch-only and untouched.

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

## Snapshot

| Area | State | Evidence |
|---|---|---|
| Rendering | Exact merged 256 KiB profile shows the correct lit cannery, foreground geometry, and right-stick prompt | [Postmerge proof](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-site-window-256-postmerge-foreground.jpg) |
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

## Next gates

1. Keep `ENABLE_USERFAULTFD=OFF`, synchronous readback completion, the 512 KiB window, the original spin lock, sleep-queue statistics disabled at rest, the CPU `powersave` governor, and the dedicated GPU `high` profile selected; require verified GPU restoration and do not add a CPU-governor override.
2. Before another batch design, instrument whether two overlapping requests retain separate dirty downloads after preparation; simple queue-level batch2 is rejected.
3. Keep worker mask `0,1,6,7`. Do not select the rejected CPU-3 mask; any successor must reduce waiting **and** match or improve the foreground control.
4. Keep the **global** readback window at 512 KiB. Do not continue the global-window tests downward to 128/64 KiB without a new mechanism; global 256 KiB regressed and the earlier global 4 KiB test caused a request storm. The selected 256 KiB **exact-site** override is a separate path.
5. Keep the selected `0x809b1dfe:256` profile and validate it in moving-camera, traversal, combat, and longer-session coverage. Retain the exact 512 KiB control and revert the selector if correctness or pacing regresses.

The dev log is updated after material foreground tests, benchmark decisions, and merged changes. Regressions are recorded as evidence instead of being hidden.

### RR — Really Readable rundown

- **What happened — Proven:** the fork now has merged fault/register diagnostics, a retained 512 KiB control, a rejected 64 KiB result, and an accepted 256 KiB exact-site midpoint that improved the same stationary scene twice.
- **What it means:** the selected profile is a real but modest frame-pacing step. The approximately 9–10 FPS result is still far from real-time playability.
- **Why:** 256 KiB balanced the tradeoff better than 64 KiB: bytes and finish time fell in both pairs, while the higher request rate did not erase the settled median gain.
- **What the next test proves — Unknown:** broader gameplay must determine whether the benefit survives motion, different memory access patterns, and longer sessions without visual, audio, control, or stability regressions.
