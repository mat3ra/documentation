---
tags:
  - notebooks
  - convergence
  - k-points

hide:
  - tags
# YAML header
render_macros: true
---

# Total Energy K-Grid Convergence

## 1. Introduction

The `total_energy_convergence.ipynb` notebook runs a k-grid convergence of the [total energy]({{ reference_url }}/properties-directory/scalar/total-energy/) of a material and returns the converged k-grid for reuse in another notebook. It loads the Standata total energy workflow and adds the convergence loop to it in the notebook.

## 2. Open the notebook

In [JupyterLite](overview.md#2-open-a-notebook), the notebook is `made/workflows/total_energy_convergence.ipynb`, entry 1.2.1 "K-point convergence" of `made/workflows/Introduction.ipynb`.

## 3. Set the parameters

Cell 1.2 holds the material, workflow, convergence and compute parameters:

```python
from datetime import datetime
from mat3ra.esse.models.workflow.subworkflow.convergence.enum_options import ConvergenceParameterNameEnum
from mat3ra.ide.compute import QueueName

# 1. Organization / account selection
ORGANIZATION_NAME = None

# 2. Material parameters
FOLDER = "../uploads"
MATERIAL_NAME = "Silicon"

# 3. Workflow parameters
APPLICATION_NAME = "espresso"
WORKFLOW_SEARCH_TERM = "total_energy.json"
MY_WORKFLOW_NAME = "Total Energy Convergence"

# 4. Convergence parameters
KGRID_CONVERGENCE_TYPE = ConvergenceParameterNameEnum.N_k  # N_k, N_k_nonuniform, or N_k_nonuniform_2D
UNIFORM_KGRID_INITIAL = 1
NON_UNIFORM_KGRID_INITIAL = [2, 2, 1]
KGRID_INCREMENT = 1

RESULT_INITIAL = 0
TOLERANCE = 1e-3

# 5. Compute parameters
CLUSTER_NAME = None
QUEUE_NAME = QueueName.D
PPN = 1

# 6. Job naming
RUN_LABEL = datetime.now().strftime("%Y-%m-%d %H:%M")
POLL_INTERVAL = 30
```

`KGRID_CONVERGENCE_TYPE` is the converged parameter: `N_k` increases a uniform grid starting from `UNIFORM_KGRID_INITIAL`, while `N_k_nonuniform` and `N_k_nonuniform_2D` start from `NON_UNIFORM_KGRID_INITIAL` and pass the reciprocal vector ratios of the material to the loop. `KGRID_INCREMENT` is the step of each iteration. The loop stops when the relative change of the total energy falls below `TOLERANCE`; `RESULT_INITIAL` is the value the first iteration is compared with.

The [account](overview.md#31-account), [material](overview.md#32-material-and-its-source), [workflow](overview.md#33-workflow-and-application), [compute](overview.md#38-compute-resources) and [job](overview.md#39-job-and-polling) parameters are common to the simulation notebooks.

## 4. Run and read the result

Run the notebook with *Run* > *Run All* and log in when it asks, as in [Authentication in JupyterLite]({{ interface_url }}/jupyterlite/authentication/).

After the job finishes, section 8 prints the convergence series and plots the total energy against the k-grid parameter. Cell 8.2 prints the converged k-grid, `converged_kgrid`, to be set as `SCF_KGRID` in another notebook.

## 5. Interactive JupyterLite notebook

The interactive JupyterLite notebook for converging the k-grid of the total energy can be accessed below.

{% with origin_url=config.extra.jupyterlite.origin_url_lab %}
{% with notebooks_path_root=config.extra.jupyterlite.notebooks_path_root %}
{% with notebook_name='workflows/total_energy_convergence.ipynb' %}
{% include 'jupyterlite_embed.html' %}
{% endwith %}
{% endwith %}
{% endwith %}

## 6. Related

[Reciprocal Space Grid Convergence Study](../../dft/addons/kpt-convergence.md) adds a k-point convergence to a workflow in the web interface.
