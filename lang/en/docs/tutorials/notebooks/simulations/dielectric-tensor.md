---
tags:
  - notebooks
  - dielectric
  - optical

hide:
  - tags
# YAML header
render_macros: true
---

# Dielectric Tensor (Optical Dielectric Function)

## 1. Introduction

The `dielectric_tensor.ipynb` notebook calculates the frequency-dependent optical dielectric function ε(ω) of a material in Quantum ESPRESSO. The workflow runs the self-consistent and non-self-consistent steps (`pw.x`) and the independent-particle dielectric response (`epsilon.x`).

## 2. Open the notebook

In [JupyterLite](overview.md#2-open-a-notebook), the notebook is `made/workflows/dielectric_tensor.ipynb`, entry 8.2.1 "Dielectric tensor calculation" of `made/workflows/Introduction.ipynb`.

## 3. Set the parameters

Cell 1.2 holds the material, workflow and compute parameters:

```python
from datetime import datetime
from mat3ra.ide.compute import QueueName

# 2. Auth and organization parameters
ORGANIZATION_NAME = None

# 3. Material parameters
FOLDER = "../uploads"
MATERIAL_NAME = "Silicon"  # small primitive cell (FCC, mp-149); NC pseudopotential available

# 4. Workflow parameters
WORKFLOW_SEARCH_TERM = "dielectric_tensor.json"
APPLICATION_NAME = "espresso"
MY_WORKFLOW_NAME = "Dielectric Function"

# Model parameters
MODEL_SUBTYPE = "gga"  # "gga" or "lda"

# 5. Compute parameters
CLUSTER_NAME = None  # specify full or partial name i.e. "cluster-001" to select
QUEUE_NAME = QueueName.D
PPN = 1

# 6. Job parameters
timestamp = datetime.now().strftime("%Y-%m-%d %H:%M")
POLL_INTERVAL = 30  # seconds
```

The [account](overview.md#31-account), [material](overview.md#32-material-and-its-source), [workflow](overview.md#33-workflow-and-application), [compute](overview.md#38-compute-resources) and [job](overview.md#39-job-and-polling) parameters are common to the simulation notebooks.

Cell 1.3 holds the method, k-grid and energy grid parameters:

```python
# Method parameters
# NOTE: epsilon.x (used to compute the dielectric function) does NOT support
# ultrasoft or PAW pseudopotentials -- norm-conserving ("nc") is required.
PSEUDOPOTENTIAL_TYPE = "nc"  # "nc" (norm-conserving) -- required; "us"/"paw" will fail
FUNCTIONAL = "pbe"           # for gga: "pbe", "pbesol"; for lda: "pz"

# Relax the structure before computing the dielectric response. Recommended for
# any material not already at its equilibrium geometry (e.g. Graphene / 2D).
ADD_RELAXATION = False

# Electronic k-grids; if None, the workflow default is used
RELAXATION_KGRID = None  # e.g. [8, 8, 8]  (used only when ADD_RELAXATION)
SCF_KGRID = None         # e.g. [8, 8, 8] (3D) or [12, 12, 1] (2D)
# The NSCF step recomputes the full (non-symmetry-reduced) k-mesh that epsilon.x
# integrates over; for a converged dielectric function it should be at least as
# dense as, and typically denser than, the SCF grid (e.g. [16, 16, 16]).
NSCF_KGRID = None       # e.g. [16, 16, 16] (3D) or [24, 24, 1] (2D)

# Energy cutoffs (raise for harder cases -- e.g. 60 / 480 for Graphene)
ECUTWFC = 40
ECUTRHO = 200

# epsilon.x energy grid (all values in eV)
ENERGY_GRID_MIN = 0.0     # wmin
ENERGY_GRID_MAX = 15.0    # wmax
ENERGY_GRID_POINTS = 500  # nw
INTERSMEAR = 0.2   # Lorentzian broadening between bands (eV)
INTRASMEAR = 0.0   # Drude-like intraband broadening (eV); set > 0 for metals
ENERGY_GRID_SHIFT = 0.0   # rigid shift of the energy grid (eV)
```

`PSEUDOPOTENTIAL_TYPE` has to be `"nc"`, since `epsilon.x` does not support ultrasoft or projector augmented wave pseudopotentials. [`ADD_RELAXATION`](overview.md#33-workflow-and-application) works as in the other simulation notebooks that have it. `NSCF_KGRID` is the grid `epsilon.x` integrates over; the comment recommends one at least as dense as `SCF_KGRID`. `ENERGY_GRID_MIN`, `ENERGY_GRID_MAX` and `ENERGY_GRID_POINTS` set the energy grid of ε(ω) in eV, `INTERSMEAR` the broadening between bands, `INTRASMEAR` the intraband broadening, set above zero for metals, and `ENERGY_GRID_SHIFT` a rigid shift of the grid.

The [model](overview.md#34-method-and-model), [k-point](overview.md#35-k-points-and-paths) and [cutoff and engine input](overview.md#36-cutoffs-and-engine-input) parameters are common to the simulation notebooks.

## 4. Run and read the result

Run the notebook with *Run* > *Run All* and log in when it asks, as in [Authentication in JupyterLite]({{ interface_url }}/jupyterlite/authentication/).

After the job finishes, section 8 plots the real and imaginary parts of the dielectric tensor.

## 5. Interactive JupyterLite notebook

The interactive JupyterLite notebook for calculating the dielectric function can be accessed below.

{% with origin_url=config.extra.jupyterlite.origin_url_lab %}
{% with notebooks_path_root=config.extra.jupyterlite.notebooks_path_root %}
{% with notebook_name='workflows/dielectric_tensor.ipynb' %}
{% include 'jupyterlite_embed.html' %}
{% endwith %}
{% endwith %}
{% endwith %}

## 6. Related

[Optical Properties with Optimal Basis Functions](../../dft/optical/epsilon-optimal-basis.md) calculates the dielectric function from the web interface.
