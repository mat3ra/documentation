---
tags:
  - notebooks
  - equation-of-state
  - total-energy

hide:
  - tags
# YAML header
render_macros: true
---

# Equation of State

## 1. Introduction

The `equation_of_state.ipynb` notebook prepares and fits the energy-volume data of an equation of state (EOS) study. It creates isotropically scaled copies of a material, runs a total energy job for each, plots the [total energy]({{ reference_url }}/properties-directory/scalar/total-energy/) against the volume, and fits E(V) with the [Atomic Simulation Environment](https://wiki.fysik.dtu.dk/ase/){:target='_blank'} (ASE). The scaled materials and the jobs are grouped in a materials set and a jobs set.

## 2. Open the notebook

In [JupyterLite](overview.md#2-open-a-notebook), the notebook is `made/workflows/equation_of_state.ipynb`, entry 6.1.1 "Equation of State" of `made/workflows/Introduction.ipynb`.

## 3. Set the parameters

Cell 1.2 holds the material, workflow, compute and set parameters:

```python
from datetime import datetime
from mat3ra.ide.compute import QueueName

# 2. Auth and organization parameters
# Set organization name to use it as the owner, otherwise your personal account is used
ORGANIZATION_NAME = None

# 3. Material parameters
FOLDER = "../uploads"
MATERIAL_NAME = "Silicon"  # Name of the material to load from local file or Standata
# Step of 2% around the equilibrium volume + 1 at it:
SCALE_FACTORS = [1.0 + 0.02 * i for i in range(-5, 6)]
VISUALIZATION_REPETITIONS = [1, 1, 1]

# 4. Workflow parameters
WORKFLOW_SEARCH_TERM = "total_energy.json"  # Search term for Workflows Standata
APPLICATION_NAME = "espresso"  # Can be switched to another supported application
# Optional and mainly relevant for workflow/application combinations that expose a relaxation subworkflow.
ADD_RELAXATION = False

# Optional and mainly relevant for periodic plane-wave workflows such as Quantum ESPRESSO.
RELAXATION_KGRID = None  # e.g., [4, 4, 4]
SCF_KGRID = None  # e.g., [4, 4, 4]

MY_WORKFLOW_NAME = "Equation of State - Total Energy" + (" (relax)" if ADD_RELAXATION else "")

# 5. Compute parameters
CLUSTER_NAME = None  # Specify full or partial hostname, e.g. "cluster-001"
QUEUE_NAME = QueueName.D
PPN = 1

# 6. Job and set parameters
MATERIALS_SET_PREFIX = "Equation of State Materials"
JOBS_SET_PREFIX = "Equation of State Jobs"
EOS_JOB_PREFIX = "Equation of State"
timestamp = datetime.now().strftime("%Y-%m-%d %H:%M")
POLL_INTERVAL = 30  # seconds
```

`SCALE_FACTORS` are the scale factors of the copies, one job each; the default is eleven factors from 0.90 to 1.10. `MATERIALS_SET_PREFIX`, `JOBS_SET_PREFIX` and `EOS_JOB_PREFIX` start the names of the materials set, the jobs set and the jobs. [`ADD_RELAXATION`](overview.md#33-workflow-and-application) works as in the other simulation notebooks that have it.

The [account](overview.md#31-account), [material](overview.md#32-material-and-its-source), [workflow](overview.md#33-workflow-and-application), [k-point](overview.md#35-k-points-and-paths), [compute](overview.md#38-compute-resources) and [job](overview.md#39-job-and-polling) parameters are common to the simulation notebooks.

## 4. Run and read the result

Run the notebook with *Run* > *Run All* and log in when it asks, as in [Authentication in JupyterLite]({{ interface_url }}/jupyterlite/authentication/).

Section 3 saves the scaled materials to a new materials set, and section 6 creates the jobs in a jobs set. After the jobs finish, section 8 tabulates the total energies and plots them against the volume. Section 9 fits the Birch-Murnaghan equation of state, plots the derivative dE/dV of the fit, and prints the equilibrium volume, the minimum energy and the bulk modulus in GPa; the fit needs at least four finished jobs with different volumes.

## 5. Interactive JupyterLite notebook

The interactive JupyterLite notebook for the equation of state can be accessed below.

{% with origin_url=config.extra.jupyterlite.origin_url_lab %}
{% with notebooks_path_root=config.extra.jupyterlite.notebooks_path_root %}
{% with notebook_name='workflows/equation_of_state.ipynb' %}
{% include 'jupyterlite_embed.html' %}
{% endwith %}
{% endwith %}
{% endwith %}
