# shadPS4 Steam Deck development

Last updated: **2026-08-21**

This wiki is the evidence-first development log for the Steam Deck-focused `deucebucket/shadPS4` fork.

Every major result includes an **RR — Really Readable rundown** first, followed by the exact measurements, screenshots, hashes, and engineering links.

## Current status

**inFAMOUS Second Son reaches correctly rendered, controllable cannery gameplay in foreground Gamescope on the current merged `deck-second-son` branch. It is still not playable.** The latest sleep-queue diagnostic source reached **8.59 FPS median / 116.43 ms median frame time** over 3,048 samples. Together with the earlier 8.57 postmerge GPU-high run and 9.97/9.96 governor A/B, this remains an 8–10 FPS diagnostic result—far below the beautiful, playable target.

![Foreground Fish Cannery gameplay with merged sleep-queue diagnostic source](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-sleepq-pr38-clean-foreground.jpg)

The retained run reached real controllable Fish Cannery gameplay with correct geometry, lighting, UI, controls, and audio on tested source `81c84705723748a5d2cc20f2234d1ede296b263d`, whose source tree merged unchanged through PR #38. The screenshot above proves the visible scene, Delsin, lighting, UI, and right-stick prompt; its SHA-256 is `07623acdda2441105f42e81db0341da66e97130a96fc9b6517799324a9d3209a`. The final merged-identity binary has no separate foreground run, and this evidence proves correctness/reachability—not an FPS win.

### RR — Really Readable rundown

- **What happened — Proven:** [PR #38](https://github.com/deucebucket/shadPS4/pull/38) merged opt-in sleep-queue ownership diagnostics without changing the selected spin-lock behavior. In the final eight measured intervals, workers owned 28,412 of 28,648 classified contentions and 4,098.541 of 4,104.482 measured owner-off-CPU milliseconds.
- **What it means:** the sleep-queue work now has a specific worker-placement target instead of another broad lock replacement. The counters are diagnostic infrastructure, not a performance improvement.
- **Why:** a **sleep queue** parks a thread until a condition changes. **Owner off CPU** means the sampled thread still owned the protecting lock while it was not executing, forcing other threads to wait. The measurements concentrated this behavior in workers and hashed bucket 298.
- **What the next test proves — Unknown:** a bounded worker-placement A/B must reduce worker-owned off-CPU time and wait share while preserving or improving foreground FPS, visuals, audio, controls, and stability.

## Current merged runtime and safe selection

### RR — Really Readable rundown

- **What happened — Proven:** PR #38 merged tested commits `8e5552bb58f0471c13422a52206cbf092f1b1aaf` and `81c84705723748a5d2cc20f2234d1ede296b263d` at [`8d1a5ba8043f2edf02f4ce9a578872d2308f8b92`](https://github.com/deucebucket/shadPS4/commit/8d1a5ba8043f2edf02f4ce9a578872d2308f8b92). Issue [#25](https://github.com/deucebucket/shadPS4/issues/25) is closed completed.
- **What it means:** `deck-second-son` now contains behavior-neutral, opt-in ownership counters and an automatic sleep-queue summary. The disabled/default lock path remains unchanged.
- **Why:** the exact summaries distinguish acquisition volume, contention, wait time, lock-owner class, owner-off-CPU time, and hot buckets, giving a safer basis for one bounded scheduling experiment.
- **What the next test proves — Unknown:** the merged-identity binary still needs its own foreground run if exact binary identity—not identical source behavior—is the claim under test. A separate worker-placement candidate must then beat a matched control before changing behavior.

PR #38 completion baseline: `deck-second-son` is at merge `8d1a5ba8043f2edf02f4ce9a578872d2308f8b92`; the stable merged binary is 374,261,256 bytes with SHA-256 `bfa709562063af7ade622030e05c6d4f2985da8357d580c27da1970c3fe2caf4`; CPU governor `powersave`; sleep-queue statistics `0` at rest; lock `spin`; batch limit `1`; `ENABLE_USERFAULTFD=OFF`; readback completion `sync`; readback window `512` KiB; GPU property restored to `auto`; no emulator running. This snapshot was verified before the next test activated. Open [issue #39](https://github.com/deucebucket/shadPS4/issues/39) / draft-unmerged [PR #40](https://github.com/deucebucket/shadPS4/pull/40) temporarily select sleep-queue statistics `1` and the GPU `high` profile for their foreground A/B; that temporary state is **not accepted** and does not supersede the PR #38 baseline. Upstream remains fetch-only and untouched.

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
- [Active worker-placement issue #39](https://github.com/deucebucket/shadPS4/issues/39) / [draft PR #40](https://github.com/deucebucket/shadPS4/pull/40) — temporary foreground A/B, not accepted

## Snapshot

| Area | State | Evidence |
|---|---|---|
| Rendering | Correct controllable cannery gameplay is visible on PR #38's tested source tree | [Current screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-sleepq-pr38-clean-foreground.jpg) |
| Performance | **8–10 FPS class; still not playable** | PR #38 diagnostic run reached 8.59; this is not an FPS-win claim |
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
| Next bounded experiment | Worker-placement A/B is active under issue #39 / draft PR #40; not accepted or claimed as a win | [Issue #39](https://github.com/deucebucket/shadPS4/issues/39) / [PR #40](https://github.com/deucebucket/shadPS4/pull/40) |

## Next gates

1. Keep `ENABLE_USERFAULTFD=OFF`, synchronous readback completion, the 512 KiB window, the original spin lock, sleep-queue statistics disabled at rest, the CPU `powersave` governor, and the dedicated GPU `high` profile selected; require verified GPU restoration and do not add a CPU-governor override.
2. Before another batch design, instrument whether two overlapping requests retain separate dirty downloads after preparation; simple queue-level batch2 is rejected.
3. Use merged PR #38 for one bounded worker-placement A/B. Require lower worker-owner off-CPU time and wait share plus matched or improved foreground FPS; do not change the lock implementation.
4. Re-test any successor against its matched foreground control; do not treat measurement code, lower CPU use, or an invalid high-FPS overlay as a speed win.
5. Keep [PR #26](https://github.com/deucebucket/shadPS4/pull/26) closed and unmerged; every sleeping-lock variant regressed the matched checkpoint.

The dev log is updated after material foreground tests, benchmark decisions, and merged changes. Regressions are recorded as evidence instead of being hidden.

### RR — Really Readable rundown

- **What happened — Proven:** the fork now has merged readback and sleep-queue counters, a protected 512 KiB/spin control, and recorded negative results for smaller readback windows, sleeping locks, and the CPU performance governor.
- **What it means:** progress is judged by repeatable foreground gameplay, not by whether the game merely opens or whether CPU use drops.
- **Why:** a change can make one frame look correct—or show a cooler CPU—while making gameplay slower, so screenshots, FPS, frame time, and work counters must be read together.
- **What the next test proves — Unknown:** a bounded worker-placement candidate must reduce the newly measured off-CPU ownership/waiting and improve the same cannery checkpoint without breaking lighting, geometry, audio, controls, or stability.
