# Tutorials

Step-by-step tutorials for materials construction, DFT, ML, and simulation workflows on the Mat3ra platform. Each tutorial can also be located through the sidebar navigation.

!!!tip "Other documentation sites"
    For interface walkthroughs and platform actions, see the [User Interface]({{ interface_url }}/).
    For explanations of underlying concepts and software reference, see [Concepts & Reference]({{ reference_url }}/).
    For infrastructure and compute resources, see [Resources / Infrastructure]({{ resources_url }}/).
    For REST API documentation, see the [Developers]({{ developers_url }}/) site.
    For CLI environment and batch jobs, see the [Command-Line Interface]({{ cli_url }}/) site.
    To get started on the platform, see [Accessing the Platform](tutorials/platform-access.md) and [Restart from Previous Job](tutorials/other/restart-job.md).


## 1. Materials Design

Designing and constructing [material structures]({{ reference_url }}/materials/overview/) for simulations.

### 1.1. Web Interface

| Topic                   | Description                                              | Link |
|:------------------------|:---------------------------------------------------------|:-----|
| Combinatorial sets      | Generate all unique elemental substitutions in a host structure | [Link](tutorials/materials/combinatorial-screening.md) |
| Interpolated sets       | Create intermediate structures between two endpoints     | [Link](tutorials/materials/interpolated-sets.md) |
| Molecule on a surface   | Place a molecular adsorbate on a crystalline slab        | [Link](tutorials/materials/molecule-surface.md) |
| Interface (3D Editor)   | Build a slab interface with quick visual setup           | [Link](tutorials/materials/slabs-interface.md) |

### 1.2. Notebooks

Create materials of different types with notebooks in JupyterLite: supercells, slabs, nanowires, clusters, interfaces and heterostructures, point and surface defects, grain boundaries, passivated and perturbed structures. Start with the [overview](tutorials/notebooks/materials/overview.md): where to find the notebooks and how to pass materials in and out of Materials Designer.

