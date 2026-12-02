---
tags:
  - notebooks
  - relaxation

hide:
  - tags
# YAML header
render_macros: true
---

# Relaxation

## 1. Introduction

The `relaxation.ipynb` notebook relaxes the geometry of a material in Quantum ESPRESSO, at fixed cell or at variable cell, and saves the relaxed structure to the account for use in other notebooks.

## 2. Open the notebook

In [JupyterLite](overview.md#2-open-a-notebook), the notebook is `made/workflows/relaxation.ipynb`, entry 3.1.1 "Fixed-Cell / Variable-Cell Relaxation (QE, VASP)" of `made/workflows/Introduction.ipynb`.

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
# Options: "fixed_cell" (atoms only) / "variable_cell" (atoms + cell shape/volume)
RELAXATION_TYPE = "fixed_cell"

APPLICATION_NAME = "espresso"

WORKFLOW_SEARCH_TERM = f"{RELAXATION_TYPE}_relaxation.json"
MY_WORKFLOW_NAME = RELAXATION_TYPE.replace("_", " ").title() + " Relaxation"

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

`RELAXATION_TYPE` is `"fixed_cell"` (atomic positions only) or `"variable_cell"` (atomic positions, cell shape and volume); it selects the Standata workflow `<RELAXATION_TYPE>_relaxation.json`.

The [account](overview.md#31-account), [material](overview.md#32-material-and-its-source), [workflow](overview.md#33-workflow-and-application), [compute](overview.md#38-compute-resources) and [job](overview.md#39-job-and-polling) parameters are common to the simulation notebooks.

Cell 1.3 holds the method parameters:

```python
# Method parameters
PSEUDOPOTENTIAL_TYPE = "us"  # "us" (ultrasoft), "nc" (norm-conserving), "paw"
FUNCTIONAL = "pbe"  # for gga: "pbe", "pbesol"; for lda: "pz"

# K-grid for the relax step (if not set, KPPRA default is used)
KGRID = None  # e.g. [4, 4, 4]

# Additional parameters to set in the QE input
ADDITIONAL_PARAMETERS = None  # for example {"system": {"vdw_corr": "d3_grimme"}}

# Energy cutoffs
ECUTWFC = 40
ECUTRHO = 200
```

`KGRID` is the k-grid of the relaxation. `ADDITIONAL_PARAMETERS` adds Quantum ESPRESSO input values, in the format of its comment.

The [model](overview.md#34-method-and-model), [k-point](overview.md#35-k-points-and-paths) and [cutoff](overview.md#36-cutoffs-and-engine-input) parameters are common to the simulation notebooks.

## 4. Run and read the result

Run the notebook with *Run* > *Run All* and log in when it asks, as in [Authentication in JupyterLite]({{ interface_url }}/jupyterlite/authentication/).

After the job finishes, section 8 shows the properties of the job and the relaxed structure, names the relaxed material `<material name> fixed-cell relaxed` or `<material name> variable-cell relaxed`, and prints its material ID.

## 5. Interactive JupyterLite notebook

The interactive JupyterLite notebook for relaxing a structure can be accessed below.

{% with origin_url=config.extra.jupyterlite.origin_url_lab %}
{% with notebooks_path_root=config.extra.jupyterlite.notebooks_path_root %}
{% with notebook_name='workflows/relaxation.ipynb' %}
{% include 'jupyterlite_embed.html' %}
{% endwith %}
{% endwith %}
{% endwith %}

## 6. Related

[Perform Structural Relaxation](../../dft/addons/structural-relaxation.md) runs the relaxation from the web interface.
