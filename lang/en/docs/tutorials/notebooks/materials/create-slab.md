---
tags:
  - notebooks
  - jupyterlite
  - P-2D-SLB

hide:
  - tags
# YAML header
render_macros: true
---

# Create a Slab with Specified Termination

## 1. Introduction

The `create_slab.ipynb` notebook creates one or several slabs with a given termination and thickness from a bulk material.

## 2. Open the notebook

In [JupyterLite](overview.md#2-open-a-notebook), the notebook is `made/create_slab.ipynb`, entry 1.2.1 "Slabs. Create a slab from a bulk material" of `made/Introduction.ipynb`.

## 3. Set the parameters

The notebook takes the first of the [input materials](overview.md#3-select-the-input-materials).

Cell 1.1 holds the parameters:

```python
# Enable interactive selection of terminations via UI prompt
IS_TERMINATIONS_SELECTION_INTERACTIVE = False

MILLER_INDICES = (0, 0, 1)
THICKNESS = 3  # in atomic layers
THICKNESSES = [] # for multiple slabs with different thicknesses, e.g., [3, 5, 7]
VACUUM = 10.0  # in angstroms
XY_SUPERCELL_MATRIX = [[1, 0], [0, 1]]
USE_ORTHOGONAL_C = True
USE_CONVENTIONAL_CELL = True

# Stoichiometric formula of the slab termination to be used.
SLAB_TERMINATION_FORMULA = None
# if None, the index of all possible terminations will be used
TERMINATION_INDEX = 0
```

A list in `THICKNESSES` creates one slab per thickness instead of `THICKNESS`. [`MILLER_INDICES`](overview.md#41-orientation-thickness-and-vacuum), [`THICKNESS`](overview.md#41-orientation-thickness-and-vacuum), [`VACUUM`](overview.md#41-orientation-thickness-and-vacuum), [`USE_ORTHOGONAL_C`](overview.md#41-orientation-thickness-and-vacuum), [`USE_CONVENTIONAL_CELL`](overview.md#41-orientation-thickness-and-vacuum) and [`XY_SUPERCELL_MATRIX`](overview.md#42-supercells-and-dimensions) are common to the structure notebooks.

Section 2 lists the terminations of the surface in the order `TERMINATION_INDEX` counts them. [`SLAB_TERMINATION_FORMULA`](overview.md#43-termination) and [`IS_TERMINATIONS_SELECTION_INTERACTIVE`](overview.md#47-display-and-interactive-selection) are common to the structure notebooks.

## 4. Run and read the result

Run the notebook with *Run* > *Run All*. The notebook shows a slab for each possible termination from the side and prints the list of terminations. It then shows the slabs it created, each named with its thickness in layers (for example `3L`), and passes them back with `set_materials`, as in [Structure Notebooks](overview.md#5-pass-the-result-back).

## 5. Interactive JupyterLite notebook

The interactive JupyterLite notebook for creating a slab can be accessed below.

{% with origin_url=config.extra.jupyterlite.origin_url %}
{% with notebooks_path_root=config.extra.jupyterlite.notebooks_path_root %}
{% with notebook_name='create_slab.ipynb' %}
{% include 'jupyterlite_embed.html' %}
{% endwith %}
{% endwith %}
{% endwith %}

## 6. Related

The following specific examples use this notebook: [Island Surface Defect in TiN](../../materials/specific/defect-surface-island-titanium-nitride.md), [High-k Metal Gate Stack](../../materials/specific/heterostructure-silicon-silicon-dioxide-hafnium-dioxide-titanium-nitride.md), [Step Surface Defect on Pt(111)](../../materials/specific/defect-surface-step-platinum.md) and [SrTiO3 Slab](../../materials/specific/slab-strontium-titanate.md).
