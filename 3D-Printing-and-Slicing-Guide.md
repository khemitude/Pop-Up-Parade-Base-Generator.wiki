# 3D Printing & Slicing Guide

Practical tips for getting snug peg fits and clean display finishes on FDM and resin printers.

---

## 1. Dialing In Peg Fit (Do This First)

1. Print [`pup_peg_fit_test_gauge_1.8_to_6.2mm.stl`](https://github.com/khemitude/Pop-Up-Parade-Base-Generator/blob/main/pup_peg_fit_test_gauge_1.8_to_6.2mm.stl) (~10 minutes).
2. Test your figure's pegs in the numbered holes (`1.8 mm` to `6.2 mm` in `0.2 mm` increments) until you find the hole that slides in firmly without forcing.
3. **How to set Hole Clearance (`+mm`)**:
   - If you enter the **exact gauge hole diameter** that fits snugly (or used **Auto-Detect Base Holes**), set **Hole Clearance** to **`0.00`**.
   - If you enter **raw caliper measurements** of the peg itself, start with **`0.15–0.25 mm`** clearance for typical FDM printers (or `0.05–0.10 mm` for well-calibrated resin printers).

---

## 2. Recommended Slicer Settings (FDM)

- **Layer Height**: `0.16 mm` or `0.20 mm` (use `0.12–0.16 mm` if using **Top Chamfer** or **Stepped Plinth** for smoother bevels).
- **Walls / Perimeters**: `3–4` walls so peg holes have strong, rigid walls that won't split when inserting tight pegs.
- **Infill**: `15–20%` Gyroid or Grid (increase to `30%+` or enable **Underside Magnet Pocket** if the figure is top-heavy).
- **Supports**: **None required** for solid, stepped, or magnet-pocket bases.

---

## 3. Print Orientation

| Base Mode | Orientation | Notes |
| :--- | :--- | :--- |
| **Solid / Stepped Plinth** | **Right-side up** (flat bottom on build plate) | Cleanest peg holes and crispest stepped bevels. Use **Ironing** on top surfaces if you want a smooth matte finish. |
| **Hollow Shell (Experimental)** | **Face-down** (top display surface on build plate) | Mimics injection-molded PUP bases with internal peg bosses. Gives the top face your build plate's textured/smooth PEI finish. |

---

## 4. Magnet & Weight Pockets

Enabling **Underside Magnet Pocket** cuts a centered circular recess into the bottom of the base (default `8.2 mm` diameter × `2.2 mm` depth—sized for standard `8 × 2 mm` neodymium magnets or steel washers). If a peg sits near `(0, 0)`, the generator automatically shifts the magnet pocket outward into a clear area.
