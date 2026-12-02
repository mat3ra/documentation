---
tags:
  - notebooks
  - jupyterlite
  - P-2D-MNL

hide:
  - tags
# YAML header
render_macros: true
---

# Create a Monolayer

## 1. Introduction

The `create_monolayer.ipynb` notebook creates a monolayer from a bulk material.

## 2. Open the notebook

In [JupyterLite](overview.md#2-open-a-notebook), the notebook is `made/create_monolayer.ipynb`, entry 1.2.2 "Monolayers. Create a monolayer from a bulk material" of `made/Introduction.ipynb`.

## 3. Set the parameters

The notebook takes the first of the [input materials](overview.md#3-select-the-input-materials).

Cell 1.1 holds the parameters:

```python
XY_SUPERCELL_MATRIX = [
    [3, 0],
    [0, 3],
]

VACUUM = 10.0  # Angstrom
```

[`XY_SUPERCELL_MATRIX`](overview.md#42-supercells-and-dimensions) and [`VACUUM`](overview.md#41-orientation-thickness-and-vacuum) are common to the structure notebooks.

## 4. Run and read the result

Run the notebook with *Run* > *Run All*. The notebook shows the monolayer from the top and from the side and passes it back with `set_materials`, as in [Structure Notebooks](overview.md#5-pass-the-result-back).

## 5. Interactive JupyterLite notebook

The interactive JupyterLite notebook for creating a monolayer can be accessed below.

{% with origin_url=config.extra.jupyterlite.origin_url %}
{% with notebooks_path_root=config.extra.jupyterlite.notebooks_path_root %}
{% with notebook_name='create_monolayer.ipynb' %}
{% include 'jupyterlite_embed.html' %}
{% endwith %}
{% endwith %}
{% endwith %}
