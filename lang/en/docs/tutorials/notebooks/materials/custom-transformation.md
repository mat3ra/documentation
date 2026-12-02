---
tags:
  - notebooks
  - jupyterlite

hide:
  - tags
# YAML header
render_macros: true
---

# Custom Transformation

## 1. Introduction

The `custom_transformation.ipynb` notebook is a starting point for a custom transformation of materials in Python. It loads the materials, applies the transformation and passes the result back to Materials Designer.

## 2. Open the notebook

In [JupyterLite](overview.md#2-open-a-notebook), the notebook is `made/custom_transformation.ipynb`, entry 6.3.1 "Custom Transformation" of `made/Introduction.ipynb`.

## 3. Set the parameters

The notebook takes the [input materials](overview.md#3-select-the-input-materials) or, when there are none, graphene from Standata.

Cell 3 holds the transformation:

```python
new_material = materials[0]
```

The default transformation passes the first material through unchanged; the Python code of the transformation replaces it.

## 4. Run and read the result

Run the notebook with *Run* > *Run All*. The notebook shows the result, names it `Custom Transformed Material` and passes it back with `set_materials`, as in [Structure Notebooks](overview.md#5-pass-the-result-back).

## 5. Interactive JupyterLite notebook

The interactive JupyterLite notebook for custom transformations can be accessed below.

{% with origin_url=config.extra.jupyterlite.origin_url %}
{% with notebooks_path_root=config.extra.jupyterlite.notebooks_path_root %}
{% with notebook_name='custom_transformation.ipynb' %}
{% include 'jupyterlite_embed.html' %}
{% endwith %}
{% endwith %}
{% endwith %}
