---
tags:
  - notebooks
  - phonons

hide:
  - tags
# YAML header
render_macros: true
---

# Phonon Density of States + Dispersions

## 1. Introduction

The `phonon_dos_dispersion.ipynb` notebook calculates the [phonon dispersion]({{ reference_url }}/properties-directory/non-scalar/phonon-dispersions/) and the [phonon density of states]({{ reference_url }}/properties-directory/non-scalar/phonon-dos/) (DOS) of a material in Quantum ESPRESSO. The workflow runs the self-consistent step (`pw.x`), density functional perturbation theory (DFPT) on a q-grid (`ph.x`), the interatomic force constants (`q2r.x`), and the DOS and dispersion (`matdyn.x`). The cost grows steeply with the number of atoms, so the notebook is meant for a small primitive cell.

## 2. Open the notebook

In [JupyterLite](overview.md#2-open-a-notebook), the notebook is `made/workflows/phonon_dos_dispersion.ipynb`, entry 5.1.1 "Phonon DOS and Dispersion" of `made/workflows/Introduction.ipynb`.

## 3. Set the parameters

Cell 1.2 holds the material, workflow and compute parameters:

```python
from datetime import datetime
from mat3ra.ide.compute import QueueName

# 2. Auth and organization parameters
ORGANIZATION_NAME = None

# 3. Material parameters
FOLDER = "../uploads"
MATERIAL_NAME = "Silicon"  # small primitive cell (FCC, mp-149); phonon DFPT is expensive

# 4. Workflow parameters
WORKFLOW_SEARCH_TERM = "phonon_dos_dispersion.json"
APPLICATION_NAME = "espresso"
MY_WORKFLOW_NAME = "Phonon Density of States + Dispersions"

# Model parameters
MODEL_SUBTYPE = "gga"  # "gga" or "lda"

# 5. Compute parameters
CLUSTER_NAME = None  # specify full or partial name i.e. "cluster-001" to select
QUEUE_NAME = QueueName.D
PPN = 1
TIME_LIMIT = "04:00:00"

# 6. Job parameters
timestamp = datetime.now().strftime("%Y-%m-%d %H:%M")
POLL_INTERVAL = 30  # seconds
```

`MATERIAL_NAME` is looked up with [`load_material`](overview.md#32-material-and-its-source). [`TIME_LIMIT`](overview.md#38-compute-resources) works as in the other simulation notebooks that have it.

The [account](overview.md#31-account), [`FOLDER`](overview.md#32-material-and-its-source), [workflow](overview.md#33-workflow-and-application), [compute](overview.md#38-compute-resources) and [job](overview.md#39-job-and-polling) parameters are common to the simulation notebooks.

Cell 1.3 holds the method and phonon parameters:

```python
# Method parameters
PSEUDOPOTENTIAL_TYPE = "us"  # "us" (ultrasoft), "nc" (norm-conserving), "paw"
FUNCTIONAL = "pbe"           # for gga: "pbe", "pbesol"; for lda: "pz"

# Relax the structure before phonons. Phonons require a force-minimized geometry —
# an unrelaxed structure produces imaginary (negative) modes. Recommended for any
# material not already at its equilibrium geometry (e.g. Graphene / 2D).
ADD_RELAXATION = False

# Electronic k-grids; if None, the workflow default is used
SCF_KGRID = None         # e.g. [8, 8, 8]
RELAXATION_KGRID = None  # e.g. [8, 8, 8]

# Phonon q-grid for the DFPT run (ph.x); if None, the workflow default is used
PHONON_QGRID = None      # e.g. [4, 4, 4]

# Phonon DOS interpolation grid (matdyn.x); if None, the workflow default is used
DOS_QGRID = None         # e.g. [12, 12, 12]

# Phonon dispersion path (matdyn.x); if None, the workflow default is used
QPATH = None             # [{"point": "Γ", "steps": 20}, {"point": "X", "steps": 20}, {"point": "W", "steps": 20}, {"point": "K", "steps": 20}, {"point": "Γ", "steps": 20}, {"point": "L", "steps": 20}]

# Energy cutoffs (raise for harder cases — e.g. 60 / 480 for Graphene)
ECUTWFC = 40
ECUTRHO = 200
```

[`ADD_RELAXATION`](overview.md#33-workflow-and-application) works as in the other simulation notebooks that have it. `PHONON_QGRID` is the q-grid of `ph.x`, `DOS_QGRID` the interpolation grid of the DOS and `QPATH` the dispersion path of `matdyn.x`, set like the [k-points and paths](overview.md#35-k-points-and-paths). The comment on the cutoffs gives higher values for harder cases, such as graphene.

The [model](overview.md#34-method-and-model), [k-point](overview.md#35-k-points-and-paths) and [cutoff and engine input](overview.md#36-cutoffs-and-engine-input) parameters are common to the simulation notebooks.

## 4. Run and read the result

Run the notebook with *Run* > *Run All* and log in when it asks, as in [Authentication in JupyterLite]({{ interface_url }}/jupyterlite/authentication/).

After the job finishes, section 8 plots the phonon dispersion and the phonon DOS.

## 5. Interactive JupyterLite notebook

The interactive JupyterLite notebook for calculating the phonon dispersion and density of states can be accessed below.

{% with origin_url=config.extra.jupyterlite.origin_url_lab %}
{% with notebooks_path_root=config.extra.jupyterlite.notebooks_path_root %}
{% with notebook_name='workflows/phonon_dos_dispersion.ipynb' %}
{% include 'jupyterlite_embed.html' %}
{% endwith %}
{% endwith %}
{% endwith %}

## 6. Related

[Phonon Dispersions and Density of States Calculation](../../dft/vibrational/phonon-dispersion-dos.md) calculates the phonon dispersion and DOS from the web interface.
