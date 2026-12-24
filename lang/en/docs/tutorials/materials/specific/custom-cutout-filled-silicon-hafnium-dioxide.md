---
tags:
  - slab
  - cutout
  - silicon
  - Si
  - hafnium dioxide
  - HfO2
  - X-0D-CUT

hide:
  - tags
# YAML header
render_macros: true
---

# Si(001) Slab with an HfO₂-filled Cutout

## 1. Introduction

This tutorial creates a Si(001) slab with a box-shaped cavity open at the top and fills the cavity with a cube of monoclinic HfO₂. The slab is cut from [silicon](https://next-gen.materialsproject.org/materials/mp-149){:target='_blank'}, the piece from [monoclinic HfO₂](https://next-gen.materialsproject.org/materials/mp-352){:target='_blank'}. The cavity is the one of the [Create a Slab with a Box Cutout](../../notebooks/materials/create-cutout-box.md) tutorial, sized to the piece and sitting on Si atomic planes.

The default cell is a 5×5 supercell of four conventional layers of Si(001) with a cavity holding a 10.6 Å cube of HfO₂, 802 atoms in all: Si 706, Hf 32 and O 64. The cavity walls and floor sit about 2.0 Å from the piece, and the piece is centered between the walls. The [Relax a Silicon Slab with an HfO₂-filled Cutout (MACE and DFT)](custom-cutout-filled-silicon-hafnium-dioxide-simulation.md) tutorial relaxes the structure.

The figure below shows the default structure in plan view and in a side slice through the cavity, Si in grey, Hf in green and O in red:

![Si(001) slab with an HfO2-filled cutout](../../../images/tutorials/materials/specific/custom-cutout-filled-silicon-hafnium-dioxide/0-built-structure.webp "Si(001) slab with an HfO2-filled cutout: top view and side slice through the cavity")


## 2. Open the notebook

### 2.1. Load the input materials

The notebook loads Si and HfO₂ from [Standata]({{ interface_url }}/materials-designer/header-menu/input-output/standata-import/) by the names in `SLAB_MATERIAL_NAME` and `PIECE_MATERIAL_NAME`, so no input material needs to be selected.

### 2.2. Launch JupyterLite session

Select the "Advanced > [JupyterLite Transformation]({{ interface_url }}/materials-designer/header-menu/advanced/jupyterlite-dialog/)" menu item to launch the JupyterLite environment, or use the notebook embedded in Section 6.

### 2.3. Open `custom_cutout_filled_silicon_hafnium_dioxide.ipynb` notebook

Find and open `custom_cutout_filled_silicon_hafnium_dioxide.ipynb` in the `specific_examples` folder.


## 3. Configure and create the structure

### 3.1. Set parameters

Cell 1.2 of the notebook sets the slab, the piece, the gap between the piece and the cavity, and the name of the saved material:

```python
# Slab parameters
SLAB_MATERIAL_NAME = "Si"
MILLER_INDICES = (0, 0, 1)
SLAB_THICKNESS = 4  # unit cell layers
SLAB_XY_SUPERCELL_MATRIX = [[5, 0], [0, 5]]
VACUUM = 10.0  # Angstrom

# Piece parameters: a cube cut from the bulk supercell
PIECE_MATERIAL_NAME = "HfO2, Hafnium IV Oxide, MCL (P2_1/c) 3D (Bulk), mp-352"
PIECE_SUPERCELL_MATRIX = [[3, 0, 0], [0, 3, 0], [0, 0, 3]]
PIECE_SIZE = 10.6  # Angstrom, edge of the cube; 10.6 gives a stoichiometric Hf32O64 piece, check the composition line when changing it

# Distance from the piece to the nearest slab atomic plane of each cavity wall and of the floor
GAP = 2.0  # Angstrom
PLANE_TOLERANCE = 0.1  # Angstrom, keeps the wall and floor planes out of the cut

# Half-thickness of the side slice through the cavity in the visualization
SLICE_HALF_THICKNESS = 2.0  # Angstrom

NAME = "Si(001) with HfO2-filled cutout"
```

The slab is `SLAB_THICKNESS` conventional layers of `SLAB_MATERIAL_NAME` along `MILLER_INDICES`, repeated by `SLAB_XY_SUPERCELL_MATRIX`. The piece is a cube of edge `PIECE_SIZE` cut from the middle of a supercell of `PIECE_MATERIAL_NAME`, which `PIECE_SUPERCELL_MATRIX` makes large enough to hold it. `GAP` is the distance between the piece and the nearest slab atomic plane of each cavity wall and of the floor. `PLANE_TOLERANCE` keeps those planes out of the cut, so that the walls and the floor stay on atomic planes.

### 3.2. Run the notebook

Execute the notebook by selecting "Run" > "Run All Cells" from the JupyterLite menu.


## 4. Analyze the structure

### 4.1. Slab and piece

Section 2.1 of the notebook creates the slab with no vacuum, and Section 2.2 cuts the piece from the HfO₂ supercell with a box of edge `PIECE_SIZE` around the supercell center. It then measures the piece's extent along x, y and z, which sizes the cavity.

### 4.2. Cavity

Section 2.3 of the notebook cuts the cavity with a box that removes the atoms inside it:

```python
slab_cartesian = slab.clone()
slab_cartesian.to_cartesian()
slab_coordinates = np.array(slab_cartesian.basis.coordinates.values)

# Walls and floor sit on slab atomic planes, GAP away from the piece, the cavity centered in the slab plane
cavity_min, cavity_max, piece_target_min = np.zeros(3), np.zeros(3), np.zeros(3)
for axis in (0, 1):
    planes = np.unique(np.round(slab_coordinates[:, axis], 3))
    target_width = piece_extent[axis] + 2 * GAP
    center = slab.lattice.vector_arrays[axis][axis] / 2
    lower_wall = planes[np.argmin(np.abs(planes - (center - target_width / 2)))]
    upper_wall = planes[np.argmin(np.abs(planes - (lower_wall + target_width)))]
    cavity_min[axis], cavity_max[axis] = lower_wall + PLANE_TOLERANCE, upper_wall - PLANE_TOLERANCE
    piece_target_min[axis] = (lower_wall + upper_wall - piece_extent[axis]) / 2
z_planes = np.unique(np.round(slab_coordinates[:, 2], 3))
floor = z_planes[np.argmin(np.abs(z_planes - (z_planes.max() - piece_extent[2] - GAP)))]
cavity_min[2], cavity_max[2] = floor + PLANE_TOLERANCE, slab.lattice.c
piece_target_min[2] = floor + GAP

slab_with_cavity = filter_by_box(
    slab,
    min_coordinate=cavity_min.tolist(),
    max_coordinate=cavity_max.tolist(),
    invert_selection=True,
    use_cartesian_coordinates=True,
)
```

Along x and y, the walls are the two atomic planes nearest to the positions `GAP` outside the piece, around the center of the slab plane. Along z, the floor is the atomic plane nearest to the height `GAP` plus the piece's height below the top atomic plane of the slab, so that the piece's top is level with the top of the slab, and the cavity is open above. `piece_target_min` is the corner at which the piece is placed so that it is centered between the walls and `GAP` above the floor.

### 4.3. Piece in the cavity

Section 2.4 of the notebook sets the piece's lattice to the slab's, translates it to `piece_target_min`, merges it with the slab and adds `VACUUM`.

### 4.4. Composition and distance

Section 3 of the notebook prints the composition and the minimum distance between an atom of the piece and an atom of the slab, which for the default cell are:

```
Composition, Si(001) with HfO2-filled cutout: Hf 32, O 64, Si 706
Minimum piece-slab distance, Si(001) with HfO2-filled cutout: 1.91 A
```

Hf 32 and O 64 are the stoichiometric HfO₂ of the piece; the composition line shows whether another `PIECE_SIZE` cuts a piece of another composition. The notebook then shows the side slice through the cavity, `SLICE_HALF_THICKNESS` on each side of the cavity center, the top view and the interactive viewer.


## 5. Save the structure

Section 4 of the notebook names the material `NAME` and passes it to Materials Designer, where it can be saved on the platform, and writes it to the `uploads` folder, from which the [simulation tutorial](custom-cutout-filled-silicon-hafnium-dioxide-simulation.md) loads it by that name.


## 6. Interactive JupyterLite notebook

The following JupyterLite notebook creates the slab with the HfO₂-filled cutout. Select "Run" > "Run All Cells".

{% with origin_url=config.extra.jupyterlite.origin_url %}
{% with notebooks_path_root=config.extra.jupyterlite.notebooks_path_root %}
{% with notebook_name='specific_examples/custom_cutout_filled_silicon_hafnium_dioxide.ipynb' %}
{% include 'jupyterlite_embed.html' %}
{% endwith %}
{% endwith %}
{% endwith %}


## 7. Parameter fine-tuning

The cell is changed with `SLAB_XY_SUPERCELL_MATRIX` and `SLAB_THICKNESS` for the slab and with `PIECE_SIZE` for the piece, whose cube then needs a `PIECE_SUPERCELL_MATRIX` large enough to hold it. For example, `SLAB_XY_SUPERCELL_MATRIX = [[3, 0], [0, 3]]`, `SLAB_THICKNESS = 3` and `PIECE_SIZE = 5.2` give a Hf₄O₈ piece in a cell of 211 atoms, the build that the simulation tutorial relaxes with DFT. Its composition line reads `Hf 4, O 8, Si 199`, and the minimum piece-slab distance is 1.81 Å.

`GAP` sets how far the piece sits from the cavity walls and floor, and `SLAB_MATERIAL_NAME` and `PIECE_MATERIAL_NAME` take another Standata material for the slab and the piece.


## 8. References

[1] Materials Project, Si (mp-149): [https://next-gen.materialsproject.org/materials/mp-149](https://next-gen.materialsproject.org/materials/mp-149){:target='_blank'}

[2] Materials Project, HfO₂ monoclinic (mp-352): [https://next-gen.materialsproject.org/materials/mp-352](https://next-gen.materialsproject.org/materials/mp-352){:target='_blank'}
