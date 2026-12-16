<p align="center">
  <img src="assets/banner.png" alt="ZeroPart — AI-Native Parametric CAD" width="100%" />
</p>

<h1 align="center">ZeroPart Free</h1>

<p align="center">
  <strong>AI-Native Parametric B-Rep CAD — Built Offline-First for Real Engineering.</strong><br/>
  <em>"The best part is no part."</em>
</p>

<p align="center">
  <a href="https://github.com/zeropartcad/zeropart-free/releases"><img src="https://img.shields.io/github/v/release/zeropartcad/zeropart-free?include_prereleases&label=Download&color=0ea5e9" alt="Download Latest Release" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-ZeroPart%20Free%20(Personal)-22c55e" alt="License" /></a>
  <a href="https://zeropart.dev"><img src="https://img.shields.io/badge/Website-zeropart.dev-111827" alt="Website" /></a>
  <a href="https://x.com/zeropartcad"><img src="https://img.shields.io/badge/X-@zeropartcad-000000" alt="X" /></a>
</p>

---

## Live App Demo

<p align="center">
  <img src="assets/demo.gif" alt="ZeroPart Live Desktop Demo — Claude Code MCP Live CAD Creation + 55-Part FPV Quadcopter Orbit, Explode & Section Cut" width="100%" />
</p>

<p align="center">
  <sub><strong>Live AI → CAD Workflow (100% real ZeroPart desktop capture):</strong> Connected <strong>Claude Code</strong> edits a blank plate via MCP into a verified 7-feature parametric NEMA 17 stepper motor mount live in the viewport (<code>Updated → v2 · 3/3 ✓</code>), followed by a 55-part 5-inch True-X FPV Quadcopter (<code>31/31 checks passed</code>) with real-time 3D orbit, 55-part explode, and cross-section slicing.</sub>
</p>

### Multi-Assembly, Unified 3D MCAD + 2D PCB & Live Kinematics

<p align="center">
  <img src="assets/wow_showcase.gif" alt="ZeroPart Engineering Showcase — 44-Part 1:18 Cybertruck Explode, 58-Part BLDC Motor + 4-Layer Copper 2D PCB, and Live 60fps 20T:40T Spur Gear Meshing" width="100%" />
</p>

<p align="center">
  <sub><strong>Real ZeroPart Desktop Captures (no renders, no mockups):</strong> (1) <strong>44-part 1:18 Multi-Assembly Electric Pickup</strong> (<code>26/26 checks passed</code>) exploding live (<code>0% → 94%</code>) to reveal skateboard battery pack, dual drive units, coilover suspension, glass canopy &amp; LED lightbars · (2) <strong>58-part 24V 5A Finned BLDC Motor + 4-Layer Driver PCB</strong> switching instantaneously from 3D mechatronics to full 4-layer copper routing (<code>F.Cu</code>–<code>In13.Cu</code>, <code>Cross-Probe: On</code>) inside the same CAD window · (3) <strong>20T:40T Involute Spur Gear Reducer</strong> (<code>26/26 ✓</code>) meshing live at 60 fps with Studio Animation Timeline &amp; kinematic curve plots.<br/><em>*Multi-assembly (&gt;15 parts), ECAD PCB routing, and animation studio features shown above are included in ZeroPart Pro / Ultra.</em></sub>
</p>

---

