# shadPS4 Steam Deck development

Last updated: **2026-08-21**

This wiki is the evidence-first development log for the Steam Deck-focused `deucebucket/shadPS4` fork.

Every major result includes an **RR — Really Readable rundown** first, followed by the exact measurements, screenshots, hashes, and engineering links.

## Current status

**inFAMOUS Second Son reaches correctly rendered, controllable cannery gameplay in foreground Gamescope. It is not playable yet.** The current known-good screenshot-aligned baseline averages **6.22 FPS** and has **5.48 FPS median** performance. The primary blocker is the cost of correctness-preserving precise GPU readbacks, tracked in [issue #11](https://github.com/deucebucket/shadPS4/issues/11).

![Known-good foreground Gamescope baseline](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260820-foreground-gamescope-baseline.jpg)

The screenshot above is a 1280×800 foreground Gamescope capture from the controllable cannery scene. The visible MangoHud overlay and the retained CSV provide independent proof that the title is running on the Deck.

### RR — Really Readable rundown

- **What happened:** shadPS4, the **emulator** that translates PS4 software for the Steam Deck, now gets Second Son into a real controllable scene with the picture drawn correctly.
- **What it means:** booting and basic rendering are no longer the main problem, but 5–6 FPS is far below playable speed.
- **Why:** the correct mode uses **precise GPU readbacks**—moments when the emulator must wait for graphics memory to be copied into a form the emulated PS4 CPU can safely read. Those waits keep both the Deck CPU and GPU from doing steady useful work.
- **What the next test proves:** low-overhead counters will show how often readbacks happen, how many bytes they move, and how many full waits they force before another optimization is tried.

## Where to follow progress

- [Second Son Steam Deck Dev Log](Second-Son-Steam-Deck-Dev-Log) — chronological results, screenshots, benchmarks, rejected experiments, and next steps
- [Milestone issue #4](https://github.com/deucebucket/shadPS4/issues/4) — overall Deck acceptance criteria
- [Readback optimization issue #11](https://github.com/deucebucket/shadPS4/issues/11) — current performance bottleneck
- [Clean source-sync PR #16](https://github.com/deucebucket/shadPS4/pull/16) — current source synchronization work

## Snapshot

| Area | State | Evidence |
|---|---|---|
| Rendering | Correct cannery gameplay is visible | [Baseline screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260820-foreground-gamescope-baseline.jpg) |
| Performance | **5–6 FPS; not playable yet** | 6.22 mean / 5.48 median FPS over 599 samples |
| Foreground launch | Steam Deck and Gamescope runtime detection merged | [PR #18](https://github.com/deucebucket/shadPS4/pull/18) |
| Memory safety | Buffer-cache LRU collection restored | [PR #6](https://github.com/deucebucket/shadPS4/pull/6) |
| Main blocker | Precise readback synchronization | [Issue #11](https://github.com/deucebucket/shadPS4/issues/11) |
| Source sync | Clean GPU source delta is open pending build validation | [PR #16](https://github.com/deucebucket/shadPS4/pull/16) |

## Next gates

1. Finish the clean build and merge PR #16.
2. Synchronize the validated source into `deck-second-son`.
3. Publish the benchmark evidence bundle in the source fork.
4. Instrument low-frequency readback counters before attempting another optimization.

The dev log is updated after material foreground tests, benchmark decisions, and merged changes. Regressions are recorded as evidence instead of being hidden.

### RR — Really Readable rundown

- **What happened:** the fork has a working launch path, a protected known-good build, and one clearly measured performance blocker.
- **What it means:** progress is now judged by repeatable foreground tests, not by whether the game merely opens.
- **Why:** a change can make one frame look correct while making the game much slower, so screenshots and performance logs must be read together.
- **What the next test proves:** the next accepted change must improve the same cannery scene without breaking its lighting, geometry, controls, or stability.
