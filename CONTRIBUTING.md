# Contributing to PincerEngine

Thanks for your interest in PincerEngine. This is a small hobby and learning project written in **Blood** (pre-alpha), so keep changes clear, minimal, and easy to read.

## Prerequisites

- Blood **`0.0.25`** (pinned in `package.blood`)
- Clang 16+
- On Linux: `wgpu-native` v29 installed under `/usr/local` (see [README.md](README.md#setup))

## Workflow

1. Create a branch from `main`.
2. Keep the simulation deterministic:
   - Use integer / fixed-point math (`FX_SCALE = 256`) in `src/engine/sim/`.
   - Use `@overflow(wrap)` only in RNG and hashing helpers.
   - Route all player and AI actions through commands (`Command` / `GameCommand`).
   - Do not import UI or I/O into `src/engine/sim/`.
3. Keep formatting consistent with `.editorconfig` (UTF-8, LF, 4-space indentation).
4. Add SPDX headers to new `.blood` files:
   ```text
   // SPDX-License-Identifier: GPL-3.0-or-later
   // Copyright (C) 2026 Nouridin Elhofy
   ```
5. Run checks before opening a pull request:
   ```sh
   blood check
   blood test
   blood run --release pincer.main -- --replay replays/demo_match.pincer-replay --headless
   ```
6. If a change intentionally modifies simulation behavior, explain why and note that the regression replay hash changed.

## License

By contributing to PincerEngine, you agree that your contributions will be licensed under **GPL-3.0-or-later**.
