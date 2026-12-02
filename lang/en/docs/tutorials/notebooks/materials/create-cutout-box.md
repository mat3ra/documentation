---
tags:
  - notebooks
  - jupyterlite
  - X-0D-CUT

hide:
  - tags
# YAML header
render_macros: true
---

# Create Slab with Box Cutout

## 1. Introduction

The `create_cutout_box.ipynb` notebook creates a slab from a bulk material and removes the atoms inside a box, defined by its minimum and maximum coordinates along x, y and z.

## 2. Open the notebook

In [JupyterLite](overview.md#2-open-a-notebook), the notebook is `made/create_cutout_box.ipynb`, entry 1.4.5 "Box-cutout. Create a slab with a box cutout" of `made/Introduction.ipynb`.

## 3. Set the parameters

The notebook builds the slab from the first of the [input materials](overview.md#3-select-the-input-materials).

Cell 1.1 holds the parameters:

```python
# Box cutout parameters
MIN_COORDINATE = [0.25, 0.25, 0.5]
MAX_COORDINATE = [0.75, 0.75, 1]
USE_CARTESIAN_COORDINATES = False

# Slab parameters for creating a new slab if provided material is not a slab
DEFAULT_SLAB_PARAMETERS = {
    "miller_indices": (0, 0, 1),
    "thickness": 6,
    "vacuum": 10.0,
    "use_orthogonal_c": True,
    "xy_supercell_matrix": [[10, 0], [0, 10]]
}
```

`MIN_COORDINATE` and `MAX_COORDINATE` are opposite vertices of the box, in crystal coordinates, or in angstroms with `USE_CARTESIAN_COORDINATES = True`.

`DEFAULT_SLAB_PARAMETERS` sets the slab: Miller indices, thickness in atomic layers, vacuum in angstroms, an orthogonal third lattice vector, and the supercell in the surface plane.

## 4. Run and read the result

Run the notebook with *Run* > *Run All*. The notebook shows the slab and the slab with the cutout from the top and from the side, appends `with box cutout` to the name and passes it back with `set_materials`, as in [Structure Notebooks](overview.md#5-pass-the-result-back).

## 5. Interactive JupyterLite notebook

The interactive JupyterLite notebook for creating a slab with a box cutout can be accessed below.

{% with origin_url=config.extra.jupyterlite.origin_url %}
{% with notebooks_path_root=config.extra.jupyterlite.notebooks_path_root %}
{% with notebook_name='create_cutout_box.ipynb' %}
{% include 'jupyterlite_embed.html' %}
{% endwith %}
{% endwith %}
{% endwith %}
