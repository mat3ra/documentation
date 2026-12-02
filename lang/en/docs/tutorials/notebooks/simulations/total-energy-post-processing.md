---
tags:
  - notebooks
  - total-energy
  - post-processing

hide:
  - tags
# YAML header
render_macros: true
---

# Total Energy + Post Processing

## 1. Introduction

The `total_energy_post_processing.ipynb` notebook calculates the [total energy]({{ reference_url }}/properties-directory/scalar/total-energy/) of a material in Quantum ESPRESSO and, with post-processing, the wavefunction amplitude or the average electrostatic potential. Each post-processing property has its own Standata subworkflow, which includes the self-consistent step; with both properties, the self-consistent step runs once.

## 2. Open the notebook

In [JupyterLite](overview.md#2-open-a-notebook), the notebook is `made/workflows/total_energy_post_processing.ipynb`, entry 2.2.1 "Wavefunction Amplitude / Average Electrostatic Potential" of `made/workflows/Introduction.ipynb`.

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
APPLICATION_NAME = "espresso"
ADD_RELAXATION = False

# Post-processing (PP) properties to calculate — list one or more, or use [] for total energy only:
POST_PROCESSING_PROPERTIES = ["wavefunction_amplitude"] # e.g., ["wavefunction_amplitude", "average_electrostatic_potential"]

# Model parameters
MODEL_SUBTYPE = "gga"  # or "lda"

MY_WORKFLOW_NAME = "Total Energy" + (
    " + " + ", ".join(
        p.replace("_", " ").title() for p in POST_PROCESSING_PROPERTIES) if POST_PROCESSING_PROPERTIES else "")

# 5. Compute parameters
CLUSTER_NAME = None  # specify full or partial name i.e. "cluster-001" to select
QUEUE_NAME = QueueName.D
PPN = 1

# 6. Job parameters
timestamp = datetime.now().strftime("%Y-%m-%d %H:%M")
POLL_INTERVAL = 30  # seconds
```

`POST_PROCESSING_PROPERTIES` lists the post-processing properties, `"wavefunction_amplitude"` and `"average_electrostatic_potential"`; `[]` calculates the total energy only. [`ADD_RELAXATION`](overview.md#33-workflow-and-application) works as in the other simulation notebooks that have it.

The [account](overview.md#31-account), [material](overview.md#32-material-and-its-source), [workflow](overview.md#33-workflow-and-application), [compute](overview.md#38-compute-resources) and [job](overview.md#39-job-and-polling) parameters are common to the simulation notebooks.

Cell 1.3 holds the method and post-processing parameters:

```python
# Method parameters
PSEUDOPOTENTIAL_TYPE = "us"  # ultrasoft pseudopotentials; alternatives: "nc" (norm-conserving), "paw"
FUNCTIONAL = "pbe"  # for gga: pbe, pbesol, etc.; for lda: pz, etc.

# set k-grid for relaxation and SCF (if not set, KPPRA is used by default)
RELAXATION_KGRID = None  # e.g., [4, 4, 4]
SCF_KGRID = None  # e.g., [4, 4, 4]

# Wavefunction amplitude parameters
# Band selection: "VBM" (Valence Band Maximum), "CBM" (Conduction Band Minimum = VBM+1), or an integer (1-based custom band index)
WFN_BAND = "VBM"
# XY fractional (crystal) coordinates of the sampling point; plot is always 1D along Z
WFN_X = 0.0  # x0(1) in fractional crystal coordinates [0, 1)
WFN_Y = 0.0  # x0(2) in fractional crystal coordinates [0, 1)

# Average electrostatic potential parameters
AVG_SAMPLING_SCALE = 1.0  # macroscopic average period factor
AVG_NUM_POINTS = 3000  # number of points along the averaging direction
AVG_SMOOTHING_WINDOW = 3.0  # smoothing window length (in Bohr)
```

`WFN_BAND` is the band whose amplitude is calculated: `"VBM"`, `"CBM"` or a band index starting from 1. `WFN_X` and `WFN_Y` are the fractional in-plane coordinates of the line along z on which the amplitude is sampled. `AVG_SAMPLING_SCALE`, `AVG_NUM_POINTS` and `AVG_SMOOTHING_WINDOW` set the period factor of the macroscopic average, the number of points along the averaging direction and the smoothing window in Bohr.

The [model](overview.md#34-method-and-model) and [k-point](overview.md#35-k-points-and-paths) parameters are common to the simulation notebooks.

## 4. Run and read the result

Run the notebook with *Run* > *Run All* and log in when it asks, as in [Authentication in JupyterLite]({{ interface_url }}/jupyterlite/authentication/).

After the job finishes, section 8 shows the total energy and plots the selected post-processing properties.

## 5. Interactive JupyterLite notebook

The interactive JupyterLite notebook for calculating the total energy with post-processing can be accessed below.

{% with origin_url=config.extra.jupyterlite.origin_url_lab %}
{% with notebooks_path_root=config.extra.jupyterlite.notebooks_path_root %}
{% with notebook_name='workflows/total_energy_post_processing.ipynb' %}
{% include 'jupyterlite_embed.html' %}
{% endwith %}
{% endwith %}
{% endwith %}
