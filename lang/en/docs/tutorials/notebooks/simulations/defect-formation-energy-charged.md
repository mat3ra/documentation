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

# Defect Formation Energy of Charged Defects

## 1. Introduction

The `defect_formation_energy_charged.ipynb` notebook calculates the formation energy of a defect as a function of its charge state and of the supercell size. It builds a pristine and a defective supercell for each size from the pristine cell, creates total energy and band gap jobs for any pristine supercell that lacks them, and runs one defect formation energy job per size and charge state. No analytical finite-size correction is applied; a fit over several supercell sizes extrapolates to the isolated defect instead.

## 2. Open the notebook

In [JupyterLite](overview.md#2-open-a-notebook), the notebook is `made/workflows/defect_formation_energy_charged.ipynb`, entry 6.5.2 "Defect formation energy of charged defects" of `made/workflows/Introduction.ipynb`.

## 3. Set the parameters

Cell 1.2 holds the material, workflow and compute parameters:

```python
from datetime import datetime
from mat3ra.ide.compute import QueueName

# 2. Auth and organization parameters
ORGANIZATION_NAME = None

# 3. Material parameters
FOLDER = "../uploads"
PRISTINE_NAME = "Si"  # Name of the material to load from Standata, uploads folder, or platform
VISUALIZATION_REPETITIONS = [1, 1, 1]

# 4. Workflow parameters
WORKFLOW_SEARCH_TERM = "defect_formation_energy.json"
APPLICATION_NAME = "espresso"
MY_WORKFLOW_NAME = "Defect Formation Energy"

# 5. Compute parameters
CLUSTER_NAME = None  # specify full or partial name i.e. "cluster-001" to select
QUEUE_NAME = QueueName.D
PPN = 1
TIME_LIMIT = "04:00:00"

# 6. Job parameters
timestamp = datetime.now().strftime("%Y-%m-%d %H:%M")
POLL_INTERVAL = 30  # seconds
```

`PRISTINE_NAME` is taken from Standata when a Standata material matches it, otherwise looked up with [`load_material`](overview.md#32-material-and-its-source). `TIME_LIMIT` is the time limit of every job.

The [account](overview.md#31-account), [`FOLDER`](overview.md#32-material-and-its-source), [workflow](overview.md#33-workflow-and-application), [compute](overview.md#38-compute-resources) and [job](overview.md#39-job-and-polling) parameters are common to the simulation notebooks.

Cell 1.3 holds the defect, size and charge parameters:

```python
DEFECT_CONFIGS = [
    {"type": "vacancy", "coordinate": [0.0, 0.0, 0.0], "placement_method": "closest_site"},
]

SUPERCELL_SCALINGS = [1]  # e.g. [2, 3]

CHARGES = [0]  # e.g. [1, 0, -1, -2, -3]

SCF_KGRID = None  # e.g. [4, 4, 4]; None takes the pristine reference job's grid
CHEMICAL_POTENTIALS = {}  # Δμ per element, eV/atom, e.g. {"O": -0.12}

RELAX_PRISTINE_MATERIAL = False
RELAX_DEFECTIVE_MATERIAL = False
```

`DEFECT_CONFIGS` lists the defects placed in each supercell, with coordinates in the crystal basis of the pristine cell; the default is a vacancy at the origin. `SUPERCELL_SCALINGS` are the supercell sizes and `CHARGES` the charge states. `SCF_KGRID` is the k-grid, the same for the pristine and defective cells; with `None`, it comes from the pristine reference job. `CHEMICAL_POTENTIALS` holds the changes of the chemical potentials Δμ per element, in eV/atom, for example from [Formation Energies and Convex Hull](analyze-convex-hull.md).

`RELAX_PRISTINE_MATERIAL = True` relaxes the pristine cell at variable cell before the supercells are built from it. `RELAX_DEFECTIVE_MATERIAL = True` relaxes each defective supercell at fixed cell in its charge state before its calculation.

## 4. Run and read the result

Run the notebook with *Run* > *Run All* and log in when it asks, as in [Authentication in JupyterLite]({{ interface_url }}/jupyterlite/authentication/).

Section 6 submits the missing pristine reference jobs and one defect formation energy job per size and charge state, each tagged `charge:<q>`. After the jobs finish, section 7 tabulates the formation energies at the valence band maximum, plots the formation energy against the Fermi level for the largest supercell with every charge state, tabulates the Fermi level range in which each charge state is stable, and, with two or more sizes, plots the finite-size extrapolation.

## 5. Interactive JupyterLite notebook

The interactive JupyterLite notebook for calculating the formation energy of charged defects can be accessed below.

{% with origin_url=config.extra.jupyterlite.origin_url_lab %}
{% with notebooks_path_root=config.extra.jupyterlite.notebooks_path_root %}
{% with notebook_name='workflows/defect_formation_energy_charged.ipynb' %}
{% include 'jupyterlite_embed.html' %}
{% endwith %}
{% endwith %}
{% endwith %}

## 6. Related

[Calculate Defect Formation Energy](../../dft/thermodynamic/defect-formation-energy.md) runs the defect formation energy workflow from the web interface.
