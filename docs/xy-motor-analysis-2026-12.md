# XY motor analysis, 2026-12-03 (2804AH vs Excit3D MAX / Kraken)

Decision (Matthew): **keep the LDO 2804AH XY motors.** The floating gantry's stiffness,
through the input shaper result, sets the Doomcube's speed well before motor torque does.
The full analysis and model are in `3d-printing-research/hardware/stepper-shootout-2026-12/`.

- **Optional, no speed gain expected:** raise run_current from 2.6 A to the rated 2.8 A.
  - Model estimate: 39 → 42 N·cm.
  - The motors are water-cooled (plates on stepper_x/y), so the extra copper heat is absorbed.
- **The shaper's recommended max accel is a print-quality threshold, not a motion limit.**
