# Projects

## 1. Lattice models in QuTiP

Lattice models not only lay the foundation for condensed matter physics, but also lie at the heart of cutting edge research, e.g., in the fields of topological transport or computational complexity. Already seemingly basic 1D models, such as an Ising spin chain, can exhibit rich physics, ranging from phase transitions, to Anderson localization, to the encoding of NP-hard computational problems. Other cleverly designed lattices open up the world of topologically protected, disorder-robust particle propagation, anyons, or spintronics, to mention just a few of the intriguing features that can emerge in such systems. Simulating the dynamics of lattice models can significantly support the understanding and fostering of desired lattice features and thus is of vital interest in these communities. The underlying vision of this project is develop a tool kit, within QuTiP, for lattice dynamics, which, by design, provides the generic building blocks to simulate not only paradigmatic lattice models, but also generalizations thereof. Ideally, this is achieved by combining a user-friendly interface with efficient and scalable algorithms. The Google SoC project will lay the ground for such a QuTiP module, with the focus on one-dimensional lattices.

### Expected outcomes
* A qutip.lattice module implementing Hamiltonians for paradigmatic 1D lattice models, e.g., Ising model, XY model, Bose-Hubbard model, Su-Schrieffer-Heeger model, etc.
* Simulating single-particle and many-particle dynamics on 1D lattice geometries, possibly in presence of environmental noise, building upon existing simulation tools in QuTiP.
* Tools and functions to compute important properties, eg., eigenstates, band structure, etc.

### Skills
* Some background in (quantum) physics.
* Git, python and familiarity with the Python scientific computing stack

### Mentors
* Clemens Gneiting (clemens.gneiting@riken.jp)
* Eric Giguère (eric.giguere@usherbrooke.ca)
* Shahnawaz Ahmed (shahnawaz.ahmed95@gmail.com)
### Difficulty
Medium
### Tasks before applying
* Submit at least one pull request in QuTiP solving some issue from the issues page.

### References
[1] [Slides on quantum spin models](http://physics.bu.edu/~sandvik/nccu/l1.pdf) by Anders W. Sandvik, Boston University.

[2] [Quantum algorithms for classical lattice models](https://iopscience.iop.org/article/10.1088/1367-2630/13/9/093021)
G De las Cuevas1,2,5, W Dür1, M Van den Nest3 and M A Martin-Delgado4

Published 9 September 2011 • IOP Publishing and Deutsche Physikalische Gesellschaft
New Journal of Physics, Volume 13, September 2011

## 2. GPU implementation of the Hierarchical Equations of Motion

The Hierarchical Equations of Motion (HEOM) method is a non-perturbative approach to simulate the evolution of the density matrix of dissipative quantum systems. The underlying equations are a system of coupled ODEs which can be run on a GPU. This will allow the study of larger systems as discussed in [1]. The goal of this project would be to extend QuTiP's HEOM method `qutip.nonmarkov.heom` and implement it on a GPU.

Since the method is related to simulating large, coupled ODEs, it can also be quite general and extended to other solvers.

### Expected outcomes
* A version of HEOM which runs on a GPU.
* Performance comparison with the CPU version.

### Skills
* Git, python and familiarity with the Python scientific computing stack
* CUDA and OpenCL knowledge

### Mentors
Neill Lambert (nwlambert@gmail.com)
Alex Pitchford (alex.pitchford@gmail.com)
Shahnawaz Ahmed (shahnawaz.ahmed95@gmail.com)

### Difficulty
Hard
### References
[1] https://pubs.acs.org/doi/abs/10.1021/ct200126d?src=recsys&journalCode=jctcce

## 2. GPU implementation of the Hierarchical Equations of Motion

The Hierarchical Equations of Motion (HEOM) method is a non-perturbative approach to simulate the evolution of the density matrix of dissipative quantum systems. The underlying equations are a system of coupled ODEs which can be run on a GPU. This will allow the study of larger systems as discussed in [1]. The goal of this project would be to extend QuTiP's HEOM method `qutip.nonmarkov.heom` and implement it on a GPU.

Since the method is related to simulating large, coupled ODEs, it can also be quite general and extended to other solvers.

### Expected outcomes
* A version of HEOM which runs on a GPU.
* Performance comparison with the CPU version.

### Skills
* Git, python and familiarity with the Python scientific computing stack

### Mentors

Shahnawaz Ahmed (shahnawaz.ahmed95@gmail.com)

### Difficulty
Medium

## 3. Abstraction of the quantum object class (`qutip.qobj`)

QuTiP's `qobj` class uses sparse matrices (csr) to store data by default. Recently, we have had some issues due to using int32 for the sparse matrix indices in QuTiP (see #845, #842, #828, #853). Also, in smaller problems, using a sparse matrix for storing data is not optimal, (see the detailed discussion by @agpitch in #437). Therefore there needs to be an abstraction of the quantum object class such that one can use any structure to store the underlying data. A starting point would be the possibility to switch between dense/sparse/int32/int64 and then to determine what other parts of the code are affected by this change. The disentangling of the matrix representation of the data has several benefits which can allow us to use other types of linear algebra tools (Numba, TensorFlow). But this is an extremely big and complicated change which needs to be consistent and work with all the current methods that expect the data to be a `csr` matrix. 

Thus, this project will be a big undertaking which may extend even beyond the GSoC period. But as a first goal, enabling int32/int64 indices for sparse along with a switch for dense/sparse in a consistent manner should be within the timeline for GSoC 2019

Read the relevant discussions - 
* [#850](https://github.com/qutip/qutip/issues/850), [#437](https://github.com/qutip/qutip/issues/437), [#845](https://github.com/qutip/qutip/issues/845), [#842](https://github.com/qutip/qutip/issues/842), [#828](https://github.com/qutip/qutip/issues/828), [#853](https://github.com/qutip/qutip/issues/853)

* [Ericgig's implementation of int64 indices for sparse matrices](https://github.com/Ericgig/qutip/tree/long)

### Expected outcomes
* An encapsulation of the quantum object class which can switch between dense/sparse matrices with the possibility of int32/int64 for indices
* Updating of other parts of the code which assume default sparse behavior of `Qobj`
* Performance analysis.
### Skills
* Git, python and familiarity with the Python scientific computing stack
### Mentors
* Éric Giguère (eric.giguere@usherbrooke.ca)
* Alex Pitchford (alex.pitchford@gmail.com)

### Difficulty
Hard

### Tasks before applying
* Submit at least one pull request in QuTiP solving some issue from the issues page.