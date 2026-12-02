---
tags:
  - notebooks
  - jupyterlite
  - workflows
  - jobs

hide:
  - tags
# YAML header
render_macros: true
---

# Simulation Notebooks

## 1. Introduction

Simulation notebooks run a calculation on the Mat3ra platform from Python: they load a material, build a [workflow]({{ reference_url }}/workflows/overview/), create a [job]({{ reference_url }}/jobs/overview/), submit it and read the results back. They live in the [`other/materials_designer/workflows`](https://github.com/mat3ra/api-examples/tree/main/other/materials_designer/workflows){:target='_blank'} folder of the API examples repository; the two notebooks in its `local` subfolder run in the notebook itself and submit no job. The pages in this section follow the folder's `Introduction.ipynb`, which lists the notebooks by category. The steps and parameters shared by the notebooks are described once on this page.

## 2. Open a notebook

The notebooks open in JupyterLite, either from the "Advanced > [JupyterLite Transformation]({{ interface_url }}/materials-designer/header-menu/advanced/jupyterlite-dialog/)" menu item of Materials Designer or in a browser tab, as described in [Accessing JupyterLite]({{ interface_url }}/jupyterlite/accessing-jupyterlite/). In JupyterLite they are in the `workflows` folder next to the structure notebooks.

Cell 1.1 installs the packages the notebook needs in JupyterLite. The parameters are in cells 1.2 and 1.3, and the default values run as they are. The notebook runs with *Run* > *Run All*.

## 3. Set the common parameters

Cell 1.2 holds the parameters most notebooks share. In `total_energy.ipynb` it reads:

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

### 3.1. Log in and select the account

Section 2 of each notebook calls `await authenticate()`. A notebook opened from the platform receives the credentials from it; otherwise the notebook shows an OpenID Connect (OIDC) device login, confirmed in the browser. [Authentication in JupyterLite]({{ interface_url }}/jupyterlite/authentication/) shows both.

`ORGANIZATION_NAME` selects the account that owns the materials, workflows and jobs: the personal account with `None`, or the account of the [organization]({{ reference_url }}/collaboration/organizations/overview/) with that name. `client.list_accounts()` prints the accounts available. The job goes to the default project of the selected account.

### 3.2. Load the material

`FOLDER` is the `uploads` folder where the [structure notebooks](../materials/overview.md) save their results, and `MATERIAL_NAME` the material's name or a part of it. Most notebooks look for it in `FOLDER` with `load_material_from_folder`, then in Standata. The defect formation energy, phonon, Schottky barrier and valence band offset notebooks take the material's name in their own variable and call `load_material`, which searches `FOLDER` and the account's [materials collection]({{ reference_url }}/accounts/collections/), then Standata; a part of a name has to match one material only.

The notebook saves the material to the account with `get_or_create_material`, which reuses a material with the same structure if the account already has one. The NEB notebook (`neb.ipynb`) and the convex hull notebook (`analyze_convex_hull.ipynb`) take a materials set by `MATERIAL_SET` instead; `utils_create_material_set.ipynb` creates one.

### 3.3. Select the workflow

`APPLICATION_NAME` is the simulation engine, `WORKFLOW_SEARCH_TERM` the name of the workflow in Standata, and `MY_WORKFLOW_NAME` the name of the workflow and the start of the job name.

`ADD_RELAXATION = True` adds a structural relaxation before the calculation, as in [Structural Relaxation](../../dft/addons/structural-relaxation.md). Eleven notebooks have this switch; the relaxation notebook (`relaxation.ipynb`) is the relaxation itself.

### 3.4. Set the compute resources

With `CLUSTER_NAME = None`, the job goes to the first cluster that `client.clusters.list()` returns; a full or partial hostname selects another. `QUEUE_NAME` is one of the [queues]({{ resources_url }}/infrastructure/resource/queues/), and `PPN` the number of cores; both are described in [Compute Parameters]({{ resources_url }}/infrastructure/compute/parameters/).

The phonon notebooks (`phonon_dos_dispersion.ipynb`, `phonon_dos_dispersion_magn.ipynb`) and the charged defect notebook (`defect_formation_energy_charged.ipynb`) also set the time limit of the job, as `TIME_LIMIT = "04:00:00"` under the compute parameters.

## 4. Set the model and the k-grids

Cell 1.3 holds the parameters of the method. In `band_structure.ipynb` it reads:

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

`PSEUDOPOTENTIAL_TYPE` and `FUNCTIONAL`, with `MODEL_SUBTYPE` in cell 1.2 (`"gga"` or `"lda"`), set the [Density Functional Theory]({{ reference_url }}/models-directory/dft/overview/) (DFT) model. `ECUTWFC` and `ECUTRHO` are the plane-wave cutoffs in Ry, and `ADDITIONAL_PARAMETERS` adds Quantum ESPRESSO input values in the format of its comment.

With `None`, a k-point grid is the workflow's default, set by the number of k-points per reciprocal atom (KPPRA). `RELAXATION_KGRID` applies to the relaxation added by `ADD_RELAXATION`, `SCF_KGRID` to the self-consistent step, `NSCF_KGRID` to the non-self-consistent step of the notebooks that have one, and `KPATH` to the band structure path. [k-point Convergence](../../dft/addons/kpt-convergence.md) shows how to choose a grid.

## 5. Run the job and read the results

The notebook creates the job from the material, the workflow and the compute configuration, names it after `MY_WORKFLOW_NAME`, the material and `timestamp`, and submits it. It then checks the job status every `POLL_INTERVAL` seconds until the job finishes. The job is listed in the [Jobs Explorer]({{ interface_url }}/jobs/ui/explorer/) as well.

The last section of the notebook reads the properties of the finished job and plots or prints them. The same results are on the job's [Results tab]({{ interface_url }}/jobs/ui/results-tab/).
