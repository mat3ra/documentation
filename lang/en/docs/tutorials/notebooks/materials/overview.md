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

Structure notebooks create materials of different types: supercells, slabs and monolayers, nanowires, nanoribbons and clusters, interfaces and heterostructures, point and surface defects, grain boundaries, passivated, perturbed and disordered structures. Each notebook builds one type of material from the materials selected in Materials Designer and returns the result to it, where it can be saved and used in calculations. The import notebooks bring materials in from files, Standata and the JARVIS database. The notebooks are open source, in the [`other/materials_designer`](https://github.com/mat3ra/api-examples/tree/main/other/materials_designer){:target='_blank'} folder of the API examples repository.

## 2. Open a notebook

The notebooks are reached through the "Advanced > [JupyterLite Transformation]({{ interface_url }}/materials-designer/header-menu/advanced/jupyterlite-dialog/)" menu item of [Materials Designer]({{ interface_url }}/materials-designer/overview/), or in a browser tab without Materials Designer, as in [Accessing JupyterLite]({{ interface_url }}/jupyterlite/accessing-jupyterlite/). In JupyterLite, the structure notebooks are in the `made` folder and the simulation notebooks in `made/workflows`; `made/Introduction.ipynb` links each structure notebook under its number and title, by [M-CODE](#6-materials-categories): Domain, then Dimensionality, then Category.

![JupyterLite with the made folder and the Introduction notebook](../../../images/tutorials/notebooks/jupyterlite-made-introduction.webp "JupyterLite with the made folder and the Introduction notebook")

## 3. Select the input materials

The notebook reads the materials selected in the dialog with `get_materials(globals())`, as in [Data Exchange]({{ interface_url }}/jupyterlite/data-exchange/), or, with none selected, the materials saved in its `uploads` folder.

`MATERIAL_INDEX` picks one of them by its position in the list, starting from 0. The notebooks that combine two materials pick them by `SUBSTRATE_INDEX` and `FILM_INDEX`; in the twisted interface notebooks, `SUBSTRATE_INDEX = None` uses the film material for both. A few notebooks take their materials by name from the Standard Materials Dataset (Standata) or from `uploads` instead, such as the layers of the heterostructure.

Materials are added to Materials Designer from the account's collection by [Import]({{ interface_url }}/materials-designer/header-menu/input-output/import/), or from Standata by [Import from Standata]({{ interface_url }}/materials-designer/header-menu/input-output/standata-import/). The notebooks of the *Import* section bring materials from Standata, from files and from the JARVIS database.

## 4. Set the parameters

The parameters are named constants in the first cells of the notebook, and the default values run as they are. Variables with the prefix `FILM_`, `SUBSTRATE_`, `PHASE_1_` or `PHASE_2_` hold a setting for one of two parts.

### 4.1. Orientation, thickness and vacuum

`MILLER_INDICES` set the orientation of a surface or of a wire, and `THICKNESS` or `NUMBER_OF_LAYERS` its thickness in layers. `VACUUM` is the empty space added around the structure, in angstroms; the Zur and McGill superlattice (ZSL) and no-strain-matching interface notebooks add `INTERFACE_VACUUM` over the film. `USE_ORTHOGONAL_C = True` makes the third lattice vector orthogonal to the surface, and `USE_CONVENTIONAL_CELL = True` cuts from the conventional cell instead of the primitive one.

In the box cutout, island, custom island, terrace and slab passivation notebooks, `DEFAULT_SLAB_PARAMETERS` sets the slab cut from a bulk input material; an input that is already a slab is used as it is, except in the box cutout notebook, which always cuts a new slab.

### 4.2. Supercells and dimensions

`XY_SUPERCELL_MATRIX` repeats a slab in the surface plane, and `SUPERCELL_MATRIX` repeats a cell in three dimensions. Notebooks that build finite or one-dimensional structures take their size directly, as `RADIUS`, `LENGTH` or `WIDTH`, in angstroms or in unit cells as the comment of each variable states.

### 4.3. Termination

A surface cut in a given orientation can end on several atomic planes, its terminations. `TERMINATION_FORMULA` and its prefixed variants select a termination by its stoichiometric formula. With `None`, the notebook takes the first termination, or, in the slab notebook, the one at `TERMINATION_INDEX`.

### 4.4. Matching and tolerances

The ZSL interface, the two grain boundary and the commensurate twisted interface notebooks search for supercells of two lattices that match. `MAX_AREA` bounds the area of the search in the ZSL and planar grain boundary notebooks, and `MAX_AREA_TOLERANCE`, `MAX_LENGTH_TOLERANCE` and `MAX_ANGLE_TOLERANCE` in the ZSL notebook, or `ANGLE_TOLERANCE` in the commensurate twisted interface notebook, set how far areas, lengths and angles may deviate. `TARGET_TWIST_ANGLE` is the rotation angle between the two parts. `RETURN_FIRST_MATCH = True` stops the commensurate search at the first match within the tolerance, and `MATCH_ID` in the planar grain boundary notebook or `selected_index` in the ZSL notebook picks one of the matches found.

### 4.5. Placement and coordinates

Positions are given in crystal coordinates, fractions of the lattice vectors, unless `USE_CARTESIAN_COORDINATES = True` sets them in angstroms. `CENTER_POSITION`, `MIN_COORDINATE`, `MAX_COORDINATE` and the shape parameters select the region of a cluster, cutout, island or wire. `INTERFACE_DISTANCE`, `GAPS` and the other gap variables are the distances between joined parts, in angstroms, and `FILM_XY_SHIFT` or `TRANSLATION_VECTOR` shift one part relative to the other.

### 4.6. Defects, passivation and perturbations

Each entry of `DEFECT_CONFIGS` is one defect: its type, its position and, for an added or substituted atom, its chemical element. `PASSIVANT` and `BOND_LENGTH` set the atom that saturates dangling bonds and its distance to the surface or edge atom. Perturbation and disorder notebooks set the size of the displacements, such as `AMPLITUDE` or `DISORDER_PARAMETER`, and `RANDOM_SEED` or `SEED` makes a random result repeatable.

### 4.7. Display and interactive selection

`SHOW_INTERMEDIATE_STEPS`, `CELL_REPETITIONS_FOR_VISUALIZATION`, `VISUALIZE_REPETITIONS` and `PLOT_SETTINGS` change what the notebook shows, not the material it builds. A variable named `IS_..._INTERACTIVE` set to `True` makes the notebook ask for a choice while it runs.

## 5. Pass the result back

A notebook that builds materials ends with `set_materials`, which passes the materials back to Materials Designer, as in [Data Exchange]({{ interface_url }}/jupyterlite/data-exchange/), and writes each of them to the `uploads` folder as a JSON file named after the material, where the [simulation notebooks](../simulations/overview.md#32-material-and-its-source) load it by name. `NAME`, where a notebook has it, goes into the name of the material.


## 6. Materials categories

Materials Categorization via Ontology, Dimensionality and Evolution (M-CODE) sorts atomic structures by domain, dimensionality, category and variant, and gives each category a short code [@Biryukov2026]. Table 5 of Biryukov et al. lists the initial set of categories and their codes; new notebooks add categories and variants as they are built.

<div class="compact-table" markdown>

| Domain | Dim. | Category | Variants | M-CODE |
|:-------|:-----|:---------|:---------|:-------|
| Pristine Structures | 3D | Ideal Crystal | – | `P-3D-CRY` |
| | 2D | Monolayer | – | `P-2D-MNL` |
| | 2D | Slab | Simple | `P-2D-SLB-S` |
| | 2D | Slab | Reconstructed | `P-2D-SLB-R` |
| | 1D | Nanotape | – | `P-1D-NTP` |
| | 1D | Nanowire | – | `P-1D-NWR` |
| | 0D | Nanoparticle | – | `P-0D-NPR` |
| | 0D | Nanoribbon | – | `P-0D-NRB` |
| Compound Pristine Structures | 2D | Heterostack | – | `C-2D-HST` |
| | 2D | Interface | Simple | `C-2D-INT-S` |
| | 2D | Interface | ZSL | `C-2D-INT-Z` |
| | 2D | Interface | Twisted Interface | `C-2D-INT-T` |
| | 2D | Interface | Commensurate Lattice | `C-2D-INT-C` |
| | 2D | Multi-Layer | – | `C-2D-MLT` |
| | 0D | Nanoribbons Interface | Rotation | `C-0D-INT-R` |
| Defective Structures | 3D | Amorphous | – | `D-3D-AMO` |
| | 2D | Adatom | – | `D-2D-ADA` |
| | 2D | Grain Boundary Planar | – | `D-2D-GBP` |
| | 2D | Island | – | `D-2D-ISL` |
| | 2D | Terrace | – | `D-2D-TER` |
| | 1D | Grain Boundary Linear | – | `D-1D-GBL` |
| | 0D | Defect Pair | – | `D-0D-DFP` |
| | 0D | Interstitial | – | `D-0D-INT` |
| | 0D | Substitution | – | `D-0D-SUB` |
| | 0D | Vacancy | – | `D-0D-VAC` |
| Processed Structures | 3D | Perturbation | – | `X-3D-PER` |
| | 3D | Annealed Crystal | – | `X-3D-ANL` |
| | 2D | Passivated Surface | – | `X-2D-PAS` |
| | 1D | Passivated Edge | – | `X-1D-PAS` |
| | 0D | Passivated Edge | – | `X-0D-PAS` |
| | 0D | Slab Cutout | – | `X-0D-CUT` |

</div>

A code joins the domain letter, the dimensionality and a three-letter category, followed by an optional variant letter. The domain letters are `P` for pristine, `C` for compound pristine, `D` for defective and `X` for processed structures. Three codes from `made/Introduction.ipynb` read as follows:

<div class="compact-table" markdown>

| Code | Domain | Dimensionality | Category | Variant |
|:-----|:-------|:---------------|:---------|:--------|
| `P-2D-SLB` | `P`, pristine | `2D` | `SLB`, slab | – |
| `C-2D-INT-Z` | `C`, compound pristine | `2D` | `INT`, interface | `Z`, Zur and McGill superlattice (ZSL) matching |
| `D-0D-VAC` | `D`, defective | `0D` | `VAC`, vacancy | – |

</div>

Each structure notebook page and each [page that reproduces a publication](../../materials/specific/overview.md) carries its code, and the site search finds the pages of a category by it, for example `P-2D-SLB`.


## 7. References
