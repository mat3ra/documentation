---
tags:
  - notebooks
  - jupyterlite
  - P-0D-NPR

hide:
  - tags
# YAML header
render_macros: true
---

# Create a Nanocluster with a Specific Shape

## 1. Introduction

The `create_cluster_specific_shape.ipynb` notebook creates a nanocluster of a given shape from a bulk material with the [ASE nanoparticle builder](https://wiki.fysik.dtu.dk/ase/ase/cluster/cluster.html){:target='_blank'}.

## 2. Open the notebook

In [JupyterLite](overview.md#2-open-a-notebook), the notebook is `made/create_cluster_specific_shape.ipynb`, entry 1.4.4 "Specific Shape Cluster. Create a cluster by building up a specific shape" of `made/Introduction.ipynb`.

## 3. Set the parameters

The notebook takes the first of the [input materials](overview.md#3-select-the-input-materials).

Cell 1.2 holds the parameters:

```python
from mat3ra.made.tools.build.pristine_structures.zero_dimensional.nanoparticle import NanoparticleShapesEnum

shape = NanoparticleShapesEnum.OCTAHEDRON
parameters = {
    "length": 5,
    "cutoff": 2
}
```

`shape` is one of `NanoparticleShapesEnum`: `ICOSAHEDRON`, `OCTAHEDRON`, `DECAHEDRON`, `SIMPLE_CUBIC`, `FACE_CENTERED_CUBIC`, `BODY_CENTERED_CUBIC`, `HEXAGONAL_CLOSED_PACKED` or `WULFF_CONSTRUCTION`. `parameters` are the arguments of the ASE builder for that shape, listed in [ASE Clusters](https://wiki.fysik.dtu.dk/ase/ase/cluster/cluster.html#ase.cluster.Cluster){:target='_blank'}.

## 4. Run and read the result

Run the notebook with *Run* > *Run All*. The notebook shows the cluster from the top and from the side, names it `<material> <Shape> cluster` and passes it back with `set_materials`, as in [Structure Notebooks](overview.md#5-pass-the-result-back).

## 5. Interactive JupyterLite notebook

The interactive JupyterLite notebook for creating a nanocluster with a specific shape can be accessed below.

{% with origin_url=config.extra.jupyterlite.origin_url %}
{% with notebooks_path_root=config.extra.jupyterlite.notebooks_path_root %}
{% with notebook_name='create_cluster_specific_shape.ipynb' %}
{% include 'jupyterlite_embed.html' %}
{% endwith %}
{% endwith %}
{% endwith %}

## 6. Related

The specific example [Gold Nanoclusters](../../materials/specific/nanocluster-gold.md) uses this notebook.
