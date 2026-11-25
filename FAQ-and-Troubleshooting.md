# FAQ & Troubleshooting

---

## Photo Peg Measurer

### Auto-Detect Frame Corners didn't find the 70 mm frame
- Make sure there is **good contrast** between the 70×70 mm frame and the surface underneath (e.g., a light-colored frame on a dark desk, or dark frame on white paper).
- Keep all **4 outer corners** visible in the frame and avoid heavy shadows across the edges.
- If the figure's coat, hair, or dynamic pose blocks one side of the square frame, print [`pup_photo_calibration_l_bracket_70mm.stl`](https://github.com/khemitude/Pop-Up-Parade-Base-Generator/blob/main/pup_photo_calibration_l_bracket_70mm.stl) and switch **1. Calibration Reference** to **L-Bracket (70 × 70 mm, 3-Corner)**, or click the 4 corners manually.

### My pegs look mirrored left-to-right!
- Check **Mirror X (only if looking up at soles)** *only* if your photo was taken looking **up** at the underside of the figure's feet.
- If you photographed an **original base from above** (top-down), leave **Mirror X** **unchecked**.

### My figure faces the wrong edge of the base
- Set **Figure Facing in Photo** (in the Photo Measurer) or **Figure Facing (Front Edge)** (in the right panel) to match where the figure is looking.
- You can also use **Rotate ±15° / ±90° / 180°** or right-drag / `Shift+drag` directly on the **Top-Down 1:1 Blueprint**.

---

## 3D Printing & Fit

### Pegs are too tight or too loose after printing
- **Never force a tight peg into a printed hole**—figure pegs are brittle and can snap easily. Use a small round file/drill bit, or increase **Hole Clearance (+mm)** in `0.05 mm` steps (or add `+0.10 mm` XY hole compensation in your slicer) and re-export.
- **Always keep a tolerance**: `0.15–0.20 mm` is a safe starting point for FDM unless you already tested the exact hole size on the **Peg-Fit Test Gauge**.
- Remember: **Hexagon (Keyed)** holes use `diameter` as the **flat-to-flat** width.

### Peg bottoms out before the foot sits flush on the base
- Increase **Thickness (mm)** so it is thicker than the peg's length, **or** set the peg shape to **Round** and check **Through-hole**.

---

## Saving & Backups

### Where is my figure list saved?
- All edits auto-save to your browser's `localStorage` (`pup_bases_v1`).
- Because `localStorage` is tied to your browser and origin (`file://` vs. `https://khemitude.github.io/...`), use **Export Config JSON** to back up your collection or move it between devices/browsers.
