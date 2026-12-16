# ZeroPart Engineering Prompt Library (20 Ready-to-Paste Prompts)

Copy and paste any prompt below into **Claude Code**, **Antigravity**, **Codex**, **Grok Build**, **Windsurf**, or **VS Code** after connecting the `zeropart-cad` MCP server.

> **Tip:** Prefix any prompt with a quality tier if you want explicit control (e.g., `Quality Tier: L3 Maker 3D Print` or `Quality Tier: L5 Production Shop`), or leave it on **`Auto`** so ZeroPart selects the optimal engineering rigor automatically.

---

## 1. 3D Printing & Maker (`Free` · `L3`)

1. **Parametric Wall-Mount Bracket**
   > Design an L-shaped wall bracket in PETG (80 mm base × 40 mm width × 50 mm upright, 6 mm wall thickness) with a central triangular gusset, two M5 counterbored mounting holes, and 3 mm interior fillets. Keep all overhangs self-supporting and export a printable `.3mf`.
2. **Snap-Fit Raspberry Pi / ESP32 Case**
   > Create a 2-piece 3D-printable enclosure for a 55×25×10 mm microcontroller board with 0.25 mm print clearance, USB-C front cutout, top ventilation slots, and 4 corner cantilever snap fits. Verify zero interference and export `.3mf`.
3. **Desk Cable Comb Organizer**
   > Design a parametric under-desk cable comb for 6 cables (5 mm to 8 mm diameters) with chamfered entry slots, rounded retention lips, and two countersunk wood-screw mounting tabs. Make cable count and spacing editable parameters.
4. **Hinged Phone Stand (Print-in-Place Clearance)**
   > Build a 2-part hinged desktop phone stand (base + tilted cradle, 65° viewing angle, 0.35 mm hinge radial clearance) with a charging cable pass-through slot. Verify hinge clearance through full rotation.

---

## 2. Mechanical Parts & Mechanisms (`Free` / `Pro` · `L4`–`L5`)

5. **20T:40T External Spur Gear Reducer** *(Pro for STEP/FEA/Drawings)*
   > Design a module 1.5, 20T:40T (2:1) external spur gear reducer on an Al 6061-T6 base plate (center distance 45 mm, 12 mm face width, Ø8 mm shafts) with a coupled revolute motion (`ratio: -0.5`). Verify 0.0 mm³ interference across a full 720° pinion rotation.
6. **11:1 Compact Cycloidal Joint Reducer** *(Pro)*
   > Design a compact 11:1 single-stage cycloidal gearbox for a robotic arm joint (outer diameter ≤ 80 mm, 12 fixed Ø5 mm ring pins, 11-lobe SS304 disk with 1 mm eccentricity, Al 6061-T6 housing and output flange, rated for 15 N·m). Verify coupled motion across 11 input turns, milling DFM, and `tet10` static FEA.
7. **Precision Shaft-to-Flange Coupling** *(Pro)*
   > Create a clamped split-hub shaft coupling joining a Ø12 mm H7 motor shaft to a 4-bolt Ø50 mm PCD flange in SS304, with an ISO keyway, M4 clamping bolts, and chamfers on all sharp edges. Run `check.check_mate` and export STEP + 2D PDF drawing.
8. **Four-Bar Toggle Clamp Mechanism** *(Pro)*
   > Model a 4-link planar toggle clamp assembly (base, handle, coupler, clamping arm) using revolute mates and verify `check.mate_dof` system mobility = 1 across its full open-to-locked stroke with zero collisions.

---

## 3. CNC Machining, Sheet Metal & Production DFM (`Pro` · `L5`)

9. **CNC Machined Motor Mount + Cost Optimization** *(Pro)*
   > Design a NEMA 23 CNC-machined 6061-T6 aluminum motor mount with a recessed pocket, lightening cutouts, and four M5 mounting slots. Run milling DFM and `manufacture.cost_heatmap`, then optimize internal corner radii and stock thickness to cut machining cost while keeping FEA safety factor ≥ 2.0.
