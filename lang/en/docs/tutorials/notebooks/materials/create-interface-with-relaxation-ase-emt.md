---
tags:
  - notebooks
  - jupyterlite
  - C-2D-INT-Z

hide:
  - tags
# YAML header
render_macros: true
---

# Relax Interface Using EMT Potential

## 1. Introduction

The `create_interface_with_relaxation_ase_emt.ipynb` notebook relaxes the atomic positions of an interface with the [EMT potential](https://wiki.fysik.dtu.dk/ase/ase/calculators/emt.html){:target='_blank'} and the BFGS optimizer of ASE. EMT covers Al, Cu, Ag, Au, Ni, Pd and Pt, and H, C, N and O in a limited way; for an interface with other elements, the relaxation is not performed.

## 2. Open the notebook

In [JupyterLite](overview.md#2-open-a-notebook), the notebook is `made/create_interface_with_relaxation_ase_emt.ipynb`, entry 2.1.2 "Interface with ASE EMT Relaxation" of `made/Introduction.ipynb`.

## 3. Set the parameters

The input material is an interface, for example the one the [Interface with Minimal Strain (ZSL)](../../materials/jupyterlite-zsl.md) notebook creates.

Cell 1.1 holds the parameters:

```python
MATERIAL_INDEX = 0 # Index of the material in the list of materials, should be an interface
# Maximum force tolerance for the relaxation to stop, in eV/Å
FMAX = 0.05
```

`MATERIAL_INDEX` picks the interface from the [input materials](overview.md#3-select-the-input-materials). `FMAX` is the maximum force at which the relaxation stops, in eV/&#8491;. Cell 2.1 sets the calculator and the optimizer.

## 4. Run and read the result

Run the notebook with *Run* > *Run All*. The notebook plots the energy at each optimization step, shows the interface before and after the relaxation, and prints the energies of the starting and the relaxed interface and the interfacial energy, in eV. It appends `, Relaxed with EMT` to the name and passes it back with `set_materials`, as in [Structure Notebooks](overview.md#5-pass-the-result-back).

## 5. Interactive JupyterLite notebook

The interactive JupyterLite notebook for relaxing an interface with the EMT potential can be accessed below.

{% with origin_url=config.extra.jupyterlite.origin_url %}
{% with notebooks_path_root=config.extra.jupyterlite.notebooks_path_root %}
{% with notebook_name='create_interface_with_relaxation_ase_emt.ipynb' %}
{% include 'jupyterlite_embed.html' %}
{% endwith %}
{% endwith %}
{% endwith %}
