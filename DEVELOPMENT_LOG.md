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
A hand estimate gave about 98 MPa in the 1.5 mm mounting flange. The stress model gave a 303 MPa peak at the block corners, above the 258.6 MPa yield of the library copper. A 4 mm flange was proposed, with an estimated peak of about 43 MPa.

## 8. Flange revision
A 2.5 mm flange was added to the cover, giving 4 mm in total with the base, and the screws were lengthened to suit. The peak stress fell to 61.9 MPa and the corner displacement to 0.0072 mm. The peak is higher than the 43 MPa estimate because the stress at the tight root fillet does not fall with thickness squared.

## 9. Rebuild and checks
The parts and assembly were rebuilt from the macro. The part template on the second server was Z-up instead of Y-up, which broke one edge selection and turned the port stubs 90 degrees away from their bores. The stub error was found because the cover volume was 804 mm³ above the hand calculation. After correction the volume is 22,328.9 mm³ against 22,329 mm³ by hand, and all 16 components are fully defined.

## Open items
Repeat the flow simulations with the revised cover, then cover strength under internal pressure, mesh, tolerance and sensitivity studies, and detailed part drawings.
