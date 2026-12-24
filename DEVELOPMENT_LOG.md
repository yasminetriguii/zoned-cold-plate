# Development log

All work below took place on 23 December 2026 in SOLIDWORKS Education Edition 2025 SP3.

## 1. Tool verification
Simulation and Flow Simulation both loaded with a valid licence, and VBA macros ran. That settled the approach: a fast model in VBA, then full simulation of the best designs.

## 2. First plate model
At 1000 W and 1.86 L/min, zoning gave almost no benefit. Zoning is effective only when the GPU is the limiting component, so the design point moved to 1200 W and 2.0 L/min.

## 3. Model correction: base conduction
The optimiser consistently selected the thickest base. The model had left out conduction through the base, worth about 17 K at 4 mm and 1400 W. With that term added, the optimum became the thinnest base allowed. All earlier numbers were discarded.

## 4. Rejected alternative: thermal slot
A thermal slot between the GPU and memory regions gave no improvement at 1000 W and above, and was rejected.

## 5. Geometry build and parameter control
Some equations failed because they drove dimensions that were already driven. A macro meant to switch between zoned and uniform channels changed nothing; this was detected from the part volume (14,331.1 mm³ instead of 12,689.5 mm³). The variables were then edited by hand and the volume checked against a hand calculation.

## 6. Flow simulation
The first mesh was rejected because cell size jumped from 0.1 to 2 mm, so the cells were graded. Both runs converged. The gain from zoning came out at 3.0 K against the 4.7 K predicted. Velocity plots show slow recirculation in both plenums, which the plate model ignores.

## 7. Structural check of the mounting flange
A hand estimate gave about 98 MPa in the 1.5 mm mounting flange. The stress model gave a 303 MPa peak at the block corners, above the 258.6 MPa yield of the library copper. A 4 mm flange is the proposed revision, with an estimated peak of about 43 MPa; its simulated result is pending.

## Open items
Flange revision in the assembly, cover under internal pressure, mesh, tolerance and sensitivity studies, drawings, exploded views and bill of materials.
