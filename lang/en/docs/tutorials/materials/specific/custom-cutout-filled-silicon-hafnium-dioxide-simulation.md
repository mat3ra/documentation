---
tags:
  - cutout
  - silicon
  - Si
  - hafnium dioxide
  - HfO2
  - machine-learned force field
  - MACE
  - X-0D-CUT

hide:
  - tags
# YAML header
render_macros: true
---

# Relax a Silicon Slab with an HfO₂-filled Cutout (MACE and DFT)

## 1. Introduction

This tutorial relaxes a Si(001) slab with an HfO₂-filled cutout at fixed cell, with the bottom silicon plane held fixed. The relaxation uses the [MACE-MP-0](https://github.com/ACEsuit/mace){:target='_blank'} machine-learned force field with the D3 dispersion correction in the notebook's own kernel. With `RUN_DFT = True`, a Density Functional Theory (DFT) relaxation on the Mat3ra platform, started from the MACE-relaxed structure, gives the total energy and the residual force printed beside MACE's.

This tutorial builds upon the [Si(001) Slab with an HfO₂-filled Cutout](custom-cutout-filled-silicon-hafnium-dioxide.md) tutorial, where the structure is created. The figure below shows the 211-atom build of that tutorial before and after the MACE relaxation, in plan view and in a side slice through the cavity, Si in grey, Hf in green and O in red:

<img data-gifffer="/images/tutorials/materials/specific/custom-cutout-filled-silicon-hafnium-dioxide/1-before-and-after-mace-211.gif" alt="as built → MACE-relaxed (211 atoms)" />


## 2. Prerequisites

The notebook loads the material `Si(001) with HfO2-filled cutout` from the `uploads` folder by its exact name and raises a `KeyError` when it is missing. The material is created and saved by `custom_cutout_filled_silicon_hafnium_dioxide.ipynb`, the notebook of the [Si(001) Slab with an HfO₂-filled Cutout](custom-cutout-filled-silicon-hafnium-dioxide.md) tutorial, which should be run first, natively and in the same folder, so that it writes the material to `uploads`.

The MACE relaxation of Section 4 runs in the notebook's own kernel. The DFT relaxation of Section 5 is a job on the Mat3ra platform and needs an account on it.


## 3. Workflow overview

The notebook relaxes the structure with MACE and, with `RUN_DFT = True`, with DFT, and prints the total energy and the largest force of each. The steps are:

1. **Set up the environment and parameters**: install packages (JupyterLite only), material name, force field, relaxation, DFT and compute parameters
2. **Load the material**: by name from the `uploads` folder
3. **Build the MACE calculator**: from the settings in cell 1.3
4. **Relax the structure with MACE**: with the bottom slab plane held fixed
5. **Run DFT on the platform**: a fixed-cell relaxation of the MACE-relaxed structure, with the same plane fixed


## 4. Calculation parameters

### 4.1. Computational requirements

Cell 1.3 of the notebook states what the default structure needs:

!!!warning "Computational requirements"
    The default structure has 802 atoms and 3592 electrons. Its DFT relaxation needs one OFplus node (about 620 GB of memory) and takes more than a day per ionic step. The DFT and compute settings below are sized for a smaller build of about 200 atoms: set `SLAB_XY_SUPERCELL_MATRIX = [[3, 0], [0, 3]]`, `SLAB_THICKNESS = 3` and `PIECE_SIZE = 5.2` (a Hf₄O₈ piece, 211 atoms) in the structure notebook.

### 4.2. Force field and relaxation

Cell 1.3 also sets the force field and the relaxation:

```python
RUN_DFT = False  # True adds a DFT relaxation on the platform; see the computational requirements above
ORGANIZATION_NAME = None
FOLDER = "./uploads"

MACE_MODEL_FAMILY = "MACE-MP-0"
MACE_MODEL = "large"
MACE_DISPERSION = True
MACE_DEFAULT_DTYPE = "float64"
MACE_DEVICE = "cpu"

FMAX = 0.05  # eV/Å
MAX_STEPS = 1000
FROZEN_SLAB_PLANES = 1  # bottom slab planes held fixed in the MACE and DFT relaxations
```

The MACE relaxation uses the [Broyden–Fletcher–Goldfarb–Shanno (BFGS) optimizer](https://wiki.fysik.dtu.dk/ase/ase/optimize.html){:target='_blank'} of the Atomic Simulation Environment (ASE) and stops when the largest force falls below `FMAX`. `FROZEN_SLAB_PLANES` holds the atoms of that many bottom slab planes at their positions, in the MACE relaxation and in the DFT one; every other atom is free. The notebook carries the fixed atoms into the DFT job as the material's atomic constraints, so both methods relax the same atoms. `RUN_DFT` ships as `False`, so *Run All Cells* submits nothing.

### 4.3. DFT model parameters

Cell 1.4 sets the model of the DFT job:

```python
APPLICATION_NAME = "espresso"
RELAXATION_SEARCH_TERM = "fixed_cell_relaxation.json"
RELAX_UNIT = "pw_relax"
FUNCTIONAL = "pbe"
PSEUDOPOTENTIAL_TYPE = "us"  # GBRV ultrasoft
ECUTWFC = 40  # Ry
ECUTRHO = 200  # Ry
DFT_KGRID = [1, 1, 1]
MAXIMUM_IONIC_STEPS = 2  # per job, so that it ends within TIME_LIMIT
DAVIDSON_SUBSPACE_DIMENSION = 2  # half the default 4: less memory per process
DFT_CONTROL_SETTINGS = {"nstep": MAXIMUM_IONIC_STEPS}
# GBRV Hf's atomic density holds 8 of its 12 valence electrons and pw.x rescales the starting density of the whole
# cell uniformly, which moves charge between the silicon and the HfO2; starting_charge = 12 - 12**2 / 8 restores it
STARTING_CHARGE_BY_ELEMENT = {"Hf": -6}
# conv_thr 1e-4 Ry ≈ 1.4 meV on the total energy; local-TF mixing for a slab with vacuum
DFT_ELECTRONS_SETTINGS = {"conv_thr": 1e-4, "mixing_mode": "local-TF", "mixing_beta": 0.2,
                          "diago_david_ndim": DAVIDSON_SUBSPACE_DIMENSION}
```

Quantum ESPRESSO runs a fixed-cell relaxation with the PBE functional and the GBRV ultrasoft pseudopotentials the platform publishes, at 40 and 200 Ry, on the Γ point alone. `MAXIMUM_IONIC_STEPS` bounds the ionic steps of the job so that it ends inside its time limit. `STARTING_CHARGE_BY_ELEMENT` sets `starting_charge` of each Hf species to the −6 that the comment above derives. `DAVIDSON_SUBSPACE_DIMENSION` halves the Davidson subspace to lower the memory each process needs.

### 4.4. Compute resources

Cell 1.5 sets where the job runs:

```python
from mat3ra.ide.compute import QueueName

CLUSTER_NAME = "001"
QUEUE_NAME = QueueName.OF
PPN = 60  # OF's maxPPN: the job is billed for the whole node
TIME_LIMIT = "04:00:00"
POLL_INTERVAL = 600  # seconds
```

`CLUSTER_NAME` selects the cluster whose hostname contains it. `PPN` is the maximum of the OF queue, so the job uses the whole node it is billed for. `TIME_LIMIT` bounds the job, and `POLL_INTERVAL` is how often Section 5.9 of the notebook asks the platform whether the job has finished.

### 4.5. Native run

The notebook runs natively, with `pip install ".[all]" mace-torch torch-dftd`. The default structure exceeds the browser's memory, so the relaxation does not run in JupyterLite.


## 5. Step-by-step instructions

### 5.1. Open the notebook

Navigate to the API examples repository and open the simulation notebook:

```
other/materials_designer/specific_examples/custom_cutout_filled_silicon_hafnium_dioxide_SIMULATION.ipynb
```

### 5.2. Set the material name

Cell 1.2 names the material the notebook loads:

```python
# Name saved by custom_cutout_filled_silicon_hafnium_dioxide.ipynb
MATERIAL_NAME = "Si(001) with HfO2-filled cutout"
```

### 5.3. Run the MACE relaxation

Execute all cells by selecting *Run* > *Run All Cells*. Sections 2 to 4 need no platform account. The notebook:

1. Loads the material and prints its atom count
2. Builds the MACE calculator
3. Holds the bottom slab plane fixed and relaxes the structure
4. Prints `E(MACE)` and `max force (MACE)`

### 5.4. Run the DFT relaxation

Set `RUN_DFT = True` in cell 1.3, on the smaller build of Section 4.1. Section 5 of the notebook [authenticates with the platform]({{ interface_url }}/jupyterlite/authentication.md), initializes the API client, and selects the account and the default project. It then:

1. Saves the MACE-relaxed structure to the platform, with the fixed bottom plane as its atomic constraints
2. Builds the DFT model from cell 1.4
3. Creates the compute configuration from cell 1.5
4. Creates the job and submits it, reusing a submitted, queued, active or finished job of the same workflow on the same structure
5. Waits for the job, polling every `POLL_INTERVAL` seconds
6. Reads the total energy and the forces of the job

### 5.5. Monitor progress

The MACE relaxation prints one line per BFGS step: the step, the time, the energy, and the largest force. The DFT job prints its identifier and its status when it is created, and the notebook then polls it until it finishes.

### 5.6. Read the results

The notebook prints `E(MACE)` and `max force (MACE)` after the relaxation. With `RUN_DFT = True`, it prints `E(DFT)` and `max force (DFT)`, the largest force on the atoms that are not held fixed, at the end.


## 6. Expected results

The table below holds the values the notebook printed. The MACE column of the default structure is a native run on the 802 atoms. The 211-atom column is the smaller build of Section 4.1: its MACE relaxation ran natively and its DFT relaxation ran on the platform for two ionic steps, started from the MACE geometry.

| Quantity | MACE, 802 atoms | MACE, 211 atoms | DFT, 211 atoms |
| --- | --- | --- | --- |
| E, eV | −4821.296 | −1197.946 | −38089.231 |
| max force, eV/Å | 0.048 | 0.048 | 0.777 |
| BFGS steps | 242 | 207 | — |

The MACE relaxation stops below `FMAX = 0.05` eV/Å. The DFT job stops after the two ionic steps of `MAXIMUM_IONIC_STEPS`, so its largest force is above `FMAX`. The two energies are on different scales and are not compared.

The figure below shows the default 802-atom structure before and after the MACE relaxation:

<img data-gifffer="/images/tutorials/materials/specific/custom-cutout-filled-silicon-hafnium-dioxide/1-before-and-after-mace-802.gif" alt="as built → MACE-relaxed (802 atoms)" />


## 7. Customization options

### 7.1. Change the force field model

`MACE_MODEL_FAMILY`, `MACE_MODEL`, and `MACE_DEFAULT_DTYPE` in cell 1.3 select the model. Setting `MACE_DISPERSION = False` gives MACE without D3.

### 7.2. Change the relaxation threshold

`FMAX` in cell 1.3 is the force threshold in eV/Å, and `MAX_STEPS` caps the number of BFGS steps.

### 7.3. Hold more planes fixed

`FROZEN_SLAB_PLANES` in cell 1.3 is the number of bottom slab planes held fixed, in the MACE relaxation and in the DFT one.

### 7.4. Change the DFT settings

The cutoffs, the k-point grid, the number of ionic steps and the SCF settings are in cell 1.4, and the compute settings are in cell 1.5.


## 8. Troubleshooting

### 8.1. Material not found

Section 2 of the notebook raises a `KeyError` naming the material when `MATERIAL_NAME` is missing from the `uploads` folder. Re-run `custom_cutout_filled_silicon_hafnium_dioxide.ipynb`, the notebook of the [structure tutorial](custom-cutout-filled-silicon-hafnium-dioxide.md), in the same environment; it saves the material under the name in cell 1.2.

### 8.2. MACE is not installed

In JupyterLite, cell 1.1 installs MACE; it has to run before any other cell. Natively it installs nothing and prints ``To install packages, run `pip install ".[all]"` in the terminal``; that extra does not include MACE. The native install is `pip install ".[all]" mace-torch torch-dftd`, followed by a kernel restart.

### 8.3. The run is without dispersion

When Section 3 of the notebook prints `torch-dftd is not available here: MACE runs WITHOUT the D3 dispersion correction.`, every energy is MACE alone and differs from Section 6. The values of Section 6 need a kernel with `torch-dftd` installed.


## 9. Interactive JupyterLite notebook

The following JupyterLite notebook relaxes the Si(001) slab with an HfO₂-filled cutout with MACE and, with `RUN_DFT = True`, with DFT. The default structure exceeds the browser's memory (Section 4.5).

{% with origin_url=config.extra.jupyterlite.origin_url_lab %}
{% with notebooks_path_root=config.extra.jupyterlite.notebooks_path_root %}
{% with notebook_name='specific_examples/custom_cutout_filled_silicon_hafnium_dioxide_SIMULATION.ipynb' %}
{% include 'jupyterlite_embed.html' %}
{% endwith %}
{% endwith %}
{% endwith %}


## 10. References

[1] MACE-MP-0 foundation models: [https://github.com/ACEsuit/mace](https://github.com/ACEsuit/mace){:target='_blank'}
