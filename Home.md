# shadPS4 Steam Deck development

Last updated: **2026-08-21**

This wiki is the evidence-first development log for the Steam Deck-focused `deucebucket/shadPS4` fork.

Every major result includes an **RR — Really Readable rundown** first, followed by the exact measurements, screenshots, hashes, and engineering links.

## Current status

**inFAMOUS Second Son reaches correctly rendered, controllable cannery gameplay in foreground Gamescope on the current merged `deck-second-son` branch. It is still not playable.** The latest 496-sample foreground descendant run has **6.60 FPS median** performance, and the later matched sleep-queue control reached **7.50 FPS median** at its checkpoint. These are reachability and diagnostic results, not a claim that 6–8 FPS is beautiful or playable.

![Current merged readback-instrumented foreground gameplay](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-readback-pr4249-foreground.png)

The screenshot above proves visible, controllable cannery gameplay with the expected lighting, materials, Delsin, UI, Deck controller input, and 48 kHz stereo audio. Its SHA-256 is `b2bc55cbad16bec5f907c411a9362e14c6c7561def7a824e78d156b32fe3a23c`. A screenshot proves the scene rendered; it does not prove acceptable speed.

### RR — Really Readable rundown

- **What happened — Proven:** [PR #23](https://github.com/deucebucket/shadPS4/pull/23) merged the current fork GPU source into the Deck runtime, and [PR #24](https://github.com/deucebucket/shadPS4/pull/24) merged precise-readback measurement. A foreground descendant run reached correct controllable gameplay.
- **What it means:** the emulator can now measure a major correctness cost while running the real scene. The current speed remains far below the playable target.
- **Why:** a **precise GPU readback** makes host graphics data safely visible to the emulated PS4 CPU. One measured 128-request interval downloaded 14,513,536 bytes for only 1,024 guest-requested bytes—a 14,173.4× amplification—and spent 32.3% of wall time finishing that work.
- **What the next test proves — Unknown:** closed [PR #34](https://github.com/deucebucket/shadPS4/pull/34) showed that queue depth did not translate into shareable GPU waits: batch2 eliminated only 1 of 3,905 finishes. Any next design must first identify requests that still have independent downloads after preparation, not merely requests that overlap in the queue.

## Current merged runtime and safe selection

### RR — Really Readable rundown

- **What happened — Proven:** PR #23 merged at [`2b7fe2825472553c8bae02dc6a402b11de88ddf7`](https://github.com/deucebucket/shadPS4/commit/2b7fe2825472553c8bae02dc6a402b11de88ddf7), preserving the multi-buffer Precise-readback path across its six-file, 68-insertion/22-deletion sync. PR #24 then merged the readback instrumentation at [`1fe67033b27281e9b82d847d1e67fdc33fb22a36`](https://github.com/deucebucket/shadPS4/commit/1fe67033b27281e9b82d847d1e67fdc33fb22a36).
- **What it means:** `deck-second-son` now contains both changes, and foreground proof exists on their descendant. Issues [#22](https://github.com/deucebucket/shadPS4/issues/22) and [#21](https://github.com/deucebucket/shadPS4/issues/21) are closed.
- **Why:** measurement separates time spent finishing GPU readbacks from guesses based only on total CPU/GPU use. The 512 KiB readback window remains the control because 4, 64, and 256 KiB did not improve median FPS.
- **What the next test proves — Unknown:** [draft PR #26](https://github.com/deucebucket/shadPS4/pull/26) is only an A/B harness for sleep-queue locks. It is unmerged and must not be promoted unless a successor equals or beats the spin control without regressions.

Safe selected state: `deck-second-son` remains at merge `9f0c6dc2e0085644de67265aa7adb3d485825911`; batch limit `1`; `ENABLE_USERFAULTFD=OFF`; readback completion `sync`; readback statistics enabled for the diagnostic shortcut; readback window `512` KiB; sleep-queue lock `spin`. The shortcut retains the exact merged binary, both worktrees are clean/synchronized, and no emulator is running. Upstream remains fetch-only and untouched.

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
- [Sleep-queue contention issue #25](https://github.com/deucebucket/shadPS4/issues/25) — current measurement gate
- [Draft sleep-queue A/B PR #26](https://github.com/deucebucket/shadPS4/pull/26) — experimental harness, intentionally unmerged

## Snapshot

| Area | State | Evidence |
|---|---|---|
| Rendering | Correct cannery gameplay is visible on the merged runtime | [Current screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-readback-pr4249-foreground.png) |
| Performance | **6–8 FPS class; not playable yet** | 6.60 median in the 496-sample run; 7.50 median in the later spin-control checkpoint |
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

1. Keep `ENABLE_USERFAULTFD=OFF`, synchronous readback completion, the 512 KiB window, and the original spin lock selected; keep the new counters opt-in.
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
