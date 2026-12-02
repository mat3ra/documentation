---
tags:
  - notebooks
  - jupyterlite
  - P-1D-NWR

hide:
  - tags
# YAML header
render_macros: true
---

# Create a Nanowire

## 1. Introduction

The `create_nanowire.ipynb` notebook creates a nanowire from a bulk material: it builds a slab with the given Miller indices, cuts a cylinder along its z axis and, optionally, rotates the wire to lie along x.

## 2. Open the notebook

In [JupyterLite](overview.md#2-open-a-notebook), the notebook is `made/create_nanowire.ipynb`, entry 1.3.1 "Nanowires. Create a nanowire from a bulk material" of `made/Introduction.ipynb`.

## 3. Set the parameters

The notebook takes the first of the [input materials](overview.md#3-select-the-input-materials).

Cell 1.1 holds the parameters:

```python
MILLER_INDICES= (0,0,1)  # Miller indices of the nanowire direction
RADIUS = 5.0 # Wire radius in Angstroms
LENGTH = 30.0 # Wire length in Angstroms
VACUUM = 10.0 # Vacuum thickness on the sides in Angstroms
ALIGN_ALONG_X = True
```

`RADIUS` and `LENGTH` are the size of the wire in angstroms. `ALIGN_ALONG_X = True` rotates the wire to lie along x; with `False`, it lies along z. [`MILLER_INDICES`](overview.md#41-orientation-thickness-and-vacuum) and [`VACUUM`](overview.md#41-orientation-thickness-and-vacuum) are common to the structure notebooks.

## 4. Run and read the result

Run the notebook with *Run* > *Run All*. The notebook shows the nanowire from three directions and passes it back with `set_materials`, as in [Structure Notebooks](overview.md#5-pass-the-result-back).

## 5. Interactive JupyterLite notebook

The interactive JupyterLite notebook for creating a nanowire can be accessed below.

{% with origin_url=config.extra.jupyterlite.origin_url %}
{% with notebooks_path_root=config.extra.jupyterlite.notebooks_path_root %}
{% with notebook_name='create_nanowire.ipynb' %}
{% include 'jupyterlite_embed.html' %}
{% endwith %}
{% endwith %}
{% endwith %}
