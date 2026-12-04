# OpenGOAL Speedrun Practice Mod & Rhythm Coach (`goal-tempo`)

An all-in-one training environment for *Jak and Daxter: The Precursor Legacy* speedrunning, built on top of the community's **OG-Speedrun-Practice Mod** and expanded with a native, real-time 14-drill input timing evaluator, auditory/visual metronome, pause menu integration, and 3D practice warps (`goal-tempo`).

This project operates directly inside Naughty Dog's custom game kernel and virtual machine heap, leveraging native symbols, cooperative multitasking threads, pause menu overrides, and index-based font color tables.

---

## 🧠 Development & Learning Workflow

This mod is developed with a **learning-first, source-grounded workflow**:
* **Primary Workbench — Gemini Notebook:** All OpenGOAL engine documentation, `jak-project` source files, and speedrunning movement tech tutorials were gathered and organized into a dedicated **Gemini Notebook** knowledge base. Gemini Notebook serves as the primary partner for understanding how GOAL types, processes, sound RPCs, and menu systems work under the hood, connecting every code change directly back to the official OpenGOAL references and speedrunning tutorials.
* **Experimentation — Antigravity:** Briefly experimented with Antigravity for rapid multi-file iteration (such as scaling up to 14 drill presets, `main.gc` shortcut hooks, and 3D practice warps), before refocusing on Gemini Notebook for a more direct, hands-on learning process rather than pure "vibe coding."

---

