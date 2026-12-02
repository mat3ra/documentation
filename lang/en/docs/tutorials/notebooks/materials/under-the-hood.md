---
tags:
  - notebooks
  - jupyterlite

hide:
  - tags
# YAML header
render_macros: true
---

# Under the Hood

## 1. Introduction

Learn the conventions the structure notebooks share, as a basis for writing a transformation of one's own: the runtimes they work in (Pyodide in JupyterLite, or a Python kernel), how packages are installed, how materials pass in and out with `get_materials`, `set_materials` and the `uploads` folder, and the substrate and film convention of the interface notebooks. The notebook holds text only.

## 2. Open the notebook

In [JupyterLite](overview.md#2-open-a-notebook), the notebook is `made/under_the_hood.ipynb`, entry 7.1.1 "More info about the conventions used" of `made/Introduction.ipynb`.

## 3. Interactive JupyterLite notebook

The interactive JupyterLite notebook for the conventions of the notebooks can be accessed below.

{% with origin_url=config.extra.jupyterlite.origin_url %}
{% with notebooks_path_root=config.extra.jupyterlite.notebooks_path_root %}
{% with notebook_name='under_the_hood.ipynb' %}
{% include 'jupyterlite_embed.html' %}
{% endwith %}
{% endwith %}
{% endwith %}
