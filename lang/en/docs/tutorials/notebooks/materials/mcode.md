# Materials Categories (M-CODE)

## 1. Introduction

Materials Categorization via Ontology, Dimensionality and Evolution (M-CODE) sorts atomic structures by domain, dimensionality, category and variant, and gives each category a short code [@Biryukov2026]. The [structure notebooks](overview.md) and the [pages that reproduce publications](../../materials/specific/overview.md) carry these codes as tags, so that the pages for one category of materials can be found together.

## 2. Categories

Table 5 of Biryukov et al. lists the initial set of categories and their codes. New notebooks and tutorials add categories and variants as they are built, so some pages carry codes that are not in this table; the list in [Find the pages of a category](#4-find-the-pages-of-a-category) shows every code in use.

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

## 3. Read a code

A code joins the domain letter, the dimensionality and a three-letter category, followed by an optional variant letter. The domain letters are `P` for pristine, `C` for compound pristine, `D` for defective and `X` for processed structures. Three codes from `made/Introduction.ipynb` read as follows:

| Code | Domain | Dimensionality | Category | Variant |
|:-----|:-------|:---------------|:---------|:--------|
| `P-2D-SLB` | `P`, pristine | `2D` | `SLB`, slab | – |
| `C-2D-INT-Z` | `C`, compound pristine | `2D` | `INT`, interface | `Z`, Zur and McGill superlattice (ZSL) matching |
| `D-0D-VAC` | `D`, defective | `0D` | `VAC`, vacancy | – |

## 4. Find the pages of a category

The structure notebook pages and the pages that reproduce publications show their codes as tags above the title. A tag links to its entry in the list below, which names every page with that code. The site search finds the same pages by code, for example `P-2D-SLB`.

<!-- material/tags { include: [P-3D-CRY, P-2D-MNL, P-2D-SLB, P-2D-SLB-S, P-1D-NWR, P-0D-NPR, P-0D-NRB, C-2D-HST, C-2D-INT-S, C-2D-INT-Z, C-2D-INT-T, C-2D-INT-C, C-0D-INT-R, D-2D-ADA, D-2D-GBP, D-2D-GBL, D-2D-ISL, D-2D-TER, D-1D-GBL, D-1D-GBP, D-0D-DFP, D-0D-INT, D-0D-SUB, D-0D-VAC, X-3D-PER, X-2D-PAS, X-2D-PER, X-1D-PAS, X-0D-CUT] } -->

## 5. References
