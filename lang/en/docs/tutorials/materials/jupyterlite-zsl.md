---
tags:
  - interface
  - strain-matching
  - C-2D-INT-Z

hide:
  - tags
# YAML header
render_macros: true
---

# Interface with Minimal Strain (ZSL)

## 1. Introduction

The `create_interface_with_min_strain_zsl.ipynb` notebook builds an interface between two materials with minimal strain, using the Zur and McGill superlattice (ZSL) matching [algorithm](https://doi.org/10.1063/1.3330840){:target='_blank'}. It creates a substrate slab and a film slab, searches the superlattices that match them, and builds the interface from the selected match.

## 2. Open the notebook

In [JupyterLite](../notebooks/materials/overview.md#2-open-a-notebook), the notebook is `made/create_interface_with_min_strain_zsl.ipynb`, entry 2.1.1 "Interface with Zur and McGill Superlattice (ZSL) strain matching" of `made/Introduction.ipynb`.

## 3. Set the parameters

Cell 1.1 holds the parameters:

```python
FILM_INDEX = 1  # Index in the list of materials, to access as materials[FILM_INDEX]
FILM_MILLER_INDICES = (0, 0, 1)
FILM_THICKNESS = 1  # in atomic layers
FILM_TERMINATION_FORMULA = None  # if None, the first termination will be used
FILM_VACUUM = 0.0  # in angstroms
FILM_XY_SUPERCELL_MATRIX = [[1, 0], [0, 1]]
FILM_USE_ORTHOGONAL_C = True

SUBSTRATE_INDEX = 0
SUBSTRATE_MILLER_INDICES = (0, 0, 1)
SUBSTRATE_THICKNESS = 3  # in atomic layers
SUBSTRATE_TERMINATION_FORMULA = None  # if None, the first termination will be used
SUBSTRATE_VACUUM = 0.0  # in angstroms
SUBSTRATE_XY_SUPERCELL_MATRIX = [[1, 0], [0, 1]]
SUBSTRATE_USE_ORTHOGONAL_C = True

INTERFACE_DISTANCE = 3.0  # Gap between substrate and film, in Angstrom. If None, calculated automatically using RDF
INTERFACE_VACUUM = 10.0  # Vacuum over film, in Angstrom
CENTER_IN_Z = True  # Centre the interface along z in the cell

# Whether to convert materials to conventional cells before creating slabs.
# To create interfaces with smaller cells, set this flag to False. (and pass already conventional cells as input)
USE_CONVENTIONAL_CELL = True

# Maximum area for the superlattice search algorithm (the final interface area will be smaller)
MAX_AREA = 150  # in Angstrom^2
# Additional fine-tuning parameters (increase values to get more strained matches):
MAX_AREA_TOLERANCE = 0.09  # in Angstrom^2
MAX_LENGTH_TOLERANCE = 0.05
MAX_ANGLE_TOLERANCE = 0.02

# Whether to reduce the resulting interface cell to the primitive cell after the interface creation.
# If the reduction causes unexpected results, try increasing the `MAX_AREA` for search.
REDUCE_RESULT_CELL_TO_PRIMITIVE = True
```

`SUBSTRATE_INDEX` and `FILM_INDEX` pick the substrate and the film from the [input materials](../notebooks/materials/overview.md#3-select-the-input-materials); with one input material, it is used as both. `INTERFACE_DISTANCE = None` estimates the gap from the radial distribution functions of the two materials. `selected_index` in cell 2.9 picks the match, 0 being the one with the lowest strain and the fewest atoms. The `SUBSTRATE_` and `FILM_` variables set each slab, with the [orientation, thickness and vacuum](../notebooks/materials/overview.md#41-orientation-thickness-and-vacuum), the [supercell](../notebooks/materials/overview.md#42-supercells-and-dimensions) and the [termination](../notebooks/materials/overview.md#43-termination) common to the structure notebooks. [`MAX_AREA` and the tolerances](../notebooks/materials/overview.md#44-matching-and-tolerances), [`INTERFACE_DISTANCE`](../notebooks/materials/overview.md#45-placement-and-coordinates) and [`INTERFACE_VACUUM`](../notebooks/materials/overview.md#41-orientation-thickness-and-vacuum) are common to the structure notebooks.

## 4. Run and read the result

Run the notebook with *Run* > *Run All*. Cell 2.8 plots the matches found by strain and number of atoms, and section 4 shows the interface from the top and from the side.

The builder labels each atom with the part it belongs to: 0 for the substrate and 1 for the film. The interface is named `<film>-<substrate>, Interface, Strain <strain>pct`, with the formula and Miller indices of each slab. The last cell calls `set_materials(interface)`, which passes the interface to Materials Designer and writes it to the `uploads` folder, as in [Structure Notebooks](../notebooks/materials/overview.md#5-pass-the-result-back).

## 5. Interactive JupyterLite notebook

The interactive JupyterLite notebook for creating an interface with minimal strain can be accessed below.

{% with origin_url=config.extra.jupyterlite.origin_url %}
{% with notebooks_path_root=config.extra.jupyterlite.notebooks_path_root %}
{% with notebook_name='create_interface_with_min_strain_zsl.ipynb' %}
{% include 'jupyterlite_embed.html' %}
{% endwith %}
{% endwith %}
{% endwith %}

## 6. Related

The [Valence Band Offset notebook](../notebooks/simulations/valence-band-offset.md) computes the valence band offset of the interface this notebook saves.

The following specific examples build their interfaces with this notebook: [Cu / SiO2 Interface](specific/interface-3d-3d-copper-silicon-dioxide.md), [Graphene / SiO2 Interface](specific/interface-2d-3d-graphene-silicon-dioxide.md), [High-k Metal Gate Stack](specific/heterostructure-silicon-silicon-dioxide-hafnium-dioxide-titanium-nitride.md) and [Gr/Ni(111) Interface Optimization](specific/optimization-interface-film-xy-position-graphene-nickel.md).

The [pymatgen documentation](https://pymatgen.org/pymatgen.analysis.interfaces.html){:target='_blank'} describes the ZSL implementation the notebook uses.
