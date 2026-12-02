---
tags:
  - notebooks
  - jupyterlite
  - X-1D-PAS

hide:
  - tags
# YAML header
render_macros: true
---

# Create Edge Passivation

## 1. Introduction

The `passivate_edge.ipynb` notebook passivates the edges of a material, such as a nanoribbon: it finds the atoms with fewer neighbors than in the bulk and adds passivants to them, away from their existing bonds.

## 2. Open the notebook

In [JupyterLite](overview.md#2-open-a-notebook), the notebook is `made/passivate_edge.ipynb`, entry 4.2.1 "Edge Passivation" of `made/Introduction.ipynb`.

## 3. Set the parameters

Cell 1.1 holds the parameters:

```python
# Enable interactive selection of coordination threshold
IS_COORDINATION_SELECTION_INTERACTIVE = False

# Material selection
MATERIAL_INDEX = 0

# Passivation parameters
PASSIVANT = "H"  # Chemical element for passivating atom
BOND_LENGTH = 1.09  # Distance from atom to passivant, in Angstroms

# Undercoordinated atoms search algorithm parameters
COORDINATION_THRESHOLD = 2  # Coordination threshold, below which passivation is applied to the atom
COORDINATION_SEARCH_RADIUS = 3.0  # Distance to look for neighbors for coordination, in Angstroms
NUMBER_OF_BONDS_TO_PASSIVATE = 1  # Number of bonds to passivate per undercoordinated atom

SYMMETRY_TOLERANCE = 0.1  # Tolerance for symmetry analysis of existing bonds

# Visualization parameters
SHOW_INTERMEDIATE_STEPS = True
CELL_REPETITIONS_FOR_VISUALIZATION = [1, 1, 1]  # Structure repeat in view
```

`MATERIAL_INDEX` picks the [input material](overview.md#3-select-the-input-materials), for example a nanoribbon.

[`PASSIVANT`](overview.md#46-defects-passivation-and-perturbations) and [`BOND_LENGTH`](overview.md#46-defects-passivation-and-perturbations) are common to the structure notebooks.

Atoms with a coordination number up to `COORDINATION_THRESHOLD` are passivated, each with `NUMBER_OF_BONDS_TO_PASSIVATE` passivants. Neighbors are counted within `COORDINATION_SEARCH_RADIUS` angstroms, and `SYMMETRY_TOLERANCE` is the tolerance of the analysis of the existing bonds. `IS_COORDINATION_SELECTION_INTERACTIVE = True` asks for the threshold while the notebook runs.

## 4. Run and read the result

Run the notebook with *Run* > *Run All*. The notebook plots the radial distribution function, prints the coordination numbers and their distribution, the passivation parameters and the number of atoms added, and shows the passivated material from the top and from the side. It names the result `<material> <PASSIVANT>-passivated` and passes it back with `set_materials`, as in [Structure Notebooks](overview.md#5-pass-the-result-back).

## 5. Interactive JupyterLite notebook

The interactive JupyterLite notebook for passivating edges can be accessed below.

{% with origin_url=config.extra.jupyterlite.origin_url %}
{% with notebooks_path_root=config.extra.jupyterlite.notebooks_path_root %}
{% with notebook_name='passivate_edge.ipynb' %}
{% include 'jupyterlite_embed.html' %}
{% endwith %}
{% endwith %}
{% endwith %}

## 6. Related

The specific example [H-Passivated Silicon Nanowire](../../materials/specific/passivation-edge-nanowire-silicon.md) uses this notebook.
