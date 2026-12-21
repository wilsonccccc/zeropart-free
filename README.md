<p align="center">
  <img src="assets/banner.png" alt="ZeroPart — Local-First AI-Native Parametric B-Rep CAD" width="100%" />
</p>

<h1 align="center">ZeroPart Free</h1>
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-zeropartcad-zeropart-free-5f8bef65/badge.svg)](https://www.tensorblock.co/mcp/servers/github-zeropartcad-zeropart-free-5f8bef65)


<p align="center">
  <strong>Local-First AI-Native Parametric B-Rep CAD (SMLib 1.0.2) — Converged <code>tet10</code> FEA, CNC DFM, Flat-Plate DXF &amp; 4-Layer ECAD over Local MCP / ACP.</strong><br/>
  <em>"The best part is no part."</em>
</p>

<p align="center">
  <a href="https://github.com/zeropartcad/zeropart-free/releases"><img src="https://img.shields.io/github/v/release/zeropartcad/zeropart-free?include_prereleases&label=Download&color=0ea5e9" alt="Download Latest Release" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-ZeroPart%20Free%20(Personal)-22c55e" alt="License" /></a>
  <a href="https://zeropart.dev"><img src="https://img.shields.io/badge/Website-zeropart.dev-111827" alt="Website" /></a>
  <a href="https://zeropart.dev/benchmarks"><img src="https://img.shields.io/badge/Benchmarks-zeropart.dev%2Fbenchmarks-6366f1" alt="Benchmarks" /></a>
  <a href="https://zeropart.dev/tools"><img src="https://img.shields.io/badge/Free%20Web%20Tools-zeropart.dev%2Ftools-0d9488" alt="Free Web Tools" /></a>
  <a href="https://x.com/zeropartcad"><img src="https://img.shields.io/badge/X-@zeropartcad-000000" alt="X" /></a>
</p>

**ZeroPart** (engine milestone **v4.0.9 GA**) is a **100% local-first, AI-native parametric B-Rep CAD desktop environment** powered by the **SMLib 1.0.2** solid modeling kernel, converged quadratic **`tet10` FEA**, CNC DFM, flat-plate DXF verification, and 4-layer ECAD PCB routing. Connect your own AI coding agent over local **MCP**, **CLI Terminal 2.0**, or **Native ACP** with **0% AI token markup**, zero cloud CAD uploads, and a permanent **Data Non-Hostage Guarantee** — opening, viewing, editing, and saving your `.zeropart` / `.json` designs stays free forever.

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

> **Repository Scope:** This public repository distributes official **ZeroPart Free** desktop installers ([Releases](https://github.com/zeropartcad/zeropart-free/releases)), the MCP Server Registry descriptor ([`server.json`](server.json)), starter CAD designs ([`examples/`](examples/)), engineering prompt templates ([`docs/PROMPT_LIBRARY.md`](docs/PROMPT_LIBRARY.md)), and community issue tracking. ZeroPart's core engine source code is proprietary and maintained privately.

## Download

> **Latest Public Free Installer — `ZeroPart Free v4.0.4 GA`** *(Engine milestone: `v4.0.9 GA`)*: Download the official Windows x64 installer below from [GitHub Releases](https://github.com/zeropartcad/zeropart-free/releases/tag/v4.0.4) (macOS Apple Silicon `.dmg` coming next).

| Platform | Installer | Verification |
|---|---|---|
| **Windows 10 / 11 (x64)** | [`ZeroPart-Free_4.0.4_x64-setup.exe`](https://github.com/zeropartcad/zeropart-free/releases/download/v4.0.4/ZeroPart-Free_4.0.4_x64-setup.exe) · [`ZeroPart-Free_4.0.4_x64_en-US.msi`](https://github.com/zeropartcad/zeropart-free/releases/download/v4.0.4/ZeroPart-Free_4.0.4_x64_en-US.msi) | [`SHA256SUMS-free.txt`](https://github.com/zeropartcad/zeropart-free/releases/download/v4.0.4/SHA256SUMS-free.txt) |
| **macOS (Apple Silicon)** | `ZeroPart-Free_4.0.4_aarch64.dmg` *(Upcoming)* | `SHA256SUMS-free.txt` |

### Package Managers (Windows)

- **Scoop:**
  ```powershell
  scoop bucket add zeropart https://github.com/zeropartcad/scoop-bucket && scoop install zeropart/zeropart-free
  ```
- **WinGet:** Submission tracked at [`microsoft/winget-pkgs` PR #509044](https://github.com/microsoft/winget-pkgs/pull/509044).

---

## Why ZeroPart?

Most "AI 3D" tools generate hollow polygon meshes that fail the moment you try to machine, thread, bolt, or 3D-print them. **ZeroPart** pairs a native **SMLib 1.0.2** parametric B-Rep CAD kernel with a fail-closed local MCP / ACP engine so AI coding agents design real, manufacturable geometry directly on your workstation.

- **Real Parametric B-Rep Solids (SMLib 1.0.2)** — Exact analytic faces, holes, fillets, shells, sweeps, revolves, assembly mates, and 2D constrained sketches (`Under` / `Fully Defined` / `Over` color discipline).
- **Fail-Closed Engineering Verification** — ZeroPart refuses to mark a design `done` when parts interfere, float, violate constraints, fail fillet/boolean topology checks, or skip multi-angle visual inspection.
- **100% Local-First & 0% AI Token Markup** — Your CAD files stay on your local disk. Bring your own AI subscription or local CLI agent with zero token reselling, zero mandatory cloud CAD uploads, and no account wall to open your designs.
- **Data Non-Hostage Guarantee** — Opening, viewing, editing, and saving your `.zeropart` / `.json` designs is **permanently free**, even if you ever downgrade from a paid edition.
- **8-Agent Local MCP, CLI Terminal 2.0 & Native ACP** — One-click auto-attach for 8 AI coding agents plus a lightweight `21`-tool local stdio MCP bridge (`xl-mcp`, `< 25 KB` `tools/list` payload with on-demand `command.schema`).

---

## 8-Agent Local MCP, CLI Terminal 2.0 & Native ACP

ZeroPart ships with a bundled local stdio MCP bridge (**`xl-mcp`**), **CLI Terminal 2.0**, and **Native ACP** support, with one-click setup from the ZeroPart Home screen (or *Settings → AI & MCP*) for all 8 supported agents:

- **Claude Code**
- **Codex CLI**
- **Antigravity CLI**
- **OpenCode**
- **Gemini CLI**
- **Grok Build**
- **Windsurf**
- **VS Code**

### Copyable `.mcp.json` Quickstart

To connect any MCP-compatible coding agent manually, add the following to your project or user `.mcp.json` (see also [`server.json`](server.json) / [zeropart.dev/server.json](https://zeropart.dev/server.json)):

```json
{
  "mcpServers": {
    "zeropart-cad": {
      "command": "xl-mcp",
      "args": ["--stdio"]
    }
  }
}
```

### 60-Second Quickstart

1. **Install** `ZeroPart Free` from [Releases](https://github.com/zeropartcad/zeropart-free/releases) (or via Scoop) and launch the app.
2. **Connect Your AI (1 Click)** — In the Welcome dialog (or *Settings → AI & MCP*), click **Connect** for your AI agent (`Claude Code`, `Codex CLI`, `Antigravity CLI`, `OpenCode`, `Gemini CLI`, `Grok Build`, `Windsurf`, or `VS Code`), or drop in the `.mcp.json` snippet above.
3. **Open a Starter or Prompt** — Open any file in [`examples/`](examples/) (such as [`wall_bracket.json`](examples/wall_bracket.json), [`hinged_arm.json`](examples/hinged_arm.json), or [`sensor_box.json`](examples/sensor_box.json)), or paste a prompt from [`docs/PROMPT_LIBRARY.md`](docs/PROMPT_LIBRARY.md) into your AI client.
4. **Pick a Quality Tier** — Choose `Auto` (AI selects the right level) or `L1`–`L3` right in the composer, inspect the live 3D model, and export `.stl` / `.3mf` / `.obj`.

---

## Verified Flagship Local Benchmarks (v4.0.9)

All benchmark runs execute **100% locally** against the SMLib 1.0.2 B-Rep kernel and built-in solvers — no mocked renders, no cloud shortcuts. Full reproduction harnesses and JSON artifacts are published in [**`zeropartcad/ai-cad-benchmark`**](https://github.com/zeropartcad/ai-cad-benchmark) and documented at **[zeropart.dev/benchmarks](https://zeropart.dev/benchmarks)**.

| Flagship Assembly | Verification | Key Local Engineering Metrics |
|---|:---:|---|
| **6-Part Drone Motor** | `51/51 ✓` | Parametric stator, rotor bell, shaft, bearings & mounting clearances verified end-to-end |
| **5 kN Rocket Chamber** | `4/4 ✓` | `2,400 W` coupled thermal/structural analysis on regeneratively cooled B-Rep chamber |
| **FSAE Upright** | `4/4 ✓` | `75,531` quadratic `tet10` elements · `53.37 MPa` peak von Mises stress converged locally |
| **Radial Engine** | `5/5 ✓` | `5.458 kg` multi-part B-Rep assembly mass & kinematic clearance check |
| **58-Part BLDC + 4-Layer PCB** | `74/74 ✓` | `792.7 g` unified 3D MCAD + 4-layer copper ECAD cross-probed assembly |
| **150 W Gyroid TPMS** | Verified | `918k` triangles bionic gyroid lattice heatsink generated & validated locally |

### v4.0.9 Engine Performance & Accuracy Gains

- **Fillet Refusal Turnaround:** **`168 s → 34.6 s`** (`4.85×` faster fail-closed topological refusal and recovery).
- **24-Part STEP MCP Response Payload:** **`391 KB → 4.9 KB`** (`79.8×` context reduction via compact structured MCP payloads).
- **Flat-Plate DXF Geometric Cross-Check:** **`< 0.01 mm²`** area delta verified between 3D B-Rep face projection and exported CNC flat-plate DXF contours.

Explore full benchmark methodology, logs, and interactive comparisons at **[zeropart.dev/benchmarks](https://zeropart.dev/benchmarks)** and **[github.com/zeropartcad/ai-cad-benchmark](https://github.com/zeropartcad/ai-cad-benchmark)**.

---

## Editions: Free ($0) vs Pro ($39/mo) vs Ultra ($119/mo) vs Team ($149/seat/mo)

ZeroPart uses a transparent, permanent 4-tier model (no credit card required for `Free`, no expiring trial traps, **0% AI token markup**, and **seamless in-place upgrade** sharing `~/.zeropart` settings and `.zeropart` files). Full details on **[zeropart.dev/pricing](https://zeropart.dev/pricing)**.

| Capability | **Free (`$0`)** *(This Repo)* | **Pro (`$39/mo`)** | **Ultra (`$119/mo`)** | **Team (`$149/seat/mo`)** |
|---|:---:|:---:|:---:|:---:|
| **License & Use** | Personal / Non-Commercial | Commercial (up to 2 PCs) | Commercial R&D (up to 3 PCs) | Commercial Per-Seat |
| **Open, View, Edit & Save `.zeropart` / `.json`** | Always Free | Always Free | Always Free | Always Free |
| **Parametric B-Rep Modeling (SMLib 1.0.2)** | Up to 15 parts | Unlimited parts | Unlimited parts | Unlimited parts |
| **8-Agent Local MCP, CLI 2.0 & Native ACP** | Included | Included | Included | Included |
| **Engineering Know-How** | Built-in Core Know-How | All 12 + Custom Living Know-How | All 12 + Custom Living Know-How | Shared Shop DFM / Team Know-How |
| **Quality Tiers (`Auto` + Explicit Levels)** | `Auto`, `L1`–`L3` | `Auto`, `L1`–`L5` | `Auto`, `L1`–`L7` | `Auto`, `L1`–`L7` |
| **Exports** | STL / 3MF / OBJ | STEP, Flat-Plate DXF, PDF GD&T, 4-Layer Gerber, Slicer 3MF, GLB, HTML Viewer | All Pro + GPU Render / URDF / PX4 | All Ultra |
| **Simulation, DFM & Authoring** | — | `tet10` FEA, CNC Milling/Router/Lathe DFM, AI Ghost Cursor, Starlark DSL, 18 signed L4 crates | All Pro | All Ultra |
| **Invention Lab, Multiphysics & Robotics** | — | — | Autonomous Invention Lab (MAP-Elites + TRIZ), Role-DAG, Atelier, Scan-to-CAD, Bionic TPMS, CFD / EMAG / Optics / Space / 5-Axis CAM, URDF / PX4, GPU Offload | All Ultra |
| **Team Collaboration, CI & Air-Gapped Security** | — | — | — | Git 3D PR Diff, Headless CI, Shared Shop DFM / Team Know-How, Private Signed Crates, ECO / AVL, PE Flight Proofs |
| **Offline Signed License Grace Period** | Permanent Free | 14-Day Offline Grace | 14-Day Offline Grace | Air-Gapped `.lic` (30-Day Grace) |

Compare editions and annual plans at **[zeropart.dev/pricing](https://zeropart.dev/pricing)**.

---

## Guides, Comparisons & Free Browser CAD Tools

### Engineering & AI CAD Guides

- **[All Guides](https://zeropart.dev/guides)** — Workflows for AI-native local parametric CAD, FEA, and manufacturing export.
- **[Claude Code + ZeroPart CAD](https://zeropart.dev/guides/claude-code-cad)** — End-to-end local MCP parametric modeling with Claude Code.
- **[Codex CLI, Gemini CLI & OpenCode CAD](https://zeropart.dev/guides/codex-gemini-opencode-cad)** — Multi-agent terminal CAD automation over local MCP & ACP.
- **[Text-to-STEP Parametric B-Rep](https://zeropart.dev/guides/text-to-step-brep)** — Why analytic B-Rep STEP solids beat mesh generators for CNC and injection molding.
- **[AI Flat-Plate CNC DXF Workflow](https://zeropart.dev/guides/ai-flat-plate-cnc-dxf)** — Verified `< 0.01 mm²` 2D profile projection for laser, waterjet, and CNC routers.
- **[Local Offline CAD & `tet10` FEA](https://zeropart.dev/guides/local-offline-cad-fea)** — Air-gapped structural and thermal validation without cloud queues.

### Free Browser CAD & Manufacturing Tools (No Sign-Up)

- **[All Free Web Tools](https://zeropart.dev/tools)** — Zero-upload browser utilities running locally in your browser:
  - **[DXF Inspector](https://zeropart.dev/tools/dxf-inspector)** — Inspect flat-plate DXF contours, closed loops, layers, and bounding dimensions.
  - **[STL Mesh Checker](https://zeropart.dev/tools/stl-mesh-checker)** — Check watertightness, manifold edges, volume, and print bounding boxes.
  - **[ISO Thread Calculator](https://zeropart.dev/tools/iso-thread-calculator)** — Metric ISO tap drill, clearance hole, and pitch geometry lookup.
  - **[CNC DFM Calculator](https://zeropart.dev/tools/cnc-dfm-calculator)** — Pocket depth-to-radius ratios, wall thickness, and tool reach sanity checks.

### Comparisons, Benchmarks & Machine-Readable Metadata

- **[ZeroPart vs. Alternatives](https://zeropart.dev/vs)** — Side-by-side comparisons against cloud CAD and mesh-first AI 3D tools.
- **[Verified Local Benchmarks](https://zeropart.dev/benchmarks)** — Full v4.0.9 assembly, FEA, and MCP latency results (source repo: [`zeropartcad/ai-cad-benchmark`](https://github.com/zeropartcad/ai-cad-benchmark)).
- **[MCP Server Registry Descriptor (`server.json`)](https://zeropart.dev/server.json)** — Canonical MCP registry metadata (also mirrored in this repository at [`server.json`](server.json)).

---

## Included Resources

- **[`examples/`](examples/)** — Ready-to-open parametric designs ([`wall_bracket.json`](examples/wall_bracket.json), [`hinged_arm.json`](examples/hinged_arm.json), [`sensor_box.json`](examples/sensor_box.json)).
- **[`docs/PROMPT_LIBRARY.md`](docs/PROMPT_LIBRARY.md)** — 20 copy-paste engineering prompts across 3D printing, mechanisms, enclosures, reverse engineering, thermal/FEA, and robotics.
- **[`server.json`](server.json)** — Official MCP Server Registry descriptor (`dev.zeropart/zeropart-cad`, 21 core tools, `xl-mcp` stdio transport).
- **[`LICENSE`](LICENSE)** / **[`EULA-FREE.txt`](EULA-FREE.txt)** — ZeroPart Free Edition License Agreement (Proprietary EULA) and engineering safety disclaimer.
- **[`PRIVACY.md`](PRIVACY.md)** — Privacy Policy, Local-First Data Handling & Refund Policy ([zeropart.dev/privacy](https://zeropart.dev/privacy) · [zeropart.dev/refund](https://zeropart.dev/refund)).
- **[`SECURITY.md`](SECURITY.md)** — Security vulnerability disclosure policy.

---

## Support & Community

- **Bug Reports & Feature Requests:** Open an issue in this repository using the provided templates (attach ZeroPart's 1-click anonymized Diagnostic Bundle `.zip` for fast reproduction).
- **Email:** `support@zeropart.dev` · `hello@zeropart.dev` · `legal@zeropart.dev`
- **X (Twitter):** [@zeropartcad](https://x.com/zeropartcad)
- **Website:** [https://zeropart.dev](https://zeropart.dev)
- **Operator:** ZeroPart (Sole Proprietor: NOH KIJIN · Business Reg. No. `412-70-00680` · 603-ho, 26-21, Dongtanjungsimsangga 2-gil, Dongtan-gu, Hwaseong-si, Gyeonggi-do, Republic of Korea)
