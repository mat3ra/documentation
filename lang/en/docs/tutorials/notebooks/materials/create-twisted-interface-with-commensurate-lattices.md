---
tags:
  - notebooks
  - jupyterlite
  - C-2D-INT-C

hide:
  - tags
# YAML header
render_macros: true
---

# Create a Twisted Interface with Commensurate Lattices

## 1. Introduction

The `create_twisted_interface_with_commensurate_lattices.ipynb` notebook creates a twisted bilayer from a slab of one material: it searches the supercells of the two layers whose lattices are commensurate at an angle close to the target twist angle.

## 2. Open the notebook

In [JupyterLite](overview.md#2-open-a-notebook), the notebook is `made/create_twisted_interface_with_commensurate_lattices.ipynb`, entry 2.1.4 "Twisted Interface with Commensurate Lattices" of `made/Introduction.ipynb`.

## 3. Set the parameters

Cell 1.1 holds the parameters:

```python
# Material selection and basic parameters
FILM_INDEX = 0  # Index in the list of materials, to access as materials[FILM_INDEX]
SUBSTRATE_INDEX = None  # Can be None to use same material as film

# Twisted interface parameters
TARGET_TWIST_ANGLE = 17.9  # in degrees
INTERFACE_DISTANCE = 3.0  # in Angstroms
INTERFACE_VACUUM = 20.0  # in Angstroms

# Commensurate interface parameters (following the test pattern)
ANGLE_TOLERANCE = 2.5  # in degrees
MAX_SUPERCELL_MATRIX_INT = 6  # Maximum supercell matrix element value
RETURN_FIRST_MATCH = True  # If True, returns first solution within tolerance

# Slab creation parameters
MILLER_INDICES = (0, 0, 1)  # Miller indices for slab creation
NUMBER_OF_LAYERS = 1  # Number of layers in the slab
USE_CONVENTIONAL_CELL = True
USE_ORTHOGONAL_C = True

STACKING_DIRECTION = "z" # Stacking direction for the slab, can be "x", "y", or "z"

# Visualization parameters
SHOW_INTERMEDIATE_STEPS = True
VISUALIZE_REPETITIONS = [3, 3, 1]
```

`FILM_INDEX` picks the [input material](overview.md#3-select-the-input-materials) both layers are made of.

`MAX_SUPERCELL_MATRIX_INT` is the largest element of the supercell matrices the search tries, and `STACKING_DIRECTION` the axis the layers are stacked along. [`TARGET_TWIST_ANGLE`](overview.md#44-matching-and-tolerances), [`ANGLE_TOLERANCE`](overview.md#44-matching-and-tolerances), [`RETURN_FIRST_MATCH`](overview.md#44-matching-and-tolerances), [`INTERFACE_DISTANCE`](overview.md#45-placement-and-coordinates) and the slab of each layer, [`MILLER_INDICES`](overview.md#41-orientation-thickness-and-vacuum), [`NUMBER_OF_LAYERS`](overview.md#41-orientation-thickness-and-vacuum), [`USE_CONVENTIONAL_CELL`](overview.md#41-orientation-thickness-and-vacuum) and [`USE_ORTHOGONAL_C`](overview.md#41-orientation-thickness-and-vacuum), are common to the structure notebooks.

## 4. Run and read the result

Run the notebook with *Run* > *Run All*. The notebook prints the number of atoms, the name and the cell vectors of the interface, shows it from the top and from the side and passes it back with `set_materials`, as in [Structure Notebooks](overview.md#5-pass-the-result-back).

## 5. Interactive JupyterLite notebook

The interactive JupyterLite notebook for creating a twisted interface with commensurate lattices can be accessed below.

{% with origin_url=config.extra.jupyterlite.origin_url %}
{% with notebooks_path_root=config.extra.jupyterlite.notebooks_path_root %}
{% with notebook_name='create_twisted_interface_with_commensurate_lattices.ipynb' %}
{% include 'jupyterlite_embed.html' %}
{% endwith %}
{% endwith %}
{% endwith %}
