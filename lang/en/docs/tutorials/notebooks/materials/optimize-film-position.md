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

# Optimize Interface Film Position

## 1. Introduction

The `optimize_film_position.ipynb` notebook finds the position of the film on the substrate of an interface: it evaluates the interaction energy between film and substrate on a grid of displacements in the x-y plane and moves the film to the minimum.

## 2. Open the notebook

In [JupyterLite](overview.md#2-open-a-notebook), the notebook is `made/optimize_film_position.ipynb`, entry 2.1.6 "Optimize film position on interface" of `made/Introduction.ipynb`.

## 3. Set the parameters

The input material is an interface whose atoms are labeled 0 for the substrate and 1 for the film, as the [Interface with Minimal Strain (ZSL)](../../materials/jupyterlite-zsl.md) notebook labels them.

Cell 1.2 holds the parameters:

```python
MATERIAL_INDEX = 0  # Index of the material to optimize
# Grid parameters
GRID_SIZE = (20, 20)  # Resolution of the x-y grid
GRID_RANGE_X = (-0.5, 0.5)  # Range to search in x direction
GRID_RANGE_Y = (-0.5, 0.5)  # Range to search in y direction
USE_CARTESIAN = False  # Whether to use Cartesian coordinates

# Visualization parameters
SHOW_3D_LANDSCAPE = False  # Whether to show 3D energy landscape
STRUCTURE_REPETITIONS = [3, 3, 1]  # Repetitions for structure visualization
```

`MATERIAL_INDEX` picks the interface from the [input materials](overview.md#3-select-the-input-materials).

`GRID_SIZE` is the number of grid points along x and y, and `GRID_RANGE_X` and `GRID_RANGE_Y` the range of the displacements, in the [coordinates](overview.md#45-placement-and-coordinates) that `USE_CARTESIAN` selects. `SHOW_3D_LANDSCAPE = True` also plots the energy as a 3D surface.

## 4. Run and read the result

Run the notebook with *Run* > *Run All*. The notebook prints the optimal displacement vector, plots the energy on the grid with the minimum marked, and shows the interface before and after the displacement. It appends `Optimized XY` to the name and passes it back with `set_materials`, as in [Structure Notebooks](overview.md#5-pass-the-result-back).

## 5. Interactive JupyterLite notebook

The interactive JupyterLite notebook for optimizing the film position can be accessed below.

{% with origin_url=config.extra.jupyterlite.origin_url %}
{% with notebooks_path_root=config.extra.jupyterlite.notebooks_path_root %}
{% with notebook_name='optimize_film_position.ipynb' %}
{% include 'jupyterlite_embed.html' %}
{% endwith %}
{% endwith %}
{% endwith %}

## 6. Related

The specific example [Gr/Ni(111) Interface Optimization](../../materials/specific/optimization-interface-film-xy-position-graphene-nickel.md) uses this notebook.
