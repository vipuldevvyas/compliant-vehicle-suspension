# Compliant Vehicle Suspension with an Integrated Watt Linkage

**ME 318 course project · Autodesk Fusion 360 · FEA · Fabricated prototype**

A vehicle suspension linkage concept designed to retain useful in-plane compliance while managing out-of-plane deformation. Four-bar and six-bar configurations were modeled and evaluated; a Watt linkage oriented perpendicular to the primary plane was explored with spring and damper elements.

> **Prototype scope:** The four-bar + Watt linkage was fabricated and physically tested. The six-bar design was analyzed in CAD/FEA only.

## Mechanism concept

The primary suspension linkage handles intended in-plane movement. A perpendicular Watt linkage provides a secondary mechanism for guiding the out-of-plane response.

```mermaid
flowchart LR
  A[Primary suspension linkage<br/>four-bar or six-bar] --> B[Spring compliance]
  A -. out-of-plane response .-> C[Perpendicular Watt linkage]
  C --> D[Spring + damper elements]
  D --> E[Guided lateral motion]
```

## Design challenge

The initial extended-link and spring arrangement addressed in-plane suspension motion. FEA under out-of-plane loading showed that the lateral response needed attention. Increasing link thickness was considered, but would also make the suspension stiffer. The project explored a mechanism-level approach by adding the Watt linkage perpendicular to the primary mechanism, with spring and damper elements.

## Design and validation workflow

1. Modeled four-bar and six-bar configurations in Fusion 360.
2. Applied in-plane forces in FEA, iterated the designs, and selected a mechanical spring for the intended stiffness.
3. Evaluated out-of-plane loading and added the perpendicular Watt linkage; repeated the FEA.
4. Fabricated the four-bar + Watt assembly, primarily from laser-cut acrylic with a 3D-printed PLA Watt linkage.
5. Tested the prototype under in-plane and out-of-plane loads and compared displacement and angular changes with FEA under equivalent force conditions. The recorded project notes describe similar behavior.

The available notes do not include load magnitudes, solver study details, material cards, boundary conditions, or numerical correlation errors. The comparison covers the tested displacement/angle response; it does not quantify dynamic damping performance.

## Repository contents

| Folder | Uploaded files / status |
|---|---|
| `cad/four-bar/` | `4BAR_WATTS INTEGRATED.f3d` and `4bar fabrication.dxf` |
| `cad/six-bar/` | `6 bar fabrication.f3z` and `6 bar fabrication.step` (simulation-only configuration) |
| `cad/watt-linkage/` | `watt handle.step` |
| `fea/four-bar-watt/` | **Reserved:** four-bar Watt-linkage FEA issue is being investigated; no study files or results added yet |
| `fea/four-bar/`, `fea/six-bar/` | Placeholder guides for FEA setup and result files |
| `prototype/photos/`, `prototype/test-data/` | Placeholder guides for physical prototype evidence and measurements |
| `docs/` | Placeholder guide for supporting course/project documents |

## Four-bar + Watt FEA section — pending

The FEA part associated with the four-bar Watt-linkage file has an unresolved issue. The dedicated folder at `fea/four-bar-watt/` is reserved for the corrected model/study, a short explanation of the issue and fix, study setup, and results once the issue has been figured out. No conclusions are claimed from that pending analysis.

## Next files to add

- [ ] Corrected four-bar + Watt FEA model/study and a description of the issue and fix
- [ ] FEA setup and result plots: load cases, forces, constraints, mesh, materials, stress and displacement with units
- [ ] Prototype photos: overall assembly, joints, spring/damper placement, and test fixture
- [ ] Test setup: force application and measurement method
- [ ] Measured and simulated displacement/angle data with loads, units, and comparison error if recorded
- [ ] Spring stiffness and damper specifications
- [ ] Course report or presentation figures, if public sharing is permitted

Keep the four-bar physical test evidence separate from the six-bar simulation-only work. Include only recorded values; leave unknown parameters unspecified.

## Fabrication summary

- Primary four-bar links: mostly laser-cut acrylic
- Watt linkage components: 3D-printed PLA
- Compliance/damping elements: mechanical springs and dampers
- CAD and FEA: Autodesk Fusion 360

## Author

Vipul Dev Vyas · [GitHub profile](https://github.com/vipuldevvyas)
