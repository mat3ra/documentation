---
tags:
  - graphene
  - ripples
  - perturbation
  - band-structure
  - dirac-point
  - X-2D-PER

hide:
  - tags
# YAML header
render_macros: true
---

# Dirac Point of Flat and Rippled Graphene

## 1. Introduction

This tutorial calculates the band structures of flat graphene and of a sinusoidal ripple of it along ky, perpendicular
to the ripple, and reads off the position of the Dirac point, reproducing Fig. 2 of the following manuscript:

!!!note "Manuscript"
    T. O. Wehling, A. V. Balatsky, A. M. Tsvelik, M. I. Katsnelson, and A. I. Lichtenstein,
    "Midgap states in corrugated graphene: Ab initio calculations and effective field theory"
    EPL 84, 17003 (2008)
    DOI: [10.1209/0295-5075/84/17003](https://doi.org/10.1209/0295-5075/84/17003) [@Wehling2008]

The ripple is the height field h(x) = h0 sin(2πx/l) along the armchair direction x, with h0/l = 1 Å / 4b0 and
b0 = √3 a0/2. In flat graphene the Dirac point lies at ky = 1/3 (2π/a0); in the quenched ripple of period l = 16 b0 and
height h0 = 4 Å it moves to ky ≈ 0.375 (Fig. 2). Quenched means unrelaxed: the atoms take the sinusoidal heights and the
cell stays that of the flat sheet. The values on this page, the manuscript's and ours, are crossings of Kohn-Sham bands
from density functional theory (DFT). Ripples and other corrugations of graphene are also discussed in
[@ThompsonFlagg2009; @Bishnoi2022; @Bhatt2022].

The figure below shows Fig. 1 of the manuscript: the sinusoidal ripple of period l and height h along x, the cell along
y, and a relaxed ripple. The ripples computed here are quenched, the upper panel:

![Sinusoidal ripple of graphene](../../../images/tutorials/materials/defects/perturbation_sine_ripple_graphene/0-figure-from-manuscript.webp "Schematic top and side view of the sinusoidal graphene ripples and a relaxed ripple, Fig. 1.")

## 2. Prerequisites

Run the structure notebook first:

```
other/materials_designer/specific_examples/perturbation_sine_ripple_graphene.ipynb
```

It builds a rectangular cell of graphene, one period l = 16 b0 along x and a0 along y (32 atoms), and its quenched
ripple, and saves them to the `uploads` folder as `Graphene flat 16b0` and `Graphene ripple 16b0 h4A`.
The simulation notebook loads them back by exactly those names.

## 3. Workflow overview

The calculation consists of the following steps:

1. **Set up the environment and parameters**: Configure the material names, compute resources and DFT parameters
2. **Authenticate and initialize API client**: Connect to the platform
3. **Load the materials**: Import the flat and the rippled cell, print their compositions and cells, save them
4. **Configure the workflow**: The Standata "Band Structure" workflow, with the cutoffs, the smearing, the k-point grid
   of the self-consistent run and the path along ky
5. **Configure compute resources**: Select the cluster, queue, and processor settings
6. **Run the jobs**: One band structure job per material
7. **Retrieve results**: The highest valence and the lowest conduction band along the path, and the Dirac point
8. **Compare with the manuscript**: Print the Dirac points beside Fig. 2's and plot the bands in the window of Fig. 2

## 4. Calculation parameters

The manuscript used the generalized gradient approximation (GGA) of Perdew and Wang (PW91) in VASP with projector
augmented-wave (PAW) potentials (Methods paragraph). The platform has no PW91 pseudopotential; this tutorial uses the
Perdew-Burke-Ernzerhof (PBE) functional, of the same GGA family, in Quantum ESPRESSO:

| | manuscript | this tutorial |
|---|---|---|
| Code | VASP | Quantum ESPRESSO |
| Functional | GGA, PW91 | GGA, PBE |
| Pseudopotentials | PAW | ultrasoft (GBRV), `c_pbe_gbrv_1.2.upf` |
| Cutoff | 500 eV for band structures | 40 Ry wavefunction, 200 Ry density |
| Smearing | Gaussian, 0.1 eV | Gaussian, 0.1 eV (`degauss = 0.00735` Ry) |
| Self-consistent k-points | denser than 24×24 folded back to the graphene Brillouin zone, diluted by 2 for the band-structure input density | 1×12×1, Γ-centred |
| Lattice constant | a0 = 2.465 Å | 2.465 Å (Standata) |
| Cell | one period l = 16 b0 along x, a0 along y | 34.155 × 2.465 Å, 32 atoms |
| Ripple | h0 = 4 Å, quenched | h0 = 4 Å, quenched |
| Vacuum | not stated | c = 20 Å (Standata), 12 Å between a crest and the next image's trough |
| Spin polarization | not stated | off |
| Band path | ky from 0.2 to 0.5 (2π/a0) perpendicular to the ripple | Γ to the zone edge (0, −1/2, 0) at kx = 0, ky from 0 to 0.5 (2π/a0), 151 points |

Cell 1.4 sets the DFT parameters:

```python
# manuscript: GGA (PW91), VASP PAW at 500 eV; ours: PBE, the Standata workflow's model, with GBRV ultrasoft
# pseudopotentials at their tested cutoffs
ECUTWFC = 40  # Ry
ECUTRHO = 200  # Ry
DEGAUSS = 0.00735  # Ry, the manuscript's 0.1 eV Gaussian smearing
# manuscript: denser than 24 x 24 in the graphene Brillouin zone, diluted by 2 for the band-structure input density
SCF_KGRID = [1, 12, 1]
# ky from 0 to 1/2 (2π/a0) at kx = 0, perpendicular to the ripple: Γ to the zone edge along y, (0, −1/2, 0)
KPATH_STEPS = 150
```

## 5. Step-by-step instructions

### 5.1. Open the notebook

Navigate to the API examples repository and open the simulation notebook:

```
other/materials_designer/specific_examples/perturbation_sine_ripple_graphene_SIMULATION.ipynb
```

### 5.2. Select the materials

Cell 1.2 lists the materials by the names the structure notebook saved; one band structure job runs per name:

```python
MATERIAL_NAMES = [
    "Graphene flat 16b0",
    "Graphene ripple 16b0 h4A",
    # "Graphene ripple 80b0 h20A",
]
```

The manuscript's second ripple, l = 80 b0 and h0 = 20 Å (160 atoms), is created by setting `L_IN_B0 = 80` in the
structure notebook and uncommenting its name here. The manuscript reports its bands "flat near the Fermi level" (the
n = 0 pseudo-Landau level) and gives no ky for it, so section 8.1 prints no line for it and section 8.2 plots its bands.

### 5.3. Run the notebook

Select *Run* > *Run All*. The notebook
[authenticates with the platform]({{ interface_url }}/jupyterlite/authentication.md), saves the materials, submits the
jobs one after another and waits for them. A job with the same material, workflow name and k-point grid is reused.

### 5.4. Analyze results

Section 7.1 of the notebook takes the highest valence and the lowest conduction band of each job, relative to the Fermi
energy, and the ky where they come closest. Section 8.1 prints each Dirac point beside the manuscript's value, and
section 8.2 shows the manuscript's Fig. 2 and, below it, plots both bands from ky = 0.2 to 0.5 (2π/a0) and from −2 to
2 eV, the window of Fig. 2.

## 6. Expected results

### 6.1. Dirac points

| quantity | Wehling et al. 2008 (Fig. 2) | this tutorial |
|---|---|---|
| Dirac point ky (2π/a0), flat graphene | 1/3 | 0.333 |
| Dirac point ky (2π/a0), quenched ripple, l = 16 b0, h0 = 4 Å | 0.375 | 0.377 |

### 6.2. Bands near the Fermi level

The highest valence and the lowest conduction band along ky, in the window of Fig. 2:

![Bands near the Dirac point of rippled graphene from the manuscript and this tutorial](../../../images/tutorials/materials/defects/perturbation_sine_ripple_graphene/8-manuscript-vs-ours-bands-near-dirac-point.webp "Highest valence and lowest conduction band along ky (2π/a0), E − E_F from −2.4 to 2 eV: Wehling et al. 2008, Fig. 2, quenched ripples l = 16 b0 and 80 b0 and the relaxed l = 16 b0 ripple (left), and this tutorial, flat graphene (gray) and the quenched ripple l = 16 b0, h0 = 4 Å (dash-dotted blue, as l = 16 in Fig. 2), PBE (right)")

## 7. Interactive JupyterLite notebook

The following JupyterLite notebook calculates the band structures and prints the Dirac points. Select
*Run* > *Run All Cells*.

{% with origin_url=config.extra.jupyterlite.origin_url_lab %}
{% with notebooks_path_root=config.extra.jupyterlite.notebooks_path_root %}
{% with notebook_name='specific_examples/perturbation_sine_ripple_graphene_SIMULATION.ipynb' %}
{% include 'jupyterlite_embed.html' %}
{% endwith %}
{% endwith %}
{% endwith %}

## 8. References
