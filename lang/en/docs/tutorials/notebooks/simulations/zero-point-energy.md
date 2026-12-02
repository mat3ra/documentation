---
tags:
  - notebooks
  - zero-point-energy
  - phonons

hide:
  - tags
# YAML header
render_macros: true
---

# Zero Point Energy

## 1. Introduction

The `zero_point_energy.ipynb` notebook calculates the [zero point energy]({{ reference_url }}/properties-directory/scalar/zero-point-energy/) (ZPE) of a material from the phonon frequencies at the Γ point in Quantum ESPRESSO. The workflow runs the self-consistent step (`pw.x`) and density functional perturbation theory (DFPT) at Γ (`ph.x`).

## 2. Open the notebook

In [JupyterLite](overview.md#2-open-a-notebook), the notebook is `made/workflows/zero_point_energy.ipynb`, entry 6.4.1 "Zero-point energy calculation" of `made/workflows/Introduction.ipynb`.

## 3. Set the parameters

Cell 1.2 holds the material, workflow and compute parameters:

```python
from datetime import datetime
from mat3ra.ide.compute import QueueName

# 2. Auth and organization parameters
# Set organization name to use it as the owner, otherwise your personal account is used
ORGANIZATION_NAME = None

# 3. Material parameters
FOLDER = "../uploads"
MATERIAL_NAME = "Silicon"  # Name of the material to load from local file or Standata

# 4. Workflow parameters
WORKFLOW_SEARCH_TERM = "zero_point_energy.json"  # Search term for Workflows Standata
APPLICATION_NAME = "espresso"  # Specify application name (e.g., "espresso", "vasp")
ADD_RELAXATION = False  # Whether to add relaxation subworkflow as first unit

MY_WORKFLOW_NAME = "Zero Point Energy" + (" (relax)" if ADD_RELAXATION else "")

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

[`ADD_RELAXATION`](overview.md#33-workflow-and-application) works as in the other simulation notebooks that have it.

The [account](overview.md#31-account), [material](overview.md#32-material-and-its-source), [workflow](overview.md#33-workflow-and-application), [compute](overview.md#38-compute-resources) and [job](overview.md#39-job-and-polling) parameters are common to the simulation notebooks.

Cell 1.3 holds the method parameters:

```python
# Method parameters
PSEUDOPOTENTIAL_TYPE = "us"  # "us" (ultrasoft), "nc" (norm-conserving), "paw"
FUNCTIONAL = "pbe"            # for lda: "pz"; for gga: "pbe", "pbesol"

# K-grids
RELAXATION_KGRID = None  # e.g. [4, 4, 4]
SCF_KGRID = None          # e.g. [4, 4, 4]

# Energy cutoffs
ECUTWFC = 40
ECUTRHO = 200
```

The [model](overview.md#34-method-and-model), [k-point](overview.md#35-k-points-and-paths) and [cutoff and engine input](overview.md#36-cutoffs-and-engine-input) parameters are common to the simulation notebooks.

## 4. Run and read the result

Run the notebook with *Run* > *Run All* and log in when it asks, as in [Authentication in JupyterLite]({{ interface_url }}/jupyterlite/authentication/).

After the job finishes, section 8 shows the properties of the job and the zero point energy.

## 5. Interactive JupyterLite notebook

The interactive JupyterLite notebook for calculating the zero point energy can be accessed below.

{% with origin_url=config.extra.jupyterlite.origin_url_lab %}
{% with notebooks_path_root=config.extra.jupyterlite.notebooks_path_root %}
{% with notebook_name='workflows/zero_point_energy.ipynb' %}
{% include 'jupyterlite_embed.html' %}
{% endwith %}
{% endwith %}
{% endwith %}

## 6. Related

[Calculate Zero Point Energy](../../dft/vibrational/zero-point-energy.md) runs the zero point energy workflow from the web interface.
