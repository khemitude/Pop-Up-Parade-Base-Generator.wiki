# Figure Measurements Database

This page lists the pre-measured POP UP PARADE figures included in [`figures.js`](https://github.com/khemitude/Pop-Up-Parade-Base-Generator/blob/main/figures.js), along with notes on peg shapes, spacing, and clearances.

> **Note:** Always verify fit with the **Peg-Fit Test Gauge** (`1.8–6.2 mm` in `0.2 mm` steps) before printing a full base—printer tolerances vary by nozzle, filament, and flow rate.

---

## Preloaded Measured Figures

| Figure | Group | Pegs | Diameters (mm) | Shape / Keying | Notes |
| :--- | :--- | :---: | :--- | :--- | :--- |
| **Ninomae Ina'nis (Ina)** | Hololive EN Myth | 2 | `2.0` (Heel), `4.0` (Toe) | `hexagon` | Single standing foot: 3.8 mm + 1.9 mm pegs, 6.65 mm center-to-center, 6.59 mm peg length (use 8 mm+ base or through-hole). |
| **Shirakami Fubuki** | Hololive Gamers / Gen 1 | 3 | `3.3`, `4.5` (Left Heel/Toe), `4.9` (Right) | `hexagon` | Tail/coat clearance check recommended. |
| **Ookami Mio** | Hololive Gamers | 3 | `5.5` (Right), `3.1` (Left Heel), `5.2` (Left Toe) | `hexagon` | Measure both foot pegs; check if one peg is keyed/D-shaped. |
| **Inugami Korone** | Hololive Gamers | 3 | `4.2`, `4.2`, `4.2` | `hexagon` | Check if pose has a forward/back foot offset. |
| **Nekomata Okayu** | Hololive Gamers | 3 | `6.0` (Left), `5.1` (Right Heel), `6.1` (Right Toe) | `hexagon` | Right foot: 14.00 mm c2c; 52.50 mm from left foot to both right heel and toe pegs. |
| **Shishiro Botan** | Hololive Gen 5 | 3 | `5.4` (Left), `3.1` (Right Heel), `5.4` (Right Toe) | `hexagon` | Wide/dynamic stance; verify foot spacing. |
| **Sakura Miko** | Hololive Gen 0 | 1 | `4.5` | `keyhole` (`90°`) | Single-peg keyed foot (`Round + Square Key`). |
| **Hoshimachi Suisei (SP)** | Hololive Gen 0 — SP | 3 | `3.5` (Left Heel), `4.3` (Left Toe), `3.5` (Right) | `hexagon` | 3-peg triangle: Left foot 10.18 mm c2c, Right foot 41.89 mm to heel / 40.58 mm to toe, 6.2 mm peg length. |

---

## Contributing New Measurements

Have you measured a POP UP PARADE figure? You can add it here or export your figure from the app (**Export Config JSON**) and share it in an Issue/PR!

Recommended details to record:
1. **Figure Name & Series / Line** (e.g., Standard PUP, PUP L, PUP SP)
2. **Peg Count & Positions** (`X, Y` in mm, or `Peg-to-Peg Distance` + `Stance Angle`)
3. **Peg Diameters & Lengths** (in mm)
4. **Peg Shape** (`Round`, `Hexagon`, `D-Shape`, `Round + Square Key`, or `Oval / Slot`) + Key Angle
5. **Measurement Method** (Calipers, Peg-Fit Test Gauge, or Photo Measurer)
