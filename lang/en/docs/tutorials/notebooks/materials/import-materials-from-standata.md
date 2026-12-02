---
tags:
  - notebooks
  - jupyterlite

hide:
  - tags
# YAML header
render_macros: true
---

# Import Materials from Standata

## 1. Introduction

The `import_materials_from_standata.ipynb` notebook imports materials from the Mat3ra Standard Materials Dataset (Standata) by name or by category.

## 2. Open the notebook

In [JupyterLite](overview.md#2-open-a-notebook), the notebook is `made/import_materials_from_standata.ipynb`, entry 6.1.1 "Import from Mat3ra Standata" of `made/Introduction.ipynb`.

## 3. Set the parameters

The notebook has no parameter cell; the names and categories are in the code. Cell 2.1 lists the names of the available materials. Cell 2.2 selects a material by its name or a part of it, `"Graphene"` by default: `get_by_name` returns every match and `get_by_name_first_match` the first one. Cell 2.3 selects the materials of the categories given to `get_by_categories`, `"2D"` and `"3D", "Insulator"` by default.

## 4. Run and read the result

Run the notebook with *Run* > *Run All*. The notebook shows the selected materials and passes the materials of the two categories back with `set_materials`, as in [Structure Notebooks](overview.md#5-pass-the-result-back).

## 5. Interactive JupyterLite notebook

The interactive JupyterLite notebook for importing materials from Standata can be accessed below.

{% with origin_url=config.extra.jupyterlite.origin_url %}
{% with notebooks_path_root=config.extra.jupyterlite.notebooks_path_root %}
{% with notebook_name='import_materials_from_standata.ipynb' %}
{% include 'jupyterlite_embed.html' %}
{% endwith %}
{% endwith %}
{% endwith %}
