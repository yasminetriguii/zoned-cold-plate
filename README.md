# Zoned liquid cold plate for a chiplet AI accelerator

A copper cold plate that sizes its channels separately over the GPU die and the memory stacks, designed and simulated in SOLIDWORKS 2025.

![Assembly with the 4 mm flange](24_assembly_4mm_flange.jpg)

**Status: in progress.** The thermal design is simulated. The original 1.5 mm mounting flange exceeded yield and was revised to 4 mm, which passes the same load case. The flow simulations have still to be repeated with the revised cover.

## Problem statement

An accelerator package places a high-power GPU die beside lower-power memory stacks under a single cold plate. Evenly spaced channels supply the memory regions with more coolant than their heat load requires. In this design the two regions have different channel patterns, so a shared pressure drop directs more flow over the GPU. The performance metric is the maximum coolant supply temperature that keeps the GPU under 105 °C and the memory under 95 °C.

## Results at 1200 W GPU, 6 × 40 W memory, 2.0 L/min

| Simulated in Flow Simulation | Uniform channels | Zoned channels |
|---|---|---|
| GPU peak at 40 °C supply | 102.9 °C | 99.9 °C |
| Memory peak at 40 °C supply | 81.0 °C | 85.2 °C |
| Maximum supply temperature | 42.1 °C | 45.1 °C |
| Pressure drop | 2.46 kPa | 3.69 kPa |

Zoning gains 3.0 K of supply temperature for 50% more pressure drop at equal flow. The fast plate model predicted 4.7 K, and the simulated value is reported as the result. These runs used the original cover with the 1.5 mm flange. All results are computational; no prototype has been built or tested.

![Comparison of the plate model and Flow Simulation](cfd_vs_plate.png)

## Structural check of the mounting flange

| Flange thickness | Peak von Mises stress | Corner displacement | Safety factor against 258.6 MPa |
|---|---|---|---|
| 1.5 mm, original | 303.2 MPa | 0.082 mm | 0.85 |
| 4 mm, revised | 61.9 MPa | 0.0072 mm | 4.2 |

Both cases use 104.7 N per screw, equivalent to 40 psi over the die area. The yield value is the SOLIDWORKS library figure for copper; annealed copper is weaker, so the margin after brazing is smaller than the table suggests.

![Stress in the 4 mm flange](23_fea_stress_flange_4mm.jpg)

## Assembly

![Exploded view](25_exploded_view.jpg)

The [assembly drawing](26_assembly_drawing_bom.jpg) has the standard views, overall dimensions and parts list.

## Methodology

A finite-difference plate model written as a SOLIDWORKS VBA macro searched channel widths, fins, depth and base thickness. The two best designs were modelled parametrically and solved in Flow Simulation with about 0.8 million cells each. The mounting load was then checked in SOLIDWORKS Simulation. The [technical report](report/cold_plate_technical_report.pdf) has the equations, assumptions, sources and limits, and the [development log](DEVELOPMENT_LOG.md) records design iterations, model corrections and rejected alternatives.

## CAD files

The [cad](cad) folder holds the native SOLIDWORKS 2025 files. Download the whole folder and open `cp_assembly.SLDASM` with every part in the same place, so the assembly can find them.

| File | Contents |
|---|---|
| `cp_assembly.SLDASM` | Full assembly with exploded view |
| `cp_assembly.SLDDRW` | Assembly drawing with parts list |
| `cp_base.SLDPRT`, `cp_base_uniform.SLDPRT` | Zoned and uniform finned bases |
| `cp_cover.SLDPRT` | Cover with ports and mounting flange |
| `fea_flange.SLDPRT` | Simplified body and study set-up for the flange stress check |
| `build_cold_plate.swp` | VBA macro that builds the parts and assembly |

To switch the base from zoned to uniform channels, set `t2` to 0.2 and `N2` to 24 in the equation manager and rebuild. The volume should change from 14,331.1 mm³ to 12,689.5 mm³. The macro covers the geometry only; the plate-model code and the Flow Simulation projects are not included.

## Main parameters

| Variable | Zoned | Uniform | Meaning |
|---|---|---|---|
| `w1`, `t1`, `N1` | 0.3 mm, 0.2 mm, 52 | same | GPU channel, fin, count |
| `w2`, `t2`, `N2` | 0.3 mm, 2.5 mm, 5 | 0.3 mm, 0.2 mm, 24 | Memory channel, fin, count per side |
| `H`, `tb` | 4 mm, 1.5 mm | same | Channel depth, base thickness |
| `tf` (cover) | 2.5 mm | same | Cover flange, 4 mm total with the base |

## Screenshots and figures

| File | Shows |
|---|---|
| [Section schematic](section_schematic.png) | Half section, drawn from the model dimensions |
| [Power sweep](power_sweep.png) | Plate-model results against GPU power |
| [Optimiser output](02_plate_model_optimiser_output.jpg) | Plate-model search results |
| [Equation errors](03_equation_errors_during_build.jpg) | Failed equations found while building the base |
| [Coolant properties](05_flow_pg25_fluid_definition.jpg) | PG25 as entered in Flow Simulation |
| [Inlet](06_flow_inlet_boundary_condition.jpg) and [heat sources](07_flow_heat_source_faces.jpg) | Boundary conditions |
| [Goals](08_flow_project_tree_goals.jpg) and [mesh planes](09_flow_mesh_control_planes.jpg) | Simulation set-up |
| [Solver running](10_flow_solver_running.jpg) and [finished](13_flow_solver_finished_zoned.jpg) | Zoned run |
| [Zoned goals](11_flow_goals_zoned.jpg) and [uniform goals](16_flow_goals_uniform.jpg) | Converged results |
| [Zoned temperature](12_flow_temperature_section_zoned.jpg) and [uniform temperature](17_flow_temperature_section_uniform.jpg) | Sections through the channels |
| [Uniform velocity](18_flow_velocity_section_uniform.jpg) and [zoned velocity](19_flow_velocity_plan_zoned.jpg) | Flow distribution |
| [Zoned base](14_base_plate_zoned.jpg) and [uniform base](15_base_plate_uniform.jpg) | The two channel layouts |
| [Bolt loads](20_fea_flange_load_setup.jpg), [stress](21_fea_stress_flange_1p5mm.jpg) and [displacement](22_fea_displacement_flange_1p5mm.jpg) | Original 1.5 mm flange |

Values read from each run are in [results](results).

## Limitations

Die powers, sizes and interface resistances are assumptions, coolant properties are constant, and no mesh sensitivity study has been run. The files were made with an Education Edition licence for instructional use.
