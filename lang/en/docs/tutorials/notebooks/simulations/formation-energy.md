---
tags:
  - notebooks
  - formation-energy

hide:
  - tags
# YAML header
render_macros: true
---

# Formation Energy

## 1. Introduction

The `formation_energy.ipynb` notebook calculates the [formation energy]({{ reference_url }}/properties-directory/scalar/formation-energy/) of a compound with the Standata formation energy workflow. The elemental references are the Standata elemental materials of its elements, whose total energies are calculated beforehand with the [Total Energy](total-energy.md) notebook.

## 2. Open the notebook

In [JupyterLite](overview.md#2-open-a-notebook), the notebook is `made/workflows/formation_energy.ipynb`, entry 6.6.1 "Compound formation energy" of `made/workflows/Introduction.ipynb`.

## 3. Set the parameters

Cell 1.2 holds the material, workflow and compute parameters:

```python
from datetime import datetime
from mat3ra.ide.compute import QueueName

# 2. Auth and organization parameters
ORGANIZATION_NAME = None

# 3. Material parameters
FOLDER = "../uploads"
MATERIAL_NAME = "Silicon"  # Name of the compound to load from uploads folder, Standata, or platform

# 4. Workflow parameters
WORKFLOW_SEARCH_TERM = "formation_energy.json"
APPLICATION_NAME = "espresso"
MY_WORKFLOW_NAME = "Formation Energy"

# 5. Compute parameters
CLUSTER_NAME = None  # specify full or partial name i.e. "cluster-001" to select
QUEUE_NAME = QueueName.D
PPN = 1

# 6. Job parameters
timestamp = datetime.now().strftime("%Y-%m-%d %H:%M")
POLL_INTERVAL = 30  # seconds
```

The [account](overview.md#31-account), [material](overview.md#32-material-and-its-source), [workflow](overview.md#33-workflow-and-application), [compute](overview.md#38-compute-resources) and [job](overview.md#39-job-and-polling) parameters are common to the simulation notebooks.

Cell 1.3 holds the k-grid and the source of the elemental total energies:

```python
# K-grid for SCF (if not set, the workflow default is used)
SCF_KGRID = None  # e.g. [6, 6, 6]

# Elemental total energy source
# Controls whose total_energy properties are used for elemental references:
#   'public'     — any owner (highest precision wins)
#   'curators'   — only curators' properties
#   'my_account' — curators' or your own properties
ELEMENTAL_TE_SOURCE = "public"
```

`SCF_KGRID` is the k-grid of the compound. `ELEMENTAL_TE_SOURCE` selects whose elemental total energies are used: `"public"` (any owner, highest precision), `"curators"`, or `"my_account"` (the curators' or the account's own).

## 4. Run and read the result

Run the notebook with *Run* > *Run All* and log in when it asks, as in [Authentication in JupyterLite]({{ interface_url }}/jupyterlite/authentication/).

Section 4 stops when an elemental reference has no total energy. After the job finishes, section 8 shows the formation energy.

## 5. Interactive JupyterLite notebook

The interactive JupyterLite notebook for calculating the formation energy can be accessed below.

{% with origin_url=config.extra.jupyterlite.origin_url_lab %}
{% with notebooks_path_root=config.extra.jupyterlite.notebooks_path_root %}
{% with notebook_name='workflows/formation_energy.ipynb' %}
{% include 'jupyterlite_embed.html' %}
{% endwith %}
{% endwith %}
{% endwith %}

## 6. Related

[Calculate Formation Energy](../../dft/thermodynamic/formation-energy.md) runs the formation energy workflow from the web interface.
