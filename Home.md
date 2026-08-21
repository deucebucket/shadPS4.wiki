# shadPS4 Steam Deck development

Last updated: **2026-08-21**

This wiki is the evidence-first development log for the Steam Deck-focused `deucebucket/shadPS4` fork.

Every major result includes an **RR — Really Readable rundown** first, followed by the exact measurements, screenshots, hashes, and engineering links.

## Current status

**inFAMOUS Second Son reaches correctly rendered, controllable cannery gameplay in foreground Gamescope on this fork. It is still not playable.** The latest matched worker-placement A/B measured **9.91 FPS / 100.92 ms** with the retained `0,1,6,7` mask and **8.57 FPS / 116.63 ms** after adding CPU 3. The candidate reduced the targeted worker off-CPU rate but made gameplay slower, so it was rejected. This remains an 8–10 FPS diagnostic result—far below the beautiful, playable target.

![Foreground Fish Cannery gameplay with the retained worker mask](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-worker-mask-control-foreground.jpg)

Both runs reached the same visible Fish Cannery checkpoint with correct geometry, lighting, and UI. The control screenshot above is 122,729 bytes with SHA-256 `17496f3a98cea3251bd6dbfcd5538b5d856eb8baebe9f0a02d6097583d449067`. It proves foreground rendering and reachability; the matched measurements—not the screenshot alone—reject the CPU-3 candidate.

### RR — Really Readable rundown

- **What happened — Proven:** [issue #39](https://github.com/deucebucket/shadPS4/issues/39) compared the retained worker mask `0,1,6,7` with `0,1,3,6,7`. Adding CPU 3 reduced worker off-CPU time per aggregate wall second by **64.8%**, but median FPS fell **13.5%** and median frame time worsened **15.6%**.
- **What it means:** the fifth worker slot changed the intended scheduling pressure, but it did not make the game faster. The CPU-3 candidate is rejected and the four-CPU mask remains selected.
- **Why:** **owner off CPU** means a worker still held a lock while the operating system was not running it. Reducing that number is useful only if frames also arrive faster. CPU 3 sharing a physical core with the CPU-2 GPU communication thread is the likely tradeoff, but that explanation is an **inference**, not a proven cause.
- **What the next test proves — Unknown:** another placement candidate must lower the targeted wait without competing with a latency-sensitive emulator thread, and must match or improve foreground FPS, frame time, visuals, audio, controls, and stability.

## Current merged runtime and safe selection

### RR — Really Readable rundown

- **What happened — Proven:** [PR #40](https://github.com/deucebucket/shadPS4/pull/40) merged commits `dd69c99bfb7bb0564961cf4ef5dd6d8e6362c978` and `a4b0b5146bec1daf7b37cf1ca53d09db314f0be4` at [`5576edbb39f041dc8e79e8e3110601032e7214e8`](https://github.com/deucebucket/shadPS4/commit/5576edbb39f041dc8e79e8e3110601032e7214e8). Issue #39 is closed completed.
- **What it means:** `deck-second-son` now has an opt-in, validated worker-mask selector and a permanent negative-result record. It does **not** select the rejected CPU-3 mask.
- **Why:** keeping the selector makes future placement tests reproducible while the safe default remains unchanged.
- **What the next test proves — Unknown:** any new mask must beat `0,1,6,7` in a matched foreground A/B; a lower diagnostic wait number alone is not enough.

Current safe selection: `deck-second-son` is at merge `5576edbb39f041dc8e79e8e3110601032e7214e8`; worker CPUs `0,1,6,7`; CPU governor `powersave`; sleep-queue statistics `0`; lock `spin`; batch limit `1`; `ENABLE_USERFAULTFD=OFF`; readback completion `sync`; readback window `512` KiB; live GPU property restored to `auto`; no emulator running. The available stable binary remains the previously documented PR #38 merged build; no separate foreground or binary-identity claim is made for the PR #40 merge. Upstream remains fetch-only and untouched.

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

## Snapshot

| Area | State | Evidence |
|---|---|---|
| Rendering | Correct controllable cannery gameplay is visible in both worker-mask runs | [Control](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-worker-mask-control-foreground.jpg) / [CPU-3 candidate](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-worker-mask-cpu3-foreground.jpg) |
| Performance | **8–10 FPS class; still not playable** | Worker-mask control 9.91 FPS; rejected candidate 8.57 FPS |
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

## Next gates

1. Keep `ENABLE_USERFAULTFD=OFF`, synchronous readback completion, the 512 KiB window, the original spin lock, sleep-queue statistics disabled at rest, the CPU `powersave` governor, and the dedicated GPU `high` profile selected; require verified GPU restoration and do not add a CPU-governor override.
2. Before another batch design, instrument whether two overlapping requests retain separate dirty downloads after preparation; simple queue-level batch2 is rejected.
3. Keep worker mask `0,1,6,7`. Do not select the rejected CPU-3 mask; any successor must reduce waiting **and** match or improve the foreground control.
4. Re-test any successor against its matched foreground control; do not treat measurement code, lower CPU use, or an invalid high-FPS overlay as a speed win.
5. Keep [PR #26](https://github.com/deucebucket/shadPS4/pull/26) closed and unmerged; every sleeping-lock variant regressed the matched checkpoint.

The dev log is updated after material foreground tests, benchmark decisions, and merged changes. Regressions are recorded as evidence instead of being hidden.

### RR — Really Readable rundown

- **What happened — Proven:** the fork now has merged readback and sleep-queue counters, a protected 512 KiB/spin control, and recorded negative results for smaller readback windows, sleeping locks, the CPU performance governor, and the CPU-3 worker mask.
- **What it means:** progress is judged by repeatable foreground gameplay, not by whether the game merely opens or whether CPU use drops.
- **Why:** a change can make one frame look correct—or show a cooler CPU—while making gameplay slower, so screenshots, FPS, frame time, and work counters must be read together.
- **What the next test proves — Unknown:** any new placement must avoid the rejected CPU-3 tradeoff and improve the same cannery checkpoint without breaking lighting, geometry, audio, controls, or stability.
