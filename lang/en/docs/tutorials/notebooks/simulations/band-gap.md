---
tags:
  - notebooks
  - band-gap

hide:
  - tags
# YAML header
render_macros: true
---

# Band Gap

## 1. Introduction

The `band_gap.ipynb` notebook calculates the electronic [band gap]({{ reference_url }}/properties-directory/non-scalar/band-gaps/) of a material with a Standata workflow in Quantum ESPRESSO.

## 2. Open the notebook

In [JupyterLite](overview.md#2-open-a-notebook), the notebook is `made/workflows/band_gap.ipynb`, entry 4.1.1 "Band Gap / Band Gap+DOS (HSE)" of `made/workflows/Introduction.ipynb`.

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
# Options: "band_gap" / "band_gap_dos_hse"
CALCULATION_TYPE = "band_gap"

APPLICATION_NAME = "espresso"
ADD_RELAXATION = False

WORKFLOW_SEARCH_TERM = f"{CALCULATION_TYPE}.json"
MY_WORKFLOW_NAME = CALCULATION_TYPE.replace("_", " ").title() + (" (relax)" if ADD_RELAXATION else "")

# Model parameters
MODEL_SUBTYPE = "gga"  # or "lda"

# 5. Compute parameters
CLUSTER_NAME = None  # specify full or partial name i.e. "cluster-001" to select
QUEUE_NAME = QueueName.D
PPN = 1

# 6. Job parameters
timestamp = datetime.now().strftime("%Y-%m-%d %H:%M")
POLL_INTERVAL = 30  # seconds
```

`CALCULATION_TYPE` selects the Standata workflow `<CALCULATION_TYPE>.json`: `"band_gap"` or `"band_gap_dos_hse"`. [`ADD_RELAXATION`](overview.md#33-workflow-and-application) works as in the other simulation notebooks that have it.

The [account](overview.md#31-account), [material](overview.md#32-material-and-its-source), [workflow](overview.md#33-workflow-and-application), [compute](overview.md#38-compute-resources) and [job](overview.md#39-job-and-polling) parameters are common to the simulation notebooks.

Cell 1.3 holds the method parameters:

```python
# Method parameters
PSEUDOPOTENTIAL_TYPE = "us"  # "us" (ultrasoft), "nc" (norm-conserving), "paw"
FUNCTIONAL = "pbe"            # for lda: "pz"; for gga: "pbe", "pbesol"

# K-grids
RELAXATION_KGRID = None  # e.g. [4, 4, 4]
SCF_KGRID = None          # e.g. [4, 4, 4]
NSCF_KGRID = None         # e.g. [8, 8, 8] — used for band_gap_dos_hse

# Energy cutoffs
ECUTWFC = 40
ECUTRHO = 200
```

`NSCF_KGRID` applies to the non-self-consistent step of `"band_gap_dos_hse"`. The [model](overview.md#34-method-and-model), [k-point](overview.md#35-k-points-and-paths) and [cutoff and engine input](overview.md#36-cutoffs-and-engine-input) parameters are common to the simulation notebooks.

## 4. Run and read the result

Run the notebook with *Run* > *Run All* and log in when it asks, as in [Authentication in JupyterLite]({{ interface_url }}/jupyterlite/authentication/).

After the job finishes, section 8 shows the band gaps.

## 5. Interactive JupyterLite notebook

The interactive JupyterLite notebook for calculating the band gap can be accessed below.

{% with origin_url=config.extra.jupyterlite.origin_url_lab %}
{% with notebooks_path_root=config.extra.jupyterlite.notebooks_path_root %}
{% with notebook_name='workflows/band_gap.ipynb' %}
{% include 'jupyterlite_embed.html' %}
{% endwith %}
{% endwith %}
{% endwith %}

## 6. Related

[Calculate Electronic Band Gap](../../dft/electronic/band-gap.md) and [Band Gap and Density of States with Quantum ESPRESSO (HSE)](../../dft/electronic/hse-qe-bg.md) calculate the band gap from the web interface.
