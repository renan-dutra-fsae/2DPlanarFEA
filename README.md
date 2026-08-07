# OrelhaFEA

A 2D finite element solver written from scratch in Python for stress analysis of lifting lugs (padeyes) under plane stress. Covers the full pipeline — parametric geometry, meshing, assembly and solve, post-processing — with no external FEA libraries.

## Status

- [x] Parametric geometry (base, sides, eye arc, hole)
- [x] Geometry visualization (matplotlib)
- [x] Mesh generation via Triangle, with local refinement at the hole
- [ ] T3 (CST) element stiffness — in progress
- [ ] Global assembly and boundary conditions
- [ ] Load vector (pin bearing load)
- [ ] Solve and post-processing (stresses, von Mises)
- [ ] Validation: patch test, plate with hole (Kirsch, `Kt = 3`), Ansys

## Pipeline

```
geometry.py  ->  mesh.py  ->  solver (D, Ke, K, f, BC)  ->  solve  ->  post (stresses)  ->  viz
```

- **`geometry.py`** — defines the lug parametrically and returns two ordered point loops `(N, 2)`: outer boundary and hole. Eye center and hole center are independent. Orientation is enforced via shoelace.
- **`mesh.py`** — builds the PSLG and meshes with Triangle, returning nodes and T3 connectivity. Supports local refinement at the hole.
- **solver** *(in progress)* — plane-stress `D`, element stiffness `Ke = t * A * B^T D B`, sparse global `K`, bearing load, base fixed as Dirichlet BC.

## Dependencies

```bash
pip install numpy matplotlib triangle scipy
```

## Usage

```python
from geometry import Geometry
from mesh import generate_mesh

g = Geometry(segments=40, base_width=120, shoulder_width=100,
             fillet_center=(0, 180), fillet_radius=50,
             hole_center=(0, 170), hole_radius=25)
g.plot()
nodes, elements = generate_mesh(g, min_angle=30)
```

## Validation

1. **Patch test** — `Ke` symmetric, exactly three zero eigenvalues (rigid body modes).
2. **Plate with hole** — stress concentration vs. Kirsch (`Kt = 3`), with mesh convergence.
3. **Full lug** — comparison against Ansys.

## Roadmap

T6 elements for the hole peak; 3D extension (solid elasticity, keeping the assembly core element-agnostic, STEP + gmsh import).