| Domain | Structure | [M-CODE](tutorials/notebooks/materials/overview.md#6-materials-categories) |
|:-------|:----------|:-------|
| Pristine Structures | [3D Supercell](tutorials/notebooks/materials/create-supercell.md) | `P-3D-CRY` |
| Pristine Structures | [2D Slab](tutorials/notebooks/materials/create-slab.md) | `P-2D-SLB` |
| Pristine Structures | [2D Monolayer](tutorials/notebooks/materials/create-monolayer.md) | `P-2D-MNL` |
| Pristine Structures | [1D Nanowire](tutorials/notebooks/materials/create-nanowire.md) | `P-1D-NWR` |
| Pristine Structures | [1D Nanowire, Custom Shape](tutorials/notebooks/materials/create-nanowire-custom-shape.md) | `P-1D-NWR` |
| Pristine Structures | [0D Nanoribbon](tutorials/notebooks/materials/create-nanoribbon.md) | `P-0D-NRB` |
| Pristine Structures | [0D Cluster, Spherical](tutorials/notebooks/materials/create-cluster-sphere.md) | `P-0D-NPR` |
| Pristine Structures | [0D Cluster, Custom Shape](tutorials/notebooks/materials/create-cluster-custom-shape.md) | `P-0D-NPR` |
| Pristine Structures | [0D Cluster, Specific Shape](tutorials/notebooks/materials/create-cluster-specific-shape.md) | `P-0D-NPR` |
| Pristine Structures | [0D Box Cutout](tutorials/notebooks/materials/create-cutout-box.md) | `X-0D-CUT` |
| Pristine Structures | [0D Custom Shape Cutout](tutorials/notebooks/materials/create-cutout-custom-shape.md) | `X-0D-CUT` |
| Compound Pristine Structures | [2D Interface, Minimal Strain (ZSL)](tutorials/materials/jupyterlite-zsl.md) | `C-2D-INT-Z` |
| Compound Pristine Structures | [2D Interface, No Strain Matching](tutorials/notebooks/materials/create-interface-with-no-strain-matching.md) | `C-2D-INT-Z` |
| Compound Pristine Structures | [2D Interface Relaxation (ASE EMT)](tutorials/notebooks/materials/create-interface-with-relaxation-ase-emt.md) | `C-2D-INT-Z` |
| Compound Pristine Structures | [2D Twisted Interface, Commensurate Lattices](tutorials/notebooks/materials/create-twisted-interface-with-commensurate-lattices.md) | `C-2D-INT-C` |
| Compound Pristine Structures | [2D Heterostructure](tutorials/notebooks/materials/create-heterostructure-example.md) | `C-2D-HST` |
| Compound Pristine Structures | [2D Film Position Optimization](tutorials/notebooks/materials/optimize-film-position.md) | `C-2D-INT-Z` |
| Compound Pristine Structures | [0D Twisted Nanoribbon Interface](tutorials/notebooks/materials/create-twisted-interface-with-nanoribbons.md) | `C-0D-INT-R` |
| Defective Structures | [2D Adatom Defect](tutorials/notebooks/materials/create-adatom-defect.md) | `D-2D-ADA` |
| Defective Structures | [2D Terrace Defect](tutorials/notebooks/materials/create-terrace-defect.md) | `D-2D-TER` |
| Defective Structures | [2D Grain Boundary](tutorials/notebooks/materials/create-grain-boundary-crystal.md) | `D-2D-GBL` |
| Defective Structures | [2D Island Defect](tutorials/notebooks/materials/create-island-defect.md) | `D-2D-ISL` |
| Defective Structures | [2D Island Defect, Custom Shape](tutorials/notebooks/materials/create-island-defect-custom.md) | `D-2D-ISL` |
| Defective Structures | [1D Grain Boundary](tutorials/notebooks/materials/create-grain-boundary-film.md) | `D-1D-GBP` |
| Defective Structures | [0D Point Defects](tutorials/notebooks/materials/create-point-defect.md) | `D-0D-SUB` · `D-0D-VAC` · `D-0D-INT` |
| Defective Structures | [0D Point Defect Pair](tutorials/notebooks/materials/create-point-defect-pair.md) | `D-0D-DFP` |
| Passivation | [2D Slab Passivation](tutorials/notebooks/materials/passivate-slab.md) | `X-2D-PAS` |
| Passivation | [1D Edge Passivation](tutorials/notebooks/materials/passivate-edge.md) | `X-1D-PAS` |
| Perturbations | [3D Maxwell-Boltzmann Disorder](tutorials/notebooks/materials/create-maxwell-disorder.md) | `X-3D-PER` |
| Perturbations | [3D Initial/Final Materials](tutorials/notebooks/materials/create-initial-final-materials.md) |  |
| Perturbations | [3D Solid Solution](tutorials/notebooks/materials/create-solid-solution.md) |  |
| Perturbations | [2D Sine Wave Perturbation](tutorials/notebooks/materials/create-perturbation.md) | `X-2D-PER` |
| Perturbations | [2D Custom Perturbation](tutorials/notebooks/materials/create-perturbation-custom.md) | `X-2D-PER` |
| Other | [Import from Standata](tutorials/notebooks/materials/import-materials-from-standata.md) |  |
| Other | [Import from Files](tutorials/materials/import-from-files.md) |  |
| Other | [Import from JARVIS](tutorials/notebooks/materials/import-material-from-jarvis-db-entry.md) |  |
| Other | [Create Materials Set](tutorials/notebooks/materials/utils-create-material-set.md) |  |
| Other | [Custom Transformation](tutorials/notebooks/materials/custom-transformation.md) |  |
| Read More | [Under the Hood](tutorials/notebooks/materials/under-the-hood.md) |  |


### 1.3. Remote Desktop

| Topic                   | Description                                              | Link |
|:------------------------|:---------------------------------------------------------|:-----|
| VESTA via Remote Desktop| Visualize structures in VESTA through a remote desktop session | [Link](tutorials/materials/vesta-remote-desktop.md) |


## 2. Simulations

### 2.1. Web Interface

#### Density Functional Theory

[Density Functional Theory]({{ reference_url }}/models-directory/dft/overview/) property calculations with [Quantum ESPRESSO]({{ reference_url }}/software-directory/modeling/quantum-espresso/overview/) and [VASP]({{ reference_url }}/software-directory/modeling/vasp/overview/).

| Category      | Property                    | Method / Functional   | Software | Link |
|:--------------|:----------------------------|:----------------------|:---------|:-----|
| Electronic    | Band structure              | DFT (standard)        | QE       | [Link](tutorials/dft/electronic/band-structure.md) |
| Electronic    | Band structure              | HSE                   | QE       | [Link](tutorials/dft/electronic/hse-qe-bs.md) |
| Electronic    | Band structure              | HSE                   | VASP     | [Link](tutorials/dft/electronic/hse-vasp-bg.md) |
| Electronic    | Band structure              | GW (Full Freq.)       | QE       | [Link](tutorials/dft/electronic/gw-qe-bs-fullfreq.md) |
| Electronic    | Band structure              | GW (Plasmon Pole)     | QE       | [Link](tutorials/dft/electronic/gw-qe-bs-plasmon.md) |
| Electronic    | Band gap                    | DFT (standard)        | QE       | [Link](tutorials/dft/electronic/band-gap.md) |
| Electronic    | Band gap                    | HSE                   | QE       | [Link](tutorials/dft/electronic/hse-qe-bg.md) |
| Electronic    | Band gap                    | GW                    | VASP     | [Link](tutorials/dft/electronic/gw-vasp-bg.md) |
| Electronic    | Density of states           | DFT                   | QE       | [Link](tutorials/dft/electronic/density-of-states.md) |
| Electronic    | Density mesh                | DFT                   | QE       | [Link](tutorials/dft/electronic/electronic-density-mesh.md) |
| Electronic    | Fermi surface               | DFT                   | QE       | [Link](tutorials/dft/electronic/fermi-surface.md) |
| Electronic    | Valence band offset         | DFT                   | QE       | [Link](tutorials/dft/electronic/valence-band-offset.md) |
| Electronic    | Effective screening medium  | ESM                   | QE       | [Link](tutorials/dft/electronic/esm-qe.md) |
| Electronic    | Hubbard U correction        | DFT+U                 | QE       | [Link](tutorials/dft/electronic/hubbard.md) |
| Electronic    | Magnetic properties         | Spin-polarized        | QE       | [Link](tutorials/dft/electronic/spin-magnetic-qe.md) |
| Electronic    | Spin-orbit coupling         | SOC                   | QE       | [Link](tutorials/dft/electronic/spin-orbit-coupling-qe.md) |
| Optical       | Dielectric constant         | DFT                   | QE       | [Link](tutorials/dft/optical/epsilon-optimal-basis.md) |
| Vibrational   | Zero point energy           | DFPT                  | QE       | [Link](tutorials/dft/vibrational/zero-point-energy.md) |
| Vibrational   | Phonon dispersion / DOS     | DFPT                  | QE       | [Link](tutorials/dft/vibrational/phonon-dispersion-dos.md) |
| Vibrational   | Phonons on a grid           | DFPT                  | QE       | [Link](tutorials/dft/vibrational/phonons-grid.md) |
| Thermodynamic | Surface energy              | DFT                   | QE       | [Link](tutorials/dft/thermodynamic/surface-energy.md) |
| Chemical      | Reaction energy profile     | NEB                   | QE       | [Link](tutorials/dft/chemical/reaction-profile-qe.md) |
| Chemical      | Reaction energy profile     | NEB                   | VASP     | [Link](tutorials/dft/chemical/reaction-profile-vasp.md) |

#### Machine Learning

[Machine Learning]({{ reference_url }}/models-directory/machine-learning/overview/) force fields and predictive models.

| Topic                    | Description                                               | Link |
|:-------------------------|:----------------------------------------------------------|:-----|
| Train a NN potential     | End-to-end workflow: QE CP → DeePMD training → LAMMPS MD  | [Link](tutorials/ml/deepmd-mlff-with-espresso-cp-and-lammps.md) |
| Python MLFF (MatterSim)  | Run MatterSim force field on a GPU node via Python workflow | [Link](tutorials/ml/run-mlff-python-workflows-mattersim.md) |

#### Job and Workflow Options

Convergence, relaxation, restarts, and input files customized with the [template engine]({{ reference_url }}/workflows/templating/overview/).

| Topic                          | Description                                          | Link |
|:-------------------------------|:-----------------------------------------------------|:-----|
| k-point convergence            | Converge the k-point grid before a production run    | [Link](tutorials/dft/addons/kpt-convergence.md) |
| Structural relaxation          | Relax atomic positions and the lattice before computing properties | [Link](tutorials/dft/addons/structural-relaxation.md) |
| Restart from a previous run    | Resume a calculation from the output of a prior job  | [Link](tutorials/other/restart-job.md) |
| Flags by elemental composition | Set boolean flags based on the elements present      | [Link](tutorials/templating/set-flag-by-composition.md) |
| Magnetic moment by specie      | Assign initial magnetic moments per atomic species   | [Link](tutorials/templating/set-magnetic-moment.md) |


### 2.2. Notebooks

Calculate the properties of a material by running jobs from notebooks: total energy and convergence, relaxation, band gap and band structure, phonons, surface, interfacial, formation and defect energies, reaction paths, band offsets and dielectric properties. Start with the [overview](tutorials/notebooks/simulations/overview.md): which material, account, method and compute resources a calculation uses, and how to set them.

| Category | Notebook | DFT tutorial |
|:---------|:---------|:-------------|
| Auxiliary | [K-Point Convergence](tutorials/notebooks/simulations/total-energy-convergence.md) | [Link](tutorials/dft/addons/kpt-convergence.md) |
| Auxiliary | [Parameter Convergence](tutorials/notebooks/simulations/convergence.md) | — |
| Basics | [Total Energy](tutorials/notebooks/simulations/total-energy.md) | — |
| Basics | [Total Energy + Post-Processing](tutorials/notebooks/simulations/total-energy-post-processing.md) | — |
| Relaxation | [Relaxation](tutorials/notebooks/simulations/relaxation.md) | [Link](tutorials/dft/addons/structural-relaxation.md) |
| Relaxation | [Relaxation with MLFF (MACE)](tutorials/notebooks/simulations/relaxation-mlff-mace.md) | — |
| Electronic Structure | [Band Gap](tutorials/notebooks/simulations/band-gap.md) | [Link](tutorials/dft/electronic/band-gap.md) |
| Electronic Structure | [Band Structure](tutorials/notebooks/simulations/band-structure.md) | [Link](tutorials/dft/electronic/band-structure.md) |
| Electronic Structure | [Band Structure (HSE)](tutorials/notebooks/simulations/band-structure-hse.md) | [Link](tutorials/dft/electronic/hse-qe-bs.md) |
| Electronic Structure | [Band Structure (Magnetic)](tutorials/notebooks/simulations/band-structure-magn.md) | [Link](tutorials/dft/electronic/spin-magnetic-qe.md) |
| Vibrational | [Phonon DOS and Dispersion](tutorials/notebooks/simulations/phonon-dos-dispersion.md) | [Link](tutorials/dft/vibrational/phonon-dispersion-dos.md) |
| Vibrational | [Phonon DOS and Dispersion (Magnetic)](tutorials/notebooks/simulations/phonon-dos-dispersion-magn.md) | [Link](tutorials/dft/vibrational/phonon-dispersion-dos.md) |
| Thermodynamics | [Equation of State](tutorials/notebooks/simulations/equation-of-state.md) | — |
| Thermodynamics | [Surface Energy](tutorials/notebooks/simulations/surface-energy.md) | [Link](tutorials/dft/thermodynamic/surface-energy.md) |
| Thermodynamics | [Interfacial Energy](tutorials/notebooks/simulations/interfacial-energy.md) | [Link](tutorials/dft/thermodynamic/interfacial-energy.md) |
| Thermodynamics | [Zero Point Energy](tutorials/notebooks/simulations/zero-point-energy.md) | [Link](tutorials/dft/vibrational/zero-point-energy.md) |
| Thermodynamics | [Defect Formation Energy](tutorials/notebooks/simulations/defect-formation-energy.md) | [Link](tutorials/dft/thermodynamic/defect-formation-energy.md) |
| Thermodynamics | [Defect Formation Energy (Charged)](tutorials/notebooks/simulations/defect-formation-energy-charged.md) | [Link](tutorials/dft/thermodynamic/defect-formation-energy.md) |
| Thermodynamics | [Formation Energy](tutorials/notebooks/simulations/formation-energy.md) | [Link](tutorials/dft/thermodynamic/formation-energy.md) |
| Thermodynamics | [Formation Energies and Convex Hull](tutorials/notebooks/simulations/analyze-convex-hull.md) | — |
| Chemistry | [Nudged Elastic Band](tutorials/notebooks/simulations/neb.md) | [Link](tutorials/dft/chemical/reaction-profile-qe.md) |
| Chemistry | [HOMO-LUMO and Vibrational Frequency](tutorials/notebooks/simulations/homo-lumo-frequency.md) | — |
| Chemistry | [Reaction Path with AFIR (MACE)](tutorials/notebooks/simulations/reaction-path-afir-mace.md) | — |
| Electronics | [Valence Band Offset](tutorials/notebooks/simulations/valence-band-offset.md) | [Link](tutorials/dft/electronic/valence-band-offset.md) |
| Electronics | [Dielectric Tensor](tutorials/notebooks/simulations/dielectric-tensor.md) | [Link](tutorials/dft/optical/epsilon-optimal-basis.md) |
| Electronics | [Schottky Barrier](tutorials/notebooks/simulations/schottky-barrier.md) | — |
| Custom | [Custom Python Calculation](tutorials/other/custom-python-calculation.md) | — |



### 2.3. Command Line

Submitting and managing jobs through the [CLI]({{ cli_url }}/jobs-cli/overview/).

| Topic                       | Description                                          | Link |
|:----------------------------|:-----------------------------------------------------|:-----|
| Create + run a CLI Job      | Submit a job from the command line and monitor output | [Link](tutorials/jobs-cli/job-cli-example.md) |
| QE GPU Job                  | Run Quantum ESPRESSO on GPU-accelerated compute nodes | [Link](tutorials/jobs-cli/qe-gpu.md) |
| Import a CLI Job            | Register a CLI-submitted job in the web interface     | [Link](tutorials/jobs-cli/cli-job-import.md) |


## 3. Reproducing Publications

Step-by-step recipes reproducing published work, one row per structure: the structure each recipe builds, and the properties calculated from that structure. A Properties cell reading Coming Soon means no simulation tutorial exists yet. The [full overview](tutorials/materials/specific/overview.md) page contains figures and additional context for each entry.

| Reference                         | Structure Type            | Material | Properties |
|:----------------------------------|:--------------------------|:---------|:-----------|
| Fujimoto et al. (2011)[^1]        | Substitutional defect     | [Graphene](tutorials/materials/specific/defect-point-substitution-graphene.md) | [Band structure](tutorials/materials/specific/defect-point-substitution-graphene-simulation.md) |
| Miceli et al. (2016)[^2]          | Vacancy-substitution pair | [GaN](tutorials/materials/specific/defect-point-pair-gallium-nitride.md) | [Formation energy](tutorials/materials/specific/defect-point-pair-gallium-nitride-simulation.md) |
| Bertoldo et al. (2022)[^3]        | Vacancy defect            | [h-BN](tutorials/materials/specific/defect-point-vacancy-boron-nitride.md) | [Formation energy](tutorials/materials/specific/defect-point-vacancy-boron-nitride-simulation.md) |
| Togo et al. (2006)[^4]            | Interstitial defect       | [SnO](tutorials/materials/specific/defect-point-interstitial-tin-oxide.md) | [Formation energy and DOS](tutorials/materials/specific/defect-point-interstitial-tin-oxide-simulation.md) |
| Sangiovanni et al. (2018)[^5]     | Island surface defect     | [TiN](tutorials/materials/specific/defect-surface-island-titanium-nitride.md) | Island formation energy (Coming Soon) |
| Sangiovanni et al. (2018)[^5]     | Adatom on an island       | [Ti on a TiN island](tutorials/materials/specific/defect-point-adatom-island-titanium-nitride.md) | [Ti adatom descent energetics](tutorials/materials/specific/defect-point-adatom-island-titanium-nitride-simulation.md) |
| Šljivančanin et al. (2002)[^6]    | Step surface defect       | [Pt(111)](tutorials/materials/specific/defect-surface-step-platinum.md) | [Dissociation barrier](tutorials/materials/specific/defect-surface-step-platinum-simulation.md) |
| Chan et al. (2008)[^7]            | Adatom surface defects    | [Graphene](tutorials/materials/specific/defect-surface-adatom-graphene.md) | [Adsorption energy](tutorials/materials/specific/defect-surface-adatom-graphene-simulation.md) |
| Xian et al. (2019)[^8]            | Twisted bilayer           | [h-BN](tutorials/materials/specific/interface-bilayer-twisted-commensurate-lattices-boron-nitride.md), [h-BN nanoribbons](tutorials/materials/specific/interface-bilayer-twisted-nanoribbons-boron-nitride.md) | [Band structure](tutorials/materials/specific/interface-bilayer-twisted-commensurate-lattices-boron-nitride-simulation.md) |
| Liu et al. (2014)[^9]             | Twisted bilayer           | [MoS2](tutorials/materials/specific/interface-bilayer-twisted-commensurate-lattices-molybdenum-disulfide.md) | [Band structure](tutorials/materials/specific/interface-bilayer-twisted-commensurate-lattices-molybdenum-disulfide-simulation.md) |
| Jung et al. (2015)[^10]           | 2D–2D interface           | [Graphene / h-BN](tutorials/materials/specific/interface-2d-2d-graphene-boron-nitride.md) | [Stacking energy and band gap](tutorials/materials/specific/interface-2d-2d-graphene-boron-nitride-simulation.md) |
| Kang et al. (2008)[^12]           | 2D–3D interface           | [Graphene / SiO2](tutorials/materials/specific/interface-2d-3d-graphene-silicon-dioxide.md) | [Doping and gap at the Dirac point](tutorials/materials/specific/interface-2d-3d-graphene-silicon-dioxide-simulation.md) |
| Shan et al. (2011)[^11]           | 3D–3D interface           | [Cu / SiO2](tutorials/materials/specific/interface-3d-3d-copper-silicon-dioxide.md) | Band structure (Coming Soon) |
| Van de Walle et al. (1986)[^23]   | 3D–3D interface           | [Si / Ge (001)](tutorials/materials/specific/interface-3d-3d-silicon-germanium.md) | [Valence band offset](tutorials/materials/specific/interface-3d-3d-silicon-germanium-simulation.md) |
| Hinuma et al. (2014)[^24]         | 3D–3D interface           | [GaAs / AlAs (110)](tutorials/materials/specific/interface-3d-3d-gallium-arsenide-aluminum-arsenide.md) | [Valence band offset](tutorials/materials/specific/interface-3d-3d-gallium-arsenide-aluminum-arsenide-simulation.md) |
| Dahal et al. (2014)[^13]          | Interface optimization    | [Graphene / Ni(111)](tutorials/materials/specific/optimization-interface-film-xy-position-graphene-nickel.md) | [Registry and work of adhesion](tutorials/materials/specific/optimization-interface-film-xy-position-graphene-nickel-simulation.md) |
| Saidi et al. (2015)[^14]          | Adatom island             | [Pt on MoS2](tutorials/materials/specific/defect-point-adatom-island-molybdenum-disulfide-platinum.md) | [Binding energy](tutorials/materials/specific/defect-point-adatom-island-molybdenum-disulfide-platinum-simulation.md) |
| Aradi et al. (2007)[^15]          | H-passivated nanowire     | [Si](tutorials/materials/specific/passivation-edge-nanowire-silicon.md) | [Band gap and DOS](tutorials/materials/specific/passivation-edge-nanowire-silicon-simulation.md) |
| Hansen et al. (1998)[^16]         | H-passivated surface      | [Si(100)](tutorials/materials/specific/passivation-surface-silicon.md) | Diffusion, reaction and desorption barriers (Coming Soon) |
| Larsen et al. (2011)[^17]         | Nanoclusters              | [Au](tutorials/materials/specific/nanocluster-gold.md) | [Total energy per atom](tutorials/materials/specific/nanocluster-gold-simulation.md), density of states (Coming Soon) |
| Eglitis et al. (2008)[^18]        | Slab                      | [SrTiO3](tutorials/materials/specific/slab-strontium-titanate.md) | [Surface energy](tutorials/materials/specific/slab-strontium-titanate-simulation.md) |
| Muller et al. (1999)[^19]         | High-k metal gate stack   | [Si/SiO2/HfO2/TiN](tutorials/materials/specific/heterostructure-silicon-silicon-dioxide-hafnium-dioxide-titanium-nitride.md) | Band structure, valence band offset (Coming Soon) |
| Thompson-Flagg et al. (2009)[^20] | Ripple perturbation       | [Graphene](tutorials/materials/specific/perturbation-ripples-graphene.md) | Coming Soon |
| Wehling et al. (2008)[^26]        | Sinusoidal ripple         | [Graphene](tutorials/materials/specific/perturbation-sine-ripple-graphene-simulation.md) | [Dirac point shift](tutorials/materials/specific/perturbation-sine-ripple-graphene-simulation.md) |
| Mu et al. (2025)[^25]             | Ferroelectric switching   | [HfO2](tutorials/materials/specific/perturbation-ferroelectric-switching-hafnium-dioxide.md) | [Switching barrier](tutorials/materials/specific/perturbation-ferroelectric-switching-hafnium-dioxide-simulation.md) |
| Frolov et al. (2013)[^21]         | Grain boundary (3D)       | [Cu (FCC)](tutorials/materials/specific/defect-planar-grain-boundary-3d-fcc-metals-copper.md) | Defect energy per atom (Coming Soon) |
| Li et al. (2015)[^22]             | Grain boundary (2D)       | [h-BN](tutorials/materials/specific/defect-planar-grain-boundary-2d-boron-nitride.md) | [Band gap and local density of states](tutorials/materials/specific/defect-planar-grain-boundary-2d-boron-nitride-simulation.md) |

[^1]: Fujimoto et al., Phys. Rev. B 84, 245446 (2011). [DOI](https://doi.org/10.1103/PhysRevB.84.245446){:target='_blank'}
[^2]: Miceli et al., Phys. Rev. B 93, 165207 (2016). [DOI](https://doi.org/10.1103/PhysRevB.93.165207){:target='_blank'}
[^3]: Bertoldo et al., npj Comput. Mater. 8, 72 (2022). [DOI](https://doi.org/10.1038/s41524-022-00730-w){:target='_blank'}
[^4]: Togo et al., Phys. Rev. B 74, 195128 (2006). [DOI](https://doi.org/10.1103/PhysRevB.74.195128){:target='_blank'}
[^5]: Sangiovanni et al., Phys. Rev. B 97, 035406 (2018). [DOI](https://doi.org/10.1103/PhysRevB.97.035406){:target='_blank'}
[^6]: Šljivančanin et al., Surf. Sci. 515, 235 (2002). [DOI](https://doi.org/10.1016/s0039-6028(02)01908-8){:target='_blank'}
[^7]: Chan et al., Phys. Rev. B 77, 235430 (2008). [DOI](https://doi.org/10.1103/PhysRevB.77.235430){:target='_blank'}
[^8]: Xian et al., Nano Lett. 19, 4934 (2019). [DOI](https://doi.org/10.1021/acs.nanolett.9b00986){:target='_blank'}
[^9]: Liu et al., Nat. Commun. 5, 4966 (2014). [DOI](https://doi.org/10.1038/ncomms5966){:target='_blank'}
[^10]: Jung et al., Nat. Commun. 6, 6308 (2015). [DOI](https://doi.org/10.1038/ncomms7308){:target='_blank'}
[^11]: Shan et al., Phys. Rev. B 83, 115327 (2011). [DOI](https://doi.org/10.1103/PhysRevB.83.115327){:target='_blank'}
[^12]: Kang et al., Phys. Rev. B 78, 115404 (2008). [DOI](https://doi.org/10.1103/PhysRevB.78.115404){:target='_blank'}
[^13]: Dahal et al., Nanoscale 6, 2548 (2014). [DOI](https://doi.org/10.1039/c3nr05279f){:target='_blank'}
[^14]: Saidi et al., Cryst. Growth Des. 15, 642 (2015). [DOI](https://doi.org/10.1021/cg5013395){:target='_blank'}
[^15]: Aradi et al., Phys. Rev. B 76, 035305 (2007). [DOI](https://doi.org/10.1103/PhysRevB.76.035305){:target='_blank'}
[^16]: Hansen et al., Phys. Rev. B 57, 13295 (1998). [DOI](https://doi.org/10.1103/PhysRevB.57.13295){:target='_blank'}
[^17]: Larsen et al., Phys. Rev. B 84, 245429 (2011). [DOI](https://doi.org/10.1103/PhysRevB.84.245429){:target='_blank'}
[^18]: Eglitis et al., Phys. Rev. B 77, 195408 (2008). [DOI](https://doi.org/10.1103/PhysRevB.77.195408){:target='_blank'}
[^19]: Muller et al., Nature 399, 758 (1999). [Reference](https://docs.quantumatk.com/tutorials/hkmg_builder/hkmg_builder.html){:target='_blank'}
[^20]: Thompson-Flagg et al., EPL 85, 46002 (2009). [DOI](https://doi.org/10.1209/0295-5075/85/46002){:target='_blank'}
[^21]: Frolov et al., Nat. Commun. 4, 1899 (2013). [DOI](https://doi.org/10.1038/ncomms2919){:target='_blank'}
[^22]: Li et al., Nano Lett. 15, 5804 (2015). [DOI](https://doi.org/10.1021/acs.nanolett.5b01852){:target='_blank'}
[^23]: Van de Walle et al., Phys. Rev. B 34, 5621 (1986). [DOI](https://doi.org/10.1103/PhysRevB.34.5621){:target='_blank'}
[^24]: Hinuma et al., Phys. Rev. B 90, 155405 (2014). [DOI](https://doi.org/10.1103/PhysRevB.90.155405){:target='_blank'}
[^25]: Mu et al., npj Comput. Mater. 11, 126 (2025). [DOI](https://doi.org/10.1038/s41524-025-01633-2){:target='_blank'}
[^26]: Wehling et al., EPL 84, 17003 (2008). [DOI](https://doi.org/10.1209/0295-5075/84/17003){:target='_blank'}


## 4. Platform Access and Environments

Platform access, notebook environments, and software management.

| Topic              | Description                                              | Link |
|:-------------------|:---------------------------------------------------------|:-----|
| Accessing the platform | Set up an account and access the Mat3ra platform     | [Link](tutorials/platform-access.md) |
| Jupyter Notebook   | Launch and use a Jupyter notebook on the platform        | [Link](tutorials/other/jupyter.md) |
| TensorFlow (GPU)   | Run TensorFlow workloads on GPU-enabled compute nodes    | [Link](tutorials/general-functionality/tensorflow-gpu.md) |
| Add new software   | Install custom packages via the CLI environment          | [Link]({{ cli_url }}/cli/actions/add-software/) |
| Contribute new applications | Contribute new applications to the Mat3ra platform | [Link](tutorials/contribute-new-application.md) |


## 4. Experimental Data

Uploading measurements to the AlphaFilm deployment, and adding instruments and types of results.

| Topic                              | Description                                                  | Link |
|:-----------------------------------|:-------------------------------------------------------------|:-----|
| Upload experimental data           | Parse an instrument's run and upload it to AlphaFilm         | [Link](tutorials/experiments/upload-experimental-data.md) |
| Contribute experimental data types | Add an instrument or a type of result: schema, data, parser  | [Link](tutorials/experiments/contribute-experimental-data-type.md) |


<!--
TODOs:
- add mention of "experiments" from api-examples
-->