## 🗺️ Table of Contents
1. [Controls & Hotkeys](#-section-1-controls--hotkeys)
2. [Rhythm Coach & Metronome Architecture (`goal-tempo`)](#-section-2-rhythm-coach--metronome-architecture-goal-tempo)
3. [Authentic HUD Controller Mapping](#-section-3-authentic-hud-controller-mapping)
4. [14-Drill Practice Preset Directory](#-section-4-14-drill-practice-preset-directory)
5. [Standard Daily Boot & REPL Setup](#-section-5-standard-daily-boot--repl-setup)
6. [References & Technical Sources](#-references--technical-sources)

---

## 🎮 Section 1: Controls & Hotkeys

### Rhythm Coach & Practice Warps (`goal-tempo`)
Use these controller and REPL shortcuts to control the Rhythm Coach, switch drills on the fly, and practice tricky setups:

| Input / Shortcut | Action / Effect |
|------------------|-----------------|
| **Hold L2 + R2 + Start** | Direct shortcut (`main.gc`) to open the **Rhythm Coach** pause menu. |
| **Hold L1 + R1 + D-Pad Left / Right** | Cycle through all **14 movement tech drill presets** live in-game. |
| **Hold L1 + R1 + D-Pad Up** | Save your current **3D practice spot** (position & orientation). |
| **Hold L1 + R1 + D-Pad Down** | **Instant warp** back to your saved 3D practice spot. |
| **`Ctrl + O` / `Ctrl + T`** | REPL shortcuts synced with the `trainer-enabled?` pause menu state. |

### Base Speedrun Practice Mod Controls (`OG-Speedrun-Practice`)
The base codebase inherits debugging and practice tools from **OG-Speedrun-Practice**:

| Button Combination | Keyboard Equivalent | Action / Effect |
|--------------------|---------------------|-----------------|
| **Hold L1 + R1 + X** and press **Start** | *Menu Trigger* | Brings up the on-screen speedrunner menu for fast resets and access to custom checkpoints. |
| **Hold L2 + D-Pad Down** | `Ctrl + C` | Set a custom checkpoint at Jak's current position (remembers FlutFlut or Zoomer state). |
| **Hold L2 + D-Pad Up** | `Ctrl + V` | Reset to last selected skip/trick, or to custom checkpoint, whichever was used most recently. |
| **Hold L2 + D-Pad Left** | `1 + Left Arrow` | Get on FlutFlut, or get off FlutFlut/Zoomer if already mounted. |
| **Hold L2 + D-Pad Right** | `1 + Right Arrow` | Get on Zoomer, or get off FlutFlut/Zoomer if already mounted. |

*Note: Ensure **Speedrunner Mode** is toggled to ON in the in-game Miscellaneous Options to enable custom speedrunner inputs.*

---

## 🚀 Section 2: Rhythm Coach & Metronome Architecture (`goal-tempo`)

The **Rhythm Coach** (`goal-tempo`) is a custom multitasking process running at **60 frames per second (300Hz internal engine ticks)**. It evaluates timing accuracy between frame-level state transitions, tracks controller input edges, and triggers synchronized audio/visual cues to build muscle memory.

```
  +-------------------------------------------------------------+
  |                   GOAL Kernel Scheduler                     |
  |  Ticks at 300Hz / Runs Process Loops at 60fps               |
  +------------------------------+------------------------------+
                                 | (Cooperative Yield)
                                 v
  +-------------------------------------------------------------+
  |       tempo-coach-process (1024-Byte Stack + LISP Heap)     |
  |  - Tracks Target States via Pointer: (-> *target* state)    |
  |  - Syncs Live with Pause Menu (*trainer-settings*)          |
  +------------------------------+------------------------------+
                                 | (Visual & Audio Feeds)
                                 v
  +------------------------------+------------------------------+
  |           HUD Buffer         |         Audio Engine         |
  |   *stdcon* & Tips at X=502   |   sound-play-by-name (300Hz) |
  +------------------------------+------------------------------+
```

### 1. Stack-Safe Process & Heap Architecture
* **1024-Byte Process Stack:** Allocates a `1024`-byte stack to `tempo-coach-process` on `*nk-dead-pool*` to prevent kernel stack overflows during complex frame evaluations.
* **Heap-Allocated Process Fields:** Timing timestamps (`*t1*`, `*t2*`, `*t3*`), physical input captures, and beat states are stored as process heap fields (`(-> self field-name)`), avoiding stack frame corruption.

### 2. Pause Menu Integration & Persistent Settings (`progress-pc.gc`)
* **Synced `trainer-settings` Type:** The `trainer-settings` basic type definition is synchronized identically across `progress-pc.gc` and `goal-tempo.gc`, with a resilient config deserializer that recovers safe defaults if settings on disk are invalid.
* **Live Menu Controls:**
  * **Enable Trainer (`on-off`):** Bound with an `on-change` callback (`tempo-on-toggle`) to dynamically start or stop `tempo-coach-process`, synced with REPL shortcuts (`Ctrl + O` / `Ctrl + T`).
  * **Drill Preset (`slider`, `0.0` to `13.0`):** Selects any of the 14 movement tech presets directly from the pause menu.
  * **Target BPM (`slider`):** Adjusts metronome tempo with integer-conversion and divide-by-zero / float-jitter guards in the tick math (`(/ 18000 safe-bpm)`).
  * **Metronome Volume (`slider`):** Scales audio ping volume (`0.0` to `1.0`).

### 3. Context-Aware Buffering & HUD Refinements
* **Double & Multi-Buffered State Detection:** Handles 1-frame grounded uppercut transitions (`target-attack-uppercut` / `target-attack-uppercut-jump`) and landing stick-active variants (`target-hit-ground` / `target-stance` / `target-walk`).
* **Clamped Gap 2 Recovery Window:** Gap 2 tracking is clamped to valid recovery windows (`1–25` frames) to prevent outlier spikes from skewing learned BPM calculations.
* **Non-Overlapping HUD Layout:** Coaching tips are repositioned to `X=502` to eliminate text overlap with the base speedrun mod's on-screen display.

### 4. Dual-Feedback Metronome
* **Visual Metronome:** Renders a real-time bouncing indicator (`*`) across the `*stdcon*` HUD track, alongside live frame-gap measurements, learned BPM, accuracy percentage, and failure diagnostics (e.g., *Input Eaten*, *Combo Dropped*, *Accidental Uppercut*).
* **Acoustic Metronome:** Fires a high-pitched downbeat ping (`money-pickup` sound cue), followed by echoing sub-beat clicks scheduled dynamically to match your fastest clean execution gaps.

---

## 🎨 Section 3: Authentic HUD Controller Mapping

To preserve the authentic look of *Jak and Daxter*, the Rhythm Coach renders color-coded PlayStation controller labels directly onto the native text buffer using OpenGOAL's **Font Color Tables** (`font-h.gc`).

Using the `~[index]L` format escape codes, text formatting maps directly to PlayStation button colors:

| Escape Code | Symbol Rendered | Associated Hardware Key | Color ID / Brand Match |
|-------------|-----------------|-------------------------|------------------------|
| `~24L` | `[Square]` | Lunge / Punch Attack | Pink |
| `~25L` | `[Circle]` | Spin Attack / Glide | Red |
| `~26L` | `[Triangle]` | Goggles / Zoomer Mount | Green |
| `~27L` | `[X]` | Ground Jump / Bounce | Blue |
| `~22L` | `[L1] / [R1]` | Roll / Crouch Bumper | Dark Gray |
| `~0L` | *Reset* | Default Font Color | White |

*Example Implementation in GOAL:*
```goal
(format *stdcon* "Input: ~24L[Square]~0L -> ~27L[X]~0L")
```

---

## 🏋️‍♂️ Section 4: 14-Drill Practice Preset Directory

The Rhythm Coach includes **14 movement tech drill presets**, selectable via the pause menu slider (`0.0`–`13.0`) or live in-game with **`L1 + R1 + Left / Right`**:

| Index | Preset Name | Movement Tech Focus |
|-------|-------------|---------------------|
| **0** | **Punch-Roll-Jump (PRJ)** | Flat-ground lunge cancel (`Square` $\rightarrow$ `L1` $\rightarrow$ `X`) for maximum ground traversal speed. |
| **1** | **Ledge Boosted Jump** | Slow-walk or step off a ledge and execute a late punch-uppercut-spin for massive horizontal distance. |
| **2** | **Extended Uppercut** | Run off a ledge, hold `Square` to delay the uppercut, and tap `X` late followed by `Circle` when Jak faces the camera. |
| **3** | **Extended Roll Jump** | Isolate the `L1` $\rightarrow$ `X` roll-jump timing window for consistent horizontal distance. |
| **4** | **Ledge Uppercut Cancel** | Cancel uppercut recovery at a ledge/geometry boundary while preserving momentum. |
| **5** | **Rolljump High Jump** | Execute a rolljump and tap `X` on the exact frame of landing to chain into a bounce/high jump. |
| **6** | **Ground Pound Rebound** | Dive (`L1` in air) and hold `X` on the exact landing frame to rebound to full high-jump height. |
| **7** | **Double Jump Apex** | Time the second `X` press near the apex of the first jump to maximize total vertical height. |
| **8** | **Goggles Double-Tap** | Rapidly double-tap `Triangle` for **Air Walking (Zoom Walking)** or **Fall Damage / Knockback Cancels**. |
| **9** | **Fast Swimming Cadence** | Maintain peak swim velocity by tapping at the optimal stroke rhythm before Jak decelerates into a drift. |
| **10** | **Quad Jump (Yellow Eco)** | Chain a high/double jump, spin (`Circle`), and mid-air Yellow Eco shot to gain extra vertical elevation. |
| **11** | **Short Punch Cadence (150 BPM)** | Drill rapid back-to-back short punches (`Square` tap) at 150 BPM for tight platform spacing. |
| **12** | **Long Punch Cadence (80 BPM)** | Drill rhythmic extended punches (`Square` hold) at 80 BPM for controlled half-rolljump spacing. |
| **13** | **Water Hopping (Blue Eco)** | Time rapid `X` taps at water surface contact while powered by Blue Eco for high-speed water skips. |

---

## 🏃‍♂️ Section 5: Standard Daily Boot & REPL Setup

Because OpenGOAL uses a stateful compiler, the game's core type definitions and `GAME.CGO` must be booted before loading `goal-tempo.gc`.

### 1. Configure Your Personal Profile (`goal_src/user/poly/`)
* **`goal_src/user/user.txt`** — Contains: `poly`
* **`goal_src/user/poly/user.gc`** — *(Keep empty to avoid offline load race conditions)*
* **`goal_src/user/poly/startup.gc`** — Automates compile and load order once `GAME.CGO` is booted:
  ```goal
  (mi)                    ;; 1. Rebuild modified GOAL targets & text assets
  (lt)                    ;; 2. Connect REPL listener to running game client
  ;; og:run-below-on-listen
  (ml "goal_src/user/poly/goal-tempo.gc") ;; 3. Compile & load Rhythm Coach after connecting
  (tempo-start)           ;; 4. Start the coach HUD & background process
  ```

### 2. Boot Protocol
1. **Launch the Game Client (Terminal 1):**
   ```bash
   task boot-game
   ```
   *(Use `task boot-game` rather than `task run-game` so `GAME.CGO` and global memory pools are loaded before `startup.gc` runs.)*
2. **Start the Stateful REPL (Terminal 2):**
   ```bash
   task repl
   ```
   *The REPL connects to the running game, rebuilds any modified `.gc` targets, loads `goal-tempo.gc`, binds the pause menu, and launches the Rhythm Coach.*

---

## 📚 References & Technical Sources

All implementation details, engine types, and movement tech breakdowns are grounded in the gathered OpenGOAL documentation, `jak-project` source code, and speedrunning tutorials:

1. **[OpenGOAL Official Docs](https://opengoal.dev/docs/reference/language_basics)** — Language Basics, Type System, Method System, Process & State, Reader, Standard Library, GOOS, Font Color Tables, In-game Settings.
2. **[OpenGOAL Modding Examples](https://opengoal.dev/docs/developing/modding_examples/appendix)** — Appendix, Blindfold Assist (`cpad-hold?`, `runs-every-frame`), Checkpoint Randomizer (`progress-pc.gc` menu patterns, settings serialization).
3. **[OpenGOAL Source Docs & `jak-project`](https://github.com/open-goal/jak-project)** — `main.gc`, `progress-h.gc`, `progress-pc.gc`, `text-h.gc`, `pad.gc`, `gsound.gc`, `font-h.gc`, `font.gc`, `logic-target.gc`, `hud.gc`, `debug.gc`, `timer.gc`.
4. **[OG-Speedrun-Practice](https://github.com/OpenGOAL-Mods/OG-Speedrun-Practice)** & **[OG-Mod-Base](https://github.com/OpenGOAL-Mods/OG-Mod-Base)** — Base practice mod hotkeys, custom checkpoints, and mod scaffolding.
5. **Speedrunning Movement Tech References** — *Jak and Daxter Tutorial: The Basics* (Billbraid), *Jak and Daxter - Movement tech tutorial* (hsblue), and the *Jak Master Knowledge Base*.
