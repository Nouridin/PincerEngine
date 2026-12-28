# Third-Party Licenses

PincerEngine itself is licensed under the **GNU General Public License v3.0 or later** (`GPL-3.0-or-later`). See [LICENSE](LICENSE) for the full text.

The following external software is used at build or runtime (not vendored in this repository):

| Component | Version / Source | License | Role |
|---|---|---|---|
| **Blood compiler & standard library** | `0.0.25` — <https://github.com/anomalyco/blood> | MIT License (Copyright © 2026 Anomaly) | Language toolchain and stdlib |
| **Blood first-party packages** (`ui`, `abi`, `color`, `gpu`, `motion`, `ui.authority`, `ui.doc`, `ui.handoff`, `ui.render_plan`, `ui.tokens`) | `0.1.0` — `https://github.com/anomalyco/blood.git` (pinned in [package.lock](package.lock)) | MIT License (Copyright © 2026 Anomaly) | Native GPU windowing, batched drawing, and input |
| **`wgpu-native`** | `v29.0.1.1` — <https://github.com/gfx-rs/wgpu-native> | MIT OR Apache-2.0 | WebGPU backend linked dynamically by `pkg/ui` on Linux |

## Assets

This repository contains no third-party art, audio, or font assets. All visuals are rendered procedurally as colored rectangles, and UI text uses the host system font through `pkg/ui`.
