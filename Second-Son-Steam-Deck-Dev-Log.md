# inFAMOUS Second Son — Steam Deck and Bazzite Dev Log

Last updated: **2026-08-24, 8:51 PM CDT**

## Submission-side stream-bound recorder — issue #153 / PR #139 — 2026-08-24, 8:51 PM CDT

### RR — Really Readable rundown

- **What happened — Proven:** commit
  [`e7c03042`](https://github.com/deucebucket/shadPS4/commit/e7c03042) moves unchanged stream-bound
  detection off every high-frequency `StreamBuffer` commit and performs it once when the scheduler
  assigns the exact Vulkan submission tick. The coherent path stays inline, the non-coherent flush
  remains intact, and ring wrap resets the recorder after recording the old region.
- **Correctness — Proven:** the focused stream-watch suite passes 5/5, the atomic-reader-lock suite
  passes 5/5, the complete Deck suite passes 143/143, whitespace checks pass, and the complete
  optimized Linux executable links with `-O2 -g -DNDEBUG`.
- **Runtime safety — Proven:** exact committed binary SHA-256
  `68d12a41294bd56caaf0117c4583f4cae821a58a7303221d1adf3d6508c53f7c` embeds
  `v.0.18.0-237-ge7c03042`. Its isolated smoke preloaded 633 pipelines, compiled/regenerated
  nothing, exited 0, and left the live title profile unchanged.
- **Profiler result — Proven:** the warm baseline placed 219/1,362 GpuComm hardware-cycle samples
  (16.08%) in the old `StreamBuffer::Commit` leaf, including 218 at its per-commit bound
  accumulation. The candidate captured 1,373 GpuComm samples with zero in the old Commit,
  non-coherent slow path, or recorder leaf. Both profiles lost zero samples.
- **Performance boundary — Proven:** two warm controls averaged 29.07 post-load guest FPS and two
  candidates averaged 29.57 (+1.72%). Median remained about 30 FPS and p95 about 50 ms. A sensor
  glitch in one control and a single candidate FPS outlier reject mean-frame-time and dramatic
  throughput claims.
- **Why — Inference:** the targeted hot instruction is conclusively gone. The small FPS direction
  supports retaining the cleanup but is not whole-game performance proof.
- **Next / blocker — Unknown:** all runtime evidence is from the intro/crash-site workload before
  the city. City traversal, crowds, combat, smoke/particles, rapid camera movement, cutscenes, and
  longer play remain unmeasured. The next profile must come from that heavier workload.

| Gate | Baseline | Candidate | Result |
|---|---:|---:|---|
| GpuComm hardware-cycle samples | 1,362 | 1,373 | Zero lost |
| Old per-commit leaf | 219 (16.08%) | 0 | Removed |
| Post-load mean guest FPS | 29.07 | 29.57 | +1.72%, directional |
| Post-load median / p95 | about 30 / 50 ms | about 30 / 50 ms | Neutral |
| Focused stream / Deck tests | — | 5/5 / 143/143 | Passed |

The [public aggregate receipt](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260824-stream-bound-recorder-proof.txt)
contains the source and disassembly boundary, test/build gates, exact binary hash, isolated smoke,
hardware profiles, warm bracket, outlier caveat, and intro-only claim boundary. It contains no
owned game bytes, cache contents, save data, virtual addresses, or private paths. Its SHA-256 is
`a93bc3cca819ab83cedaa2172bfc9493b3a4fe22599453cb7d831549f75843f1`.

## Shared-memory stream reservation — issue #152 / PR #139 — 2026-08-24, 8:10 PM CDT

### RR — Really Readable rundown

- **What happened — Proven:** the compute SharedMemory descriptor branch mapped and zeroed a
  Stream utility-buffer range, then bound it without `Commit()`. `Map()` does not advance the ring;
  `Commit()` advances it, flushes non-coherent writes, and records its submitted bound. Commit
  [`e54a96d9`](https://github.com/deucebucket/shadPS4/commit/e54a96d9) restores
  `Map → zero → Commit → bind`. Current upstream `main` at `7fb1a530` contains the same omission.
- **Correctness — Proven:** the focused source-contract test passes 1/1, the complete Deck suite
  passes 143/143, Python byte compilation/Ruff/whitespace pass, the Vulkan translation unit
  compiles, and the complete optimized Linux executable links with `-O2 -g -DNDEBUG`.
- **Runtime safety — Proven:** exact clean binary SHA-256
  `deeaab643a1efc28f44acc03f0602fde7a83f368e86ce2831e0a5075ad47d3aa` embeds
  `v.0.18.0-235-ge54a96d9`. Its isolated Second Son smoke preloaded 615 pipelines with zero
  graphics/compute/guest shader compiles, zero regenerations, exit 0, and an unchanged live profile.
- **Title boundary — Proven:** a temporary, uncommitted first-hit probe recorded zero SharedMemory
  fallback binds in the 25-second loaded scene. The probe was removed, and rebuilding restored the
  exact clean binary hash.
- **Why — Inference:** missing `Commit()` can let a later reservation reuse lowered shared-memory
  storage before submission and can omit a non-coherent flush. Restoring the contract is correct,
  but this bounded title scene provides no evidence of a Second Son visual or performance effect.
- **Next / blocker — Unknown:** other scenes may exercise the fallback. Interactive traversal,
  combat, and cutscenes remain necessary before making a whole-game activation claim. Resource
  binding and driver work remain the active performance-attribution lane.

| Gate | Result |
|---|---:|
| Focused source contract | 1/1 passed |
| Complete Deck suite | 143/143 passed |
| Optimized Linux build | Passed |
| Warm pipelines / new compiles | 615 / 0 |
| Exit / live-profile mutation | 0 / none |
| Loaded-scene fallback hits | 0 |

The [public aggregate receipt](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260824-shared-memory-stream-commit-proof.txt)
contains the source/upstream proof, build and test gates, exact binary hash, isolated smoke, negative
activation probe, and claim boundary. It contains no owned game bytes, cache contents, save data,
virtual addresses, or private paths. Its SHA-256 is `b8ff529243a228f23df92842dbfcb8d5f781e03d2509c6aabcc622ec133949cc`.

## Pending stream-bound flag — issue #151 / PR #139 — 2026-08-24, 7:53 PM CDT

### RR — Really Readable rundown

- **What happened — Proven:** commit
  [`fbc64ee1`](https://github.com/deucebucket/shadPS4/commit/fbc64ee1) keeps the StreamBuffer offset
  authoritative at submission and reduces the pending helper to one flag. Candidate assembly
  removes the duplicate 64-bit upper-bound store and avoids rewriting an already-set pending flag.
- **Correctness — Proven:** the focused lock/watch suite passes 9/9, the complete Deck suite passes
  142/142, and the optimized Linux executable links. The candidate smoke/profile exits 0, preloads
  696 pipelines, compiles and regenerates nothing, and leaves the live title profile unchanged.
- **Performance boundary — Proven:** an alternating candidate-control-candidate-control bracket
  averaged 29.695 versus 29.205 post-load FPS (+1.68%) and 36.250 versus 36.840 ms mean frame time
  (-1.60%). Final-ten-second averages were 28.010 versus 27.890 FPS (+0.43%) and 36.660 versus
  36.845 ms (-0.50%); p95 remained neutral near 50 ms.
- **Counter-signal — Proven:** the hardware profile attributes 374/2,518 GpuComm samples (14.85%)
  to the shorter pending-flag branch versus 345/2,511 (13.74%) at the old pending-bound store. The
  redundant store is demonstrably gone, but no profiler-residency gain is claimed.
- **Why — Inference:** both alternating candidate legs beat their adjacent controls after load,
  which supports retaining this small hot-path cleanup. The delta is not large enough for a
  material throughput claim.
- **Next / blocker — Unknown:** resource binding and driver work are the next CPU attribution
  candidates. Interactive traversal, combat, long-session, controller/touch/QTE, audio, game-speed,
  and texture activation remain open; none blocks another bounded Linux investigation.

| Gate | Submit-boundary control | Pending-flag candidate | Result |
|---|---:|---:|---|
| Hardware-cycle GpuComm samples | 2,511 | 2,518 | Zero lost |
| Concentrated pending leaf | 345 (13.74%) | 374 (14.85%) | No residency claim |
| Post-load mean guest FPS | 29.205 | 29.695 | +1.68% |
| Post-load mean frame time | 36.840 ms | 36.250 ms | -1.60% |
| Tail mean guest FPS | 27.890 | 28.010 | +0.43% |
| Focused / Deck tests | — | 9/9 / 142/142 | Passed |

The [public aggregate receipt](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260824-pending-stream-flag-proof.txt)
contains the code/assembly boundary, executable/profile hashes, four-run bracket, test gates, and
claim boundary. It contains no owned game bytes, cache contents, save data, virtual addresses, or
private paths. Its SHA-256 is `348f3eca7024fe6e36abfd531ae1b251bfbefc5b29b46f1ae3e477f7a3a26570`.

## Submit-boundary stream-watch batching — issue #150 / PR #139 — 2026-08-24, 7:32 PM CDT

### RR — Really Readable rundown

- **What happened — Proven:** a temporary runtime census measured 12,386,304 stream-buffer commits,
  of which 12,348,229 (99.69%) extended the same command-buffer watch. The upload buffer measured
  106,496 commits with 96,649 (90.75%) same-buffer extensions. Commit
  [`0155d645`](https://github.com/deucebucket/shadPS4/commit/0155d645) defers the final bound until
  the scheduler assigns the exact Vulkan submission tick. A ring-buffer wrap still records its
  pending bound before watch arrays are swapped, preserving the wait/flush invariant.
- **What it means — Proven:** the exact hardware-cycle profile no longer contains the old
  `CurrentTick()` or watch-vector leaf. Its remaining concentrated leaf is the pending-bound store
  at 345 of 2,511 GpuComm samples (13.74%). The exact binary is SHA-256
  `63fa0a0c815dbbd54eb169157c49bb8668fa8dcdc554219f6ae314f459ddae8d`, embeds
  `v.0.18.0-231-g0155d645`, exits 0, preloads 696 pipelines, compiles and regenerates nothing, and
  leaves the live title profile unchanged.
- **Performance boundary — Proven:** an alternating candidate-control-candidate-control bracket
  averaged 29.40 versus 29.16 post-load FPS (+0.82%) and 28.27 versus 28.15 tail FPS (+0.43%). Tail
  mean frame time improved from 36.42 to 36.24 ms (-0.49%); post-load mean frame time was noisy, and
  post-load/tail p95 remained effectively identical at 50.00 ms. This is retained as a bounded CPU
  efficiency change, not a material end-to-end FPS claim.
- **Correctness — Proven:** the four focused stream-watch tests cover same-tick coalescing, full
  storage, deferred final bounds, and retry after growth. Together with five atomic-lock tests the
  focused suite passes 9/9; the existing Deck suite passes 142/142; the portable optimized Linux
  target builds successfully.
- **Why — Inference:** the high-frequency path now stores only the latest bound, while exact tick
  assignment and vector growth happen once per submission. The small settled improvement is
  directionally consistent with less bookkeeping but remains close to run variance.
- **Next / blocker — Unknown:** the simple pending-bound store remains a concentrated leaf. Resource
  binding and driver work are the next CPU attribution candidates. Interactive traversal, combat,
  long-session, controller/QTE, audio, game-speed, and texture activation remain open; none blocks
  another bounded Linux investigation.

| Gate | Cursor-corrected control | Submit-batched candidate | Result |
|---|---:|---:|---|
| Hardware-cycle GpuComm samples | 2,516 | 2,511 | Zero lost |
| Concentrated stream-watch leaf | `CurrentTick()` 383 (15.22%) | pending store 345 (13.74%) | Timeline/vector work removed |
| Post-load mean guest FPS | 29.16 | 29.40 | +0.82% |
| Tail mean guest FPS | 28.15 | 28.27 | +0.43% |
| Tail mean frame time | 36.42 ms | 36.24 ms | -0.49% |
| Focused / Deck tests | — | 9/9 / 142/142 | Passed |

The [public aggregate receipt](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260824-submit-boundary-watch-proof.txt)
contains the executable/profile hashes, runtime census, four-run bracket, test gates, and claim
boundary. It contains no owned game bytes, cache contents, save data, virtual addresses, or private
paths. Its SHA-256 is `4697c3dc4de1ba4ed29c3ce17a4aaa72bd64188a690c0ffd6b8a122326057e42`.

## Stream-watch cursor correction — issue #149 / PR #139 — 2026-08-24, 6:45 PM CDT

### RR — Really Readable rundown

- **What happened — Proven:** software CPU-clock and hardware CPU-cycle profiles independently put
  `StreamBuffer::Commit` at 14.38% and 13.19% of warmed Second Son GpuComm samples. The cursor is the
  count of valid watches and points to the next free slot, but same-tick coalescing read that free
  slot instead of the last valid watch. Commit
  [`6c8cdfcf`](https://github.com/deucebucket/shadPS4/commit/6c8cdfcf) restores the intended
  one-watch-per-command-buffer invariant through a focused, standalone record helper. Current
  upstream `main` contains the same original off-by-one.
- **What it means — Proven:** same-tick commits extend the previous watch's upper bound, while a
  new scheduler tick appends one watch. The focused suite passes 2/2, the combined lock/watch suite
  passes 7/7, the existing Deck suite passes 142/142, and the portable optimized Linux executable
  builds successfully. The exact title profile exited 0, preloaded 696 pipelines, compiled nothing,
  regenerated no cache, lost no profiler samples, and left the live profile unchanged.
- **Performance boundary — Proven:** the candidate moved the concentrated cycle-sampling leaf to
  the adjacent `CurrentTick()` atomic load rather than eliminating the high-frequency path. Its
  four-run warmed bracket averaged 29.295 versus 29.180 post-load FPS (+0.39%; neutral) and 27.810
  versus 28.395 tail FPS (-2.06%). No performance improvement is claimed.
- **Why — Inference:** the correction removes redundant watch records and matches the wait-loop
  count invariant, but the per-commit scheduler tick read remains. The bracket does not justify a
  broader scheduling change.
- **Next / blocker — Unknown:** prove a safe way to reduce high-frequency tick/path work without
  weakening stream-buffer reuse synchronization. Interactive traversal, combat, long-session,
  controller/QTE, audio, game-speed, and texture activation remain open; none blocks the next
  bounded Linux investigation.

| Gate | Exact control | Cursor-corrected candidate | Result |
|---|---:|---:|---|
| Hardware-cycle GpuComm samples | 2,501 | 2,516 | Zero lost |
| Concentrated stream/tick leaf | 330 (13.19%) | 383 (15.22%) | Shifted, not removed |
| Post-load mean guest FPS | 29.180 | 29.295 | +0.39%; neutral |
| Tail mean guest FPS | 28.395 | 27.810 | -2.06% |
| Focused / combined / Deck tests | — | 2/2 / 7/7 / 142/142 | Passed |

The [public aggregate receipt](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260824-stream-watch-cursor-proof.txt)
contains exact executable and profiler hashes, the four-run bracket, test gates, and claim
boundary. It contains no owned game bytes, cache contents, save data, virtual addresses, or private
paths. Its SHA-256 is `e89d2aeeb7f38196059c2ca150e2c49217261cf52a86a5fbd1d2bf3e35743294`.

## Atomic VMA reader lock — issue #148 / PR #139 — 2026-08-24, 6:24 PM CDT

### RR — Really Readable rundown

- **What happened — Proven:** an exact warmed GpuComm profile attributed 274 of 297
  `pthread_mutex_unlock` samples to the read-only `StreamBuffer::Copy` fallback. The lock was the
  guest virtual-memory map's reader path, which entered a host mutex even without contention.
  Commit
  [`17859ca0`](https://github.com/deucebucket/shadPS4/commit/17859ca0) gives only that
  memory-manager lock an atomic reader fast path while preserving writer exclusion, reader-first
  admission, recursive readers, try-lock behavior, and the existing timed guest pthread
  implementation.
- **What it means — Proven:** the matched candidate profile reduced GpuComm
  `pthread_mutex_unlock` residency from 17.00% (297/1,747 samples) to 1.57% (35/2,232), a 90.8%
  normalized reduction. The focused lock suite passes 5/5, the existing Deck suite passes 142/142,
  sustained 8-reader/1-writer stress found zero invariant failures, and the portable optimized
  Linux executable builds successfully.
- **Performance boundary — Proven:** the exact alternating warmed bracket averaged 28.965 versus
  28.610 guest FPS after load (+1.24%) and 38.195 versus 38.700 ms mean frame time (-1.30%). The
  final tails were 27.95 versus 27.96 FPS and effectively identical in mean and p95 frame time.
  This is retained as a CPU-efficiency fix, not a material end-to-end FPS claim.
- **Why — Inference:** uncontended virtual-memory readers no longer serialize through a host
  mutex and condition-variable protocol. The small post-load movement is directionally consistent
  with that reduced overhead, but it remains close enough to run variance that the profiler proof
  is the primary acceptance signal.
- **Next / blocker — Unknown:** the candidate profile now places `StreamBuffer::Commit` at 14.38%
  of GpuComm samples. Its exact inline/assembly attribution must be proven before proposing another
  change. Traversal, combat, long-session, controller/QTE, audio, game-speed, and texture activation
  gates remain open; none blocks the next bounded Linux investigation.

| Gate | Exact control | Atomic-reader candidate | Result |
|---|---:|---:|---|
| GpuComm samples | 1,747 | 2,232 | Signal-safe profiles |
| `pthread_mutex_unlock` | 297 (17.00%) | 35 (1.57%) | -90.8% normalized |
| Post-load mean guest FPS | 28.610 | 28.965 | +1.24% |
| Post-load mean frame time | 38.700 ms | 38.195 ms | -1.30% |
| Tail mean guest FPS | 27.96 | 27.95 | Neutral |
| Focused / Deck tests | — | 5/5 / 142/142 | Passed |

The [public aggregate receipt](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260824-atomic-vma-read-lock-proof.txt)
contains the exact executable hashes, profile counts, four-run bracket, test gates, and claim
boundary. It contains no owned game bytes, cache contents, save data, virtual addresses, or private
paths. Its SHA-256 is `b15adbf7944bacc97adf2107165a8b525e4ec8f52d1133a123194917c9f444e5`.

## Persistent host tiling shader cache — issue #147 / PR #139 — 2026-08-24, 5:31 PM CDT

### RR — Really Readable rundown

- **What happened — Proven:** every fully warm Second Son launch still invoked glslang for the
  same ten host detilers. Commit
  [`a8f6e90d`](https://github.com/deucebucket/shadPS4/commit/a8f6e90dc3cb8b706a4368be818764b564ed0d32)
  now keys their SPIR-V by complete source, Vulkan stage, and ordered defines, validates the
  SPIR-V 1.3 header, and stores it in the existing compatible per-title shader database.
- **What it means — Proven:** the cold isolated run wrote ten host `.spv` entries. The matching
  warm run and final clean-commit smoke each loaded all ten and compiled none, while retaining
  676 preloaded guest pipelines, zero guest compilation/regeneration, clean exit status 0, and an
  unchanged live Steam profile.
- **Why — Inference:** the old in-process `TileManager` arrays survived only until exit, so every
  launch repeated glslang work even with a complete guest pipeline cache. Persistence removes that
  deterministic launch/first-use work without changing Vulkan module or pipeline construction.
- **Performance boundary — Proven:** cold and warm post-load means were 27.36 and 27.15 FPS.
  This does not support a steady-state speed claim; the retained benefit is repeat compilation and
  first-use-stall removal.
- **Correctness proof — Proven:** the focused cache suite passes 2/2, the complete `deck_tools`
  suite passes 142/142, and the portable optimized Linux build links with
  `-O2 -g -DNDEBUG -march=x86-64-v3`. The exact clean-commit binary SHA-256 is
  `b2f3f71003aa23c416a21063d13326a6ce030ad210012e2769fcadc613c787ac`.
- **Next / blocker — Unknown:** controller gyro/accelerometer input, touch/QTE completion,
  traversal, combat, audio, game speed, long sessions, and a visually accepted texture replacement
  remain open. There is no blocker to continuing those bounded Linux lanes.

| Gate | Cold isolated run | Warm isolated run | Decision |
|---|---:|---:|---|
| Guest pipelines preloaded | 676 | 676 | Matched |
| Guest pipeline/shader compiles | 0 | 0 | Matched |
| Host tiling compiles | 10 | 0 | Removed on warm launch |
| Host tiling loads | 0 | 10 | Persistence proven |
| Cache regeneration | 0 | 0 | Compatible cache retained |
| Exit / live profile | 0 / unchanged | 0 / unchanged | Correctness passed |

The [public aggregate receipt](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260824-host-tiling-shader-cache-proof.txt)
contains the exact hashes, test gates, cold/warm counts, performance boundary, and privacy scope.
Its SHA-256 is `f2a0b8d0f6f3ae69ff9d5db3e1276f693e9e743ccf6164de94f28112f7523186`.
It contains no owned game bytes, cache contents, save data, virtual addresses, or private paths.

## Release/O3 and true Zen 3 builds rejected — issue #146 — 2026-08-24, 4:48 PM CDT

### RR — Really Readable rundown

- **What happened — Proven:** a clean local Linux Release build at revision `78d197f7` requested
  `-O3 -march=znver3 -mtune=znver3`. Effective-command inspection caught the repository's later
  `-march=x86-64-v3`, so the exact candidate was correctly classified as x86-64-v3 ISA with Zen 3
  tuning—not as a fully native Zen 3 binary.
- **What it means — Proven:** the compiler-only variant is safe but not worth deploying. A balanced
  C-A-A-C bracket averaged 26.882767 guest FPS for the accepted control and 27.050733 for the
  candidate, only +0.6248%. Every run exited 0, preserved the live profile, preloaded 633 pipelines,
  compiled zero guest pipelines/shaders, regenerated no cache, and recorded no fatal match.
- **True-native follow-up — Proven:** a hashed benchmark-only compiler launcher then placed
  `-march=znver3 -mtune=znver3` last without changing shared source. After longer warm-ups expanded
  the scene seed to 676 pipelines, a second C-A-A-C bracket measured 26.662300 control versus
  26.534533 native guest FPS, **−0.4792%**. All four final legs exited 0, compiled nothing, preserved
  the live profile, and recorded no fatal match.
- **Why — Inference:** O3 and host-specific scheduling do not materially relieve this scene's two
  serialized hot threads. A separate ten-second CPU census measured `shadPS4:GpuComm` at 93.5% of
  one logical core and `Game:Main` at 92.1%; the RTX 3090 and its 24 GB VRAM are not the measured
  ceiling here.
- **Profiler correction — Proven:** a later ptrace attempt against `Game:Main` is rejected. Attach
  and detach disturbed the emulator's intentional SIGSEGV memory-tracking path and created an
  artificial apparent stall. No hotspot claim is taken from that run.
- **Decision — Proven:** keep the accepted persistent-read-reuse binary as Steam's target. Both
  compiler candidates are rejected, and [issue
  #146](https://github.com/deucebucket/shadPS4/issues/146) is closed not planned.
- **Next / blocker — Unknown:** signal-safe Game-thread attribution and host detiler first-use
  stutter remain useful CPU lanes. Interactive traversal/combat, controller/touch/QTE, audio, and
  long-session proof are still required. There is no blocker to continued local Linux work.

| Final-15 guest cadence | Run 1 | Run 2 | Mean |
|---|---:|---:|---:|
| Accepted control | 26.769333 | 26.996200 | 26.882767 FPS |
| Release/O3 + Zen 3 tuning | 27.012733 | 27.088733 | 27.050733 FPS |
| Difference |  |  | **+0.6248%** |

| True-native final-15 guest cadence | Run 1 | Run 2 | Mean |
|---|---:|---:|---:|
| Accepted control | 26.659733 | 26.664867 | 26.662300 FPS |
| Release/O3 + final Zen 3 target | 26.226333 | 26.842733 | 26.534533 FPS |
| Difference |  |  | **−0.4792%** |

The [public aggregate receipt](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260824-release-o3-tuning-checkpoint.txt)
records exact hashes, compiler-flag order, the balanced bracket, safety gates, CPU census, rejected
profiler evidence, decision, and claim boundary. It contains no owned game data, cache contents,
saves, virtual addresses, or private filesystem paths.

## CPU-hot write-page retention rejected — issue #145 — 2026-08-24, 3:35 PM CDT

### RR — Really Readable rundown

- **What happened — Proven:** after the page-protection census identified repeated write-watcher
  churn, a default-off prototype counted real protected CPU write faults per tracker page. At
  threshold 4 it retained promoted pages as writable and conservatively CPU-dirty only during
  GPU-read-only use; GPU-written uses restored the old watcher path first.
- **What it means — Proven:** the shortcut is incorrect for Second Son. The exact same executable's
  threshold-0 control reached the crash-site scene, produced 38 cadence intervals with no zero-FPS
  interval, averaged 26.388133 guest FPS over its final 15 intervals, and exited 0. Threshold 4
  started normally but then produced 14 consecutive 0-FPS intervals after the load transition;
  its final-15 mean collapsed to 3.410533 FPS.
- **Why — Inference:** those recurring write faults carry required transition or synchronization
  behavior beyond merely discovering CPU-dirty bytes. Conservatively re-uploading retained pages
  did not reproduce that behavior. The experiment proves the missing equivalence, not the exact
  omitted transition.
- **Correctness boundary — Proven:** both runs used the same 633-entry warm cache with zero guest
  pipeline/shader compiles, the same isolated save/profile, 1440p host output, 1080p guest source,
  Precise readbacks, and budget 128. The candidate's clean process exit only proves IPC teardown;
  it does not excuse the stopped guest.
- **Decision — Proven:** reject and remove the prototype without commit. Nothing was pushed to the
  branch, installed into Steam, or proposed upstream. [Issue
  #145](https://github.com/deucebucket/shadPS4/issues/145) is closed not planned.
- **Next / blocker — Unknown:** safe performance work must preserve every current page transition.
  Further work should attribute the remaining mutex/driver cost or reduce work above the tracker,
  rather than suppressing faults. There is no blocker to those read-only probes.

| Matched gate | Threshold 0 control | Threshold 4 candidate |
|---|---:|---:|
| Exact binary SHA-256 | `32b212d7…8d13` | `32b212d7…8d13` |
| Warm pipelines / new guest compiles | 633 / 0 | 633 / 0 |
| Cadence samples | 38 | 26 |
| Zero-FPS intervals | 0 | 14 consecutive |
| Final-15 mean guest FPS | 26.388133 | 3.410533 |
| Exit | 0 | 0 after frozen guest |
| Decision | retain current behavior | reject |

The [public aggregate receipt](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260824-hot-write-rejection.txt)
records the mechanism, exact hash, matched inputs, guest-cadence failure, decision, and claim
boundary. Its SHA-256 is
`db5da613e45601c19ca0cd66a17cad97363abf7ea5f135326b9dd1e4ad6cb412`. It contains no owned
game bytes, cache contents, saves, addresses, or private filesystem paths.

## Build-process correction — 2026-08-24, 3:35 PM CDT

- **What happened — Proven:** cleaning one generated revision object through Ninja expanded across
  the executable's dependency graph and triggered a full local rebuild.
- **What it means:** this was unnecessary build work, not a source or runtime regression. The build
  remained inside the 6 GiB bounded scope, and no emulator or second heavy job ran concurrently.
- **Correction:** do not use target-graph `ninja -t clean` for revision-stamp refreshes in this
  worktree. Preserve a known-good binary and use a narrow rebuild strategy that does not traverse
  dependency outputs.

## Bazzite confirms Linux `userfaultfd` rejection — issue #28 — 2026-08-24, 3:19 PM CDT

### RR — Really Readable rundown

- **What happened — Proven:** profiling the accepted 27.1-FPS candidate found the page manager
  repeatedly toggling 20 exact large memory ranges. That justified one isolated build of shadPS4's
  existing optional Linux `userfaultfd` backend. A missing standard syscall-number header was fixed
  locally only long enough to build and evaluate the dormant path.
- **What it means — Proven:** the backend is not a viable shortcut on this Bazzite desktop. The
  exact UFFD candidate preloaded all 633 pipelines but never reached the title's 1920×1080 buffer
  attribute call, buffer registration, or a guest cadence event. It produced only four idle
  compositor samples over 0.40 seconds at 0% GPU and exited through the outer timeout with status
  124.
- **Why — Inference:** this matches the earlier Steam Deck rejection in direction. The optional
  backend tracks write-protection faults, while Second Son's Precise readback path also relies on
  read watchers. This run proves the startup failure, but it does not by itself locate the exact
  kernel wait or establish that missing read tracking is the only cause.
- **Control proof — Proven:** the byte-identical accepted signal-tracking control used the same
  isolated save/profile, 1440p host output, 1080p guest source, budget 128, and warm cache. It
  preloaded 633 pipelines with zero guest compilation, registered two guest buffers, emitted 13
  cadence intervals—including 60.009, 57.039, and 36.399 FPS through startup/load—and exited
  cleanly with status 0.
- **Decision — Proven:** keep `ENABLE_USERFAULTFD=OFF`. The experimental executable was never
  installed into Steam, the normal build tree was rebuilt with the flag off, and the temporary
  header change was removed from the performance branch.
- **Next / blocker — Unknown:** a future page-fault backend would need equivalent read and write
  watcher semantics plus clean launch/load/exit proof before performance measurement. The current
  lane instead returns to the remaining mutex, resource-binding, and driver work. There is no
  blocker to continuing those bounded Linux experiments.

| Matched gate | UFFD candidate | Safe control |
|---|---:|---:|
| Binary SHA-256 | `a4e90a1c…886f2` | `02b2b43c…bdd26` |
| Warm pipelines / new guest compiles | 633 / 0 | 633 / 0 |
| Guest buffer registration | none | 2 × 1920×1080 |
| Guest cadence samples | 0 | 13 |
| Runtime samples | 4 idle samples / 0.40 s | 133 samples / 13.31 s |
| Exit | 124 timeout | 0 clean |
| Decision | reject | retain |

The [public aggregate receipt](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260824-userfaultfd-bazzite-rejection.txt)
contains the exact hashes, matched conditions, runtime milestones, decision, and claim boundary.
Its SHA-256 is `33a13c95f01b2ef016cabfc34e286c64e648a4a26b153a4ce4f7a6b8ea590be7`.
It contains no owned game bytes, cache contents, saves, virtual addresses, or private filesystem
paths. The Bazzite evidence was also appended to [issue
#28](https://github.com/deucebucket/shadPS4/issues/28#issuecomment-5400836386).

## Persistent clean-read reuse — issue #144 / PR #139 — 2026-08-24, 2:44 PM CDT

### RR — Really Readable rundown

- **What happened — Proven:** a temporary local-only census captured 7,405,568 small clean-read
  requests. 94.450068% belonged to repeating exact address/size pairs, and 78.634779% already had a
  live, in-bounds persistent buffer. Commit
  [`1973a2ee`](https://github.com/deucebucket/shadPS4/commit/1973a2eed62c5d9c99ba847bb04538103ce1c228)
  reuses that buffer only when its full CPU copy is current; writes, GPU-dirty, CPU-dirty,
  uncached, and out-of-bounds requests retain the old paths.
- **What it means — Proven:** two unchanged warm controls averaged 24.3972 guest FPS and two exact
  candidates averaged 27.1262 FPS over aligned final-15-second windows, an 11.1857% gain without
  lowering visual settings. All four runs preloaded 633 pipelines, compiled zero guest
  pipelines/shaders, exited 0, and reported no fatal or device-loss signal.
- **Why:** the old small-read fast path always copied through `StreamBuffer::Copy`, even when
  shader binding discovery had already created an identical current persistent buffer. That copy
  entered `CopySparseMemory` while the memory manager held the global guest-VMA shared lock.
- **Profiler proof — Proven:** same-interval raw instruction-pointer sampling moved the glibc
  mutex-unlock top PC from 20/80 control samples to 13/80 candidate samples, a 35% reduction;
  `CopySparseMemory` moved from 1/80 to 0/80. The separately profiled control/candidate pair
  measured 24.2925 versus 27.1955 guest FPS (+11.95%).
- **Correctness proof — Proven:** the exact optimized Linux executable is 657,949,288 bytes with
  SHA-256 `02b2b43cf7e59c70d0d1259f521292e0d84f35dbc1fdce7d33a76cbb1b3bdd26`.
  The complete `deck_tools` suite passes 142/142, the focused image-transition-cache suite passes
  2/2, and the optimized Linux executable links successfully.
- **What happens next — Unknown:** this unattended crash-site scene is now about 27 guest FPS,
  still far from 60 or 120. Candidate samples shifted toward page protection and the NVIDIA driver.
  Interactive traversal/combat/cutscene/input/QTE/audio/long-session correctness remains unproven,
  and the game still registers a 1920×1080 source buffer even under 8K host presentation.
- **Next / blocker:** attribute the newly exposed `mprotect` and driver work with another bounded
  local Linux experiment, then continue controller/QTE and texture-mod activation. There is no
  blocker to that next experiment.

| Evidence | Exact control | Exact candidate | Decision |
|---|---:|---:|---|
| Warm aligned final-15 mean, 2 runs/side | 24.3972 FPS | 27.1262 FPS | +11.1857%, keep |
| Profiled final-15 pair | 24.2925 FPS | 27.1955 FPS | +11.95% |
| Mutex-unlock top PC | 20/80 | 13/80 | −35% residency |
| `CopySparseMemory` top PC | 1/80 | 0/80 | Removed from sample |
| Guest pipeline/shader compilation | 0 | 0 | Warm state matched |
| Exit / fatal signal | 0 / none | 0 / none | Correctness gate passed |

### Evidence boundary

| Classification | Statement | Evidence |
|---|---|---|
| **Proven** | The exact candidate improves this warm scene from about 24.4 to 27.1 unique guest frames/s without lowering visual settings. | Four-run A/B bracket, exact candidate hash, warm-cache and health gates |
| **Proven** | The sampled CPU residence moved away from the redundant copy and its mutex traffic. | Same-interval 80-sample control/candidate pair |
| **Inference** | Avoiding copies under the guest-VMA lock is the principal cause of the gain. | 7.4-million-call aggregate plus repeated runtime and sampling deltas |
| **Unknown** | Whole-game performance and interactive correctness across traversal, combat, touch/QTE, audio, cutscenes, and long sessions. | Unattended launch does not exercise those paths |

The public [plain-text receipt](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260824-persistent-read-reuse-proof.txt)
contains the aggregate census, invariant, exact binary hash, four-run measurements, sampler result,
tests, and claim boundary. Its SHA-256 is
`47df6e201c0a228dfca6294d213858918130171abd7570021efb40e5e0f03246`. The probe was removed
before commit, and the receipt contains no owned game bytes, cache contents, save data, private
paths, or virtual addresses. The separately proven 8K/120 output remains a host-presentation stress
test, not a native-8K or 120-FPS gameplay claim.

## Repeated partial-image transition cache — issue #143 / PR #139 — 2026-08-24, 2:00 PM CDT

### RR — Really Readable rundown

- **What happened — Proven:** a local-only census found 410,165 calls through split
  per-subresource image state in 40 seconds; 402,366 (98.10%) emitted no Vulkan barrier. Two
  unchanged ranges alone caused about 398,000 scans, including one through 12,288 state entries.
  Commit [`814fe78e`](https://github.com/deucebucket/shadPS4/commit/814fe78ef6ee29aace6ecc66dc7e566b8f2a475d)
  caches the last satisfied non-write partial transition behind an exact
  range/layout/access/generation proof.
- **What it means — Proven:** three unchanged warm controls averaged 20.8396 guest FPS and three
  candidates averaged 24.0336 FPS over aligned final-15-second windows, a 15.33% gain. With the
  finalized code and per-second system telemetry, bracketing controls averaged 20.6611 FPS versus
  24.2521 FPS for the candidate, a 17.38% gain without lowering visual settings.
- **Why:** repeated texture bindings were walking every mip/layer simply to rediscover that an
  identical read transition was already satisfied. Any state mutation now changes the generation;
  writes never take the shortcut, and full-resource or copied-backing replacement invalidates it.
- **Correctness proof — Proven:** the exact final executable SHA-256 is
  `487caf5b724448a5facccb391463fed64c289d82ac40225467e9456b92619bad`. The complete local
  `deck_tools` suite passes 142/142 and the focused cache suite passes 2/2. Every accepted runtime
  preloaded 633 pipelines, compiled zero guest pipelines/shaders, exited 0, and reported no fatal,
  assertion, device-loss, or core-dump signal.
- **Profiler proof — Proven:** `Image::GetBarriers` was the top GpuComm frame in 7/80 exact-control
  samples and 1/80 exact-final samples, an 85.7% residency reduction. The final profiled run held a
  24.1839 FPS final-15 mean; the remaining sampled hit is expected when a real mutation invalidates
  the proof.
- **Visual proof — Proven:** the focus-independent screenshot below came from the exact final
  binary at 40 seconds. It is a 2560×1440 post-scale capture with a visible 24 FPS / 40.8 ms HUD;
  that run averaged 24.1451 FPS over its final 15 seconds and exited cleanly.
- **What happens next — Unknown:** this unattended crash-site scene is faster but still nowhere
  near 60 guest FPS. Current samples move the remaining CPU-side target into buffer acquisition,
  memory protection, mutex traffic, resource binding, and shader specialization. Interactive
  traversal/combat/input/QTE/audio/long-session validation is still required.

![Exact final partial-image transition cache proof at 24 FPS](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260824-image-transition-cache-proof.png)

| Evidence | Unchanged control | Exact final candidate | Decision |
|---|---:|---:|---|
| Warm aligned final-15 mean, 3 runs/side | 20.8396 FPS | 24.0336 FPS | +15.33%, keep |
| Final telemetry bracket | 20.6611 FPS | 24.2521 FPS | +17.38%, keep |
| GpuComm `Image::GetBarriers` top frame | 7/80 | 1/80 | −85.7% residency |
| Guest pipeline/shader compilation | 0 | 0 | Warm state matched |
| Exit / fatal signal | 0 / none | 0 / none | Correctness gate passed |

### Evidence boundary

| Classification | Statement | Evidence |
|---|---|---|
| **Proven** | The exact final binary preserves the shown rendering while removing most measured redundant transition scans. | Hash-bound screenshot, exact binary, focused tests, runtime health |
| **Proven** | This scene improves from about 20–21 to about 24 guest FPS under valid warm comparisons. | Three-run A/B aggregate and final telemetry bracket |
| **Inference** | Other scenes/titles with the same repeated read-transition pattern should benefit. | The mechanism is title-independent, but only CUSA00223 is measured here |
| **Unknown** | Whole-game performance, interactive correctness, and the next safe buffer/memory optimization. | Unattended launch is not traversal/combat/long-session proof |

The public [plain-text receipt](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260824-image-transition-cache-proof.txt)
contains the exact invariant, hashes, run selection, measurements, tests, and claim boundary. Its
SHA-256 is `9e3f2bdfd06fc5a5ced4828896b2fc725366bfbef9b270239559abade54aa890`. The screenshot is
9,979,652 bytes with SHA-256
`04544b4fe163854ee29ea7533d1c05a597f0d10a6bfbe9de700ff816c8cfe361`. Neither artifact
contains owned binaries, cache contents, save data, or private paths. This milestone does not claim
native 4K/8K rendering, 60 FPS gameplay, or 120 FPS gameplay.

## Project-local warm pipeline cache — issue #142 / PR #139 — 2026-08-24, 1:09 PM CDT

### RR — Really Readable rundown

- **What happened — Proven:** the isolated Bazzite runner had been copying the live Steam-profile
  cache into every disposable run. The local branch binary rejected that profile as incompatible,
  then repeatedly rebuilt 449 graphics and 181 compute pipelines plus 817 guest shaders. Commit
  [`3c9d22a9`](https://github.com/deucebucket/shadPS4/commit/3c9d22a9880ccd596d671615c7f625a3ed4df822)
  now prefers a hash-sealed project-local cache and atomically promotes only a complete cache from
  a clean isolated capture. Steam's live shadPS4 profile remains read-only.
- **What it means — Proven:** in the two-launch end-to-end proof, launch 1 promoted 633 pipelines
  and launch 2 automatically selected `project-warm-cache`. Both preloaded all 633 and compiled zero
  guest graphics pipelines, compute pipelines, or shaders. The real 2,274-file source and promoted
  cache matched SHA-256 `372274736caa42a9c06c1a8910a429ef8471f33a7a0d2462d4d4c7c73a4094c2`.
- **Why:** pipeline compatibility includes the tested binary/system profile. A disposable capture
  can safely learn a compatible cache, but that work was previously thrown away instead of becoming
  the next isolated run's read-only seed.
- **Correctness proof — Proven:** both bounded launches exited 0 and recorded the live profile
  unchanged. Eight focused tests reject incomplete, symlinked, and mid-copy-mutated candidates;
  the full local Deck-tool suite passes 140/140. A cache with no new pipeline keys is not rewritten.
- **Negative experiment retained — Proven:** a separate lock-free clean-region summary was rejected
  and fully reverted. Across eight matched warm runs, the final five-second means were 21.7300 FPS
  control versus 21.7400 candidate, while the candidate still sampled the same mutex 20/80 times
  versus 18/80 control. The hot regions are genuinely GPU-dirty; no commit or performance claim was
  kept.
- **What happens next — Unknown:** cache persistence removes repeat launch compilation but does not
  raise steady loaded throughput, which remains about 20–22 guest FPS in this unattended scene.
  The next code gate is the measured `Image::GetBarriers`/transition path and genuinely dirty
  `ObtainBuffer` synchronization, followed by interactive traversal/combat/input/audio validation.

| Result | Control / old behavior | Accepted behavior | Decision |
|---|---:|---:|---|
| Guest pipeline compiles | 630 per incompatible cold run | 0 after 633-pipeline preload | Keep project cache |
| Guest shader compiles | 817 | 0 | Keep project cache |
| Worst observed startup hitch | about 1.55 s | 116.62 ms | Startup win only |
| Live Steam profile | unchanged | unchanged | Isolation passed |
| Dirty-region lock candidate, final 5 s | 21.7300 FPS | 21.7400 FPS | Reject as noise |

### Evidence boundary

| Classification | Statement | Evidence |
|---|---|---|
| **Proven** | Compatible project cache selection and promotion work across two real launches. | Exit-0 manifests, pipeline summaries, and identical cache digest |
| **Proven** | No guest pipeline/shader compilation occurred after the compatible preload. | Two summaries: 633 preloaded; all three compile counts zero |
| **Proven** | The clean-region locking candidate did not remove the hot mutex or produce a final-bin gain. | Eight-run A/B aggregate plus two 80-sample stack profiles |
| **Inference** | Normal future captures should avoid the measured repeat compilation stall after one compatible run. | Same binary/profile selects the promoted cache automatically |
| **Unknown** | Whether `Image::GetBarriers`, dirty-region tracking, or another GPU-command cost is the best next safe target. | Sampling identifies activity, not a behavior-preserving optimization |

The public [plain-text receipt](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260824-project-warm-cache-proof.txt)
contains the exact counts, hashes, run decisions, negative-result aggregate, and claim boundary without
owned game data or private filesystem paths. Its SHA-256 is
`b132bcbb6b397d227ff666c43f50840a8874855514b6263b1dc0d05536387c3b`. This milestone improves
launch consistency; it does not claim 4K/8K native rendering, 120 FPS gameplay, or higher steady
FPS.

## Filtered logging removed from the GPU hot path — issue #141 / PR #139 — 2026-08-24, 12:29 PM CDT

### RR — Really Readable rundown

- **What happened — Proven:** a GLIBC-versioned local probe found 255,269 and 256,727
  `pthread_getname_np` calls in two 27-second control runs. The calls came from log arguments that
  were evaluated even when the configured level filtered the message. Commit
  [`1f169375`](https://github.com/deucebucket/shadPS4/commit/1f169375a180be331337fdee31d0e9048dd040b5)
  checks `logger->should_log()` before evaluating those arguments. Both patched runs recorded only
  1,320 calls, a 99.48% reduction against the control mean.
- **What it means — Proven:** this was real work in Second Son's serialized GPU command lane. In
  an A/B/A/B sequence, MangoHud's final-ten-second mean changed from 21.67 and 21.12 FPS in the
  controls to 22.72 and 22.37 FPS in the candidates. The two-run averages are 21.395 versus 22.545
  FPS, a replicated 5.38% improvement without lowering graphics settings.
- **Why:** shadPS4 previously called `GetCurrentThreadName()` and formatted every message argument
  before spdlog rejected a Debug message under an Info threshold. Second Son can reach that path
  about 18,000–22,000 times per second while binding compressed fallback resources.
- **Correctness proof — Proven:** all four captures exited status 0 and left the live Steam profile
  unchanged. The exact-commit binary SHA-256 was
  `b2daafb47298d930c75cb72100e883d4af0ad4853cdbfba65cda36a13c5f9407`; it identified branch
  `perf/second-son-fidelity-refresh` and commit `1f169375`. The focused logging test, all 78
  settings tests, and all 134 Deck-tool tests passed locally on Linux.
- **What happens next — Unknown:** the gain is useful but the loaded scene still settles around
  21–23 FPS. The next attribution gate is resource binding, buffer/texture-cache lookup and
  synchronization, page protection, and pipeline-key lookup. Precise-readback finish time is no
  longer large enough to explain the remaining frame.

| Run | Binary behavior | Final-10 mean | Thread-name calls | Exit / live profile |
|---|---|---:|---:|---|
| A1 | old control | 21.67 FPS | 255,269 | 0 / unchanged |
| B1 | logging gate | 22.72 FPS | 1,320 | 0 / unchanged |
| A2 | old control | 21.12 FPS | 256,727 | 0 / unchanged |
| B2 | exact `1f169375` | 22.37 FPS | 1,320 | 0 / unchanged |

## Bazzite fidelity ceiling: real 8K/120 output, fixed 1080p source — PR #139 — 2026-08-24, 11:38 AM CDT

### RR — Really Readable rundown

- **What happened — Proven:** draft [PR #139](https://github.com/deucebucket/shadPS4/pull/139)
  created exact 1440p, 4K, and 8K Vulkan swapchains, captured pre-scale and post-scale images
  without desktop focus, and measured host vblanks separately from unique guest flips. The
  optimized 8K/120 stress run peaked at 10.51 GB VRAM and 50% GPU load on the RTX 3090.
- **What it means:** the PC can afford 4K/120 and even 8K/120 output, but Second Son explicitly
  registers a 1920×1080 game buffer. After the save loads, this unattended crash-site scene settles
  near 18–20 unique guest flips/s at both 60 and 120 Hz. Larger/faster output is not native
  4K/8K or 120 FPS gameplay.
- **Why:** requested guest-display metadata, the title's actual registered buffers, the Vulkan
  swapchain, and the post-scale screenshot are now separate evidence. Requests labelled 720p and
  1080p both produced the same 1920×1080 pre-scale game image.
- **Clean capture exit — Proven:** [issue #140](https://github.com/deucebucket/shadPS4/issues/140)
  changes bounded runs to send shadPS4 `STOP` before removing Gamescope's nested surface. A
  35-second post-load run captured both image modes, exited status 0, closed play time/cache
  normally, avoided the Vulkan assertion, left no processes, and left the live profile unchanged.
- **What happens next — Unknown:** find and guard the game's real allocation/resolution path, test
  the v1.00 motion-blur candidate, attribute the approximately 20 FPS slow phase, and complete
  interactive controller/touch/QTE/audio/game-speed plus normal user-exit coverage.

![8K FSR+RCAS post-scale proof reduced to the 1440p host display](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260824-8k60-fsr-rcas-proof.png)

- Original post-scale capture: 7680×4320, SHA-256
  `f20693c4aa13cec2b5f48b2561d406b54f1bbf2eaed1f14714c4ea7b7f7a1e26`.
- Published 2560×1440 proof image: SHA-256
  `70cda11323637556b7b44d6140d97df4037ee31bf88b38089109e7f0f3f60c7b`.
- Exact tested executable: SHA-256
  `0d0741b6d2bf337db576e762f8008494cbff4bf0f0b5099bf565e4b87aa9190c` at
  [`fd44306c`](https://github.com/deucebucket/shadPS4/commit/fd44306c2f9fd19dd167a363966f002ac2dde4ff).

### Measured ceiling

| Profile | Actual game buffer | Actual swapchain | Host refresh | Loaded guest flips | Peak VRAM | Peak GPU |
|---|---:|---:|---:|---:|---:|---:|
| 1440p/60 FSR+RCAS | 1920×1080 | 2560×1440 | 60 Hz | about 20 FPS | 6.88 GB | 64% |
| 4K/60 FSR+RCAS | 1920×1080 | 3840×2160 | 60 Hz | about 19–20 FPS | 7.55 GB | 62% |
| 4K/120 FSR+RCAS | 1920×1080 | 3840×2160 | 120 Hz | about 19–20 FPS | 7.58 GB | 40% |
| 8K/60 FSR+RCAS | 1920×1080 | 7680×4320 | 60 Hz | about 18–19 FPS | 10.38 GB | 46% |
| 8K/120 FSR+RCAS | 1920×1080 | 7680×4320 | 120 Hz | about 18–19 FPS | 10.51 GB | 50% |

All FSR-on runs preloaded 636 pipelines and compiled zero runtime graphics, compute, or guest
shaders. A matched-camera 8K/60 plain-scaler control retained about 1.3–2.1% less grayscale edge
energy across four static-heavy crops after reduction to the 2560×1440 host display. This is a
directional sharpness measure, not a claim that FSR invents source detail.

### Current boundary

- **Proven:** exact output extents and refresh, title-owned 1920×1080 buffer registration, warm
  cache, timed screenshots, resource headroom, live-profile isolation, and graceful bounded
  capture exit.
- **Inference:** the loaded slow phase is not simple RTX 3090 saturation; real higher-resolution
  rendering needs a title patch/hook rather than another shadPS4 window-size override.
- **Unknown:** moving-image quality, controller/touch/QTE timing, audio, game speed, combat,
  cutscenes, longer sessions, motion-blur-patch quality, and normal user-requested exit.

The earlier `ErrorSurfaceLostKHR` occurred because `timeout` removed Gamescope's surface before the
emulator finished. The issue #140 candidate now asks shadPS4 to exit first and retains an outer
15-second fail-safe. No 4K, 8K, or 120 Hz setting has been promoted to the normal Steam profile.

## Bazzite readback-budget integration merged — PR #138 — 2026-08-24, 10:45 AM CDT

### RR — Really Readable rundown

- **What happened — Proven:** [PR #138](https://github.com/deucebucket/shadPS4/pull/138)
  promoted the measured 128-operation Precise-readback submit budget into the normal settings
  system and selected it only for the checked-in CUSA00223 Bazzite profile. The global default
  remains disabled, and an explicit environment value remains available for controlled A/B runs.
- **What it means:** the performance win is now reviewed and merged on
  `second-son/perfect-bazzite`, not dependent on a one-off shell environment. The same complete
  Linux executable loaded the same save with a warm 638-pipeline cache for both sides of the final
  comparison.
- **Why:** a Precise readback otherwise waits behind a large amount of earlier recorded Vulkan
  work. Submitting every 128 completed guest draw/dispatch operations lets that work start sooner
  without removing the readback, changing resolution, or lowering image quality.
- **What happens next — Unknown:** the remaining loaded-game frame time is still roughly 62 ms in
  this scene. Traversal, combat, longer sessions, every controller/QTE path, audio, and an exact
  clean user exit are still required. Issue #137 owns the controlled 720p/1080p/1440p/4K/8K and
  high-refresh matrix; 8K/120 FPS remain stress directions, not achieved results.

### Merge, build, and review proof

- Integration merge: [`8086ffb4`](https://github.com/deucebucket/shadPS4/commit/8086ffb4fe03d52597a85c5c0b4c69101b47ccdd).
- Feature commits: `9009b162`, `596323c4`, and review follow-up `eac734a2`.
- Review: approved with no blocking findings; environment-over-config precedence was clarified in
  the review follow-up.
- Build: coherent optimized Linux graph completed all 2,284 actions and linked a complete ELF
  against Fedora runtime libraries.
- Tests: 2/2 focused budget-setting tests, 76/76 complete settings tests, and 131/131 Second Son
  `deck_tools` tests passed. The PR-scoped clang-format-19 and Deck build-tools checks passed.
- Repository-wide REUSE remains red because 17 older files on the integration base lack metadata;
  this is recorded as existing repository debt, not represented as a passing check.

### Exact warm-cache comparison

Both 75-second runs used the same staged executable, isolated copy of the same live save/profile,
and the same warmed cache. Each preloaded 638 pipelines, compiled zero graphics/compute pipelines
and zero shaders, kept Precise readbacks enabled, and left the live Steam profile byte-for-byte
unchanged.

| Metric | Explicit budget 0 | Title-profile budget 128 | Change |
|---|---:|---:|---:|
| Post-load mean FPS | 13.02 | 17.59 | +35.1% |
| Tail mean FPS | 12.58 | 16.32 | +29.7% |
| Post-load mean frame time | 87.61 ms | 62.32 ms | −28.9% |

The public [plain-text receipt](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260824-bazzite-readback-title-profile-final.txt)
records the executable hash, run stamps, cache/compiler gates, metrics, and claim boundaries without
including owned game data.

The title-profile log records `Game-specific config used: true`, `GPU readbacksMode: 2`, and
`GPU readbackWorkSubmitBudget: 128`. The benchmark used the current heavier save location, so its
absolute FPS is lower than the earlier crash-site/cannery calibration; the paired delta, not a
cross-scene absolute number, is the valid claim.

### Current boundary

- **Proven:** the optimized source graph, settings behavior, title resolution, cache state, runtime
  configuration, matched performance delta, timeout shutdown, and live-profile isolation.
- **Inference:** earlier fully rendered proof plus unchanged quality settings makes a new visual
  regression unlikely, but this pair did not produce a new exact-candidate screenshot.
- **Unknown:** full-session visuals, user-driven traversal/combat, all spray/swipe/QTE states,
  subjective audio, clean in-game exit, meaningful texture replacement, owned v1.05+ behavior,
  native 1080p sharpness, and safe high-refresh behavior.

## Bazzite desktop integration milestone — 2026-08-24, 9:30 AM CDT

### RR — Really Readable rundown

- **What happened — Proven:** the dedicated `second-son/perfect-bazzite` integration line now
  contains merged compressed-texture compatibility, pipeline-cache recovery, and phase-aware
  performance evidence. A fully rendered Second Son scene was captured on the RTX 3090, and a warm
  cache preloaded 636 pipelines with zero runtime graphics, compute, or guest-shader compiles.
- **What it means:** rendering and cache correctness are no longer being confused with the remaining
  performance problem. A matched diagnostics-off A/B raised the post-load mean from 18.10 to 21.98
  FPS and the tail from 16.23 to 20.35 FPS by submitting accumulated GPU work earlier.
- **Why:** precise readback completion was waiting mostly on earlier commands in the current Vulkan
  command buffer. The measured GPU copy was only 9.84 ms in the instrumented control while the
  total finish averaged 1,468.558 ms. The command envelope accounted for roughly three quarters of
  that wait, so early non-blocking submits attack the measured backlog rather than reducing image
  quality.
- **What happens next — Unknown:** the 128-operation candidate is not accepted yet. It needs a
  coherent optimized build, screenshot A/B, traversal, combat, long-session, controller/QTE, and
  clean-exit validation. 120 FPS and 8K are aspirational stress targets only; no current result is
  represented as close to either target.

### Platform and source identity

- Host: Bazzite Linux; Ryzen 7 5800XT; NVIDIA RTX 3090 with 24 GB VRAM; 63 GB RAM; NVIDIA
  580.159.04.
- Repository: [`deucebucket/shadPS4`](https://github.com/deucebucket/shadPS4).
- Integration branch: `second-son/perfect-bazzite`.
- Merged integration head after this milestone's completed PRs: `9acf03b8`.
- Title: `CUSA00223`; owned local game version: v1.00.
- Testing policy: Linux/Bazzite local evidence is authoritative. Startup samples are excluded from
  gameplay claims, and an optimization must retain rendering, input, audio, and clean exit.

### Merged work

| Change | Result | Tracking |
|---|---|---|
| Negotiated compressed 1D Vulkan fallback | All tested BC variants rendered; fully rendered 1920×1080 crash-site screenshot; no corrupt cache promotion | [PR #133](https://github.com/deucebucket/shadPS4/pull/133) |
| Pipeline-cache regeneration | Warm profile preloaded 636 pipelines; measured phase compiled zero graphics, compute, or guest shaders | [PR #134](https://github.com/deucebucket/shadPS4/pull/134) |
| Phase-aware MangoHud evidence | Post-load and slow/tail phases can be compared without startup dilution | [PR #135](https://github.com/deucebucket/shadPS4/pull/135) |

![Fully rendered Bazzite crash-site proof](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260824-bazzite-compressed-1d-proof.png)

- Screenshot size: 4,969,832 bytes.
- Screenshot resolution: 1920×1080.
- Screenshot SHA-256:
  `ca036fc547f15d8bb60dec8083bb117cebb1500424bc04267d79afa0624f85a9`.
- Proven scope: PR #133's compressed-1D fallback renders this scene correctly.
- Not proven by this image: the later budget-128 performance implementation, 1440p/4K/8K output,
  whole-game correctness, or complete visual equivalence.

### Causal readback-budget evidence — issue #136

The same warm 636-pipeline profile was used for the diagnostics-off matched comparison, with zero
runtime shader compiles in either run.

| Metric | Budget 0 control | Budget 128 candidate | Change |
|---|---:|---:|---:|
| Post-load mean FPS | 18.10 | 21.98 | +21.4% |
| Tail FPS | 16.23 | 20.35 | +25.4% |
| Median slow-phase frame time | 66.65 ms | 49.99 ms | −25.0% |
| Approximate GPU load | 24–29% | 29–31% | more useful work issued |

Instrumented calibration produced the following results:

| Work-submit budget | Post-load FPS | Tail FPS | Mean finish time | Early submits |
|---:|---:|---:|---:|---:|
| 0 | 17.57 | 15.30 | 1,468.558 ms | 0 |
| 64 | 22.20 | 20.71 | 136.159 ms | 8,347 |
| 128 | 22.31 | 20.61 | 203.630 ms | 3,553 |
| 256 | 22.52 | 20.52 | 260.106 ms | 1,737 |

Budget 128 is the current candidate because it preserves the same measured FPS tier as budget 64
with fewer than half as many extra submits. It is tracked in [issue
#136](https://github.com/deucebucket/shadPS4/issues/136); it remains unmerged and unaccepted.

### Build and runtime truth

- **Proven:** the three directly changed Linux translation units compile independently.
- **Proven:** a direct partial link after changing the shared settings layout produced an immediate
  allocator failure because unchanged objects retained the old layout. This is an invalid mixed-ABI
  artifact, not evidence against the algorithm.
- **Proven:** the invalid partial binary was replaced with the last-known-good merged runtime. No
  emulator process remains active.
- **Unknown:** whether the final implementation should use a central per-title setting or the
  already validated title launcher selector. That choice must minimize rebuild risk while keeping
  the optimization explicit and reproducible.

### Input, updates, and modding

- **Input — Proven:** synthetic spray and swipe helpers are retained in the integration line.
- **Input — Unknown:** every touchpad direction and later QTE has not yet been exercised. The user
  path needs a controller matrix covering taps, directional swipes, spray shaking, aiming, and
  forced prompts before input is called complete.
- **Update — Unknown:** the owned local dump is v1.00. An owned v1.05+ or v1.07 update is not
  installed or validated. Public compatibility reports do not substitute for testing the user's
  own update. Follow [issue #112](https://github.com/deucebucket/shadPS4/issues/112).
- **Visuals — Unknown:** the motion-blur/sharpness lane needs controlled screenshots and pacing
  measurements before changing the profile. Follow [issue
  #113](https://github.com/deucebucket/shadPS4/issues/113).
- **Modding — Proven tooling:** guarded XPPS probe/extractor/type/classifier tooling, DDS export,
  round-trip checks, and receipt-gated overlays exist in the repository.
- **Modding — Unknown activation:** a meaningful replacement texture has not yet been visually
  proven in gameplay. Texture work remains isolated from owned game bytes and must fail closed.

### Next gates

1. Land a coherent implementation for issue #136 and run the smallest complete Linux build needed
   to rule out shared-header ABI mismatch.
2. Verify the exact candidate through the Steam-profile-compatible launch path with render capture,
   traversal, combat, long-session, controller/QTE, audio, and clean-exit evidence.
3. Profile the remaining ~50 ms slow phase and pursue additional synchronization and frame-pacing
   wins without reducing resolution or image quality.
4. Run controlled native-resolution, scaling, anti-aliasing, sharpening, motion-blur, and higher
   output-resolution comparisons. Treat 8K as a stress experiment and 120 FPS as a long-term ceiling,
   never as an unsupported claim.
5. Prove one meaningful texture replacement end to end, then document a safe user-facing mod flow.
6. Validate an owned current game update when available and repeat scene/interaction/performance
   coverage before generalizing any v1.00 result.

Umbrella tracking remains [issue #108](https://github.com/deucebucket/shadPS4/issues/108). This
milestone is intermediate; the continuing objective is exceptional Bazzite performance, visual
fidelity, controller completeness, stability, and safe modding.

## Status at a glance

The game now reaches visually correct, controllable gameplay inside the fish cannery through the visible Steam Gaming Mode / Gamescope path. Geometry, lighting, the scene, and UI are present in the retained baseline capture.

The normal `inFAMOUS Second Son (shadPS4 Deck)` Steam shortcut and runtime-profile routing remain correct. Corrective PR #82 makes the bounded `budget256` early-submit profile independent from phase-timing diagnostics; PR #86 adds off-by-default lock-class attribution; PR #88 retains an off-by-default sleep-queue yield selector.

The game is still **not playable**. Issues #79/#81 are closed completed and PRs #80/#82 are merged. Corrected phase-off C-A-A-C evidence improved two-run average settled median FPS from 8.569275 to 10.012475 (+16.841565%). This is a stationary-cannery improvement around 10 FPS—not 30 FPS or whole-game proof.

Testing policy: game runs stay in foreground Gamescope, with timestamped screenshots and MangoHud data retained alongside each run. Build-only work may run unattended.

### RR — Really Readable rundown

- **What happened — Proven:** after every 256 successfully emitted guest draw/dispatch operations, the candidate submits accumulated Vulkan work without waiting. PR #82 moved that work tracking outside phase timing, then two phase-off pairs repeated the win.
- **What it means:** the stable profile can now use `budget256` while phase timing and envelope diagnostics stay off. Exact candidate accounting equals early-submit count × 256 operations.
- **Why:** an **early submit** sends a smaller GPU batch sooner, so a later precise readback inherits less unsubmitted backlog while retaining its normal synchronization and writeback path.
- **What the next test proves — Unknown:** a multi-scene A/B must show a practical speed or battery benefit before any nonzero sleep-queue yield threshold is selected; moving-camera, traversal, combat, and longer-session tests must still establish whether the early-submit profile generalizes.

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

## Deck runtime sync merged — PR #23 — 2026-08-21

### RR — Really Readable rundown

- **What happened — Proven:** [PR #23](https://github.com/deucebucket/shadPS4/pull/23) merged the current reviewed fork GPU changes into `deck-second-son` at [`2b7fe2825472553c8bae02dc6a402b11de88ddf7`](https://github.com/deucebucket/shadPS4/commit/2b7fe2825472553c8bae02dc6a402b11de88ddf7). The six-file conflict resolution retained the multi-buffer Precise-readback path.
- **What it means:** the Deck runtime is synchronized and later foreground descendant proof exists. [Issue #22](https://github.com/deucebucket/shadPS4/issues/22) is closed.
- **Why:** the merge carries current fork GPU work forward without discarding the title-specific correctness path. The pre-merge build proved compatibility; the later PR #24 run supplied the missing foreground proof.
- **What the next test proves:** PR #24's merged counters now show where the readback path spends time; this sync alone is still not claimed as a performance win.

### Current truth

| Class | Claim | Evidence |
|---|---|---|
| **Proven** | The six-file sync preserves the multi-buffer Precise-readback path and incorporates the current reviewed fork-main GPU changes. | Branch merge commit [`c6ed49224da6b249f9a090975c0ddd1b6ff97c0c`](https://github.com/deucebucket/shadPS4/commit/c6ed49224da6b249f9a090975c0ddd1b6ff97c0c), 68 insertions and 22 deletions |
| **Proven** | Static diff validation and the optimized-with-debug-symbols build completed successfully. | `git diff --check` passed; RelWithDebInfo build passed |
| **Proven** | The change entered `deck-second-son`. | PR #23 merged at `2b7fe2825472553c8bae02dc6a402b11de88ddf7`; issue #22 closed |
| **Proven** | A descendant reached correct foreground gameplay. | PR #24 evidence and screenshot below |

### Exact build evidence

- Repository: [`deucebucket/shadPS4`](https://github.com/deucebucket/shadPS4)
- Tracking: [issue #22](https://github.com/deucebucket/shadPS4/issues/22)
- Merged change: [PR #23](https://github.com/deucebucket/shadPS4/pull/23)
- Base: `deck-second-son`
- Head: `chore/sync-deck-runtime-upstream`
- Branch merge commit: `c6ed49224da6b249f9a090975c0ddd1b6ff97c0c`
- PR merge commit: `2b7fe2825472553c8bae02dc6a402b11de88ddf7`
- Diff: 6 files, 68 insertions, 22 deletions
- Conflict resolution: retained the multi-buffer Precise-readback path and added the current reviewed fork-main GPU changes
- Validation: `git diff --check` passed
- Build configuration: RelWithDebInfo; passed
- Binary size: 374,092,128 bytes
- Binary SHA-256: `f0e9d71027e3c7257fc54e26c28770bd933c5e01257bb5977ab01805b34af4cc`

Decision: merged after build validation. The later foreground descendant demonstrates compatibility and reachability, but the source sync itself remains a **compatibility change, not a measured performance win**.

## Readback instrumentation merged and foreground-proven — PR #24 — 2026-08-21

### RR — Really Readable rundown

- **What happened — Proven:** [PR #24](https://github.com/deucebucket/shadPS4/pull/24) merged precise-readback measurement into `deck-second-son` at [`1fe67033b27281e9b82d847d1e67fdc33fb22a36`](https://github.com/deucebucket/shadPS4/commit/1fe67033b27281e9b82d847d1e67fdc33fb22a36). Its exact foreground run reached controllable cannery gameplay with correct lighting/materials, Delsin, UI, Deck controls, and 48 kHz stereo.
- **What it means:** the game can stay visually correct while the emulator counts the readback work that is blocking progress. The 6.60 FPS median remains unplayable.
- **Why:** **readback amplification** compares the bytes the host actually downloads with the bytes the emulated game requested. A later interval moved more than 14 MiB for a 1 KiB request total, showing that the broad correctness window copies far more data than the guest asks for directly.
- **What the next test proves:** window-size A/B results below test whether simply shrinking that broad window reduces total waiting without creating too many separate requests.

![Merged readback instrumentation in foreground gameplay](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-readback-pr4249-foreground.png)

### Exact build and foreground evidence

- Tracking: [issue #21](https://github.com/deucebucket/shadPS4/issues/21), closed
- Merged PR: [#24](https://github.com/deucebucket/shadPS4/pull/24)
- Rebased head: `4249bd88c5ad54e0c406fe1f75bc9a9ddca4f26d`
- Merge commit: `1fe67033b27281e9b82d847d1e67fdc33fb22a36`
- Diff: 5 files, 501 insertions, 8 deletions
- Readback parser tests: 2/2 passed
- Binary: 374,167,128 bytes
- Binary SHA-256: `675c85f552f62e6c0040eec2d9a1198cbd690158ab3379754101ba414ff10a6f`
- Exact run: `/home/deck/Games/shadPS4-second-son/runs/20260821-103357-fork`
- Samples: 496
- Median FPS: **6.60**
- Median frame time: **151.61 ms**
- Median CPU load: **50.18%**
- Median GPU load: **76%**
- Screenshot: [PNG evidence](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-readback-pr4249-foreground.png), 2,107,764 bytes
- Screenshot source: `/home/deck/Games/shadPS4-second-son/steam-evidence/20260821-readback-pr4249-foreground.png`
- Screenshot SHA-256: `b2bc55cbad16bec5f907c411a9362e14c6c7561def7a824e78d156b32fe3a23c`

Example later 128-request interval: 87 writes and 41 reads; 14,513,536 bytes downloaded from 1,024 guest-requested bytes; 1,068.807 ms finish time over 3,311.422 ms wall time; 32.3% finish share; 14,173.4× amplification. This interval is a diagnostic example, not a whole-run average.

## Readback-window A/B — keep 512 KiB — 2026-08-21

### RR — Really Readable rundown

- **What happened — Proven:** 4, 64, 256, and 512 KiB readback windows all produced 6.67 median FPS in the matched tail-20 comparison. Smaller windows reduced amplification per request but increased request frequency; none reduced the share of time spent finishing readbacks enough to improve FPS.
- **What it means:** making each copy smaller does not automatically make the full workload faster. The 4 KiB variant created about 730 requests per second and was rejected as a request explosion.
- **Why:** a **window** is the surrounding memory range copied for each guest request. A smaller window copies less per call, but the emulator may then need many more calls and synchronization points.
- **What the next test proves:** direct contention and wait measurements must identify a different lever; window size alone did not win this scene.

| Window | Request rate | Finish average | Finish share | Amplification | Median FPS | Decision |
|---:|---:|---:|---:|---:|---:|---|
| **512 KiB control** | 43.717/s | 5.759 ms | 25.177% | 18,333× | **6.67** | keep selected |
| 4 KiB | 730.494/s | 0.397 ms | 29.032% | 310× | 6.67 | reject: request explosion |
| 64 KiB | 110.802/s | 2.302 ms | 25.506% | 4,222× | 6.67 | reject: no win |
| 256 KiB | 62.467/s | 4.002 ms | 24.998% | 8,739× | 6.67 | reject: within noise; no FPS win |

The figures summarize the final 20 logged readback intervals for each matched run. Exact foreground screenshots:

| Window | Evidence | SHA-256 |
|---:|---|---|
| 512 KiB | [PNG](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-readback-pressure-512.png) | `5ba065d5211e5969667ee77c369aaf77e07b82e597d9a1d1e8b56bb2c4a2bf07` |
| 4 KiB | [PNG](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-readback-pressure-4.png) | `b2681ff31b7fc818f23fc829dc888b9979a718246a53c4ac426733515fd5c500` |
| 64 KiB | [PNG](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-readback-pressure-64.png) | `37c774064bff29346e07124a8da83d7042cedb2c0940afbf513e86d39349e1b3` |
| 256 KiB | [PNG](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-readback-pressure-256.png) | `2886b4c2c9faec0cc39ffe13ad64d93728ddd732f9baab4c09aae0521085edc4` |

![512 KiB readback-window control](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-readback-pressure-512.png)

## Rejected deferred readback completion — issue #27 — 2026-08-21

### RR — Really Readable rundown

- **What happened — Proven:** an opt-in local prototype moved backing-memory and memory-tracker completion from `shadPS4:GpuComm` to the priority thread after waiting for the Vulkan timeline tick. It reached the cannery, but the scene was almost black, then `PageManager::Protect` asserted on `shadPS4:GpuComm` and the process exited with status 133.
- **What it means:** the experiment failed the correctness gate before performance could be judged. The higher instantaneous overlay number and the post-crash 59.99 FPS median are **invalid** because the frame was wrong and the process asserted.
- **Why — Inference:** waiting for the Vulkan tick alone was insufficient. Moving the backing-memory/tracker completion appears to have raced a page-protection state change against later GPU-command-thread work. This is the best current explanation, not yet a fully instrumented proof.
- **What the next test proves — Unknown:** any successor must preserve the original synchronization order or instrument and prove full tracker/protection ownership before another handoff is attempted.

![Almost-black deferred-completion failure](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-deferred-readback-foreground.png)

### What this result rules out

- **Ruled out:** treating the Vulkan timeline wait as the only ordering requirement for this handoff.
- **Ruled out:** treating a higher overlay number or post-crash MangoHud summary as a speedup when rendering or process correctness has failed.
- **Not ruled out:** a different overlap design that keeps tracker and page-protection transitions correctly ordered and proves ownership with instrumentation.

### Exact evidence and reproduction conditions

- Tracking: [issue #27](https://github.com/deucebucket/shadPS4/issues/27), closed as not planned after foreground rejection
- Full result: [issue #27 comment](https://github.com/deucebucket/shadPS4/issues/27#issuecomment-5372158023)
- Readback tracker cross-link: [issue #11 comment](https://github.com/deucebucket/shadPS4/issues/11#issuecomment-5372158376)
- Local-only source commit: `1bf78e0152c445b7b2af7c122724f2e6b70f4b05`; never pushed; no PR opened
- Binary: 374,265,976 bytes
- Binary SHA-256: `43e70255a04352af2d9c04f29eafdf1dfd591d8ec7df8903dd9055ed5f2618b6`
- Exact run: `/home/deck/Games/shadPS4-second-son/runs/20260821-104849-fork`
- Screenshot source: `/home/deck/Games/shadPS4-second-son/steam-evidence/20260821-deferred-readback-foreground.png`
- Published screenshot: [PNG](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-deferred-readback-foreground.png), 541,678 bytes
- Screenshot SHA-256: `9307f43e9662b2a891c2da2875d59ca2cddff2c7ab4f29956464b7e55d99209b`
- Visible result: almost-black cannery rendering
- Failure thread: `shadPS4:GpuComm`
- Assertion: `PageManager::Protect`: `Attempted to protect region as write-only which is not a valid permission`
- Exit status: 133
- Performance verdict: no valid FPS comparison; the overlay spike and post-crash 59.99 median are invalid

### Restored safe state

- `/home/deck/Games/shadPS4-second-son/readback-completion.txt`: `sync`
- `/home/deck/Games/shadPS4-second-son/readback-stats.txt`: `1`
- `/home/deck/Games/shadPS4-second-son/readback-window-kb.txt`: `512`
- Diagnostic worktree: detached at merged `deck-second-son` commit `1fe67033b27281e9b82d847d1e67fdc33fb22a36`
- Restored safe binary SHA-256: `964dc13da1a4fa9610c544aee009bd390c5c2e7dabf104e3ecf3f0692ed860c0`
- Emulator process: not running

Decision: **rejected on correctness, never pushed, and never opened as a PR**. Issue #27 is closed as not planned. A future design must keep synchronization ordering intact or directly prove every tracker/protection ownership transition.

## Rejected Linux `userfaultfd` backend — issue #28 — 2026-08-21

### RR — Really Readable rundown

- **What happened — Proven:** the existing optional Linux `userfaultfd` backend was enabled in a separate build of the exact merged base and compared with a fresh safe control. The candidate initially drew a recognizable cannery and Delsin, then degraded badly; its final median fell to 2.86 FPS versus 7.50 FPS for the control.
- **What it means:** this backend is not a Steam Deck performance win for Second Son. It missed the CPU read-fault class used by the correct path and made matched gameplay 61.9% slower.
- **Why:** **`userfaultfd`** is a Linux interface that delivers protected-memory page faults to a handler thread. Candidate readback intervals contained 128 writes and zero reads, while the safe signal-handler path again recorded about 54–99 reads among each 128 events. The candidate therefore did not preserve the full read/write tracking behavior this title needs.
- **What the next test proves:** the CMake flag stays off. Any future backend must first prove both CPU read and write faults reach the tracker, then match correct foreground rendering before performance is interpreted.

### Result

**Proven negative result:** `ENABLE_USERFAULTFD=ON` regressed median FPS by 61.9% and increased median frame time by 162.3% against the fresh safe control. The candidate's visual degradation and missing read-fault events independently fail the acceptance gate.

| Variant | Samples | Median FPS | Median frame time | Median CPU | Median GPU | Readback events | Decision |
|---|---:|---:|---:|---:|---:|---|---|
| Safe control, flag OFF | 1,569 | **7.50** | **133.35 ms** | 54.83% | 48% | reads restored, about 54–99 of each 128 | keep selected |
| `userfaultfd`, flag ON | 1,689 | **2.86** | **349.77 ms** | 56.08% | 28% | 128 writes / 0 reads | reject |

Candidate versus fresh control: **−61.9% median FPS** and **+162.3% median frame time**. The similar CPU load did not translate into useful frame production, and lower GPU use accompanied the slowdown rather than a speedup.

### Foreground evidence

Candidate — recognizable cannery/Delsin at capture time, followed by severe degradation:

![Rejected userfaultfd candidate](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-userfaultfd-foreground.png)

Fresh safe control — correct cannery lighting and scene:

![Fresh synchronous safe control](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-userfaultfd-control-foreground.png)

| Evidence | Local source | Published asset | Bytes | SHA-256 |
|---|---|---|---:|---|
| Candidate | `/home/deck/Games/shadPS4-second-son/steam-evidence/20260821-userfaultfd-foreground.png` | [PNG](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-userfaultfd-foreground.png) | 1,302,178 | `5cf3dee12028f641d105fdb628917fcacaaf1d9bf57d7c51710402a38a824d81` |
| Safe control | `/home/deck/Games/shadPS4-second-son/steam-evidence/20260821-userfaultfd-control-foreground.png` | [PNG](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-userfaultfd-control-foreground.png) | 2,152,071 | `014369208c33f0b724701a712f25181e1b3e51089b81a866b189367c83fceda4` |

### Exact build and run evidence

- Tracking: [issue #28](https://github.com/deucebucket/shadPS4/issues/28)
- Exact source base for both builds: `1fe67033b27281e9b82d847d1e67fdc33fb22a36`
- Candidate configuration: `ENABLE_USERFAULTFD=ON`
- Candidate binary: 374,194,016 bytes
- Candidate binary SHA-256: `66ad05d9a21760eb281b2a9b42ed806d28c5354147436a640bd438a92ceb7e9a`
- Candidate binary preserved at `/home/deck/Games/shadPS4-second-son/builds/1fe67033-userfaultfd/shadps4`
- Candidate run: `/home/deck/Games/shadPS4-second-son/runs/20260821-111557-fork`
- Safe control configuration: `ENABLE_USERFAULTFD=OFF`
- Safe control binary: 374,167,128 bytes
- Safe control binary SHA-256: `964dc13da1a4fa9610c544aee009bd390c5c2e7dabf104e3ecf3f0692ed860c0`
- Safe control run: `/home/deck/Games/shadPS4-second-son/runs/20260821-112022-fork`
- Both runs: foreground diagnostic Steam shortcut; synchronous completion; 512 KiB window; statistics enabled; spin lock

### Decision and restored state

- `ENABLE_USERFAULTFD=OFF` remains selected.
- The exact safe binary is restored to the diagnostic build.
- Source was not changed; no branch, commit, PR, or push was created for this A/B.
- Upstream remains untouched.

Decision: **rejected, no source PR, and no performance win**. The existing backend does not cover the read-fault behavior required by this workload.

## Readback finish split merged — issue #29 / PR #30 — 2026-08-21

### RR — Really Readable rundown

- **What happened — Proven:** [PR #30](https://github.com/deucebucket/shadPS4/pull/30) added opt-in counters that split each precise-readback finish into queue submission and GPU timeline waiting. It merged into the owned `deck-second-son` branch, and its exact-commit foreground run exited normally with correct cannery gameplay at 7.50 median FPS.
- **What it means:** command submission is not the large cost. Across 63 intervals, only 2.07% of finish time was submission; 97.92% was waiting for the GPU timeline.
- **Why:** **submission** sends queued commands to the GPU; the **timeline wait** blocks until the GPU reaches the required completion point. Measuring them separately shows that optimizing the small submission slice cannot recover most of the current readback stall.
- **What the next test proves — Unknown:** the next candidate must reduce or safely combine timeline waits while keeping backing-memory, tracker, and page-protection transitions ordered on `GpuComm`.

### Current truth

| Class | Claim | Evidence |
|---|---|---|
| **Proven** | GPU timeline waiting dominates measured precise-readback finish time. | 38,400.903 ms wait out of 39,214.963 ms finish across 63 intervals; 97.92% weighted share |
| **Proven** | Queue submission is a small part of that finish time. | 812.673 ms total; 2.07% weighted share |
| **Proven** | The measurement build preserved foreground reachability and correctness. | Exit 0; correct cannery, Delsin, lighting/materials, and objective; 7.50 median FPS |
| **Unknown** | Which correctness-preserving wait-reduction/coalescing design can improve gameplay. | No optimization was implemented or measured by this PR |

![Correct foreground gameplay with finish-split counters](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-readback-finish-split-foreground.png)

### Exact source, build, and foreground evidence

- Tracking: [issue #29](https://github.com/deucebucket/shadPS4/issues/29), closed completed
- Result note: [issue #29 comment](https://github.com/deucebucket/shadPS4/issues/29#issuecomment-5372747028)
- Merged change: [PR #30](https://github.com/deucebucket/shadPS4/pull/30)
- Source commit: `6ccd4e8bbace51e9295178d704867166b99b526d`
- Merge commit: `dd62907ebf5a4d15d7517fbe4ee8d357d6259e90`
- Pre-merge binary: 374,175,536 bytes
- Pre-merge binary SHA-256: `ecfbc0f62df4d05541e05ac63f793307220c77c081f227afb2c4054b761d0b71`
- Exact run: `/home/deck/Games/shadPS4-second-son/runs/20260821-114534-fork`
- Exit status: 0
- Samples: 1,524
- Median FPS: **7.50**
- Median frame time: **133.32 ms**
- Median CPU load: **56.13%**
- Median GPU load: **49%**
- Screenshot source: `/home/deck/Games/shadPS4-second-son/steam-evidence/20260821-readback-finish-split-foreground.png`
- Published screenshot: [PNG](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-readback-finish-split-foreground.png), 2,083,897 bytes
- Screenshot SHA-256: `10e91abda73682b6233484f370178dda499371b78da5008bde93d6dd83eb613f`

### Exact 63-interval timing breakdown

| Component | Total | Weighted share of finish |
|---|---:|---:|
| Queue submission | 812.673 ms | **2.07%** |
| GPU timeline wait | 38,400.903 ms | **97.92%** |
| Full finish path | 39,214.963 ms | 100% |

Individual interval wait shares ranged from **90.3% to 98.5%**. This repeated dominance across the run—not one isolated sample—is what identifies timeline waiting as the next target.

### Merge and current diagnostic state

- Measurement only; counters are opt-in and the normal default path is unchanged.
- Synchronous completion, the 512 KiB coherence window, and `GpuComm` tracker ordering remain intact.
- `ENABLE_USERFAULTFD=OFF` remains selected.
- Current post-merge diagnostic binary: 374,175,528 bytes
- Current diagnostic binary SHA-256: `be26b34e0cb7e968b7ff2a417b3ba267caf2acaaf72331ad0b781b3354f3d3ce`
- Diagnostic shortcut uses the current post-merge binary.
- Dedicated worktrees `/home/deck/Projects/shadPS4-deck-runtime` and `/home/deck/Projects/shadPS4-sync-clean` are both at `dd62907ebf5a4d15d7517fbe4ee8d357d6259e90`.
- Remote topic branch `diag/readback-finish-breakdown` was pruned after merge.
- Upstream remains fetch-only and untouched; no other project was changed.

Decision: **merged as behavior-neutral, opt-in measurement—not as a performance improvement**. The next optimization target is the number or duration of safe timeline waits, not queue submission.

## Outstanding readback depth merged — issue #31 / PR #32 — 2026-08-21

### RR — Really Readable rundown

- **What happened — Proven:** [PR #32](https://github.com/deucebucket/shadPS4/pull/32) added opt-in counters for how many precise readbacks are already outstanding when another arrives. It was reviewed and merged into `deck-second-son`; premerge and postmerge foreground runs both exited normally with correct gameplay.
- **What it means:** overlapping demand exists. In the official premerge run, 2,958 of 9,344 requests—31.66%—arrived behind another readback; weighted average depth was 1.713 and the maximum was 6.
- **Why:** **outstanding depth** is the number of readback requests already in flight or queued. Depth above one means some waits may be candidates for a bounded shared `GpuComm` batch, but these counters do not perform batching or change completion behavior.
- **What the next test proves — Unknown:** a separate batching candidate must show that compatible waits can be combined while every request still completes its own backing-memory writeback and tracker transition in the correct order.

### Current truth

| Class | Claim | Evidence |
|---|---|---|
| **Proven** | Concurrent readback demand is common enough to measure. | 31.66% queued arrivals, average depth 1.713, maximum 6 across 9,344 premerge requests |
| **Proven** | The counters are measurement-only and preserve the default path. | Reviewed two-file PR; opt-in stats; normal stats-off path avoids the new atomic counter |
| **Proven** | No measurable counter regression appeared in these foreground runs. | Candidate 6.67 FPS median; immediate merged-build control 6.00; postmerge proof 6.67, all exit 0 |
| **Inference** | Some waits may be batchable. | Depth above one creates an opportunity, but compatibility and ordering have not been tested |
| **Unknown** | Whether batching improves speed. | The scene/environment varied, and this PR contains no batching behavior |

### Foreground comparison

| Run | Samples | Median FPS | Median frame time | Median CPU | Median GPU | Purpose |
|---|---:|---:|---:|---:|---:|---|
| Official premerge candidate | 1,830 | **6.67** | **149.98 ms** | 44.35% | 45% | counter and correctness proof |
| Immediate merged-build control | 1,477 | **6.00** | **166.62 ms** | 46.72% | 69% | immediate counter-regression check |
| Exact postmerge Steam/Gamescope proof | 904 | **6.67** | **150.02 ms** | 41.96% | 43% | merged binary, shortcut, and rendering proof |

The control's lower FPS means there is **no measurable counter regression in these runs**. It does **not** mean the counters improve FPS: the screenshot/camera moment and surrounding scene/environment varied, so the measured difference is not a controlled performance gain.

Official premerge candidate:

![Premerge outstanding-depth foreground proof](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-readback-depth-foreground.png)

Immediate merged-build control:

![Immediate merged-build control](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-readback-depth-control-foreground.png)

Exact postmerge binary in Steam/Gamescope, visibly showing Delsin, the correct cannery, lighting/materials, and objective:

![Postmerge outstanding-depth foreground proof](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-readback-depth-merged-foreground.png)

| Evidence | Local source | Published asset | Bytes | SHA-256 |
|---|---|---|---:|---|
| Premerge candidate | `/home/deck/Games/shadPS4-second-son/steam-evidence/20260821-readback-depth-foreground.png` | [PNG](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-readback-depth-foreground.png) | 2,128,499 | `83416e2d8b294066a7b803b2a9afa54aeabbc115411f34c2e4121adb4c78c352` |
| Immediate control | `/home/deck/Games/shadPS4-second-son/steam-evidence/20260821-readback-depth-control-foreground.png` | [PNG](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-readback-depth-control-foreground.png) | 2,189,891 | `4c77d050a8e706cf25f7a92dc3e402dbd6bb2a2d422cad78002b740f7243a2a2` |
| Postmerge proof | `/home/deck/Games/shadPS4-second-son/steam-evidence/20260821-readback-depth-merged-foreground.png` | [PNG](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-readback-depth-merged-foreground.png) | 2,146,869 | `f978f9ed7c462b5e3585db1d96b5ba314269cad69c4a282fb543d719551e3bdf` |

### Exact source and merge state

- Tracking: [issue #31](https://github.com/deucebucket/shadPS4/issues/31), closed completed
- Final proof: [issue #31 comment](https://github.com/deucebucket/shadPS4/issues/31#issuecomment-5372968474)
- Reviewed and merged change: [PR #32](https://github.com/deucebucket/shadPS4/pull/32)
- Source commit: `6d0b06a66c1466b8703002800e79e92f92055c32`
- Merge commit: `9f0c6dc2e0085644de67265aa7adb3d485825911`
- Topic branch `diag/readback-outstanding-depth`: pruned locally and remotely after merge
- Worktrees `/home/deck/Projects/shadPS4-deck-runtime` and `/home/deck/Projects/shadPS4-sync-clean`: both synchronized to `9f0c6dc2e0085644de67265aa7adb3d485825911`
- Upstream remains fetch-only and untouched.

### Official premerge counter totals

- Run: `/home/deck/Games/shadPS4-second-son/runs/20260821-115912-fork`; exit 0
- Complete intervals: 73
- Requests: 9,344
- Queued arrivals: 2,958 (**31.66%**)
- Weighted average outstanding depth: **1.713**
- Maximum outstanding depth: **6**
- Submission: 959.652 ms (**2.21%**)
- GPU timeline wait: 42,469.874 ms (**97.79%**)

### Immediate merged-build control

- Run: `/home/deck/Games/shadPS4-second-son/runs/20260821-120359-fork`; exit 0
- Samples: 1,477
- Verdict: no measurable instrumentation regression, but no performance improvement can be claimed from a scene-variable comparison

### Exact postmerge binary and proof

- Binary: `/home/deck/Games/shadPS4-second-son/builds/9f0c6dc2-readback-depth/shadps4`
- Binary size: 374,195,296 bytes
- Binary SHA-256: `70af0f0fc30a876c105346549fcf1f43d6d468141dcdc83b8a454f9592c383aa`
- Build policy: `ENABLE_USERFAULTFD=OFF`
- Run: `/home/deck/Games/shadPS4-second-son/runs/20260821-121000-fork`; exit 0
- Complete intervals: 29
- Requests: 3,712
- Queued arrivals: 850 (**22.90%**)
- Weighted average outstanding depth: **1.570**
- Maximum outstanding depth: **6**
- GPU timeline wait share: **97.51%**
- The diagnostic Steam shortcut retains this exact merged binary.

Decision: **merged as reviewed, opt-in measurement with no behavior change and no performance win claimed**. The next gate is a separate bounded `GpuComm` batching experiment that preserves per-request writeback and tracker completion.

## Rejected bounded batch2 — issue #33 / closed PR #34 — 2026-08-21

### RR — Really Readable rundown

- **What happened — Proven:** a default-off batch limit of two kept preparation, finish, writeback, and tracker work on `GpuComm`, then released waiting threads only after every request completed. The foreground run was correct and exited 0, but it eliminated only **1 of 3,905** finishes—0.026%—and remained flat at 6.66 FPS versus 6.67 for the exact merged build.
- **What it means:** queue overlap did not equal redundant GPU waits. The extra batching machinery had essentially no useful work to combine, so [draft PR #34](https://github.com/deucebucket/shadPS4/pull/34) was closed without merging.
- **Why — Proven observation:** the second paired request almost always became a **no-download** request because preparation of the first request had already covered or removed the overlapping GPU-modified range. The original synchronous path therefore would not have performed a second finish for that request anyway.
- **What the next test proves — Unknown:** before another batch design, instrumentation must identify overlapping requests that still retain separate dirty downloads after preparation. Queue depth alone is not a sufficient selection rule.

### What this result rules out

- **Ruled out:** simple queue-level batch2 as a meaningful finish-reduction strategy for this workload.
- **Ruled out:** treating outstanding request depth by itself as proof of duplicate GPU waits.
- **Not ruled out:** a narrower strategy that proves two compatible dirty downloads still exist before combining their waits.

### Exact result

| Metric | Batch2 result |
|---|---:|
| Complete intervals | 38 |
| Requests | 4,864 |
| Queued arrivals | 1,285 (**26.42%**) |
| Average outstanding depth | **1.659** |
| Maximum outstanding depth | **6** |
| Shared requests | 1,274 |
| Average observed batch size | **1.262** |
| Maximum batch size | **2** |
| Downloads | 3,905 |
| GPU finishes | 3,904 |
| Finishes eliminated | **1 (0.026%)** |
| GPU timeline wait share | **97.73%** |

The candidate's median was **6.66 FPS / 150.08 ms**, effectively flat against the exact merged build's **6.67 FPS**. With only one finish removed, the added queue and lifecycle complexity was not justified.

![Correct but ineffective batch2 foreground run](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-readback-batch2-dirty-smoke.png)

### Exact foreground and artifact evidence

- Run: `/home/deck/Games/shadPS4-second-son/runs/20260821-122238-fork`
- Exit status: 0
- Samples: 1,198
- Median FPS: **6.66**
- Median frame time: **150.08 ms**
- Median CPU load: **42.27%**
- Median GPU load: **42%**
- Screenshot source: `/home/deck/Games/shadPS4-second-son/steam-evidence/20260821-readback-batch2-dirty-smoke.png`
- Published screenshot: [PNG](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-readback-batch2-dirty-smoke.png), 2,187,682 bytes
- Screenshot SHA-256: `e6f1fbdaa01b53fe550ff1c830dec72a79831f2c39938a26823be0bf422b8d38`
- Compressed console log source: `/home/deck/Games/shadPS4-second-son/runs/20260821-122238-fork/console.log.gz`
- Published compressed log: [console.log.gz](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-readback-batch2-console.log.gz), 14,907 bytes
- Compressed log SHA-256: `4883425d6e14a4a6874136cd48208bc728ca3b8abd69913f4d38c5ecd5845ea2`

### Mechanism and source disposition

The experimental path was default-off and bounded to at most two queued requests:

1. `GpuComm` prepared each request and its download.
2. `GpuComm` performed the shared finish.
3. `GpuComm` completed every backing-memory writeback and tracker update.
4. Waiting guest threads were released only after all completed.

- Tracking: [issue #33](https://github.com/deucebucket/shadPS4/issues/33), closed not planned
- Result comment: [issue #33 final evidence](https://github.com/deucebucket/shadPS4/issues/33#issuecomment-5373106878)
- Rejected draft: [PR #34](https://github.com/deucebucket/shadPS4/pull/34), closed and not merged
- Preserved source commit: `0b1873a07f551ce9ad71bd7a4793dc41cd9af6a6`
- Rejected binary: `/home/deck/Games/shadPS4-second-son/builds/issue33-local-batch2-rejected/shadps4`
- Rejected binary size: 374,511,792 bytes
- Rejected binary SHA-256: `54a109234c01c4e1556938cbf81870687f677b318c36da46ce2ca762f6899e7f`

### Restored safe state

- Diagnostic shortcut: exact merge `9f0c6dc2e0085644de67265aa7adb3d485825911`
- Restored binary SHA-256: `70af0f0fc30a876c105346549fcf1f43d6d468141dcdc83b8a454f9592c383aa`
- Batch limit: `1`
- Worktrees `/home/deck/Projects/shadPS4-deck-runtime` and `/home/deck/Projects/shadPS4-sync-clean`: synchronized and clean at `9f0c6dc2e0085644de67265aa7adb3d485825911`
- Topic branch `perf/readback-batch2`: pruned locally and remotely
- Emulator process: not running
- Upstream remains untouched.

Decision: **rejected; PR closed without merge**. The finish reduction was effectively zero, performance was flat, and the added complexity was unjustified.

## SteamOS-managed high GPU session — issue #35 / merged PR #36 — 2026-08-21

### RR — Really Readable rundown

- **What happened — Proven:** an alternating high/auto/high foreground test used the exact same emulator binary and checkpoint. Both `high` runs reached **8.57 median FPS**, while the immediate `auto` control reached **5.46 FPS**. [PR #36](https://github.com/deucebucket/shadPS4/pull/36) then merged a Deck-only session guard, and the exact postmerge run reproduced 8.57 FPS with correct rendering and verified restoration to the initial `auto` value.
- **What it means:** the dedicated Second Son profile can prevent damaging automatic GPU-clock drops only while the game session is active. Against the matched auto control, high mode improved median FPS by **57.0%** and reduced median frame time by **36.3%**. The result is positive, but **8.57 FPS is still not playable**.
- **Why:** **GPU DPM (dynamic power management)** is SteamOS's policy for choosing the graphics clock. This bursty readback workload ran at a steady 1,600 MHz in `high`; the immediate `auto` control averaged 904.18 MHz and was observed dropping to 200 MHz. The launcher borrows Ryudeck's per-session policy principle, but its implementation uses SteamOS Manager's supported user-facing D-Bus property instead of privileged hardware controls.
- **What the next test proves — Unknown:** longer runs and later gameplay scenes must show whether the gain persists beyond this cannery checkpoint. Emulator work must still reduce the measured GPU timeline waits without weakening the session guard or rendering correctness.

### Current truth

| Class | Claim | Evidence |
|---|---|---|
| **Proven** | `high` reproduced 8.57 median FPS twice around a 5.46 FPS `auto` control using one exact binary. | Runs `20260821-123117-fork`, `20260821-123330-fork`, and `20260821-123604-fork` |
| **Proven** | The merged guard requested and verified `high`, then restored and verified the exact initial `auto` value. | [Guard log](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-gpu-session-guard.log) and [issue #35 final proof](https://github.com/deucebucket/shadPS4/issues/35#issuecomment-5373347883) |
| **Inference** | Automatic downclocking was a major contributor at this checkpoint. | Clock behavior changed with the policy and the alternating result reproduced; other scene variability is not fully eliminated |
| **Unknown** | Whether the same relative benefit persists through longer or later gameplay. | Only the recorded cannery runs have been measured |

### What the guard does

The guard changes policy only for the detected Steam Deck session:

1. The source default is `auto`; the dedicated external profile `/home/deck/Games/shadPS4-second-son/gpu-performance-level.txt` requests `high`.
2. The launcher confirms Steam Deck detection and reads the exact initial `GpuPerformanceLevel` through the user-session `com.steampowered.SteamOSManager1` D-Bus service.
3. It requests `high` and reads the property back. It records `enabled` only when the observed value matches; otherwise it restores the saved value and continues without claiming high mode.
4. On normal `EXIT` and handled `INT`, `TERM`, or `HUP`, it restores the saved initial value with up to three attempts and verifies the observed result.

This path does **not** require root, write GPU sysfs files, install udev rules, change TDP, alter voltage, force a manual clock, or change the CPU governor. It asks SteamOS's supported manager to select a user-facing performance level and gives the previous value back when the session ends.

### Alternating exact-binary A/B

All three comparison runs used exact binary SHA-256 `70af0f0fc30a876c105346549fcf1f43d6d468141dcdc83b8a454f9592c383aa` at source `9f0c6dc2e0085644de67265aa7adb3d485825911`.

| Order / policy | Run | Exit / samples | Median FPS | Median frame time | 1% low | Median CPU | Median GPU | GPU clock |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| 1 — `high` | `20260821-123117-fork` | 0 / 1,028 | **8.57** | **116.67 ms** | 4.62 | 60.97% | 32% | 1,600 MHz mean |
| 2 — `auto` | `20260821-123330-fork` | 0 / 1,213 | **5.46** | **183.20 ms** | 4.58 | 48.75% | 76% | 904.18 mean / 914 median / 1,040 max; live drop to 200 MHz observed |
| 3 — `high` replicate | `20260821-123604-fork` | 0 / 1,218 | **8.57** | **116.69 ms** | **6.54** | 44.87% | 33% | 1,600 MHz mean / median / max |

The two high results surrounding the auto control reduce the chance that a simple run-order effect explains the difference. This is still a checkpoint result, not proof for the whole game.

| Run | Peak CPU | Peak GPU | Peak GPU telemetry |
|---|---:|---:|---:|
| first `high` | 77°C | 64°C | 3 W |
| immediate `auto` | 73°C | 59°C | not used as an acceptance metric |
| `high` replicate | 70°C | 61°C | 4 W |

![Immediate auto control at 5.46 median FPS](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-gpu-auto-control.png)

![High replicate at 8.57 median FPS](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-gpu-high-replicate.png)

| A/B screenshot | Published asset | Size | SHA-256 |
|---|---|---:|---|
| Immediate `auto` control | [PNG](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-gpu-auto-control.png) | 2,139,818 bytes | `ccd4c48891afad8ea4e08dc7560c38b44d688803ad759aa72e49427f4cb37d38` |
| `high` replicate | [PNG](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-gpu-high-replicate.png) | 2,187,596 bytes | `bd9cfb5a308bc12666166d9dfe535e52f9aad51734e2e2804b508634d6cfcae3` |

Original A/B screenshot sources are `/home/deck/Games/shadPS4-second-son/steam-evidence/20260821-auto-dpm-control-foreground.png` and `/home/deck/Games/shadPS4-second-son/steam-evidence/20260821-high-dpm-replicate-foreground.png`.

The first high screenshot remains at `/home/deck/Games/shadPS4-second-son/steam-evidence/20260821-high-dpm-foreground.png`: 2,144,712 bytes, SHA-256 `b86b31e366d14e3dd87f929517c13516b4a7b45b68621bbcdaca4cc3b6e8696c`.

### Automatic guard and exact postmerge proof

The postcommit guard run `20260821-124144-fork` exited 0 with 1,204 samples, **8.56 median FPS / 116.78 ms**, and a **6.03 FPS 1% low**. Its guard log recorded requested `high`, Deck detected, initial `auto`, active `high`, result enabled, restore requested `auto`, restore observed `auto`, and restoration verified on the first check. Screenshot source: `/home/deck/Games/shadPS4-second-son/steam-evidence/20260821-pr36-gpu-high-foreground.png`, 2,135,997 bytes, SHA-256 `15f79a7a67356d2d32f50564e7128f3edbcf4e7abd29e1eec0cde8d1c6689a85`.

PR #36 was then reviewed and merged. The exact postmerge evidence is:

- Source commit: `9b0ffb93536807fc2b69a42970749d2257d5d565`
- Merge commit: `a5697c3b3a8050e95996cabaea27340be344ec8d`
- Binary: `/home/deck/Games/shadPS4-second-son/builds/a5697c3b-gpu-session/shadps4`
- Binary size: 374,195,296 bytes
- Binary SHA-256: `d42edc689e0807b4248069fafb316a18a871173a26832de9df3f13f2f7830ac6`
- Embedded revision: `a5697c3b`; `ENABLE_USERFAULTFD=OFF`
- Run: `/home/deck/Games/shadPS4-second-son/runs/20260821-124811-fork`; exit 0; 1,140 samples
- Performance: **8.57 median FPS / 116.69 ms**, **6.65 FPS 1% low**, 44.35% median CPU, 33% median GPU
- GPU clock: 1,600 MHz mean / median / maximum
- Peaks: CPU 68°C, GPU 60°C, GPU telemetry 3 W
- Visible proof: Delsin, correct cannery lighting, objective/UI, and the right-stick controller prompt

![Exact merged high-profile foreground proof](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-gpu-high-postmerge.png)

| Postmerge artifact | Published asset | Size | SHA-256 |
|---|---|---:|---|
| Foreground screenshot | [PNG](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-gpu-high-postmerge.png) | 2,137,819 bytes | `e776f6bf158e83807063eff2390c53b79dcc1694f964a41a4eb4705e0a7d5ab4` |
| Session guard log | [log](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-gpu-session-guard.log) | 201 bytes | `4085239f4aa26fe2b45300b088dab543b3501624fae42f31f53f66fc31599ec4` |

Original postmerge screenshot source: `/home/deck/Games/shadPS4-second-son/steam-evidence/20260821-a569-gpu-high-foreground.png`.

### Repository and restored state

- Tracking: [issue #35](https://github.com/deucebucket/shadPS4/issues/35), closed completed
- Final exact proof: [issue #35 comment](https://github.com/deucebucket/shadPS4/issues/35#issuecomment-5373347883)
- Reviewed and merged change: [PR #36](https://github.com/deucebucket/shadPS4/pull/36)
- Topic branch `deck/session-gpu-high`: pruned locally and remotely
- Worktrees `/home/deck/Projects/shadPS4-deck-runtime` and `/home/deck/Projects/shadPS4-sync-clean`: synchronized and clean at `a5697c3b3a8050e95996cabaea27340be344ec8d`
- Diagnostic shortcut: exact merged binary SHA-256 `d42edc689e0807b4248069fafb316a18a871173a26832de9df3f13f2f7830ac6`
- Dedicated external profile: `high`
- Final observed SteamOS `GpuPerformanceLevel`: `auto`
- Emulator process: not running
- Upstream remains fetch-only and untouched.

Decision: **merged and selected for the dedicated Deck profile**. The policy produces a large, reproduced checkpoint improvement and restores the prior SteamOS state, but 8.57 FPS remains diagnostic—not beautiful or playable.

## Rejected CPU performance governor — issue #37 — 2026-08-21

### RR — Really Readable rundown

- **What happened — Proven:** the exact merged binary and GPU-high profile ran once with the CPU `performance` governor and immediately again with the normal `powersave` governor. The result was **9.97 versus 9.96 median FPS** and **100.26 versus 100.35 ms** median frame time—only +0.10% FPS and -0.09% frame time.
- **What it means:** forcing `performance` did not produce a useful gameplay improvement. The difference is measurement noise, so [issue #37](https://github.com/deucebucket/shadPS4/issues/37) was closed not planned and CPU-governor management stays out of the launcher.
- **Why:** a CPU **governor** tells Linux how aggressively to select processor frequencies. On this workload, MangoHud reported 3,499 MHz in both captures, so the normal `powersave` policy was already reaching the observed frequency while the actual bottleneck remained elsewhere.
- **What the next test proves — Unknown:** this governor should not be retested unless the workload or SteamOS scaling behavior materially changes. The next useful evidence returns to readback-stall work with the CPU policy left at its restored default.

### What this result rules out

- **Ruled out:** adding a CPU `performance` override to the current Second Son launcher as a speed improvement.
- **Ruled out:** assuming the word `powersave` means the CPU remained at a low clock during this workload.
- **Not ruled out:** narrower CPU scheduling or emulator synchronization changes; this A/B tested the governor policy only.

### Matched foreground A/B

Both runs used exact merged source `a5697c3b3a8050e95996cabaea27340be344ec8d`, binary SHA-256 `d42edc689e0807b4248069fafb316a18a871173a26832de9df3f13f2f7830ac6`, the same GPU-high profile, cannery gameplay location, readback configuration, and affinity setup.

| Metric | `performance` candidate | Immediate `powersave` control | Decision |
|---|---:|---:|---|
| Run | `20260821-125301-fork` | `20260821-125549-fork` | matched order |
| Exit status | 0 | 0 | both valid |
| Samples | 1,287 | 1,388 | retained |
| Median FPS | **9.97** | **9.96** | +0.10%; noise |
| Median frame time | **100.26 ms** | **100.35 ms** | -0.09%; noise |
| FPS 1% low | 7.46 | 7.24 | no governor promotion |
| Median CPU load | 43.72% | 43.85% | effectively flat |
| Median GPU load | 38% | 39% | effectively flat |
| MangoHud CPU frequency | 3,499 MHz | 3,499 MHz | identical reported value |
| GPU clock | 1,600 MHz | 1,600 MHz | GPU-high held in both |
| Median CPU temperature | 71°C | 72°C | no acceptance benefit |
| Median GPU temperature | 63°C | 64°C | no acceptance benefit |

Both foreground captures show valid, visually correct cannery gameplay:

![CPU performance-governor candidate](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-cpu-performance.png)

![Immediate CPU powersave control](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-cpu-powersave-control.png)

| Screenshot | Published asset | Size | SHA-256 |
|---|---|---:|---|
| `performance` candidate | [PNG](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-cpu-performance.png) | 2,133,831 bytes | `052951c6678b2fbeb5213625778d8fe16882160bd973093ca4219f49b118cc3d` |
| `powersave` control | [PNG](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-cpu-powersave-control.png) | 2,140,807 bytes | `090209d7dba03173198b6e5cfb33b4143ec446fa9d9dc045d901ff4248bb5814` |

Original screenshot sources:

- `/home/deck/Games/shadPS4-second-son/steam-evidence/20260821-cpu-performance-foreground.png`
- `/home/deck/Games/shadPS4-second-son/steam-evidence/20260821-cpu-powersave-control-foreground.png`

### Decision and restored state

- Tracking: [issue #37](https://github.com/deucebucket/shadPS4/issues/37), closed not planned
- Exact RR result: [issue #37 comment](https://github.com/deucebucket/shadPS4/issues/37#issuecomment-5373429526)
- Source changes: none
- Branch, commit, PR, or push: none
- Launcher CPU-governor override: none
- Final CPU governor: `powersave`, the exact initial value restored on all eight policies
- Final GPU performance level: `auto`, restored by the merged GPU session guard
- Emulator process: not running

Decision: **rejected as noise**. Adding another policy override and restoration path would create complexity without a measurable gameplay benefit.

## Sleep-queue foreground A/B — keep spin — 2026-08-21

### RR — Really Readable rundown

- **What happened — Proven:** about 55% of spin-profile samples were inside `Common::SpinLock::lock`. A pure host mutex and three hybrid spin-then-sleep limits cut CPU work, but every sleeping variant slowed the matched foreground checkpoint from 7.50 to about 6.00 FPS.
- **What it means:** the spin lock burns CPU, but its low-latency handoff currently helps gameplay. Lower CPU use is not a speed improvement when frames take longer.
- **Why:** a **spin lock** keeps checking until a lock becomes available; a sleeping lock parks the waiting thread. Parking saves CPU cycles but may delay a time-sensitive worker while the operating system wakes it again.
- **What the next test proves — Unknown:** per-bucket contention, hold/wait time, and owner-preemption counters will show whether a narrower synchronization change can preserve the spin control's handoff speed.

| Mode | Median FPS | Median frame time | Median CPU | 15 s task-clock | 15 s cycles | Decision |
|---|---:|---:|---:|---:|---:|---|
| **spin control** | **7.50** | **133.29 ms** | 57.74% | 42,203.62 ms | 119,323,132,209 | keep selected |
| host mutex | 5.98 | 167.15 ms | 35.42% | 30,795.79 ms | 50,426,671,596 | reject |
| hybrid, 256 spins | 6.00 | 166.60 ms | 36.72% | 30,978.95 ms | 50,481,852,066 | reject |
| hybrid, 16,384 spins | 6.00 | 166.68 ms | 35.59% | 31,012.89 ms | 50,601,202,171 | reject |
| hybrid, 262,144 spins | 6.00 | 166.57 ms | 35.73% | 31,502.58 ms | 51,383,252,907 | reject |

Pure mutex reduced task-clock by 27.0%, cycles by 57.7%, and median CPU load by 38.7%, but it also reduced median FPS by 20.3% and worsened median frame time by 25.4%. The power/CPU reduction is real; it is rejected as a gameplay-speed change.

![Spin-lock control in foreground gameplay](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-sleepq-spin.png)

![Rejected host-mutex result in the same foreground checkpoint](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-sleepq-mutex.png)

| Mode | Evidence | SHA-256 |
|---|---|---|
| spin | [PNG](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-sleepq-spin.png) | `f118f51877e81fadf27685724fe7df99ae1fb402e5267e2544631fded6734ba4` |
| mutex | [PNG](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-sleepq-mutex.png) | `8f4dd7cc6e4353f6a839a89b70cd5ac245b1ea79f13bb3ea682f17371fd2438b` |
| hybrid256 | [PNG](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-sleepq-hybrid256.png) | `328ae5c69d0cf33c7898903857ee873ddd7659a2d1cda4d3cfb5e883d2ba066c` |
| hybrid16384 | [PNG](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-sleepq-hybrid16384.png) | `dddab444f0f950a58e3143f1a4ea7ba296dbef9465b8c1a467adade12b0c45fb` |
| hybrid262144 | [PNG](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-sleepq-hybrid262144.png) | `e52e3daf0e22b4d9438d328c4db7ed75bb8989d13e33a55b8e179d1e6232de32` |

## Closed-unmerged sleep-queue A/B harness — PR #26 — 2026-08-21

### RR — Really Readable rundown

- **What happened — Proven:** [PR #26](https://github.com/deucebucket/shadPS4/pull/26) preserved selectable spin, mutex, and hybrid modes so the rejected A/B results could be reproduced. It was closed without merging after every sleeping mode slowed the foreground checkpoint.
- **What it means:** the lock-replacement branch is historical evidence, not an active candidate. The selected/default lock remains the original spin lock.
- **Why:** lower CPU use did not compensate for slower handoff. The behavior-neutral counters merged in PR #38 now provide a narrower direction without selecting any rejected lock mode.
- **What the next test proves:** a bounded worker-placement experiment must reduce owner-off-CPU time and lock waiting while matching or improving foreground speed and preserving correctness.

- Base commit: `1fe67033b27281e9b82d847d1e67fdc33fb22a36`
- Rebased head: `9b927a5c2154ec7cf0e60222fa7d7159b4a423bc`
- Diff: 2 files, 151 insertions, 3 deletions
- Validation: build passed; Bash syntax passed; 2/2 tests passed
- Binary: 374,182,840 bytes
- Binary SHA-256: `b43cb8e15dd72513fd832540b4a3b9f328ecb284a729ec663c7ec15a2e05bf69`
- Final state: closed, unmerged, and not selected

## Sleep-queue contention diagnostics merged — issue #25 / PR #38 — 2026-08-21

### RR — Really Readable rundown

- **What happened — Proven:** [PR #38](https://github.com/deucebucket/shadPS4/pull/38) added opt-in sleep-queue ownership and wait diagnostics without changing the selected lock behavior. A clean SDK build passed, and the exact tested source reached real controllable Fish Cannery gameplay in foreground Steam/Gamescope while producing both performance and sleep-queue summaries.
- **What it means:** the instrumentation found a much narrower target: nearly all measured contention ownership and owner-off-CPU time belonged to job workers, concentrated in hashed sleep-queue bucket 298. This is **diagnostic evidence, not an FPS win**.
- **Why:** a **sleep queue** parks guest threads until a condition changes. A lock **acquisition** is an attempt to enter its protected bookkeeping; **contention** means another thread already owns that lock. **Owner off CPU** means the sampled lock owner was not executing while other threads waited. The measurements support testing worker placement, but do not yet prove that placement will improve gameplay.
- **What the next test proves — Unknown:** a bounded worker-placement A/B must change only the relevant placement, reduce worker-owned off-CPU hold time and wait share, preserve the original lock path, and show matched foreground FPS/correctness before any behavioral change is accepted.

### Current truth

| Class | Claim | Evidence |
|---|---|---|
| **Proven** | The diagnostic path builds, runs, and automatically emits exact summaries. | Clean 2,294-step build, exit 0; [performance summary](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-sleepq-pr38-performance-summary.txt); [sleep-queue summary](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-sleepq-pr38-summary.txt) |
| **Proven** | Job workers dominate measured contended ownership and owner-off-CPU time in the selected eight-interval tail. | 28,412/28,648 contentions and 4,098.541/4,104.482 ms |
| **Inference** | Worker scheduling/preemption is the strongest bounded next target. | 96.373% of sampled hold time was off CPU; placement has not yet been changed |
| **Resolved later** | The first worker-placement candidate moved contention but did not improve gameplay. | [Issue #39 / PR #40 result](#rejected-fifth-worker-cpu--issue-39--merged-pr-40--2026-08-21) |

### Exact foreground result

- Run: `/home/deck/Games/shadPS4-second-son/runs/20260821-140955-fork`
- Source under test: `81c84705723748a5d2cc20f2234d1ede296b263d`
- Exact tested binary size: 374,261,272 bytes
- Exact tested binary SHA-256: `056abf846017cd06b226a94f4497b12d256558642f21ffa00f404d8da5e2a22d`
- Teardown: exact PID; run exit status 0
- Samples: 3,048
- Median FPS: **8.59**
- Median frame time: **116.43 ms**
- FPS 1% low: **6.01**
- GPU clock: 1,600 MHz throughout the recorded summary
- Visual result: real controllable Fish Cannery gameplay with correct geometry, lighting, UI, controls, and audio

![Foreground Fish Cannery proof for the merged sleep-queue diagnostic source](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-sleepq-pr38-clean-foreground.jpg)

- Screenshot source: `/home/deck/Games/shadPS4-second-son/steam-evidence/20260821-sleepq-pr38-clean-foreground.jpg`
- Published screenshot: [JPEG](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-sleepq-pr38-clean-foreground.jpg), 119,958 bytes
- Screenshot SHA-256: `07623acdda2441105f42e81db0341da66e97130a96fc9b6517799324a9d3209a`

The 8.59 FPS result proves the diagnostic path can coexist with correct gameplay. It is not compared as a speed improvement because no matched counter-disabled control was supplied for this run.

### Last-eight-interval contention result

The automatic summary selected the final 8 of 38 reported intervals:

| Metric | Exact result |
|---|---:|
| Acquisitions | **131,075** |
| Acquisition rate | 1,946.333/s |
| Contention share | **21.858%** |
| Aggregate wait time | **46,558.568 ms** |
| Wait share | **69.135%** |
| Maximum single wait | 50.629 ms |
| Timed holds | 29,047 |
| Sampled hold time off CPU | **96.373%** |
| Off-CPU holds over 50 µs | 2,410 |

`wait share` divides aggregate waiter time by the selected intervals' aggregate wall time. `sampled hold time off CPU` divides measured owner-off-CPU time by sampled lock-hold time. These are contention diagnostics, not frame-rate percentages.

#### Ownership concentration

- Worker owners: **28,412 of 28,648** classified contentions
- Main-thread owners: 236 of 28,648
- Worker owner off-CPU time: **4,098.541 of 4,104.482 ms**
- Main-thread owner off-CPU time: 5.940 of 4,104.482 ms
- Bucket 298: **129,641 acquisitions, 28,650 reported hot-bucket contentions, zero wait-channel changes**, and 46,558.568 ms wait

A **bucket** is one slot in the hashed sleep-queue table. A **wait channel** identifies the condition address currently mapped to that slot; zero changes means the reported channel stayed the same throughout the selected tail.

The summary reports 28,648 classified contentions but 28,650 in the independently accumulated hot-bucket field. Both exact values are preserved here. The two-event accounting difference is unresolved, but it does not change the observed concentration in workers and bucket 298.

### Source, build, and review proof

- Repository: [`deucebucket/shadPS4`](https://github.com/deucebucket/shadPS4)
- Tracking: [issue #25](https://github.com/deucebucket/shadPS4/issues/25), closed completed
- Reviewed and merged change: [PR #38](https://github.com/deucebucket/shadPS4/pull/38)
- Final review proof: [PR #38 comment](https://github.com/deucebucket/shadPS4/pull/38#issuecomment-5374210075)
- Source commits:
  - `8e5552bb58f0471c13422a52206cbf092f1b1aaf` — sleep-queue contention ownership measurement
  - `81c84705723748a5d2cc20f2234d1ede296b263d` — decimal interval validation
- Merge commit: `8d1a5ba8043f2edf02f4ce9a578872d2308f8b92`
- Diff: 5 files, 671 insertions, 3 deletions
- Clean build: Flatpak SDK 25.08, 2,294 steps, exit 0
- Additional validation: four focused Python tests, Bash syntax, and `git diff` checks passed
- The opt-in counters leave the disabled/default lock path unchanged.

### Foreground-tested versus final merged binary

| Artifact | Source identity | Size | SHA-256 | Foreground status |
|---|---|---:|---|---|
| Reviewed pre-merge binary | `81c84705723748a5d2cc20f2234d1ede296b263d` | 374,261,272 bytes | `056abf846017cd06b226a94f4497b12d256558642f21ffa00f404d8da5e2a22d` | Exact run above |
| Final merged binary | `v.0.18.0-65-g8d1a5ba8` | 374,261,256 bytes | `bfa709562063af7ade622030e05c6d4f2985da8357d580c27da1970c3fe2caf4` | No separate foreground run |

The tested source tree and merge tree are identical. The final binary changed only through SCM identity/relink, so source behavior is equivalent; nevertheless, this log does **not** claim a separate foreground test of the merged-identity binary.

The final merged binary is byte-identical in:

- active build: `/home/deck/Projects/shadPS4-sync-clean/build-deck/shadps4`
- stable build: `/home/deck/Projects/shadPS4-deck-runtime/build-deck/shadps4`
- archive: `/home/deck/Games/shadPS4-second-son/builds/8d1a5ba8-sleepq-stats/shadps4`

### Published raw evidence

| Artifact | Published file | Size | SHA-256 |
|---|---|---:|---|
| MangoHud summary | [performance-summary.txt](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-sleepq-pr38-performance-summary.txt) | 1,070 bytes | `7de2e13c7a4c139f81a520802d88394583704f137dfb54927a386e4c76c4e6bf` |
| Sleep-queue summary | [sleepq-summary.txt](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-sleepq-pr38-summary.txt) | 647 bytes | `fd69d5d981bc3beb50f0aa1bfc9c451fc556055b33a18625e7d786574f8c097c` |
| System/build record | [system.txt](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-sleepq-pr38-system.txt) | 5,166 bytes | `3a99fff49868e544984714fad9cebb08509cc6194e20f12c6c9668e91c15a442` |
| Full console | [console.log](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-sleepq-pr38-console.log) | 241,461 bytes | `14ac1c3d6fdcbe54dc916bc71bb595e27e5f09222633994f905f363157847196` |

### Merged and PR #38 completion snapshot

- PR #38: reviewed and merged
- Issue #25: closed completed
- Topic `diag/sleepq-contention-stats`: pruned locally and remotely
- Both stable worktrees: clean and synchronized at `8d1a5ba8043f2edf02f4ce9a578872d2308f8b92`
- `/home/deck/Games/shadPS4-second-son/sleepq-stats.txt`: `0`
- GPU performance level: restored to `auto`
- Run exit status: 0
- Emulator process: not running
- Upstream remains fetch-only and untouched.

That `0` / `auto` / no-emulator state was the verified PR #38 completion snapshot. Issue #39's later foreground A/B temporarily selected sleep-queue statistics `1` and GPU `high`; the test is now complete, the candidate is rejected, and those temporary test settings were not accepted.

Decision: **merged as behavior-neutral, opt-in diagnostic infrastructure**. The evidence identifies a bounded worker-placement experiment; it does not claim a performance improvement.

### PR #38 completion baseline and later-test caveat

- CMake flag: `ENABLE_USERFAULTFD=OFF`
- `/home/deck/Games/shadPS4-second-son/readback-window-kb.txt`: `512`
- `/home/deck/Games/shadPS4-second-son/readback-batch-limit.txt`: `1`
- `/home/deck/Games/shadPS4-second-son/gpu-performance-level.txt`: `high` for the dedicated profile; source default remains `auto`
- CPU governor: `powersave`; no launcher override
- `/home/deck/Games/shadPS4-second-son/sleepq-lock.txt`: `spin`
- `/home/deck/Games/shadPS4-second-son/sleepq-spins.txt`: `256` (ignored while spin mode is selected)
- `/home/deck/Games/shadPS4-second-son/sleepq-stats.txt`: `0` at rest; diagnostics remain opt-in
- `/home/deck/Games/shadPS4-second-son/sleepq-stats-interval.txt`: `16384`
- Emulator process: not running
- `deck-second-son`: exact merged PR #38 state, `8d1a5ba8043f2edf02f4ce9a578872d2308f8b92`
- Stable merged binary SHA-256: `bfa709562063af7ade622030e05c6d4f2985da8357d580c27da1970c3fe2caf4`
- Live SteamOS `GpuPerformanceLevel`: restored to `auto`
- Upstream: fetch-only and untouched

The list above records the verified PR #38 completion baseline. Issue #39 / PR #40 subsequently used temporary foreground diagnostic settings; the completed result is documented below and does not promote the rejected CPU-3 mask.

## Rejected fifth worker CPU — issue #39 / merged PR #40 — 2026-08-21

### RR — Really Readable rundown

- **What happened — Proven:** the matched foreground A/B added CPU 3 to the four-CPU worker mask. Worker off-CPU time per aggregate wall second fell **64.8%**, from 63.984 to 22.522 ms/s, but median FPS fell **13.5%**, from 9.91 to 8.57, and median frame time worsened **15.6%**, from 100.92 to 116.63 ms.
- **What it means:** the fifth slot changed the intended scheduler pressure, but it made the game slower. The candidate `0,1,3,6,7` mask is rejected; `0,1,6,7` remains selected.
- **Why — Proven:** **worker off-CPU rate** divides worker-owned off-CPU milliseconds by the aggregate wall time represented by the selected diagnostic intervals. This normalizes runs of different lengths. A lower rate is evidence that scheduling pressure changed, but it is not a speedup when foreground frames arrive more slowly.
- **Why — Inference:** CPU 3 shares a physical core with the CPU-2 `shadPS4:GpuComm` thread, so the extra worker may have competed with latency-sensitive GPU communication. The topology makes that a plausible explanation, but this experiment did not directly prove the causal mechanism.
- **What the next test proves — Unknown:** another mask must avoid that suspected sibling conflict, reduce the targeted wait, and match or improve FPS and frame time while preserving the same visuals, audio, controls, and stability.

### Current truth

| Class | Claim | Evidence |
|---|---|---|
| **Proven** | Both masks reached the same correctly rendered foreground Fish Cannery view and exited cleanly. | Matched screenshots and exit-0 runs |
| **Proven** | Adding CPU 3 reduced the normalized worker off-CPU rate but regressed median FPS and frame time. | Exact performance and sleep-queue summaries below |
| **Inference** | Sharing CPU 3's physical core with the CPU-2 GPU communication thread likely caused the tradeoff. | Deck CPU topology plus the direction of the matched result; no direct causal trace |
| **Unknown** | Whether another non-conflicting worker placement can reduce waiting and improve gameplay. | No accepted successor A/B yet |

### Matched foreground A/B

| Metric | Control `0,1,6,7` | Candidate `0,1,3,6,7` | Result |
|---|---:|---:|---:|
| Run | `20260821-142141-fork` | `20260821-142512-fork` | Both exit 0 |
| MangoHud samples | 1,739 | 1,944 | Exact retained summaries |
| Median FPS | **9.91** | **8.57** | **−13.5%** |
| Median frame time | **100.92 ms** | **116.63 ms** | **+15.6%** |
| FPS 1% low | 7.43 | 7.30 | Lower |
| Worker-owned off-CPU time | 3,926.670 ms | 1,459.799 ms | Lower |
| Aggregate interval wall time | ~61.369 s | ~64.818 s | Normalization base |
| Worker off-CPU rate | **63.984 ms/s** | **22.522 ms/s** | **−64.8%** |
| Wait share | 64.469% | 18.715% | Lower |

The lower wait figures prove the selector affected the intended scheduling signal. The slower frame result fails the performance gate, so they do not justify selecting the candidate.

#### Control — retained mask

![Foreground Fish Cannery control with worker CPUs 0,1,6,7](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-worker-mask-control-foreground.jpg)

- Screenshot: [JPEG](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-worker-mask-control-foreground.jpg), 122,729 bytes, SHA-256 `17496f3a98cea3251bd6dbfcd5538b5d856eb8baebe9f0a02d6097583d449067`
- [Performance summary](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-worker-mask-control-performance-summary.txt), 1,068 bytes, SHA-256 `42cd8e58a0ae0f645be36973ed8012bcb78f8fbf8f0cabf00631acff98a04f36`
- [Sleep-queue summary](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-worker-mask-control-sleepq-summary.txt), 647 bytes, SHA-256 `99e58da839f5f651dd0cd8bbb40b94c72a0a4b6ce18385327476bb99677ecee5`
- [System record](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-worker-mask-control-system.txt), 5,255 bytes, SHA-256 `2d45a3a5700c3d8a68cf6403d28d918745cbca52a314a0a13bc56936eb2db478`

#### Candidate — rejected CPU-3 mask

![Foreground Fish Cannery candidate with worker CPUs 0,1,3,6,7](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-worker-mask-cpu3-foreground.jpg)

- Screenshot: [JPEG](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-worker-mask-cpu3-foreground.jpg), 120,659 bytes, SHA-256 `1e0f579235b593322515d787f01a91782dba1a81115d822dc2a1c5f13fc3457b`
- [Performance summary](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-worker-mask-cpu3-performance-summary.txt), 1,068 bytes, SHA-256 `c5a73c43be052c3d8dfa5bfebb4b7727f3d3bcf6339db93e3da763da13fbe165`
- [Sleep-queue summary](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-worker-mask-cpu3-sleepq-summary.txt), 646 bytes, SHA-256 `3166cb240f764b75147ed31abde5c990992c5d933f161690f1e951179d989eef`
- [System record](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-worker-mask-cpu3-system.txt), 5,257 bytes, SHA-256 `947929789780acef97574dde555ce59a51f8125f11dd13b14f024175ba829ba0`

The screenshots are proof of scene correctness and reachability, not proof that the candidate is faster. The retained summaries supply the performance decision.

### Source, review, and PR-completion state

- Repository: [`deucebucket/shadPS4`](https://github.com/deucebucket/shadPS4)
- [Issue #39](https://github.com/deucebucket/shadPS4/issues/39): closed completed
- [PR #40](https://github.com/deucebucket/shadPS4/pull/40): reviewed and merged
- [Final review proof](https://github.com/deucebucket/shadPS4/pull/40#issuecomment-5374344030)
- Source commits: `dd69c99bfb7bb0564961cf4ef5dd6d8e6362c978`, `a4b0b5146bec1daf7b37cf1ca53d09db314f0be4`
- Merge commit: `5576edbb39f041dc8e79e8e3110601032e7214e8`
- Merged behavior: opt-in validated worker-mask selection plus the negative-result record; the rejected mask is not the default
- Selected worker mask: `0,1,6,7`
- Sleep-queue statistics: `0` at rest
- Live SteamOS GPU property: restored to `auto`
- Emulator: not running
- Stable source worktree: clean and synchronized at the merge
- Topic branch: pruned locally and remotely
- Upstream: fetch-only and untouched

Decision: **merge the reusable fail-closed selector and the negative-result record; reject the CPU-3 candidate.** This is not a performance win.

## Rejected 256 KiB readback window — issue #41 — 2026-08-21

### RR — Really Readable rundown

- **What happened — Proven:** the same exact binary, safe worker mask, foreground launch path, and Fish Cannery checkpoint were tested with the retained 512 KiB readback window and a 256 KiB candidate. The candidate downloaded **52.0% fewer bytes**, but issued requests **45.6% faster**, median FPS fell **13.2%**, and median frame time worsened **15.2%**.
- **What it means:** making each GPU-to-CPU transfer smaller did not make gameplay faster. The 256 KiB candidate is rejected and 512 KiB remains selected.
- **Why:** a **precise-readback window** is the neighboring guest-memory region synchronized around a CPU request. Halving the window reduced copied data and finish time, but left useful neighboring ranges protected or dirty more often, so the emulator faulted and synchronized more frequently. The extra coherence events outweighed the cheaper individual copies.
- **What the next test proves — Unknown:** future work must eliminate or combine required GPU completions while keeping synchronization order and the 512 KiB coherence window. The measured direction, together with the earlier 4 KiB request storm, does not justify testing 128 or 64 KiB next.

### Current truth

| Class | Claim | Evidence |
|---|---|---|
| **Proven** | The 256 KiB run reached the same correct, controllable foreground cannery checkpoint and exited 0. | Screenshot, performance summary, and system record below |
| **Proven** | The candidate copied less data and spent a smaller share in finish work, but generated requests faster and slowed frames. | Exact final-eight-interval summaries and MangoHud results |
| **Inference** | More frequent coherence faults/synchronizations outweighed the cheaper transfers. | Request rate +45.6% alongside bytes −52.0% and FPS −13.2% |
| **Unknown** | Which synchronization-order-preserving design can reduce the number of GPU completions. | No accepted completion-reduction candidate yet |

### Matched 512/256 KiB comparison

| Metric | 512 KiB control | 256 KiB candidate | Candidate change |
|---|---:|---:|---:|
| Run | `20260821-142141-fork` | `20260821-143453-fork` | Both exit 0 |
| MangoHud samples | 1,739 | 1,959 | Exact retained summaries |
| Median FPS | **9.91** | **8.60** | **−13.2%** |
| Median frame time | **100.92 ms** | **116.24 ms** | **+15.2%** |
| FPS 1% low | 7.43 | 6.57 | Lower |
| Final-tail requests | 1,024 | 1,024 | Same sample count |
| Request rate | **74.413/s** | **108.366/s** | **+45.6%** |
| Downloaded bytes | **210,883,008** | **101,263,680** | **−52.0%** |
| Amplification | 25,742.555× | 12,361.289× | Lower |
| Copies per request | 142.568 | 98.521 | Lower |
| Finish total | 3,210.077 ms | 1,959.879 ms | Lower |
| Finish share | 23.327% | 20.741% | Lower |

**Amplification** compares downloaded bytes with the tiny guest-requested byte count. **Copies per request** counts the average buffer-copy work caused by one request. Both improved, but the request-rate increase and foreground regression make the overall candidate a loss.

![Foreground Fish Cannery proof with the rejected 256 KiB window](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-readback-256-foreground.jpg)

The screenshot proves correct foreground rendering and checkpoint reachability, not a speedup.

### Published exact evidence

| Artifact | File | Size | SHA-256 |
|---|---|---:|---|
| 512 KiB control readback summary | [readback summary](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-readback-512-control-summary.txt) | 547 bytes | `f58fe82a41455fe879ad5b01098d6fbc978f071fa8bbb8eaf2da9eb9e9588126` |
| 256 KiB screenshot | [JPEG](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-readback-256-foreground.jpg) | 123,051 bytes | `00fa07cf5aad2bb7e90ccf6b989eabfdae6ef5c6b877bbe0de2fe6d9f11c0114` |
| 256 KiB performance summary | [performance-summary.txt](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-readback-256-performance-summary.txt) | 1,067 bytes | `870368ae22b3782bbca91dc7971ec471c437e7f698172d8f05abf105eba505b1` |
| 256 KiB readback summary | [readback summary](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-readback-256-summary.txt) | 528 bytes | `86f3fc90c05889686c941e7cb75c6ba4d3ac57e6e2d09913fc16e2c0f57320e2` |
| 256 KiB system record | [system.txt](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-readback-256-system.txt) | 5,216 bytes | `3c6a257dfa6d56e48d60963af6badc557e4d8af4b63ede2c198209fb4aa17a6f` |

The control's foreground screenshot, performance summary, and system record are published in the immediately preceding PR #40 entry. The candidate console was retained locally at 192,591 bytes with SHA-256 `20c6b7441ef96c72212cb1dd58d95889479639f327620c5e8f9129235f15ece6`; the full log is not required to reproduce the exact published summaries.

### Decision and restored state

- [Issue #41](https://github.com/deucebucket/shadPS4/issues/41): closed not planned
- [Exact result comment](https://github.com/deucebucket/shadPS4/issues/41#issuecomment-5374452625)
- Source changes: none
- Branch or PR: none
- Exact binary in both runs: SHA-256 `bfa709562063af7ade622030e05c6d4f2985da8357d580c27da1970c3fe2caf4`
- Selected readback window: `512` KiB
- Selected worker mask: `0,1,6,7`
- Sleep-queue statistics: `0`
- Live SteamOS GPU property: restored to `auto`
- Emulator: not running
- Upstream: untouched

Decision: **reject 256 KiB and do not continue to 128/64 KiB on this design.** Future work returns to reducing required completion count while preserving ordering.

## Precise-readback fault sites identified — issue #42 / merged PR #43 — 2026-08-21

### RR — Really Readable rundown

- **What happened — Proven:** a bounded diagnostic paired each precise-readback request with the guest instruction pointer (**fault PC**) and 4 KiB memory page that triggered it. A 156-second foreground run found a small, repeatable caller set, and a separate exact-merge run reproduced the dominant sites while rendering Delsin and the lit cannery correctly.
- **What it means:** the project can now investigate specific guest instructions instead of treating every readback as an anonymous event. This is diagnostic infrastructure, **not an FPS gain**, and it does not prove that any identified readback is unnecessary.
- **Why:** the signal handler only captures the instruction pointer and forwards it through the existing readback path. Fixed-size accounting and logging occur later on `shadPS4:GpuComm`; the change adds no new logging or allocation inside the signal handler. Statistics-off behavior, the 512 KiB window, synchronization, page protection, and tracker semantics remain unchanged.
- **What the next test proves — Unknown:** each dominant site needs a separate bounded issue that explains the memory operation and proves whether required completion work can be reduced without corrupting rendering, guest memory, or protection/tracker ordering.

### Current truth

| Class | Claim | Evidence |
|---|---|---|
| **Proven** | The bounded diagnostic identifies repeatable fault-PC/page pairs and remains legacy-parser compatible. | Merged source, parser tests, two foreground runs, exact summaries |
| **Proven** | Offline raw SELF disassembly identifies the three exact machine instructions. | `rep movsq`; `vmovaps %xmm4,(%rcx)`; `mov 0x4(%rax),%eax` |
| **Inference** | `libc.prx+0x45dfe` is inside a memmove-like routine. | The exact instruction is a repeated 64-bit copy, but no function symbol proves the name |
| **Unknown** | Whether any caller can safely avoid or combine a GPU completion. | No caller-specific behavior change has been tested |

### How the diagnostic works

A **program counter (PC)** identifies the instruction being executed. On a protected-memory fault, the signal handler reads that PC and passes it beside the existing 8-byte read/write request. On `shadPS4:GpuComm`, the opt-in statistics path groups the PC with the containing 4 KiB page in a fixed-size hot-site table. This pairing answers both “which instruction?” and “which memory page?” without changing the readback itself.

The parser remains compatible with older logs that do not contain `hot_sites=[...]`; those logs simply produce an empty hot-site list. When statistics are off, the new accounting is inactive and normal readback semantics remain unchanged.

### Longer diagnostic run — source commit `c6b1715f`

- Run: `/home/deck/Games/shadPS4-second-son/runs/20260821-144846-fork`
- Duration: 156 seconds
- Exit status: 0
- Visual result: correct lit foreground cannery gameplay
- Audio: 48 kHz stereo output opened
- MangoHud samples: 1,705
- FPS: mean 14.07, median **8.93**, 1% low **7.31**
- Median frame time: **111.94 ms**
- Important limitation: the mean includes loading/menu time and is not a steady-state performance claim
- Exact tested binary: 374,288,648 bytes, SHA-256 `63de03ece4d96a9a28ccbfb56b386878314fe36c7dbeca11866244f18a0eefb9`

![Longer foreground fault-site diagnostic run](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-fault-sites-foreground.jpg)

The screenshot is 123,445 bytes with SHA-256 `6212a52b1e5677b0fc0430ec59699ac7939cf7fb298eeb99c2106aa8495dbdbe`. It proves the diagnostic coexisted with correct foreground rendering; it does not prove a speedup.

#### Final eight readback intervals

| Metric | Exact result |
|---|---:|
| Requests | 1,024 |
| Writes / reads | 545 / 479 |
| Downloaded bytes | 197,200,960 |
| Amplification | 24,072.383× |
| Finish total | 3,327.092 ms |
| Finish share | 21.911% |

#### Dominant sites

| Module-relative site | Raw PC and page | Tail result | Exact instruction / interpretation |
|---|---|---:|---|
| `libc.prx+0x45dfe` | `0x809b1dfe @ 0x2edaf8000` | 272 writes | **Proven instruction:** `rep movsq`; **inference:** memmove-like routine |
| `eboot.bin+0x349827` | `0xb49827 @ 0x24bf86000` | 136 writes | **Proven instruction:** `vmovaps %xmm4,(%rcx)` |
| `eboot.bin+0x350ca4` | `0xb50ca4` with changing pages | repeated reads | **Proven instruction:** `mov 0x4(%rax),%eax` |

Loader ranges in the console and the retained live process map prove the module-relative mappings. The third site follows changing pages, so its stable fact is the instruction address and repeated read behavior—not one permanent data page.

### Exact-merge foreground proof — merge `35f779e7`

- Run: `/home/deck/Games/shadPS4-second-son/runs/20260821-145742-fork`
- Source identity: `35f779e757f787cfeb076b8ea77957f0b4d4f40d`
- Exit status: 0
- Visual result: Delsin and the correctly lit cannery rendered in foreground Gamescope
- Samples: 699
- Median FPS: **9.98**
- Median frame time: **100.17 ms**
- FPS 1% low: **5.47**
- Mean FPS: 24.72, contaminated by startup/menu time and **not** a steady-state gain
- Tail: 1,024 requests, 586 writes / 438 reads, 158,575,936 downloaded bytes, 19,357.414× amplification, 3,441.011 ms finish, 19.961% finish share
- Dominant writes reproduced: libc site 294, eboot write site 146

![Exact-merge foreground proof with Delsin visible](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-fault-sites-merged-foreground.jpg)

The exact-merge screenshot is 118,912 bytes with SHA-256 `4c37ebf852e653c7d3e15c142fe8b5f665ee812059b0f78f377dfc13a5cc045e`.

### Published exact evidence

| Artifact | File | Size | SHA-256 |
|---|---|---:|---|
| Longer-run screenshot | [JPEG](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-fault-sites-foreground.jpg) | 123,445 bytes | `6212a52b1e5677b0fc0430ec59699ac7939cf7fb298eeb99c2106aa8495dbdbe` |
| Longer-run console | [console.log.gz](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-fault-sites-console.log.gz) | 19,534 bytes | `0f49593c9600be9b3adb3d5e93941d40f9b90e0e33b3fa5b6fa50bc80e6c2fad` |
| Longer-run performance summary | [performance-summary.txt](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-fault-sites-performance-summary.txt) | 1,067 bytes | `56eebb75e59242c9f68f42433642f8029b70d295489c35955c6eec52720b2e69` |
| Longer-run process map at 140 seconds | [process-maps-140s.txt](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-fault-sites-process-maps-140s.txt) | 224,553 bytes | `d88281e6b7966b152538590c7c0394761efd2897868540b7e13dd3e4805b87ad` |
| Longer-run tail-8 readback summary | [readback-summary.txt](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-fault-sites-readback-summary.txt) | 720 bytes | `9d6f7ca2bd8c19f367c011d62e081f3ae055bb44b2517e9b6c50c97e99508ec4` |
| Exact-merge screenshot | [JPEG](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-fault-sites-merged-foreground.jpg) | 118,912 bytes | `4c37ebf852e653c7d3e15c142fe8b5f665ee812059b0f78f377dfc13a5cc045e` |
| Exact-merge performance summary | [performance-summary.txt](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-fault-sites-merged-performance-summary.txt) | 1,064 bytes | `742d671673083f8d3e034af6507b07d620848cadd165e6868fde096d0d48ef9f` |
| Exact-merge tail-8 readback summary | [readback-summary.txt](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-fault-sites-merged-readback-summary.txt) | 723 bytes | `5d6ebc983ec29c134e1dc2bc1a8f01708ece4b42e97d8ceb75585615117f7ed3` |

The uncompressed longer-run console is 165,225 bytes with SHA-256 `34e7d51350f62450568f8a862fecaa6925ecc269956054f67136f506d8cd47e8`; the published copy is compressed without changing its content.

### Source, review, and final state

- Repository: [`deucebucket/shadPS4`](https://github.com/deucebucket/shadPS4)
- [Issue #42](https://github.com/deucebucket/shadPS4/issues/42): closed completed
- [PR #43](https://github.com/deucebucket/shadPS4/pull/43): reviewed and merged
- [Final review proof](https://github.com/deucebucket/shadPS4/pull/43#issuecomment-5374656143)
- Source commit: `c6b1715fca6041d259ed8852ffb5d1b0cdadaed4`
- Results/changelog commit: `19ec7a9e714c1788c1bf1fc6ad45db96b8c54ce3`
- Merge commit: `35f779e757f787cfeb076b8ea77957f0b4d4f40d`
- Final diff: 8 files, 154 insertions, 23 deletions
- Validation: build passed; four focused parser/sleep-queue tests passed; parser remains compatible with legacy logs
- Final merged binary: 374,288,648 bytes, SHA-256 `fc9aa914eed986a1331b96e627723d67ed0a3fb4b270c6982527e78afec45414`, embedded identity `v.0.18.0-71-g35f779e7`
- Stable source worktree: clean and synchronized at the merge
- Build worktree at PR #43 completion: detached at the merge; later diagnostic work may reuse it
- Topic `diag/precise-fault-sites`: pruned locally and remotely
- Selected readback window / batch limit: `512` KiB / `1`
- Selected worker mask: `0,1,6,7`
- Sleep-queue statistics: `0`
- Live SteamOS GPU property: restored to `auto`
- Emulator: not running
- Upstream: fetch-only and untouched

Decision: **merge the behavior-neutral diagnostic and investigate each caller separately.** No FPS gain is claimed, and no identified call site is approved for bypass or relaxed synchronization.

## Fault operand context captured — issue #44 / merged PR #45 — 2026-08-21

### RR — Really Readable rundown

- **What happened — Proven:** the diagnostic now captures the supplied x86-64 fault context—`RIP`, `RAX`, `RCX`, `RDX`, `RSI`, `RDI`, `RBP`, and `RSP`—and carries it through the existing readback path. In foreground gameplay, the dominant libc copy stayed between 176 and 1,584 bytes, while the eboot `vmovaps` result demonstrated that an unrelated register must not be mistaken for transfer size.
- **What it means:** a separate experiment can test a smaller window only for the dominant libc copy site, sized from observed operands. The global 512 KiB path and every readback remain unchanged in this PR.
- **Why:** the signal handler reads only the host-provided fault-context structure. It does not dereference guest memory and performs no allocation, formatting, or logging. Bounded aggregation and output occur later on `shadPS4:GpuComm`. The parser remains compatible with logs that do not contain context.
- **What the next test proves — Unknown:** an opt-in libc-site window A/B must reduce finish work or amplification, preserve the complete copy range and all tracker/protection semantics, and improve matched foreground FPS before it can be considered.

### Current truth

| Class | Claim | Evidence |
|---|---|---|
| **Proven** | Operand context can be captured without changing readback behavior and while preserving correct foreground gameplay/audio. | Exact `ca779318` run, exit 0, screenshot, log, 4/4 tests |
| **Proven** | The dominant libc site showed `RDX=176–1,584` bytes and `RCX=22–198` remaining qwords; its destination stayed in one page while sources changed. | Tail-eight context summary and exact log |
| **Proven** | At `vmovaps %xmm4,(%rcx)`, `RCX` is the 16-byte destination and `RDX` is not an operand. | Exact disassembly plus captured register values |
| **Inference** | A smaller site-specific window may reduce excess download work for the libc copy. | Observed copy bounds are much smaller than 512 KiB; no A/B exists yet |
| **Unknown** | The smallest safe site-specific window and its real foreground impact. | Requires a separate opt-in matched test |

### How context capture works

An x86-64 fault supplies a host context structure containing the stopped CPU registers. The handler copies those register values into a small fixed record and follows the existing readback path. It does **not** read through guest pointers such as `RSI` or `RDI`; those numeric addresses are only recorded. On `shadPS4:GpuComm`, the opt-in bounded table keeps the last register set and minimum/maximum `RCX` and `RDX` values for the hottest site.

Older readback logs remain valid: if `top_context=[...]` is absent, the parser returns no context instead of failing. When statistics are disabled, no context aggregation is performed. Synchronization, page protection, tracker transitions, readback window, and downloaded data are unchanged.

### Foreground run

- Run: `/home/deck/Games/shadPS4-second-son/runs/20260821-150756-fork`
- Source: `ca779318dd78d80202a01a9bbef7d9fffeecaa5e`
- Duration: 86 seconds
- Exit status: 0; no fatal, assertion, device-loss, or segmentation marker
- Visual result: correct lit Fish Cannery with Delsin rendered in foreground Gamescope
- Audio: 48 kHz stereo path opened
- MangoHud samples: 838
- FPS: mean 23.43, median **10.00**, 1% low **7.49**
- Median frame time: **100.02 ms**
- Important limitation: mean FPS includes startup/menu time and is not a steady-state result or FPS-gain claim
- Exact binary: 374,302,576 bytes, SHA-256 `cdd80dcc43d9f12c3020b24d63d326af20607838099bce448f7a21f43b5dbec5`

![Foreground operand-context diagnostic with Delsin visible](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-fault-context-foreground.jpg)

The screenshot is 120,284 bytes with SHA-256 `d7872050839c8836e16bb17ac65b81326941d4a9751d7bbb6d0c9493e3d6b88d`. It proves foreground correctness and reachability, not a speedup.

#### Final eight readback intervals

| Metric | Exact result |
|---|---:|
| Requests | 1,024 |
| Writes / reads | 584 / 440 |
| Downloaded bytes | 168,263,104 |
| Amplification | 20,539.930× |
| Finish total | 3,651.618 ms |
| Finish share | 22.450% |

### What the registers actually mean

#### Dominant libc `rep movsq`

- Site/page: `0x809b1dfe @ 0x2edaf8000`, mapped to `libc.prx+0x45dfe`
- Tail count: 292 sampled writes
- `RDX`: `0xb0–0x630`, or **176–1,584 bytes**
- `RCX`: `0x16–0xc6`, or **22–198 remaining qwords**
- Destination: `RDI` remained within page `0x2edaf8000`
- Source: `RSI` moved among changing `0x201...` ranges

**Proven:** those are the captured register ranges and the exact `rep movsq` instruction. **Inference:** within the symbol-unproven memmove-like routine, `RDX` represents the original byte count while `RCX` is the remaining repeated qword count at the sampled fault. The site-specific test must account for both the complete original range and the in-progress position.

#### Eboot `vmovaps`

- Site/page: `0xb49827 @ 0x24bf86000`, mapped to `eboot.bin+0x349827`
- Exact instruction: `vmovaps %xmm4,(%rcx)`
- Actual destination: `RCX=0x24bf86000`
- Transfer performed by this instruction: 16 bytes
- Captured `RDX=0x1e00000`: unrelated to this instruction

This is the instruction-aware lesson: a register is not a “size” merely because it represented a size in another routine. The decoded operands decide which captured registers matter.

### Published exact evidence

| Artifact | File | Size | SHA-256 |
|---|---|---:|---|
| Foreground screenshot | [JPEG](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-fault-context-foreground.jpg) | 120,284 bytes | `d7872050839c8836e16bb17ac65b81326941d4a9751d7bbb6d0c9493e3d6b88d` |
| Performance summary | [performance-summary.txt](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-fault-context-performance-summary.txt) | 1,065 bytes | `b19c838cb6cfeb7732ffcb8a1d67ce8964e78d9ec698bccc2a58d1bf5d13a720` |
| Context-aware tail-eight summary | [readback-summary.txt](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-fault-context-readback-summary.txt) | 843 bytes | `a04591bce71c983c9f37f17757d60cb68a746e68f37242a84b77cfd67e11814b` |
| Compressed console | [console.log.gz](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-fault-context-console.log.gz) | 15,477 bytes | `91e4cfb72ef691221b72cd3a47b64ea209c3ecb3bf35feb409f2e6aacb07b867` |

The uncompressed console is 128,674 bytes with SHA-256 `4d95e7fb5cd17f98e36ee3204592f7a190a5d716a9380d9a9aa79f7b432e71b6`; the published compressed copy preserves its content.

### Source, review, and PR-completion record

- Repository: [`deucebucket/shadPS4`](https://github.com/deucebucket/shadPS4)
- [Issue #44](https://github.com/deucebucket/shadPS4/issues/44): closed completed
- [PR #45](https://github.com/deucebucket/shadPS4/pull/45): reviewed and merged
- [Final review proof](https://github.com/deucebucket/shadPS4/pull/45#issuecomment-5374804498)
- Source commit: `ca779318dd78d80202a01a9bbef7d9fffeecaa5e`
- Results/changelog commit: `106e3890510bacf5f18a700b8dc86fc61d9d8279`
- Merge commit: `d200dd494e20a1bf222112f6f42a2ba4cb95574b`
- Final merged diff: 10 files, 269 insertions, 34 deletions
- Validation: LLVM 20 / Freedesktop 25.08 build passed; four focused parser/sleep-queue tests passed; legacy logs remain compatible
- Exact foreground-tested binary: 374,302,576 bytes, SHA-256 `cdd80dcc43d9f12c3020b24d63d326af20607838099bce448f7a21f43b5dbec5`
- Exact-merge foreground binary: not separately tested or claimed in this entry
- PR-completion branch/build snapshot may be superseded by the next bounded diagnostic; no current worktree claim is made here
- Readback semantics: unchanged; this PR does not bypass or resize any readback
- Upstream: fetch-only and untouched

Decision: **merge the behavior-neutral context diagnostic and move to a separate libc-site-specific window A/B.** No FPS gain is claimed.

## 64 KiB libc-site window rejected — issue #46 / closed unmerged draft PR #47 — 2026-08-21

### RR — Really Readable rundown

- **What happened — Proven:** an exact-binary foreground A/B compared the normal 512 KiB path with a 64 KiB window only at write-site PC `0x809b1dfe`. The candidate cut tail-eight finish time from 3,575.905 to 2,490.485 ms, but median FPS stayed flat at 9.97 versus 9.96 and both settled final-600 windows had the same 8.586 median FPS.
- **What it means:** the game did not get faster. Draft PR #47 is closed unmerged, issue #46 is closed not planned, and the external site selector is restored to `off`.
- **Why:** the narrower window made each group of readbacks cheaper to finish, but it also caused more follow-up faults. Request rate rose 62.133→89.851/s and downloaded bytes rose 173,711,168→188,956,288, erasing the timing benefit before it reached gameplay.
- **What the next test proves — Unknown:** another design must reduce finish cost without increasing request frequency or downloaded bytes, then improve a matched 512 KiB foreground control while preserving rendering, audio, memory, and tracker/protection ordering.

### Question and acceptance gate

The experiment asked whether the operand evidence from PR #45 could safely narrow only the dominant libc write site's readback window. A **site window** is a smaller GPU-to-CPU download range used only when one exact faulting instruction is observed; all other sites keep the normal 512 KiB window.

Success required correct foreground gameplay plus a measurable median FPS or frame-time improvement without shifting the cost into extra readback requests or bytes. The candidate preserved correctness but failed the performance and total-work gates.

### Current truth

| Class | Claim | Evidence |
|---|---|---|
| **Proven** | Both variants reached the same correctly lit Fish Cannery scene with Delsin, opened the 48 kHz stereo main output, and exited 0. | Exact screenshots, logs, and exit-status records |
| **Proven** | The candidate reduced tail-eight finish time 30.354%, but increased downloaded bytes 8.776% and request rate 44.611%. | Published tail-eight summaries and exact comparison |
| **Proven** | Median FPS changed −0.100%, median frame time changed +0.050%, and final-600 median FPS was identical. | Published performance summaries and comparison |
| **Inference** | Extra faults and downloads consumed the finish-time saving before it could improve gameplay. | Higher request rate/bytes alongside flat matched performance |
| **Unknown** | Whether a different caller-specific mechanism can retain the finish reduction without repeating work. | Requires a new bounded design and matched A/B |

### Foreground A/B

Both runs used the same candidate binary from source commit `0c6ff39d07cf0e160efdba1acd40f59cc9ebba51`, 374,310,080 bytes, SHA-256 `f84518d5cf739504aa796e25431999a08429fac5bfeaeaa0710bceb74e878c45`. The only tested selector difference was `off` versus `0x809b1dfe:64`.

| Measurement | 512 KiB control | Exact-site 64 KiB candidate | Candidate delta |
|---|---:|---:|---:|
| Run | `20260821-152323-fork` | `20260821-152534-fork` | — |
| Samples | 890 | 1,065 | — |
| Median FPS | **9.97** | **9.96** | **−0.100%** |
| Median frame time | **100.35 ms** | **100.40 ms** | **+0.050%** |
| 1% low | 5.80 FPS | 7.06 FPS | descriptive; run lengths differ |
| Mean FPS | 20.34 | 17.69 | startup/menu-contaminated; not the acceptance metric |
| Exit | 0 | 0 | both clean |

The equal-length settled tail confirms the headline result:

| Final 600 samples | Control | Candidate |
|---|---:|---:|
| Mean FPS | 8.926 | 9.025 |
| Median FPS | **8.586** | **8.586** |
| 1% low | 6.656 | 7.461 |
| Median frame time | 116.469 ms | 116.465 ms |
| 95th-percentile frame time | 133.451 ms | 132.844 ms |

The candidate's 1% low was higher in this run, but the required median performance signal did not move. That single lower-tail difference does not override the flat median and increased total work.

#### Final eight readback intervals

| Metric | Control | Candidate | Candidate delta |
|---|---:|---:|---:|
| Requests | 1,024 | 1,024 | — |
| Writes / reads | 584 / 440 | 614 / 410 | — |
| Selected-site hits | 0 | 506 | candidate path exercised |
| Downloaded bytes | 173,711,168 | 188,956,288 | **+8.776%** |
| Finish total | 3,575.905 ms | 2,490.485 ms | **−30.354%** |
| Request rate | 62.133/s | 89.851/s | **+44.611%** |

In plain language, “finish time” measures time spent completing the GPU timeline work needed for readback. It is only one part of the cost. The smaller site window improved that counter but forced the system through the readback path more often and moved more total data.

### Foreground correctness proof

![512 KiB control with Delsin in the correctly lit cannery](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-site-window-control-foreground.jpg)

![64 KiB exact-site candidate with Delsin in the same correctly lit cannery](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-site-window-candidate-foreground.jpg)

The control screenshot is 120,075 bytes with SHA-256 `d8736451f3e5916cfb988bba45ada078cad0051328c82ce9c551e5c1bdb839ef`. The candidate screenshot is 120,371 bytes with SHA-256 `2a9aa20547fef24d0608162d05cdb0dba37fad4743315b3555d596d5d25f802d`. They prove scene correctness and reachability, not a performance win.

### Published exact evidence

| Artifact | Size | SHA-256 |
|---|---:|---|
| [Control foreground JPEG](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-site-window-control-foreground.jpg) | 120,075 bytes | `d8736451f3e5916cfb988bba45ada078cad0051328c82ce9c551e5c1bdb839ef` |
| [Control performance summary](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-site-window-control-performance-summary.txt) | 1,064 bytes | `c163cdb3fb221ae996a9af232df0cb156fe8bc3fcb0cec906196891021466f19` |
| [Control tail-eight readback summary](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-site-window-control-readback-summary.txt) | 884 bytes | `93fc54768a259e7cebbda8a35ce8cd29920650faf50465e89a829c7a660b933e` |
| [Candidate foreground JPEG](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-site-window-candidate-foreground.jpg) | 120,371 bytes | `2a9aa20547fef24d0608162d05cdb0dba37fad4743315b3555d596d5d25f802d` |
| [Candidate performance summary](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-site-window-candidate-performance-summary.txt) | 1,067 bytes | `d94c4445a16a78ee1646ec06199148be9d14a68009a7c5fceb14ae031f9c1e2f` |
| [Candidate tail-eight readback summary](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-site-window-candidate-readback-summary.txt) | 836 bytes | `2831f7ccaff0a0643670c0281b1779261f1761214268d6d99077db0057ce15a7` |
| [Exact control/candidate comparison](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-site-window-comparison.txt) | 1,218 bytes | `b097fd1ac2c19f9cf0df24c1718809a4a8043d787e19712929eabd08cd5dbfe8` |

### Source and cleanup record

- Repository: [`deucebucket/shadPS4`](https://github.com/deucebucket/shadPS4)
- [Issue #46](https://github.com/deucebucket/shadPS4/issues/46): closed, not planned
- [Draft PR #47](https://github.com/deucebucket/shadPS4/pull/47): closed, unmerged
- [Exact issue result](https://github.com/deucebucket/shadPS4/issues/46#issuecomment-5375047532) / [review verdict](https://github.com/deucebucket/shadPS4/pull/47#issuecomment-5375049738)
- Candidate source commit: `0c6ff39d07cf0e160efdba1acd40f59cc9ebba51`
- Documentation/result commit preserved in the closed PR: `f5bbb39d0dc06b578fa78721bd758a317b8a54e0`
- Candidate binary: 374,310,080 bytes, SHA-256 `f84518d5cf739504aa796e25431999a08429fac5bfeaeaa0710bceb74e878c45`
- Candidate branch: pruned locally and remotely after rejection
- Restored source: stable `deck-second-son` and both test worktrees clean at merged PR #45 commit `d200dd494e20a1bf222112f6f42a2ba4cb95574b`
- Installed stable binary: 374,302,576 bytes, SHA-256 `ca9b7cd61c072b9114f47b0ace62a0595b676e1102204c76d11a153930da734b`
- Restored selectors: write-site window `off`; global window 512 KiB; workers `0,1,6,7`; sleep-queue statistics `0`; GPU `auto`; no emulator running
- Upstream: fetch-only and untouched

Decision: **reject the exact-site 64 KiB candidate and retain the 512 KiB control.** The lower finish-time counter is real, but there is no performance win and PR #47 was not merged.

## 256 KiB libc-site window accepted — issue #48 / merged PR #49 — 2026-08-21

### RR — Really Readable rundown

- **What happened — Proven:** the 256 KiB exact-site candidate improved settled median FPS and frame time in two foreground control/candidate pairs. The two-pair averages were +8.781% median FPS, +1.207% mean FPS, +1.909% 1% low, −8.063% median frame time, and −3.126% 95th-percentile frame time.
- **What it means:** this is the first accepted precise-readback window change for this scene. PR #49 is merged and `0x809b1dfe:256` is selected, but the result is still only about 9–10 FPS and is not real-time gameplay.
- **Why:** both candidates reduced downloaded bytes and finish time. Request rate rose, but unlike the rejected 64 KiB attempt, it did not erase the repeated settled median improvement.
- **What the next test proves — Unknown:** moving-camera, traversal, combat, and longer-session coverage must show that the improvement stays correct and useful when the workload changes.

### Scope and acceptance gate

This A/B covers the stationary Fish Cannery right-stick tutorial view only. A **site window** narrows GPU-to-CPU readback around one exact faulting instruction while every other site retains the 512 KiB global window.

Acceptance required two matched foreground pairs to preserve the lit scene, foreground geometry, UI, 48 kHz stereo main output, and clean exit while improving settled median pacing. A lower internal counter alone was not enough. Both pairs passed that narrow gate.

### Current truth

| Class | Claim | Evidence |
|---|---|---|
| **Proven** | Both 256 KiB candidates improved settled median FPS and median frame time against their immediately matched controls. | Two final-600 A/B pairs |
| **Proven** | Both candidates reduced downloaded bytes and finish time; request rate increased in both. | Four published tail-eight readback summaries |
| **Proven** | All four A/B runs and the exact-merge run preserved the tested scene/audio path and exited 0. | Foreground screenshots, logs, system/performance evidence |
| **Inference** | 256 KiB is a better balance than 64 KiB for this site because it trims excess download work without creating enough extra requests to erase the scene-level gain. | Repeated positive 256 KiB pairs versus the negative 64 KiB A/B |
| **Unknown** | Whole-game correctness, benefit during active movement/combat, and long-session stability. | Not measured by the stationary-scene pairs |

### Two-pair foreground A/B

All four runs used exact premerge commit `2178ab75ca467407da091dced8b61dcc7c8e1032` and the same 374,310,080-byte binary, SHA-256 `69eee84f901d257f7a546b0551f4259c7fe0f08043e833a568da8d21a04da3da`. Each candidate selected `0x809b1dfe:256`; each control selected `off`.

#### Settled final 600 samples

| Pair | Control median FPS | Candidate median FPS | FPS delta | Control median frame | Candidate median frame | Frame delta |
|---|---:|---:|---:|---:|---:|---:|
| 1: `153454` → `153735` | 8.585 | 9.510 | **+10.775%** | 116.488 ms | 105.148 ms | **−9.735%** |
| 2: `154101` → `154342` | 8.680 | 9.271 | **+6.809%** | 115.204 ms | 107.863 ms | **−6.372%** |

| Two-pair average | Control | Candidate | Delta |
|---|---:|---:|---:|
| Mean FPS | 9.1550 | 9.2655 | **+1.207%** |
| Median FPS | 8.6325 | 9.3905 | **+8.781%** |
| 1% low | 7.3615 | 7.5020 | **+1.909%** |
| Median frame time | 115.8460 ms | 106.5055 ms | **−8.063%** |
| 95th-percentile frame time | 121.1295 ms | 117.3425 ms | **−3.126%** |

#### Final eight readback intervals

| Pair | Variant | Downloaded bytes | Finish total | Request rate | Finish share | Site hits |
|---|---|---:|---:|---:|---:|---:|
| 1 | Control | 174,385,344 | 1,991.913 ms | 113.410/s | 22.061% | 0 |
| 1 | Candidate | 152,865,408 | 1,731.563 ms | 127.832/s | 21.616% | 359 |
| 1 | Delta | **−12.340%** | **−13.070%** | **+12.717%** | **−2.017%** | — |
| 2 | Control | 147,521,088 | 1,815.509 ms | 119.311/s | 21.153% | 0 |
| 2 | Candidate | 136,519,936 | 1,733.975 ms | 128.970/s | 21.839% | 365 |
| 2 | Delta | **−7.457%** | **−4.491%** | **+8.096%** | **+3.243%** | — |

The request-rate cost remains real. This candidate was accepted because both independent pairs also reduced total bytes and finish time and improved the required settled median pacing. The narrower 64 KiB candidate failed that same gate.

### Pair-one visual proof

![Pair-one 512 KiB control in the stationary Fish Cannery tutorial view](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-site-window-256-pair1-control-foreground.jpg)

![Pair-one 256 KiB exact-site candidate in the same stationary view](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-site-window-256-pair1-candidate-foreground.jpg)

The control screenshot is 122,868 bytes with SHA-256 `6da0cec1c93e453df41c2962a6a43cf62c010e4aded430b7d389b99b16b9e458`. The candidate is 123,467 bytes with SHA-256 `b353a39c0fb9e76c47f0f574af3e7c0a36c0d5f1e10a42b71581a3cd589816ba`. Both show the same correctly lit stationary cannery, foreground geometry, and right-stick prompt. They prove visual comparability—not the performance result by themselves.

### Exact-merge foreground proof

- Run: `/home/deck/Games/shadPS4-second-son/runs/20260821-155030-fork`
- Binary: 374,310,072 bytes, SHA-256 `4ae7177664854ac18eb4809fbe305a1f5eaa0b21f07192eeaedccb29157b70fa`
- Samples: 1,095
- FPS: mean 17.00, median **9.98**, 1% low **7.49**
- Median frame time: **100.18 ms**
- Tail eight: 117,828,992 downloaded bytes; 1,396.961 ms finish; 148.733 requests/s; 20.290% finish share; 315 selected-site hits
- Correctness: same lit cannery/tutorial foreground, 48 kHz stereo main output, exit 0
- Limitation: the 17.00 mean includes startup/menu behavior and is not a steady-state or whole-game claim

![Exact merged binary running the selected 256 KiB site profile](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-site-window-256-postmerge-foreground.jpg)

The exact-merge screenshot is 122,868 bytes with SHA-256 `f00e1752eed2bba1caac6f748a64f99c11b1137b7bd67e1d9f8b3ee232626139`.

### Published exact evidence

| Artifact | Size | SHA-256 |
|---|---:|---|
| [Pair-one control screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-site-window-256-pair1-control-foreground.jpg) | 122,868 bytes | `6da0cec1c93e453df41c2962a6a43cf62c010e4aded430b7d389b99b16b9e458` |
| [Pair-one candidate screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-site-window-256-pair1-candidate-foreground.jpg) | 123,467 bytes | `b353a39c0fb9e76c47f0f574af3e7c0a36c0d5f1e10a42b71581a3cd589816ba` |
| [Pair-one control performance](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-site-window-256-pair1-control-performance-summary.txt) | 1,067 bytes | `d6baee1b7f8d27921b2a1f5c78bc1b4be5e3b1f2578e3280ade4d4326a3be6ee` |
| [Pair-one control readbacks](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-site-window-256-pair1-control-readback-summary.txt) | 869 bytes | `45ccf968c6ab1be7eb9fedcc0c8c929721864547eb1dd12244b526f74c1ba1ee` |
| [Pair-one candidate performance](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-site-window-256-pair1-candidate-performance-summary.txt) | 1,067 bytes | `294a708effe1ee32a6ae2966624aba9bac92301476759d8d2b1293b8b8ea2b21` |
| [Pair-one candidate readbacks](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-site-window-256-pair1-candidate-readback-summary.txt) | 881 bytes | `e0ed237cd53b83890d60a8d6198245c58e1e14393df17673a92450436a966b1a` |
| [Pair-two control performance](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-site-window-256-pair2-control-performance-summary.txt) | 1,067 bytes | `2fe28a6ee6905937238812edd7e1063adbf5354825548f9046296142bf8ac8cd` |
| [Pair-two control readbacks](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-site-window-256-pair2-control-readback-summary.txt) | 872 bytes | `01a3247ffffeceda71dbe69e594fa15abf89ee8124984b5a51457c96969f5ab2` |
| [Pair-two candidate performance](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-site-window-256-pair2-candidate-performance-summary.txt) | 1,066 bytes | `98689df68a668a0505973a59a08dd139073aad14866156cbe126a382ef9cc6b8` |
| [Pair-two candidate readbacks](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-site-window-256-pair2-candidate-readback-summary.txt) | 832 bytes | `56eefdc15989baa984b98ba7f191721173f6c3c8563f0949a62f9ceae98baf06` |
| [Exact two-pair comparison](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-site-window-256-comparison.txt) | 2,620 bytes | `8e49591b71c6bc0d2b67a0263b2b5ab687bd611d275ec678684cfbe5ed9e9859` |
| [Postmerge screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-site-window-256-postmerge-foreground.jpg) | 122,868 bytes | `f00e1752eed2bba1caac6f748a64f99c11b1137b7bd67e1d9f8b3ee232626139` |
| [Postmerge performance](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-site-window-256-postmerge-performance-summary.txt) | 1,067 bytes | `3e8a8d0c82a86207b4624e9f6fbf94343895e2ad050e81507a99df767133fd78` |
| [Postmerge readbacks](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-site-window-256-postmerge-readback-summary.txt) | 832 bytes | `1c9d4eebe0d21189896a51ee1c78eca525aa59aedd3dc7f7fccac671ec514ce9` |
| [Postmerge system/build identity](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-site-window-256-postmerge-system.txt) | 5,375 bytes | `c53cf42b056e38054428a8e7ad2618bb79169d91acee96d7ca05354e17ba4261` |

### Source, validation, and selected state

- Repository: [`deucebucket/shadPS4`](https://github.com/deucebucket/shadPS4)
- [Issue #48](https://github.com/deucebucket/shadPS4/issues/48): closed completed; [exact result](https://github.com/deucebucket/shadPS4/issues/48#issuecomment-5375289102)
- [PR #49](https://github.com/deucebucket/shadPS4/pull/49): merged at `26f257707b5c145207e05cba52e1cdf0fe827d34`
- Selector source commit: `b69861bb02713cb26eb396aac9b7b23cb4b3a873`
- Exact tested premerge commit: `2178ab75ca467407da091dced8b61dcc7c8e1032`
- Results commit: `aec5e24c8cecc4b8fd2db49f06b599859292edd3`
- Validation: four focused tests passed; Bash syntax, Python compile, `git diff --check`, and the Deck build passed
- Exact A/B binary: 374,310,080 bytes, SHA-256 `69eee84f901d257f7a546b0551f4259c7fe0f08043e833a568da8d21a04da3da`
- Exact merged binary: 374,310,072 bytes, SHA-256 `4ae7177664854ac18eb4809fbe305a1f5eaa0b21f07192eeaedccb29157b70fa`
- Stable source and both worktrees: clean/synchronized at `26f257707b5c145207e05cba52e1cdf0fe827d34`; topic pruned locally/remotely
- Selected state: `0x809b1dfe:256`; global window 512 KiB; workers `0,1,6,7`; sleep-queue statistics `0`; GPU `auto`; no emulator running
- Upstream: fetch-only and untouched

Decision: **keep the 256 KiB exact-site profile selected as a modest stationary-scene improvement.** Do not describe it as real-time, playable, or whole-game proven.

## Main Steam shortcut identity repaired — issue #50 — 2026-08-21

### RR — Really Readable rundown

- **What happened — Proven:** the normal `inFAMOUS Second Son (shadPS4 Deck)` shortcut's stale unsigned AppID `2792672321` was replaced with computed AppID `4064678006`—the same 32 bits as signed `-230289290`. Its executable and start directory stayed on the stable Deck wrapper.
- **What it means:** the user's normal Steam library entry now launches the intended stable build, and Steam/Gamescope associate the running window with launch ID `17457659104574046208`.
- **Why:** an **AppID** is Steam's 32-bit shortcut identity. If the stored value is stale, the launcher may still start a process while the library frontend associates window, recording, artwork, or controller state with the wrong identity.
- **What the next test proves — Unknown:** no further shortcut work is needed unless an identity field changes. FPS and playability remain separate emulator problems; this host-only repair claims neither.

### Scope and success condition

This task changed only the local Steam shortcut record. Success required the normal library card to retain its stable launcher target, start in foreground Gaming Mode, show the corrected AppID at the Gamescope surface, attach the process/window to the matching Steam launch ID, reach the game, and exit cleanly.

### Current truth

| Class | Claim | Evidence |
|---|---|---|
| **Proven** | The repaired shortcut record stored computed AppID `4064678006`; Gamescope reported the same AppID for the shadPS4 surface. | Completion-snapshot VDF hash plus focused console evidence |
| **Proven** | Steam tracked the launched processes/windows under game ID `17457659104574046208`. | Steam frontend log for the foreground run |
| **Proven** | The normal shortcut reached the lit cannery with Delsin/objective visible, 48 kHz stereo active, and exit 0. | Clean/HUD screenshots, exact run evidence |
| **Inference** | The old AppID was the reason the normal shortcut could launch without being associated with the expected frontend identity. | Repeated old AppID in earlier runs; corrected ID in the successful main-shortcut run |
| **Unknown** | Whether custom art or controller layouts will be added later. | No matching files existed under either old or new AppID at repair time |

### Identity repair

| Field | Before | After |
|---|---|---|
| Shortcut name | `inFAMOUS Second Son (shadPS4 Deck)` | unchanged |
| Stored AppID, unsigned | `2792672321` | `4064678006` |
| Stored AppID, signed view | — | `-230289290` |
| Steam launch ID used for accepted proof | — | `17457659104574046208` |
| Executable | `/home/deck/Projects/shadPS4-deck-runtime/deck_tools/run_second_son.sh` | unchanged |
| Start directory | `/home/deck/Projects/shadPS4-deck-runtime/deck_tools/` | unchanged |

Steam stores the AppID as 32 bits. Some tools display those bits as unsigned `4064678006`; others display signed `-230289290`. They are two numeric views of the same stored value, not two different shortcuts.

Before editing, the 13,344-byte VDF was backed up to `/home/deck/.local/share/Steam/userdata/17044722/config/shortcuts.vdf.bak-second-son-appid-20260821-1601`, SHA-256 `de8d6daaf8fdeb2850a9a01b6e6899c1ada8538bdd6e3291d846d673225a7a79`. The resulting 13,344-byte current VDF captured at issue-completion time had SHA-256 `7e71f130bfc3c690d4968f305dc7ae636f93890b34a99544be2d22b6efef044f`.

No artwork or controller-configuration files existed under either shortcut AppID, so there was nothing to migrate. The VDF files themselves remain local host configuration and are not distributed through this wiki; only their hashes and the focused identity summary are published.

### Foreground main-shortcut proof

- Run: `/home/deck/Games/shadPS4-second-son/runs/20260821-160029-fork`
- Launch route: normal `inFAMOUS Second Son (shadPS4 Deck)` Steam shortcut
- Gamescope surface AppID: `4064678006`
- Steam launch/game ID: `17457659104574046208`
- Source: merged `26f257707b5c145207e05cba52e1cdf0fe827d34`
- Binary: 374,310,072 bytes, SHA-256 `4ae7177664854ac18eb4809fbe305a1f5eaa0b21f07192eeaedccb29157b70fa`
- Visual result: correctly lit cannery, Delsin, and `ESCAPE SHERIFF` objective visible
- Audio: 48 kHz stereo main output opened
- Exit: 0

![Clean foreground game screenshot from the normal Steam shortcut](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-main-shortcut-clean.png)

![Foreground screenshot with the compact 9 FPS / 113.6 ms HUD](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-main-shortcut-hud.png)

The clean screenshot is 3,293,501 bytes, SHA-256 `75b58e58126a19e73b7c0980583990036f8dd7f283bf95db470cdce417789d53`. The HUD screenshot is 1,514,129 bytes, SHA-256 `5faf457965849393891108973367b5aa2cd15690c8300def3aec5d3ff675cacb`, and shows an instantaneous 9 FPS / 113.6 ms frame. These images prove foreground launch and reachability—not a benchmark improvement.

### Diagnostic measurements—not an A/B

| Metric | Result |
|---|---:|
| MangoHud samples | 1,260 |
| Mean FPS | 18.58; includes startup/menu behavior |
| Median FPS | 8.56 |
| 1% low | 5.00 FPS |
| Median frame time | 116.85 ms |
| Final-eight intervals | 8 of 69 |
| Selected-site hits | 365 |
| Downloaded bytes | 136,290,496 |
| Finish total | 1,886.403 ms |
| Request rate | 110.042/s |

There is no matched control here. These numbers describe the successful main-shortcut session and must not be read as a speedup or as evidence that the game is playable.

### Published exact evidence

| Artifact | Size | SHA-256 |
|---|---:|---|
| [Clean game screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-main-shortcut-clean.png) | 3,293,501 bytes | `75b58e58126a19e73b7c0980583990036f8dd7f283bf95db470cdce417789d53` |
| [HUD screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-main-shortcut-hud.png) | 1,514,129 bytes | `5faf457965849393891108973367b5aa2cd15690c8300def3aec5d3ff675cacb` |
| [Performance summary](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-main-shortcut-performance-summary.txt) | 1,070 bytes | `30e0b459ae4a4cd4962ecc289057ce3bb3474c16f60ff6d6beb89db565aac023` |
| [Tail-eight readback summary](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-main-shortcut-readback-summary.txt) | 829 bytes | `5fb2c761ded6c446097cedf9d340e15f896bed986982d2d9dbf8e6ec16c8458f` |
| [System/build identity](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-main-shortcut-system.txt) | 5,406 bytes | `be49d8ae95fb8ccab7ea08aa55d78baeb13e0784d0d681dbd08daaebea718ace` |
| [Compressed console](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-main-shortcut-console.log.gz) | 19,320 bytes | `68d0c57625496996b309c8a7d3ad52fb69ba5ac09b610e4017fca0f84bb39393` |
| [Focused shortcut identity summary](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-main-shortcut-identity-summary.txt) | 1,363 bytes | `11e30ac21c142bb49bef627cbfc035dd9b84727b8c55d48dbc39c784d6e831af` |

The uncompressed console is 162,298 bytes with SHA-256 `acbbaa30b9f6332c59b52c150cb2eab58b612a1464af08dcde4ae2d457a5aff9`; the published gzip preserves that exact content.

### Completion state

- [Issue #50](https://github.com/deucebucket/shadPS4/issues/50): closed completed; [exact result](https://github.com/deucebucket/shadPS4/issues/50#issuecomment-5375409110)
- Change type: local host integration only; no source branch, commit, or PR
- Source/build: clean at merged `26f257707b5c145207e05cba52e1cdf0fe827d34`
- Selected profile: `0x809b1dfe:256`; global window 512 KiB; workers `0,1,6,7`; sleep-queue statistics `0`
- Restored runtime state: GPU `auto`; no emulator running
- Upstream: fetch-only and untouched

Decision: **keep the corrected main shortcut identity and stable launcher target.** This closes the library/frontend integration problem; it does not claim an FPS gain or playability.

## Readback-statistics profile repaired; counters-off speed idea rejected — issue #51 / PR #52 — 2026-08-21

### RR — Really Readable rundown

- **What happened — Proven:** an intended counters-off run still recorded `precise_readback_stats=1`, exposing that `readback-stats.txt` was ignored. PR #52 repaired the launcher, proved a true counters-off foreground launch, and enabled a valid same-main A/B.
- **What it means:** the switch works, but counters off did not make this workload faster. The launcher fix is kept; the proposed counters-off performance promotion is rejected.
- **Why:** a **runtime profile** is a small configuration file read when the launcher starts. The repaired order is explicit environment override, then a validated file value, then the safe counters-on default. In the comparable pair, both modes measured 8.594 median FPS and their median frame times differed by only 0.005 ms.
- **What the next test proves — Unknown:** no further counters-off test is justified without a new reason to expect material overhead. Performance work should change the underlying readback waits, not only their measurement.

### Scope and success condition

The task had two separate gates:

1. **Launcher correctness:** selecting `0` in `readback-stats.txt` must actually launch with counters off, record the source in `system.txt`, retain correct rendering/audio, emit no readback counter reports, and exit cleanly.
2. **Performance promotion:** counters off must improve a comparable foreground workload by more than run noise without harming lows or frame-time tails.

The launcher gate passed. The performance gate did not.

### Current truth

| Class | Claim | Evidence |
|---|---|---|
| **Proven** | The original intended-off run was invalid because both system and console evidence resolved counters to `1`. | Excluded run `20260821-161131-fork` |
| **Proven** | PR #52 makes the launcher resolve environment → validated file → safe-on default and records the selected source. | One-file merged change; true-off smoke system/log |
| **Proven** | Counters off did not improve the valid pair: median FPS was 8.594 in both modes. | Exact final-600 comparison |
| **Inference** | Counter overhead is below the noise floor in this stationary main-shortcut workload. | Mean FPS −0.208%; median frame time +0.004% with counters off |
| **Unknown** | Whether a substantially different workload changes counter overhead. | Reverse run changed workload and is excluded rather than used as proof |

### Invalid first attempt and retained launcher fix

The initial intended-off run `/home/deck/Games/shadPS4-second-son/runs/20260821-161131-fork` is excluded. Its `system.txt` and console proved `precise_readback_stats=1`: the existing `readback-stats.txt` setting was dead and the run was not an off candidate.

[PR #52](https://github.com/deucebucket/shadPS4/pull/52) changed one launcher file with 21 insertions and 1 deletion:

- source commit: [`b256713a1db84a8ebde734c1101d276d9dbc6c97`](https://github.com/deucebucket/shadPS4/commit/b256713a1db84a8ebde734c1101d276d9dbc6c97)
- merge commit: [`b962c584cd54b3292e1059f8a4e4daac02c67661`](https://github.com/deucebucket/shadPS4/commit/b962c584cd54b3292e1059f8a4e4daac02c67661)
- resolution: environment override → validated profile file → safe counters-on default
- validation: `bash -n`, `git diff --check`, invalid `banana` fail-safe, and true-off foreground smoke passed
- limitation: ShellCheck was unavailable and was not run

The true-off smoke `/home/deck/Games/shadPS4-second-son/runs/20260821-161754-fork` recorded `precise_readback_stats=0` and its file source, emitted no counter reports, retained the correct lit scene and 48 kHz stereo main output, and exited 0.

![True counters-off launcher smoke in foreground Gamescope](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-readback-stats-off-smoke-hud.png)

### Valid comparable A/B — counters off does not win

Both valid comparison runs used the same normal main shortcut, exact emulator binary SHA-256 `4ae7177664854ac18eb4809fbe305a1f5eaa0b21f07192eeaedccb29157b70fa`, 512 KiB global window, `0x809b1dfe:256` site window, workers `0,1,6,7`, sleep-queue statistics off, and the same stationary cannery workload. The decision uses each run's final 600 samples.

| Metric | Counters on `20260821-160747-fork` | Counters off `20260821-162302-fork` | Off relative to on |
|---|---:|---:|---:|
| FPS mean | 9.156 | 9.137 | −0.208% |
| FPS median | 8.594 | 8.594 | 0.000% |
| FPS 1% low | 7.499 | 7.096 | −5.374% |
| Frame time mean | 109.984 ms | 110.283 ms | +0.272% |
| Frame time median | 116.356 ms | 116.361 ms | +0.004% |
| Frame time p95 | 117.242 ms | 119.199 ms | +1.669% |

![Counters-on A run](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-readback-stats-on-a-hud.png)

![Counters-off A run](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-readback-stats-off-a-hud.png)

The median is identical, the 0.005 ms median-frame-time difference is noise, and the low/tail metrics move slightly in the wrong direction. Decision: **reject counters off as a performance promotion.**

### Reverse-order run — correctness proof only

The reverse counters-on run `/home/deck/Games/shadPS4-second-son/runs/20260821-163032-fork` proved the merged launcher could switch back on while preserving the correct scene, 48 kHz stereo, and exit 0. It is not a valid performance comparison: its full-run GPU p95 was 69%, versus 43–45% for the comparable runs, and its late workload shifted to 7.496 median FPS / 133.405 ms. The preceding off smoke measured 8.596 / 116.328 ms in its final 600, but that apparent gap is excluded rather than misreported as a counters-off gain.

![Counters-on reverse run; excluded from performance comparison because workload drifted](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-readback-stats-on-b-drift-hud.png)

### Published exact evidence

| Artifact | Size | SHA-256 |
|---|---:|---|
| [Counters-on A HUD](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-readback-stats-on-a-hud.png) | 1,517,564 bytes | `59e5dd4cd8955c9121c33f35ad341d9b3fd75da2b033af200d390c158efdefe3` |
| [True-off smoke HUD](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-readback-stats-off-smoke-hud.png) | 1,553,349 bytes | `d7052872b26b2180664c86efaff9ebbd52de891cff23fe83138b1a41d5d354f8` |
| [Counters-off A HUD](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-readback-stats-off-a-hud.png) | 1,522,317 bytes | `a9724a87e7877c24e526d86ba70670e1ca7423e0525929fad0b6bfc0eb384767` |
| [Counters-on B drift HUD](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-readback-stats-on-b-drift-hud.png) | 1,515,668 bytes | `0e6a3d6b6b326dd694be735388d5e620e53e94ee3f40966a9457233d287a91f8` |
| [Exact A/B decision record](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-readback-stats-ab-comparison.txt) | 2,306 bytes | `6ec437353b59fe83914efab38cbfb2ad52100572216d6ef6bdd1d27db2a59d74` |
| [On-A performance](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-readback-stats-on-a-performance-summary.txt) | 1,069 bytes | `4f4dc5741b3f21954b9c1c70bce52ee5f8a77c605726ac884e997ffae6a3f44b` |
| [On-A system](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-readback-stats-on-a-system.txt) | 5,406 bytes | `c8153a3d551510c7e9b49480310c1312646cb19a75d727b2956d500990aab6ec` |
| [Off-smoke performance](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-readback-stats-off-smoke-performance-summary.txt) | 1,067 bytes | `0f7eb789498fd49f3037fb3e0694631bbf4c90f0063f3cf622f4cb10b2e53715` |
| [Off-smoke system](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-readback-stats-off-smoke-system.txt) | 5,519 bytes | `0be48be78554e8841b247f4f1ce05092a5acc872774d0e224ed33c3dab79cae2` |
| [Off-A performance](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-readback-stats-off-a-performance-summary.txt) | 1,069 bytes | `ced67910433442d0e7b4366ab905feb4bc1ce3528216df7702efbabb64dbe42a` |
| [Off-A system](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-readback-stats-off-a-system.txt) | 5,491 bytes | `8b35127d5526ed0df79953ebd2999218f5005c40c55bdbb05cb9c2fe0c6b7c46` |
| [On-B drift performance](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-readback-stats-on-b-drift-performance-summary.txt) | 1,073 bytes | `7f9e7aa09a529edcfd143295a185794a4df0665eb2019aa85ec902324b43cd1c` |
| [On-B drift system](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-readback-stats-on-b-drift-system.txt) | 5,491 bytes | `f38fdb1bc8d0c42462b8d12d370c02465403d1265256b315d77c902047412901` |

### Completion state

- [Issue #51](https://github.com/deucebucket/shadPS4/issues/51): closed not planned; [exact result](https://github.com/deucebucket/shadPS4/issues/51#issuecomment-5375667626)
- [PR #52](https://github.com/deucebucket/shadPS4/pull/52): merged; launcher correctness fix retained
- Stable source and both worktrees: clean/synchronized at `b962c584cd54b3292e1059f8a4e4daac02c67661`; topic branch pruned locally/remotely
- Restored profile: `readback-stats.txt=1`; no emulator running; GPU `auto`
- Performance decision: counters off rejected; no win claimed

Decision: **keep PR #52's validated launcher control, but keep counters on and reject counters off as a performance profile.**

## Second caller-specific readback window rejected — issue #53 / draft PR #54 — 2026-08-21

### RR — Really Readable rundown

- **What happened — Proven:** a multi-site prototype added a 256 KiB window for guest PC `0xb49827` beside the accepted `0x809b1dfe` rule. It built, selected both rules, rendered correctly, accepted scripted input, and exited cleanly; the repeated performance comparison remained flat.
- **What it means:** correctness alone is not enough to keep an optimization. Draft PR #54 is closed unmerged because the second rule produced no FPS/frame-time win and candidate finish time was substantially higher in the sampled tails.
- **Why:** a **guest PC** is the emulated instruction address that triggered a readback. A site list can apply a narrower window to more than one exact caller, but every added rule must reduce real foreground cost—not merely change the number or mix of requests.
- **What the next test proves — Unknown:** a successor must first identify a caller whose isolated bytes and waits predict a measurable frame-cost reduction, then reproduce that benefit in matched moving gameplay.

### Scope and success condition

The experiment tested whether the already identified eboot write caller `0xb49827` benefited from its own 256 KiB window in addition to the accepted libc caller `0x809b1dfe`. Promotion required:

1. valid, fail-closed parsing and both intended selector log lines;
2. correct foreground rendering, input, audio, exit, and GPU restoration;
3. repeatable C‑A‑A‑C FPS/frame-time improvement, with readback counters moving in a supportable direction.

The implementation and correctness gates passed. The performance gate failed.

### Current truth

| Class | Claim | Evidence |
|---|---|---|
| **Proven** | The multi-site parser and launcher activated `0x809b1dfe:256` and `0xb49827:256`; invalid input failed closed. | Validation matrix and two smoke log lines |
| **Proven** | The candidate rendered the lit cannery correctly, moved Delsin with scripted `W`, advanced the tutorial, kept 48 kHz stereo, exited 0, and restored GPU `auto`. | Smoke run and before/after screenshots |
| **Proven** | Two-run average median FPS changed only +0.027681% and median frame time −0.027699%. | Exact C‑A‑A‑C comparison |
| **Inference** | The second-site rule does not provide useful benefit in this stationary scene. | Flat frame result plus +52.716159% candidate finish time |
| **Unknown** | How much of the counter delta came from the rule versus ordinary request-mix variation. | Requests and rates varied between runs; counters are not perfectly causal |

### Implementation and correctness proof

- Implementation commit: [`7243be5954ed6ea1d26bb498eae8b09dcfbc77a1`](https://github.com/deucebucket/shadPS4/commit/7243be5954ed6ea1d26bb498eae8b09dcfbc77a1)
- Experimental binary: 374,296,576 bytes, SHA-256 `0fa9f674fdfde53d3a1c35578007784b5e5ffebfba4e8983e5c018a9e8fc50c6`
- Validation: full build/link, `bash -n`, `git diff --check`, and launcher fail-closed matrix passed
- [Draft PR #54](https://github.com/deucebucket/shadPS4/pull/54): 3 files, 132 insertions, 32 deletions; closed unmerged
- Smoke: `/home/deck/Games/shadPS4-second-son/runs/20260821-171039-fork`
- Active selectors: `0x809b1dfe:256` and `0xb49827:256`

![Correct lit-cannery smoke before scripted input](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-multisite-smoke-before-input.png)

![After scripted W input moved Delsin and advanced the tutorial](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-multisite-smoke-after-input.png)

The two clean screenshots are not a visual-quality before/after. Together they prove the experimental build remained correctly rendered and responded to input far enough to move Delsin and advance from the objective prompt to the right-stick tutorial. PipeWire's 48 kHz stereo main output remained live, the process exited 0, and the session guard restored GPU `high` to `auto`.

### Stationary C‑A‑A‑C performance result

Every run used the exact same experimental binary and foreground route. **C** retained only `0x809b1dfe:256`; **A** added `0xb49827:256`. Each run preserved the correct scene, screenshots, exit 0, and GPU restoration. The decision uses final-600 medians.

| Run | Variant | Median FPS | Median frame time |
|---|---|---:|---:|
| `20260821-171342-fork` | C1 | 8.597990 | 116.306000 ms |
| `20260821-171621-fork` | A1 | 8.593580 | 116.366000 ms |
| `20260821-171858-fork` | A2 | 8.588890 | 116.429500 ms |
| `20260821-172115-fork` | C2 | 8.579725 | 116.554000 ms |

| Two-run average | Control | Candidate | Candidate delta |
|---|---:|---:|---:|
| Median FPS | 8.588857 | 8.591235 | +0.027681% |
| Median frame time | 116.430000 ms | 116.397750 ms | −0.027699% |
| Tail-eight downloaded bytes | 143,412,864 | 145,718,560 | +1.607733% |
| Tail-eight finish total | 1,788.334 ms | 2,731.075 ms | +52.716159% |
| Tail-eight request rate | 118.078/s | 80.847/s | −31.530852% |

![C1 control HUD](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-multisite-c1-hud.png)

![A1 candidate HUD](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-multisite-a1-hud.png)

The +0.027681% FPS and −0.027699% frame-time changes are noise, not a speedup. The request mix varied, so the counter deltas are not perfectly causal; nevertheless, +52.716159% finish time provides no support for promotion. The mechanism was not retained because it added parsing/runtime complexity without measurable foreground benefit.

### Published exact evidence

The performance summaries below describe each full run; the compact comparison record preserves the exact final-600 decision values. The readback summaries are the final eight complete counter intervals.

| Artifact | Size | SHA-256 |
|---|---:|---|
| [Smoke before input](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-multisite-smoke-before-input.png) | 3,301,588 bytes | `c718fc6978d9391017a2aee0658abac35a60b0df2e909e0aa451ee7ee3576dfe` |
| [Smoke after input](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-multisite-smoke-after-input.png) | 3,376,409 bytes | `06c45c1646536fc041c42b670da6ce54923d27e1813ef3328aead6f22dd16443` |
| [C1 HUD](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-multisite-c1-hud.png) | 1,547,004 bytes | `dd8a4f84436db355a036f59585291ce27e3e5547aea65e3148ee43aa0317e58e` |
| [A1 HUD](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-multisite-a1-hud.png) | 1,513,168 bytes | `fb92cf9cc35271c55a7e1e7fcf8f0b65178387a3b4f231fe6548f19ddc40830b` |
| [A2 HUD](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-multisite-a2-hud.png) | 1,516,788 bytes | `53ede1fd37c9efc55e08f7bc4245a462242b603acb73bda8f2ec9bc978e6e3c7` |
| [C2 HUD](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-multisite-c2-hud.png) | 1,518,508 bytes | `26ef5997cb4a23e490a3a5a193e027ab82fbeb786ab117e3d68576306ec0e4a9` |
| [Compact C‑A‑A‑C decision record](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-multisite-c-a-a-c-comparison.txt) | 2,067 bytes | `756679c16d854f0a02bb0b9a58522ce48ac316563c6ea70a5da0b85319c6bc52` |
| [C1 performance](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-multisite-c1-performance-summary.txt) | 1,067 bytes | `f001ae32b9e36e9a2d58d845fe7fe159190c5f075c1aa6dd5930c0351722ca47` |
| [A1 performance](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-multisite-a1-performance-summary.txt) | 1,067 bytes | `e1377a72e72bf1c7887302e385972099943861a8a95452a7712d827b978db632` |
| [A2 performance](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-multisite-a2-performance-summary.txt) | 1,066 bytes | `3c137627003b12af060077ad851ea8f1dc23117799500838ddd04f5ec6b53126` |
| [C2 performance](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-multisite-c2-performance-summary.txt) | 1,067 bytes | `59235b98f0b9ee17715990fcfcd998596cc63b13e97cd57376766b3af32c516f` |
| [C1 readback tail](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-multisite-c1-readback-tail8.txt) | 832 bytes | `742845971d9178d533fd3157d869f35aa3271ced3d2fbadacaaffd9baf2a5c87` |
| [A1 readback tail](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-multisite-a1-readback-tail8.txt) | 840 bytes | `94c936276d3ed59bd427b66da81eeafe209e99775f7d23b6bce8a80a7882fb6f` |
| [A2 readback tail](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-multisite-a2-readback-tail8.txt) | 837 bytes | `072ebc481b833726ad2df8abfbb992d3e5444a0f9c867036f602e3312424409f` |
| [C2 readback tail](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-multisite-c2-readback-tail8.txt) | 881 bytes | `c2cbb831e4839e68666592e557ed0ab61207f4a0acee38b47d4d4bfec619ec8c` |

### Decision and restored state

- [Issue #53](https://github.com/deucebucket/shadPS4/issues/53): closed not planned; [exact result](https://github.com/deucebucket/shadPS4/issues/53#issuecomment-5376029891)
- [Draft PR #54](https://github.com/deucebucket/shadPS4/pull/54): closed unmerged; experiment preserved only in PR history
- Topic branch: pruned locally/remotely
- Stable `deck-runtime` worktree: clean/synchronized at safe source `b962c584cd54b3292e1059f8a4e4daac02c67661`
- Safe selection: `0x809b1dfe:256`; readback statistics `1`; sleep-queue statistics `0`; workers `0,1,6,7`
- Accepted-source `sync-clean` rebuild: 374,276,520 bytes, SHA-256 `7522cae2495e7888653e7d62fa308352bad7333adfb3225af27cbf530dee69bc`
- Completion runtime: GPU `auto`; no emulator running

Decision: **do not retain the multi-site mechanism or the `0xb49827:256` rule. Keep the accepted single-site profile.**

## Exact-range readback barrier rejected — issue #55 / draft PR #56 — 2026-08-21

### RR — Really Readable rundown

- **What happened — Proven:** the opt-in candidate scoped each precise-readback Vulkan buffer barrier to the enclosing copied-range envelope instead of the entire backing buffer. The candidate average synchronized only 0.527155% of the full range, but its A1 performance increase did not repeat in A2.
- **What it means:** the experiment successfully changed the intended mechanism, yet it did not prove a gameplay speedup. PR #56 is closed unmerged and the selector is restored off.
- **Why:** a **barrier scope** is the byte range covered by an ordering rule; it is not the same as the amount of time spent waiting for the GPU. Candidate wait time rose 13.716292%, so shrinking scope did not remove the dominant synchronization.
- **What the next test proves — Unknown:** before another barrier patch, instrumentation must explain whether dependency breadth, queue position, or another factor keeps the full timeline wait; any new candidate must improve both repeated foreground legs.

### Scope and success condition

The candidate and control used the same code path to calculate the copied-range envelope. Control synchronized the full backing buffer; candidate applied that envelope to the Vulkan barrier. Promotion required:

1. the selected mechanism to be active and reduce barrier scope;
2. identical correct rendering, live audio, clean emulator behavior, and restored GPU policy;
3. a repeatable C‑A‑A‑C frame-rate/frame-time improvement supported—not contradicted—by synchronization counters.

The mechanism and correctness gates passed. The repeated performance/synchronization gate failed.

### Current truth

| Class | Claim | Evidence |
|---|---|---|
| **Proven** | Candidate barrier scope averaged 0.527155%, down 99.472845% from control. | Exact tail-eight comparison |
| **Proven** | A1 improved to 9.054155 median FPS, but A2 measured 8.632310—near the 8.59 FPS controls. | Final-600 medians |
| **Proven** | Candidate finish, wait, and wall totals increased 13.300994%, 13.716292%, and 7.323624%. | Two-run tail-eight averages |
| **Inference** | Barrier byte breadth is not the binding cause of the retained wait in this scene. | Scope collapsed while wait cost did not |
| **Unknown** | Which remaining dependency or queue behavior keeps the wait expensive. | This experiment measured scope and timing, not the dependency graph |

### Implementation and foreground conditions

- Source commit: [`1d5d8b1239a6946171a52afd935526b96aac65c4`](https://github.com/deucebucket/shadPS4/commit/1d5d8b1239a6946171a52afd935526b96aac65c4)
- Experimental binary: 374,288,288 bytes, SHA-256 `aef133070ed110016934aec5f96fe3b594ee151f075d58b2659bdabc211a3905`
- [Draft PR #56](https://github.com/deucebucket/shadPS4/pull/56): 5 files, 92 insertions, 4 deletions; closed unmerged
- Fixed path: foreground Steam/Gamescope diagnostic shortcut, 512 KiB global window, `0x809b1dfe:256`, synchronous completion, batch limit 1, workers `0,1,6,7`, readback counters on, sleep-queue counters off
- Visual/audio result: candidate and control show the same lit cannery geometry, lighting, Delsin, HUD, and tutorial prompt; live output was float32le stereo at 48 kHz

![Scoped-barrier candidate foreground HUD](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-scoped-barrier-candidate-hud.png)

![Full-barrier control foreground HUD](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-scoped-barrier-control-hud.png)

The screenshots are scene/correctness proof, not visual-quality or speed proof. Both show the same valid foreground state.

### C‑A‑A‑C result

The decision uses the final 600 samples for foreground pacing and each run's last eight complete readback intervals for barrier/timing evidence.

| Run | Variant | Final-600 median FPS | Median frame time | Barrier scope | Exit interpretation |
|---|---|---:|---:|---:|---|
| `20260821-173540-fork` | C1 | 8.587520 | 116.448000 ms | 100.000000% | emulator/wrapper exit 0 |
| `20260821-174329-fork` | A1 | 9.054155 | 110.483500 ms | 0.528800% | exit 0 |
| `20260821-174558-fork` | A2 | 8.632310 | 115.844000 ms | 0.525511% | exit 0 |
| `20260821-174811-fork` | C2 | 8.596815 | 116.322500 ms | 100.000000% | wrapper 143 after normal emulator teardown; not a crash |

C2's emulator disappeared after the requested exact-PID teardown and logged cache closure. The retained `tee` process kept the Steam wrapper alive, so the wrapper/tee pair required exact cleanup and the wrapper reported 143. This is harness cleanup after the emulator was already gone—not an emulator assertion or crash.

| Two-run average | Control | Candidate | Candidate delta |
|---|---:|---:|---:|
| Final-600 median FPS | 8.592167 | 8.843232 | +2.922022% |
| Final-600 median frame time | 116.385250 ms | 113.163750 ms | −2.767962% |
| Barrier bytes | 33,067,032,576 | 187,531,296 | −99.432875% |
| Barrier scope | 100.000000% | 0.527155% | −99.472845% |
| Finish time | 2,014.755500 ms | 2,282.738000 ms | +13.300994% |
| Submit time | 76.130000 ms | 78.218000 ms | +2.742677% |
| Wait time | 1,938.494000 ms | 2,204.383500 ms | +13.716292% |
| Interval wall time | 9,512.080000 ms | 10,208.709000 ms | +7.323624% |

Whole-run medians were 9.98, 9.99, 9.99, and 9.99 FPS for C1, A1, A2, and C2. The +2.922022% final-600 average is not promotion evidence because it depends on A1; A2 was effectively control-level. Meanwhile, submit did not improve and finish/wait/wall totals worsened.

### Published exact evidence

| Artifact | Size | SHA-256 |
|---|---:|---|
| [Candidate HUD](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-scoped-barrier-candidate-hud.png) | 1,520,510 bytes | `b0d939bf32bf267467db338c960f3c39f9ee04c28f5695b904d3bbc06e0a3e4f` |
| [Control HUD](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-scoped-barrier-control-hud.png) | 1,521,780 bytes | `fd0be635b9b7fb4200a7c5809f5a4ead7db052bddd5bc68bb39f3d1c5c01af13` |
| [Exact C‑A‑A‑C comparison and decision record](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-scoped-barrier-comparison.txt) | 3,990 bytes | `f8b5039fb59538337044109b07a7bf255e3ceed58a3efe8e4e115761a7d10b0e` |

### Decision and completion snapshot

- [Issue #55](https://github.com/deucebucket/shadPS4/issues/55): closed not planned
- [Draft PR #56](https://github.com/deucebucket/shadPS4/pull/56): closed unmerged; [exact result](https://github.com/deucebucket/shadPS4/pull/56#issuecomment-5376228856)
- Topic branch: pruned locally/remotely
- Scoped-barrier selector: restored to `0`
- Safe runtime profile: `0x809b1dfe:256`; readback statistics `1`; sleep-queue statistics `0`; workers `0,1,6,7`
- Accepted source: `b962c584cd54b3292e1059f8a4e4daac02c67661`
- Accepted-source `sync-clean` rebuild: 374,276,520 bytes, SHA-256 `820bc149c13cdc676cb68ea8cc3fd23bc1bd315167c24d972f00d67c8ffa5576`
- Stable `deck-runtime`: clean/synchronized at `b962c584cd54b3292e1059f8a4e4daac02c67661`, selected binary SHA-256 `4ae7177664854ac18eb4809fbe305a1f5eaa0b21f07192eeaedccb29157b70fa`
- Runtime after completion: GPU `auto`; no emulator running

Decision: **do not retain exact-range barriers. Preserve the full-barrier control until a new design explains and reduces finish/wait cost reproducibly.**

## Write-discard coverage measured; broad bypass rejected — issue #57 / merged PR #58 — 2026-08-21

### RR — Really Readable rundown

- **What happened — Proven:** a disabled-by-default probe measured writes at exact fault PC `0x809b1dfe` without changing the normal readback. The premerge run found 25 complete overwrites among 386 dirty requests; the exact merged run found 36 among 516.
- **What it means:** a broad shortcut is unsafe. In both runs, more than 93% of requests with dirty GPU data still needed at least one old byte preserved.
- **Why:** **dirty GPU data** means the graphics processor has newer bytes than the CPU-side copy. A **write discard** is safe only when the incoming CPU write replaces the entire dirty portion; otherwise skipping the download loses untouched data.
- **What the next test proves — Unknown:** keep normal behavior and use the retained counter to look for a narrower request shape that is always a full overwrite. Only that specific class could justify a future bypass A/B.

### Engineering state and mechanism

- [Issue #57](https://github.com/deucebucket/shadPS4/issues/57): closed completed
- [PR #58](https://github.com/deucebucket/shadPS4/pull/58): merged into `deck-second-son` at [`f1078580630c604dbdd5a6dd53302902a98a828c`](https://github.com/deucebucket/shadPS4/commit/f1078580630c604dbdd5a6dd53302902a98a828c)
- PR head: `dd90ad87bdb1e90a5e7e07dd8d58ba5b1f9f8273`; diagnostic source commit tested premerge: `c72df5496c1be399b1a67bdf604004eb3d4acb1f`
- Final diff: 8 files, 260 insertions, 4 deletions
- Selector: exact hexadecimal fault PC, disabled by default and fail-closed on invalid input
- Accounting: direction, count, overflow, and fault containment are checked; aggregation occurs on `shadPS4:GpuComm` before normal dirty-range subtraction
- Runtime effect: **none when disabled, and measurement only when enabled**. No readback, synchronization, or write-discard bypass behavior was added.

The probe compares the CPU write span against the GPU-dirty byte ranges involved in that request. A “full request” means the CPU write covers every dirty byte that would otherwise need preservation. A “zero-dirty request” has no newer GPU bytes to preserve and therefore is not part of the dirty-request eligibility denominator.

### Foreground correctness proof

Premerge run `20260821-181151-fork` used the exact 374,297,968-byte binary with SHA-256 `fb39d966622c9daa8fe33373911dec7c50d6f4ae6c5c0d202d20d412b1d4ca56`.

![Premerge write-discard probe, clean foreground capture](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-write-discard-premerge-clean.png)

![Premerge write-discard probe, foreground HUD capture](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-write-discard-premerge-hud.png)

Exact-merge run `20260821-181714-fork` used the 374,297,960-byte `f1078580` binary with SHA-256 `cdb488d77401598633e7a99987f724619bb454ff38c8b015ea22b9ccc52905ad`.

![Exact-merge write-discard probe, clean foreground capture](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-write-discard-merged-clean.png)

![Exact-merge write-discard probe, foreground HUD capture](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-write-discard-merged-hud.png)

Both foreground Steam/Gamescope runs showed the correctly lit Fish Cannery, Delsin, geometry, the objective, and HUD; both opened the main output as float32le stereo at 48 kHz and exited `0`. These images prove rendering and foreground reachability, not speed.

### Exact coverage result

| Measure | Premerge `20260821-181151-fork` | Exact merge `20260821-181714-fork` |
|---|---:|---:|
| Complete counter intervals | 43 | 22 |
| Probe hits | 987 | 1,306 |
| Valid contexts | 987 / 987 | 1,306 / 1,306 |
| Zero-dirty requests | 601 | 790 |
| Requests with dirty bytes | 386 | 516 |
| Fully covered dirty requests | 25 / 386 (**6.477%**) | 36 / 516 (**6.977%**) |
| Covered / dirty bytes | 50,756 / 833,020 (**6.093%**) | 68,960 / 1,108,866 (**6.219%**) |

The two foreground runs agree: full-overwrite eligibility is a small minority. A broad bypass would incorrectly discard old GPU data for more than 93% of dirty requests at this site.

### Performance context—not an A/B result

| Run | MangoHud samples | Median FPS | Median frame time | Interpretation |
|---|---:|---:|---:|---|
| Premerge | 1,381 | 7.50 | 133.37 ms | Measurement-only probe validation; no matched control |
| Exact merge | 481 | 29.79 | 33.57 ms | Launch/menu polluted; invalid as a gameplay-performance claim |

The exact-merge run is short and mixes launch/menu frames with gameplay. Neither the 29.79 median nor either screenshot's instantaneous overlay is a speed result. PR #58 retained a measuring tool, not a performance optimization.

### Published exact evidence

| Artifact | Size | SHA-256 |
|---|---:|---|
| [Premerge clean screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-write-discard-premerge-clean.png) | 3,299,280 bytes | `a74c7bc5614708e5e613adacc73dc371513c7b8d92c24f09a95a574c2fb146e6` |
| [Premerge HUD screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-write-discard-premerge-hud.png) | 1,520,639 bytes | `79c9e5932c9f1d15f2f570812c52b33f702edf53df55fedac4b50dc6b2730e21` |
| [Premerge performance summary](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-write-discard-premerge-performance-summary.txt) | 1,068 bytes | `3fd24dddeec9f32c3337cee2ea41b63c43697701bcd9426c1b3a1f2673b3929b` |
| [Premerge system record](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-write-discard-premerge-system.txt) | 5,690 bytes | `db0bedf75f5e532831ad144782262043218a4c56b402ca7f93458ee40c6029a7` |
| [Premerge compressed console](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-write-discard-premerge-console.log.gz) | 17,574 bytes | `87831f5231a90d1e3c9d02d896ca10e93770619a8ee10971b19f3cd0e1d32024` |
| [Exact-merge clean screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-write-discard-merged-clean.png) | 3,194,929 bytes | `2b7ed578b427f3e7b1a06ed1b957f631852fa07a5d2ea48d203360043c5f8575` |
| [Exact-merge HUD screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-write-discard-merged-hud.png) | 1,471,365 bytes | `4e06ac3da10107ecafef59e8e9cabb52a25c07d139db2523d22d4f0419b4157b` |
| [Exact-merge performance summary](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-write-discard-merged-performance-summary.txt) | 1,064 bytes | `0f5050897255031bee1524f9b5c8becd711fc6ac8a7e02e11fc8e511f9cfc831` |
| [Exact-merge system record](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-write-discard-merged-system.txt) | 5,621 bytes | `22848283ba38b10fde432fb085d8f75d218c37826fd8a8eaf03f1d83bacd5e1b` |
| [Exact-merge compressed console](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-write-discard-merged-console.log.gz) | 15,128 bytes | `b5f71018770a2d932524f15858dbef0468896ab5006a34ca0933e94cc6ecfbf0` |
| [Focused coverage and decision record](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-write-discard-coverage-summary.txt) | 2,443 bytes | `10cbf812c518f6b37abe38f54ed259661687a0effbf8dd3b2fc370db9280204b` |

### Decision and completion snapshot

- Broad write-discard bypass: **rejected**; it was never implemented.
- Behavior-neutral probe: merged, disabled by default, and profile restored to `off` after testing.
- [Issue #57](https://github.com/deucebucket/shadPS4/issues/57): closed completed; [PR #58](https://github.com/deucebucket/shadPS4/pull/58): merged; topic pruned locally/remotely.
- `sync-clean`: clean and detached at `f1078580630c604dbdd5a6dd53302902a98a828c` at completion, with the exact merged binary above.
- Stable `deck-runtime`: source clean/synchronized at `f1078580`, intentionally retaining the known-good 374,310,072-byte `b962c584` binary, SHA-256 `4ae7177664854ac18eb4809fbe305a1f5eaa0b21f07192eeaedccb29157b70fa`, because the lightweight worktree lacked populated submodules for a safe relink.
- Selected normal profile: probe `off`; exact-site window `0x809b1dfe:256`; global window `512` KiB; readback statistics `1`; sleep-queue statistics `0`; workers `0,1,6,7`.
- Completion runtime: GPU restored to `auto`; no emulator running.

Decision: **keep the diagnostic, reject the general shortcut, and require a proven full-overwrite subset before any behavior-changing experiment.**

## Upstream controller bounds fix synchronized — issue #59 / merged PR #60 — 2026-08-21

### RR — Really Readable rundown

- **What happened — Proven:** the Deck branch merged upstream commit [`500f413735595a8c6d0c2dac5ad93568aeb04c1b`](https://github.com/shadps4-emu/shadPS4/commit/500f413735595a8c6d0c2dac5ad93568aeb04c1b), changing `keys[3]` to `keys[2]` in one controller-combo path. The fork moved from 65 fork-only / 1 behind to 68 fork-only / 0 behind.
- **What it means:** the owned fork now contains the latest upstream input-safety fix while retaining all Deck-specific commits.
- **Why:** a three-element array has only positions `0`, `1`, and `2`. Position `3` is out of bounds and can touch unrelated memory; the corrected path uses the last valid position.
- **What the next test proves — Unknown:** longer controller-combination testing can extend coverage beyond this smoke. The sync does not target rendering or readback speed, so it is not an FPS win.

### Source and foreground proof

- [Issue #59](https://github.com/deucebucket/shadPS4/issues/59): closed completed
- [PR #60](https://github.com/deucebucket/shadPS4/pull/60): merged into `deck-second-son` at [`5be491485d758403268c0391a7109942fd313c76`](https://github.com/deucebucket/shadPS4/commit/5be491485d758403268c0391a7109942fd313c76)
- Conflict-free ancestry merge: `68a4416a66bf849950b0164de40c7d2c5b38b591`; documentation head: `20d6089e66f2a7dabddb8b6876fbb4082d90f062`
- Final PR diff: 2 files, 10 insertions, 1 deletion; the functional upstream change itself is exactly one insertion and one deletion in `src/input/input_handler.h`
- Final ancestry count: 68 fork-only / 0 upstream-only, down from 65 / 1 before the sync
- Topic branch: pruned locally and remotely after merge

Foreground run `20260821-182442-fork` used the exact 374,297,896-byte PR-branch binary with SHA-256 `821df78979a37a71c25c3b368a1772a4e20d509c6c2407eaa0ff35101a72cc3e`. The write-discard probe was `off`. Steam Deck gamepad slot 0 registered; gyro and accelerometer initialized at 250 Hz; the correctly lit Fish Cannery and Delsin rendered; the main audio device opened as float32le stereo at 48 kHz; and the run exited `0` without an assertion, critical error, or device-loss marker.

![Upstream controller sync, clean foreground smoke](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-upstream-input-sync-clean.png)

![Upstream controller sync, foreground HUD smoke](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-upstream-input-sync-hud.png)

The 642-sample MangoHud summary recorded 10.00 median FPS and 100.04 ms median frame time. This short run validates compatibility and foreground correctness only; it has no matched control and is **not** a performance claim.

### Published exact evidence

| Artifact | Size | SHA-256 |
|---|---:|---|
| [Clean foreground screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-upstream-input-sync-clean.png) | 3,198,138 bytes | `1acf3f18615edd521886385ee3b851d3861fd56d1c3db0313e12d153d0d66f05` |
| [Foreground HUD screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-upstream-input-sync-hud.png) | 1,475,013 bytes | `be387292f6462d16a1d726574a7118ccadacfa74c116f1571b2cfb3f84a8ee79` |
| [Performance summary](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-upstream-input-sync-performance-summary.txt) | 1,065 bytes | `2f0b6cb4c0e912b73854a0a45e657d5b08a39a5bce53d1ee40777daf71c7b16b` |
| [System and exact-binary record](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-upstream-input-sync-system.txt) | 5,657 bytes | `4d8a5a7ce82c620a01456030354990fef270905139a43603fcf70c5bf81cbf5f` |
| [Compressed foreground console](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-upstream-input-sync-console.log.gz) | 15,626 bytes | `a7ebf05a004fa6eaee560cf7687f341223343c2889f4e52142881baaf224bb3f` |

### Completion snapshot

- Stable `deck-runtime` source: clean/synchronized at `5be491485d758403268c0391a7109942fd313c76`.
- Stable selected binary: deliberately remains the known-good 374,310,072-byte `b962c584` build, SHA-256 `4ae7177664854ac18eb4809fbe305a1f5eaa0b21f07192eeaedccb29157b70fa`, because the lightweight runtime worktree lacks populated submodules for a safe relink.
- Exact source proof: the 374,297,896-byte PR-branch binary above was fully built and foreground-tested from `sync-clean` before merge.
- Runtime profile: write-discard probe `off`; site window `0x809b1dfe:256`; global window `512` KiB; workers `0,1,6,7`; sleep-queue statistics `0`.
- Completion runtime: GPU restored to `auto`; no emulator running.

Decision: **retain the upstream bounds fix as a source-safety update; do not interpret its smoke-run metrics as a performance improvement.**

## External host-memory coherence probe passed — issue #61 / merged PR #62 — 2026-08-21

### RR — Really Readable rundown

- **What happened — Proven:** a standalone test imported a 64 KiB aligned CPU allocation into Vulkan and verified data in both directions. At least seven validation-enabled invocations completed 700 of 700 CPU-write → GPU-copy → independent-readback iterations and 700 of 700 GPU-fill → original-host iterations without a validation message.
- **What it means:** direct host-memory import is technically coherent on this Steam Deck for the buffer uses shadPS4 needs. It is a capability pass, not proof that the emulator or game becomes faster.
- **Why:** **host memory** is normal system RAM visible to the CPU; **device-local memory** is the GPU's preferred memory. The only compatible imported type is cached system RAM, so moving every graphics buffer there could make GPU access slower even if it avoids some copying.
- **What the next test proves — Unknown:** a separate, selective benchmark must choose a narrow buffer class and measure GPU cost, copy/readback savings, and foreground frame pacing before runtime code is considered.

### Strict scope

- [Issue #61](https://github.com/deucebucket/shadPS4/issues/61): closed completed
- [PR #62](https://github.com/deucebucket/shadPS4/pull/62): merged into `deck-second-son` at [`96632f689138dad3684e0012c2397df0bc6055ae`](https://github.com/deucebucket/shadPS4/commit/96632f689138dad3684e0012c2397df0bc6055ae)
- Feature commit: `ccb3f315d343db5055e4c75a3a03b971cd6ee4bd`
- Final PR diff: 3 files, 569 insertions, 0 deletions
- Topic: pruned locally and remotely
- Inputs: synthetic patterns only; no emulator process, runtime hook, game data, or title-specific asset

This probe asks Vulkan whether an already allocated, properly aligned host pointer can back a buffer. It then writes a distinct pattern from the CPU, copies that buffer on the GPU into an independent readback allocation, verifies every 32-bit word, fills the imported buffer from the GPU, and verifies the original host pointer. Explicit barriers and fence completion make the direction of ownership visible and testable.

### Exact Deck capability result

| Property | Result | Plain-language meaning |
|---|---:|---|
| GPU / driver | AMD Custom GPU 0932 / RADV VANGOGH | Steam Deck graphics device and Mesa Vulkan driver |
| Extension | `VK_EXT_external_memory_host` available | Vulkan permits importing a host pointer |
| Minimum host-pointer alignment | 4,096 bytes | Imported addresses must start on a 4 KiB boundary |
| Full buffer-cache usage | `0x1f3` | Transfer, uniform, index, vertex, indirect, and storage uses were requested together |
| External feature / compatible handle | `0x4` / `0x80` | Import is supported for a host allocation handle |
| Buffer requirement / allocation | 65,536 / 65,536 bytes | The full 64 KiB test allocation was accepted |
| Pointer / buffer type bits | `0x20` / `0x7ad` | Each side advertises allowable memory types |
| Compatible intersection | `0x20` | Both agree on one memory-type bit |
| Selected memory type | type 5, flags `0xE` | `HOST_VISIBLE | HOST_COHERENT | HOST_CACHED` |
| Device-local? | **No** | The imported allocation remains cached system memory |

The decision set's warm 100-iteration invocations completed in 9.556–14.380 ms. An exact merged-source rebuild produced the same 34,832-byte binary and a final validation-enabled verification completed in 8.963 ms. These tiny synthetic timings verify repeatability; neither range is a game benchmark.

### Published exact merged artifact

The exact merged-source probe was rebuilt with `deck_tools/build_external_host_probe.sh` from `96632f689138dad3684e0012c2397df0bc6055ae`. Its byte identity matched the pre-format result.

| Artifact | Size | SHA-256 |
|---|---:|---|
| [Exact merged probe binary](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/shadps4-96632f68-external-host-probe) | 34,832 bytes | `235458d6d4c55b7877628e1a95aec68a0c6e7f63100e47723c4574fe368b271d` |
| [Exact validation-enabled output](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/shadps4-96632f68-external-host-probe-output.txt) | 582 bytes | `9bb6aadc1a339cea2175481c37e34716b8ee2d618aaed456af2a024b90f19bea` |

### Decision and completion snapshot

- Technical coherence: **passed**.
- Direct migration of all BufferCache allocations: **not authorized and not implemented**; the memory is not device-local.
- Runtime integration: gated on a new, selective synthetic and foreground benchmark.
- Source: both worktrees clean/synchronized at `96632f689138dad3684e0012c2397df0bc6055ae`; fork 70 commits ahead / 0 behind upstream at completion.
- Stable emulator binary: intentionally remains the known-good 374,310,072-byte `b962c584` build, SHA-256 `4ae7177664854ac18eb4809fbe305a1f5eaa0b21f07192eeaedccb29157b70fa`.
- Runtime: write-discard profile `off`; no emulator running; GPU restored to `auto`.

Decision: **retain the standalone probe as reproducible capability evidence. Do not infer an FPS improvement or move the full buffer cache; design a separate selective benchmark first.**

## Balanced external-host benchmark passed — issue #63 / merged PR #64 — 2026-08-21

### RR — Really Readable rundown

- **What happened — Proven:** ten balanced standalone replicates compared the existing device-local shadow-copy route with direct imported host memory at 64, 256, and 512 KiB. Direct import reduced cross-run median submit-to-fence time in every size and run mode; median GPU-fill time was never higher.
- **What it means:** the synthetic benchmark gate passes. The result supports a separate disabled-by-default runtime prototype, but it does not place the mechanism in BufferCache or prove a game-speed improvement.
- **Why:** **submit-to-fence wall time** measures the host-visible duration from sending work until the GPU signals completion. **GPU-fill timestamps** isolate the fill executed on the GPU. Measuring both helps distinguish reduced copying/coordination from a hidden slowdown in GPU work.
- **What the next test proves — Unknown:** an opt-in runtime branch must reach correct foreground gameplay and beat a matched control in FPS, frame time, and readback cost before the mechanism can be accepted.

### Scope and method

- [Issue #63](https://github.com/deucebucket/shadPS4/issues/63): closed completed
- [PR #64](https://github.com/deucebucket/shadPS4/pull/64): merged into `deck-second-son` at [`0ab0da5557ab05c08aa1698e1570fbc9ef63df74`](https://github.com/deucebucket/shadPS4/commit/0ab0da5557ab05c08aa1698e1570fbc9ef63df74)
- Source commit: `837de39f13bdfb10d9c46087bc16c82ffceca6df`
- Final PR diff: 2 files, 343 insertions, 6 deletions
- Topic: pruned locally and remotely
- Runtime scope: none—standalone probe only, with no BufferCache integration, emulator/game path, runtime selector, game data, or FPS capture

For each 64, 256, and 512 KiB size, the probe performs 10 warmups per mode, then 100 rounds and 200 measured samples per mode. The order alternates `ABBA` and `BAAB`, where A is the shadow-copy path and B is direct imported host memory. This balances which mode runs first and which samples are adjacent. Every sample verifies the complete buffer range after the GPU fill, so a fast but incorrect result cannot pass.

### Replicated result

| Size | Five validation replicates: cross-run median direct delta | Five normal replicates: cross-run median direct delta |
|---:|---:|---:|
| 64 KiB | **−9.697%** | **−10.600%** |
| 256 KiB | **−14.396%** | **−16.191%** |
| 512 KiB | **−17.906%** | **−20.570%** |

Negative deltas mean the direct imported path completed submit-to-fence sooner than the shadow path. Across the 30 size/replicate comparisons, the direct path's median GPU-fill time was never higher: results ranged from unchanged to 2.564% lower at the timer's 40 ns resolution. This matters because the compatible imported allocation is not device-local; the data show no fill-median penalty in this microbenchmark, but do not guarantee the same result in a full game workload.

### Exact merged validation proof

The exact 44,192-byte merged probe binary has SHA-256 `58d304f8c1213c379c3fa0957f26f2b8fd5c9a96b5b971737951931ca473067d`. The combined validation run passed full-range checking without a validation message. Its one-run direct wall deltas were −9.701%, −14.848%, and −17.808% at 64, 256, and 512 KiB; these are supporting exact-run values, while the decision uses the five-replicate cross-run medians above.

| Artifact | Size | SHA-256 |
|---|---:|---|
| [Exact merged benchmark binary](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/shadps4-0ab0da55-external-host-benchmark) | 44,192 bytes | `58d304f8c1213c379c3fa0957f26f2b8fd5c9a96b5b971737951931ca473067d` |
| [Exact combined validation output](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/shadps4-0ab0da55-external-host-benchmark-validation.txt) | 1,864 bytes | `d9dc2dcf285cfdec79f488a3b79e34f363de6e7f0772dd9ccfc52c8e0026781f` |
| [Compact ten-replicate result and raw-file fingerprints](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/shadps4-0ab0da55-external-host-benchmark-summary.txt) | 2,996 bytes | `4658b5ab268cab093c8abfdb379ecbeb39617fff964fb6199297f4dea072abac` |

The ten raw replicate outputs remain in the timestamped local evidence directory; the compact public summary records their exact SHA-256 fingerprints without duplicating every raw file.

### Decision and completion snapshot

- Synthetic selective benchmark: **passed**.
- Runtime integration: **not implemented**. Only a separate opt-in prototype gate is cleared.
- Performance claim: none for Second Son or shadPS4 gameplay; there was no emulator process or FPS capture.
- Source: `837de39f13bdfb10d9c46087bc16c82ffceca6df` merged at `0ab0da5557ab05c08aa1698e1570fbc9ef63df74`; topic pruned.
- Stable emulator binary: intentionally remains the known-good 374,310,072-byte `b962c584` build, SHA-256 `4ae7177664854ac18eb4809fbe305a1f5eaa0b21f07192eeaedccb29157b70fa`.
- Runtime: no BufferCache hook, write-discard profile `off`, and no emulator involved in this test.

Decision: **allow only a new disabled-by-default runtime prototype. Require foreground correctness and matched gameplay evidence before any promotion.**

## Selective host-visible runtime prototype rejected — issue #65 / closed PR #66 — 2026-08-21

### RR — Really Readable rundown

- **What happened — Proven:** one BufferCache allocation containing guest address `0x2edaf8000` was switched from device-local to mapped host-visible memory behind an external, default-off selector. Four foreground A-C-A-C legs rendered and exited correctly, but the candidate changed average median FPS by only +0.157% while readback finish and interval wall time became worse.
- **What it means:** the runtime mechanism was active and safe enough for this scene, but it did not improve performance. The draft closed unmerged, the topic was pruned, and the selector returned to `off`.
- **Why:** the selected buffer directly served only 0.514% of the candidate's reported downloaded-byte average. Optimizing roughly half a percent of the measured traffic cannot carry the synthetic benchmark's win into whole-frame pacing.
- **What the next test proves — Unknown:** behavior-neutral per-buffer contribution counters must rank eligible calls and bytes before any multi-buffer selection is implemented.

### Scope and exact implementation

- [Issue #65](https://github.com/deucebucket/shadPS4/issues/65): closed not planned
- [Draft PR #66](https://github.com/deucebucket/shadPS4/pull/66): closed, draft, unmerged
- Candidate source: `ae612a1309fe6855e98393d42da7310769b77892`
- Exact gameplay binary: 374,328,360 bytes; SHA-256 `4d49c8132636ccfe580eb751f5063619581c2b9bf9e7b63f2380560c2c37b074`
- Topic: pruned locally and remotely after rejection

The validation-layer capability probe passed the full required Vulkan usage set, including buffer-device-address support. The gameplay prototype deliberately used mapped VMA host-visible memory rather than literal `VK_EXT_external_memory_host` import. That distinction matters: the standalone probe established a mechanism and timing opportunity, while the runtime branch tested a practical allocator path under the emulator's real BufferCache workload.

The target allocation was 5,104 KiB. The 512 KiB safety cap correctly refused it; explicitly raising the cap to 8,192 KiB selected it. No title or address was compiled into the emulator—the address and cap remained external profile inputs.

### Foreground correctness evidence

Candidate A1, run `20260821-190637-fork`:

![Candidate A1 clean foreground screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-host-visible-a1-game.png)

![Candidate A1 foreground HUD screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-host-visible-a1-hud.png)

Reverse control C2, run `20260821-191436-fork`:

![Control C2 clean foreground screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-host-visible-c2-game.png)

![Control C2 foreground HUD screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-host-visible-c2-hud.png)

The candidate and control both show the correctly lit cannery, Delsin, geometry, and HUD. Controller slot 0 and motion input initialized, the main output opened as stereo 48 kHz, and every leg exited `0`. C1's HUD was truncated during teardown and is intentionally not published; A2 did not produce a screenshot. Their console, MangoHud, system, and exit records remain in the run bundles.

### Exact C-A-A-C result

The decision uses the final 400 MangoHud samples and the last eight complete readback intervals from each run.

| Leg | Run | Final-400 median FPS | Median frame time | Tail-eight finish | Tail-eight wall | Downloaded bytes | Direct calls / bytes |
|---|---|---:|---:|---:|---:|---:|---:|
| A1 candidate | `20260821-190637-fork` | 9.976080 | 100.240000 ms | 2,671.866 ms | 12,611.982 ms | 123,303,808 | 114 / 663,936 |
| C1 control | `20260821-190815-fork` | 9.967700 | 100.324000 ms | 2,585.565 ms | 12,306.275 ms | 122,475,392 | 0 / 0 |
| A2 candidate | `20260821-191302-fork` | 10.010500 | 99.895050 ms | 2,851.784 ms | 12,572.708 ms | 109,091,840 | 115 / 529,920 |
| C2 control | `20260821-191436-fork` | 9.987530 | 100.125000 ms | 2,784.109 ms | 12,341.195 ms | 123,679,232 | 0 / 0 |

| Two-run average | Control | Candidate | Candidate delta |
|---|---:|---:|---:|
| Final-400 median FPS | 9.977615 | 9.993290 | **+0.157%** |
| Median frame time | 100.224500 ms | 100.067525 ms | **−0.157%** |
| Readback finish time | 2,684.837 ms | 2,761.825 ms | **+2.868% worse** |
| Interval wall time | 12,323.735 ms | 12,592.345 ms | **+2.180% worse** |

Candidate direct activity averaged 114.5 calls and 596,928 bytes across its final-eight intervals. That is only 0.514% of the candidate's 116,197,824-byte reported download average. The +0.157% pacing difference is below a practical acceptance threshold and conflicts with worse finish/wall totals; no speedup is claimed.

### Published exact evidence

| Artifact | Size | SHA-256 |
|---|---:|---|
| [Candidate A1 clean screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-host-visible-a1-game.png) | 3,294,264 bytes | `4fd3b60e084903de1bc0dda09bcaf1ae241399031a6a2d60b1eebffe88c5889d` |
| [Candidate A1 HUD screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-host-visible-a1-hud.png) | 1,517,879 bytes | `c9ba320d3589d32846b61d6c791963359476f57e098282ad764a68c31247b5f9` |
| [Control C2 clean screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-host-visible-c2-game.png) | 3,192,032 bytes | `137810e7e28e176832427751177c2726849a3ffe7b5b07f449d3079efae15789` |
| [Control C2 HUD screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-host-visible-c2-hud.png) | 1,467,444 bytes | `261a1610a157aaffc3b6de1ba97118d7b7a3e9d54cca70711f592d661e698852` |
| [Exact C-A-A-C comparison and decision record](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-host-visible-c-a-a-c-comparison.txt) | 3,500 bytes | `a302ccff25617057a7018a4f9e0e2ee0706af782753360c94cb374eaaf90ff89` |
| [Candidate A1 compressed console](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-host-visible-a1-console.log.gz) | 15,986 bytes | `6b19eab5cacd76c655703233824439e16d91e2de65cfea0a2a915f88f6ba503d` |
| [Control C2 compressed console](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-host-visible-c2-console.log.gz) | 14,278 bytes | `aa3301a333979554e9a59d6d23ec0e51effb9510f8a7b904415e1de2e9a71f15` |

### Decision and restored state

- Result: **rejected**; no measurable speedup and worse readback finish/wall totals.
- Issue #65: closed not planned; draft PR #66: closed unmerged; topic pruned.
- Accepted source: restored to `0ab0da5557ab05c08aa1698e1570fbc9ef63df74`.
- `sync-clean`: detached at accepted source with rebuilt 374,297,896-byte binary, SHA-256 `8c46d3a0d5c65424b319b5b391f2c39022090d3814f893d7721942e71b918525`.
- Stable `deck-runtime`: clean at accepted source, retaining the known-good 374,310,072-byte `b962c584` binary, SHA-256 `4ae7177664854ac18eb4809fbe305a1f5eaa0b21f07192eeaedccb29157b70fa`.
- Live profile: address `off`; maximum `512` KiB; GPU restored to `auto`; no emulator running.

Decision: **do not select more buffers blindly. Add behavior-neutral per-buffer contribution counters, rank real traffic, and only then design another bounded prototype.**

## Per-buffer readback contributions measured — issue #67 / merged PR #68 — 2026-08-21

### RR — Really Readable rundown

- **What happened — Proven:** the exact merged build grouped precise-readback activity by cached buffer in a fixed 48-slot table. The final eight intervals recorded 1,024 requests and 137,825,088 downloaded bytes with zero table drops.
- **What it means:** two roughly 21 MiB buffers are strong one-at-a-time candidates because together they account for 96.022646% of measured bytes. The counters provide coverage evidence without changing memory placement or readback behavior.
- **Why:** **byte contribution** says how much traffic belongs to a buffer. **Observed Finish time** says which request was active when the sequential queue wait completed; earlier queued GPU work may be responsible, so the time is association rather than causal attribution.
- **What the next test proves — Unknown:** separate disabled-by-default A/B tests can determine whether converting either high-byte buffer reduces real readback cost and improves foreground pacing without harming rendering.

### Merge and diagnostic scope

- [Issue #67](https://github.com/deucebucket/shadPS4/issues/67): closed completed; [exact result comment](https://github.com/deucebucket/shadPS4/issues/67#issuecomment-5377055153)
- [PR #68](https://github.com/deucebucket/shadPS4/pull/68): merged into `deck-second-son` at [`66b91bb1f97a903987902b0a788f98830beb1c2c`](https://github.com/deucebucket/shadPS4/commit/66b91bb1f97a903987902b0a788f98830beb1c2c)
- Exact foreground binary: 374,401,912 bytes; SHA-256 `9cac47663e8d22958ed4afb72e096b922a5bd8cb0fbd5fb05355c31b11491d9e`
- Diagnostic behavior: fixed-size contribution table used only when existing precise-readback statistics are enabled; zero drops observed
- Runtime semantics: no memory placement, copy range, barrier, tracker transition, wait, or statistics-off behavior changed

### Exact foreground proof

Run `20260821-202121-fork` reached visible Delsin gameplay in the correctly lit Fish Cannery and exited `0` with cache closure. Controller slot 0 registered, gyro and accelerometer initialized at 250 Hz, the main device opened at 48 kHz with the PS4-accurate 8-channel-to-stereo downmix, and the pad-speaker output also opened. The GPU profile transitioned `auto` → `high` for the run → verified `auto` restoration.

![Exact merged per-buffer counters, clean foreground screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-buffer-contributions-clean.png)

![Exact merged per-buffer counters, foreground HUD screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-buffer-contributions-hud.png)

MangoHud recorded 879 samples with a 10.00 FPS median and 100.00 ms median frame time; the captured HUD shows 9 FPS. The 25.06 whole-run mean is invalid as a performance claim because launch/startup values reached 165.56 FPS. This run proves diagnostic correctness and gameplay reachability—not an FPS gain or playability.

### Tail-eight contribution result

| Measure | Result |
|---|---:|
| Requests | 1,024 |
| Writes / reads | 682 / 342 |
| Downloaded bytes | 137,825,088 |
| Observed Finish time | 2,913.509 ms |
| Interval wall time | 12,508.228 ms |
| Contribution-table capacity | 48 slots |
| Table drops | 0 |

| Buffer | Allocation size | Downloaded bytes | Byte share | Associated Finish | Finish share |
|---|---:|---:|---:|---:|---:|
| `0x26ed58000` | 21,053,440 | 66,182,336 | — | 432.146 ms | — |
| `0x26cf58000` | 21,053,440 | 66,160,960 | — | 460.159 ms | — |
| **Two-buffer combined** | — | **132,343,296** | **96.022646%** | **892.305 ms** | **30.626471%** |
| `0x248000000` | 268,451,840 | 109,440 | **0.079405%** | 1,666.273 ms | **57.191277%** |

The 256 MiB allocation is not automatically responsible for 57% of the wait. `Finish` is observed on a sequential queue: the request associated with that buffer may be waiting for earlier work submitted by other buffers. Its large timing share is a reason to instrument ordering, not a reason to optimize that allocation first.

### Published exact evidence

| Artifact | Size | SHA-256 |
|---|---:|---|
| [Clean foreground screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-buffer-contributions-clean.png) | 3,189,484 bytes | `2b6dceb614d5f55d828f249e9d3fc13f9c5f4dcd1814e8bf95100745a8d88918` |
| [Foreground HUD screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-buffer-contributions-hud.png) | 1,467,553 bytes | `eb587e598147930233b33f7352c7bac35d2a03e524c618755dfb26336549b68a` |
| [MangoHud performance summary](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-buffer-contributions-performance-summary.txt) | 1,065 bytes | `6f5780ffb2c3c2909c7c60a7d1a2148734290b26db860959388f178f0b7b275b` |
| [System and exact-binary record](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-buffer-contributions-system.txt) | 5,644 bytes | `36c390ef43e4876d19a062ba9d2fbde9dfc2651bcedea8f418ea0e7a0112bcfd` |
| [Compressed console and counter evidence](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-buffer-contributions-console.log.gz) | 18,856 bytes | `457b0dc9724f2775b9091d27d707bb840987ee708de7f8b895e75aeba4072147` |
| [Compact tail-eight contribution summary](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-buffer-contributions-tail8.txt) | 1,623 bytes | `a6fb79093329d81e38f1f2fbec9151d22cee001908b1dbe8f341ba5f73dcc9d4` |

### Decision and completion snapshot

- Measurement: **complete and merged**; behavior-neutral counters are available behind existing statistics.
- Exact source/runtime: both source worktrees clean at `66b91bb1f97a903987902b0a788f98830beb1c2c`; stable runtime held the exact foreground-tested binary above.
- Run completion: exit `0`, cache closure, GPU restored to `auto`, no emulator left running.
- Rejected selector: host-visible address profile remains `off`.
- Performance interpretation: no FPS or playability claim.

Decision: **begin one-buffer-at-a-time experiments with the two high-byte 21 MiB allocations. Treat finish-time rankings as association until queue ordering proves causation.**

## Byte-dominant host-visible buffer rejected — issue #69 / closed PR #70 — 2026-08-21

### RR — Really Readable rundown

- **What happened — Proven:** the candidate kept one high-byte buffer anchored at `0x26cf58000` in host-visible memory through replacement objects. Tail-eight downloaded bytes, copies, `Finish` time, and interval wall time all fell, but the two-run average lost 5.167774% median FPS and added 4.914525% median frame time.
- **What it means:** the memory path worked and rendered correctly, but it did not make the game faster. The draft was closed without merge and no runtime profile was promoted.
- **Why:** **host-visible memory** is mapped memory that both the CPU and GPU can access, which can remove staging-copy work. Frames also depend on GPU execution, synchronization, and request timing; the request mix varied between runs, so lower internal counters cannot be treated as a causal FPS win.
- **What the next test proves — Unknown:** before changing buffer residency again, a bounded diagnostic must identify which remaining queue/wait cost lands on the critical frame path under a more closely matched request mix.

### Experiment identity and scope

- [Issue #69](https://github.com/deucebucket/shadPS4/issues/69): closed not planned
- [Draft PR #70](https://github.com/deucebucket/shadPS4/pull/70): closed, draft, unmerged
- Development commits: `796ce66a`, `2aab9ef6`, final `79ef69fcd4dfd19085490034b1a47f7ee2cc56a2`
- Exact experimental identity: `v.0.18.0-97-g79ef69fc`
- Exact binary: 374,420,032 bytes; SHA-256 `02e635abe0056b9bb498917d0af7ee687b5383cf013d264aca8a9544a14b5d7c`
- Candidate selector: `20400-20700:1`; control selector: `off`

The candidate selected one allocation lineage anchored at `0x26cf58000`. “Lineage” means the experiment followed the logical buffer when the emulator replaced its backing object instead of assuming one allocation object lived forever. A1 recorded 9 bounded lineage replacements and A2 recorded 8; both candidates still had nonzero direct-host calls in the final tail.

Three earlier runs were deliberately excluded from the controlled result:

- `20260821-203950-fork`: the exact selector missed after cold-run allocation-size drift.
- `20260821-204506-fork`: selection was initially active, but a replacement object reverted to device-local memory and later direct-host intervals fell to zero.
- `20260821-204948-fork`: lineage persistence smoke passed, but this run preceded the controlled C‑A‑A‑C sequence.

These runs were useful for making the experiment valid; they were not folded into its performance result.

### Foreground correctness proof

All four controlled runs used the exact binary above and the saved Fish Cannery scene. Every clean capture shows correct lighting, Delsin, the cannery, movement prompt, and `ESCAPE SHERIFF` objective. Every run registered controller slot 0, initialized gyro and accelerometer, opened the 48 kHz 8-channel guest mix through stereo output, exited `0`, closed the cache, restored the GPU property to `auto`, and reported zero contribution-table drops.

| C1 control | A1 candidate |
|---|---|
| ![C1 clean foreground control](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-host-visible-hot-buffer-c1-clean.png) | ![A1 clean foreground candidate](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-host-visible-hot-buffer-a1-clean.png) |

| A2 candidate | C2 control |
|---|---|
| ![A2 clean foreground candidate](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-host-visible-hot-buffer-a2-clean.png) | ![C2 clean foreground control](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-host-visible-hot-buffer-c2-clean.png) |

### Exact C‑A‑A‑C result

The performance decision uses the final 600 MangoHud samples from each run. All four runs used the same experimental binary; only the candidate selector changed.

| Leg | Run | Final-600 mean FPS | Median FPS | Mean frame time | Median frame time |
|---|---|---:|---:|---:|---:|
| C1 | `20260821-205154-fork` | 11.055379 | 8.596290 | 106.779866 ms | 116.329000 ms |
| A1 | `20260821-205416-fork` | 11.065885 | 8.920300 | 106.705927 ms | 112.104500 ms |
| A2 | `20260821-205647-fork` | 10.728770 | 8.663240 | 106.438697 ms | 115.431500 ms |
| C2 | `20260821-205904-fork` | 10.854975 | 9.945445 | 105.949275 ms | 100.548500 ms |

| Two-run average | Mean FPS | Median FPS | Mean frame time | Median frame time |
|---|---:|---:|---:|---:|
| Control | 10.955177 | 9.270867 | 106.364570 ms | 108.438750 ms |
| Candidate | 10.897327 | 8.791770 | 106.572312 ms | 113.768000 ms |
| Candidate versus control | **−0.528056%** | **−5.167774%** | **+0.195311%** | **+4.914525%** |

The candidate did not meet the performance gate. It was slower on the two pacing measures that matter most here: median FPS and median frame time.

### Tail-eight mechanism evidence

| Leg | Requests | Writes / reads | Downloaded bytes | Copies | `Finish` | Interval wall | Direct-host calls / bytes |
|---|---:|---:|---:|---:|---:|---:|---:|
| C1 | 1,024 | 620 / 404 | 169,714,816 | 105,958 | 2,214.698 ms | 9,342.114 ms | 0 / 0 |
| A1 | 1,024 | 351 / 673 | 131,166,976 | 36,697 | 1,500.215 ms | 6,560.654 ms | 149 / 64,969,280 |
| A2 | 1,024 | 524 / 500 | 110,745,728 | 41,590 | 1,442.164 ms | 6,533.209 ms | 116 / 53,664,384 |
| C2 | 1,024 | 486 / 538 | 169,792,256 | 103,608 | 2,134.875 ms | 9,090.322 ms | 0 / 0 |

Candidate pair-average deltas were downloaded bytes **−28.745901%**, copies **−62.643272%**, `Finish` time **−32.352463%**, and wall time **−28.962927%**. This proves the selected mechanism removed substantial measured copy work. It does **not** prove a causal timing win: the read/write request mix differed between legs, and queue-associated `Finish` time can include earlier work. The matched foreground pacing result remains the promotion decision.

### Published exact evidence

| Artifact | Size | SHA-256 |
|---|---:|---|
| [C1 clean screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-host-visible-hot-buffer-c1-clean.png) | 3,176,409 bytes | `9286268ae5d0d56f6849a14138323459253c176ee342d7567bc1ea89ea083279` |
| [A1 clean screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-host-visible-hot-buffer-a1-clean.png) | 3,172,162 bytes | `e95f262ae6dd4270235f869859756084a179034e700e490aa55ea0eea624178b` |
| [A2 clean screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-host-visible-hot-buffer-a2-clean.png) | 3,153,679 bytes | `d1f3e622a94cf8bdd4e397159d79d12c7ba4486a306029cd17a17e31325a9972` |
| [C2 clean screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-host-visible-hot-buffer-c2-clean.png) | 3,182,797 bytes | `14b764db3ac242e335cd3cfbda50edaae7f3e67a4ff1187de9d9adda838851a0` |
| [Exact C‑A‑A‑C comparison](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-host-visible-hot-buffer-comparison.txt) | 4,502 bytes | `b78e8684dec7cd2af75e026084f401a061fa3241037f2b91b427aac9df3d01ba` |
| [C1 performance summary](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-host-visible-hot-buffer-c1-performance-summary.txt) | 1,067 bytes | `2e30590d9f2e9865016fc98b36c1f95f2c659cfe76c4512bcd89032397aa7973` |
| [C1 tail-eight readbacks](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-host-visible-hot-buffer-c1-readback-tail8.txt) | 1,778 bytes | `1721de64d507204eee7ba8530b0e2ec8c395b08a6ac5fbbdbc2ffaa379f6f861` |
| [C1 system record](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-host-visible-hot-buffer-c1-system.txt) | 5,747 bytes | `5488e5afeea01ef013b9d2bbc6b890edcb70cb52ef47a63e4e07c0eaecfd1e6a` |
| [A1 performance summary](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-host-visible-hot-buffer-a1-performance-summary.txt) | 1,067 bytes | `782cca2b27ee1d11055e02a3399b051a1a185f1bd09e9e23348e7d2c945c5f70` |
| [A1 tail-eight readbacks](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-host-visible-hot-buffer-a1-readback-tail8.txt) | 1,889 bytes | `23e62052de67d19051d4ea54176a7bbf4caa9ccb2395f194b758ec05d77ffe38` |
| [A1 system record](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-host-visible-hot-buffer-a1-system.txt) | 5,757 bytes | `75fdda387bf09f48200bcd60264c73f27fc7fa2532441127a4b1c508701b05ad` |
| [A1 compressed console](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-host-visible-hot-buffer-a1-console.log.gz) | 27,710 bytes | `565ccf9374a3d6cf9b44ddd4319ab928ab5cb020443248eed84ae802965f1136` |
| [A2 performance summary](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-host-visible-hot-buffer-a2-performance-summary.txt) | 1,067 bytes | `2a1209e32fcff252a312d7c54bdb78bf6a93f85f8f3d581dd23d699aeb9b07d5` |
| [A2 tail-eight readbacks](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-host-visible-hot-buffer-a2-readback-tail8.txt) | 1,763 bytes | `6b4ef394f5b38e6926a8f73e76fd93e59add3b3af96967c1a71a3e00479990e5` |
| [A2 system record](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-host-visible-hot-buffer-a2-system.txt) | 5,757 bytes | `f96f191380f77820aab358aa7e1eea1cab010775e946908fc9361c48564f5007` |
| [A2 compressed console](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-host-visible-hot-buffer-a2-console.log.gz) | 24,854 bytes | `c18924d50b65a34589a042a2718e9edab005864d4668fcd2b8433f799eda36f1` |
| [C2 performance summary](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-host-visible-hot-buffer-c2-performance-summary.txt) | 1,067 bytes | `c2569377536aa18a2ce8dc9fcb047060303b8bfa53a6c6a7f66a235d1c78d0d6` |
| [C2 tail-eight readbacks](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-host-visible-hot-buffer-c2-readback-tail8.txt) | 1,725 bytes | `777424ea23b147c17149eca6b9da3d4b1e6de625dbcdf05e1bac0a69965c0be8` |
| [C2 system record](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-host-visible-hot-buffer-c2-system.txt) | 5,747 bytes | `b3be96f5d220f2921ed2749dc90995a2cade5d96c9b8209983f4a2e45b138fe7` |

### Decision and restored state

- Verdict: **rejected despite substantial copy-work reduction**; no merge, no profile promotion, and no FPS/playability claim.
- Issue #69: closed not planned; draft PR #70: closed unmerged; topic pruned locally and remotely.
- Accepted source: `66b91bb1f97a903987902b0a788f98830beb1c2c` in both clean source worktrees.
- Stable `deck-runtime` binary: 374,401,912 bytes; SHA-256 `9cac47663e8d22958ed4afb72e096b922a5bd8cb0fbd5fb05355c31b11491d9e`.
- `sync-clean` accepted-source rebuild: 374,344,144 bytes; SHA-256 `1539cf17d52c43ea415b353723efd7f70d398dc9ccc2a47403401651b393141f`.
- Completion state: selector file absent, GPU `auto`, no emulator running.

Decision: **do not revive this lineage selector from its copy-counter result. Explain the remaining frame-critical wait first, then require repeatable matched foreground pacing before retaining another residency prototype.**

## Copied-range readback barrier rejected — issue #71 / closed PR #72 — 2026-08-21

### RR — Really Readable rundown

- **What happened — Proven:** the candidate replaced each whole-buffer transfer-read barrier with one barrier around the smallest contiguous span containing every range the request would copy. The measured span was only 0.420–0.581% of whole-buffer scope.
- **What it means:** the synchronization scope became more precise by more than 99%, but gameplay did not become repeatably faster. The draft was closed without merge and no selector was promoted.
- **Why:** a **barrier** tells the GPU which memory access must finish before another begins. Its byte range can shrink while the same dependency still takes the same time. The first pair was neutral; the middle apparent win had order/thermal/request-mix confounders; the cooled reverse pair was slightly slower with worse p95 frame time.
- **What the next test proves — Unknown:** another bounded experiment must target a different measured portion of readback waiting and beat a cooled reverse-order foreground control.

### Experiment identity and mechanism

- [Issue #71](https://github.com/deucebucket/shadPS4/issues/71): closed not planned
- [Draft PR #72](https://github.com/deucebucket/shadPS4/pull/72): closed, draft, unmerged
- Initial implementation: `c2752653`; corrected tested implementation: `ebfd1be553df9f6a4cd93b9b297e161af1840360`; docs-only final: `4f9c548b`
- Exact tested identity: `v.0.18.0-96-gebfd1be5`
- Exact binary: 374,361,712 bytes; SHA-256 `770ba454abab5a7e4fde9818b1956acfdf736e23defa6a14a6905757f18cc421`

The accepted path places one Vulkan transfer-read barrier over the complete cached buffer before copying precise-readback ranges. The opt-in candidate kept one barrier but limited its offset and size to the smallest contiguous span that covered the ranges actually copied. Copies, scheduler `Finish`, CPU writeback, dirty tracking, and the accepted default behavior were unchanged.

Discovery run `20260821-211923-fork` is excluded from every comparison. Its first implementation build did not roll the new per-buffer range fields into the per-request aggregate, so the reported range counters remained zero. Commit `ebfd1be553df9f6a4cd93b9b297e161af1840360` corrected that diagnostic defect before the six controlled runs.

### Foreground correctness proof

All six controlled runs rendered the correctly lit Fish Cannery with Delsin, tutorial prompt, and objective visible. Every run registered the controller, opened the guest 48 kHz eight-channel stream through the forced stereo host path, and exited `0`. The captures prove foreground correctness and test reachability—not a speedup.

| C1 control | A1 candidate |
|---|---|
| ![C1 whole-buffer barrier control](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-range-barrier-c1-hud.png) | ![A1 copied-range barrier candidate](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-range-barrier-a1-hud.png) |

| A2 candidate | C2 control |
|---|---|
| ![A2 copied-range barrier candidate](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-range-barrier-a2-hud.png) | ![C2 whole-buffer barrier control](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-range-barrier-c2-hud.png) |

| A3 cooled candidate | C3 cooled control |
|---|---|
| ![A3 cooled copied-range candidate](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-range-barrier-a3-hud.png) | ![C3 cooled whole-buffer control](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-range-barrier-c3-hud.png) |

### Exact final-600 performance result

| Leg | Run | Mean FPS | Median FPS | 1% low | Mean frame time | Median frame time | p95 frame time |
|---|---|---:|---:|---:|---:|---:|---:|
| C1 | `20260821-212227-fork` | 7.797603 | 7.498885 | 4.269942 | 135.365661 ms | 133.353500 ms | 201.101200 ms |
| A1 | `20260821-212810-fork` | 7.786764 | 7.499390 | 4.284239 | 134.930470 ms | 133.344000 ms | 184.265550 ms |
| A2 | `20260821-213051-fork` | 7.230023 | 6.678605 | 3.747063 | 149.162701 ms | 149.732000 ms | 233.789000 ms |
| C2 | `20260821-213334-fork` | 6.115576 | 5.903460 | 3.514180 | 174.028039 ms | 169.392000 ms | 233.105000 ms |
| A3 | `20260821-213722-fork` | 7.695599 | 7.498260 | 4.353990 | 135.280421 ms | 133.364000 ms | 184.236400 ms |
| C3 | `20260821-213947-fork` | 7.816722 | 7.506425 | 6.003850 | 129.146968 ms | 133.219500 ms | 149.973400 ms |

| Pair | Median FPS delta | Median frame-time delta | p95 frame-time delta | Decision |
|---|---:|---:|---:|---|
| A1 versus C1 | +0.006734% | −0.007124% | −8.371730% | Neutral; no meaningful median improvement |
| A2 versus C2 | +13.130351% | −11.606215% | +0.293430% | Invalid as promotion evidence; C2 is the end-of-sequence order/thermal/request-mix outlier and the apparent gain did not replicate |
| A3 versus C3, cooled reverse order | **−0.108773%** | **+0.108468%** | **+22.846051%** | Regression; performance hypothesis rejected |

The cooled reverse-order pair is the discriminating result: the candidate did not improve median pacing and worsened the long-frame tail. The game remains far from playable.

### Tail-eight barrier-scope evidence

| Leg | Requests | Writes / reads | Downloaded bytes | Barrier span / buffer bytes | Scope | `Finish` / wall |
|---|---:|---:|---:|---:|---:|---:|
| C1 | 1,024 | 477 / 547 | 136,454,144 | 152,091,140 / 29,928,472,576 | 0.508% | 3,577.861 / 10,960.906 ms |
| A1 | 1,024 | 562 / 462 | 127,218,752 | 140,649,020 / 24,350,081,024 | 0.578% | 2,803.305 / 8,751.162 ms |
| A2 | 1,024 | 469 / 555 | 133,163,584 | 147,699,798 / 25,429,049,344 | 0.581% | 3,561.339 / 11,484.659 ms |
| C2 | 1,024 | 709 / 315 | 128,345,728 | 149,248,768 / 35,496,787,968 | 0.420% | 7,549.227 / 18,133.846 ms |
| A3 | 1,024 | 680 / 344 | 141,195,584 | 164,314,068 / 38,521,634,816 | 0.427% | 4,962.435 / 15,504.542 ms |
| C3 | 1,024 | 607 / 417 | 152,391,744 | 172,071,020 / 34,991,865,856 | 0.492% | 4,275.291 / 12,652.194 ms |

**Proven:** the candidate limits barrier scope to the copied range, cutting nominal coverage by more than 99%. **Not proven:** that scope reduction shortens the frame-critical dependency. Read/write mix, copies, allocation totals, thermal position, and associated `Finish` timing differed, so none of the internal timing deltas can replace the foreground repeatability result.

### Published exact evidence

| Artifact | Size | SHA-256 |
|---|---:|---|
| [C1 HUD](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-range-barrier-c1-hud.png) | 1,354,498 bytes | `6fd3529838ecf4ecf1b7bd41d8aca2039bf1ee2ea348875a0c886dc46a60f33b` |
| [A1 HUD](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-range-barrier-a1-hud.png) | 1,298,378 bytes | `6f5a7955ebe5c020d9d2981884eae712b4a966e32826a66a958c04f12d854ec3` |
| [A2 HUD](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-range-barrier-a2-hud.png) | 1,314,124 bytes | `959d51ec58a040681ea457585bbe659f72699442089dcdd09b853813ae29b441` |
| [C2 HUD](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-range-barrier-c2-hud.png) | 1,322,819 bytes | `a0e0363dd00e16006b73f43879fd234749e616d4d87ff81c0d414f93f9256a83` |
| [A3 HUD](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-range-barrier-a3-hud.png) | 1,322,900 bytes | `f72326ccaaeaf9c361303007259e8698aa2b0ddf4ad061acfec555f9364834a9` |
| [C3 HUD](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-range-barrier-c3-hud.png) | 1,315,200 bytes | `aaaa8f0b4e9e395e9cbda169028d3cc72e11e43534eb6ff587bc996211e6f8af` |
| [Exact six-run comparison](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-range-barrier-comparison.txt) | 7,075 bytes | `d2c065428d3b309a690c2435ec6149f4e57d09b77f324a977d76a15a2e189cc5` |
| [C1 performance](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-range-barrier-c1-performance-summary.txt) | 1,066 bytes | `39d146b219a6452116865ecd7aeeb77538d385506fd2365368bd3861bb01c49d` |
| [C1 system](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-range-barrier-c1-system.txt) | 5,575 bytes | `37119ae742c52f37e8976b348f49b35275e4b3cabc4a85efe501a7a69606150b` |
| [C1 compressed console](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-range-barrier-c1-console.log.gz) | 40,359 bytes | `d5f4be24ac42a7fcc97a04dae6bd51b9b41d7d71f8a03ccf8f7e64138fa0d392` |
| [A1 performance](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-range-barrier-a1-performance-summary.txt) | 1,064 bytes | `d0ca4ae4c1abba406b4bf15686a712ccad9786a8548b18aef16225d2cc5ad1da` |
| [A1 system](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-range-barrier-a1-system.txt) | 5,575 bytes | `7d72fdf1cf7973320d0459789a17c7f60188cb0cedcd881a6e499f239f784337` |
| [A1 compressed console](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-range-barrier-a1-console.log.gz) | 24,884 bytes | `6c9511b2c036a89874e76ed9e2aabfc1f3455a169120bcfe1416c856b917ad67` |
| [A2 performance](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-range-barrier-a2-performance-summary.txt) | 1,065 bytes | `c4ce23bc4eeb1feab24065266bdee67e634158dca1ab9d1746d7d44d2494a553` |
| [A2 system](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-range-barrier-a2-system.txt) | 5,575 bytes | `4853db1fad3d0d4a8a1b96d879f77be7f71c20009a05aaf07bcd0745fffb8043` |
| [A2 compressed console](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-range-barrier-a2-console.log.gz) | 23,939 bytes | `d1fc519e664f9d4a771a97dccffbc8ff17c9870d305aa837bb2adc696cac81ee` |
| [C2 performance](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-range-barrier-c2-performance-summary.txt) | 1,066 bytes | `2e1c597cf7f65fc9eb432678ce492bf5df75f1a9f720ad9819a62916fee051f3` |
| [C2 system](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-range-barrier-c2-system.txt) | 5,575 bytes | `973c638cb01d4d0f01cdfbe10378fc2ed2cb7cbc1e9b7447ed63ccce513c39ec` |
| [C2 compressed console](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-range-barrier-c2-console.log.gz) | 20,857 bytes | `07e53d32ff92352d6d8535c13b4f5ea3df2e0948d0b4cf1bf1742c57810b0f5f` |
| [A3 performance](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-range-barrier-a3-performance-summary.txt) | 1,064 bytes | `0a075e50571ce362c14b50bb59add0060a0999ee3040428810b70645f6efee40` |
| [A3 system](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-range-barrier-a3-system.txt) | 5,575 bytes | `0858db4a74fd74063d52befb3f07ce685c1b2df9bf856bc5c2a96b6c668a6182` |
| [A3 compressed console](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-range-barrier-a3-console.log.gz) | 20,659 bytes | `61e7a17856c8b290346def12e67893886a1f13f8f4febe6a610c55590c9ce62f` |
| [C3 performance](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-range-barrier-c3-performance-summary.txt) | 1,063 bytes | `3bc3f921020c265a0d79e47c8fb48536aaaa7f3e4a65c238710b43516b619c53` |
| [C3 system](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-range-barrier-c3-system.txt) | 5,575 bytes | `fc9b751e2dddb12b2870f8f56049e4593e0ad83393060083683dfa5d25f7642c` |
| [C3 compressed console](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-range-barrier-c3-console.log.gz) | 21,353 bytes | `00dae040e950be45ab7b0762211c85f2dd821b5c053f3f40a2b1a1e4b5adc88c` |
| [Excluded smoke system](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-range-barrier-smoke-system.txt) | 5,575 bytes | `acb46c4888392b85e2d47bc84c37f4d1f17a7384a3465081504eee35b325c1bd` |
| [Excluded smoke compressed console](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-range-barrier-smoke-console.log.gz) | 15,459 bytes | `4151a6ed91df7289027a8612c15db568ccc75754812d6cdcf035e8ba9fb0809f` |

### Decision and restored state

- Verdict: **scope reduction proven; performance benefit rejected**. No merge, selector, FPS win, or playability claim.
- Issue #71: closed not planned; draft PR #72: closed unmerged; topic pruned locally and remotely.
- Issue-completion source/runtime snapshot: both source worktrees were clean at `66b91bb1f97a903987902b0a788f98830beb1c2c`, with `sync-clean` detached and `deck-runtime` on the accepted branch; stable runtime retained the 374,401,912-byte binary, SHA-256 `9cac47663e8d22958ed4afb72e096b922a5bd8cb0fbd5fb05355c31b11491d9e`.
- Completion state: range-barrier selector file absent, GPU property `auto`, no emulator running.

Decision: **do not assume barrier byte range is the dominant cost. Preserve this as negative evidence and target a separately measured part of the readback wait next.**

## Precise-readback phase timing merged — issue #73 / PR #74 — 2026-08-21

### RR — Really Readable rundown

- **What happened — Proven:** an optional diagnostic now waits for older submitted GPU work first, then submits and waits for the command buffer that contains the current precise-readback copy. The exact merged tail split measured finish time into 38.284% prior backlog and 59.703% current-command-buffer wait.
- **What it means:** the old `Finish` number combined two different delays. Both matter, and the current-command-buffer phase is larger in the exact merged run.
- **Why:** a **command buffer** is a batch of recorded GPU commands. The current buffer can include earlier recorded work in addition to the copy, so its 59.703% share is not a pure measurement of copy cost.
- **What the next test proves — Unknown:** behavior-neutral counters must decompose the work already recorded in the current command buffer before another synchronization design is attempted.

### Merge and diagnostic behavior

- [Issue #73](https://github.com/deucebucket/shadPS4/issues/73): closed completed
- [PR #74](https://github.com/deucebucket/shadPS4/pull/74): merged, non-draft, at [`f425f9909f53fa02b91fd46953249c6c296c2959`](https://github.com/deucebucket/shadPS4/commit/f425f9909f53fa02b91fd46953249c6c296c2959)
- Corrected premerge code: `3263a692ee4d2c58cec40de85f4c47e99b877818`
- Corrected premerge binary: 374,359,136 bytes; SHA-256 `c4892933137727a262151138e1baa31a393082ec51bd978b5feb300b04d3f8de`; embedded `v.0.18.0-96-g3263a692`
- Exact merged binary: 374,416,904 bytes; SHA-256 `a832ccd3933ff1bd82872989ff0c237262563ee6bf8e1397505b69c6cbc4988c`; embedded `deck-second-son v.0.18.0-98-gf425f990`
- Topic: pruned after review and merge

The diagnostic is disabled by default and requires existing readback statistics. When it is enabled, it adds a wait boundary before submitting the current command buffer, so it intentionally changes scheduling. When it is off, the original single-submit/single-wait path remains intact. This is not a behavior-neutral FPS optimization.

### Discovery, failure, and supported-shutdown sequence

| Run | Outcome | Included? | What it proves |
|---|---|---|---|
| `20260821-220348-fork` | Discovery build; phase totals emitted as zero and embedded branch metadata was stale | Excluded | Per-buffer phase values were omitted from request aggregation; corrected in `3263a692` |
| `20260821-220614-fork` | Corrected premerge foreground visual; external Ctrl-C after capture, exit `130` | Visual/counter proof only | Correct rendering, controller/audio markers, and nonzero phase counters |
| `20260821-220921-fork` | Direct X11 window destruction caused `shadPS4:GpuComm` access violation, exit `133` | Negative shutdown evidence | The filename containing `clean-exit` is misleading; this run was never clean and X11 destruction is unsupported |
| `20260821-221422-fork` | External Ctrl-C, exit `130`; host X11 capture saw a direct-scanout black plane | Shutdown-route discovery only | Ctrl-C was not the intended clean route; the black host capture is not visual game evidence |
| `20260821-221744-fork` | Supported shadPS4 IPC `STOP`; cache dumped; exit `0` | Accepted premerge clean-exit proof | Corrected binary and shutdown path both completed cleanly |
| `20260821-222920-fork` | Exact merged identity; IPC `STOP`; cache dumped; exit `0` | Accepted merged proof | Final source identity, counter split, controller/audio, and clean shutdown confirmed |

### Foreground visual and identity boundary

![Corrected premerge phase-timing foreground evidence](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-phase-timing-premerge-foreground.png)

The 1,324,907-byte screenshot, SHA-256 `2e6dfa6209f8e505af76beab5c831428c8fc77488acb32bd77d1e65cfb8b578a`, shows the corrected **premerge** binary rendering the lit cannery, Delsin, geometry, tutorial prompt, and objective in foreground Gamescope. It is not labeled as a merged-binary screenshot. Exact merged identity is instead proved by the `20260821-222920-fork` system record, console, counters, supported IPC `STOP`, cache dump, and exit `0`.

### Corrected premerge measurements

| Evidence run | Requests | Writes / reads | Downloaded bytes | Prior wait | Current-command-buffer wait | Finish | Request rate | Finish share |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `20260821-220614-fork` visual/counter | 1,024 | 448 / 576 | 139,491,776 | 1,087.239 ms (38.091%) | 1,711.542 ms (59.963%) | 2,854.330 ms | 121.326/s | 33.819% |
| `20260821-221744-fork` IPC clean exit | 1,024 | 474 / 550 | 134,703,744 | 800.815 ms (23.926%) | 2,474.714 ms (73.938%) | 3,346.995 ms | 97.091/s | 31.735% |

Both tails recorded zero buffer-table drops. The supported-stop run recorded 1,198 whole-run MangoHud samples, 7.51 median FPS, and 133.13 ms median frame time. Startup contaminates whole-run performance, and there is no matched A/B, so these are correctness/diagnostic context only.

### Exact merged confirmation

Run `20260821-222920-fork` used the 374,416,904-byte merged binary above. Controller slot 0 registered; the main output opened as 48 kHz stereo and the pad speaker as 48 kHz mono. Supported IPC `STOP` dumped cache and returned exit `0`.

| Measure | Exact merged tail-eight result |
|---|---:|
| Requests | 1,024 |
| Writes / reads | 632 / 392 |
| Downloaded bytes | 166,125,888 |
| Prior-submission wait | 1,735.199 ms (**38.284%**) |
| Current-command-buffer wait | 2,705.998 ms (**59.703%**) |
| Measured finish | 4,532.446 ms |
| Request rate | 75.809/s |
| Finish share of interval wall time | 33.555% |
| Buffer-table drops | 0 |

The whole-run MangoHud summary contains 944 samples with 8.53 median FPS and 117.18 ms median frame time. This confirms merged diagnostic operation and clean shutdown only; it is not a performance win or a playability claim.

**Important limit:** “current command buffer” does not mean “only the current copy.” Commands recorded earlier can share that buffer, and enabling the diagnostic changes when submission waits occur. The next gate is measurement-only decomposition, not immediate synchronization surgery.

### Published exact evidence

| Artifact | Size | SHA-256 |
|---|---:|---|
| [Complete phase-timing evidence summary](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-phase-timing-summary.txt) | 6,210 bytes | `9a4860a22c2cbd534c9123ac3a8f170a305806ad3e8b9dd6516e0553b4547ef3` |
| [Corrected premerge foreground screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-phase-timing-premerge-foreground.png) | 1,324,907 bytes | `2e6dfa6209f8e505af76beab5c831428c8fc77488acb32bd77d1e65cfb8b578a` |
| [Corrected premerge visual system record](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-phase-timing-premerge-visual-system.txt) | 5,571 bytes | `88db57a4a2fc01e4eddc3e426dc3b241795c6fe80397021389080967187246ba` |
| [Corrected premerge visual console](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-phase-timing-premerge-visual-console.log.gz) | 27,078 bytes | `b2000a48a241bf8d46aa868bb23cb8866c003eb484af67a9e3346f0d7cd1e496` |
| [Excluded discovery system record](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-phase-timing-discovery-system.txt) | 5,571 bytes | `3cc5bac7f9529c5351a0fb730a54cbee1a9ea555611675ed4e8312cb6a88b331` |
| [Excluded discovery console](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-phase-timing-discovery-console.log.gz) | 14,945 bytes | `ec2d1782eb43ef1bcef1fb6e0f167fea5b74095c5bf95d67d80b601b03c28073` |
| [Rejected X11-destroy console](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-phase-timing-x11-destroy-console.log.gz) | 18,075 bytes | `6eb2ad892ca74f2447e59c0346de137c1631377e80ab55c4f7810bfdb80791ff` |
| [Ctrl-C route console](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-phase-timing-ctrl-c-console.log.gz) | 32,897 bytes | `16ac62d8e34f1f97e9130357ec06b6524a85b796e78ddc638eb4dc89a4d76003` |
| [Premerge IPC-stop performance](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-phase-timing-ipc-stop-premerge-performance.txt) | 1,063 bytes | `a8fe6828c0be7e576301a9c582ad405638a5d88d4023a183dfeff0128778fb9b` |
| [Premerge IPC-stop system](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-phase-timing-ipc-stop-premerge-system.txt) | 5,571 bytes | `203e499494b82f768c9567a78b104b05df9a94525e9ebf0b8de37224ceb600e7` |
| [Premerge IPC-stop console](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-phase-timing-ipc-stop-premerge-console.log.gz) | 22,303 bytes | `0293f5f04e2b8bae6a98e9e1a842399cb220f96420939d0de6b6a70ad7bcf25f` |
| [Exact merged performance](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-phase-timing-merged-performance.txt) | 1,061 bytes | `df2d6732d251dfd99b140748ddb98f92f91f1ad87ca6b7d49f82517344c919cf` |
| [Exact merged system](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-phase-timing-merged-system.txt) | 5,553 bytes | `df6a39cdceb47c0b0a9891a1f850f7e22443e7128e3bbc4ba9290c29a60e183a` |
| [Exact merged compressed console](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-phase-timing-merged-console.log.gz) | 19,809 bytes | `8f1ead100248d8e1437ab7171baa6e409b41fcdb272c324ad304a77a333fe1c1` |

The exact merged raw console before deterministic compression was 166,242 bytes with SHA-256 `cc0001ff2e542524c85fe971f9558e177414c210b204b32cd61dbecfed67df40`.

### Decision and completion snapshot

- Result: **completed and merged** as an opt-in, disabled-by-default diagnostic.
- Behavior: selector-off path unchanged; selector-on path intentionally changes scheduling and is not a normal-play profile.
- Proof boundary: screenshot is corrected premerge visual evidence; exact merged identity is text/log/shutdown evidence.
- Shutdown: supported IPC `STOP`, cache dump, exit `0` in both the accepted premerge path and exact merged confirmation.
- Performance interpretation: no FPS gain or playability claim.
- Repository: issue closed completed, PR merged/non-draft, topic pruned; upstream untouched.

Decision: **keep phase timing off during normal play and add behavior-neutral workload decomposition inside the current command buffer before attempting another optimization.**

## GPU timestamps narrow the current-buffer wait — issue #75 / PR #76 — 2026-08-21

### RR — Really Readable rundown

- **What happened — Proven:** an opt-in diagnostic placed GPU clock markers immediately before the precise-readback barrier and after its copy command. Three foreground tail windows produced 643–673 valid timestamp samples each and zero failures.
- **What it means:** the barrier-through-copy work occupied only **0.895%, 1.059%, and 0.948%** of the corresponding host-observed current-command-buffer wait. That small span is not the main explanation for the long wait.
- **Why:** a **GPU timestamp** records when the GPU reaches a point in its command stream. The host waits for the entire submitted command buffer, which can include commands recorded before the readback, and also pays CPU sleep/wake overhead. The timestamp only brackets the barrier and copy.
- **What the next test proves — Unknown:** behavior-neutral evidence must separate earlier recorded GPU work from host wait/wake time and account for the remaining ~99% before another optimization is selected.

### Merge, scope, and success condition

- [Issue #75](https://github.com/deucebucket/shadPS4/issues/75): closed completed; [completion record](https://github.com/deucebucket/shadPS4/issues/75#issuecomment-5377729407)
- [PR #76](https://github.com/deucebucket/shadPS4/pull/76): merged, non-draft, at [`6cb7425eb782fe5dec1f826e7c76e62be7600cc0`](https://github.com/deucebucket/shadPS4/commit/6cb7425eb782fe5dec1f826e7c76e62be7600cc0); [review record](https://github.com/deucebucket/shadPS4/pull/76#issuecomment-5377704028)
- Feature commit: `cb16d2544ca5f4a8f784dc213305ff7c3251def4`
- Result-document commit: `7ea1e57a`
- Feature binary: 374,430,544 bytes; SHA-256 `05feccfeae0cb515f37b0be4de535dceb54d60b23377e0a62d2d018d9f18dc78`
- Exact merged binary: 374,484,208 bytes; SHA-256 `36460ffa2fea8cfe9d74e5eb3979f201ed94bdc94bf0915efa2d57fe4de7d477`; embedded `deck-second-son v.0.18.0-101-g6cb7425e`
- Topic branch: pruned locally and remotely after merge

The success condition was intentionally diagnostic: obtain valid device-side timestamps around the precise-readback barrier and copy during correct foreground gameplay, preserve supported shutdown, and leave selector-off behavior unchanged. This was **not** an FPS acceptance test. With the selector off, the runtime creates no timestamp query pool and records no timestamp commands.

The feature passed a clean exact fork build, two summarizer tests, Python bytecode validation, `git diff --check`, and the repository's modified-C++ format check before runtime proof.

### How the measurement works

The **current-command-buffer wait** is host time spent waiting after the buffer containing the readback is submitted. The GPU timestamp span begins just before the readback's pre-copy barrier and ends after the copy command. Dividing that GPU span by the broader host wait answers one narrow question: how much of the host wait fits inside those timestamped GPU commands?

It does **not** time commands recorded earlier into the same command buffer, and it does not separate host thread sleep, wake, or scheduling delay. Therefore the measured ~0.9–1.1% is proven; the cause of the other ~99% remains unknown. Earlier recorded GPU work and host wait/wake overhead are next hypotheses, not established causes.

### Exact foreground visual proof

![Exact merged GPU-timestamp gameplay](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-gpu-timestamp-merged-game.png)

The 3,194,409-byte exact-merge capture, SHA-256 `c029fafb5f63dd35e8b0aeaf939a3be579d867aef1c105af067d5233ddaad67a`, shows Delsin, the lit fish cannery, foreground geometry, controller prompt, and objective.

![Exact merged GPU-timestamp gameplay with HUD](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-gpu-timestamp-merged-hud.png)

The 1,467,718-byte HUD capture, SHA-256 `9288eb9de959f8c275054609c9551b9d8011688beff76da931412ec059ec639b`, visibly reports 7 FPS. It proves the measurement ran with correct foreground rendering; it does not prove playable performance or a speedup.

The feature-commit screenshot replicate is also retained as an identity-separated proof pair: [clean game capture](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-gpu-timestamp-feature-game.png) and [HUD capture](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-gpu-timestamp-feature-hud.png).

### Foreground measurements

| Run | Identity | Requests / valid timestamps / failures | GPU barrier-through-copy | Current-buffer host wait | GPU span / host wait | Whole-run median FPS | Shutdown |
|---|---|---:|---:|---:|---:|---:|---|
| `20260821-224357-fork` | Feature `cb16d254` | 1,024 / 664 / 0 | 33.495 ms | 3,744.076 ms | **0.895%** | 8.59 | IPC `STOP`, cache dump, exit `0` |
| `20260821-224527-fork` | Feature screenshot replicate | 1,024 / 643 / 0 | 22.357 ms | 2,110.376 ms | **1.059%** | 7.51 | IPC `STOP`, cache dump, exit `0` |
| `20260821-225324-fork` | Exact merge `6cb7425e` | 1,024 / 673 / 0 | 34.587 ms | 3,649.430 ms | **0.948%** | 8.57 | IPC `STOP`, cache dump, exit `0` |

The primary run also measured 1,098.862 ms of prior-submission wait and 3,744.076 ms of current-command-buffer wait, or 22.243% and 75.786% of finish. Controller slot 0, 48 kHz stereo main output with guest 8-channel downmix, the mono pad speaker, cache dump, and clean exit were verified. The exact merged run independently repeated controller, audio, cache, and clean-exit proof.

The FPS values are whole-run context without a matched control. Startup and menu work can affect them, so no comparison or improvement claim is made.

### Published exact evidence

| Artifact | Size | SHA-256 |
|---|---:|---|
| [Complete issue #75 evidence summary](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-gpu-timestamp-summary.txt) | 4,406 bytes | `4002628408a677fe8e1ae15ba6439d3de1c17004641d6faf18da16d04e8aba43` |
| [Feature replicate clean game capture](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-gpu-timestamp-feature-game.png) | 3,196,567 bytes | `02c692d5cd47aa91123c0c3de3078e195e7b9bf161a66cc5e3c6c25939d7cc8d` |
| [Feature replicate HUD capture](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-gpu-timestamp-feature-hud.png) | 1,468,597 bytes | `326f229d5807661092830763719e7fd0b9ce3d8ff02ab93fcf59a73d1e7d9661` |
| [Feature replicate performance](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-gpu-timestamp-feature-performance.txt) | 1,064 bytes | `faa686aa0365a56c858176c9f1d30df6f4454b0b298f2444d6b3d530b4fd9234` |
| [Feature replicate system record](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-gpu-timestamp-feature-system.txt) | 5,575 bytes | `bd068e609f349c3015130d5785d542f65acddfe8df33777face96ee2006a44a6` |
| [Feature replicate compressed console](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-gpu-timestamp-feature-console.log.gz) | 25,592 bytes | `58c03d98f9a14b4a61c30f1a772764a3840d5f2d490bcf09f528d195214e3416` |
| [Primary performance](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-gpu-timestamp-primary-performance.txt) | 1,061 bytes | `3c5bca34392d304bd02ffb8ba27d43e8e59f0913a2806080506189c997165fdf` |
| [Primary system record](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-gpu-timestamp-primary-system.txt) | 5,575 bytes | `9fc274379d7548bf66c2972b4b844f8d80656aa7d41e05960843ee7de329d054` |
| [Primary compressed console](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-gpu-timestamp-primary-console.log.gz) | 15,230 bytes | `c1ff07863c1f5ea18753ea30e718478e07c4c231b7f018e5b0177025c4ce0ea5` |
| [Exact merged clean game capture](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-gpu-timestamp-merged-game.png) | 3,194,409 bytes | `c029fafb5f63dd35e8b0aeaf939a3be579d867aef1c105af067d5233ddaad67a` |
| [Exact merged HUD capture](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-gpu-timestamp-merged-hud.png) | 1,467,718 bytes | `9288eb9de959f8c275054609c9551b9d8011688beff76da931412ec059ec639b` |
| [Exact merged performance](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-gpu-timestamp-merged-performance.txt) | 1,062 bytes | `6d1cd238a17451e517aa115f318fcf0b5f01b5e4c22b9dd8c05db869d0aca06d` |
| [Exact merged system record](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-gpu-timestamp-merged-system.txt) | 5,553 bytes | `375379fe3b7017d7a08da0274e18d80bce7d310bada3fc502e8119604463c067` |
| [Exact merged compressed console](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-gpu-timestamp-merged-console.log.gz) | 18,747 bytes | `d0df4ee64beb892e1d79984389140379af05839cd011c39408f18f2face7a24e` |

The original uncompressed console logs remain identifiable too: primary 120,604 bytes / SHA-256 `1a8e138439b0008b1f1c261a68adac7a190a8e5435479eb6cec132768f2b857b`; feature replicate 223,973 bytes / `f9ee1241454f49884bb9e1ccb2f17ba3a8515fd5448dbbdf673cc87b4a93d55c`; exact merged 157,422 bytes / `5392ab770de25d047f27f4ce49486a125a892e9e3db0f630eacbc4f4011db793`.

### Decision

- Accept PR #76's **opt-in diagnostic infrastructure**.
- Make no FPS, playability, or whole-game performance claim; the exact merged HUD visibly shows 7 FPS.
- Keep timestamp collection disabled for normal play; selector-off creates no query pool and records no timestamp commands.
- Treat earlier recorded GPU work and host wait/wake as hypotheses for the remaining ~99%, not conclusions.
- Require the next gate to separate those components without changing normal scheduling.

Decision: **the barrier-and-copy commands are now bounded as a small part of the current-buffer wait; investigate the unmeasured remainder instead of optimizing that small span in isolation.**

## Command-envelope timestamps locate earlier GPU work — issue #77 / PR #78 — 2026-08-21

### RR — Really Readable rundown

- **What happened — Proven:** an opt-in diagnostic timestamped the full GPU command envelope containing each precise readback. The feature and exact-merge tails produced 677 and 672 valid samples, with zero query failures and zero slot exhaustions.
- **What it means:** the exact merged run spent 3,248.368 ms before the readback barrier/copy and only 34.593 ms in the copy span. Earlier recorded commands occupy about **98.9%** of the measured 3,285.313 ms GPU envelope.
- **Why:** a **command buffer** is a GPU work batch. The readback copy is near the end of this batch, so waiting for the batch also waits for everything recorded ahead of it.
- **What the next test proves — Unknown:** the 460.958 ms between the exact merged GPU envelope and the CPU-observed current-buffer wait must be separated into driver/timeline handling and host scheduling, sleep, or wake costs.

### Merge, method, and containment

- [Issue #77](https://github.com/deucebucket/shadPS4/issues/77): closed completed; [completion record](https://github.com/deucebucket/shadPS4/issues/77#issuecomment-5377868384)
- [PR #78](https://github.com/deucebucket/shadPS4/pull/78): merged, non-draft, at [`5768b748c4d1b3c160fe2a700a5578da8291a515`](https://github.com/deucebucket/shadPS4/commit/5768b748c4d1b3c160fe2a700a5578da8291a515); [review record](https://github.com/deucebucket/shadPS4/pull/78#pullrequestreview-4998923720)
- Feature commit: `5afbdf81`
- Result-document commit: `af9cae5f`
- Feature binary: 374,479,656 bytes; SHA-256 `9287b1f3d2b2bfc7a4666bc28107dad9e93b5875a1798664638996ab78dae48a`
- Exact merged binary: 374,533,320 bytes; SHA-256 `1942205f7d3e91a9b4296991580ebf29e20598c4b96f198b07d579446f5921c0`
- Topic branch: pruned locally and remotely after merge

The implementation uses a fixed pool of 64 slots with three GPU timestamp positions per slot. Each marked slot is tied to its exact timeline tick. A slot cannot be reset while that tick is in flight, and a readback-marked slot cannot be reused until the completed result is consumed. Query failures and slot exhaustion are explicit counters.

This is opt-in measurement infrastructure. With its selector off, there is no envelope query pool and no timestamp commands. Enabling it adds no extra submit or wait. The feature passed RelWithDebInfo build, two parser tests including legacy defaults, Python bytecode validation, diff check, and the modified-C++ format gate.

### Exact merged foreground proof

![Exact merged command-envelope gameplay](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-command-envelope-merged-game.png)

The 3,184,126-byte clean capture, SHA-256 `8679e31276f75525464aaefc5c148af0aa462444d9cb396e27847085b0d7fb1e`, shows Delsin, the lit fish cannery, foreground geometry, objective, and controller prompt.

![Exact merged command-envelope gameplay with HUD](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-command-envelope-merged-hud.png)

The 1,464,247-byte HUD capture, SHA-256 `90cc1a5b0d3b8b2941cb442f6b658834d696e7acf66185989428972de44ec9e2`, visibly reads 7 FPS. Correct rendering and reachability are proven; real-time playability and a speedup are not.

The feature-commit proof pair is retained separately: [clean game capture](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-command-envelope-feature-game.png) and [HUD capture](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-command-envelope-feature-hud.png).

### Exact foreground measurements

| Run | Identity | Valid / failures / exhaustions | GPU before readback | GPU copy | GPU envelope | CPU current-buffer wait | Envelope share | Copy share | Median FPS |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `20260821-231302-fork` | Feature `5afbdf81` | 677 / 0 / 0 | 2,118.567 ms | 23.927 ms | 2,145.069 ms | 2,569.242 ms | 83.490% | 0.931% | 7.51 |
| `20260821-232539-fork` | Exact merge `5768b748` | 672 / 0 / 0 | 3,248.368 ms | 34.593 ms | 3,285.313 ms | 3,746.271 ms | 87.696% | 0.923% | 8.57 |

Both accepted runs reached lit foreground gameplay, retained controller slot 0 and motion-sensor support, opened 48 kHz stereo output, dumped cache, and exited `0` through supported IPC `STOP`. The exact merged run explicitly recorded gyro and accelerometer availability.

The FPS figures are whole-run diagnostic context with no matched control. They do not establish an improvement. The exact merged HUD's visible 7 FPS remains far below playable performance.

### What the envelope proves—and what it does not

In the feature tail, pre-readback work was 98.765% of the measured GPU envelope. In the exact merged tail it was 98.875%. That reproduces the central result: GPU commands recorded before the readback copy dominate the measured envelope.

The envelope still did not cover the full CPU wait. The exact merged difference was 460.958 ms; the feature difference was 424.173 ms. **Inference:** driver/timeline processing and host scheduling, sleep, or wake behavior may contribute. **Unknown:** this experiment cannot divide that gap among those causes.

### Excluded IPC-handshake attempts

Three retained exact-merge wrapper runs stopped before game or diagnostic startup:

| Run | Exact console result | Wrapper exit | Classification |
|---|---|---:|---|
| `20260821-232120-fork` | `IPC: Failed to acquire run semaphore, closing process.` | 143 | Excluded pre-start handshake evidence |
| `20260821-232330-fork` | Same | 143 | Excluded pre-start handshake evidence |
| `20260821-232450-fork` | Same | 143 | Excluded pre-start handshake evidence |

Each retained console is 382 bytes with SHA-256 `1dcd05a1be55f10072eb192f60315bec0afc98abb78aac29dae671ce20ffacfa`; each four-byte exit record has SHA-256 `9d9b18720961e9b4689fd763b85e7b6f36160ccd3a8a1c9ddc5103bb0f66c396`. The completion comment summarized two earlier attempts; the retained local evidence contains the third matching `232450` directory as well, so all three are recorded here.

These are delayed-`RUN` wrapper-handshake misses, not emulator crashes, game failures, or diagnostic results. The accepted `20260821-232539-fork` run used a deterministic delayed command feed, reached gameplay, then used supported `STOP`, cache dump, and exit `0`.

### Published exact evidence

| Artifact | Size | SHA-256 |
|---|---:|---|
| [Complete issue #77 evidence summary](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-command-envelope-summary.txt) | 4,312 bytes | `84686291dfff4839149b6b15210ede8d636482bf31ba0052cda864da9e50d55e` |
| [Feature clean game capture](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-command-envelope-feature-game.png) | 3,194,969 bytes | `f034d0c2216226e7ca1cef568d15b1212422b91fccf64eebb6ea98243f75d529` |
| [Feature HUD capture](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-command-envelope-feature-hud.png) | 1,468,153 bytes | `5e0945639e309da78540abbb2c481f609733ab0df0413d1caaed87a5f86c23e5` |
| [Feature performance](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-command-envelope-feature-performance.txt) | 1,064 bytes | `6c67cd9de7db46b77f84a13409dc16fb6b79748b559a25a4b23aa30b2afecc26` |
| [Feature system record](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-command-envelope-feature-system.txt) | 5,579 bytes | `f21e79ca23e415a4903d9ccab38b196fd7a93f3d7e109f4e30e0585beb62e778` |
| [Feature compressed console](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-command-envelope-feature-console.log.gz) | 27,143 bytes | `14e095f587313650f1179ff4176a241af708f83c25042c21c82c1fa288b81d87` |
| [Exact merged clean game capture](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-command-envelope-merged-game.png) | 3,184,126 bytes | `8679e31276f75525464aaefc5c148af0aa462444d9cb396e27847085b0d7fb1e` |
| [Exact merged HUD capture](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-command-envelope-merged-hud.png) | 1,464,247 bytes | `90cc1a5b0d3b8b2941cb442f6b658834d696e7acf66185989428972de44ec9e2` |
| [Exact merged performance](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-command-envelope-merged-performance.txt) | 1,062 bytes | `b008c6fbe8a5ade15ce6cdf814c7f433c1d89e0e2d63e5322b3a530b9ba91f5e` |
| [Exact merged system record](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-command-envelope-merged-system.txt) | 5,553 bytes | `6fa855ff0577c50b807c0d248d558a644b96755fc5518c73cc963c3b81892d08` |
| [Exact merged compressed console](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260821-command-envelope-merged-console.log.gz) | 18,850 bytes | `915d8887d188484640e545f6078a078f1a9944fb0e253b2a7fdd3dc69765aa13` |

The uncompressed feature console is 238,373 bytes, SHA-256 `4cf59f3192fa994fb49e9caf44399d1e7fe7105716deff9e43c7f83ede3555d8`. The uncompressed exact merged console is 160,412 bytes, SHA-256 `23f0e27bfb15e74b62dc8c48f359cbaf64eb497872856788da55c11f8c6cfe5a`.

### Decision and completion snapshot

- Result: **completed and merged** as opt-in measurement infrastructure.
- Interpretation: earlier recorded GPU commands dominate the measured envelope; the copy is not the main cost in that envelope.
- Limit: no FPS, whole-game, or playability improvement is claimed.
- Normal state: phase diagnostic resolves to default `0`, its selector file is absent, and selector-off creates no envelope pool or timestamp commands.
- Completion state: GPU property `auto`, no emulator running, worktrees clean/synchronized, topic pruned locally and remotely.

Decision: **measure the remaining host-versus-GPU gap next; do not optimize the already-small copy span in isolation.**

## Bounded early submits corrected and selected — issues #79/#81, PRs #80/#82 — 2026-08-22

### RR — Really Readable rundown

- **What happened — Proven:** PR #80 introduced a bounded early-submit mechanism and produced valid diagnostic-enabled A/B evidence. Its initial claim that the normal Deck profile could select `budget256` was wrong because command-work tracking was initialized only when phase timing was enabled. PR #82 removed that hidden dependency.
- **What it means:** `budget256` is now genuinely active with phase timing `0`. Two corrected phase-off pairs improved settled median FPS by 16.676680% and 17.006888%, averaging 10.012475 FPS versus 8.569275 for controls.
- **Why:** an **early submit** hands the current Vulkan command buffer to the driver after a bounded number of guest draw/dispatch operations without waiting. The later precise readback therefore inherits less unsubmitted GPU work, while its finish, copy, writeback, and dirty tracking remain unchanged.
- **What the next test proves — Unknown:** broader moving-camera, traversal, combat, and longer-session coverage must establish whether the approximately 10 FPS stationary-scene result generalizes without correctness or pacing regressions.

### The PR #80 evidence and the corrected claim

- [Issue #79](https://github.com/deucebucket/shadPS4/issues/79): closed completed; [integration correction](https://github.com/deucebucket/shadPS4/issues/79#issuecomment-5378260563)
- [PR #80](https://github.com/deucebucket/shadPS4/pull/80): merged at [`6a8be7174c526824e37075c6edb39b1ac5daf3aa`](https://github.com/deucebucket/shadPS4/commit/6a8be7174c526824e37075c6edb39b1ac5daf3aa); [review record](https://github.com/deucebucket/shadPS4/pull/80#pullrequestreview-4999138773)
- Implementation commit: `6989496306be3b85d9706c56a9d25e27e85f0890`
- Result-document commit: `bd11bd97e05050d455b6d8af34f246fdfd99b692`
- Exact tested binary: 374,492,144 bytes; SHA-256 `8ac1d9b3e4def5627d86f5df953c69a7774f1815552e767d2b5005f56c651a1c`

PR #80 counts only successfully emitted guest draw/dispatch commands, resets the count with each new command buffer, and uses the existing submit-without-wait path. The selector is fail-closed: `0` or powers of two from `32` through `4096`; `0` preserves prior behavior. Early-submit attribution is consumed once by the next precise readback.

Its diagnostic-enabled six-run evidence remains valid. The primary two-pair final-600 averages improved median FPS by 8.500%, mean FPS by 8.198%, median frame time by 7.330%, and p95 frame time by 11.008%, while median CPU load rose 10.470%. A third reverse-order pair was excluded from the headline because its 6.062 FPS / 64% GPU-load control was an outlier.

**Correction:** those runs had phase timing and envelope diagnostics active, so command-work tracking existed. In the initial integration, a normal phase-off profile did not initialize that tracking; merely selecting `budget256` there could not activate the mechanism. Therefore PR #80's A/B measurements are retained, but its original normal-profile selection sentence is superseded by issue #81 / PR #82.

### PR #82 makes the budget independent

- [Issue #81](https://github.com/deucebucket/shadPS4/issues/81): closed completed; [exact merged proof](https://github.com/deucebucket/shadPS4/issues/81#issuecomment-5378260436)
- [PR #82](https://github.com/deucebucket/shadPS4/pull/82): merged at [`71cac5517b16a47225d6334ac12df1ea25aff36a`](https://github.com/deucebucket/shadPS4/commit/71cac5517b16a47225d6334ac12df1ea25aff36a); [review record](https://github.com/deucebucket/shadPS4/pull/82#issuecomment-5378234805)
- Corrective source commit: `b7bf3f5c706d872298d90f6f289f6dd85e5fc177`
- Result-document commit: `def69c30fdaf75e98d4c992b776f66273ef182ba`
- Exact feature binary: 374,495,832 bytes; SHA-256 `b900559a0a5ae8ccd5a5beede45fccf2f9a2cd0ff3a05e8f63e122f26fa18631`
- Exact merged binary: 374,553,592 bytes; SHA-256 `b4fe67aa2ae9996b2b9e5c2fb06a7a50c2ca56c2b56f525dcdac694552b2ab92`; embedded `v.0.18.0-110-g71cac551`

The four-file, 74-insertion/29-deletion correction initializes command accounting independently from timestamps, preserves zero-valued legacy defaults, consumes counters exactly once at the readback boundary, and leaves finish/copy/writeback/dirty tracking intact. Build, diff check, launcher syntax, and four Python tests passed.

### Phase-off C-A-A-C result

All four runs used exact feature binary `b7bf3f5c`, foreground Gamescope, phase split `0`, GPU envelope `0`, the same lit cannery scene, controller slot 0, 48 kHz stereo, cache dump, and exit `0`.

| Label | Run | Budget | Final-600 mean FPS | Median FPS | Median frame time | p95 frame time |
|---|---|---:|---:|---:|---:|---:|
| C1 | `20260822-002246-fork` | 0 | 9.023281 | 8.580635 | 116.541500 ms | 133.099300 ms |
| A1 | `20260822-002523-fork` | 256 | 10.420082 | 10.011600 | 99.883900 ms | 104.891550 ms |
| A2 | `20260822-002856-fork` | 256 | 10.432013 | 10.013350 | 99.866700 ms | 100.519250 ms |
| C2 | `20260822-003138-fork` | 0 | 8.728323 | 8.557915 | 116.851000 ms | 185.676000 ms |

Matched-pair median FPS changed by +16.676680% and +17.006888%. Across the two-run averages:

| Metric | Control | `budget256` | Change |
|---|---:|---:|---:|
| Mean FPS | 8.875802 | 10.426047 | **+17.465976%** |
| Median FPS | 8.569275 | 10.012475 | **+16.841565%** |
| Mean frame time | 118.103828 ms | 96.720273 ms | **−18.105726%** |
| Median frame time | 116.696250 ms | 99.875300 ms | **−14.414302%** |
| p95 frame time | 159.387650 ms | 102.705400 ms | **−35.562511%** |

Tail-eight candidate averages reduced precise-readback finish from 2,249.3305 to 549.810 ms (−75.556727%) and current-buffer wait from 2,174.6455 to 499.580 ms (−77.027060%). The controls recorded no early submits. Candidate accounting reconciled exactly:

- A1: 538,858 draws + 52,502 dispatches = 591,360 operations = 2,310 submits × 256.
- A2: 440,975 draws + 43,633 dispatches = 484,608 operations = 1,893 submits × 256.

This exact equality proves that the independent phase-off mechanism activated at the requested budget rather than merely reading a profile value.

### Four-run foreground screenshot proof

| Run | Screenshot | Size | SHA-256 |
|---|---|---:|---|
| C1 | [Control](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-independent-budget-c1.png) | 1,308,120 bytes | `9ce6d5559106a7174dc243b8c92ee04208e1b067d7d14fef54bce290972864e6` |
| A1 | [`budget256`](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-independent-budget-a1.png) | 1,326,172 bytes | `1f61e9b5ba8e92fd610c1d8ae964fc29d138579f826382698d9e964d451c0458` |
| A2 | [`budget256` repeat](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-independent-budget-a2.png) | 1,319,428 bytes | `913315ee07b7216c14979ccc49d44e65fd75f50d29fb32fdf552745d696fe64c` |
| C2 | [Control repeat](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-independent-budget-c2.png) | 1,309,892 bytes | `7ef7dc1ba0119fda6e19468820e93ed5acb0817e00a70ca8cfa64cf4003c299a` |

All four show Delsin, the correctly lit cannery, complete geometry, tutorial prompt, objective, and foreground HUD. The candidate captures visibly show 10 FPS; the controls show 8–9 FPS. They support the scene-aligned comparison but do not establish whole-game behavior.

### Exact merged normal-profile proof

![Exact merged `budget256`, phase-off foreground proof](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-independent-budget-merged-profile.png)

Run `20260822-004117-fork` used the exact merged binary and resolved budget `256` from `readback-work-budget.txt` while phase timing remained default `0`. Its final 600 samples measured 10.01605 median FPS and 99.8397 ms median frame time. Tail-eight accounting recorded 3,126 early submits and exactly 800,256 operations. Controller slot 0, 48 kHz stereo, cache dump, exit `0`, and GPU restoration from `high` to `auto` were verified.

The 1,318,934-byte screenshot, SHA-256 `2f351c4cf5ece98713f5d20dc8958dc8613d866e37d9b5a596a67f210234274f`, shows correct foreground rendering and a visible 10 FPS overlay. It is exact merged-source/profile proof, not 30 FPS or whole-game playability evidence.

### Published exact evidence

| Artifact | Size | SHA-256 |
|---|---:|---|
| [Historical PR #80 comparison—selection paragraph superseded](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-early-submit-pr80-comparison.txt) | 7,595 bytes | `b27ee217cd85b78869f7531593bacd122a3c7f31ee9bc2214446f44539428f1f` |
| [Corrected phase-off C-A-A-C comparison](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-independent-budget-comparison.txt) | 4,391 bytes | `7dbac519f7855db311f7236b0185c1cc51140a5a192f265f3d7469d4c6a34fb7` |
| [C1 control screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-independent-budget-c1.png) | 1,308,120 bytes | `9ce6d5559106a7174dc243b8c92ee04208e1b067d7d14fef54bce290972864e6` |
| [A1 `budget256` screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-independent-budget-a1.png) | 1,326,172 bytes | `1f61e9b5ba8e92fd610c1d8ae964fc29d138579f826382698d9e964d451c0458` |
| [A2 `budget256` screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-independent-budget-a2.png) | 1,319,428 bytes | `913315ee07b7216c14979ccc49d44e65fd75f50d29fb32fdf552745d696fe64c` |
| [C2 control screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-independent-budget-c2.png) | 1,309,892 bytes | `7ef7dc1ba0119fda6e19468820e93ed5acb0817e00a70ca8cfa64cf4003c299a` |
| [Exact merged normal-profile screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-independent-budget-merged-profile.png) | 1,318,934 bytes | `2f351c4cf5ece98713f5d20dc8958dc8613d866e37d9b5a596a67f210234274f` |
| [Exact merged performance summary](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-independent-budget-merged-performance.txt) | 1,065 bytes | `7ff01de3dff1d79364b514169b948570cabbf90c0c845268a09ca8fe0ef471d5` |
| [Exact merged system record](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-independent-budget-merged-system.txt) | 5,851 bytes | `f0d30d1aecba7bee2f0a55193a4f5a9751a74f7982af7cf52381109fc5563aff` |
| [Exact merged compressed console](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-independent-budget-merged-console.log.gz) | 35,588 bytes | `9004609f28822d8d6a10457032894a76b1bef25b262de951fe924f6695a444dc` |

The uncompressed exact merged console is 360,028 bytes, SHA-256 `d8522c80e56f65d424260f5810b4dc8f43ae73f9ad96adc262a7e14cec3d993d`.

### Decision and completion snapshot

- Preserve PR #80's diagnostic-on A/B as valid evidence; mark its initial normal-profile selection claim superseded.
- Accept PR #82's integration correction and select `budget256` with phase timing `0`.
- Keep the code/launcher default fail-closed and do not weaken the existing readback synchronization or writeback semantics.
- Interpret the result as a repeated stationary-scene improvement around 10 FPS—not 30 FPS, whole-game proof, or playable completion.
- Completion snapshot: issues #79/#81 closed completed; PRs #80/#82 merged; topics pruned; source worktrees clean/synchronized; stable profile `budget256` / phase `0`; GPU restored to `auto` after the accepted run.

Decision: **retain `budget256` for the current Deck profile and move to broader gameplay validation before making stronger performance claims.**

## Adjacent work-budget calibration keeps 256 — issue #83 — 2026-08-22

### RR — Really Readable rundown

- **What happened — Proven:** the exact merged build ran the same phase-off cannery scene with early-submit budgets 256, 128, and 512. All three rendered correctly, reconciled every submit to its exact budget, registered controller and audio, restored GPU state, and exited `0`.
- **What it means:** neither neighboring power-of-two value beat 256. Budget 128 changed settled median FPS by −0.068390%; budget 512 changed it by −0.079872%.
- **Why:** a smaller budget submits more often and a larger budget leaves more work queued. In this scene, moving either direction slightly reduced mean FPS and did not improve the median.
- **What the next test proves — Unknown:** retain 256 and test a different measured bottleneck or broader gameplay. Repeating losing adjacent values would not advance the current decision.

[Issue #83](https://github.com/deucebucket/shadPS4/issues/83) is closed not planned with [the exact result record](https://github.com/deucebucket/shadPS4/issues/83#issuecomment-5378297262). This was a profile calibration on merged source `71cac5517b16a47225d6334ac12df1ea25aff36a`, not a source change: no branch, commit, or PR was created. The exact 374,553,592-byte binary had SHA-256 `b4fe67aa2ae9996b2b9e5c2fb06a7a50c2ca56c2b56f525dcdac694552b2ab92`.

| Budget | Run | Final-600 mean FPS | Median FPS | Median frame time | Change from 256 mean / median FPS |
|---:|---|---:|---:|---:|---:|
| **256 selected** | `20260822-004117-fork` | 10.504047 | 10.016050 | 99.839700 ms | control |
| 128 | `20260822-004628-fork` | 10.386751 | 10.009200 | 99.907650 ms | −1.116677% / −0.068390% |
| 512 | `20260822-004920-fork` | 10.353676 | 10.008050 | 99.919800 ms | −1.431554% / −0.079872% |

The readback tails varied with request mix and do not override the scene-aligned FPS decision. Exact accounting still passed: the tail-eight work per submit was 256.0, 128.0, and 512.0 at the corresponding settings. All runs kept phase timing and command-envelope diagnostics off.

| Evidence | Size | SHA-256 |
|---|---:|---|
| [Exact calibration record](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-work-budget-calibration.txt) | 3,246 bytes | `57bda454179bdd42a65cf41c39456e3e45f0db30e1e91d47e7916ca2bf191a7e` |
| [Budget-128 foreground screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-work-budget-128.png) | 1,325,614 bytes | `800a949dc0f64e5adbe3615cfd9c3dab17e9f934704d5195a5fc8f3b1ed8e493` |
| [Budget-512 foreground screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-work-budget-512.png) | 1,323,492 bytes | `ffb939deae720f7ad6522583777917d68cd55f5e1127f051d3cd4c5ccd3d68ce` |

Both new screenshots show the same correctly lit cannery, Delsin, complete geometry, tutorial prompt, objective, and a visible 10 FPS overlay. They prove correctness and scene alignment, not playability.

Decision: **retain `budget256`; do not promote 128 or 512, and do not describe this negative calibration as another speedup.**

## Post-readback CPU profile finds an unattributed hot lock — issue #84 — 2026-08-22

### RR — Really Readable rundown

- **What happened — Proven:** with accepted `budget256` and diagnostics off, a bounded CPU profile split sampled user cycles mainly among `shadPS4:GpuComm` (30.80%), `Game:Main` (30.57%), and five job workers together (35.51%). `Common::SpinLock::lock` was the hottest named host symbol at 27.19%.
- **What it means:** a **spin lock** makes a thread repeatedly check a shared lock instead of sleeping. The profile proves that this common lock function is hot, but it does not prove which particular lock object or subsystem caused each sample.
- **Why:** the captured caller stacks do not reliably distinguish the few `SpinLock` users. Replacing every spin lock would therefore mix known hot contention with unproven lock sites and could recreate earlier pacing regressions.
- **What the next test proves — Unknown:** off-by-default per-lock-class attribution must separate page tracking, region tracking, slab allocation, and sleep-queue ownership before any bounded-wait experiment.

[Issue #84](https://github.com/deucebucket/shadPS4/issues/84) is closed completed with no source change, branch, or PR. The [first result comment](https://github.com/deucebucket/shadPS4/issues/84#issuecomment-5378332945) transcribed the compact report hash incorrectly; the immediate [correction](https://github.com/deucebucket/shadPS4/issues/84#issuecomment-5378333938) gives the verified 4,735-byte report hash used below. The measurements and verdict did not change.

### Exact run and foreground proof

- Accepted source: `71cac5517b16a47225d6334ac12df1ea25aff36a`
- Binary: 374,553,592 bytes; SHA-256 `b4fe67aa2ae9996b2b9e5c2fb06a7a50c2ca56c2b56f525dcdac694552b2ab92`
- Run: `20260822-005534-fork`
- Profile: work budget `256`; phase timing `0`; command envelope `0`
- Correctness: correctly lit foreground cannery, Delsin and complete geometry visible, controller slot 0, 48 kHz stereo, cache dump, exit `0`

![Post-readback profile foreground proof](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-post-readback-profile.png)

The 1,305,989-byte screenshot has SHA-256 `8c5f465ba6fdc2de586dddd9afea556fc3e0e718721347b0edcef311a18a2a1e`. Its overlay shows the correct scene around 10 FPS. It proves reachability and visual correctness, not a profiler-induced speedup.

The final 600 MangoHud samples were taken after the bounded profiler ended:

| Metric | Result |
|---|---:|
| Mean FPS | 10.195402 |
| Median FPS | 10.003150 |
| Median frame time | 99.968650 ms |
| p95 frame time | 105.876850 ms |

The final eight readback intervals recorded 771.557 ms of `Finish`, or 7.318% of 10,543.657 ms wall time. Exact work accounting remained valid: 677,691 draws plus 65,989 dispatches equals 743,680 operations, exactly 2,905 early submits × 256. This is a post-profile correctness snapshot, not a controlled performance A/B.

### Bounded CPU evidence

`perf stat` counts processor events over a time window. Over 20.0059 seconds it measured:

- 60,948.56 ms task-clock, averaging about 3.0467 CPU cores;
- 160,394,107,791 cycles and 99,048,018,487 instructions, or 0.6175 **IPC**—instructions completed per CPU cycle;
- 370,499 page faults, about 18,520 per second.

The permitted event scope was user space only, so reported context-switch and migration zeroes are unusable and are not evidence that scheduling events did not occur.

A separate 15-second sampled-cycle profile captured 4,889 samples with zero loss:

| Sample group | Share of sampled user cycles |
|---|---:|
| `shadPS4:GpuComm` | 30.80% |
| `Game:Main` | 30.57% |
| Job workers 1–5 combined | 35.51% |
| `Common::SpinLock::lock` symbol | 27.19% |
| Anonymous translated guest block | 22.66% |

The thread and symbol rows answer different questions and must not be added together. The thread split says where samples ran; the symbol split says which code was sampled. Caller stacks still do not identify the hot lock class.

### Published evidence

| Artifact | Size | SHA-256 |
|---|---:|---|
| [Compact issue #84 report](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-post-readback-profile.txt) | 4,735 bytes | `639fd9adfa72b28fe19e45e98feca2c97b2615874c068aab35a64e3427964ecb` |
| [20-second `perf stat`](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-post-readback-perf-stat.txt) | 896 bytes | `50eb65b84fd44801685d42596db9e012cd337dbc48fdb59f72c78624fd6f36c2` |
| [Foreground screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-post-readback-profile.png) | 1,305,989 bytes | `8c5f465ba6fdc2de586dddd9afea556fc3e0e718721347b0edcef311a18a2a1e` |

The 75,572,180-byte raw sampled profile remains local and is not published. Only its aggregate, auditable findings are included in the compact report.

Decision: **complete the diagnostic without changing runtime behavior. Attribute the owning lock class before testing a bounded wait; do not globally replace spin locks and do not claim an FPS gain.**

Completion snapshot: both source worktrees were clean at accepted merge `71cac551`; no emulator was running.

## Spin-lock attribution isolates the sleep queue — issue #85 / PR #86 — 2026-08-22

### RR — Really Readable rundown

- **What happened — Proven:** an off-by-default diagnostic counted lock activity by class. In the enabled run, the sleep queue recorded 304,531 acquisitions, 70,455 contended acquisitions, and 3,074,155,468 pause iterations. The slab allocator recorded 100,030 acquisitions with zero contention; every other tagged `SpinLock` class was zero.
- **What it means:** the previous shared-symbol hotspot can now be narrowed to the sleep queue in this workload. A global `SpinLock` replacement is no longer a reasonable next experiment.
- **Why:** **class attribution** tags each known lock owner before aggregating counts. It separates a common lock function into subsystems without changing lock behavior or logging every acquisition.
- **What the next test proves — Unknown:** a sleep-queue-only bounded-wait candidate must reduce spinning and match or improve foreground FPS/frame time. These counters do not prove which wait policy will work.

[Issue #85](https://github.com/deucebucket/shadPS4/issues/85) is closed completed with an [exact foreground acceptance record](https://github.com/deucebucket/shadPS4/issues/85#issuecomment-5378432678). [PR #86](https://github.com/deucebucket/shadPS4/pull/86) merged at [`a10baafbc01516734150e38d4e71aa07bc07cdd0`](https://github.com/deucebucket/shadPS4/commit/a10baafbc01516734150e38d4e71aa07bc07cdd0), followed by the [exact merged-rebuild record](https://github.com/deucebucket/shadPS4/issues/85#issuecomment-5378442462).

- Feature commit: `808a91f69b9c90e4783da7cd31f680dd512a1f55`
- Result-document commit: `d9d35fce7d21240ab596c10bf6d9b0c1a0652f22`
- Exact tested feature binary: 374,542,888 bytes; SHA-256 `052744cdf64bd5e1e04a26e93360d1ed417e0bbc8dc0dfab6dfefc19f47bf8c4`
- Exact merged rebuild: 374,600,648 bytes; SHA-256 `300c9bdb002c3ae90209c9d36aa4767d529947ac87507be7fedd7d8ddace40cc`

The exact merged rebuild passed after merge, but it did not receive a separate foreground run. The accepted foreground A/B used clean exact feature identity `v.0.18.0-111-g808a91f6`, whose behavior matches the merged feature source.

### Excluded discovery smoke

Run `20260822-011232-fork` used a pre-commit binary with a dirty source identity. It was stopped and excluded from every correctness, counter, and performance result. The exact committed feature branch was rebuilt before the accepted pair.

### Accepted selector-off/on pair

Both accepted runs used the same exact feature binary, foreground Gamescope, the correctly lit cannery scene, controller slot 0, 48 kHz stereo, phase timing `0`, command envelope `0`, `budget256`, cache dump, GPU restoration, and exit `0`.

| Setting | Run | Class records | Final-600 mean FPS | Median FPS | Median frame time |
|---|---|---:|---:|---:|---:|
| Statistics off | `20260822-011524-fork` | 0 | 10.342300 | 10.007750 | 99.923000 ms |
| Statistics on | `20260822-011758-fork` | 98 | 10.272506 | 10.005800 | 99.942250 ms |

Enabled relative to disabled changed mean FPS by −0.674840%, median FPS by −0.019485%, and median frame time by +0.019265%. The settled medians are effectively unchanged. This validates a low-impact diagnostic, not a speedup.

| Tagged class | Acquisitions | Contended | Contention rate | Pause iterations | Maximum pause count |
|---|---:|---:|---:|---:|---:|
| Sleep queue | 304,531 | 70,455 | **23.135576%** | 3,074,155,468 | 950,536 |
| Slab allocator | 100,030 | 0 | 0% | 0 | 0 |
| Generic | 0 | 0 | — | 0 | 0 |
| Page manager | 0 | 0 | — | 0 | 0 |
| Region manager | 0 | 0 | — | 0 | 0 |

The zero page/region rows do not mean those subsystems never synchronize. On this platform build they use the adaptive-mutex path rather than `Common::SpinLock`, so they are outside this counter family.

### Foreground screenshot proof

| Run | Screenshot | Size | SHA-256 |
|---|---|---:|---|
| Statistics off | [Control foreground](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-spinlock-class-off.png) | 1,317,827 bytes | `87a2803cabf3fa8b83c60ab01026139ed01d2984e7b0c631bf7b96e5f578852c` |
| Statistics on | [Diagnostic foreground](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-spinlock-class-on.png) | 1,324,609 bytes | `af69f17e5f2002e298b60e17bdf5577a22c522242a4b7d2c4431c7bc61afbd20` |

Both show Delsin, complete lit cannery geometry, tutorial text, objective, shadows, and a visible 10 FPS overlay. They prove equivalent scene reachability and rendering, not playability or an FPS improvement.

### Published evidence

| Artifact | Size | SHA-256 |
|---|---:|---|
| [Exact comparison and attribution report](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-spinlock-class-attribution.txt) | 4,534 bytes | `1450f8bdab1130b0701c0f4e51379c50760a459825969b556a2c533fac6b2b16` |
| [Off screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-spinlock-class-off.png) | 1,317,827 bytes | `87a2803cabf3fa8b83c60ab01026139ed01d2984e7b0c631bf7b96e5f578852c` |
| [On screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-spinlock-class-on.png) | 1,324,609 bytes | `af69f17e5f2002e298b60e17bdf5577a22c522242a4b7d2c4431c7bc61afbd20` |
| [Off performance summary](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-spinlock-class-off-performance.txt) | 1,066 bytes | `c0f921fc7cde70998d050a20186057ecf2bf4b3036d44df763820332b884cce6` |
| [On performance summary](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-spinlock-class-on-performance.txt) | 1,066 bytes | `d34e01171bcdd638bd8cc6d0c1f9460433392bceee6003d75a6e9ee1d6d36d74` |
| [Off system record](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-spinlock-class-off-system.txt) | 5,914 bytes | `8288d69c332cdcb5098a180d08e4ee5003f5ea114750d3ba566978b0b3431de0` |
| [On system record](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-spinlock-class-on-system.txt) | 5,918 bytes | `d42a15ba74ef13ced2be0b84f15d24704261faafb112b4fe63a7547df600e654` |
| [Off compressed console](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-spinlock-class-off-console.log.gz) | 30,867 bytes | `71305e1077954e3c9100dc832422639a86cb956c6a3178d7d606a187eced73a5` |
| [On compressed console](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-spinlock-class-on-console.log.gz) | 33,917 bytes | `d15a889b9f4e38695b399f916e21d8c8bfdc133127046d657123e1adb0d4ebd6` |

Decision: **merge and retain the off-by-default attribution diagnostic, keep its stable profile at `0`, and move any wait-policy experiment to the sleep queue only. No performance gain is claimed.**

Completion snapshot: issue #85 closed completed; PR #86 merged; topic pruned locally and remotely; both source worktrees clean at `a10baafb`; statistics default `0`; no emulator running.

## Sleep-queue bounded yield cuts spin work, not frame time — issue #87 / PR #88 — 2026-08-22

### RR — Really Readable rundown

- **What happened — Proven:** threshold 4096 yielded the host thread after every 4,096 failed sleep-queue lock attempts. In the clean comparisons, measured spin iterations fell 83.369274% and 87.516255%, and median CPU load fell 7.874510% and 8.580781%.
- **What it means:** the narrow mechanism works as designed and wastes less CPU time, but it did not make the stationary scene meaningfully faster. Median FPS changed only +0.066990% and +0.053432%.
- **Why:** **yielding** gives another host thread a turn after bounded failed lock polling. That can reduce busy waiting, but saved CPU activity is only useful to the player if it improves frame completion or power use; neither was shown here.
- **What the next test proves — Unknown:** a separate multi-scene A/B must demonstrate a repeatable FPS, playability, or battery benefit before a nonzero threshold is promoted.

[Issue #87](https://github.com/deucebucket/shadPS4/issues/87) is closed completed with an [RR result record](https://github.com/deucebucket/shadPS4/issues/87#issuecomment-5378995102). [PR #88](https://github.com/deucebucket/shadPS4/pull/88) passed [self-review](https://github.com/deucebucket/shadPS4/pull/88#pullrequestreview-4999484999) and merged at [`4bea1e30498a8cdca1a63959f36ccc4d0eec9a4b`](https://github.com/deucebucket/shadPS4/commit/4bea1e30498a8cdca1a63959f36ccc4d0eec9a4b).

- Source/topic commit: `74754262192567d013154a19bfc1c46d7c379350`
- Exact tested feature binary: 374,562,648 bytes; SHA-256 `3c492639d68f892ee7f921dad5a3715f553fd308aa4d26ba82e5e75d6854013b`; embedded `v.0.18.0-114-g74754262`
- Exact merged stable binary: 374,620,432 bytes; SHA-256 `6d926c3354bb997c65a4e9e95c1e539f091585984b7a3ecba5571967ea26a9f9`; embedded `v.0.18.0-115-g4bea1e30`
- Postmerge diagnostic rebuild: 374,562,648 bytes; SHA-256 `804e7ccdbf9cbf3137ee3f102e803c6949c009edb0dc606ef2a8b76f5853fc3f`; no separate foreground run

The selector accepts a bounded threshold for the sleep queue only. Threshold `0` enters the existing lock path. Yielding occurs only after a failed acquire, never while the thread owns the lock; lock acquire/release semantics remain unchanged.

### Excluded launch and identity repair

Run `20260822-015114-fork` is excluded. The agent-launched attempt left Steam/the library in front, so its black/library screenshots are not foreground gameplay proof and are not published. Exact source/build identity was repaired before the four valid runs.

### Four valid foreground runs

All four used exact tested feature binary `74754262` in Steam/Gamescope and reached correctly rendered cannery gameplay with controller slot 0, the 48 kHz guest 8-channel stream forced to stereo, cache closure, and exit `0`.

| Label | Run | Threshold | Samples | Final-600 mean FPS | Median FPS | Median frame time | p95 frame time | Median CPU | Tail-eight average spins | Average yields |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| C1 | `20260822-020209-fork` | 0 | 1,494 | 14.083868 | 8.666090 | 115.392000 ms | 135.875000 ms | 70.066500% | 62,478,891.125 | 0 |
| A1 | `20260822-020520-fork` | 4,096 | 1,778 | 10.081976 | 10.000700 | 99.992750 ms | 116.301000 ms | 43.736300% | 5,750,472.750 | 1,272.125 |
| C2 | `20260822-020919-fork` | 0 | 1,792 | 9.821149 | 9.994005 | 100.060000 ms | 116.607000 ms | 47.474700% | 34,577,400.375 | 0 |
| A2 | `20260822-021430-fork` | 4,096 | 1,867 | 9.963577 | 9.999345 | 100.007000 ms | 116.547000 ms | 43.401000% | 4,316,554.500 | 951.000 |

C1 is valid and retained, but its 8.666090 median FPS and 70.066500% median CPU load make it an outlier relative to C2. It is not used to claim speed.

| Clean comparison | Median FPS | Median frame time | Median CPU load | Spin iterations |
|---|---:|---:|---:|---:|
| A1 versus C2 | +0.066990% | −0.067210% | −7.874510% | −83.369274% |
| A2 versus C2 | +0.053432% | −0.052968% | −8.580781% | −87.516255% |

A2 versus C2 changed median CPU power by only −0.630781%. That is not enough to claim a battery-life improvement. The result is lower measured spin work and CPU load with no measured FPS regression—not a speed, playability, or power win.

### Exact merged stable foreground smoke

![Exact merged stable foreground gameplay](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-sleepq-yield-merged.png)

Run `20260822-022635-fork` used the exact merged stable binary with spin-lock statistics and yield threshold both missing/default `0`. It reached correct foreground gameplay, registered controller/audio, and exited `0`. Its 721 MangoHud samples measured 10.01 median FPS and 99.86 ms median frame time. This is exact merged correctness proof, not a performance comparison.

### Selected comparison screenshots

| Run | Screenshot | Size | SHA-256 |
|---|---|---:|---|
| C2 | [Threshold-0 control](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-sleepq-yield-c2.png) | 2,134,884 bytes | `929122fb8f93e5ba3a913287153951601d17a046206e9dbf50683607e5231cac` |
| A2 | [Threshold-4096 candidate](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-sleepq-yield-a2.png) | 2,130,743 bytes | `7df5cf0437a594796914b6b866f3ca76cb2fb981c08f398b46cb59e87c12480f` |
| Merged stable | [Threshold-0 smoke](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-sleepq-yield-merged.png) | 2,136,774 bytes | `fd6fad468ab6df71565c9f219e54a74ece72993a5701ad44c8b7fe14fbe4a36c` |

All three inspected screenshots show Delsin, the correctly lit cannery, complete geometry, tutorial prompt, objective, and a visible 10 FPS overlay. They prove scene reachability and rendering, not an FPS gain.

### Published evidence

| Artifact | Size | SHA-256 |
|---|---:|---|
| [Compact four-run comparison](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-sleepq-yield-comparison.txt) | 3,864 bytes | `d47d3476ca6f67afe1b5958cef40917d61d50358ef15e73a5b7465f01841333d` |
| [C2 screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-sleepq-yield-c2.png) | 2,134,884 bytes | `929122fb8f93e5ba3a913287153951601d17a046206e9dbf50683607e5231cac` |
| [A2 screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-sleepq-yield-a2.png) | 2,130,743 bytes | `7df5cf0437a594796914b6b866f3ca76cb2fb981c08f398b46cb59e87c12480f` |
| [Merged stable screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-sleepq-yield-merged.png) | 2,136,774 bytes | `fd6fad468ab6df71565c9f219e54a74ece72993a5701ad44c8b7fe14fbe4a36c` |
| [C2 performance summary](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-sleepq-yield-c2-performance.txt) | 1,066 bytes | `3125d253432fd00d0d83665671ebb4a5f14bd9a32ef75bab4c847798e7128b06` |
| [A2 performance summary](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-sleepq-yield-a2-performance.txt) | 1,066 bytes | `70dcb590b25f86463190163fd766d6511bff43881ef2f51df63e0a27c9f1c1a7` |
| [Merged performance summary](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-sleepq-yield-merged-performance.txt) | 1,063 bytes | `4a5210b4a09a985e47d8dd38ce17c725d2ab15e9de09af75da0eb2067c658cb9` |
| [C2 system record](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-sleepq-yield-c2-system.txt) | 6,123 bytes | `cc023e4a3a7275efaf672da4d9fda930526b5325a573ca4546c05e64bc15e7f1` |
| [A2 system record](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-sleepq-yield-a2-system.txt) | 6,126 bytes | `bc764386795b15eff641c68328fce2af61b82b935dee95985b66ee1c5eb90756` |
| [Merged system record](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-sleepq-yield-merged-system.txt) | 5,964 bytes | `7e9429997255eb738990246fd2d0ad8b796488cadbdbaf0a40b980db87864e0f` |
| [C2 compressed console](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-sleepq-yield-c2-console.log.gz) | 39,825 bytes | `48db8a07b2fb43c1bbb8c45aa0a1296e7fb7c26170d01f82e2a389b01a801995` |
| [A2 compressed console](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-sleepq-yield-a2-console.log.gz) | 45,784 bytes | `379ad48bd115e89e8b0962107cf2a0746562ff487fe6a7a65ab5d2ea6bb3d429` |
| [Merged compressed console](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260822-sleepq-yield-merged-console.log.gz) | 20,316 bytes | `283f4fd679642f97758adf32232d5f2610d98b70d4bdf5c632ad61faec5d0010` |

Decision: **merge the off-by-default selector/counter mechanism, keep the stable threshold at missing/default `0`, and make no FPS, playability, or battery claim.**

Completion snapshot: issue #87 closed completed; PR #88 merged; remote topic pruned; stable source worktree and diagnostic build worktree clean at `4bea1e30`; statistics and threshold default `0`; no emulator running.

## Empty optimization flags invalidated three source verdicts — issue #95 / PR #96 — 2026-08-23, 3:20 AM CDT

- Audience: the Deck owner and anyone reviewing the fork's performance evidence
- Scope: the reusable Deck build cache, issues #89/#91/#93, PRs #90/#92/#94, and the fail-closed repair in issue #95 / PR #96
- Success condition: the normal build command repairs the existing cache, refuses bad flags before compiling, and the exact rebuilt binary reaches correct foreground gameplay with controller, audio, screenshots, recovered pacing, and a supported clean exit

### RR — Really Readable rundown

- **What happened — Proven:** the three recent candidates that ran near 2 FPS were compiled with empty C and C++ `RelWithDebInfo` flag entries. Their source-regression conclusions were invalid. Correction comments now live on all six affected issue/PR records, and PR #94 was closed without merge.
- **What it means:** the source changes were not proved slow. The compiler had effectively been asked to build a large debug-style executable without the expected `-O2` optimization. This is like comparing two cars after accidentally leaving one in first gear: the slow result is real, but it does not tell us which engine is better.
- **Why it matters:** performance work becomes misleading if two binaries carrying the same build-type label were compiled differently. PR #96 now writes the exact expected flags, reads them back from CMake's generated cache, and stops before compilation if either value is missing or changed.
- **What happens next — Unknown:** this repairs build trust, not Second Son's remaining runtime bottleneck. The corrected stationary cannery run settles near 10 FPS, so broader real-time playability remains unsolved and shad performance work stays parked after this record is merged and cleaned up.

### Current state

| Class | Claim | Evidence |
|---|---|---|
| **Proven** | All three ~2 FPS candidates had empty C and C++ `RelWithDebInfo` cache values. | Retained cache audit and correction comments on [#89](https://github.com/deucebucket/shadPS4/issues/89#issuecomment-5384868962), [#90](https://github.com/deucebucket/shadPS4/pull/90#issuecomment-5384868897), [#91](https://github.com/deucebucket/shadPS4/issues/91#issuecomment-5384869118), [#92](https://github.com/deucebucket/shadPS4/pull/92#issuecomment-5384869036), [#93](https://github.com/deucebucket/shadPS4/issues/93#issuecomment-5384869247), and [#94](https://github.com/deucebucket/shadPS4/pull/94#issuecomment-5384869201) |
| **Proven** | The normal Deck command repaired the contaminated cache and produced an optimized-with-debug-symbols binary. | Both generated cache entries are exactly `-O2 -g -DNDEBUG`; tested binary is 373,149,056 bytes with SHA-256 `60ebcb95…` |
| **Proven** | The exact rebuilt source reached correct foreground gameplay with controller and stereo audio, then repeated with exit 0. | Runs `20260823-031044-fork` and `20260823-031543-fork`; screenshots and logs below |
| **Inference** | Restored compiler optimization is the leading explanation for the return to the expected performance class. | The optimized build has the expected flag/cache/binary shape, but the measured binaries use different source revisions, so this is not a flag-only A/B. |
| **Unknown** | Whether any source boundary in #89–#94 improves or regresses Deck performance when built correctly. | Those source comparisons must be rebuilt and retested under the new guard if ever resumed. |

### Permanent repair

[Issue #95](https://github.com/deucebucket/shadPS4/issues/95) is closed completed. Reviewed [PR #96](https://github.com/deucebucket/shadPS4/pull/96) merged at [`3f2ae03d553cbda2336d9e720fdda5fc19c9c31f`](https://github.com/deucebucket/shadPS4/commit/3f2ae03d553cbda2336d9e720fdda5fc19c9c31f) and changes the normal Deck build path as follows:

1. CMake is configured explicitly with `CMAKE_C_FLAGS_RELWITHDEBINFO=-O2 -g -DNDEBUG` and `CMAKE_CXX_FLAGS_RELWITHDEBINFO=-O2 -g -DNDEBUG`.
2. `verify_deck_cmake_cache.sh` reads the generated `CMakeCache.txt` and requires both exact entries.
3. Compilation starts only after validation passes. Missing, empty, or drifted values fail closed.
4. Four permanent regression tests cover the exact pass, empty C, empty C++, and `-O0` drift cases; the dedicated Deck-tools CI job passes.

The PR-specific format check passes. Linux, macOS, and Windows C++ test jobs pass on the tested head. The repository-wide REUSE audit still reports older pre-existing Deck files, while existing GCC `constexpr` and macOS mixed-integer build failures remain outside this five-file build-integrity change.

### Exact build identity

- Exact foreground-tested source: `838714e7dd368096903bd80a24f29968ac0733f3`
- Source branch: `build/relwithdebinfo-flags`
- Tested binary size: 373,149,056 bytes
- Tested binary SHA-256: `60ebcb9528e8208f36522ac47d847adcf1206a761d6812f9eca97b4e779fb37b`
- Embedded revision: `v.0.18.0-117-g838714e7`, with no dirty suffix
- Binary form: ELF PIE with debug information, not stripped
- Preserved main runtime binary: 374,620,432 bytes, SHA-256 `6d926c3354bb997c65a4e9e95c1e539f091585984b7a3ecba5571967ea26a9f9`
- Main Steam shortcut identity remained unchanged: AppID `4064678006`, launch ID `17457659104574046208`

### Foreground proof

![Optimized build with visible 10 FPS overlay](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260823-relwithdebinfo-hud.png)

![Clean optimized foreground frame](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260823-relwithdebinfo-clean.png)

Both images show Delsin in the correctly lit fish cannery with complete geometry, shadows, tutorial text, objective, and controller prompt. The HUD frame visibly reports 10 FPS / 100.8 ms. These images prove rendering and scene reachability; they do not prove real-time playability.

Run `20260823-031044-fork` registered the controller in slot 0, initialized its motion sensors, and opened the main 48,000 Hz, two-channel host output for the eight-channel guest stream. Its final 600 samples are the clean settled measurement used below.

| Final-600 metric | Malformed unoptimized candidate | Corrected optimized build |
|---|---:|---:|
| Mean FPS | 7.483108 | **9.985241** |
| Median FPS | 1.999160 | **9.999790** |
| 1% FPS | 1.765290 | **8.424098** |
| Mean frame time | 458.119935 ms | **100.747436 ms** |
| Median frame time | 500.209000 ms | **100.002500 ms** |
| p95 frame time | 517.372600 ms | **116.603050 ms** |
| Mean CPU load | 39.161218% | 47.850298% |
| Mean GPU load | 8.718333% | 43.418333% |

The malformed measurement used source `e72e2894cbb05895f00a21fb17ca357875056860`; the corrected measurement used source `838714e7dd368096903bd80a24f29968ac0733f3`. The table therefore proves that the old unoptimized result cannot support a source verdict and that the guarded build returns to the expected performance class. It does **not** isolate a flag-only percentage improvement.

The first run ended with status 133 because an X11 window-destroy command removed the Vulkan surface; the log then reported `ErrorSurfaceLostKHR`. That is a **teardown-method negative result**, not evidence of a spontaneous game or emulator crash.

Run `20260823-031543-fork` repeated correct rendering, controller, and 48 kHz stereo proof. It used shadPS4's configured `Ctrl+Shift+End` quit hotkey, confirmed the dialog with Enter, dumped the cache, and exited **0**. Both runs verified restoration of the temporary GPU performance level from `high` to `auto`; no emulator process remained at the completion snapshot.

### Published evidence

| Artifact | Size | SHA-256 |
|---|---:|---|
| [HUD screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260823-relwithdebinfo-hud.png) | 1,520,102 bytes | `31da8574bcb5cfdd9874cecf7c3fef03f423d9ae97042fb37daf4b37f2c764ea` |
| [Clean screenshot](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260823-relwithdebinfo-clean.png) | 3,299,634 bytes | `f3da2ca027c8dd7b0b79770d6a31e359fc4d92309996e91fe50fd5ecfee11854` |
| [Exact comparison](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260823-relwithdebinfo-comparison.txt) | 2,082 bytes | `6784e7434bd675ef6c9e7d13f228f12e3023aae91c492cbc0a3efb07ff9a07cb` |
| [Long-run performance summary](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260823-relwithdebinfo-long-performance.txt) | 1,070 bytes | `abfc177b6bb2647c3a5cf2613277803cef44da8d0e4612d31de1d5daf92aa619` |
| [Long-run system record](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260823-relwithdebinfo-long-system.txt) | 5,933 bytes | `3645b0bcff379c87bc065ceb8d72469756161a546ee65076d8f275c9130039fe` |
| [Long-run compressed console](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260823-relwithdebinfo-long-console.log.gz) | 37,628 bytes | `10aa3119871c4646c0cc04df9a29b5921a85567c5776f563260c63987b36b31f` |
| [Exit-0 performance summary](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260823-relwithdebinfo-exit0-performance.txt) | 1,067 bytes | `85875ea1c6ee1726e258be17946757f930ad97ea323e7557744fc19c20e510af` |
| [Exit-0 system record](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260823-relwithdebinfo-exit0-system.txt) | 5,933 bytes | `8b5348423e8114a61de369314f4a4aff1364c7c50fa19457faeca95286954fe0` |
| [Exit-0 compressed console](https://raw.githubusercontent.com/wiki/deucebucket/shadPS4/assets/second-son-20260823-relwithdebinfo-exit0-console.log.gz) | 19,483 bytes | `07c7fe90a663c7bd10aec2e13a83da9e9bca2a6cece1282c6d91f1ce13fc1ef6` |

Decision: **retain the fail-closed build guard, keep the historical source-verdict corrections, and park shad performance work.** PR #96 is merged, issue #95 is closed completed, and the topic is pruned. This is a build-integrity repair, not a new emulator optimization. The tested scene remains around 10 FPS and below real time.

Completion snapshot — 2026-08-23, 3:35 AM CDT: main source is clean/synchronized at merge `3f2ae03d`; the preserved main runtime binary remains SHA-256 `6d926c33…`; the diagnostic binary is restored to SHA-256 `804e7ccd…`; GPU policy is restored to `auto`; no emulator process remains; upstream push remains disabled.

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

### 2026-08-21 — runtime detection, source sync, performance A/B, and contention diagnostics

- [PR #18](https://github.com/deucebucket/shadPS4/pull/18) merged reusable Steam Deck and Gamescope detection. Deck-only scheduling policy is now gated on actual host detection, and every run records its detection source.
- [Issue #17](https://github.com/deucebucket/shadPS4/issues/17) closed with the runtime detector merge.
- The async hot-writeback prototype produced a **71.1% mean-FPS regression** in foreground Gamescope. It was disabled, not promoted, and documented above.
- [PR #16](https://github.com/deucebucket/shadPS4/pull/16) merged the clean GPU source delta into the fork's main source line.
- [PR #20](https://github.com/deucebucket/shadPS4/pull/20) completed the current fork-main source sync.
- [PR #23](https://github.com/deucebucket/shadPS4/pull/23) merged the reviewed source into `deck-second-son` while preserving multi-buffer Precise-readback behavior; issue #22 closed.
- [PR #24](https://github.com/deucebucket/shadPS4/pull/24) merged readback instrumentation, passed its parser/build gates, and reached correct foreground gameplay; issue #21 closed.
- Readback-window A/B kept 512 KiB after 4, 64, and 256 KiB produced no median-FPS win.
- [Issue #27](https://github.com/deucebucket/shadPS4/issues/27) closed as not planned after a local-only deferred-completion prototype produced almost-black rendering and a page-protection assertion. No commit was pushed and no PR was opened.
- [Issue #28](https://github.com/deucebucket/shadPS4/issues/28) rejected the existing optional `userfaultfd` backend: it missed CPU read faults, degraded the scene, and regressed median FPS from 7.50 to 2.86. Source remained unchanged and no PR was opened.
- [PR #30](https://github.com/deucebucket/shadPS4/pull/30) merged opt-in finish-split counters at `dd62907ebf5a4d15d7517fbe4ee8d357d6259e90`; issue #29 closed completed after correct exact-commit foreground proof showed a 97.92% weighted GPU-wait share.
- [PR #32](https://github.com/deucebucket/shadPS4/pull/32) merged reviewed, opt-in outstanding-depth counters at `9f0c6dc2e0085644de67265aa7adb3d485825911`; issue #31 closed completed after premerge, immediate-control, and exact postmerge foreground proof.
- [Issue #33](https://github.com/deucebucket/shadPS4/issues/33) closed not planned and [draft PR #34](https://github.com/deucebucket/shadPS4/pull/34) closed without merging after bounded batch2 eliminated only 1 of 3,905 finishes (0.026%) and remained flat at 6.66 FPS versus the exact merged build's 6.67 FPS.
- [PR #36](https://github.com/deucebucket/shadPS4/pull/36) merged the Deck-only SteamOS-managed GPU session guard at `a5697c3b3a8050e95996cabaea27340be344ec8d`; issue #35 closed completed after alternating exact-binary A/B and exact postmerge foreground/restoration proof.
- [Issue #37](https://github.com/deucebucket/shadPS4/issues/37) closed not planned after the CPU `performance` governor measured 9.97 FPS versus 9.96 for the immediate `powersave` control. No source change, branch, or PR was created.
- Sleep-queue A/B kept the original spin lock after mutex and hybrid modes reduced CPU work but regressed foreground FPS by about 20%.
- [PR #26](https://github.com/deucebucket/shadPS4/pull/26) closed unmerged after preserving the rejected lock-replacement A/B as historical evidence.
- [PR #38](https://github.com/deucebucket/shadPS4/pull/38) merged opt-in, behavior-neutral sleep-queue ownership diagnostics at `8d1a5ba8043f2edf02f4ce9a578872d2308f8b92`; issue #25 closed completed after clean-build and foreground proof.
- [PR #40](https://github.com/deucebucket/shadPS4/pull/40) merged the opt-in validated worker-mask selector and negative-result record at `5576edbb39f041dc8e79e8e3110601032e7214e8`; issue #39 closed completed after the CPU-3 candidate reduced worker off-CPU rate 64.8% but regressed median FPS 13.5%.
- [Issue #41](https://github.com/deucebucket/shadPS4/issues/41) closed not planned after a source-free 256 KiB window A/B cut downloaded bytes 52.0% but increased request rate 45.6% and regressed median FPS 13.2%.
- [PR #43](https://github.com/deucebucket/shadPS4/pull/43) merged behavior-neutral fault-PC/page diagnostics at `35f779e757f787cfeb076b8ea77957f0b4d4f40d`; issue #42 closed completed after longer-run and exact-merge foreground proof reproduced the same dominant callers.
- [PR #45](https://github.com/deucebucket/shadPS4/pull/45) merged behavior-neutral x86-64 operand-context diagnostics at `d200dd494e20a1bf222112f6f42a2ba4cb95574b`; issue #44 closed completed after foreground proof bounded the dominant libc copy to 176–1,584 bytes.
- [Issue #46](https://github.com/deucebucket/shadPS4/issues/46) closed not planned and [draft PR #47](https://github.com/deucebucket/shadPS4/pull/47) closed unmerged after the 64 KiB exact-site candidate reduced finish time 30.354% but increased bytes and request rate without improving median gameplay performance.
- [PR #49](https://github.com/deucebucket/shadPS4/pull/49) merged the 256 KiB exact-site selector at `26f257707b5c145207e05cba52e1cdf0fe827d34`; issue #48 closed completed after two foreground pairs improved stationary-scene median FPS by 8.781% on average.
- [Issue #50](https://github.com/deucebucket/shadPS4/issues/50) closed completed after the normal Steam shortcut was corrected to AppID `4064678006` and its stable wrapper reached foreground gameplay under launch ID `17457659104574046208`; host-only, with no source PR.
- [Issue #51](https://github.com/deucebucket/shadPS4/issues/51) closed not planned after a valid counters-on/off pair measured identical 8.594 median FPS; [PR #52](https://github.com/deucebucket/shadPS4/pull/52) kept and merged the independently useful validated launcher-profile fix at `b962c584cd54b3292e1059f8a4e4daac02c67661`.
- [Issue #53](https://github.com/deucebucket/shadPS4/issues/53) closed not planned and [draft PR #54](https://github.com/deucebucket/shadPS4/pull/54) closed unmerged after the second-site 256 KiB candidate passed correctness but changed median FPS by only +0.027681% across the C‑A‑A‑C average.
- [Issue #55](https://github.com/deucebucket/shadPS4/issues/55) closed not planned and [draft PR #56](https://github.com/deucebucket/shadPS4/pull/56) closed unmerged after exact-range barriers cut scope 99.472845% but failed to reproduce the A1 FPS gain and worsened finish/wait totals.
- [Issue #57](https://github.com/deucebucket/shadPS4/issues/57) closed completed and [PR #58](https://github.com/deucebucket/shadPS4/pull/58) merged disabled, behavior-neutral write-discard coverage counters at `f1078580630c604dbdd5a6dd53302902a98a828c`; two foreground runs showed only about 6–7% full dirty-request coverage, rejecting a broad bypass.
- [Issue #59](https://github.com/deucebucket/shadPS4/issues/59) closed completed and [PR #60](https://github.com/deucebucket/shadPS4/pull/60) merged upstream's controller-combo bounds fix at `5be491485d758403268c0391a7109942fd313c76`; the owned Deck branch moved from one commit behind to zero behind and passed foreground controller/render/audio smoke.
- [Issue #61](https://github.com/deucebucket/shadPS4/issues/61) closed completed and [PR #62](https://github.com/deucebucket/shadPS4/pull/62) merged the standalone external-host-memory probe at `96632f689138dad3684e0012c2397df0bc6055ae`; 700/700 checks passed in each direction, but the compatible type is cached system memory rather than device-local memory.
- [Issue #63](https://github.com/deucebucket/shadPS4/issues/63) closed completed and [PR #64](https://github.com/deucebucket/shadPS4/pull/64) merged the balanced standalone external-host benchmark at `0ab0da5557ab05c08aa1698e1570fbc9ef63df74`; ten replicates favored direct import at every size without a median GPU-fill regression.
- [Issue #65](https://github.com/deucebucket/shadPS4/issues/65) closed not planned and draft [PR #66](https://github.com/deucebucket/shadPS4/pull/66) closed unmerged after the one-buffer host-visible runtime path covered only 0.514% of candidate bytes, changed pacing by +0.157% noise, and worsened readback finish time.
- [Issue #67](https://github.com/deucebucket/shadPS4/issues/67) closed completed and [PR #68](https://github.com/deucebucket/shadPS4/pull/68) merged behavior-neutral per-buffer contribution counters at `66b91bb1f97a903987902b0a788f98830beb1c2c`; the exact foreground run recorded zero table drops and showed that two 21,053,440-byte buffers accounted for 96.022646% of tail-eight downloaded bytes.
- [Issue #69](https://github.com/deucebucket/shadPS4/issues/69) closed not planned and draft [PR #70](https://github.com/deucebucket/shadPS4/pull/70) closed unmerged after the byte-dominant host-visible candidate reduced tail-eight copy work but regressed the two-run average median FPS 5.167774% and median frame time 4.914525%.
- [Issue #71](https://github.com/deucebucket/shadPS4/issues/71) closed not planned and draft [PR #72](https://github.com/deucebucket/shadPS4/pull/72) closed unmerged after copied-range barriers reduced nominal scope to 0.420–0.581% but failed neutral, confounded, and cooled reverse-order foreground replication gates.
- [Issue #73](https://github.com/deucebucket/shadPS4/issues/73) closed completed and [PR #74](https://github.com/deucebucket/shadPS4/pull/74) merged optional readback phase timing at `f425f9909f53fa02b91fd46953249c6c296c2959`; the exact merged IPC-stop run split tail-eight finish time into 38.284% prior backlog and 59.703% current-command-buffer wait, with no performance claim.
- [Issue #75](https://github.com/deucebucket/shadPS4/issues/75) closed completed and [PR #76](https://github.com/deucebucket/shadPS4/pull/76) merged opt-in GPU timestamps at `6cb7425eb782fe5dec1f826e7c76e62be7600cc0`; three foreground tails bounded barrier-through-copy work to 0.895–1.059% of current-buffer host wait, with zero timestamp failures and no performance claim.
- [Issue #77](https://github.com/deucebucket/shadPS4/issues/77) closed completed and [PR #78](https://github.com/deucebucket/shadPS4/pull/78) merged opt-in command-envelope timestamps at `5768b748c4d1b3c160fe2a700a5578da8291a515`; feature and exact-merge runs showed that about 98.9% of the measured GPU envelope occurs before the readback copy.

### 2026-08-22 — bounded early submits and the phase-off integration correction

- [Issue #79](https://github.com/deucebucket/shadPS4/issues/79) closed completed and [PR #80](https://github.com/deucebucket/shadPS4/pull/80) merged bounded early-submit support at `6a8be7174c526824e37075c6edb39b1ac5daf3aa`. Its diagnostic-enabled C‑A‑A‑C measurements remain valid, but the initial claim that the normal profile had selected the optimization was corrected: work tracking was initialized only while phase timing was enabled.
- [Issue #81](https://github.com/deucebucket/shadPS4/issues/81) closed completed and corrective [PR #82](https://github.com/deucebucket/shadPS4/pull/82) merged at `71cac5517b16a47225d6334ac12df1ea25aff36a`. It initializes work tracking independently of phase timing, then repeated the C‑A‑A‑C gate with phase timing and command-envelope diagnostics both off.
- The two corrected phase-off pairs improved settled median FPS by 16.676680% and 17.006888%. Their two-run average moved from 8.569275 to 10.012475 FPS, while median frame time fell 14.414302%.
- The exact merged profile then reached the same lit cannery scene at 10.01605 median FPS with `budget256`, phase timing `0`, controller slot 0, 48 kHz stereo, cache close, exit `0`, and verified GPU restoration. This is a repeatable stationary-scene result around 10 FPS—not a 30 FPS, whole-game, or playable-performance claim.
- [Issue #83](https://github.com/deucebucket/shadPS4/issues/83) closed not planned after exact merged-source calibration found both adjacent budgets slightly worse than 256: 128 changed mean/median FPS by −1.116677%/−0.068390%, while 512 changed them by −1.431554%/−0.079872%. No source branch, commit, or PR was created.
- [Issue #84](https://github.com/deucebucket/shadPS4/issues/84) closed completed after a source-free post-readback CPU profile found `Common::SpinLock::lock` at 27.19% of sampled user cycles. Caller stacks did not identify the owning lock class, so the next gate is attribution rather than a global replacement.
- [Issue #85](https://github.com/deucebucket/shadPS4/issues/85) closed completed and [PR #86](https://github.com/deucebucket/shadPS4/pull/86) merged off-by-default class counters at `a10baafbc01516734150e38d4e71aa07bc07cdd0`; the accepted pair attributed measured spinning to the sleep queue with effectively unchanged settled median performance.
- [Issue #87](https://github.com/deucebucket/shadPS4/issues/87) closed completed and [PR #88](https://github.com/deucebucket/shadPS4/pull/88) merged the off-by-default sleep-queue yield selector at `4bea1e30498a8cdca1a63959f36ccc4d0eec9a4b`; spin work and CPU load fell, but no FPS or battery win was measured.

### 2026-08-23 — build-identity correction

- Issues [#89](https://github.com/deucebucket/shadPS4/issues/89), [#91](https://github.com/deucebucket/shadPS4/issues/91), and [#93](https://github.com/deucebucket/shadPS4/issues/93) and PRs [#90](https://github.com/deucebucket/shadPS4/pull/90), [#92](https://github.com/deucebucket/shadPS4/pull/92), and [#94](https://github.com/deucebucket/shadPS4/pull/94) received explicit correction records after cache inspection proved their ~2 FPS candidates lacked the expected optimization flags. PR #94 closed unmerged; no source regression is claimed from the invalid comparisons.
- [Issue #95](https://github.com/deucebucket/shadPS4/issues/95) closed completed and reviewed [PR #96](https://github.com/deucebucket/shadPS4/pull/96) merged at `3f2ae03d`, adding explicit `-O2 -g -DNDEBUG` configuration, exact post-configure cache validation, four permanent tests, and a dedicated CI job.
- The normal build repaired the contaminated cache. Exact foreground source `838714e7` produced binary SHA-256 `60ebcb95…`, reached correct cannery gameplay with controller and 48 kHz stereo, recovered final-600 median pacing from 1.999 to 10.000 FPS, and repeated with a supported exit-0 shutdown. This is build-integrity proof, not a source optimization.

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
| [Clean source-sync PR #16](https://github.com/deucebucket/shadPS4/pull/16) | Merged | Clean reviewed GPU source delta |
| [Runtime-sync issue #22](https://github.com/deucebucket/shadPS4/issues/22) | Closed | Merge and foreground descendant proof complete |
| [Runtime-sync PR #23](https://github.com/deucebucket/shadPS4/pull/23) | Merged | Six-file sync preserved Precise-readback behavior |
| [Readback issue #21](https://github.com/deucebucket/shadPS4/issues/21) | Closed | Measurement implementation complete |
| [Readback PR #24](https://github.com/deucebucket/shadPS4/pull/24) | Merged | Counters and selectable 512 KiB control in `deck-second-son` |
| [Deferred completion #27](https://github.com/deucebucket/shadPS4/issues/27) | Closed; not planned | Local-only prototype rejected on rendering/assertion correctness |
| [`userfaultfd` A/B #28](https://github.com/deucebucket/shadPS4/issues/28) | Closed; not planned | Missing read-fault coverage and 61.9% FPS regression; no source change |
| [Finish split #29](https://github.com/deucebucket/shadPS4/issues/29) | Closed; completed | 63-interval foreground proof identified GPU timeline waiting |
| [Finish counters PR #30](https://github.com/deucebucket/shadPS4/pull/30) | Merged | Opt-in measurement; default runtime behavior unchanged |
| [Outstanding depth #31](https://github.com/deucebucket/shadPS4/issues/31) | Closed; completed | 31.66% queued arrivals and maximum depth 6 in official run |
| [Depth counters PR #32](https://github.com/deucebucket/shadPS4/pull/32) | Merged | Reviewed opt-in measurement; no behavior change |
| [Bounded batch2 #33](https://github.com/deucebucket/shadPS4/issues/33) | Closed; not planned | Only 1 of 3,905 finishes eliminated (0.026%); no measurable speed win |
| [Batch2 draft PR #34](https://github.com/deucebucket/shadPS4/pull/34) | Closed; not merged | Rejected source remains inspectable at `0b1873a07f551ce9ad71bd7a4793dc41cd9af6a6` |
| [GPU session policy #35](https://github.com/deucebucket/shadPS4/issues/35) | Closed; completed | High/auto/high reproduced 8.57 / 5.46 / 8.57 median FPS and verified restore |
| [GPU session guard PR #36](https://github.com/deucebucket/shadPS4/pull/36) | Merged | Deck-only supported D-Bus policy; no privileged hardware writes |
| [CPU governor #37](https://github.com/deucebucket/shadPS4/issues/37) | Closed; not planned | `performance` versus `powersave` was +0.10% median FPS; launcher remains unchanged |
| [Sleep-queue issue #25](https://github.com/deucebucket/shadPS4/issues/25) | Closed; completed | Worker ownership, off-CPU hold, and hot-bucket evidence captured |
| [Sleep-queue PR #26](https://github.com/deucebucket/shadPS4/pull/26) | Closed; not merged | Historical A/B harness; every sleeping variant regressed |
| [Sleep-queue diagnostics PR #38](https://github.com/deucebucket/shadPS4/pull/38) | Merged | Opt-in counters and automatic summary; default lock path unchanged |
| [Worker-placement issue #39](https://github.com/deucebucket/shadPS4/issues/39) | Closed; completed | CPU-3 candidate rejected after matched foreground regression |
| [Worker-placement PR #40](https://github.com/deucebucket/shadPS4/pull/40) | Merged | Opt-in validated selector and negative record; safe default retained |
| [256 KiB readback window #41](https://github.com/deucebucket/shadPS4/issues/41) | Closed; not planned | Less downloaded data, more requests, slower foreground gameplay; 512 KiB retained |
| [Fault-site issue #42](https://github.com/deucebucket/shadPS4/issues/42) | Closed; completed | Stable libc and eboot instruction sites identified in foreground runs |
| [Fault-site diagnostic PR #43](https://github.com/deucebucket/shadPS4/pull/43) | Merged | Bounded PC/page accounting; statistics-off and readback semantics unchanged |
| [Operand-context issue #44](https://github.com/deucebucket/shadPS4/issues/44) | Closed; completed | Libc copy bounds and instruction-aware eboot register interpretation proved |
| [Operand-context diagnostic PR #45](https://github.com/deucebucket/shadPS4/pull/45) | Merged | Context-structure reads only in handler; bounded GpuComm accounting; no semantic change |
| [64 KiB site-window issue #46](https://github.com/deucebucket/shadPS4/issues/46) | Closed; not planned | Lower finish time, higher request rate/bytes, no median gameplay improvement |
| [Exact-site draft PR #47](https://github.com/deucebucket/shadPS4/pull/47) | Closed; unmerged | Rejected candidate preserved only in closed PR history; selector restored off |
| [256 KiB exact-site issue #48](https://github.com/deucebucket/shadPS4/issues/48) | Closed; completed | Two-pair stationary-scene pacing gain with postmerge foreground proof |
| [256 KiB exact-site PR #49](https://github.com/deucebucket/shadPS4/pull/49) | Merged | Validated selector selected as `0x809b1dfe:256`; 512 KiB global path retained |
| [Main Steam shortcut #50](https://github.com/deucebucket/shadPS4/issues/50) | Closed; completed | Correct AppID and stable wrapper verified from the normal library entry in foreground gameplay |
| [Counters-off performance #51](https://github.com/deucebucket/shadPS4/issues/51) | Closed; not planned | No speedup in the valid pair; counters restored on |
| [Readback-profile launcher PR #52](https://github.com/deucebucket/shadPS4/pull/52) | Merged | Environment/file/default resolution fixed and verified in true-off foreground smoke |
| [Second-site window issue #53](https://github.com/deucebucket/shadPS4/issues/53) | Closed; not planned | Correctness passed; C‑A‑A‑C performance stayed flat |
| [Multi-site draft PR #54](https://github.com/deucebucket/shadPS4/pull/54) | Closed; unmerged | Second rule rejected and topic pruned; safe single-site profile restored |
| [Scoped-barrier issue #55](https://github.com/deucebucket/shadPS4/issues/55) | Closed; not planned | Mechanism active; benefit failed replication |
| [Scoped-barrier draft PR #56](https://github.com/deucebucket/shadPS4/pull/56) | Closed; unmerged | Exact-range barrier rejected; selector restored `0` |
| [Write-discard coverage issue #57](https://github.com/deucebucket/shadPS4/issues/57) | Closed; completed | Broad bypass rejected after only 6.477% / 6.977% full dirty-request coverage |
| [Write-discard probe PR #58](https://github.com/deucebucket/shadPS4/pull/58) | Merged | Disabled behavior-neutral diagnostic retained; no bypass or synchronization change |
| [Upstream input-sync issue #59](https://github.com/deucebucket/shadPS4/issues/59) | Closed; completed | Three-element combo path now uses valid `keys[2]`; foreground smoke passed |
| [Upstream input-sync PR #60](https://github.com/deucebucket/shadPS4/pull/60) | Merged | Conflict-free ancestry sync; final fork graph 68 ahead / 0 behind |
| [External host-memory issue #61](https://github.com/deucebucket/shadPS4/issues/61) | Closed; completed | Synthetic coherence gate passed; selective runtime benchmark still required |
| [External host-memory probe PR #62](https://github.com/deucebucket/shadPS4/pull/62) | Merged | Standalone diagnostic only; no emulator hook, game data, or runtime change |
| [Balanced external-host benchmark #63](https://github.com/deucebucket/shadPS4/issues/63) | Closed; completed | Ten-replicate synthetic gate passed; runtime behavior remains unchanged |
| [External-host benchmark PR #64](https://github.com/deucebucket/shadPS4/pull/64) | Merged | Reproducible standalone method; only an opt-in prototype is cleared |
| [Selective host-visible runtime #65](https://github.com/deucebucket/shadPS4/issues/65) | Closed; not planned | One buffer covered too little traffic; no measurable gameplay benefit |
| [Host-visible runtime draft PR #66](https://github.com/deucebucket/shadPS4/pull/66) | Closed; unmerged | Correct foreground prototype rejected; selector restored off |
| [Per-buffer contribution issue #67](https://github.com/deucebucket/shadPS4/issues/67) | Closed; completed | Forty-eight-slot foreground accounting identified the two buffers that dominate downloaded bytes |
| [Per-buffer contribution PR #68](https://github.com/deucebucket/shadPS4/pull/68) | Merged | Behavior-neutral counters behind existing statistics; exact merged foreground proof |
| [Byte-dominant host-visible issue #69](https://github.com/deucebucket/shadPS4/issues/69) | Closed; not planned | Copy work fell, but median foreground pacing regressed |
| [Hot-buffer draft PR #70](https://github.com/deucebucket/shadPS4/pull/70) | Closed; unmerged | Correct lineage-aware prototype rejected; no selector promoted |
| [Copied-range barrier issue #71](https://github.com/deucebucket/shadPS4/issues/71) | Closed; not planned | Scope reduction proved; repeatable gameplay benefit rejected |
| [Copied-range barrier draft PR #72](https://github.com/deucebucket/shadPS4/pull/72) | Closed; unmerged | Correct foreground prototype retained only as negative evidence |
| [Readback phase-timing issue #73](https://github.com/deucebucket/shadPS4/issues/73) | Closed; completed | Prior-backlog/current-command-buffer split captured with clean supported shutdown |
| [Readback phase-timing PR #74](https://github.com/deucebucket/shadPS4/pull/74) | Merged | Optional, scheduling-changing diagnostic; disabled by default and no FPS claim |
| [Readback GPU-timestamp issue #75](https://github.com/deucebucket/shadPS4/issues/75) | Closed; completed | Barrier-through-copy span bounded at 0.895–1.059% of current-buffer host wait |
| [Readback GPU-timestamp PR #76](https://github.com/deucebucket/shadPS4/pull/76) | Merged | Opt-in diagnostic; selector-off creates no query pool or timestamp commands |
| [Readback command-envelope issue #77](https://github.com/deucebucket/shadPS4/issues/77) | Closed; completed | Earlier recorded GPU commands account for about 98.9% of the measured envelope |
| [Readback command-envelope PR #78](https://github.com/deucebucket/shadPS4/pull/78) | Merged | Fixed 64×3 opt-in timestamp slots; no additional submit or wait |
| [Bounded early-submit issue #79](https://github.com/deucebucket/shadPS4/issues/79) | Closed; completed | Diagnostic-on evidence valid; normal-profile selection claim corrected by #81/#82 |
| [Bounded early-submit PR #80](https://github.com/deucebucket/shadPS4/pull/80) | Merged | Bounded mechanism retained; its original integration assumption is superseded |
| [Independent work-budget issue #81](https://github.com/deucebucket/shadPS4/issues/81) | Closed; completed | Phase-off C‑A‑A‑C repeated about +16.8% settled median FPS |
| [Corrective work-budget PR #82](https://github.com/deucebucket/shadPS4/pull/82) | Merged | Work tracking no longer depends on phase timing; `budget256` selected safely |
| [Work-budget calibration #83](https://github.com/deucebucket/shadPS4/issues/83) | Closed; not planned | Adjacent 128/512 budgets were slightly worse; retain 256 with no source change |
| [Post-readback profile #84](https://github.com/deucebucket/shadPS4/issues/84) | Closed; completed | Hot common spin-lock function proved; owning lock class remains unknown |
| [Spin-lock class attribution #85](https://github.com/deucebucket/shadPS4/issues/85) | Closed; completed | Sleep queue owns measured spin storm; supports a class-only next gate |
| [Spin-lock class counters PR #86](https://github.com/deucebucket/shadPS4/pull/86) | Merged | Off-by-default bounded counters; no lock behavior or performance claim |
| [Sleep-queue bounded yield #87](https://github.com/deucebucket/shadPS4/issues/87) | Closed; completed | Large spin/CPU reduction with no FPS, playability, or battery win |
| [Sleep-queue yield selector PR #88](https://github.com/deucebucket/shadPS4/pull/88) | Merged | Off-by-default threshold and yield counter; stable selection remains `0` |
| [Invalid shader-sync comparison #89/#90](https://github.com/deucebucket/shadPS4/issues/89) | Corrected; closed | Empty optimization flags invalidate the source verdict; merged source remains unclassified by that run |
| [Invalid pre-MIMG comparison #91/#92](https://github.com/deucebucket/shadPS4/issues/91) | Corrected; closed | Empty optimization flags invalidate the source verdict; no regression claim retained |
| [Invalid pre-SSA comparison #93/#94](https://github.com/deucebucket/shadPS4/issues/93) | Corrected; closed | Comparison invalid; PR #94 closed unmerged |
| [Fail-closed Deck build #95](https://github.com/deucebucket/shadPS4/issues/95) | Closed; completed | Normal command repairs cache; correct foreground render/controller/audio/exit evidence retained |
| [Deck build-integrity PR #96](https://github.com/deucebucket/shadPS4/pull/96) | Merged | Exact optimization contract, four tests, dedicated CI; merge `3f2ae03d` |

### RR — Really Readable rundown

- **What happened:** PR #80 merged bounded early submits, and PR #82 fixed their hidden dependency on phase timing. The corrected phase-off tests repeated a roughly 16.8% settled median-FPS improvement.
- **What it means:** `budget256` is now a real normal-profile selection. PR #80's diagnostic measurements remain evidence, but its original profile-selection conclusion is superseded.
- **Why:** the emulator now counts independent GPU work whether or not the optional phase-timing diagnostic is enabled, so every early submit represents 256 tracked operations in normal play too.
- **What the next test proves:** moving-camera, traversal, combat, and longer sessions must show whether the roughly 10 FPS stationary result survives broader workloads without correctness or pacing regressions.

### How upstream synchronization is tracked

PR #16 was an earlier clean source-equivalence sync. PR #60 later merged the remaining upstream controller-combo bounds fix through reviewed fork history, moving the Deck branch to zero commits behind at that checkpoint. Source equality, ancestry counts, and measured gameplay behavior remain separate checks.

## Next steps

### RR — Really Readable rundown

- **What happened — Proven:** after PR #82 removed the hidden phase-timing dependency, two phase-off pairs improved median FPS by 16.676680% and 17.006888%. The exact merged `budget256` profile reached 10.01605 settled median FPS with correct rendering, input, audio, shutdown, and operation accounting.
- **What it means:** bounded early submits are the current selected stationary-scene improvement. Around 10 FPS is still far below real-time gameplay, and the evidence does not cover the whole game.
- **Why:** each early submit caps independently tracked GPU work at 256 operations, reducing the backlog carried into a precise readback without immediately waiting for that submit.
- **What the next test proves — Unknown:** broader scene coverage will determine whether the gain persists during movement, traversal, combat, and longer play and whether a new correctness or frame-pacing problem appears.

1. Keep `ENABLE_USERFAULTFD=OFF`, synchronous completion, `512` KiB, batch limit `1`, `spin`, the normal CPU `powersave` governor, and the dedicated GPU `high` profile selected; keep sleep-queue statistics `0` at rest and enable them only for diagnostics. Require GPU activation/restoration verification and keep CPU-governor management out of the launcher.
2. Keep `readback-write-site-window.txt=0x809b1dfe:256`; retain the 512 KiB global control. Do not select the rejected 64 KiB candidate or change the eboot sites.
3. Keep the selected worker mask `0,1,6,7`. Do not promote CPU 3; any successor must lower waiting and match or improve foreground FPS without changing the selected spin lock.
4. Keep the **global** readback window at `512` KiB. Do not continue the global-window tests downward to 128/64 KiB without a different coherence mechanism; global 256 KiB was negative and global 4 KiB caused a request storm. The selected 256 KiB **exact-site** override is separate.
5. Validate the selected profile with moving-camera, traversal, combat, and longer-session coverage. Require correct rendering/process completion and matched pacing evidence; the stationary result alone is not a whole-game speedup.
6. Preserve the main shortcut name, executable, and start directory. If the name or executable changes, recompute the AppID and verify Gamescope/Steam ownership again before interpreting the launch.
7. Keep `readback-stats.txt=1` for development evidence. The validated off switch remains available for controlled diagnostics, but the current A/B rejects it as a performance profile.
8. Do not restore `0xb49827:256` or the closed multi-site draft. Any successor must isolate a stronger causal target and show repeatable matched foreground improvement.
9. Keep `readback-scoped-barrier.txt=0`. Do not revive PR #56 without evidence explaining the retained timeline wait and a repeated foreground win in both candidate legs.
10. Keep `readback-write-discard-probe.txt=off` during normal play. Do not build a broad bypass from the dominant PC alone; first prove a narrower full-overwrite shape, then run matched foreground correctness and pacing controls.
11. Keep upstream fetch-only and route reviewed syncs through `deucebucket/shadPS4`. Source is currently zero commits behind; future ancestry changes need the same build and foreground correctness gate, separate from performance claims.
12. Keep the host-visible selector file absent. Do not restore the rejected `0x26cf58000` lineage candidate from its lower copy counters. A successor must first isolate remaining queue/wait cost under a matched request mix, then reproduce a foreground FPS/frame-time benefit before code or profile retention.
13. Keep the copied-range barrier selector file absent. Do not equate 0.420–0.581% barrier scope with elapsed-time savings; a future design must target a different measured wait component and pass a cooled reverse-order foreground A/B.
14. Keep phase timing off for normal play. Add behavior-neutral counters that decompose work already recorded into the current command buffer; do not label its 59.703% share as pure readback-copy cost.
15. Keep GPU timestamps off for normal play. Do not optimize the barrier/copy as though it explains the current-buffer wait; first separate earlier recorded GPU work from host wait/wake overhead with behavior-neutral evidence.
16. Keep command-envelope timestamps off for normal play. Measure the remaining CPU-versus-GPU gap without adding submit/wait boundaries; separate driver/timeline work from host schedule/sleep/wake latency.
17. Keep `budget256` with phase timing `0`, then test moving camera, traversal, combat, and longer sessions. Require correct rendering, input, audio, shutdown, and repeated pacing gains before calling it a whole-game or playable result.
18. Keep spin-lock class statistics and the sleep-queue yield threshold default `0`. Do not promote threshold 4096 from lower spin/CPU counters alone; require a separate multi-scene A/B with a user-visible FPS, playability, or battery benefit.
19. Require the fail-closed Deck cache validator for every future local build. Do not reuse the #89–#94 source verdicts; any resumed upstream comparison must rebuild both sides under the exact optimized contract and repeat foreground proof.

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
- Chicago date and 12-hour local time, branch/commit, binary hash, and run-bundle identifier;
- scene, configuration, duration, and sample count;
- screenshot plus raw-evidence hash;
- FPS, frame-time, utilization, thermal, and memory results available for the run;
- visual/audio/control observations;
- a clear decision: retained, rejected, reverted, merged, or still under test.

Both improvements and regressions stay visible so later work is measured against the actual known-good state.
