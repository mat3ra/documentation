---
tags:
  - notebooks
  - total-energy

hide:
  - tags
# YAML header
render_macros: true
---

# Total Energy

## 1. Introduction

The `total_energy.ipynb` notebook calculates the [total energy]({{ reference_url }}/properties-directory/scalar/total-energy/) of a material with the Standata total energy workflow. The steps shared by all simulation notebooks are described in [Simulation Notebooks](overview.md).

## 2. Open the notebook

Open the notebook as described in [Simulation Notebooks](overview.md#2-open-a-notebook).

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
WORKFLOW_SEARCH_TERM = "total_energy.json"  # Search term for Workflows Standata
APPLICATION_NAME = "espresso"  # Specify application name (e.g., "espresso", "vasp", "nwchem")
ADD_RELAXATION = False  # Whether to add relaxation subworkflow as first unit

# set k-grid for relaxation and SCF (if not set, KPPRA is used by default)
RELAXATION_KGRID = None  # e.g., [4, 4, 4]
SCF_KGRID = None  # e.g., [4, 4, 4]

MY_WORKFLOW_NAME = "Total Energy" + (" (relax)" if ADD_RELAXATION else "")

# 5. Compute parameters
CLUSTER_NAME = None  # specify full or partial name i.e. "cluster-001" to select
QUEUE_NAME = QueueName.D
PPN = 1

# 6. Job parameters
timestamp = datetime.now().strftime("%Y-%m-%d %H:%M")
POLL_INTERVAL = 30  # seconds
```

`ADD_RELAXATION = True` adds a relaxation before the calculation. The notebook has no model parameters: the workflow keeps its default model, and the commented code in cell 4.3.2 sets another one when uncommented.

`ORGANIZATION_NAME`, `FOLDER` with `MATERIAL_NAME`, the workflow and the compute parameters are described in [Simulation Notebooks](overview.md#3-set-the-common-parameters). The k-grids are described in [Simulation Notebooks](overview.md#4-set-the-model-and-the-k-grids).

## 4. Run and read the result

Run the notebook with *Run* > *Run All* and log in when it asks, as described in [Authentication in JupyterLite]({{ interface_url }}/jupyterlite/authentication/).

After the job finishes, section 8 shows the total energy.

## 5. Interactive JupyterLite notebook

The interactive JupyterLite notebook for calculating the total energy can be accessed below.

{% with origin_url=config.extra.jupyterlite.origin_url_lab %}
{% with notebooks_path_root=config.extra.jupyterlite.notebooks_path_root %}
{% with notebook_name='workflows/total_energy.ipynb' %}
{% include 'jupyterlite_embed.html' %}
{% endwith %}
{% endwith %}
{% endwith %}
