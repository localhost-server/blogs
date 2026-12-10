# Building a Grandmaster-Class Othello Reversi AI App — Entirely on an Android Smartphone

![Othello Reversi AI built natively on Android with Rust and Flutter](./images/hero.jpg)

> **How we engineered a 7.9 MB ad-free Flutter + Rust bitboard Android app, ran 1,600+ AI tournament games, and generated 4,900 mathematically verified endgame puzzles—all compiled natively on a OnePlus 13 with BroCode Linux.**

- **Source Code:** [github.com/localhost-server/othello-reversi-ai](https://github.com/localhost-server/othello-reversi-ai)
- **Download Android APK (7.9 MB, ARM64):** [Othello-Reversi-AI-v1.0.0-arm64.apk](https://github.com/localhost-server/othello-reversi-ai/releases/download/v1.0.0/Othello-Reversi-AI-v1.0.0-arm64.apk)

---

## Why We Built This App

Popular Othello apps like Othello Quest are fun, but they come with intrusive ads, locked study features, limited offline AI analysis, and no built-in way to learn the endgame "butterfly effect" move-by-move with exact numbers. Our goal wasn't to copy an existing app—it was to engineer an **original, completely ad-free, faster, and stronger Othello / Reversi platform** with a real native Rust engine, 4,900 mathematically proven puzzles, and a live in-game AI coach—all built and compiled directly on an Android smartphone.

---

## 1. The Architecture: Flutter Vulkan UI + Native Rust Bitboard FFI

Instead of shipping slow interpreted game logic or bloating the APK with heavy plugins, we built a clean two-layer architecture directly on ARM64 Linux (Ubuntu 24.04 in BroCode Linux on a OnePlus 13 / Snapdragon 8 Elite `SM8750`):

```text
+----------------------------------------------------------------------+
|  Flutter UI (Vulkan Impeller · Portrait Lock · Edge-to-Edge Board)   |
|  • 6 AI Levels (Club -> Unbeatable v1 -> Unbeatable v2)              |
|  • Red Unbeatable v2 AI Assistant (other legal moves stay white)     |
|  • 4,900 Verified Puzzles (14 Tiers) + 1s AI Delay + Undo + Scores   |
+---------------------+---------------------------------+--------------+
                      | dart:ffi (Zero-copy C ABI)      | MethodChannel
                      v                                 v
+----------------------------------------+   +-------------------------+
| Rust Bitboard Engine (cdylib, 16KB ELF)|   | Kotlin MainActivity.kt  |
| libothello_engine.so                   |   | 25-line native bridge   |
| • Branchless Dumb7Fill flips           |   | -> SharedPreferences    |
| • 4-axis exact stable discs            |   +-------------------------+
| • Multi-ProbCut + PVS + Aspiration     |
| • 20-empty Exact / 24-empty WLD Solver |
+----------------------------------------+
```

- **Zero ads, zero trackers, zero CMake bloat:** Replacing `shared_preferences` (which pulled in an x86_64 CMake/JNI dependency) with a 25-line Kotlin `MethodChannel` eliminated build friction and shaved extra native weight.
- **16KB Android Page Alignment:** Configured `.cargo/config.toml` with `-Wl,-z,max-page-size=16384` and verified every `LOAD` segment with `readelf -lW`.

![6 AI Difficulty Levels including both Unbeatable v1 and Unbeatable v2](./images/home-6-levels.png)

---

## 2. Engineering the Rust AI Engine: `Unbeatable v1` → `Unbeatable v2`

Our first engine (**Unbeatable v1**) used 64-bit bitboards, Principal Variation Search (PVS), a Zobrist transposition table, and an 18-empty exact solver. Across a **1,000-game Round-Robin tournament** on all 8 phone cores, v1 finished #1 overall (`278W–109L–13D`, **71.1%**), yet still dropped 12 games to *Club* and 41 games to *Grandmaster*.

We preserved the exact untouched v1 binary as a baseline (`libothello_engine_v1_baseline.so`) and engineered **Unbeatable v2** for strict A/B testing:

1. **Branchless Bitboard Flips (Dumb7Fill):** Replaced directional `while`-loops in `calc_flips` with 6-shift branchless bitboard ops—verified 100% bit-exact against a brute-force reference across 200 simulated games.
2. **Exact 4-Axis Stability & Fixed Potential Mobility:**
   - Fixed a subtle bug where potential mobility masked against an occupied bitboard (`& empty == 0`).
   - Upgraded `stable_discs` to propagate across full rows, columns, main diagonals, and anti-diagonals so edge discs propagate only along their own axis and interior discs require safety in all 4 axes.
3. **Grandmaster Evaluation (`evaluate_unbeatable`):**
   - **Corner-Ownership-Aware 3×3 & Edge+2X Patterns:** Penalizes X-squares (`-320`) and unprotected C-squares (`-165`) next to empty corners, catches 5-disc wing traps (`-130`) and Stoner wedges, and turns C/X-squares into bonuses once you own the corner.
   - **Safe Mobility & Immediate Corner Access:** Separates safe moves from poisoned C/X moves that surrender corners.
   - **4-Quadrant Local Parity + Global Parity** with smooth 3-phase linear interpolation from Opening (negative disc weight for maximum mobility) to Late-Midgame (dominant stability and parity).
4. **2-Stage WLD → Exact Endgame Solver (`24-WLD / 20-Exact`):**
   - Specialized unrolled **`solve_1_empty`**, **`solve_2_empty`**, **`solve_3_empty`**, and **`solve_4_empty`** leaves with zero recursion or TT overhead.
   - Fixed midgame-to-endgame alpha-beta bound propagation so `negamax` passes tight exact disc bounds instead of full `[-65, +65]` windows.
   - Runs a fast Win/Loss/Draw zero-window proof (`[-1, +1]`) up to **24 empties**, then bisects the exact disc difference up to **20 empties**.
5. **Multi-ProbCut (MPC) + Aspiration Windows + 2-Way Depth-Preferred TT:**
   - Selective shallow cutoffs at `depth >= 6`, root aspiration windows, History Heuristic, and a 2-slot bucket TT (depth-preferred + always-replace, hash-salted per evaluator to eliminate cross-pollution).

---

## 3. 500-Game Championship & 100-Game Mirror Benchmarks

We tested **Unbeatable v2** across **500 games** on all 8 Snapdragon 8 Elite cores (`50 balanced 6-ply XOT openings × 2 color swaps = 100 games per opponent`):

| Opponent | **Unbeatable v2** (New) | **Unbeatable v1** (Old) | Improvement |
| :--- | :--- | :--- | :--- |
| **Club (Lv.1)** | **97W – 2L – 1D** (**97.5%**, `+33.50` avg) | 87W – 12L – 1D (87.5%) | **+10.0%** (6× fewer losses) |
| **Advanced (Lv.2)** | **84W – 12L – 4D** (**86.0%**, `+22.38` avg) | 68W – 27L – 5D (70.5%) | **+15.5%** |
| **Master (Lv.3)** | **80W – 20L – 0D** (**80.0%**, `+12.78` avg) | 66W – 29L – 5D (68.5%) | **+11.5%** |
| **Grandmaster (Lv.4)** | **75W – 20L – 5D** (**77.5%**, `+10.26` avg) | 57W – 41L – 2D (58.0%) | **+19.5%** (losses cut >2×) |
| **Unbeatable v1 (Old Lv.5)** | **72W – 24L – 4D** (**74.0%**, `+5.87` avg) | *(v1 got 2,000ms vs v2's 800ms!)* | **~+182 Elo on 2.5× less time** |
| **Total (500 games)** | **408W – 78L – 14D** (**83.0%**, `+16.96` avg) | — | Dominant #1 across every tier |

Both **Unbeatable v1 (Lv.5)** and **Unbeatable v2 (Lv.6)** remain selectable inside the app.

### 100-Game Mirror Match (`Unbeatable v2A vs Unbeatable v2B`)
- **Result:** `v2A: 47W` · `v2B: 46W` · `Draws: 7` (27/100 games decided by ≤4 discs).
- **Standard Start (1,000ms/move):** `v2A (Black) 33 – 31 v2B (White)` — just 2 discs off Othello's theoretical 32–32 draw.
- **Color Balance:** White won `50` vs Black `43` (`7` draws), reflecting Othello's subtle second-mover endgame parity edge.

### Empirical Corner Myth-Busting (500-Game Telemetry)
We logged every single corner capture across all 500 matches:
- **First corner captured:** Won **61.3%** (`298/486`) — a real advantage, yet **38.7%** of winners still overcame losing the first corner through superior mobility!
- **Early corner (≤28 plies):** Occurred only **2 times in 500 games (`0.4%`)** because strong engines avoid giving up mobility via early C/X-squares.
- **More corners at ply 40:** Won **75.9%** (`66/87`).
- **More final corners:** Won **83.1%** (`281/338`).

> **Takeaway:** Winning Othello isn't about racing for an early corner—it's about **owning mobility in the midgame so corners and stable edges fall into your lap in the endgame**.

---

## 4. Watch: Full-HD 3s/Move Match (`Grandmaster vs Unbeatable v2`)

We built a Python + Pillow + FFmpeg renderer generating **1080×1720**, **3-second-per-move** championship replays where every legal option appears as a compact **white dotted circle**, the AI's selected move glows in **gold**, and flipped discs highlight in **cyan** (Unbeatable v2 wins **41–23**):

<video controls playsinline poster="./images/hd-dotted-match.png">
  <source src="./video/gm-vs-unbeatable-v2-3s.mp4" type="video/mp4" />
  Your browser does not support embedded MP4 video—download it <a href="./video/gm-vs-unbeatable-v2-3s.mp4">here</a>.
</video>

---

## 5. Generating 4,900 Mathematically Verified Endgame Puzzles

Our Rust puzzle generator (`rust_engine/src/bin/gen_puzzles.rs`) produces **14 tiers × 350 = 4,900 unique puzzles** (`2` to `12 Empty Squares`) with two strict guarantees:
1. **Zero Duplicates:** Global `HashSet<(u64, u64, i32)>` across all 14 tiers.
2. **Strict Critical-Win Proof:** Every puzzle has at least one exact winning move (`exact_diff > 0`) **and** at least one non-winning refutation (`exact_diff <= 0`) verified by our Rust exact solver—preventing both trivial "every move wins" boards and unwinnable traps.

---

## 6. Cracking the On-Device ARM64 Release APK Pipeline (`258 MB` → `7.9 MB`)

Building a Flutter Android Release APK natively on an ARM64 phone hits three major hurdles—here is how we overcame all three:

1. **x86_64 `aapt2`:** Wrapped with `qemu-x86_64` via `android.aapt2FromMavenOverride`.
2. **Android AOT `gen_snapshot`:**
   - Flutter's `android-arm64-release/linux-x64/gen_snapshot` segfaulted inside `qemu-x86_64` (`MAPERR`), while substituting host `linux-arm64/gen_snapshot` generated an incompatible uncompressed-pointers snapshot that froze at splash.
   - **Fix:** Installed **`box64`** and wrapped `gen_snapshot.x64` (`BOX64_NOBANNER=1 exec box64 ...`), emitting an exact `product ... android compressed-pointers` ARM64 AOT snapshot.
3. **97% Size Reduction (`258 MB` Debug → `7.9 MB` Release):**
   - Symlinked NDK `llvm-strip` / `llvm-objcopy` to native ARM64 `llvm-strip-18` / `llvm-objcopy-18` (shrinking `libflutter.so` from `169.8 MB` to `11.3 MB` raw / `5.4 MB` compressed).
   - Enabled R8 (`isMinifyEnabled = true`, `isShrinkResources = true`), `--obfuscate --split-debug-info`, and `--tree-shake-icons` (99.8% icon font shrink).

```bash
# Exact on-device ARM64 Release APK build command
cd app
ANDROID_HOME=~/android-sdk ANDROID_SDK_ROOT=~/android-sdk \
  bro-boost ~/flutter/bin/flutter build apk --release \
  --target-platform android-arm64 \
  --obfuscate --split-debug-info=build/symbols --tree-shake-icons
```

---

## 7. Real-Time Red AI Assistant & Edge-to-Edge Polish

Every UI detail was iterated live on-device:
- **Red Unbeatable v2 Assistant:** Toggleable **Assistant** button highlighting Unbeatable v2's best move in **red** while all other legal squares stay **white**.
- **Edge-to-Edge Board & Portrait Lock:** Full-width 8×8 grid with compact `A–H` / `1–8` labels touching the borders, zero wasted cell gaps, and strict `portraitUp` lock.
- **Pacing & Butterfly-Effect Practice:** `0.75s` AI turn pacing in `vs Rust AI`, `1.0s` centered `PASS` banner, and in Practice Mode: `1.0s` AI reply pacing, **Undo**, **Retry**, **Next Puzzle** auto-advance, and persistent **Live Butterfly Score Numbers (💡)**.

![In-game Red Unbeatable v2 AI Assistant highlighting best move B8](./images/red-v2-assistant.png)

---

## Links
- **GitHub Repository:** [https://github.com/localhost-server/othello-reversi-ai](https://github.com/localhost-server/othello-reversi-ai)
- **Release APK (v1.0.0, 7.9 MB ARM64):** [Download APK](https://github.com/localhost-server/othello-reversi-ai/releases/download/v1.0.0/Othello-Reversi-AI-v1.0.0-arm64.apk)
