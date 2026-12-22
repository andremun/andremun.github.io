---
title: "Instance Space Analysis Software: InstanceSpace and pyInstanceSpace"
excerpt: "Open-source MATLAB and Python toolkits for Instance Space Analysis, with full documentation."
collection: portfolio
permalink: /software/
date: 2020-01-01
order: 1
---

**Instance Space Analysis (ISA)** relates the structural features of problem instances to the performance of a group of algorithms. It projects the instances into a 2D or 3D space, and identifies each algorithm's *footprint*: the region where good performance is expected. I maintain two open-source implementations, which also underpin my work on [MATILDA](/portfolio/matilda).

| | InstanceSpace | pyInstanceSpace |
|---|---|---|
| **Language** | MATLAB (R2025a or later) | Python 3.12 |
| **Documentation** | [andremun.github.io/InstanceSpace](https://andremun.github.io/InstanceSpace/) | [andremun.github.io/pyInstanceSpace](https://andremun.github.io/pyInstanceSpace/) |
| **Source code** | [GitHub](https://github.com/andremun/InstanceSpace) | [GitHub](https://github.com/andremun/pyInstanceSpace) |
| **Install** | [MATLAB File Exchange](https://au.mathworks.com/matlabcentral/fileexchange/75170-instancespace) | [PyPI](https://pypi.org/project/instancespace/): `pip install instancespace` |
| **Archive** | [10.5281/zenodo.4484107](https://doi.org/10.5281/zenodo.4484107) | [10.5281/zenodo.15562567](https://doi.org/10.5281/zenodo.15562567) |

## InstanceSpace (MATLAB)

The original toolkit, and the computational engine behind the MATILDA web tools. It runs the complete analysis as an automated pipeline: data preparation, feature selection, projection, boundary estimation, algorithm selection, and footprint construction. A serial subset of the workflow also runs on GNU Octave.

[Read the InstanceSpace documentation](https://andremun.github.io/InstanceSpace/)

## pyInstanceSpace (Python)

A separate implementation of the same methodology, including its 3D extension. It needs neither MATLAB nor its toolboxes. The package is published on PyPI as `instancespace`.

[Read the pyInstanceSpace documentation](https://andremun.github.io/pyInstanceSpace/)

## How to cite

- **Methodology:** K. Smith-Miles and **M.A. Muñoz** (2023) [*Instance Space Analysis for Algorithm Testing: Methodology and Software Tools*](https://doi.org/10.1145/3572895). *ACM Computing Surveys*, 55(12:255)1–31
- **3D extension:** C. Simpson, **M.A. Muñoz**, S. Kandanaarachchi and R.J.G.B. Campello (2025) [*ISA3 – A 3-Dimensional Expansion of Instance Space Analysis*](https://doi.org/10.1007/s10994-025-06871-5). *Machine Learning*, 114:240
- **Python package:** Y.B. Güzel, K. Khare, N. Harvey, K. Dsouza, D.H. Jang, J. Chen, C.Z. Lam and **M.A. Muñoz** (2025) [*instancespace: a Python Package for Insightful Algorithm Testing through Instance Space Analysis*](https://doi.org/10.1016/j.softx.2025.102246). *SoftwareX*, 31:102246
- **MATLAB code:** **M.A. Muñoz** and K. Smith-Miles (2020) [*Instance Space Analysis: A toolkit for the assessment of algorithmic power*](https://doi.org/10.5281/zenodo.4484107). Zenodo
