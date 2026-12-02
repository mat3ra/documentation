---
tags:
  - notebooks
  - interfacial-energy
  - interface

hide:
  - tags
# YAML header
render_macros: true
---

# Interfacial Energy

## 1. Introduction

The `interfacial_energy.ipynb` notebook calculates the interfacial energy γ (eV/Å²) of an interface with a multi-material workflow. The job takes three materials, in order: the interface, the substrate bulk and the film bulk. Only the interface is calculated; the two bulks are found from the build metadata of the interface, and their total energies are taken from finished total energy jobs, calculated beforehand with the [Total Energy](total-energy.md) notebook.

## 2. Open the notebook

In [JupyterLite](overview.md#2-open-a-notebook), the notebook is `made/workflows/interfacial_energy.ipynb`, entry 6.3.1 "Interfacial energy calculation" of `made/workflows/Introduction.ipynb`.

## 3. Set the parameters

Cell 1.2 holds the interface, workflow and compute parameters:

```python
from datetime import datetime
from mat3ra.ide.compute import QueueName

# 2. Auth and organization parameters
ORGANIZATION_NAME = None

# 3. Material parameters
FOLDER = "../uploads"
INTERFACE_NAME = "Interface"  # Name to search in uploads or on the platform

# 4. Workflow parameters
WORKFLOW_SEARCH_TERM = "interfacial_energy.json"
APPLICATION_NAME = "espresso"
MY_WORKFLOW_NAME = "Interfacial Energy"

# 5. Compute parameters
CLUSTER_NAME = None  # specify full or partial name i.e. "cluster-001" to select
QUEUE_NAME = QueueName.D
PPN = 1

# 6. Job parameters
timestamp = datetime.now().strftime("%Y-%m-%d %H:%M")
POLL_INTERVAL = 30  # seconds
```

`INTERFACE_NAME` is looked up in `FOLDER`, then among the account's materials; the [Interface with Minimal Strain (ZSL)](../../materials/jupyterlite-zsl.md) notebook builds an interface whose name contains the default `"Interface"`.

The [account](overview.md#31-account), [`FOLDER`](overview.md#32-material-and-its-source), [workflow](overview.md#33-workflow-and-application), [compute](overview.md#38-compute-resources) and [job](overview.md#39-job-and-polling) parameters are common to the simulation notebooks.

Cell 1.3 holds the k-grid, the number of interfaces and the source of the bulk total energies:

```python
# K-grid for interface SCF (if not set, KPPRA is used by default)
SCF_KGRID = None  # e.g., [4, 4, 1]

# Number of interfaces in the supercell: 1 if the slab has vacuum (one physical
# interface), 2 for a periodic stack with no vacuum. Substrate and film
# multiplicities are derived automatically from the structures.
N_INTERFACES = 1

# Whose total_energy properties to consider for the substrate/film bulk
# references: "public" (any owner, highest precision wins), "curators" (only
# curators'), or "my_account" (curators' or your own).
BULK_TOTAL_ENERGY_SOURCE = "my_account"
```

`SCF_KGRID` is the k-grid of the interface. `N_INTERFACES` is the number of interfaces in the cell: 1 for a slab with vacuum, 2 for a periodic stack without vacuum. `BULK_TOTAL_ENERGY_SOURCE` selects whose total energies of the bulks are used: `"public"` (any owner, highest precision), `"curators"`, or `"my_account"` (the curators' or the account's own).

## 4. Run and read the result

Run the notebook with *Run* > *Run All* and log in when it asks, as in [Authentication in JupyterLite]({{ interface_url }}/jupyterlite/authentication/).

Section 3 removes the atom labels of the interface before saving it, and stops when a bulk has no finished total energy job. After the job finishes, section 7 shows the interfacial energy and prints the total energies of the interface and of the two bulks.

## 5. Interactive JupyterLite notebook

The interactive JupyterLite notebook for calculating the interfacial energy can be accessed below.

{% with origin_url=config.extra.jupyterlite.origin_url_lab %}
{% with notebooks_path_root=config.extra.jupyterlite.notebooks_path_root %}
{% with notebook_name='workflows/interfacial_energy.ipynb' %}
{% include 'jupyterlite_embed.html' %}
{% endwith %}
{% endwith %}
{% endwith %}

## 6. Related

[Calculate Interfacial Energy](../../dft/thermodynamic/interfacial-energy.md) runs the interfacial energy workflow from the web interface.
