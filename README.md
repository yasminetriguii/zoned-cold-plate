# Zoned liquid cold plate for a chiplet AI accelerator

A copper cold plate that sizes its channels separately over the GPU die and the memory stacks, designed and simulated in SOLIDWORKS 2025.

![Assembly](docs/screenshots/04_assembly_isometric.jpg)

**Status: in progress.** The thermal design is simulated. A structural check found that the 1.5 mm mounting flange exceeds yield, and its revision is in progress.

## Problem statement

An accelerator package places a high-power GPU die beside lower-power memory stacks under a single cold plate. Evenly spaced channels supply the memory regions with more coolant than their heat load requires. In this design the two regions have different channel patterns, so a shared pressure drop directs more flow over the GPU. The performance metric is the maximum coolant supply temperature that keeps the GPU under 105 °C and the memory under 95 °C.

## Results at 1200 W GPU, 6 × 40 W memory, 2.0 L/min

| Simulated in Flow Simulation | Uniform channels | Zoned channels |
|---|---|---|
| GPU peak at 40 °C supply | 102.9 °C | 99.9 °C |
| Memory peak at 40 °C supply | 81.0 °C | 85.2 °C |
| Maximum supply temperature | 42.1 °C | 45.1 °C |
| Pressure drop | 2.46 kPa | 3.69 kPa |

Zoning gains 3.0 K of supply temperature for 50% more pressure drop at equal flow. The fast plate model predicted 4.7 K, and the simulated value is reported as the result. All results are computational; no prototype has been built or tested.

![Comparison](docs/figures/cfd_vs_plate.png)

## Methodology

A finite-difference plate model written as a SOLIDWORKS VBA macro searched channel widths, fins, depth and base thickness. The two best designs were modelled parametrically and solved in Flow Simulation with about 0.8 million cells each. The mounting load was then checked in SOLIDWORKS Simulation. The [technical report](report/zoned_cold_plate_report.pdf) has the equations, assumptions, sources and limits, and the [development log](DEVELOPMENT_LOG.md) records design iterations, model corrections and rejected alternatives.

## Contents

| Folder | What is in it |
|---|---|
| `report/` | Technical report (PDF) |
| `results/` | Values read from the plate model, CFD and stress runs |
| `docs/screenshots/` | Unedited SOLIDWORKS screenshots |
| `docs/figures/` | Charts and a section diagram |

## Main parameters

| Variable | Zoned | Uniform | Meaning |
|---|---|---|---|
| `w1`, `t1`, `N1` | 0.3 mm, 0.2 mm, 52 | same | GPU channel, fin, count |
| `w2`, `t2`, `N2` | 0.3 mm, 2.5 mm, 5 | 0.3 mm, 0.2 mm, 24 | Memory channel, fin, count per side |
| `H`, `tb` | 4 mm, 1.5 mm | same | Channel depth, base thickness |

To switch variants, open `cp_base.SLDPRT`, change `t2` and `N2` in the equation manager and rebuild. The part volume should read 14,331.1 mm³ zoned or 12,689.5 mm³ uniform.

## Limitations

Die powers, sizes and interface resistances are assumptions, coolant properties are constant, and no mesh sensitivity study has been run. The files were made with an Education Edition licence for instructional use.
