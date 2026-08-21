# shadPS4 Steam Deck development

Last updated: **2026-08-21**

This wiki is the evidence-first development log for the Steam Deck-focused `deucebucket/shadPS4` fork.

Every major result includes an **RR — Really Readable rundown** first, followed by the exact measurements, screenshots, hashes, and engineering links.

## Current status

**inFAMOUS Second Son reaches correctly rendered, controllable cannery gameplay in foreground Gamescope on this fork. It is still not playable.** Merged PR #43 now identifies the guest instruction and 4 KiB page behind each sampled precise readback. An exact-merge foreground run rendered Delsin and the lit cannery correctly at **9.98 median FPS / 100.17 ms median frame time** over 699 samples. Its 24.72 mean includes startup/menu time and is not a steady-state gain. This remains an 8–10 FPS diagnostic result—far below the beautiful, playable target.

![Exact-merge foreground Fish Cannery gameplay with Delsin rendered](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-fault-sites-merged-foreground.jpg)

The exact merged binary reached the visible Fish Cannery checkpoint with Delsin, geometry, lighting, and UI rendered correctly. The screenshot above is 118,912 bytes with SHA-256 `4c37ebf852e653c7d3e15c142fe8b5f665ee812059b0f78f377dfc13a5cc045e`. It proves foreground correctness and reachability—not an FPS improvement.

### RR — Really Readable rundown

- **What happened — Proven:** [PR #43](https://github.com/deucebucket/shadPS4/pull/43) merged a bounded fault-site diagnostic. The longer foreground run repeatedly found `libc.prx+0x45dfe`, `eboot.bin+0x349827`, and `eboot.bin+0x350ca4`; the exact-merge run reproduced the same dominant sites.
- **What it means:** the readback problem now has repeatable instruction-level targets instead of only page and timing totals. The diagnostic does not skip, relax, or accelerate any readback.
- **Why:** a **fault PC** is the guest program-counter address of the instruction that touched protected memory. Pairing that instruction with its 4 KiB page distinguishes a stable caller from unrelated accesses to changing data. Offline disassembly proves the exact instructions; calling the libc routine “memmove-like” remains an **inference** without a symbol.
- **What the next test proves — Unknown:** each site needs a separate bounded investigation proving why its readback is required and whether work can be reduced without breaking rendering, guest memory, protection, or tracker ordering.

## Current merged runtime and safe selection

### RR — Really Readable rundown

- **What happened — Proven:** [PR #43](https://github.com/deucebucket/shadPS4/pull/43) merged source commit `c6b1715fca6041d259ed8852ffb5d1b0cdadaed4` and result commit `19ec7a9e714c1788c1bf1fc6ad45db96b8c54ce3` at [`35f779e757f787cfeb076b8ea77957f0b4d4f40d`](https://github.com/deucebucket/shadPS4/commit/35f779e757f787cfeb076b8ea77957f0b4d4f40d). Issue #42 is closed completed.
- **What it means:** `deck-second-son` now contains behavior-neutral, opt-in fault-site accounting and a legacy-compatible summary parser. Statistics-off and readback semantics remain unchanged.
- **Why:** the signal handler only captures the instruction pointer; bounded accounting and logging happen later on `shadPS4:GpuComm`, avoiding new logging or allocation inside the signal handler.
- **What the next test proves — Unknown:** a caller-specific experiment must preserve the current safe behavior and show a real foreground benefit before any identified readback is changed.

Current safe selection: `deck-second-son` is clean and synchronized at merge `35f779e757f787cfeb076b8ea77957f0b4d4f40d`; exact selected binary 374,288,648 bytes, SHA-256 `fc9aa914eed986a1331b96e627723d67ed0a3fb4b270c6982527e78afec45414`, embedded identity `v.0.18.0-71-g35f779e7`; worker CPUs `0,1,6,7`; CPU governor `powersave`; sleep-queue statistics `0`; lock `spin`; batch limit `1`; `ENABLE_USERFAULTFD=OFF`; readback completion `sync`; readback window `512` KiB; live GPU property restored to `auto`; no emulator running. Upstream remains fetch-only and untouched.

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
| 256 KiB readback window | Rejected: bytes −52.0%, request rate +45.6%, median FPS −13.2% | [Issue #41 result](https://github.com/deucebucket/shadPS4/issues/41#issuecomment-5374452625) |
| Fault-site diagnosis | Merged: two dominant write sites and one repeated read site; no readback behavior change | [PR #43 review](https://github.com/deucebucket/shadPS4/pull/43#issuecomment-5374656143) |

## Next gates

1. Keep `ENABLE_USERFAULTFD=OFF`, synchronous readback completion, the 512 KiB window, the original spin lock, sleep-queue statistics disabled at rest, the CPU `powersave` governor, and the dedicated GPU `high` profile selected; require verified GPU restoration and do not add a CPU-governor override.
2. Before another batch design, instrument whether two overlapping requests retain separate dirty downloads after preparation; simple queue-level batch2 is rejected.
3. Keep worker mask `0,1,6,7`. Do not select the rejected CPU-3 mask; any successor must reduce waiting **and** match or improve the foreground control.
4. Keep the readback window at 512 KiB. Do not continue downward to 128/64 KiB without a new mechanism; 256 KiB regressed and the earlier 4 KiB test caused a request storm.
5. Open a separate bounded investigation for each dominant fault site. Do not bypass or relax a caller until its memory role and tracker/protection ordering are proved and a matched foreground A/B shows a real win.

The dev log is updated after material foreground tests, benchmark decisions, and merged changes. Regressions are recorded as evidence instead of being hidden.

### RR — Really Readable rundown

- **What happened — Proven:** the fork now has merged fault-PC/page, readback, and sleep-queue counters, a protected 512 KiB/spin control, and recorded negative results for the 256 KiB window, sleeping locks, the CPU performance governor, and the CPU-3 worker mask.
- **What it means:** progress is judged by repeatable foreground gameplay, and the next readback work can focus on exact callers rather than guessing from aggregate timing alone.
- **Why:** a hot caller is a target for understanding, not automatically a safe bypass. Screenshots, FPS, frame time, instruction behavior, and memory/tracker correctness must be read together.
- **What the next test proves — Unknown:** a caller-specific change must reduce required completions and improve the same cannery checkpoint without breaking lighting, geometry, audio, controls, guest memory, or stability.
