# shadPS4 Steam Deck development

Last updated: **2026-08-21**

This wiki is the evidence-first development log for the Steam Deck-focused `deucebucket/shadPS4` fork.

Every major result includes an **RR — Really Readable rundown** first, followed by the exact measurements, screenshots, hashes, and engineering links.

## Current status

**The normal Steam Gaming Mode launcher now honors the validated precise-readback statistics profile.** [PR #52](https://github.com/deucebucket/shadPS4/pull/52) fixed a dead `readback-stats.txt` setting, while the valid same-main A/B found no performance benefit from disabling the counters: both variants measured 8.594 median FPS. Counters remain enabled for development evidence. The game is still not playable.

![Counters-off foreground smoke proof with Delsin in the correctly lit Fish Cannery](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-readback-stats-off-smoke-hud.png)

The screenshot above is 1,553,349 bytes with SHA-256 `d7052872b26b2180664c86efaff9ebbd52de891cff23fe83138b1a41d5d354f8`. It proves the repaired launcher selected counters off and retained correct foreground rendering, 48 kHz stereo, and exit 0. It does not prove a speedup.

### RR — Really Readable rundown

- **What happened — Proven:** [issue #51](https://github.com/deucebucket/shadPS4/issues/51) found that the launcher ignored `readback-stats.txt`. PR #52 merged a validated selector, then a comparable on/off pair showed identical median FPS and no counters-off win.
- **What it means:** the file switch works now, but turning measurement off is not a useful performance profile. The fix is retained for correct configuration; counters are restored to `1` so development runs keep their evidence.
- **Why:** **precise-readback counters** measure expensive GPU-to-CPU synchronization. They do not change the readback algorithm. The valid pair measured only −0.208% mean FPS and +0.004% median frame time with counters off—noise, not improvement.
- **What the next test proves — Unknown:** optimization work must change readback behavior rather than merely hide its measurements, then pass matched foreground tests and broader gameplay coverage.

## Current merged launcher and safe runtime selection

### RR — Really Readable rundown

- **What happened — Proven:** PR #52 merged the launcher fix at [`b962c584cd54b3292e1059f8a4e4daac02c67661`](https://github.com/deucebucket/shadPS4/commit/b962c584cd54b3292e1059f8a4e4daac02c67661). The existing PR #49 emulator binary and `0x809b1dfe:256` site profile remain selected.
- **What it means:** launcher configuration now resolves as environment override, then validated profile file, then safe counters-on default. This is a correctness improvement, not an emulator speedup.
- **Why:** the first intended-off run still logged counters on, proving the old file was dead. The repaired launcher recorded the resolved source in `system.txt`, accepted valid values, and failed safely on invalid `banana` input.
- **What the next test proves — Unknown:** broader gameplay must test the retained site-window profile; the counters switch needs no performance promotion unless new matched evidence overturns the current null result.

Issue #51 completion snapshot: stable source and both worktrees were clean and synchronized at `b962c584cd54b3292e1059f8a4e4daac02c67661`; the topic branch was pruned locally and remotely. The exact emulator binary remained 374,310,072 bytes with SHA-256 `4ae7177664854ac18eb4809fbe305a1f5eaa0b21f07192eeaedccb29157b70fa`. Readback statistics were restored to `1`; the selected site profile remained `0x809b1dfe:256`; the global window remained 512 KiB; workers remained `0,1,6,7`; sleep-queue statistics remained `0`; the GPU property was restored to `auto`; and no emulator was running. Upstream remained fetch-only and untouched.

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

## Next gates

1. Keep `ENABLE_USERFAULTFD=OFF`, synchronous readback completion, the 512 KiB window, the original spin lock, sleep-queue statistics disabled at rest, the CPU `powersave` governor, and the dedicated GPU `high` profile selected; require verified GPU restoration and do not add a CPU-governor override.
2. Before another batch design, instrument whether two overlapping requests retain separate dirty downloads after preparation; simple queue-level batch2 is rejected.
3. Keep worker mask `0,1,6,7`. Do not select the rejected CPU-3 mask; any successor must reduce waiting **and** match or improve the foreground control.
4. Keep the **global** readback window at 512 KiB. Do not continue the global-window tests downward to 128/64 KiB without a new mechanism; global 256 KiB regressed and the earlier global 4 KiB test caused a request storm. The selected 256 KiB **exact-site** override is a separate path.
5. Keep the selected `0x809b1dfe:256` profile and validate it in moving-camera, traversal, combat, and longer-session coverage. Retain the exact 512 KiB control and revert the selector if correctness or pacing regresses.
6. Keep the main shortcut name, executable, and start directory stable. If the name or executable changes, recompute and re-verify the AppID; do not mistake frontend identity work for an emulator speedup.
7. Keep `readback-stats.txt=1` for development evidence. The validated off switch remains available, but do not call it a performance profile without a new comparable A/B that improves more than noise.

The dev log is updated after material foreground tests, benchmark decisions, and merged changes. Regressions are recorded as evidence instead of being hidden.

### RR — Really Readable rundown

- **What happened — Proven:** the main shortcut identity and launcher profile selection now work, but disabling readback counters did not improve the valid matched run.
- **What it means:** keep the correctness fixes and keep counters on for development. The separate emulator result remains a modest approximately 9–10 FPS stationary-scene step—not playable.
- **Why:** reliable frontend/configuration routing tells each run what it actually selected; only an algorithmic change can reduce the GPU waits that the counters expose.
- **What the next test proves — Unknown:** broader gameplay must determine whether the existing site-window benefit survives motion and longer sessions; future performance candidates must preserve correct run-state reporting.
