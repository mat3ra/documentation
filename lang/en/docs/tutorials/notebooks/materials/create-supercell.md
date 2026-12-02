---
tags:
  - notebooks
  - jupyterlite
  - P-3D-CRY

hide:
  - tags
# YAML header
render_macros: true
---

# Create a Supercell

## 1. Introduction

The `create_supercell.ipynb` notebook creates a supercell of a material, set either by a supercell matrix or by the number of repetitions along each lattice vector.

## 2. Open the notebook

In [JupyterLite](overview.md#2-open-a-notebook), the notebook is `made/create_supercell.ipynb`, entry 1.1.1 "Supercells. Create supercells from 3D crystals" of `made/Introduction.ipynb`.

## 3. Set the parameters

The notebook takes the first of the [input materials](overview.md#3-select-the-input-materials).

Cell 1.1 holds the parameters:

```python
SUPERCELL_MATRIX = [
    [3, 0, 0],
    [0, 3, 0],
    [0, 0, 1]
]

# or use the scaling factor
SCALING_FACTOR = None # [3, 3, 1]
```

`SUPERCELL_MATRIX` multiplies the lattice vectors of the material. With `SUPERCELL_MATRIX = None`, `SCALING_FACTOR` repeats the cell the given number of times along each lattice vector.

## 4. Run and read the result

Run the notebook with *Run* > *Run All*. The notebook shows the supercell from the top and from the side and passes it back with `set_materials`, as in [Structure Notebooks](overview.md#5-pass-the-result-back).

## 5. Interactive JupyterLite notebook

The interactive JupyterLite notebook for creating a supercell can be accessed below.

{% with origin_url=config.extra.jupyterlite.origin_url %}
{% with notebooks_path_root=config.extra.jupyterlite.notebooks_path_root %}
{% with notebook_name='create_supercell.ipynb' %}
{% include 'jupyterlite_embed.html' %}
{% endwith %}
{% endwith %}
{% endwith %}

## 6. Related

The specific example [H-Passivated Silicon (100) Surface](../../materials/specific/passivation-surface-silicon.md) uses this notebook.
