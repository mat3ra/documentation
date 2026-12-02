---
tags:
  - notebooks
  - jupyterlite

hide:
  - tags
# YAML header
render_macros: true
---

# Create Material Set

## 1. Introduction

The `utils_create_material_set.ipynb` notebook saves materials to the account and groups them in a materials set, ordered, as a nudged elastic band (NEB) path needs, or unordered, as for a convex hull or an equation of state. It builds no materials: they come from Materials Designer or from another notebook, such as [Create Initial/Final Materials](create-initial-final-materials.md).

## 2. Open the notebook

In [JupyterLite](overview.md#2-open-a-notebook), the notebook is `made/utils_create_material_set.ipynb`, entry 6.2.1 "Create material set (ordered or unordered)" of `made/Introduction.ipynb`.

## 3. Set the parameters

Cell 1.2 holds the parameters:

```python
# Auth / organization
ORGANIZATION_NAME = None

# Materials set on the platform (use this name in workflow notebooks)
MATERIAL_SET_NAME = "My Materials Set"
# True = path order via inSet.index (NEB); False = bag of members (hull, EOS, …)
IS_ORDERED = True

# Subfolder under uploads/ to load materials from (written there by a builder notebook via
# set_materials(materials, folder_path=f"uploads/{SUBFOLDER_NAME}")).
# None = use Input Materials (outer runtime), falling back to the uploads/ root.
SUBFOLDER_NAME = None  # e.g. "my_materials"
```

`ORGANIZATION_NAME` selects the [account](../simulations/overview.md#31-account) that owns the materials and the set.

`MATERIAL_SET_NAME` is the name of the set; an existing set with that name is reused. `IS_ORDERED = True` keeps the order of the materials, as a path needs; `False` makes an unordered set.

`SUBFOLDER_NAME` loads the materials from that subfolder of `uploads`, in the order of their file names; with `None`, the notebook takes the [input materials](overview.md#3-select-the-input-materials).

## 4. Run and read the result

Run the notebook with *Run* > *Run All* and log in when it asks, as in [Authentication in JupyterLite]({{ interface_url }}/jupyterlite/authentication/). The notebook prints and shows the materials it loaded, saves each to the account, reusing a material with the same structure, and prints the name of the set as `MATERIAL_SET = '<name>'`, the value the simulation notebooks take.

## 5. Interactive JupyterLite notebook

The interactive JupyterLite notebook for creating a material set can be accessed below.

{% with origin_url=config.extra.jupyterlite.origin_url %}
{% with notebooks_path_root=config.extra.jupyterlite.notebooks_path_root %}
{% with notebook_name='utils_create_material_set.ipynb' %}
{% include 'jupyterlite_embed.html' %}
{% endwith %}
{% endwith %}
{% endwith %}
