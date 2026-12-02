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

Simulation notebooks run a calculation on the Mat3ra platform from Python: they load a material, build a [workflow]({{ reference_url }}/workflows/overview/), create a [job]({{ reference_url }}/jobs/overview/), submit it and read the results back. They live in the [`other/materials_designer/workflows`](https://github.com/mat3ra/api-examples/tree/main/other/materials_designer/workflows){:target='_blank'} folder of the API examples repository; the two notebooks in its `local` subfolder run in the notebook itself and submit no job. The pages in this section follow the folder's `Introduction.ipynb`, which lists the notebooks by category.

## 2. Open a notebook

The notebooks open in JupyterLite in the same way as the [structure notebooks](../materials/overview.md#2-open-a-notebook), from the `workflows` folder.

The parameters are named constants at the top of each notebook, and the default values run as they are. The notebook runs with *Run* > *Run All*.

## 3. Set the common parameters

### 3.1. Log in and select the account

A notebook that uses the platform calls `await authenticate()`. A notebook opened from the platform receives the credentials from it; otherwise the notebook shows an OpenID Connect (OIDC) device login, confirmed in the browser. [Authentication in JupyterLite]({{ interface_url }}/jupyterlite/authentication/) shows both.

`ORGANIZATION_NAME` selects the account that owns the materials, workflows and jobs: the personal account with `None`, or the account of the [organization]({{ reference_url }}/collaboration/organizations/overview/) with that name. `client.list_accounts()` prints the accounts available. The job goes to the default project of the selected account.

### 3.2. Load the material

`FOLDER` is the `uploads` folder where the [structure notebooks](../materials/overview.md) save their results, and `MATERIAL_NAME` the material's name or a part of it. A notebook loads the material in one of two ways: `load_material_from_folder` looks for it in `FOLDER`, then in Standata; `load_material` searches `FOLDER` and the account's [materials collection]({{ reference_url }}/accounts/collections/), then Standata, and a part of a name has to match one material only.

The notebook saves the material to the account with `get_or_create_material`, which reuses a material with the same structure if the account already has one. A notebook that works on several materials takes a materials set by `MATERIAL_SET` instead; `utils_create_material_set.ipynb` creates one.

### 3.3. Select the workflow

`APPLICATION_NAME` is the simulation engine, `WORKFLOW_SEARCH_TERM` the name of the workflow in Standata, and `MY_WORKFLOW_NAME` the name of the workflow and the start of the job name.

`ADD_RELAXATION = True` adds a structural relaxation before the calculation, as in [Structural Relaxation](../../dft/addons/structural-relaxation.md).

### 3.4. Set the compute resources

With `CLUSTER_NAME = None`, the job goes to the first cluster that `client.clusters.list()` returns; a full or partial hostname selects another. `QUEUE_NAME` is one of the [queues]({{ resources_url }}/infrastructure/resource/queues/), and `PPN` the number of cores; both are described in [Compute Parameters]({{ resources_url }}/infrastructure/compute/parameters/).

## 4. Set the model and the k-grids

`PSEUDOPOTENTIAL_TYPE` and `FUNCTIONAL`, with `MODEL_SUBTYPE` (`"gga"` or `"lda"`), set the [Density Functional Theory]({{ reference_url }}/models-directory/dft/overview/) (DFT) model. `ECUTWFC` and `ECUTRHO` are the plane-wave cutoffs in Ry, and `ADDITIONAL_PARAMETERS` adds Quantum ESPRESSO input values in the format of its comment.

With `None`, a k-point grid is the workflow's default, set by the number of k-points per reciprocal atom (KPPRA). `RELAXATION_KGRID` applies to the relaxation added by `ADD_RELAXATION`, `SCF_KGRID` to the self-consistent step, `NSCF_KGRID` to the non-self-consistent step of the notebooks that have one, and `KPATH` to the band structure path. [k-point Convergence](../../dft/addons/kpt-convergence.md) shows how to choose a grid.

## 5. Run the job and read the results

The notebook creates the job from the material, the workflow and the compute configuration, names it after `MY_WORKFLOW_NAME`, the material and `timestamp`, and submits it. It then checks the job status every `POLL_INTERVAL` seconds until the job finishes. The job is listed in the [Jobs Explorer]({{ interface_url }}/jobs/ui/explorer/) as well.

The last section of the notebook reads the properties of the finished job and plots or prints them. The same results are on the job's [Results tab]({{ interface_url }}/jobs/ui/results-tab/).
