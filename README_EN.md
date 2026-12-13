<div align="center">

# DepthBridge Studio

### Click any RGB pixel, inspect its 3D coordinates, and validate camera-to-robot calibration error

Local-first RGB-D measurement & calibration workbench · Intel RealSense D435 first

[![Verification](https://github.com/XiaoMa-77/depthbridge-studio/actions/workflows/ci.yml/badge.svg)](https://github.com/XiaoMa-77/depthbridge-studio/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/XiaoMa-77/depthbridge-studio)](https://github.com/XiaoMa-77/depthbridge-studio/releases)
![Python](https://img.shields.io/badge/Python-3.10%2B-3555e8)
![License](https://img.shields.io/badge/License-MIT-1d2028)

[中文](README.md) · [English](README_EN.md) · [Quick Start](#quick-start) · [Workflow](#workflow) · [Architecture](#architecture) · [Design](DESIGN.md) · [Changelog](CHANGELOG.md)

</div>

![DepthBridge Studio 0.2: live D435 RGB, point cloud, and camera XYZ](docs/images/workbench.png)

<p align="center"><sub>Captured with a fixed Intel RealSense D435. Base coordinates remain uncalibrated until solved; camera XYZ comes directly from the live depth frame.</sub></p>

DepthBridge Studio unifies RGB-D capture, pixel picking, 3D point-cloud inspection, camera-to-robot rigid transform fitting, and independent positioning-error validation inside a local browser workbench. Everything — UI, fonts, Canvas point cloud, and geometry math — runs locally with zero external services or CDN calls.

## Try Without a Camera

Install the base package (no RealSense SDK required) and open the built-in synthetic RGB-D scene from **Data & Samples**:

```bash
python -m pip install -e .
python -m depthbridge
```

Session imports validate schema integrity, source provenance, and preview offsets before replacing state, keeping calibration strictly bound to its active data source.

<details>
<summary>Depth view & appearance preferences</summary>

![RealSense D435 depth visualization colored by adaptive frame range](docs/images/depth.png)

![Appearance and motion settings](docs/images/appearance.png)

</details>

## Quick Start

Python **3.12 x64** recommended. On Windows PowerShell:

```powershell
.\setup.ps1
.\start.ps1
```

Or install manually with Intel RealSense support:

```bash
python3.12 -m venv .venv
.venv/bin/python -m pip install -e ".[realsense]"
.venv/bin/python -m depthbridge
# List connected RealSense devices
.venv/bin/python -m depthbridge --devices
```

Open **http://127.0.0.1:8765** (`--port 8766` to change port, `--no-browser` to skip auto-open).

## Workflow

| Step | Action | Output |
| --- | --- | --- |
| **01 · Acquire & Measure** | Connect D435 (or load RGB-D ZIP / synthetic scene), click target pixel | Freezes displayed frame; inspects optical depth Z, camera XYZ, neighborhood validity, and synced point cloud |
| **02 · Calibrate** | Record camera XYZ paired with measured robot TCP base coordinates (4+ non-collinear points, 8–12 recommended) | Rigid transform `T_base_from_camera`, residual errors, and per-point table |
| **03 · Validate** | Measure held-out physical points not used during fitting | 3D Euclidean error, RMS, max error, and CSV export |
| **04 · Export & Reproduce** | Save session JSON, calibration JSON, PLY point cloud, and RGB-D ZIP | Traceable frames, timestamps, transform snapshots, and raw captures |

Shortcuts: `Space` live preview / pause · `C` capture frame · `?` help · `Esc` close modal.

## Architecture & Geometry

![Layered local architecture](docs/diagrams/architecture.svg)

![Coordinate transform pipeline](docs/diagrams/coordinates.svg)

```text
p_base = R @ p_camera + t
T_base_from_camera = [[R, t], [0, 0, 0, 1]]
```

- Internal geometry, JSON, and translations use **meters (m)**; UI readouts and errors display in **millimeters (mm)**.
- Column-vector convention with explicit `T_target_from_source` naming; rigid fitting introduces no scale factor and never silently drops outliers.
- Frame-atomic clicking (`frame_id` + `capture_key` verified against an 8-frame server cache; stale requests return HTTP 409):

![Frame consistency pipeline](docs/diagrams/frame-consistency.svg)

### Synthetic Calibration & Independent Validation Example

![Synthetic 5-point calibration fit](docs/images/calibration.png)

![Synthetic held-out validation point showing intentional 3 mm offset](docs/images/validation.png)

## Testing & Verification

**45 automated offline tests passing with 89% Python coverage**, plus Playwright/Edge browser workflow checks across 1280 / 900 / 390 px viewports and wheel/sdist packaging checks:

```bash
python -m pip install -e ".[dev]"
python -m pytest --cov=depthbridge --cov-report=term-missing
python -m ruff check src tests scripts
python -m build
python scripts/check_distribution.py
# Or run one-command offline verification (add --browser for UI checks):
bash scripts/verify.sh
```

## License

Code is licensed under the [MIT License](LICENSE) © 2026 XiaoMa-77. Bundled font subsets (Noto Sans SC, Manrope, IBM Plex Mono) retain their SIL OFL licenses inside `src/depthbridge/static/fonts/`.
