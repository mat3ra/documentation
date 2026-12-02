---
tags:
  - notebooks
  - jupyterlite
  - C-2D-HST

hide:
  - tags
# YAML header
render_macros: true
---

# Create a Heterostructure

## 1. Introduction

The `create_heterostructure_example.ipynb` notebook creates a heterostructure of any number of layers with one call of `create_heterostructure`, which matches the strain between the slabs and stacks them.

## 2. Open the notebook

In [JupyterLite](overview.md#2-open-a-notebook), the notebook is `made/create_heterostructure_example.ipynb`, entry 2.1.5 "Heterostructure with multiple consecutive layers" of `made/Introduction.ipynb`.

## 3. Set the parameters

Cell 1 holds the parameters:

```python
from types import SimpleNamespace

# Structure parameters for each layer - add or remove layers as needed
STRUCTURE_PARAMS = [
    SimpleNamespace(
        # First material (substrate)
        name="Silicon",  # Material name from Standata or upload
        slab_params=SimpleNamespace(
            miller_indices=(0, 0, 1),
            thickness=3,  # atomic layers
            xy_supercell_matrix=[[1, 0], [0, 1]],
        ),
        termination_formula=None,  # Use default termination
    ),
    SimpleNamespace(
        # Second material
        name="SiO2",  # Material name from Standata or upload
        slab_params=SimpleNamespace(
            miller_indices=(1, 1, 1),
            thickness=3,  # atomic layers
        ),
        termination_formula=None,  # Use default termination
    ),
    SimpleNamespace(
        # Third material
        name="HfO2.*MCL",  # Material name from Standata or upload
        slab_params=SimpleNamespace(
            miller_indices=(0, 0, 1),
            thickness=1,  # atomic layers
        ),
        termination_formula=None,  # Use default termination
    ),
    # Add more materials here as needed...
]

# Gap distances between layers (in Angstroms)
# Length should be one less than number of materials
GAPS = [3.0, 3.0]  # Gaps between materials

# Final vacuum above the heterostructure (in Angstroms)
VACUUM = 20.0
```

Each entry of `STRUCTURE_PARAMS` is one layer, from the bottom up, and an entry is added or removed per layer. `name` is looked up in Standata, and the first matching material is used. `slab_params` sets the [orientation and thickness](overview.md#41-orientation-thickness-and-vacuum) and, optionally, the [supercell](overview.md#42-supercells-and-dimensions) of the layer, and `termination_formula` its top [termination](overview.md#43-termination).

When a name is not found in Standata, the notebook takes the [input material](overview.md#3-select-the-input-materials) at the same position, or the first one.

[`GAPS`](overview.md#45-placement-and-coordinates) holds one gap per pair of consecutive layers, and [`VACUUM`](overview.md#41-orientation-thickness-and-vacuum) is the vacuum over the stack.

## 4. Run and read the result

Run the notebook with *Run* > *Run All*. The notebook prints the Miller indices and thickness of each layer and the number of atoms, shows the heterostructure and passes it back with `set_materials`, as in [Structure Notebooks](overview.md#5-pass-the-result-back).

## 5. Interactive JupyterLite notebook

The interactive JupyterLite notebook for creating a heterostructure can be accessed below.

{% with origin_url=config.extra.jupyterlite.origin_url %}
{% with notebooks_path_root=config.extra.jupyterlite.notebooks_path_root %}
{% with notebook_name='create_heterostructure_example.ipynb' %}
{% include 'jupyterlite_embed.html' %}
{% endwith %}
{% endwith %}
{% endwith %}
