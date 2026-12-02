---
tags:
  - notebooks
  - jupyterlite
  - P-0D-NPR

hide:
  - tags
# YAML header
render_macros: true
---

# Create a Cluster from a Bulk Material

## 1. Introduction

The `create_cluster_sphere.ipynb` notebook creates a spherical cluster with a given radius and crystal orientation along the z axis from a bulk material.

## 2. Open the notebook

In [JupyterLite](overview.md#2-open-a-notebook), the notebook is `made/create_cluster_sphere.ipynb`, entry 1.4.2 "Spherical Cluster. Create a spherical cluster from a bulk material" of `made/Introduction.ipynb`.

## 3. Set the parameters

The notebook takes the first of the [input materials](overview.md#3-select-the-input-materials).

Cell 1.1 holds the parameters:

```python
RADIUS = 4.5  # in Angstroms
VACUUM = 10.0  # in Angstroms on each side
Z_ORIENTATION = (0, 0, 1)  # Miller indices of the slab orientation along the z-axis for the cluster
```

`RADIUS` is the radius of the sphere in angstroms, and `Z_ORIENTATION` the Miller indices of the crystal planes normal to z. [`VACUUM`](overview.md#41-orientation-thickness-and-vacuum) is common to the structure notebooks.

## 4. Run and read the result

Run the notebook with *Run* > *Run All*. The notebook shows the block of the crystal and the cluster cut from it, sets a cubic lattice, names the cluster `<material> Cluster R=<RADIUS>A` and passes it back with `set_materials`, as in [Structure Notebooks](overview.md#5-pass-the-result-back).

## 5. Interactive JupyterLite notebook

The interactive JupyterLite notebook for creating a spherical cluster can be accessed below.

{% with origin_url=config.extra.jupyterlite.origin_url %}
{% with notebooks_path_root=config.extra.jupyterlite.notebooks_path_root %}
{% with notebook_name='create_cluster_sphere.ipynb' %}
{% include 'jupyterlite_embed.html' %}
{% endwith %}
{% endwith %}
{% endwith %}
