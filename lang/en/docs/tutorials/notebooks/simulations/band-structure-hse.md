---
tags:
  - notebooks
  - band-structure
  - hse

hide:
  - tags
# YAML header
render_macros: true
---

# Band Structure (HSE)

## 1. Introduction

The `band_structure_hse.ipynb` notebook calculates the electronic [band structure]({{ reference_url }}/properties-directory/non-scalar/bandstructure/) of a material with the Heyd-Scuseria-Ernzerhof (HSE) hybrid functional in Quantum ESPRESSO.

## 2. Open the notebook

In [JupyterLite](overview.md#2-open-a-notebook), the notebook is `made/workflows/band_structure_hse.ipynb`, entry 4.2.2 "Band Structure (HSE)" of `made/workflows/Introduction.ipynb`.

## 3. Set the parameters

Cell 1.2 holds the material, workflow and compute parameters:

```python
from datetime import datetime
from mat3ra.ide.compute import QueueName

# 2. Auth and organization parameters
ORGANIZATION_NAME = None

# 3. Material parameters
FOLDER = "../uploads"
MATERIAL_NAME = "Silicon"

# 4. Workflow parameters
CALCULATION_TYPE = "band_structure_hse"

APPLICATION_NAME = "espresso"
ADD_RELAXATION = False

WORKFLOW_SEARCH_TERM = f"{CALCULATION_TYPE}.json"
MY_WORKFLOW_NAME = "Band Structure HSE" + (" (relax)" if ADD_RELAXATION else "")

# Model parameters
MODEL_SUBTYPE = "hybrid"  # HSE hybrid functional

# 5. Compute parameters
CLUSTER_NAME = None  # specify full or partial name i.e. "cluster-001" to select
QUEUE_NAME = QueueName.D
PPN = 1

# 6. Job parameters
timestamp = datetime.now().strftime("%Y-%m-%d %H:%M")
POLL_INTERVAL = 30  # seconds
```

`MODEL_SUBTYPE = "hybrid"`, with `FUNCTIONAL = "hse06"` in cell 1.3, sets the hybrid functional. [`ADD_RELAXATION`](overview.md#33-workflow-and-application) works as in the other simulation notebooks that have it.

The [account](overview.md#31-account), [material](overview.md#32-material-and-its-source), [workflow](overview.md#33-workflow-and-application), [compute](overview.md#38-compute-resources) and [job](overview.md#39-job-and-polling) parameters are common to the simulation notebooks.

Cell 1.3 holds the method parameters:

```python
# Method parameters
PSEUDOPOTENTIAL_TYPE = "us"   # ultrasoft pseudopotentials (standard for HSE in QE)
FUNCTIONAL = "hse06"

# K-grids and k-path
RELAXATION_KGRID = None   # e.g. [4, 4, 4]
SCF_KGRID = None          # [1, 1, 1]
KPATH = None              # e.g. [{"point": "Γ", "steps": 10},{"point": "M", "steps": 10}, {"point": "K", "steps": 10}, {"point": "Γ", "steps": 10}]
QGRID = None              # [1, 1, 1]
# Energy cutoffs
ECUTWFC = 40
ECUTRHO = 200
```

`SCF_KGRID` is required: it sets both the k-grid and the exchange q-grid (`nqx1`, `nqx2`, `nqx3`) of the HSE step, which Quantum ESPRESSO requires to match, and has to be a uniform Gamma-centered grid. `QGRID` replaces the q-grid when set. The [model](overview.md#34-method-and-model), [k-point](overview.md#35-k-points-and-paths) and [cutoff and engine input](overview.md#36-cutoffs-and-engine-input) parameters are common to the simulation notebooks.

## 4. Run and read the result

Run the notebook with *Run* > *Run All* and log in when it asks, as in [Authentication in JupyterLite]({{ interface_url }}/jupyterlite/authentication/).

After the job finishes, section 8 plots the band structure.

## 5. Interactive JupyterLite notebook

The interactive JupyterLite notebook for calculating the band structure with the HSE functional can be accessed below.

{% with origin_url=config.extra.jupyterlite.origin_url_lab %}
{% with notebooks_path_root=config.extra.jupyterlite.notebooks_path_root %}
{% with notebook_name='workflows/band_structure_hse.ipynb' %}
{% include 'jupyterlite_embed.html' %}
{% endwith %}
{% endwith %}
{% endwith %}

## 6. Related

[Band Structure with Quantum ESPRESSO (HSE)](../../dft/electronic/hse-qe-bs.md) calculates the HSE band structure from the web interface.
