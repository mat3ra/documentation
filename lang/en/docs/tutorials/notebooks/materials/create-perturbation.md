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

# Create a Perturbation in a Material

## 1. Introduction

The `create_perturbation.ipynb` notebook perturbs a supercell of a material: it displaces the atoms by a smooth function of their coordinates, a sine wave by default.

## 2. Open the notebook

In [JupyterLite](overview.md#2-open-a-notebook), the notebook is `made/create_perturbation.ipynb`, entry 5.2.1 "Perturbation using sine wave" of `made/Introduction.ipynb`.

## 3. Set the parameters

Cell 1.1 holds the parameters:

```python
# string representation of the perturbation function, function of x, y, z variables
perturbation_function = "0.5 * sin (2 * pi * x) "

USE_CARTESIAN_COORDINATES = False

SUPERCELL_MATRIX = [[30, 0, 0], [0, 30, 0], [0, 0, 1]]

PRESERVE_GEODESIC_DISTANCE = False
```

`perturbation_function` is the displacement, a string expression of `x`, `y` and `z`, in the [coordinates](overview.md#45-placement-and-coordinates) that `USE_CARTESIAN_COORDINATES` selects.

[`SUPERCELL_MATRIX`](overview.md#42-supercells-and-dimensions) builds the supercell of the first of the [input materials](overview.md#3-select-the-input-materials) that is perturbed.

`PRESERVE_GEODESIC_DISTANCE = True` keeps the distances between the atoms along the perturbed surface and scales the cell to match the periodic boundary conditions.

## 4. Run and read the result

Run the notebook with *Run* > *Run All*. The notebook shows the supercell, then the perturbed material from the top and from the side, and passes it back with `set_materials`, as in [Structure Notebooks](overview.md#5-pass-the-result-back).

## 5. Interactive JupyterLite notebook

The interactive JupyterLite notebook for creating a perturbation can be accessed below.

{% with origin_url=config.extra.jupyterlite.origin_url %}
{% with notebooks_path_root=config.extra.jupyterlite.notebooks_path_root %}
{% with notebook_name='create_perturbation.ipynb' %}
{% include 'jupyterlite_embed.html' %}
{% endwith %}
{% endwith %}
{% endwith %}
