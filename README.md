# Single-Stage Spur Gear Reducer — CAD, FEA & GD&T Validation

**Author:** Tejas Vivek Mallurwar  
**Program:** Datheon Mechanical Design & Simulation (CAD) Internship  
**Tools:** SolidWorks 2026 | Ansys Workbench / Mechanical 2026 R1 Student

## Key Specifications
- **Input Shaft Pinion:** S275N Structural Steel (`Ø20 mm` journals for 6004 bearings)
- **Lower Housing Base:** Aluminum Alloy (bearing bores for 6004 & 6005 bearings)
- **Loading:** 9.55 N·m input torque (`9550 N·mm`), 564.55 N resultant gear mesh force (`530.5 N` tangential, `193.1 N` radial)

## FEA Summary (Ansys Static Structural)
| Component | Max von-Mises Stress (MPa) | Max Deformation (mm) | Min FOS | Status |
| :--- | :---: | :---: | :---: | :---: |
| Input Shaft Pinion | 37.718 | 0.002989 | 6.6282 | Safe |
| Lower Housing Base | 7.1375 | 0.0018508 | 15 (capped) | Safe |

## Repository Structure
- `Task_1_3D_CAD_Assembly/` — `.STEP` assembly export and exploded view screenshot
- `Task_2_FEA_Validation/` — `FEA_Report.pdf` and all 6 Ansys contour plot screenshots
- `Task_3_2D_GD&T_Drawings/` — ISO/GD&T engineering drawings (`Gearbox_GD&T_Drawings.pdf`)
