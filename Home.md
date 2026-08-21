# shadPS4 Steam Deck development

Last updated: **2026-08-21**

This wiki is the evidence-first development log for the Steam Deck-focused `deucebucket/shadPS4` fork.

Every major result includes an **RR — Really Readable rundown** first, followed by the exact measurements, screenshots, hashes, and engineering links.

## Current status

**inFAMOUS Second Son reaches correctly rendered, controllable cannery gameplay in foreground Gamescope on this fork. It is still not playable.** Merged PR #45 now captures bounded x86-64 register context for the hottest precise-readback site. The exact `ca779318` diagnostic binary rendered Delsin and the lit cannery correctly at **10.00 median FPS / 100.02 ms median frame time** over 838 samples. Its 23.43 mean includes startup/menu time and is not a steady-state gain. This remains an 8–10 FPS diagnostic result—far below the beautiful, playable target.

![Foreground operand-context diagnostic with Delsin rendered](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-fault-context-foreground.jpg)

The exact tested binary reached the visible Fish Cannery checkpoint with Delsin, geometry, lighting, and UI rendered correctly. The screenshot above is 120,284 bytes with SHA-256 `d7872050839c8836e16bb17ac65b81326941d4a9751d7bbb6d0c9493e3d6b88d`. It proves foreground correctness and reachability—not an FPS improvement.

### RR — Really Readable rundown

- **What happened — Proven:** [PR #45](https://github.com/deucebucket/shadPS4/pull/45) merged bounded operand-context capture. At the dominant libc `rep movsq` site, `RDX` ranged from `0xb0` to `0x630` (176–1,584 bytes), `RCX` from `0x16` to `0xc6` (22–198 remaining qwords), and the destination stayed inside page `0x2edaf8000` while sources changed.
- **What it means:** the next experiment can test a site-specific window sized around the observed copy range instead of shrinking every readback globally. No readback was resized or bypassed by this PR.
- **Why:** **register context** is the CPU register snapshot at the fault. Register meaning must come from disassembly: `rep movsq` uses `RCX`, `RSI`, and `RDI`, while the eboot `vmovaps %xmm4,(%rcx)` site uses `RCX` as its actual 16-byte destination and its `RDX=0x1e00000` value is unrelated.
- **What the next test proves — Unknown:** a separate opt-in, libc-site-only window A/B must reduce completion cost, preserve full copy coverage and tracker/protection ordering, and improve matched foreground performance before any behavior changes.

## Current merged runtime and safe selection

### RR — Really Readable rundown

- **What happened — Proven:** [PR #45](https://github.com/deucebucket/shadPS4/pull/45) merged source commit `ca779318dd78d80202a01a9bbef7d9fffeecaa5e` and result commit `106e3890510bacf5f18a700b8dc86fc61d9d8279` at [`d200dd494e20a1bf222112f6f42a2ba4cb95574b`](https://github.com/deucebucket/shadPS4/commit/d200dd494e20a1bf222112f6f42a2ba4cb95574b). Issue #44 is closed completed.
- **What it means:** `deck-second-son` now contains behavior-neutral, opt-in fault-register accounting and a legacy-compatible parser. Readback semantics and statistics-off behavior remain unchanged.
- **Why:** the signal handler reads registers only from the supplied host fault-context structure. It does not dereference guest memory or allocate, format, or log; bounded accounting and output happen later on `shadPS4:GpuComm`.
- **What the next test proves — Unknown:** a site-specific window candidate must use instruction-correct operands and beat a matched 512 KiB foreground control before it can change behavior.

PR #45 completion record: `deck-second-son` merged at `d200dd494e20a1bf222112f6f42a2ba4cb95574b`. The exact foreground-tested `ca779318` binary is 374,302,576 bytes with SHA-256 `cdd80dcc43d9f12c3020b24d63d326af20607838099bce448f7a21f43b5dbec5`. No separate exact-merge foreground or binary-identity claim is made here. Worktree/build state may move as the next bounded experiment begins; the safe behavior remains 512 KiB synchronous readback, batch limit `1`, worker CPUs `0,1,6,7`, sleep-queue statistics off, and no semantic change from the diagnostic. Upstream remains fetch-only and untouched.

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

## Snapshot

| Area | State | Evidence |
|---|---|---|
| Rendering | Correct lit cannery gameplay with Delsin is visible in the exact `ca779318` operand-context run | [Foreground proof](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-fault-context-foreground.jpg) |
| Performance | **8–10 FPS class; still not playable** | Latest diagnostic: 10.00 median FPS / 100.02 ms; no FPS gain claimed |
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

## Next gates

1. Keep `ENABLE_USERFAULTFD=OFF`, synchronous readback completion, the 512 KiB window, the original spin lock, sleep-queue statistics disabled at rest, the CPU `powersave` governor, and the dedicated GPU `high` profile selected; require verified GPU restoration and do not add a CPU-governor override.
2. Before another batch design, instrument whether two overlapping requests retain separate dirty downloads after preparation; simple queue-level batch2 is rejected.
3. Keep worker mask `0,1,6,7`. Do not select the rejected CPU-3 mask; any successor must reduce waiting **and** match or improve the foreground control.
4. Keep the readback window at 512 KiB. Do not continue downward to 128/64 KiB without a new mechanism; 256 KiB regressed and the earlier 4 KiB test caused a request storm.
5. Run a separate opt-in, site-specific window A/B for the dominant libc copy using the proven operand bounds. Keep the global 512 KiB control and do not apply libc register meaning to the eboot `vmovaps` site.

The dev log is updated after material foreground tests, benchmark decisions, and merged changes. Regressions are recorded as evidence instead of being hidden.

### RR — Really Readable rundown

- **What happened — Proven:** the fork now has merged fault-PC/page and register-context diagnostics, readback and sleep-queue counters, a protected 512 KiB/spin control, and recorded negative results for broad smaller windows and rejected scheduling/lock changes.
- **What it means:** the next readback work can focus on one exact instruction and its real operand bounds rather than guessing from aggregate timing or unrelated register values.
- **Why:** a hot caller and a small observed copy are targets for a bounded test, not automatic proof that a smaller window is safe. Screenshots, FPS, frame time, instruction semantics, and memory/tracker correctness must be read together.
- **What the next test proves — Unknown:** a libc-site-only candidate must reduce required completion work and improve the same cannery checkpoint without clipping copies or breaking lighting, geometry, audio, controls, guest memory, or stability.
