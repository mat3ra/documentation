---
tags:
  - grain boundary
  - copper
  - Cu
  - FCC
  - metal
  - excess-energy
  - D-1D-GBL

hide:
  - tags
# YAML header
render_macros: true
---

# Σ5 (310) Grain Boundary in Copper (Excess Energy)

## 1. Introduction

This tutorial relaxes the Σ5 (310)[001] symmetric tilt grain boundary of copper in its normal-kite structure and calculates its excess energy [U]<sub>N</sub>, excess volume [V]<sub>N</sub> and boundary stresses τ<sub>11</sub> and τ<sub>22</sub>, reproducing the Σ5 (310) normal-kite row of Table 1 of the following manuscript:

!!!note "Manuscript"
    Timofey Frolov, David L. Olmsted, Mark Asta & Yuri Mishin, "Structural phase transformations in metallic grain boundaries", Nature Communications 4, 1899 (2013).
    [DOI: 10.1038/ncomms2919](https://doi.org/10.1038/ncomms2919){:target='_blank'}. [@Frolov2013]

Two copper grains rotated by 36.87° about [001] meet on (310) planes, each the mirror image of the other across the boundary. Joined this way and relaxed, the boundary forms a row of kite-shaped units, the normal kites of Fig. 1b. The manuscript computes it with an embedded-atom method (EAM) potential for copper; this tutorial uses Density Functional Theory (DFT).


## 2. Prerequisites

Run the structure notebook `defect_planar_grain_boundary_symmetric_tilt_copper.ipynb` first. It builds the boundary from the Standata copper crystal `Cu, Copper, FCC (Fm-3m) 3D (Bulk), mp-30`: a cell of 38 atoms, 22.90 × 3.621 × 5.726 Å, two grains of two periods each along the boundary normal and one lattice period in each direction of the boundary plane, the 1×1 cross-section of Table 1. The cell is periodic in all three directions and holds two boundaries. It is saved as `Cu Sigma 5 (310) grain boundary, 2 periods`, the name this notebook loads.

The boundary viewed along the tilt axis [001]:

![Σ5 (310) normal kites: Frolov et al. 2013 and this tutorial](../../../images/tutorials/materials/defects/defect_planar_grain_boundary_symmetric_tilt_copper/boundary-structure-comparison.webp "Σ5 (310)[001] normal kites viewed along [001]: Frolov et al. 2013, Fig. 1b (left) and this tutorial (right)")


## 3. Workflow overview

The notebook runs two jobs: a total energy job on bulk copper and a variable-cell relaxation of the boundary, in which the atoms and the cell length along the boundary normal relax while the boundary plane keeps the bulk lattice. With the energy E<sub>cell</sub> and volume V<sub>cell</sub> of the relaxed cell of N atoms, the energy E<sub>bulk</sub>, volume V<sub>bulk</sub> and pressure P<sub>bulk</sub> per atom of bulk copper, and the boundary area A:

`[U]_N = (E_cell − N E_bulk) / (2A)`, `[V]_N = (V_cell − N V_bulk) / (2A)`, `τ_ii = (σ_ii V_cell + N P_bulk V_bulk) / (2A)`

with σ<sub>ii</sub> the stress of the relaxed cell along the boundary, tension positive. The factor 2 counts the two boundaries of the cell. τ<sub>11</sub> is along the tilt axis [001], τ<sub>22</sub> along the boundary, normal to it. A re-run finds each submitted or finished job by its material, workflow name and k-grid and reuses it.


## 4. Calculation parameters

| | this tutorial | Frolov et al. 2013 |
|---|---|---|
| Method | Quantum ESPRESSO, Perdew-Burke-Ernzerhof (PBE) | EAM potential for copper of Mishin et al., [Phys. Rev. B 63, 224106 (2001)](https://doi.org/10.1103/PhysRevB.63.224106){:target='_blank'} |
| Basis | plane waves, Garrity-Bennett-Rabe-Vanderbilt (GBRV) ultrasoft pseudopotentials, 40 / 200 Ry | — |
| Lattice in the boundary plane | 3.621 Å (Standata, mp-30) | the potential's |
| Cell | 38 atoms, cross-section 1×1, two periods per grain, two boundaries | periodic block, cross-section 1×1 |
| Boundary structure | normal kites, built directly | grain translations and boundary-plane positions searched, each minimised, lowest energy kept |
| Relaxation | atoms and the cell length along the boundary normal, Quantum ESPRESSO's default thresholds | static relaxation at 0 K |
| k-points | density 5.2 Å⁻¹: 2×10×6 boundary, 16×16×16 bulk | — |
| Smearing | Gaussian, 0.005 Ry | — |

Cell 1.3 holds these settings:

```python
FUNCTIONAL = "pbe"
PSEUDOPOTENTIAL_TYPE = "us"
ECUTWFC = 40  # Ry
ECUTRHO = 200  # Ry
# one density for both cells, so E_cell and N E_bulk are sampled alike; it gives bulk copper 16x16x16
KPOINT_DENSITY = 5.2  # Å⁻¹
# the atoms and the cell length along the boundary normal (x) relax; the boundary plane keeps the bulk lattice
RELAXATION_SETTINGS = {"cell": {"cell_dofree": "x"}}
```

Cell 1.2 runs the boundary on the `OF` queue with the queue's maximum cores and bulk copper, a one-atom cell, on the `D` queue with two cores.


## 5. Step-by-step instructions

### 5.1. Open the notebook

Navigate to the API examples repository and open the simulation notebook:

```
other/materials_designer/specific_examples/defect_planar_grain_boundary_symmetric_tilt_copper_SIMULATION.ipynb
```

### 5.2. Run the notebook

In cell 1.2, set `ORGANIZATION_NAME` to the account's organization, or leave it as `None` for the default one. Then select *Run* > *Run All Cells*. The notebook [authenticates with the platform]({{ interface_url }}/jupyterlite/authentication.md), loads the boundary and bulk copper and saves them to the platform, configures the model, the k-grids and the compute, submits the two jobs and waits for them to finish.


## 6. Expected results

Section 7.1 prints, in order: the energy per atom of bulk copper, its pressure, the total energy of the relaxed boundary cell, the cell length along the boundary normal as built and as relaxed, and the stress tensor of the relaxed cell. Section 7.3 draws the cell as built and as relaxed along [001]. The last cell prints each quantity of Table 1, this tutorial first, then the manuscript:

```
Excess energy [U]_N, Cu Σ5 (310), normal kites:
2 periods per grain: TBD J/m²

Excess energy [U]_N from the manuscript:
Frolov 2013 (EAM): 0.9047 J/m²

Excess volume [V]_N, Cu Σ5 (310), normal kites:
2 periods per grain: TBD Å

Excess volume [V]_N from the manuscript:
Frolov 2013 (EAM): 0.316 Å

Boundary stress τ11, along the tilt axis, Cu Σ5 (310), normal kites:
2 periods per grain: TBD J/m²

Boundary stress τ11, along the tilt axis from the manuscript:
Frolov 2013 (EAM): 1.305 J/m²

Boundary stress τ22, Cu Σ5 (310), normal kites:
2 periods per grain: TBD J/m²

Boundary stress τ22 from the manuscript:
Frolov 2013 (EAM): 1.774 J/m²
```

| quantity | this tutorial (PBE) | Frolov et al. 2013 (EAM) |
|---|---|---|
| excess energy [U]<sub>N</sub> | TBD J/m² | 0.9047 J/m² |
| excess volume [V]<sub>N</sub> | TBD Å | 0.316 Å |
| boundary stress τ<sub>11</sub> | TBD J/m² | 1.305 J/m² |
| boundary stress τ<sub>22</sub> | TBD J/m² | 1.774 J/m² |


## 7. Customization options

`NUMBER_OF_PERIODS_ACROSS` sets the grain thickness. Setting it to 3 in both notebooks builds and relaxes a 58-atom cell, saved as `Cu Sigma 5 (310) grain boundary, 3 periods`; its excess energy is TBD J/m².

`KPOINT_DENSITY`, `ECUTWFC` and `ECUTRHO` set the k-point sampling and the plane-wave cutoffs. A job is reused by material, workflow name and k-grid, so `BULK_WORKFLOW_NAME` and `RELAX_WORKFLOW_NAME` are renamed after changing any other setting.


## 8. Troubleshooting

### 8.1. Material not found

Loading raises when `GRAIN_BOUNDARY_NAME` is missing from the `uploads` folder. Run the structure notebook first, with the same `NUMBER_OF_PERIODS_ACROSS`.


## 9. Interactive JupyterLite notebook

The following JupyterLite notebook calculates the excess energy of the Σ5 (310) grain boundary in copper. Select *Run* > *Run All Cells*.

{% with origin_url=config.extra.jupyterlite.origin_url_lab %}
{% with notebooks_path_root=config.extra.jupyterlite.notebooks_path_root %}
{% with notebook_name='specific_examples/defect_planar_grain_boundary_symmetric_tilt_copper_SIMULATION.ipynb' %}
{% include 'jupyterlite_embed.html' %}
{% endwith %}
{% endwith %}
{% endwith %}


## 10. References
