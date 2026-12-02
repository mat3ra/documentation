---
tags:
  - notebooks
  - jupyterlite
  - materials

hide:
  - tags
# YAML header
render_macros: true
---

# Structure Notebooks

## 1. Introduction

Structure notebooks build and transform materials in Python. They live in the [`other/materials_designer`](https://github.com/mat3ra/api-examples/tree/main/other/materials_designer){:target='_blank'} folder of the API examples repository. The pages in this section follow the notebook's `Introduction.ipynb`, which lists the notebooks by M-CODE: Domain, then Dimensionality, then Category. The steps shared by all notebooks are described once on this page.

## 2. Open a notebook

The notebooks are reached through the "Advanced > [JupyterLite Transformation]({{ interface_url }}/materials-designer/header-menu/advanced/jupyterlite-dialog/)" menu item of [Materials Designer]({{ interface_url }}/materials-designer/overview/). In the dialog, `Introduction.ipynb` lists the notebooks, one link per notebook. The same notebooks open in a browser tab without Materials Designer, as described in [Accessing JupyterLite]({{ interface_url }}/jupyterlite/accessing-jupyterlite/).

## 3. Select the input materials

The materials selected in the dialog's *Input Materials* drop-down are read by `get_materials(globals())`. When none is selected, the notebook loads the materials saved in its `uploads` folder. Several notebooks pick one of them by `MATERIAL_INDEX`, and the interface notebooks pick the substrate and the film by `SUBSTRATE_INDEX` and `FILM_INDEX`: the position of the material in the list, starting from 0.

Materials are added to Materials Designer from the account's collection by [Import]({{ interface_url }}/materials-designer/header-menu/input-output/import/), or from the Standard Materials Dataset by [Import from Standata]({{ interface_url }}/materials-designer/header-menu/input-output/standata-import/). Structures in files are converted by `import_materials_from_files.ipynb`, as in [Import from Files](../../materials/import-from-files.md), and structures from the JARVIS database by `import_material_from_jarvis_db_entry.ipynb`.

## 4. Set the parameters and run

The parameters are named constants in the first cells of each notebook; the default values run as they are. The notebook runs with *Run* > *Run All*, as shown on the [JupyterLite Transformation]({{ interface_url }}/materials-designer/header-menu/advanced/jupyterlite-dialog/) page.

## 5. Pass the result back

The last cell calls `set_materials`. It sends the materials to the dialog's *Materials Out* drop-down, where **Submit** adds them to Materials Designer, and writes each of them to the `uploads` folder as a JSON file named after the material. The [simulation notebooks](../simulations/overview.md) load materials from that folder by name. [Data Exchange]({{ interface_url }}/jupyterlite/data-exchange/) describes both directions.
