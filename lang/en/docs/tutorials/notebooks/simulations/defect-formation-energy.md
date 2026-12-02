---
tags:
  - notebooks
  - defects
  - formation-energy

hide:
  - tags
# YAML header
render_macros: true
---

# Defect Formation Energy

## 1. Introduction

The `defect_formation_energy.ipynb` notebook calculates the formation energy of a neutral defect with a multi-material workflow. The job takes two materials, in order: the defective supercell and the pristine supercell. Only the defective supercell is calculated; the pristine total energy is taken from a finished total energy job, and the elemental chemical potentials from the total energies of the Standata elemental reference materials, all calculated beforehand with the [Total Energy](total-energy.md) notebook. The result is the formation energy of the whole defective cell, not per defect.

## 2. Open the notebook

In [JupyterLite](overview.md#2-open-a-notebook), the notebook is `made/workflows/defect_formation_energy.ipynb`, entry 6.5.1 "Defect formation energy" of `made/workflows/Introduction.ipynb`.

## 3. Set the parameters

Cell 1.2 holds the materials, workflow and compute parameters:

```python
from datetime import datetime
from mat3ra.ide.compute import QueueName

# 2. Auth and organization parameters
ORGANIZATION_NAME = None

# 3. Material parameters
FOLDER = "../uploads"
DEFECTIVE_NAME = "Si"  # defective supercell: name in uploads or on the platform
PRISTINE_NAME = "Si"  # defect-free version of the SAME supercell

# 4. Workflow parameters
WORKFLOW_SEARCH_TERM = "defect_formation_energy.json"
APPLICATION_NAME = "espresso"
MY_WORKFLOW_NAME = "Defect Formation Energy"

# 5. Compute parameters
CLUSTER_NAME = None  # specify full or partial name i.e. "cluster-001" to select
QUEUE_NAME = QueueName.D
PPN = 1

# 6. Job parameters
timestamp = datetime.now().strftime("%Y-%m-%d %H:%M")
POLL_INTERVAL = 30  # seconds
```

`DEFECTIVE_NAME` and `PRISTINE_NAME` are looked up with [`load_material`](overview.md#32-material-and-its-source). The pristine supercell is the defect-free version of the same supercell; the [`create_point_defect.ipynb`](../materials/create-point-defect.md) structure notebook builds both.

The [account](overview.md#31-account), [`FOLDER`](overview.md#32-material-and-its-source), [workflow](overview.md#33-workflow-and-application), [compute](overview.md#38-compute-resources) and [job](overview.md#39-job-and-polling) parameters are common to the simulation notebooks.

Cell 1.3 holds the k-grid and the chemical potentials:

```python
SCF_KGRID = None  # e.g. [4, 4, 4]; None takes the pristine reference job's grid
CHEMICAL_POTENTIALS = {}  # Δμ per element, eV/atom, e.g. {"O": -0.12}
```

`SCF_KGRID` is the k-grid of both supercells, on which the pristine total energy job has to have run; with `None`, it is the grid of the pristine reference job. `CHEMICAL_POTENTIALS` holds the changes of the chemical potentials Δμ per element, in eV/atom, for example from [Formation Energies and Convex Hull](analyze-convex-hull.md); the notebook then also reports and plots the formation energy at these values.

## 4. Run and read the result

Run the notebook with *Run* > *Run All* and log in when it asks, as in [Authentication in JupyterLite]({{ interface_url }}/jupyterlite/authentication/).

After the job finishes, section 7 shows the defect formation energy and prints the elemental reference energies per atom used by the job.

## 5. Interactive JupyterLite notebook

The interactive JupyterLite notebook for calculating the defect formation energy can be accessed below.

{% with origin_url=config.extra.jupyterlite.origin_url_lab %}
{% with notebooks_path_root=config.extra.jupyterlite.notebooks_path_root %}
{% with notebook_name='workflows/defect_formation_energy.ipynb' %}
{% include 'jupyterlite_embed.html' %}
{% endwith %}
{% endwith %}
{% endwith %}

## 6. Related

[Calculate Defect Formation Energy](../../dft/thermodynamic/defect-formation-energy.md) runs the defect formation energy workflow from the web interface.
