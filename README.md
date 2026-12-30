# RandomCAD

A working log of mechanical parts, assemblies, and quick snapshots built while learning CAD and physical design of mechanical systems.

This repository is intentionally informal: part files, test extrusions, tolerance checks, and reference screenshots live here as they are modeled rather than waiting for a polished "finished" release.

## What You'll Find Here

- **CAD Source Files:** Parametric parts, brackets, mounts, couplers, and practice geometries.
- **Snapshots:** Viewport renders, orthographic captures, and section views for quick visual checks without opening the CAD suite.
- **Iteration Notes:** Brief notes on design intent, fit assumptions, or what changed between revisions.

## Suggested Folder Layout;

```text
RandomCAD/
├── parts/
│   └── <part-name>/
│       ├── source.*          # Native CAD / parametric file
│       ├── export.step       # Optional neutral exchange copy
│       └── snapshot.png      # Quick reference render
├── assemblies/
│   └── <assembly-name>/
├── snapshots/                # Loose captures or comparison sheets
└── README.md
