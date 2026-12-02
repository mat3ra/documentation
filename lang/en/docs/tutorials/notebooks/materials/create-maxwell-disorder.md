---
tags:
  - notebooks
  - jupyterlite
  - X-3D-PER

hide:
  - tags
# YAML header
render_macros: true
---

# Add Maxwell-Boltzmann Thermal Disorder to a Material

## 1. Introduction

The `create_maxwell_disorder.ipynb` notebook adds Maxwell-Boltzmann thermal disorder to a material: it displaces each atom at random, with a variance proportional to kT/m, where T is a temperature-like parameter and m the atomic mass.

## 2. Open the notebook

In [JupyterLite](overview.md#2-open-a-notebook), the notebook is `made/create_maxwell_disorder.ipynb`, entry 5.1.1 "Maxwell-Boltzmann thermal disorder" of `made/Introduction.ipynb`.

## 3. Set the parameters

Cell 1.1 holds the parameters:

```python
MATERIAL_INDEX = 0

# Temperature-like disorder parameter, close to temperature in eV.
DISORDER_PARAMETER = 3.0

# Random seed for reproducibility (set to None for random behavior)
RANDOM_SEED = 0

# Whether to use mass-dependent displacement (kT/m) or mass-independent (kT)
USE_MASS_DEPENDENT_DISPLACEMENT = True

# Optional: Create a supercell before applying disorder
CREATE_SUPERCELL = False
SUPERCELL_MATRIX = [[3, 0, 0], [0, 3, 0], [0, 0, 3]]
```

`MATERIAL_INDEX` picks the [input material](overview.md#3-select-the-input-materials) to use.

`DISORDER_PARAMETER` is the temperature-like parameter T. `USE_MASS_DEPENDENT_DISPLACEMENT = False` makes the variance independent of the atomic mass. `RANDOM_SEED` fixes the displacements; with `None`, each run draws new ones.

`CREATE_SUPERCELL = True` builds the [supercell](overview.md#42-supercells-and-dimensions) `SUPERCELL_MATRIX` before the atoms are displaced.

## 4. Run and read the result

Run the notebook with *Run* > *Run All*. The notebook prints the number of atoms, shows the displaced material, names it `<material> + Maxwell Disorder (T=<DISORDER_PARAMETER>)` and passes it back with `set_materials`, as in [Structure Notebooks](overview.md#5-pass-the-result-back).

## 5. Interactive JupyterLite notebook

The interactive JupyterLite notebook for adding thermal disorder can be accessed below.

{% with origin_url=config.extra.jupyterlite.origin_url %}
{% with notebooks_path_root=config.extra.jupyterlite.notebooks_path_root %}
{% with notebook_name='create_maxwell_disorder.ipynb' %}
{% include 'jupyterlite_embed.html' %}
{% endwith %}
{% endwith %}
{% endwith %}
