# Building a Grandmaster-Class Othello Reversi AI App — Entirely on an Android Smartphone

![Othello Reversi AI built natively on Android with Rust and Flutter](./images/hero.jpg)

> **How we engineered a 9.6 MB ad-free Flutter + pure-Rust neural bitboard Android app, evolved from `Unbeatable v2` to our 2-million-weight 12-stage Edax neural engine (`Omni`) with 6-Core Lock-Free Lazy SMP, ran 2,500+ automated tournament games, and generated 4,900 mathematically verified endgame puzzles—all compiled natively on a OnePlus 13 with BroCode Linux.**

- **Source Code:** [github.com/localhost-server/othello-reversi-ai](https://github.com/localhost-server/othello-reversi-ai)
- **Download Android APK (`v1.0.0`, 9.6 MB, ARM64 — includes Omni Lv.7, Omni Red Assistant & Futuristic AI Theme):** [Othello-Reversi-AI-v1.0.0-arm64.apk](https://github.com/localhost-server/othello-reversi-ai/releases/download/v1.0.0/Othello-Reversi-AI-v1.0.0-arm64.apk)

---

## Why We Built This App

Popular Othello apps like Othello Quest are fun, but they come with intrusive ads, locked study features, limited offline AI analysis, and no built-in way to learn the endgame "butterfly effect" move-by-move with exact numbers. Our goal wasn't to copy an existing app—it was to engineer an **original, completely ad-free, faster, and stronger Othello / Reversi platform** with a real native Rust engine, 4,900 mathematically proven puzzles, and a live in-game AI coach—all built, trained, and compiled directly on an Android smartphone.

---

## 1. The Architecture: Flutter Vulkan UI + Native Rust Neural Bitboard FFI

Instead of shipping slow interpreted game logic, Python/PyTorch runtimes, or bloating the APK with heavy plugins, we built a clean two-layer native architecture directly on ARM64 Linux (Ubuntu 24.04 in BroCode Linux on a OnePlus 13 / Snapdragon 8 Elite `SM8750`):

```text
+-------------------------------------------------------------------------+
|  Flutter UI (Vulkan Impeller · Portrait Lock · Edge-to-Edge Board)      |
|  • 7 AI Levels (Club -> Unbeatable v1 -> Unbeatable v2 -> Omni Lv.7)    |
|  • Red Omni AI Assistant throughout (other legal moves stay white)      |
|  • 4,900 Verified Puzzles (14 Tiers) + 1s AI Delay + Undo + Scores      |
+------------------------+----------------------------------+-------------+
                         | dart:ffi (Zero-copy C ABI)       | MethodChannel
                         v                                  v
+-------------------------------------------+   +-------------------------+
| Rust Bitboard & Neural Engine (16KB ELF)  |   | Kotlin MainActivity.kt  |
| libothello_engine.so                      |   | 25-line native bridge   |
| • Branchless Dumb7Fill + POW3_LUT         |   | -> SharedPreferences    |
| • Omni: 11 Edax Patterns x 12 Stages      |   +-------------------------+
|   (2,007,252 i16 weights, 100% pure Rust) |
| • 6-Core Lock-Free XOR-Tagged Lazy SMP    |
| • Stability Cutoff + ETC + Safe LMR       |
| • 22-empty Exact / 24-empty WLD Solver    |
+-------------------------------------------+
```

- **Zero ads, zero trackers, zero Python/ML runtime bloat:** Both offline training (`train_patterns.rs`) and on-device inference (`patterns.rs`) are **100% pure Rust**.
- **Zero CMake plugin overhead:** Replacing `shared_preferences` (which pulled in an x86_64 CMake/JNI dependency) with a 25-line Kotlin `MethodChannel` eliminated build friction and shaved extra native weight.
- **16KB Android Page Alignment:** Configured `.cargo/config.toml` with `-Wl,-z,max-page-size=16384` and verified every `LOAD` segment with `readelf -lW`.

![AI Difficulty Levels on the Home Screen](./images/home-6-levels.png)

---

## 2. Phase 1: Handcrafted Bitboards — `Unbeatable v1` → `Unbeatable v2`

Our first engine (**Unbeatable v1**) used 64-bit bitboards, Principal Variation Search (PVS), a Zobrist transposition table, and an 18-empty exact solver. Across a **1,000-game Round-Robin tournament** on all 8 phone cores, v1 finished #1 overall (`278W–109L–13D`, **71.1%**), yet still dropped 12 games to *Club* and 41 games to *Grandmaster*.

We preserved v1 intact as a baseline and engineered **Unbeatable v2** for strict A/B testing:

1. **Branchless Bitboard Flips (Dumb7Fill):** Replaced directional `while`-loops in `calc_flips` with 6-shift branchless bitboard ops—verified 100% bit-exact against a brute-force reference across 200 simulated games.
2. **Exact 4-Axis Stability & Fixed Potential Mobility:** Fixed a subtle potential-mobility mask bug and upgraded `stable_discs` to propagate strictly across full rows, columns, and both diagonals.
3. **Handcrafted Grandmaster Evaluation (`evaluate_unbeatable`):** Corner-ownership-aware 3×3 & Edge+2X heuristics, safe mobility vs poisoned C/X-square access, and 4-quadrant local + global parity with 3-phase interpolation.
4. **2-Stage WLD → Exact Endgame Solver (`24-WLD / 20-Exact`):** Specialized unrolled `solve_1_empty`..`solve_4_empty` leaves, tightened midgame-to-endgame alpha-beta windows, and zero-window WLD proofs up to 24 empties.
5. **Multi-ProbCut (MPC) + Aspiration Windows + 2-Way Depth-Preferred TT.**

Across **500 balanced XOT games**, `Unbeatable v2` reached **`408W – 78L – 14D` (`83.0%`, `+16.96` avg)**, defeating `Unbeatable v1` **`72W – 24L – 4D` (`74.0%`, ~+182 Elo)** on 2.5× less time (`800ms` vs `2,000ms`), and tied its 100-game mirror match (`47W–46L–7D`, standard start `33–31`).

### Empirical Corner Myth-Busting (500-Game Telemetry)
We logged every single corner capture across all 500 matches:
- **First corner captured:** Won **61.3%** (`298/486`) — a real edge, yet **38.7%** of winners still overcame losing the first corner through superior mobility!
- **Early corner (≤28 plies):** Occurred only **2 times in 500 games (`0.4%`)** because strong engines avoid surrendering mobility via early C/X-squares.
- **More corners at ply 40:** Won **75.9%** (`66/87`).
- **More final corners:** Won **83.1%** (`281/338`).

> **Takeaway:** Winning Othello isn't about racing for an early corner—it's about **owning mobility in the midgame so corners and stable edges fall into your lap in the endgame**.

---

## 3. Phase 2: Building `Omni` — Pure-Rust 12-Stage Edax Neural Engine + 6-Core Lazy SMP

Even at `83.0%`, `Unbeatable v2` hit the ceiling of handcrafted heuristics—still dropping `12` games to *Advanced*, `20` to *Master*, and `20` to *Grandmaster*. Rather than endlessly hand-tweaking linear bonuses, we engineered **Omni** (`level = 10`, Level 7) completely from scratch in **100% pure Rust** (zero Python, zero PyTorch, zero TensorFlow) while leaving `Unbeatable v1` (`Lv.5`) and `Unbeatable v2` (`Lv.6`) untouched for clean apples-to-apples comparisons.

### What We Built Inside `Omni`
1. **11 Edax Pattern Families × 12 Fine 4-Ply Stages (`2,007,252` Learned `i16` Weights):**
   - `Corner 3×3` (4 rotations), `Edge+2X` (4 sides), `Row 2/3/4` (4 orientations each), `Diag 8` (2), `Diag 7` (4), `Diag 6` (4), **`Corner 2×5`** (8 orientations), **`Diag 5`** (4), and **`Diag 4`** (4) = `46` symmetric pattern instances + `6` global scalars per stage.
   - Embedded directly in `libothello_engine.so` (`4.01 MB` raw `i16` weights → only `+1.1 MB` compressed inside the ARM64 APK!).
2. **Branchless Speed Engineering (`44%` Faster Midgame):**
   - Replaced branchy ternary indexing with branchless `2 - (mb << 1) - ob`.
   - Added an `O(1)` **`POW3_LUT[256]`** lookup table for horizontal row extraction (`Row 2/3/4` and top/bottom `Edge+2X`).
   - Added corner-empty fast-skip to `stable_discs` (avoiding wasted stability work when all 4 corners are empty).
   - Midgame median latency dropped **44%** (`3,860ms → 2,672ms`), with endgame median latency at `0.0ms` (`36–50ms` avg).
3. **100% Lock-Free XOR-Tagged Atomic Lazy SMP (6 Cores):**
   - Shared `1,048,576`-entry (`1 << 19` buckets) `SharedTT` using lock-free `AtomicU64` XOR-key validation (`key ^ data`) with zero mutexes.
   - Parallelizes **both** midgame iterative deepening and deep endgame WLD/Exact proofs—achieving **5.3×–5.6×** real node scaling (`424M–473M nodes/game`, `avg_d = 14.20–14.87`, `0` timeouts on Snapdragon 8 Elite).
4. **Search & Endgame Refinements:**
   - **Sound Stability Cutoff (`stable_discs`) + Enhanced Transposition Cutoff (ETC)** + pass-priority boost inside `solve_exact` (`24-empty WLD / 22-empty Exact`).
   - **Bitboard Fast-Mobility Move Ordering (`order_moves_fast_mob`, ~5ns/move)** at `depth >= 5` + **Safe LMR (`reduce <= 1`, `i >= 5 && depth >= 6`)**.
   - **Thermal-Proof Depth Floor:** `guaranteed_min_d = 14` with a snappy `1,800ms` default budget and `5.4s` (`3×`) hard floor cap for `vs Omni` (and a snappy `650ms` 6-core budget for the Red AI Assistant).

---

## 4. How We Evaluated, Debugged, and Iterated (`Val MAE 16.27 → 8.57`)

Every change to `Omni` was driven by automated multi-core Rust benchmarks (`rust_engine/src/bin/bench_match.rs`), loss-game replays, and held-out validation error tracking—not guesswork.

### Pure-Rust Neural Training Trajectory (`train_patterns.rs`)
| Milestone | Architecture & Data Pipeline | Validation MAE (discs) |
| :--- | :--- | :---: |
| **Gen-1** | 4 stages, 8 patterns, initial self-play | `16.27` |
| **Gen-2 (noisy)** | 6 stages, multi-AI league (had `1/18` midgame random moves) | `14.40` |
| **Gen-2 Clean** | Removed all post-opening random moves + TD-Leaf labels | `10.28` |
| **12-Stage 8-Pat** | 12 fine 4-ply stages, 6,000 clean games | `10.13` |
| **12-Stage 11-Pat** | Added `Corner 2×5`, `Diag 5`, `Diag 4` (2.0M weights) | `9.70` |
| **Edax Anti-Sym (Shipped)** | **3,600 elite Exact-16 games (`179,994` positions) + 4-way mirror/color anti-symmetry (`w[swap01(f)] = -w[f]`) + cross-stage smoothing (18 epochs, `RMSE 11.18`, 0% overfitting)** | **`8.57`** |

### Three Root Causes Uncovered by Game-by-Game Debugging
1. **Tight MPC Margin (`380 cp`) Caused 3 Shock Club Losses (`97W–3L`):** Early Omni pruned winning sacrifices because `3.8` discs was tighter than neural eval noise. Widening Omni's MPC margin to `900 + (depth - 7) * 100` (`min_depth = 7`) immediately jumped Club to **`200W – 0L – 0D` (`100.0%`, `+34.68` avg)**!
2. **Midgame `1/18` Random Moves Poisoned Training Labels (`14.40` MAE):** The Gen-2 data generator kept injecting random moves *after* recording positions, corrupting disc-outcome targets. Removing post-opening randomness immediately dropped validation error by **`4.1` discs** (`14.40 → 10.28`).
3. **4-Way Anti-Symmetry + Exact-16 Finishes (`9.70 → 8.57` MAE):** Tying mirrored and color-inverted patterns (`w[swap01(f)] = -w[f]`) eliminated Black/White sign drift and doubled effective training samples, while Exact-16 game finishes delivered ground-truth endgame labels across 18 clean epochs.

### What *Didn't* Work (Empirically Reverted)
Benchmarking also caught four plausible ideas that actually *hurt* real match strength:
- **Odd `min_depth = 13`:** Odd-even horizon parity hurt White (`97.5% → 93.0%` vs Master) → reverted to even `min_depth = 14`.
- **Inner-Node Full-Pattern Ordering + Double Per-Thread TT:** Thrashed mobile L3 cache under 8-core load (`97.5% → 93.5%`) → replaced with ~5ns bitboard mobility ordering.
- **Skipping `d=13` + Lowering `wld_thr` (`24 → 21`):** Starved `d=14` TT ordering and dropped proven 22–23 empty WLD wins (`97.5% → 95.0%`) → restored `wld_thr = 24` and full `12→13→14`.
- **18-Second Hard Cap (`10×`) + Shared 2×4 SMP Contention:** Ran 5× slower and scored `92.9%` (`65W–5L` at 70/100) → restored the snappy `5.4s` (`3×`) floor cap.

---

## 5. How Much Better It Got: Verified Championship Results

### 500-Game Championship (`Unbeatable v2` vs `Omni` `10.13`-MAE 12-Stage, 1 core/game)
Every opponent was played across **100 games** (`50 balanced 6-ply XOT openings × 2 color swaps`):

| Opponent | **Unbeatable v2** (Baseline) | **Omni** (`10.13`-MAE 12-Stage) | Improvement |
| :--- | :--- | :--- | :--- |
| **Club (Lv.1)** | 97W – 2L – 1D (97.5%, `+33.50`) | **100W – 0L – 0D** (**100.0%**, `+38.48`) | **+2.5%** (0 losses) |
| **Advanced (Lv.2)** | 84W – 12L – 4D (86.0%, `+22.38`) | **100W – 0L – 0D** (**100.0%**, `+28.00`) | **+14.0%** (0 losses) |
| **Master (Lv.3)** | 80W – 20L – 0D (80.0%, `+12.78`) | **97W – 2L – 1D** (**97.5%**, `+17.68`) | **+17.5%** (10× fewer losses) |
| **Grandmaster (Lv.4)** | 75W – 20L – 5D (77.5%, `+10.26`) | **90W – 9L – 1D** (**90.5%**, `+18.68`) | **+13.0%** |
| **Unbeatable v1 / v2** | 72W – 24L – 4D vs v1 (74.0%, `+5.87`) | **88W – 10L – 2D vs v2** (**89.0%**, `+17.06`) | **~+360 Elo over v2!** |
| **Total (500 games)** | 408W – 78L – 14D (83.0%, `+16.96`) | **475W – 21L – 4D** (**95.4%**, `+23.98`) | **73% fewer losses** |

### 300-Game 11-Pattern Branchless Fast Suite (`9.70`-MAE, 1 core/game)
Adding `Corner 2×5`, `Diag 5`, `Diag 4`, branchless `POW3_LUT`, and corner-skip pushed margins to all-time highs while running **44% faster** in the midgame:

| Opponent (100 games each) | Record | Win Rate | Avg Disc Margin | Highlights |
| :--- | :---: | :---: | :---: | :--- |
| **Club (Lv.1)** | **100W – 0L – 0D** | **100.0%** | **`+38.82`** | Record margin, `0` losses |
| **Advanced (Lv.2)** | **99W – 1L – 0D** | **99.0%** | **`+28.55`** | Black `50W–0L`, record margin |
| **Master (Lv.3)** | **97W – 2L – 1D** | **97.5%** | **`+20.54`** | White **`50W–0L–0D`**, `+2.86` disc leap |
| **Total (300 games)** | **296W – 3L – 1D** | **98.8%** | **`+29.30`** | `44%` faster midgame, `0.0ms` median endgame |

### 6-Core Lock-Free Lazy SMP Verification (Live App Execution Mode)
When replaying the exact single-core losses with the **6-Core Lock-Free Lazy SMP** engine active (matching how the phone runs live matches):
- `4/4` single-core Master losses (`#4, #5, #13, #38`) flipped to **`3W – 0L – 1D`** (`+18, +24, 0, +36`) with `424M–473M nodes/game`, `avg_d = 14.20–14.87`, and `0` timeouts.
- All `3/3` single-core losses from the 300-game 11-pattern suite (`Adv #13`, `Master #22`, `Master #24`) flipped to **`3W – 0L`** (`+34, +22, +2`).

> **Transparency on Shipped Weights:** The 500-game (`95.4%`) and 300-game (`98.8%`) full suites above were run on our `10.13`-MAE and `9.70`-MAE milestones. The `v1.0.0` APK integrates the newly trained **`8.57`-MAE (`11.18`-RMSE)** Edax anti-symmetric Exact-16 weights along with fast mobility ordering and safe LMR (verified with 6/6 Rust unit tests and 9/9 Flutter integration tests); we'll benchmark and push `Omni` even further in future iterations.

---

## 6. Watch: Full-HD 3s/Move Match (`Grandmaster vs Unbeatable v2`)

We built a Python + Pillow + FFmpeg renderer generating **1080×1720**, **3-second-per-move** championship replays where every legal option appears as a compact **white dotted circle**, the AI's selected move glows in **gold**, and flipped discs highlight in **cyan** (Unbeatable v2 wins **41–23**):

<video controls playsinline poster="./images/hd-dotted-match.png">
  <source src="./video/gm-vs-unbeatable-v2-3s.mp4" type="video/mp4" />
  Your browser does not support embedded MP4 video—download it <a href="./video/gm-vs-unbeatable-v2-3s.mp4">here</a>.
</video>

---

## 7. Generating 4,900 Mathematically Verified Endgame Puzzles

Our Rust puzzle generator (`rust_engine/src/bin/gen_puzzles.rs`) produces **14 tiers × 350 = 4,900 unique puzzles** (`2` to `12 Empty Squares`) with two strict guarantees:
1. **Zero Duplicates:** Global `HashSet<(u64, u64, i32)>` across all 14 tiers.
2. **Strict Critical-Win Proof:** Every puzzle has at least one exact winning move (`exact_diff > 0`) **and** at least one non-winning refutation (`exact_diff <= 0`) verified by our Rust exact solver—preventing both trivial "every move wins" boards and unwinnable traps.

---

## 8. Cracking the On-Device ARM64 Release APK Pipeline (`258 MB` → `9.6 MB`)

Building a Flutter Android Release APK natively on an ARM64 phone hits three major hurdles—here is how we overcame all three:

1. **x86_64 `aapt2`:** Wrapped with `qemu-x86_64` via `android.aapt2FromMavenOverride`.
2. **Android AOT `gen_snapshot`:**
   - Flutter's `android-arm64-release/linux-x64/gen_snapshot` segfaulted inside `qemu-x86_64` (`MAPERR`), while substituting host `linux-arm64/gen_snapshot` generated an incompatible uncompressed-pointers snapshot that froze at splash.
   - **Fix:** Installed **`box64`** and wrapped `gen_snapshot.x64` (`BOX64_NOBANNER=1 exec box64 ...`), emitting an exact `product ... android compressed-pointers` ARM64 AOT snapshot.
3. **96.3% Size Reduction (`258 MB` Debug → `9.6 MB` Release, with 2M Neural Weights & Futuristic AI Icon):**
   - Symlinked NDK `llvm-strip` / `llvm-objcopy` to native ARM64 `llvm-strip-18` / `llvm-objcopy-18` (shrinking `libflutter.so` from `169.8 MB` to `11.3 MB` raw / `5.4 MB` compressed).
   - Enabled R8 (`isMinifyEnabled = true`, `isShrinkResources = true`), `--obfuscate --split-debug-info`, and `--tree-shake-icons` (99.7% icon font shrink).
   - Embedding **2,007,252 `i16` neural pattern weights** (`4.01 MB` raw) plus high-density Android Adaptive Icons kept the final `v1.0.0` APK at just **`9.6 MB`**!

```bash
# Exact on-device ARM64 Release APK build command
cd app
ANDROID_HOME=~/android-sdk ANDROID_SDK_ROOT=~/android-sdk \
  bro-boost ~/flutter/bin/flutter build apk --release \
  --target-platform android-arm64 \
  --obfuscate --split-debug-info=build/symbols --tree-shake-icons
```

---

## 9. Real-Time Red Omni AI Assistant & Futuristic Obsidian AI Polish

Every UI detail was iterated live on-device:
- **Red Omni AI Assistant Throughout:** **Omni** replaces `Unbeatable v2` as the engine behind the toggleable Red **Assistant** (highlighting Omni's recommended move in bright **red** while all other legal squares stay glowing silver-cyan) and powers Practice Mode's Interactive Lessons & Endgame Puzzle AI replies.
- **Futuristic Obsidian AI Theme & Adaptive Icon:** Unified dark obsidian midnight-emerald board with subtle cyan & gold neural circuit seams, crimson-core obsidian black discs, cyan-rimmed metallic white discs, and a matching full-bleed Android Adaptive Icon.
- **All 7 AI Levels Playable:** Challenge **Omni (Lv.7, default)** or step back to **Unbeatable v2 (Lv.6)** and **Unbeatable v1 (Lv.5)** anytime.
- **Edge-to-Edge Board & Portrait Lock:** Full-width 8×8 grid with compact `A–H` / `1–8` labels touching the borders, zero wasted cell gaps, and strict `portraitUp` lock.
- **Pacing & Butterfly-Effect Practice:** `0.75s` AI turn pacing in `vs Rust AI`, `1.0s` centered `PASS` banner, and in Practice Mode: `1.0s` AI reply pacing, **Undo**, **Retry**, **Next Puzzle** auto-advance, and persistent **Live Butterfly Score Numbers (💡)**.

![In-game Red AI Assistant highlighting the recommended best move](./images/red-v2-assistant.png)

---

## Links
- **GitHub Repository:** [https://github.com/localhost-server/othello-reversi-ai](https://github.com/localhost-server/othello-reversi-ai)
- **Release APK (`v1.0.0`, 9.6 MB ARM64):** [Download APK](https://github.com/localhost-server/othello-reversi-ai/releases/download/v1.0.0/Othello-Reversi-AI-v1.0.0-arm64.apk)
