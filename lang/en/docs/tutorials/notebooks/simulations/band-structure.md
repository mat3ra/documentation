---
tags:
  - notebooks
  - band-structure
  - density-of-states

hide:
  - tags
# YAML header
render_macros: true
---

# Band Structure / Band Structure + DOS

## 1. Introduction

The `band_structure.ipynb` notebook calculates the electronic [band structure]({{ reference_url }}/properties-directory/non-scalar/bandstructure/) of a material and, optionally, the [density of states]({{ reference_url }}/properties-directory/non-scalar/electronic-dos/) (DOS) with a Standata workflow in Quantum ESPRESSO.

## 2. Open the notebook

In [JupyterLite](overview.md#2-open-a-notebook), the notebook is `made/workflows/band_structure.ipynb`, entry 4.2.1 "Band Structure / Band Structure + DOS" of `made/workflows/Introduction.ipynb`.

## 3. Set the parameters

Cell 1.2 holds the material, workflow and compute parameters:

```python
from datetime import datetime
from mat3ra.ide.compute import QueueName

# 2. Auth and organization parameters
ORGANIZATION_NAME = None

# 3. Material parameters
FOLDER = "../uploads"
MATERIAL_NAME = "Graphene"

# 4. Workflow parameters
# Options: "band_structure" / "band_structure_dos"
CALCULATION_TYPE = "band_structure"

APPLICATION_NAME = "espresso"
ADD_RELAXATION = False

WORKFLOW_SEARCH_TERM = f"{CALCULATION_TYPE}.json"
MY_WORKFLOW_NAME = CALCULATION_TYPE.replace("_", " ").title() + (" (relax)" if ADD_RELAXATION else "")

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

`CALCULATION_TYPE` selects the Standata workflow `<CALCULATION_TYPE>.json`: `"band_structure"`, or `"band_structure_dos"`, which adds the DOS. `ADD_RELAXATION = True` adds a relaxation before the calculation.

The [account](overview.md#31-account), [material](overview.md#32-material-and-its-source), [workflow](overview.md#33-workflow-and-application), [compute](overview.md#38-compute-resources) and [job](overview.md#39-job-and-polling) parameters are common to the simulation notebooks.

Cell 1.3 holds the method parameters:

```python
# Method parameters
PSEUDOPOTENTIAL_TYPE = "us"  # "us" (ultrasoft), "nc" (norm-conserving), "paw"
FUNCTIONAL = "pbe"           # for gga: "pbe", "pbesol"; for lda: "pz"

# K-grids and k-path
RELAXATION_KGRID = None  # e.g. [4, 4, 4]
SCF_KGRID = None         # e.g. [8, 8, 8]
NSCF_KGRID = None        # e.g. [12, 12, 12] — used for band_structure_dos
KPATH = None             # [{"point": "Γ", "steps": 10}, {"point": "M", "steps": 10}, {"point": "K", "steps": 10}, {"point": "Γ", "steps": 10}]

# Energy cutoffs
ECUTWFC = 40
ECUTRHO = 200

# Additional QE input parameters per unit
# Format: {"unit_name": {"namelist": {"parameter": value}}}
ADDITIONAL_PARAMETERS = {
    # "pw_nscf": {"system": {"occupations": "tetrahedra_opt"}},
}
```

`NSCF_KGRID` applies to the non-self-consistent step of `"band_structure_dos"`, and `KPATH` is the path of the band structure, in the format of its comment. `ADDITIONAL_PARAMETERS` adds Quantum ESPRESSO input values per unit, in the format of its comment. The [model](overview.md#34-method-and-model), [k-point](overview.md#35-k-points-and-paths) and [cutoff](overview.md#36-cutoffs-and-engine-input) parameters are common to the simulation notebooks.

## 4. Run and read the result

Run the notebook with *Run* > *Run All* and log in when it asks, as in [Authentication in JupyterLite]({{ interface_url }}/jupyterlite/authentication/).

After the job finishes, section 8 plots the band structure and, with `"band_structure_dos"`, the DOS.

## 5. Interactive JupyterLite notebook

The interactive JupyterLite notebook for calculating the band structure can be accessed below.

{% with origin_url=config.extra.jupyterlite.origin_url_lab %}
{% with notebooks_path_root=config.extra.jupyterlite.notebooks_path_root %}
{% with notebook_name='workflows/band_structure.ipynb' %}
{% include 'jupyterlite_embed.html' %}
{% endwith %}
{% endwith %}
{% endwith %}

## 6. Related

[Electronic Band Structure Calculation](../../dft/electronic/band-structure.md) and [Calculate Electronic Density of States](../../dft/electronic/density-of-states.md) calculate the same properties from the web interface.
