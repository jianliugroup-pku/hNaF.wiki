# hNaF: Nonadiabatic Field for Heterogeneous Hardware

![https://jianliugroup-pku.github.io/GroupPage/images/research/hNAD-logo.png](https://jianliugroup-pku.github.io/GroupPage/images/research/hNAD-logo.png)

## Introduction

hNaF is a nonadiabatic dynamics program designed for ultra-high throughput model tests and method developments on heterogeneous computation platforms. Homemade computational platforms are usually equipped with specially designed heterogeneous hardwares, parallel interfaces and limited supports to the programming languages. By modularizing the computation tasks and separating out the parallel layers, hNaF enables us to test our new nonadiabatic dynamics methods rapidly, making full use of the homemade hardwares, for example, the new Sunway supercomputer.

Related papers:

- Baihua Wu, Bingqi Li, Xin He, Xiangsong Cheng, Jiajun Ren, Jian Liu<sup>*</sup>, "Nonadiabatic Field: A Conceptually Novel Approach for Nonadiabatic Quantum Molecular Dynamics", Journal of Chemical Theory and Computation, 21(8), 3775-3813 (2025) [[https://doi.org/10.1021/acs.jctc.5c00181](https://pubs.acs.org/doi/10.1021/acs.jctc.5c00181)]

## Features

Here we release the version compatible for commercial x86 platform supporting our recommended NaF dynamics. hNaF is featured with:

- The recommended NaF dynamics with implementation of various correlation function formalisms
- Documentation support
- Modularized design
- A layered parallel framework
- Minimum requirement of environment (C, LAPACKE and MPI)
- Common models, including system-bath models, LVCMs and scattering models.

## Ongoing developments

Recent development may include

- [ ] A documentation and a clean "release" version of hNaF.
- [ ] Build by cmake.
- [ ] A more abstract task manager with more layers enabling implementation of coupled trajectories dynamics.
- [ ] Support for orbital-based nonadiabatic dynamics.
- [ ] A JSON parser.
- [ ] Support of *ab initio* and machine learning potentials of real chemical and physical systems.

## Contributor

- Author and maintainer (2024-present): Bingqi Li