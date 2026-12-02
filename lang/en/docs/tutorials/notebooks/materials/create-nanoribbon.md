---
tags:
  - notebooks
  - jupyterlite
  - P-0D-NRB

hide:
  - tags
# YAML header
render_macros: true
---

# Create a Nanoribbon of a 2D Material

## 1. Introduction

The `create_nanoribbon.ipynb` notebook creates a nanoribbon from a 2D material with a hexagonal lattice.

## 2. Open the notebook

In [JupyterLite](overview.md#2-open-a-notebook), the notebook is `made/create_nanoribbon.ipynb`, entry 1.4.1 "Nanoribbons. Create nanoribbons from 2D materials" of `made/Introduction.ipynb`.

## 3. Set the parameters

Cell 1.1 holds the parameters:

```python
# Index in the list of materials, to access as materials[MATERIAL_INDEX]
MATERIAL_INDEX = 0

# Widths and lengths are in number of unit cells
WIDTH = 4 # in unit cells
LENGTH = 10 # in unit cells
VACUUM_WIDTH = 10.0 # in Angstroms
VACUUM_LENGTH = 10.0 # in Angstroms
EDGE_TYPE = "zigzag" # "zigzag" or "armchair"
```

`MATERIAL_INDEX` picks the [input material](overview.md#3-select-the-input-materials) to use.

`WIDTH` and `LENGTH` are the size of the nanoribbon in unit cells, and `VACUUM_WIDTH` and `VACUUM_LENGTH` the vacuum along each direction in angstroms. `EDGE_TYPE` is `"zigzag"` or `"armchair"`.

## 4. Run and read the result

Run the notebook with *Run* > *Run All*. The notebook shows the nanoribbon and passes it back with `set_materials`, as in [Structure Notebooks](overview.md#5-pass-the-result-back).

## 5. Interactive JupyterLite notebook

The interactive JupyterLite notebook for creating a nanoribbon can be accessed below.

{% with origin_url=config.extra.jupyterlite.origin_url %}
{% with notebooks_path_root=config.extra.jupyterlite.notebooks_path_root %}
{% with notebook_name='create_nanoribbon.ipynb' %}
{% include 'jupyterlite_embed.html' %}
{% endwith %}
{% endwith %}
{% endwith %}

## 6. Related

The following specific examples use this notebook: [Vacancy Defect in h-BN](../../materials/specific/defect-point-vacancy-boron-nitride.md) and [Ripple Perturbation in Graphene](../../materials/specific/perturbation-ripples-graphene.md).
