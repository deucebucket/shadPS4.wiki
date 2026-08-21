# shadPS4 Steam Deck development

Last updated: **2026-08-21**

This wiki is the evidence-first development log for the Steam Deck-focused `deucebucket/shadPS4` fork.

Every major result includes an **RR — Really Readable rundown** first, followed by the exact measurements, screenshots, hashes, and engineering links.

## Current status

**inFAMOUS Second Son reaches correctly rendered, controllable cannery gameplay in foreground Gamescope on the current merged `deck-second-son` branch. It is still not playable.** The exact postmerge run with the dedicated SteamOS-managed `high` GPU profile reached **8.57 FPS median / 116.69 ms median frame time**; a later matched CPU-governor A/B reached 9.97 versus 9.96 FPS at its checkpoint. This remains an 8–10 FPS diagnostic result, far below the beautiful, playable target.

![Current merged high-profile foreground gameplay](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-gpu-high-postmerge.png)

The screenshot above proves visible cannery gameplay with Delsin, correct lighting, objective/UI, and the right-stick controller prompt on exact merge `a5697c3b3a8050e95996cabaea27340be344ec8d`. Its SHA-256 is `e776f6bf158e83807063eff2390c53b79dcc1694f964a41a4eb4705e0a7d5ab4`. A screenshot proves rendering and reachability; it does not turn 8.57 FPS into playable performance.

### RR — Really Readable rundown

- **What happened — Proven:** [PR #36](https://github.com/deucebucket/shadPS4/pull/36) merged a Deck-only session guard that requests SteamOS's supported `high` GPU performance level, verifies it, runs the game, and restores the exact initial setting. An alternating high/auto/high test used the same binary and reproduced 8.57 FPS in both high runs versus 5.46 FPS in the immediate auto control.
- **What it means:** the dedicated profile now avoids large automatic GPU-clock drops during this bursty workload without changing global power limits or requiring root. The matched comparison improved median FPS by **57.0%** and reduced median frame time by **36.3%**.
- **Why:** **GPU DPM (dynamic power management)** chooses the graphics clock. In `auto`, the control averaged 904.18 MHz and was observed dropping to 200 MHz; the `high` request held 1,600 MHz. The implementation borrows Ryudeck's per-session performance-policy principle but uses SteamOS Manager's user-facing D-Bus property and restores it afterward.
- **What the next test proves — Unknown:** this policy removes one host-side clock instability, but the exact merged run is still only 8.57 FPS. Further work must reduce the measured GPU readback waits while preserving the new session guard and correct rendering.

## Current merged runtime and safe selection

### RR — Really Readable rundown

- **What happened — Proven:** PR #36 merged source `9b0ffb93536807fc2b69a42970749d2257d5d565` into `deck-second-son` at [`a5697c3b3a8050e95996cabaea27340be344ec8d`](https://github.com/deucebucket/shadPS4/commit/a5697c3b3a8050e95996cabaea27340be344ec8d). Exact postmerge foreground proof exited normally, and the guard verified restoration from `high` to the initial `auto` value.
- **What it means:** issue [#35](https://github.com/deucebucket/shadPS4/issues/35) is completed and the per-session policy is now part of the owned Deck branch. The source default remains `auto`; only the dedicated external profile requests `high`.
- **Why:** the guard uses the supported user-session SteamOS Manager `GpuPerformanceLevel` D-Bus property. It does not write sysfs, install a udev rule, require root, alter TDP or voltage, force a manual clock, or change the CPU governor.
- **What the next test proves — Unknown:** longer and later-scene captures must show whether the gain persists outside the cannery checkpoint; the remaining readback work must still clear correctness and matched foreground gates.

Safe selected state: `deck-second-son` is at merge `a5697c3b3a8050e95996cabaea27340be344ec8d`; the shortcut retains the exact merged binary SHA-256 `d42edc689e0807b4248069fafb316a18a871173a26832de9df3f13f2f7830ac6`; the dedicated external profile contains `high`; CPU governor remains `powersave` with no launcher override; batch limit `1`; `ENABLE_USERFAULTFD=OFF`; readback completion `sync`; readback statistics enabled; readback window `512` KiB; sleep-queue lock `spin`. Both worktrees are clean/synchronized, no emulator is running, and the live SteamOS GPU property is restored to `auto`. Upstream remains fetch-only and untouched.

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
- [Sleep-queue contention issue #25](https://github.com/deucebucket/shadPS4/issues/25) — current measurement gate
- [Draft sleep-queue A/B PR #26](https://github.com/deucebucket/shadPS4/pull/26) — experimental harness, intentionally unmerged

## Snapshot

| Area | State | Evidence |
|---|---|---|
| Rendering | Correct cannery gameplay is visible on exact merge `a5697c3b` | [Current screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-gpu-high-postmerge.png) |
| Performance | **8–10 FPS class; still not playable** | Exact postmerge high-profile run reached 8.57; later matched governor A/B reached 9.97 / 9.96 |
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
| Active experiment | Sleep-queue A/B harness is draft and unmerged | [Issue #25](https://github.com/deucebucket/shadPS4/issues/25) / [PR #26](https://github.com/deucebucket/shadPS4/pull/26) |

## Next gates

1. Keep `ENABLE_USERFAULTFD=OFF`, synchronous readback completion, the 512 KiB window, the original spin lock, the CPU `powersave` governor, and the dedicated GPU `high` profile selected; require verified GPU restoration after every run and do not add a CPU-governor override.
2. Before another batch design, instrument whether two overlapping requests retain separate dirty downloads after preparation; simple queue-level batch2 is rejected.
3. Instrument per-bucket contention, lock hold/wait time, and owner preemption under [issue #25](https://github.com/deucebucket/shadPS4/issues/25).
4. Re-test any successor against its matched foreground control; do not treat measurement code, lower CPU use, or an invalid high-FPS overlay as a speed win.
5. Keep [PR #26](https://github.com/deucebucket/shadPS4/pull/26) draft and unmerged unless a measured successor clears the gameplay, rendering, audio, control, and stability gates.

The dev log is updated after material foreground tests, benchmark decisions, and merged changes. Regressions are recorded as evidence instead of being hidden.

### RR — Really Readable rundown

- **What happened — Proven:** the fork now has merged readback counters, a protected 512 KiB/spin control, and recorded negative results for smaller readback windows and sleeping locks.
- **What it means:** progress is judged by repeatable foreground gameplay, not by whether the game merely opens or whether CPU use drops.
- **Why:** a change can make one frame look correct—or show a cooler CPU—while making gameplay slower, so screenshots, FPS, frame time, and work counters must be read together.
- **What the next test proves — Unknown:** the next accepted change must improve the same cannery checkpoint without breaking its lighting, geometry, audio, controls, or stability.
