# inFAMOUS Second Son — Steam Deck Dev Log

Last updated: **2026-08-21**

## Status at a glance

The game now reaches visually correct, controllable gameplay inside the fish cannery through the visible Steam Gaming Mode / Gamescope path. Geometry, lighting, the scene, and UI are present in the retained baseline capture.

The result is still **not playable**: the current reproducible baseline is approximately **5–6 FPS**. Correctness requires precise GPU readbacks, and their synchronization cost is the dominant performance problem under investigation in [issue #11](https://github.com/deucebucket/shadPS4/issues/11).

Testing policy: game runs stay in foreground Gamescope, with timestamped screenshots and MangoHud data retained alongside each run. Build-only work may run unattended.

### RR — Really Readable rundown

- **What happened:** the emulator reaches visible, controllable gameplay through the same Steam Gaming Mode path the owner uses.
- **What it means:** the current milestone is genuine gameplay, but performance—not access—is the blocking problem.
- **Why:** an **emulator** recreates PS4 hardware behavior in software. Correctness can require expensive synchronization that a native PC game would not need.
- **What the next test proves:** instrumentation must identify which correctness waits cost the most before code is changed again.

## Known-good baseline — 2026-08-20

### RR — Really Readable rundown

- **What happened:** the known-good build drew the cannery correctly and averaged 6.22 frames per second during a matched one-minute window.
- **What it means:** this is the control result every new build must beat while keeping the same picture and gameplay behavior.
- **Why:** **FPS** counts completed frames each second; **frame time** measures how long one frame takes. Lower 1%/0.1% FPS and high p95/p99 frame times expose the worst stutters that an average can hide.
- **What the next test proves:** a useful optimization must raise typical and low FPS, reduce long frame-time tails, and preserve correct rendering.

- Run bundle: `20260820-233008-fork`
- Source: [`cd0144d111f43b42525b9a8588ae2a8e90acbee6`](https://github.com/deucebucket/shadPS4/commit/cd0144d111f43b42525b9a8588ae2a8e90acbee6)
- Binary SHA-256: `a2520301c4e9bee56abc4a908cec715460bfa1e07f48cf58446760161cb3e69a`
- Scene: controllable fish cannery gameplay
- Window: screenshot-aligned ~60 seconds, 599 samples
- Output: foreground Gamescope at 1280×800 with MangoHud visible

![Known-good cannery gameplay baseline](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260820-foreground-gamescope-baseline.jpg)

| Metric | Result |
|---|---:|
| FPS mean | **6.22** |
| FPS median | **5.48** |
| FPS 1% low | **2.21** |
| FPS 0.1% low | **1.87** |
| Frame time mean | **193.27 ms** |
| Frame time median | **182.64 ms** |
| Frame time p95 | **341.85 ms** |
| Frame time p99 | **452.66 ms** |
| CPU load mean | **71.40%** |
| GPU load mean | **50.91%** |
| CPU temperature mean | **75.51 °C** |
| GPU temperature mean | **63.74 °C** |

Screenshot SHA-256: `4d067adc2a8d6f981e85c487bf0a35998fcac5e1143b45c92031a0ea03de773f`

### What this proves

- The title reaches actual controllable gameplay rather than stopping at a cutscene.
- The foreground Deck/Gamescope route works and exposes an on-screen performance overlay.
- The current correctness path renders the scene instead of producing black character or lighting output.
- CPU and GPU are not fully saturated, supporting the current finding that synchronization/waiting—not raw shader throughput alone—is the immediate bottleneck.

## Rejected async writeback prototype — 2026-08-21

### RR — Really Readable rundown

- **What happened:** a prototype tried to prepare frequently needed GPU data earlier, but average speed fell from 6.22 to 1.80 FPS.
- **What it means:** the idea added more waiting than useful overlap, so it was turned off and never promoted.
- **Why:** **asynchronous writeback** is meant to copy data while other work continues. Here the lower CPU/GPU use alongside 558 ms frames shows that work was mostly blocked rather than running in parallel.
- **What the next test proves:** counters must first show which pages truly repeat and whether a proposed path removes a wait instead of adding another fence or completion point.

- Run bundle: `20260821-005253-fork`
- Experiment: repeated-page asynchronous writeback prefetch
- Scene and measurement method: same cannery gameplay class, screenshot-aligned ~60-second window, 599 samples
- Decision: **rejected, disabled by default, and not promoted or merged**

![Rejected async writeback prototype regression](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-hot-writeback-regression.jpg)

| Metric | Known-good baseline | Prototype | Result |
|---|---:|---:|---:|
| FPS mean | 6.22 | **1.80** | **−71.1%** |
| FPS median | 5.48 | **1.82** | regression |
| FPS 1% low | 2.21 | **1.62** | regression |
| Frame time mean | 193.27 ms | **557.63 ms** | regression |
| Frame time median | 182.64 ms | **550.42 ms** | regression |
| Frame time p95 | 341.85 ms | **599.85 ms** | regression |
| Frame time p99 | 452.66 ms | **616.68 ms** | regression |
| CPU load mean | 71.40% | **38.39%** | lower utilization while waiting |
| GPU load mean | 50.91% | **17.82%** | lower utilization while waiting |

Screenshot SHA-256: `7d5edb64d8e3aab3eb6baf413863378963eaba7551de0e6c71c0fac9b8db7279`

The image remained correct, but the much longer frame times and reduced utilization indicate additional serialization or waiting rather than useful overlap. The shortcut was restored to the known-good binary. Full experiment details and the decision are recorded in the [issue #11 test comment](https://github.com/deucebucket/shadPS4/issues/11#issuecomment-5365848711).

## Chronological progress

### RR — Really Readable rundown

- **What happened:** the fork fixed memory cleanup, a stencil correctness bug, Deck audio/control details, CPU thread placement, and reliable Deck/Gamescope detection.
- **What it means:** several independent blockers between launch and controllable gameplay have already been removed.
- **Why:** the **runtime detector** is a small launch-time check that confirms the machine is a Steam Deck and the foreground compositor is Gamescope before applying Deck-only scheduling rules. **CPU affinity** then keeps the heaviest emulator threads from competing on the same physical core.
- **What the next test proves:** the remaining work must improve readback behavior on top of these known-good launch and scheduling foundations.

### 2026-08-20 — gameplay milestone and Deck groundwork

- [PR #6](https://github.com/deucebucket/shadPS4/pull/6) merged the safe buffer-cache LRU collection path. It reclaims eligible old buffers under memory pressure while preserving bounded handling for GPU-written data.
- [PR #10](https://github.com/deucebucket/shadPS4/pull/10) completed the first graffiti stencil and reached controllable fish cannery gameplay with correct stencil behavior, stereo Deck output, controller-pose helpers, and repeatable foreground capture.
- [PR #13](https://github.com/deucebucket/shadPS4/pull/13) added title-scoped CPU affinity. Separating `Game:Main`, `shadPS4:GpuComm`, and workers improved the same foreground scene without global governor, SMT, power-limit, or root changes.
- The known-good 60-second cannery baseline above was retained as the current comparison point.

### 2026-08-21 — runtime detection, source sync, and failed readback A/B

- [PR #18](https://github.com/deucebucket/shadPS4/pull/18) merged reusable Steam Deck and Gamescope detection. Deck-only scheduling policy is now gated on actual host detection, and every run records its detection source.
- [Issue #17](https://github.com/deucebucket/shadPS4/issues/17) closed with the runtime detector merge.
- The async hot-writeback prototype produced a **71.1% mean-FPS regression** in foreground Gamescope. It was disabled, not promoted, and documented above.
- [PR #16](https://github.com/deucebucket/shadPS4/pull/16) is open with a clean current upstream GPU source delta and is pending completion of local build validation.

## Current work map

| Workstream | State | Notes |
|---|---|---|
| [Milestone #4](https://github.com/deucebucket/shadPS4/issues/4) | Open | Overall playable, measurable Deck target |
| [Precise readbacks #11](https://github.com/deucebucket/shadPS4/issues/11) | Open | Primary measured performance blocker |
| [Growable GFX command storage #2](https://github.com/deucebucket/shadPS4/issues/2) | Open; branch preserved | Prevent fixed copied-command-buffer ceilings |
| [Compressed-image negotiation #3](https://github.com/deucebucket/shadPS4/issues/3) | Open; branch preserved | Portability/capability fallback work |
| [Vulkan allocation context #5](https://github.com/deucebucket/shadPS4/issues/5) | Open; branch preserved | Better evidence before an allocation failure |
| [Buffer-cache GC PR #6](https://github.com/deucebucket/shadPS4/pull/6) | Merged | Safe LRU traversal and reclamation |
| [Runtime detection PR #18](https://github.com/deucebucket/shadPS4/pull/18) | Merged | Steam Deck/Gamescope detection and evidence |
| [Clean source-sync PR #16](https://github.com/deucebucket/shadPS4/pull/16) | Open | Pending local build validation |

### RR — Really Readable rundown

- **What happened:** finished fixes are merged, risky unfinished branches remain isolated, and the central milestone/readback issues stay open.
- **What it means:** experimental code cannot silently replace the working Deck build.
- **Why:** separate branches let one idea be compiled and measured without mixing its result with another idea or losing the known-good baseline.
- **What the next test proves:** each branch must independently compile, preserve correctness, and show a measurable benefit before it is merged.

### Why the fork can still show “one commit behind”

The fork intentionally does not import one upstream ancestry commit whose commit-message metadata does not meet this fork's history requirements. PR #16 applies the equivalent current GPU source delta as a clean fork commit. Therefore GitHub's ancestry counter can still report one commit behind even when the five affected source files are synchronized. Source equality and commit ancestry are different checks.

## Next steps

### RR — Really Readable rundown

- **What happened:** the failed prefetch attempt was rolled back, leaving a clear next sequence: validate source, publish evidence, then measure readbacks directly.
- **What it means:** the next optimization will be chosen from observed counts rather than guesswork.
- **Why:** a **scheduler completion** forces the emulator to wait until queued GPU work finishes. Counting those waits and the bytes downloaded reveals whether many small readbacks or a few large ones dominate.
- **What the next test proves:** it will show whether repeated reads can safely share work without returning stale PS4-visible data.

1. Complete the clean local build and merge [PR #16](https://github.com/deucebucket/shadPS4/pull/16) after validation.
2. Synchronize the validated source into `deck-second-son` through the fork's normal PR flow.
3. Publish the retained screenshots, measurement windows, and benchmark notes as a source-repository evidence change.
4. Add low-frequency counters for precise readback requests, bytes downloaded, repeated-page classification, and forced scheduler completions.
5. Use those counters to choose the next optimization; avoid adding another submit-path fence or wait without proof that it reduces synchronous completion cost.

## How to reproduce benchmarks

Use the fork's [`deck-second-son`](https://github.com/deucebucket/shadPS4/tree/deck-second-son) branch and keep the game visible in Steam Gaming Mode / Gamescope throughout the run.

1. Launch through the title-scoped foreground Deck wrapper with MangoHud logging enabled. Do not compare a hidden desktop run against a Gamescope run.
2. Load the same cannery save, face the same scene, and let shaders and the scene settle before selecting a measurement window.
3. Capture evidence with [`deck_tools/capture_second_son.sh`](https://github.com/deucebucket/shadPS4/blob/deck-second-son/deck_tools/capture_second_son.sh): `overlay` uses the emulator screenshot hotkey; `gamescope` uses the compositor screenshot hotkey.
4. Retain the complete timestamped run directory and MangoHud CSV. A comparison window should record its start/end or its alignment to the retained screenshot.
5. Summarize a run with [`deck_tools/summarize_mangohud.py`](https://github.com/deucebucket/shadPS4/blob/deck-second-son/deck_tools/summarize_mangohud.py):

   ```console
   python3 deck_tools/summarize_mangohud.py /path/to/timestamped-run
   ```

6. Report the exact source commit, binary hash, scene/save, sample count, mean/median/low FPS, frame-time tails, CPU/GPU load, temperatures, screenshot, and final keep/reject decision.

### RR — Really Readable rundown

- **What happened:** every comparison uses the same visible scene, saved state, capture route, and measurement format.
- **What it means:** two results can be compared without confusing a different scene or hidden launch path for an emulator improvement.
- **Why:** **CPU load** reports processor work, **GPU load** reports graphics-processor work, and MangoHud records both beside FPS and frame time. A screenshot proves what was visible; its SHA-256 hash is a fingerprint proving which exact image was measured.
- **What the next test proves:** repeating the method shows whether a result survives another run instead of being a one-time fluctuation.

## Dev-log update standard

This page is a living engineering log. Each material foreground test should add:

- an `RR — Really Readable rundown` answering what happened, what it means, why, and what the next test proves;
- date, branch/commit, binary hash, and run-bundle identifier;
- scene, configuration, duration, and sample count;
- screenshot plus raw-evidence hash;
- FPS, frame-time, utilization, thermal, and memory results available for the run;
- visual/audio/control observations;
- a clear decision: retained, rejected, reverted, merged, or still under test.

Both improvements and regressions stay visible so later work is measured against the actual known-good state.
