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

### 1.1. General

| Topic                   | Description                                              | Link |
|:------------------------|:---------------------------------------------------------|:-----|
| Combinatorial sets      | Generate all unique elemental substitutions in a host structure | [Link](tutorials/materials/combinatorial-screening.md) |
| Interpolated sets       | Create intermediate structures between two endpoints     | [Link](tutorials/materials/interpolated-sets.md) |
| Molecule on a surface   | Place a molecular adsorbate on a crystalline slab        | [Link](tutorials/materials/molecule-surface.md) |
| Interface (3D Editor)   | Build a slab interface with quick visual setup           | [Link](tutorials/materials/slabs-interface.md) |
| VESTA via Remote Desktop| Visualize structures in VESTA through a remote desktop session | [Link](tutorials/materials/vesta-remote-desktop.md) |

### 1.2. Structure Notebooks

One page per notebook of [`other/materials_designer`](https://github.com/mat3ra/api-examples/tree/main/other/materials_designer){:target='_blank'}, ordered by M-CODE as in its `Introduction.ipynb`. The [overview](tutorials/notebooks/materials/overview.md) describes the steps all of them share.

| Domain                       | Dimensionality | Structure                  | M-CODE       |
|:-----------------------------|:---------------|:---------------------------|:-------------|
| Pristine structures | 3D | [Supercell](tutorials/notebooks/materials/create-supercell.md) | `P-3D-CRY` |
| Pristine structures | 2D | [Slab](tutorials/notebooks/materials/create-slab.md) | `P-2D-SLB` |
| Pristine structures | 2D | [Monolayer](tutorials/notebooks/materials/create-monolayer.md) | `P-2D-MNL` |
| Pristine structures | 1D | [Nanowire](tutorials/notebooks/materials/create-nanowire.md) | `P-1D-NWR` |
| Pristine structures | 1D | [Nanowire with custom cross-section](tutorials/notebooks/materials/create-nanowire-custom-shape.md) | `P-1D-NWR` |
| Pristine structures | 0D | [Nanoribbon](tutorials/notebooks/materials/create-nanoribbon.md) | `P-0D-NRB` |
| Pristine structures | 0D | [Spherical cluster](tutorials/notebooks/materials/create-cluster-sphere.md) | `P-0D-NPR` |
| Pristine structures | 0D | [Custom shape cluster](tutorials/notebooks/materials/create-cluster-custom-shape.md) | `P-0D-NPR` |
| Pristine structures | 0D | [Specific shape cluster](tutorials/notebooks/materials/create-cluster-specific-shape.md) | `P-0D-NPR` |
| Pristine structures | 0D | [Box cutout](tutorials/notebooks/materials/create-cutout-box.md) | `X-0D-CUT` |
| Pristine structures | 0D | [Custom shape cutout](tutorials/notebooks/materials/create-cutout-custom-shape.md) | `X-0D-CUT` |
| Compound pristine structures | 2D | [Interface with minimal strain (ZSL)](tutorials/materials/jupyterlite-zsl.md) | `C-2D-INT-Z` |
| Compound pristine structures | 2D | [Interface without strain matching](tutorials/notebooks/materials/create-interface-with-no-strain-matching.md) | `C-2D-INT-Z` |
| Compound pristine structures | 2D | [Interface relaxation with ASE EMT](tutorials/notebooks/materials/create-interface-with-relaxation-ase-emt.md) | `C-2D-INT-Z` |
| Compound pristine structures | 2D | [Twisted interface with commensurate lattices](tutorials/notebooks/materials/create-twisted-interface-with-commensurate-lattices.md) | `C-2D-INT-C` |
| Compound pristine structures | 2D | [Heterostructure with multiple layers](tutorials/notebooks/materials/create-heterostructure-example.md) | `C-2D-HST` |
| Compound pristine structures | 2D | [Film position on an interface](tutorials/notebooks/materials/optimize-film-position.md) | `C-2D-INT-Z` |
| Compound pristine structures | 0D | [Twisted nanoribbon interface](tutorials/notebooks/materials/create-twisted-interface-with-nanoribbons.md) | `C-0D-INT-R` |
| Defective structures | 2D | [Adatom defect on a slab](tutorials/notebooks/materials/create-adatom-defect.md) | `D-2D-ADA` |
| Defective structures | 2D | [Terrace defect on a slab](tutorials/notebooks/materials/create-terrace-defect.md) | `D-2D-TER` |
| Defective structures | 2D | [Planar grain boundary](tutorials/notebooks/materials/create-grain-boundary-crystal.md) | `D-2D-GBL` |
| Defective structures | 2D | [Island defect on a slab](tutorials/notebooks/materials/create-island-defect.md) | `D-2D-ISL` |
| Defective structures | 2D | [Custom shape island defect](tutorials/notebooks/materials/create-island-defect-custom.md) | `D-2D-ISL` |
| Defective structures | 1D | [Linear grain boundary](tutorials/notebooks/materials/create-grain-boundary-film.md) | `D-1D-GBP` |
| Defective structures | 0D | [Point defects](tutorials/notebooks/materials/create-point-defect.md) | `D-0D-SUB` · `D-0D-VAC` · `D-0D-INT` |
| Defective structures | 0D | [Point defect pair](tutorials/notebooks/materials/create-point-defect-pair.md) | `D-0D-DFP` |
| Passivation | 2D | [Slab passivation](tutorials/notebooks/materials/passivate-slab.md) | `X-2D-PAS` |
| Passivation | 1D | [Edge passivation](tutorials/notebooks/materials/passivate-edge.md) | `X-1D-PAS` |
| Perturbations | 3D | [Maxwell-Boltzmann thermal disorder](tutorials/notebooks/materials/create-maxwell-disorder.md) | `X-3D-PER` |
| Perturbations | 3D | [Initial/final materials](tutorials/notebooks/materials/create-initial-final-materials.md) |  |
| Perturbations | 3D | [Solid solution](tutorials/notebooks/materials/create-solid-solution.md) |  |
| Perturbations | 2D | [Sine wave perturbation](tutorials/notebooks/materials/create-perturbation.md) | `X-2D-PER` |
| Perturbations | 2D | [Custom perturbation](tutorials/notebooks/materials/create-perturbation-custom.md) | `X-2D-PER` |
| Other |  | [Import from Standata](tutorials/notebooks/materials/import-materials-from-standata.md) |  |
| Other |  | [Import from files](tutorials/materials/import-from-files.md) |  |
| Other |  | [Import from JARVIS](tutorials/notebooks/materials/import-material-from-jarvis-db-entry.md) |  |
| Other |  | [Create material set](tutorials/notebooks/materials/utils-create-material-set.md) |  |
| Other |  | [Custom transformation](tutorials/notebooks/materials/custom-transformation.md) |  |
| Read more |  | [Under the hood](tutorials/notebooks/materials/under-the-hood.md) |  |

### 1.3. Reproducing Publications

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



## 2. Simulations

### 2.1. Density Functional Theory

[Density Functional Theory]({{ reference_url }}/models-directory/density-functional-theory/overview/) property calculations with [Quantum ESPRESSO]({{ reference_url }}/software-directory/modeling/quantum-espresso/overview/) and [VASP]({{ reference_url }}/software-directory/modeling/vasp/overview/).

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
| Workflow      | k-point convergence         | —                     | QE       | [Link](tutorials/dft/addons/kpt-convergence.md) |
| Workflow      | Structural relaxation       | —                     | QE       | [Link](tutorials/dft/addons/structural-relaxation.md) |



### 2.2. Simulation Notebooks

One page per notebook of [`other/materials_designer/workflows`](https://github.com/mat3ra/api-examples/tree/main/other/materials_designer/workflows){:target='_blank'}, ordered as in its `Introduction.ipynb`. The [overview](tutorials/notebooks/simulations/overview.md) describes the steps and parameters all of them share.

| Category             | Property                             | Notebook | DFT tutorial |
|:---------------------|:-------------------------------------|:---------|:-------------|
| Auxiliary            | k-grid convergence                   | [Link](tutorials/notebooks/simulations/total-energy-convergence.md) | [Link](tutorials/dft/addons/kpt-convergence.md) |
| Auxiliary            | Parameter convergence                | [Link](tutorials/notebooks/simulations/convergence.md) | — |
| Basics               | Total energy                         | [Link](tutorials/notebooks/simulations/total-energy.md) | — |
| Basics               | Total energy + post-processing       | [Link](tutorials/notebooks/simulations/total-energy-post-processing.md) | — |
| Relaxation           | Relaxation                           | [Link](tutorials/notebooks/simulations/relaxation.md) | [Link](tutorials/dft/addons/structural-relaxation.md) |
| Relaxation           | Relaxation with MLFF (MACE)          | [Link](tutorials/notebooks/simulations/relaxation-mlff-mace.md) | — |
| Electronic Structure | Band gap                             | [Link](tutorials/notebooks/simulations/band-gap.md) | [Link](tutorials/dft/electronic/band-gap.md) |
| Electronic Structure | Band structure / DOS                 | [Link](tutorials/notebooks/simulations/band-structure.md) | [Link](tutorials/dft/electronic/band-structure.md) |
| Electronic Structure | Band structure (HSE)                 | [Link](tutorials/notebooks/simulations/band-structure-hse.md) | [Link](tutorials/dft/electronic/hse-qe-bs.md) |
| Electronic Structure | Band structure (magnetic)            | [Link](tutorials/notebooks/simulations/band-structure-magn.md) | [Link](tutorials/dft/electronic/spin-magnetic-qe.md) |
| Vibrational          | Phonon dispersion / DOS              | [Link](tutorials/notebooks/simulations/phonon-dos-dispersion.md) | [Link](tutorials/dft/vibrational/phonon-dispersion-dos.md) |
| Vibrational          | Phonon dispersion / DOS (magnetic)   | [Link](tutorials/notebooks/simulations/phonon-dos-dispersion-magn.md) | [Link](tutorials/dft/vibrational/phonon-dispersion-dos.md) |
| Thermodynamics       | Equation of state                    | [Link](tutorials/notebooks/simulations/equation-of-state.md) | — |
| Thermodynamics       | Surface energy                       | [Link](tutorials/notebooks/simulations/surface-energy.md) | [Link](tutorials/dft/thermodynamic/surface-energy.md) |
| Thermodynamics       | Interfacial energy                   | [Link](tutorials/notebooks/simulations/interfacial-energy.md) | [Link](tutorials/dft/thermodynamic/interfacial-energy.md) |
| Thermodynamics       | Zero point energy                    | [Link](tutorials/notebooks/simulations/zero-point-energy.md) | [Link](tutorials/dft/vibrational/zero-point-energy.md) |
| Thermodynamics       | Defect formation energy              | [Link](tutorials/notebooks/simulations/defect-formation-energy.md) | [Link](tutorials/dft/thermodynamic/defect-formation-energy.md) |
| Thermodynamics       | Defect formation energy (charged)    | [Link](tutorials/notebooks/simulations/defect-formation-energy-charged.md) | [Link](tutorials/dft/thermodynamic/defect-formation-energy.md) |
| Thermodynamics       | Formation energy                     | [Link](tutorials/notebooks/simulations/formation-energy.md) | [Link](tutorials/dft/thermodynamic/formation-energy.md) |
| Thermodynamics       | Convex hull                          | [Link](tutorials/notebooks/simulations/analyze-convex-hull.md) | — |
| Chemistry            | Reaction energy profile (NEB)        | [Link](tutorials/notebooks/simulations/neb.md) | [Link](tutorials/dft/chemical/reaction-profile-qe.md) |
| Chemistry            | HOMO-LUMO gap, vibrational frequency | [Link](tutorials/notebooks/simulations/homo-lumo-frequency.md) | — |
| Chemistry            | Reaction path (AFIR, MACE)           | [Link](tutorials/notebooks/simulations/reaction-path-afir-mace.md) | — |
| Electronics          | Valence band offset                  | [Link](tutorials/notebooks/simulations/valence-band-offset.md) | [Link](tutorials/dft/electronic/valence-band-offset.md) |
| Electronics          | Dielectric tensor                    | [Link](tutorials/notebooks/simulations/dielectric-tensor.md) | [Link](tutorials/dft/optical/epsilon-optimal-basis.md) |
| Electronics          | Schottky barrier                     | [Link](tutorials/notebooks/simulations/schottky-barrier.md) | — |
| Custom               | Custom Python / shell calculation    | [Link](tutorials/other/custom-python-calculation.md) | — |



### 2.3. Machine Learning

[Machine Learning]({{ reference_url }}/models-directory/machine-learning/overview/) force fields and predictive models.

| Topic                    | Description                                               | Link |
|:-------------------------|:----------------------------------------------------------|:-----|
| Train a NN potential     | End-to-end workflow: QE CP → DeePMD training → LAMMPS MD  | [Link](tutorials/ml/deepmd-mlff-with-espresso-cp-and-lammps.md) |
| Python MLFF (MatterSim)  | Run MatterSim force field on a GPU node via Python workflow | [Link](tutorials/ml/run-mlff-python-workflows-mattersim.md) |


## 3. Other

### 3.1. Command-Line Jobs

Submitting and managing jobs through the [CLI]({{ cli_url }}/jobs-cli/overview/).

| Topic                       | Description                                          | Link |
|:----------------------------|:-----------------------------------------------------|:-----|
| Create + run a CLI Job      | Submit a job from the command line and monitor output | [Link](tutorials/jobs-cli/job-cli-example.md) |
| Import a CLI Job            | Register a CLI-submitted job in the web interface     | [Link](tutorials/jobs-cli/cli-job-import.md) |
| QE GPU Job                  | Run Quantum ESPRESSO on GPU-accelerated compute nodes | [Link](tutorials/jobs-cli/qe-gpu.md) |

### 3.2. Templating

Customizing simulation input files with the [template engine]({{ reference_url }}/workflows/templating/overview/).

| Topic                          | Description                                          | Link |
|:-------------------------------|:-----------------------------------------------------|:-----|
| Flags by elemental composition | Set boolean flags based on the elements present      | [Link](tutorials/templating/set-flag-by-composition.md) |
| Magnetic moment by specie      | Assign initial magnetic moments per atomic species   | [Link](tutorials/templating/set-magnetic-moment.md) |

### 3.3. Tools and Environments

Platform access, notebook environments, and software management.

| Topic              | Description                                              | Link |
|:-------------------|:---------------------------------------------------------|:-----|
| Accessing the platform | Set up an account and access the Mat3ra platform     | [Link](tutorials/platform-access.md) |
| Jupyter Notebook   | Launch and use a Jupyter notebook on the platform        | [Link](tutorials/other/jupyter.md) |
| Restart from previous job | Resume a calculation from the output of a prior job | [Link](tutorials/other/restart-job.md) |
| TensorFlow (GPU)   | Run TensorFlow workloads on GPU-enabled compute nodes    | [Link](tutorials/general-functionality/tensorflow-gpu.md) |
| Add new software   | Install custom packages via the CLI environment          | [Link]({{ cli_url }}/cli/actions/add-software/) |
| Contribute new applications | Contribute new applications to the Mat3ra platform | [Link](tutorials/contribute-new-application.md) |


<!--
TODOs:
- add mention of "experiments" from api-examples
-->
