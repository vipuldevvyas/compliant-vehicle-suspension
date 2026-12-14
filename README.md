# Compliant Vehicle Suspension with an Integrated Watt Linkage

**MA 318 course project · Autodesk Fusion 360 · FEA · Physical prototype**

A compliant vehicle suspension concept designed to allow the intended in-plane motion while managing out-of-plane deformation. Four-bar and six-bar mechanisms were developed and analyzed; a perpendicular Watt linkage with spring and damper elements was explored to guide the out-of-plane response.

> **Prototype scope:** The four-bar + Watt linkage was fabricated and tested. The six-bar concept was evaluated in CAD/FEA only.

## Mechanism concept

The primary linkage and the secondary Watt linkage act in perpendicular planes:

```mermaid
flowchart LR
  A[In-plane suspension linkage<br/>4-bar or 6-bar] --> B[Spring compliance]
  A -. lateral response .-> C[Perpendicular Watt linkage]
  C --> D[Spring + damper elements]
  D --> E[Guided out-of-plane motion]
```

## Design challenge

The initial extended-link and spring arrangement addressed in-plane suspension motion. FEA under out-of-plane loading highlighted a separate concern: lateral deformation needed to be managed without simply making the links thicker and reducing suspension compliance. The project explored a mechanism-level solution by adding a perpendicular Watt linkage with spring and damper elements.

## Workflow and validation

1. Modeled four-bar and six-bar configurations in Fusion 360.
2. Applied in-plane forces in FEA, revised the designs, and selected a mechanical spring for the intended stiffness.
3. Evaluated out-of-plane loading; integrated the perpendicular Watt linkage and repeated the FEA.
4. Fabricated the four-bar + Watt prototype using mostly laser-cut acrylic and 3D-printed PLA Watt-link components.
5. Tested the prototype under in-plane and out-of-plane loads; compared displacement and angular changes with FEA under equivalent force conditions. The notes describe similar behavior.

The available notes do not include load magnitudes, solver details, material cards, boundary conditions, or numerical error values. The physical comparison supports the tested displacement/angle response; it does not quantify dynamic damping performance.

## Project files to add

The repo currently contains the project overview. Add the original files in the folders below when ready:

| Folder | Upload here |
|---|---|
| `cad/four-bar/` | Fusion 360 `.f3d`, STEP export, assembly screenshots; identify the tested prototype revision |
| `cad/six-bar/` | Fusion 360 `.f3d`, STEP export, assembly screenshots |
| `cad/watt-linkage/` | Integrated assembly/source files and STEP export, if separate |
| `fea/four-bar/` | In-plane and out-of-plane study screenshots/reports, loads, constraints, mesh, material settings, stress/deformation plots |
| `fea/six-bar/` | Corresponding four-bar/six-bar study files and result plots |
| `prototype/photos/` | Photos of the acrylic/PLA prototype, joints, spring/damper installation, and test fixture |
| `prototype/test-data/` | Test setup notes, force application and measurement method, readings, units, and simulation comparison (CSV/table if available) |
| `docs/` | Course report or selected figures (if shareable), dimensions, spring stiffness, damper details, and design revisions |

### Upload checklist

- [ ] Four-bar Fusion 360 model and STEP export
- [ ] Six-bar Fusion 360 model and STEP export
- [ ] Watt-linkage / integrated assembly files
- [ ] In-plane and out-of-plane FEA setup and result plots for both configurations
- [ ] Prototype photographs and test setup description
- [ ] Measured vs. simulated displacement/angle results, with units and loads
- [ ] Spring stiffness and damper specifications
- [ ] Shareable course report or presentation

Keep the six-bar work clearly labeled as simulation-only and the four-bar assembly as the physically tested prototype.

## Fabrication summary

- Primary four-bar links: mostly laser-cut acrylic
- Watt linkage components: 3D-printed PLA
- Compliance/damping elements: mechanical springs and dampers
- CAD and FEA: Autodesk Fusion 360

## Author

Vipul Dev Vyas · [GitHub profile](https://github.com/vipuldevvyas)
