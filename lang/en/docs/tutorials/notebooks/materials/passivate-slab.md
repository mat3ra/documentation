---
tags:
  - notebooks
  - jupyterlite
  - X-2D-PAS

hide:
  - tags
# YAML header
render_macros: true
---

# Passivate Slab Surface

## 1. Introduction

The `passivate_slab.ipynb` notebook adds passivating atoms, such as hydrogen, to the surface of a slab: it finds the surface atoms and places a passivant at a given bond length from each.

## 2. Open the notebook

In [JupyterLite](overview.md#2-open-a-notebook), the notebook is `made/passivate_slab.ipynb`, entry 4.1.1 "Slab Passivation" of `made/Introduction.ipynb`.

## 3. Set the parameters

Cell 1.1 holds the parameters:

```python
# Material selection
MATERIAL_INDEX = 0  # Which material to use from input list

# Passivation parameters
PASSIVANT = "H"  # Chemical symbol of passivating atom
BOND_LENGTH = 1.0  # Distance from surface to passivant, in Angstroms
SURFACE = "top"  # Which surface to passivate: "top", "bottom" or "both"

# Surface detection parameters
SHADOWING_RADIUS = 2.5  # Radius to exclude subsurface atoms, in Angstroms
DEPTH = 5.0  # How deep to look for surface atoms, in Angstroms

BYPASS_SLAB_CREATION = False  # If True, will use input material directly

# Slab parameters for creating a new slab if previous option is set to True
DEFAULT_SLAB_PARAMETERS = {
    "miller_indices": (0, 0, 1),
    "thickness": 3,
    "vacuum": 10.0,
    "USE_ORTHOGONAL_C": True,
    "xy_supercell_matrix": [[3, 0], [0, 3]]
}

# Visualization parameters
SHOW_INTERMEDIATE_STEPS = True
CELL_REPETITIONS_FOR_VISUALIZATION = [1, 1, 1]  # Structure repeat in view
```

`MATERIAL_INDEX` picks the [input material](overview.md#3-select-the-input-materials) to use. With `BYPASS_SLAB_CREATION = False`, a material that is not a slab is turned into one with the Miller indices, thickness in atomic layers and vacuum in angstroms of `DEFAULT_SLAB_PARAMETERS`; `True` uses the material as it is.

`PASSIVANT` is the chemical element of the passivating atoms, `BOND_LENGTH` their distance from the surface atoms in angstroms, and `SURFACE` the surface passivated: `"top"`, `"bottom"` or `"both"`.

Surface atoms are searched within `DEPTH` angstroms of the surface, and `SHADOWING_RADIUS`, in angstroms, excludes the atoms below them.

## 4. Run and read the result

Run the notebook with *Run* > *Run All*. The notebook centers the slab along z, prints the passivant, the bond length, the passivated surfaces and the number of atoms, shows the passivated slab from the top and from the side and passes it back with `set_materials`, as in [Structure Notebooks](overview.md#5-pass-the-result-back).

## 5. Interactive JupyterLite notebook

The interactive JupyterLite notebook for passivating a slab surface can be accessed below.

{% with origin_url=config.extra.jupyterlite.origin_url %}
{% with notebooks_path_root=config.extra.jupyterlite.notebooks_path_root %}
{% with notebook_name='passivate_slab.ipynb' %}
{% include 'jupyterlite_embed.html' %}
{% endwith %}
{% endwith %}
{% endwith %}

## 6. Related

The specific example [H-Passivated Silicon (100) Surface](../../materials/specific/passivation-surface-silicon.md) uses this notebook.