> **Repository Scope:** This public repository distributes official **ZeroPart Free** desktop installers ([Releases](https://github.com/zeropartcad/zeropart-free/releases)), starter CAD designs ([`examples/`](examples/)), engineering prompt templates ([`docs/PROMPT_LIBRARY.md`](docs/PROMPT_LIBRARY.md)), and community issue tracking. ZeroPart's core engine source code is proprietary and maintained privately.

## Download

> **Latest Release — `ZeroPart Free v4.0.4 GA`:** Download the official Windows x64 installer below from [GitHub Releases](https://github.com/zeropartcad/zeropart-free/releases/tag/v4.0.4) (macOS Apple Silicon `.dmg` coming next).

| Platform | Installer | Verification |
|---|---|---|
| **Windows 10 / 11 (x64)** | [`ZeroPart-Free_4.0.4_x64-setup.exe`](https://github.com/zeropartcad/zeropart-free/releases/download/v4.0.4/ZeroPart-Free_4.0.4_x64-setup.exe) · [`ZeroPart-Free_4.0.4_x64_en-US.msi`](https://github.com/zeropartcad/zeropart-free/releases/download/v4.0.4/ZeroPart-Free_4.0.4_x64_en-US.msi) | [`SHA256SUMS-free.txt`](https://github.com/zeropartcad/zeropart-free/releases/download/v4.0.4/SHA256SUMS-free.txt) |
| **macOS (Apple Silicon)** | `ZeroPart-Free_4.0.4_aarch64.dmg` *(Upcoming)* | `SHA256SUMS-free.txt` |

---

## Why ZeroPart?

Most "AI 3D" tools generate hollow meshes that break the moment you try to machine, bolt, or 3D-print them. **ZeroPart** pairs a native parametric B-Rep CAD kernel with a fail-closed Model Context Protocol (MCP) engine so AI coding agents design real, manufacturable geometry — locally on your machine.

- **Real Parametric B-Rep Solids** — Exact faces, holes, fillets, shells, sweeps, revolves, mates, and 2D constrained sketches (`Under` / `Fully Defined` / `Over` color discipline).
- **Fail-Closed Engineering Verification** — ZeroPart refuses to mark designs "done" when parts interfere, float, violate constraints, or skip visual inspection.
- **100% Offline-First & Private** — Your CAD files stay on your local disk. No mandatory cloud upload, no telemetry, no account wall to open your own designs.
- **Data Non-Hostage Guarantee** — Opening, viewing, editing, and saving your `.zeropart` / `.json` designs is **permanently free**, even if you ever downgrade from a paid edition.
- **6-Client MCP Auto-Connect** — One-click setup for **Claude Code**, **Antigravity**, **Codex**, **Grok Build**, **Windsurf**, and **VS Code**.

---

## 60-Second Quickstart

1. **Install** `ZeroPart Free` from [Releases](https://github.com/zeropartcad/zeropart-free/releases) and launch the app.
2. **Connect Your AI (1 Click)** — In the Welcome dialog (or *Settings → AI & MCP*), click **Connect** for your AI client (`Claude Code`, `Antigravity`, `Codex`, `Grok Build`, `Windsurf`, or `VS Code`).
3. **Open a Starter or Prompt** — Open any file in [`examples/`](examples/) (such as [`wall_bracket.json`](examples/wall_bracket.json) or [`hinged_arm.json`](examples/hinged_arm.json)), or paste a prompt from [`docs/PROMPT_LIBRARY.md`](docs/PROMPT_LIBRARY.md) into your AI client.
4. **Pick a Quality Tier** — Choose `Auto` (AI selects the right level) or `L1`–`L3` right in the composer, inspect the live 3D model, and export `.stl` / `.3mf`.

---

## Editions: Free vs Pro vs Ultra vs Team

ZeroPart uses a simple, permanent 4-tier model (no credit card required for `Free`, no expiring trial traps, and **seamless in-place upgrade** sharing `~/.zeropart` settings and `.zeropart` files):

| Capability | **Free** *(This Repo)* | **Pro** | **Ultra** | **Team** |
|---|:---:|:---:|:---:|:---:|
| License & Use | Personal / Non-Commercial | Commercial (up to 2 PCs) | Commercial R&D (up to 3 PCs) | Commercial Per-Seat |
| Open, View, Edit & Save `.zeropart` / `.json` | Always Free | Always Free | Always Free | Always Free |
| Parametric B-Rep Modeling & 2D Sketch DOF | Up to 15 parts | Unlimited (500–5,000+ XLM2/LOD) | Unlimited | Unlimited |
| 6-Client MCP Auto-Connect & Visual Inspection | Included | Included | Included | Included |
| Quality Tiers (`Auto` + Explicit Levels) | `Auto`, `L1`–`L3` | `Auto`, `L1`–`L5` (Production) | `Auto`, `L1`–`L7` (Class-A & Flight) | `Auto`, `L1`–`L7` |
| Exports | Basic STL / 3MF | STEP (AP214/242), UTF-8 DXF, 2D PDF, Slicer 3MF, Gerber, GLB, AR QR, IKEA Manual, HTML Viewer | All Pro + GPU Video Render | All Ultra |
| SW/NX Check-Mate, Rollback, Family Table, DFM & Cost Heatmap | — | Included | Included | Included |
| Static & Thermal `tet10` FEA + Enclosure / Gridfinity / Soft Jaws | — | Included | Included | Included |
| Scan-to-CAD Studio (`.glb`/`.ply`/`.e57`/`.las`, 1-Photo, 2D/3DGS, Broken-Part Heal) | — | — | Included | Included |
| Full Multiphysics (3D CFD-CHT, TPMS Porous, 3D EM/RF, Optics/STOP, Space, MBD Toybox, 3D Monte Carlo Stackup) | — | — | Included | Included |
| Colab GPU Worker Offload & Visual Refinement | — | — | Included | Included |
| Git 3D Red/Green PR Diff, Headless CI, Shared Shop Rules, Team Catalogs & Air-Gapped Offline `.lic` | — | — | — | Included |
| Offline Signed License Grace Period | Permanent Free | 14-Day Offline Grace | 14-Day Offline Grace | 30-Day / Permanent Offline |

Learn more about `Pro`, `Ultra`, and `Team` at **[zeropart.dev](https://zeropart.dev)**.

---

## Included Resources

- **[`examples/`](examples/)** — Ready-to-open parametric designs (`wall_bracket.json`, `hinged_arm.json`, `sensor_box.json`).
- **[`docs/PROMPT_LIBRARY.md`](docs/PROMPT_LIBRARY.md)** — 20 copy-paste engineering prompts across 3D printing, mechanisms, enclosures, reverse engineering, thermal/FEA, and robotics.
- **[`LICENSE`](LICENSE)** / **[`EULA-FREE.txt`](EULA-FREE.txt)** — ZeroPart Free Edition License Agreement (Proprietary EULA) and engineering safety disclaimer.
- **[`PRIVACY.md`](PRIVACY.md)** — Privacy Policy, Local-First Data Handling & Refund Policy ([zeropart.dev/privacy.html](https://zeropart.dev/privacy.html) · [zeropart.dev/refund.html](https://zeropart.dev/refund.html)).
- **[`SECURITY.md`](SECURITY.md)** — Security vulnerability disclosure policy.

---

## Support & Community

- **Bug Reports & Feature Requests:** Open an issue in this repository using the provided templates (attach ZeroPart's 1-click anonymized Diagnostic Bundle `.zip` for fast reproduction).
- **Email:** `support@zeropart.dev` · `hello@zeropart.dev` · `legal@zeropart.dev`
- **X (Twitter):** [@zeropartcad](https://x.com/zeropartcad)
- **Website:** [https://zeropart.dev](https://zeropart.dev)
- **Operator:** ZeroPart (Sole Proprietor: NOH KIJIN · Business Reg. No. `412-70-00680` · 603-ho, 26-21, Dongtanjungsimsangga 2-gil, Dongtan-gu, Hwaseong-si, Gyeonggi-do, Republic of Korea)
