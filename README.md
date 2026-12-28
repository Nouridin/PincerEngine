# PincerEngine

A small 2D deterministic real-time strategy engine written in [Blood](https://github.com/anomalyco/blood), bundled with a minimal RTS demo game (gather, build, train, fight, and beat a simple AI).

> **Status:** Early hobby and learning project. **Blood is pre-alpha** (`0.0.25`, no backward-compatibility guarantees before 1.0). Expect rough edges.

## Tested Platforms

- **Linux x86-64** (Wayland/X11) with Clang 21.1.8, Blood `0.0.25`, and `wgpu-native` `v29.0.1.1`.
- macOS and Windows have **not** been tested yet.

## Setup

1. Install **Blood `0.0.25`** (pinned in [package.blood](package.blood)) following the [Blood installation instructions](https://github.com/anomalyco/blood#get-started).
2. On Linux, install **`wgpu-native` v29** (`webgpu/webgpu.h`, `webgpu/wgpu.h`, and `libwgpu_native.so`) under `/usr/local` so Blood's `pkg/ui` backend compiles with WebGPU support:
   ```sh
   mkdir -p /tmp/wgpu-native && \
   curl -fsSL "https://github.com/gfx-rs/wgpu-native/releases/download/v29.0.1.1/wgpu-linux-x86_64-release.zip" -o /tmp/wgpu.zip && \
   unzip -qo /tmp/wgpu.zip -d /tmp/wgpu-native && \
   sudo mkdir -p /usr/local/include/webgpu /usr/local/lib && \
   sudo cp /tmp/wgpu-native/include/webgpu/*.h /usr/local/include/webgpu/ && \
   sudo cp /tmp/wgpu-native/lib/libwgpu_native.* /usr/local/lib/ && \
   sudo ldconfig && \
   rm -rf /tmp/wgpu-native /tmp/wgpu.zip
   ```
   *(Installing into a user-local directory like `~/.local/wgpu-native` with a `BLOOD_CC` wrapper is currently rejected by Blood's external-package depfile check.)*

## Run & Test

```sh
# Typecheck and ownership check
blood check

# Run unit, determinism, pathfinding, and replay regression tests
blood test

# Play the demo RTS game vs the simple AI
blood run --release pincer.main

# Watch AI vs AI in the GPU window
blood run --release pincer.main -- --demo-ai

# Other modes
blood run --release pincer.main -- --window-only               # Minimal GPU window
blood run --release pincer.main -- --bench-m1 --frames 180     # 2,000 moving squares (vsync capped at 60 FPS)
blood run --release pincer.main -- --m4                        # Squad box-select & move sandbox
blood run --release pincer.main -- --bench-m5 --frames 600     # 200 units navigating around walls
blood run --release pincer.main -- --bench-combat --frames 300 # Headless 1,000-unit combat benchmark
```

## CI

GitHub Actions ([.github/workflows/ci.yml](.github/workflows/ci.yml)) pins Blood `0.0.25` and runs `blood check` and `blood test` (which includes the `replays/demo_match.pincer-replay` regression test). `wgpu-native` is not installed in CI.

## Benchmarks (Linux x86-64, `--release`)

1,000-unit combat benchmark (`--bench-combat --frames 300`, seed `2026`, `351` alive at tick 300, hash `16632699022510721621`):

| Version | Median tick (3 runs) | Worst tick (3 runs) |
|---|---:|---:|
| Linear ID lookups | `2101 us` (`2100`/`2108`/`2101`) | `3454 us` (`3229`/`3454`/`3354`) |
| Derived `Map` ID indexes | `2083 us` (`2061`/`2115`/`2083`) | `3478 us` (`2807`/`3478`/`2873`) |

Indexed lookups barely moved the needle (~1%) because the real combat cost is the `O(N²)` target-scanning loop in `game_update_combat` (tracked under Item 8).

## Controls (Demo Game)

| Input | Action |
|---|---|
| Left-drag / click | Box-select or pick player units (outside minimap) |
| Left-click / drag on minimap | Jump / pan camera without changing selection or issuing orders |
| Right-click | Move selected units in formation, or gather if clicking a gold node (clears order queue) |
| `Shift` + Right-click | Queue move order (`MOVE_Q`) in formation |
| `Ctrl` + `1`–`9` | Assign current selection to control group 1–9 |
| `1`–`9` | Recall control group 1–9 (prunes dead units) |
| `Space` | Toggle pause (orders issued while paused apply and record on resume) |
| `[` / `]` (or `,` / `.`) | Slower / faster speed (`0.5x`, `1x`, `2x`, `4x`; fixed `60 Hz` tick size unchanged) |
| `B` | Build a Barracks near the player Depot (`80g`) |
| `T` | Train a Soldier at the Barracks (`50g`) |
| `G` | Train a Worker at the Depot (`40g`) |
| `X` | Stop selected units (clears order queue) |
| `WASD` / Arrow keys | Pan camera |
| Mouse wheel (or `+` / `-`) | Zoom camera (cursor-anchored) |
| `Esc` | Quit |

## Replays

Replays are plain-text `.pincer-replay` files recording the format version, Blood version, seed, setup name, map size, starting gold, every command with its tick, and per-tick `game_hash` checkpoints (`hash_interval = 1` by default). Recording streams to disk and flushes with `SyncMode.Ordered` each tick; a replay missing `END` still verifies up to its last complete checkpoint.

```sh
# Record a live match
blood run --release pincer.main -- --record match.pincer-replay

# Record a headless AI-vs-AI match
blood run --release pincer.main -- --record match.pincer-replay --headless [--frames N]

# Verify headlessly (exits non-zero and prints the first differing tick on mismatch)
blood run --release pincer.main -- --replay replays/demo_match.pincer-replay --headless

# Play back visually in the GPU window while verifying every tick
blood run --release pincer.main -- --replay replays/demo_match.pincer-replay
```

Two 180-tick regression recordings are tracked:
- [replays/demo_match.pincer-replay](replays/demo_match.pincer-replay) (original match, hash unchanged)
- [replays/queued_orders.pincer-replay](replays/queued_orders.pincer-replay) (chained `MOVE_Q` queued orders)

## Architecture

```text
src/
├── engine/
│   ├── sim/        Fixed-timestep deterministic world, tile map, BFS flow field, RNG, FNV-1a hash
│   ├── render/     Orthographic camera, culling helpers, backend-independent types, M1 benchmark math
│   └── input/      Selection box, click picking, formation move emitter
├── demo/
│   ├── rules.blood       Demo RTS rules (economy, buildings, combat, win/loss, game_hash)
│   ├── ai.blood          Simple deterministic AI issuing the same GameCommand values as the player
│   ├── replay.blood      Plain-text replay writer/decoder/verifier for the demo game
│   ├── ui_world.blood    pkg/ui GPU renderer for M4/M5 and the demo game
│   └── app.blood         CLI entrypoint, window loop, recording/replay wiring
└── tests/          Headless unit, determinism, pathfinding, and replay regression tests
```

### Known Coupling (Planned Refactors)

- `src/demo/replay.blood` currently serializes demo-specific commands (`GATHER`, `BUILD`, `TRAIN`) and calls `demo_new`/`game_hash`.
- `src/demo/ui_world.blood` contains both the generic `MapViewState` (M4/M5) and demo-specific `GameViewState` (M6).
- `src/engine/sim/types.blood` currently defines `Faction` (`Player`, `Enemy`) and `UnitKind` (`Worker`, `Soldier`).
- `src/demo/app.blood` hosts both the engine benchmark modes (`--bench-m1`, `--m4`, `--bench-m5`) and the demo game loop.

## Roadmap (Plans Only)

Not yet implemented:

- Generic engine command/replay serialization decoupled from the demo game.
- Building training queues and construction time.
- Additional unit types and attack-move orders.
- Out of scope for now: networking, sound, 3D, and a map editor.

## License

PincerEngine is licensed under **GPL-3.0-or-later**. See [LICENSE](LICENSE) and [THIRD_PARTY.md](THIRD_PARTY.md).
# PincerEngine
