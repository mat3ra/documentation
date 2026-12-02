---
tags:
  - notebooks
  - jupyterlite

hide:
  - tags
# YAML header
render_macros: true
---

# Import 2D Material from JARVIS Database

## 1. Introduction

The `import_material_from_jarvis_db_entry.ipynb` notebook imports structures from the [JARVIS-DFT](https://jarvis.nist.gov/){:target='_blank'} database of the National Institute of Standards and Technology (NIST) by their IDs and converts them to materials.

## 2. Open the notebook

In [JupyterLite](overview.md#2-open-a-notebook), the notebook is `made/import_material_from_jarvis_db_entry.ipynb`, entry 6.1.3 "Import from JARVIS-NIST" of `made/Introduction.ipynb`.

## 3. Set the parameters

Cell 1 holds the parameters:

```python
# Note: JVASP-670 is an entry for MoTe2 and JVASP-6838 is an entry for GaTe
JARVIS_IDS = [
    "JVASP-670",
    "JVASP-6838",
]
```

`JARVIS_IDS` lists the IDs of the entries, which are found in the [JARVIS-DFT monolayer data](https://figshare.com/articles/dataset/Monolayer_data_for_heterostructure/22344571){:target='_blank'}. The notebook reads both the 2D and the 3D datasets, so IDs of either work.

## 4. Run and read the result

Run the notebook with *Run* > *Run All*. The notebook downloads the datasets and shows them as a table, then shows the selected structures and passes them back with `set_materials`, as in [Structure Notebooks](overview.md#5-pass-the-result-back).

## 5. Interactive JupyterLite notebook

The interactive JupyterLite notebook for importing materials from JARVIS can be accessed below.

{% with origin_url=config.extra.jupyterlite.origin_url %}
{% with notebooks_path_root=config.extra.jupyterlite.notebooks_path_root %}
{% with notebook_name='import_material_from_jarvis_db_entry.ipynb' %}
{% include 'jupyterlite_embed.html' %}
{% endwith %}
{% endwith %}
{% endwith %}