10. **Sheet Metal Electronics Bracket (SendCutSend Ready)** *(Pro)*
    > Design a 2.0 mm 5052-H32 aluminum L-bracket with two 90° flanges, PEM-ready mounting holes (keeping hole-to-bend ≥ 2.5t + R), bend reliefs, and a flat-pattern DXF with bend lines.
11. **Custom CNC Soft Jaws for a Curved Part** *(Pro)*
    > Take the currently open curved housing part and generate Kurt 6-inch aluminum soft jaws (`fixture.soft_jaws`) with matched cavity clearance, corner dogbone reliefs, and 3-axis CAM toolpaths.
12. **ISO 286 Go/No-Go Inspection Gauge** *(Pro)*
    > Generate a double-ended ISO 286 Go/No-Go plug gauge (`fixture.gauge`) for checking a Ø20 H7 bearing bore, complete with engraved GO / NO-GO callouts and production drawing.

---

## 4. PCB, Enclosures & Assembly Deliverables (`Pro` · `L4`–`L5`)

13. **2-Piece Heat-Set Insert Electronics Enclosure** *(Pro)*
    > Generate a 2-piece ABS enclosure around a 70×45 mm PCB with four blind-hole M3 heat-set insert bosses (`heat_set_boss`), wall-mount ears, an O-ring perimeter seal groove (AS568, 22% squeeze), and a thermal sanity check for 8 W board dissipation.
14. **Custom Gridfinity Tool Organizer Bin** *(Pro)*
    > Create a 42 mm standard Gridfinity organizer bin (`organizer.gridfinity`) fitted to hold a digital caliper, hex key set, and M3 fastener tray with 6×2 mm magnet bases and finger scoops.
15. **IKEA-Style Wordless Assembly Manual + Mobile AR Preview** *(Pro)*
    > Generate an assembly sequence, an IKEA-style vector PDF assembly manual (`export.assembly_manual`) with hardware counts and insertion arrows, a single-file interactive HTML viewer (`export.web_viewer`), and a 1:1 Mobile AR `.usdz`/`.glb` preview (`export.ar`).

---

## 5. Scan-to-CAD Reverse Engineering (`Ultra` · `L5`–`L6`)

16. **3D Scan to Custom Mounting Bracket** *(Ultra)*
    > Attach `chassis_scan.glb` as a non-solid reference scan (`scan.attach`), remove the garage floor (`scan.clean`), align to principal symmetry axes (`scan.align`), slice the two mounting bosses (`scan.slice` + `scan.snap_intent`), and design a 6061-T6 adapter bracket with ≤ 0.3 mm deviation (`scan.deviation`) and zero scan interference.
17. **1-Photo Calibrated Gasket / Plate Reverse Engineering** *(Ultra)*
    > Rectify `plate_photo.jpg` using the ISO credit card reference (`scan.photo_rectify`), snap measured holes to metric clearance standards, extrude to 3.0 mm SS304, and export a laser-ready UTF-8 DXF.
18. **Broken Part Auto-Heal & Reinforcement** *(Ultra)*
    > Load the two scanned halves of a snapped nylon lever (`scan.repair_broken`), align across the fracture plane, run fracture-plane FEA, reinforce with tapered gusset ribs to reduce peak tensile stress by ≥ 25%, and export a `.3mf` oriented perpendicular to the fracture tension axis.

---

## 6. Multiphysics, Thermal TPMS & Aerospace/Robotics (`Ultra` / `Team` · `L6`–`L7`)

19. **150 W Gyroid TPMS Liquid Coldplate** *(Ultra)*
    > Design a 3D-printable AlSi10Mg liquid-cooled GPU coldplate (100×70×12 mm) with an internal Gyroid TPMS core (6 mm unit cell, 1.0 mm wall) and Ø6 mm hose barbs. Characterize the unit cell (`tpms.characterize`), verify pressure drop and max wall temperature ≤ 45 °C at 1.5 L/min water flow, and check LPBF powder escape and overhangs.
20. **Hardware PR 3D Visual Diff & Team Review Gate** *(Team)*
    > Compare `main` against `HEAD` using `version.git_diff`, highlight added (green) and removed (red) geometry, verify all locked `Design.contracts` and `rules.shop_profile` checks pass, and output a Markdown engineering PR review summary with mass, cost, BOM, and safety-factor deltas.
