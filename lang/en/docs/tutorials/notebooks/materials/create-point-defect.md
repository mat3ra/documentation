---
tags:
  - notebooks
  - jupyterlite
  - D-0D-SUB
  - D-0D-VAC
  - D-0D-INT

hide:
  - tags
# YAML header
render_macros: true
---

# Create Multiple Point Defects in a Bulk Material

## 1. Introduction

The `create_point_defect.ipynb` notebook creates vacancies, substitutions and interstitials in a supercell of a bulk material.

## 2. Open the notebook

In [JupyterLite](overview.md#2-open-a-notebook), the notebook is `made/create_point_defect.ipynb`, entry 3.3.1 "Point Defects: vacancy, substitution, interstitial · ·" of `made/Introduction.ipynb`.

## 3. Set the parameters

Cell 1.1 holds the parameters:

```python
from types import SimpleNamespace

# Selected material will be used as a unit cell to create a supercell first.
SUPERCELL_MATRIX = [[3, 0, 0], [0, 3, 0], [0, 0, 3]]

DEFECT_CONFIGS = [
    {
        "type": "substitution",
        "coordinate": [0.0, 0.0, 0.0],  # Crystal coordinates
        "element": "C",
        "placement_method": "closest_site",
    },

    {
        "type": "vacancy",
        "coordinate": [0.25, 0.25, 0.25],  # Crystal coordinates
        "placement_method": "closest_site",
    },

    {
        "type": "interstitial",
        "coordinate": [0.75, 0.75, 0.75],  # Crystal coordinates
        "element": "N",
        "placement_method": "voronoi_site",
    },
]

DEFECT_CONFIGS = [SimpleNamespace(**defect_config) for defect_config in DEFECT_CONFIGS]
```

`SUPERCELL_MATRIX` builds the supercell from the first of the [input materials](overview.md#3-select-the-input-materials).

Each entry of `DEFECT_CONFIGS` is one defect. `type` is `"vacancy"`, `"substitution"` or `"interstitial"`, `coordinate` the position in crystal coordinates, and `element` the chemical element of a substitution or an interstitial. `placement_method` resolves the position: `"closest_site"` for a vacancy or a substitution, `"exact_coordinate"` or `"voronoi_site"` for an interstitial.

## 4. Run and read the result

Run the notebook with *Run* > *Run All*. The notebook prints each defect and the number of atoms before and after, shows the supercell before and after the defects are created, names the result `<material> with <N> defects` and passes it back with `set_materials`, as in [Structure Notebooks](overview.md#5-pass-the-result-back).

## 5. Interactive JupyterLite notebook

The interactive JupyterLite notebook for creating point defects can be accessed below.

{% with origin_url=config.extra.jupyterlite.origin_url %}
{% with notebooks_path_root=config.extra.jupyterlite.notebooks_path_root %}
{% with notebook_name='create_point_defect.ipynb' %}
{% include 'jupyterlite_embed.html' %}
{% endwith %}
{% endwith %}
{% endwith %}

## 6. Related

The following specific examples use this notebook: [Interstitial Defect in SnO](../../materials/specific/defect-point-interstitial-tin-oxide.md), [Substitutional Defects in Graphene](../../materials/specific/defect-point-substitution-graphene.md), [Vacancy Defect in h-BN](../../materials/specific/defect-point-vacancy-boron-nitride.md) and [Island Surface Defect in TiN](../../materials/specific/defect-surface-island-titanium-nitride.md).
