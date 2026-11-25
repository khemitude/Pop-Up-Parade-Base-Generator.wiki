# 3D Printing & Slicing Guide

Practical tips for getting snug peg fits and clean display finishes on FDM and resin printers.

---

## 1. Dialing In Peg Fit (Do This First)

1. Print [`pup_peg_fit_test_gauge_1.8_to_6.2mm.stl`](https://github.com/khemitude/Pop-Up-Parade-Base-Generator/blob/main/pup_peg_fit_test_gauge_1.8_to_6.2mm.stl).
2. Test your figure's pegs in the numbered holes (`1.8 mm` to `6.2 mm` in `0.2 mm` increments) until you find the hole that slides in firmly without forcing.
3. **How to set Hole Clearance (`+mm`)**:
   - **Always keep a hole tolerance** (`0.15–0.20 mm` recommended for FDM) unless you have already verified the exact fit on the physical **Peg-Fit Test Gauge** or enabled XY hole compensation (e.g., `+0.10 mm`) in your slicer.
   - Printing at `0.00` clearance without slicer XY hole compensation can make holes too tight due to FDM inward shrinkage and **snap fragile figure pegs**—never force a tight peg into a hole.
4. **Test Multi-Peg Spacing Fast**: Before printing a full `14 mm` base, click **Download Fit-Test Strip (2 mm)** in the app to print a compact `2 mm` strip wrapping just that figure's peg holes to verify spacing and fit.

---

## 2. Recommended Slicer Settings (FDM)

- **Layer Height**: `0.16 mm` or `0.20 mm` (use `0.12–0.16 mm` if using **Top Chamfer** or **Stepped Plinth** for smoother bevels).
- **Walls / Perimeters**: `3–4` walls so peg holes have strong, rigid walls that won't split when inserting tight pegs.
- **Infill**: `15–20%` Gyroid or Grid (increase to `30%+` or enable **Underside Magnet Pocket** if the figure is top-heavy).
- **Supports**: **None required** for solid, stepped, or magnet-pocket bases.
- **Layer Preview Check**: Glance at the sliced layer preview before printing—especially when using **Stamp Figure Name on Underside** or close multi-pin bosses.

---

## 3. Print Orientation

| Base Mode | Orientation | Notes |
| :--- | :--- | :--- |
| **Solid / Stepped Plinth** | **Right-side up** (flat bottom on build plate) | Cleanest peg holes and crispest stepped bevels. Use **Ironing** on top surfaces if you want a smooth matte finish. |
| **Hollow Shell** | **Face-down** (top display surface on build plate) | Mimics injection-molded PUP bases with internal peg bosses. Gives the top face your build plate's textured/smooth PEI finish. When paired with **Stepped Plinth**, the inner cavity wall adds a 45° chamfer so overhangs print cleanly without supports. |

---

## 4. Magnet & Weight Pockets

Enabling **Underside Magnet Pocket** cuts a centered circular recess into the bottom of the base (default `8.2 mm` diameter × `2.2 mm` depth—sized for standard `8 × 2 mm` neodymium magnets or steel washers). If a peg sits near `(0, 0)`, the generator automatically shifts the magnet pocket outward into a clear area.
