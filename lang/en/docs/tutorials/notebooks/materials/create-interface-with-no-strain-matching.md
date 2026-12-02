---
tags:
  - notebooks
  - jupyterlite
  - C-2D-INT-Z

hide:
  - tags
# YAML header
render_macros: true
---

# Create an Interface with No Strain Matching

## 1. Introduction

The `create_interface_with_no_strain_matching.ipynb` notebook creates an interface by placing a film slab on a substrate slab at a given distance. The cell of the substrate slab is the cell of the interface; the lattices are not strain-matched.

## 2. Open the notebook

In [JupyterLite](overview.md#2-open-a-notebook), the notebook is `made/create_interface_with_no_strain_matching.ipynb`, entry 2.1.3 "Interface without strain matching" of `made/Introduction.ipynb`.

## 3. Set the parameters

Cell 1.1 holds the parameters:

```python
# Create slabs for the film and substrate when creating the interface, otherwise use provided materials directly.
CREATE_SLABS = True

FILM_INDEX = 1
FILM_MILLER_INDICES = (0, 0, 1)
FILM_THICKNESS = 1  # in atomic layers
FILM_VACUUM = 0.0  # in angstroms
FILM_TERMINATION_FORMULA = None  # if None, the first termination will be used
FILM_XY_SUPERCELL_MATRIX = [[1, 0], [0, 1]]
FILM_USE_ORTHOGONAL_C = True
FILM_XY_SHIFT = [0.0, 0.0]  # in Angstroms, shift the film slab in the XY plane relative to the substrate slab

SUBSTRATE_INDEX = 0
SUBSTRATE_MILLER_INDICES = (1, 1, 1)
SUBSTRATE_THICKNESS = 3  # in atomic layers
SUBSTRATE_VACUUM = 3.0  # in angstroms
SUBSTRATE_TERMINATION_FORMULA = None  # if None, the first termination will be used
SUBSTRATE_XY_SUPERCELL_MATRIX = [[1, 0], [0, 1]]
SUBSTRATE_USE_ORTHOGONAL_C = True

# Whether to convert materials to conventional cells before creating slabs.
USE_CONVENTIONAL_CELL = False

INTERFACE_DISTANCE = 3.0  # in Angstrom
INTERFACE_VACUUM = 20.0  # in Angstrom
```

`SUBSTRATE_INDEX` and `FILM_INDEX` pick the substrate and the film from the [input materials](overview.md#3-select-the-input-materials); with one input material, it is used as both. `CREATE_SLABS = False` uses the two materials as the slabs as they are.

The `SUBSTRATE_` and `FILM_` variables set each slab, with the [orientation, thickness and vacuum](overview.md#41-orientation-thickness-and-vacuum), the [supercell](overview.md#42-supercells-and-dimensions) and the [termination](overview.md#43-termination) common to the structure notebooks. [`FILM_XY_SHIFT`](overview.md#45-placement-and-coordinates) shifts the film in the surface plane.

With `INTERFACE_DISTANCE = None`, the gap is estimated from the radial distribution functions of the two materials. [`USE_CONVENTIONAL_CELL`](overview.md#41-orientation-thickness-and-vacuum), [`INTERFACE_DISTANCE`](overview.md#45-placement-and-coordinates) and [`INTERFACE_VACUUM`](overview.md#41-orientation-thickness-and-vacuum) are common to the structure notebooks.

## 4. Run and read the result

Run the notebook with *Run* > *Run All*. The notebook shows the slabs of every termination of the film and of the substrate, prints the interfacial distance, shows the interface from the top and from the side and passes it back with `set_materials`, as in [Structure Notebooks](overview.md#5-pass-the-result-back).

## 5. Interactive JupyterLite notebook

The interactive JupyterLite notebook for creating an interface with no strain matching can be accessed below.

{% with origin_url=config.extra.jupyterlite.origin_url %}
{% with notebooks_path_root=config.extra.jupyterlite.notebooks_path_root %}
{% with notebook_name='create_interface_with_no_strain_matching.ipynb' %}
{% include 'jupyterlite_embed.html' %}
{% endwith %}
{% endwith %}
{% endwith %}

## 6. Related

The specific example [High-k Metal Gate Stack](../../materials/specific/heterostructure-silicon-silicon-dioxide-hafnium-dioxide-titanium-nitride.md) uses this notebook.
