---
tags:
  - notebooks
  - jupyterlite
  - X-2D-PER

hide:
  - tags
# YAML header
render_macros: true
---

# Create a Custom Perturbation in a Material

## 1. Introduction

The `create_perturbation_custom.ipynb` notebook perturbs a supercell of a material with a custom function of the coordinates, written as a [SymPy](https://docs.sympy.org/latest/tutorials/intro-tutorial/intro.html){:target='_blank'} expression.

## 2. Open the notebook

In [JupyterLite](overview.md#2-open-a-notebook), the notebook is `made/create_perturbation_custom.ipynb`, entry 5.2.2 "Perturbation using custom function" of `made/Introduction.ipynb`.

## 3. Set the parameters

Cell 1.2 holds the parameters:

```python
# Set whether to preserve geodesic distance and scale the cell accordingly to match PBC
PRESERVE_GEODESIC_DISTANCE = True

# Set the supercell matrix to apply to original material
SUPERCELL_MATRIX = [[30, 0, 0], [0, 30, 0], [0, 0, 1]]

# Set whether to use Cartesian coordinates for the perturbation function
USE_CARTESIAN_COORDINATES = False
```

`PRESERVE_GEODESIC_DISTANCE = True` keeps the distances between the atoms along the perturbed surface and scales the cell to match the periodic boundary conditions.

[`SUPERCELL_MATRIX`](overview.md#42-supercells-and-dimensions) builds the supercell of the first of the [input materials](overview.md#3-select-the-input-materials) that is perturbed.

[`USE_CARTESIAN_COORDINATES`](overview.md#45-placement-and-coordinates) is common to the structure notebooks.

Cell 1.3 holds the perturbation function:

```python
import sympy as sp

# Variables for the perturbation function (for SymPy)
variable_names = ["x", "y", "z"]
x, y, z = sp.symbols(variable_names)

# Set the parameters for your perturbation function
AMPLITUDE = 0.05
WAVELENGTH = 1.0
PHASE = 0.0

# Define the perturbation function
custom_sympy_function = AMPLITUDE * sp.sin(2 * sp.pi * x / WAVELENGTH + PHASE) * sp.sin(
    2 * sp.pi * y / WAVELENGTH)
```

`custom_sympy_function` is the displacement as a SymPy expression of `x`, `y` and `z`. The default is a product of sine waves along x and y, set by `AMPLITUDE`, `WAVELENGTH` and `PHASE`.

## 4. Run and read the result

Run the notebook with *Run* > *Run All*. The notebook shows the perturbed material from the top and from the side and passes it back with `set_materials`, as in [Structure Notebooks](overview.md#5-pass-the-result-back).

## 5. Interactive JupyterLite notebook

The interactive JupyterLite notebook for creating a custom perturbation can be accessed below.

{% with origin_url=config.extra.jupyterlite.origin_url %}
{% with notebooks_path_root=config.extra.jupyterlite.notebooks_path_root %}
{% with notebook_name='create_perturbation_custom.ipynb' %}
{% include 'jupyterlite_embed.html' %}
{% endwith %}
{% endwith %}
{% endwith %}

## 6. Related

The specific example [Ripple Perturbation in Graphene](../../materials/specific/perturbation-ripples-graphene.md) uses this notebook.
