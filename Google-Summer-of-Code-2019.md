# Projects

## 1. Lattice models in QuTiP

Lattice models such as spins arranged in 1D or 2D with long or short range interactions can display rich physics, e.g., phase transition, localization. The dynamics of such interacting quantum systems are of fundamental interest in many areas of research in quantum physics. In this project, the goal is to implement lattice models in QuTiP in an efficient and scalable manner and provide tools to study their properties. Another task would be to simulate the dynamics of such systems in an efficient manner with an option to include noise and dissipation.

The goal of the project is to make it easy to study simple lattice models with QuTiP rather than compete with more sophisticated methods such as Matrix Product State or Tensor Networks.

### Expected outcomes
* A `qutip.lattice` module implementing Hamiltonians for simple lattice models, eg., Ising model, XY model, Bose-Hubbard model. 
* Simulating dynamics (eg., spin flip dynamics) in lattices using standard techniques such as Monte Carlo.
* Tools and functions to compute important properties, eg., finding ground state.

### Skills
* Some background in physics.
* Git, python and familiarity with the python scientific computing stack

### Mentors
* Eric Giguère (eric.giguere@usherbrooke.ca)
* Clemens Gneiting
* Shahnawaz Ahmed (shahnawaz.ahmed95@gmail.com)
### Difficulty
Medium
### Tasks before applying
* Submit at least one pull request in QuTiP solving some issue from the issues page.

### References

## 2. Encapsulating the quantum object class (`qutip.qobj`) for dense arrays and both int64/int32 support

QuTiP's `qobj` class uses sparse matrices (csr) to store data by default. Recently, we have had some issues due to using int32 for the sparse matrix indices in QuTiP (see #845, #842, #828, #853). Also, in smaller problems, using a sparse matrix for storing data is not optimal, (see the detailed discussion by @agpitch in #437). Therefore there needs to be an encapsulation of the quantum object class with the possibility to switch between dense/sparse/int32/int64. But this change would affect many other parts of the code so it has to be done consistently with the update of the relevant parts affected by the change as many of the solvers assume sparsity.

Read the relevant discussions - 
* [#850](https://github.com/qutip/qutip/issues/850), [#437](https://github.com/qutip/qutip/issues/437), [#845](https://github.com/qutip/qutip/issues/845), [#842](https://github.com/qutip/qutip/issues/842), [#828](https://github.com/qutip/qutip/issues/828), [#853](https://github.com/qutip/qutip/issues/853)

* [Ericgig's implementation of int64 indices for sparse matrices](https://github.com/Ericgig/qutip/tree/long)

### Expected outcomes
* An encapsulation of the quantum object class which can switch between dense/sparse matrices with the possibility of int32/int64 for indices
* Updating of other parts of the code which assume default sparse behavior of `Qobj`
* Performance analysis.
### Skills
* Git, python and familiarity with the python scientific computing stack
### Mentors
* Éric Giguère
* Alex Pitchford
### Difficulty
Hard

### Tasks before applying
* Submit at least one pull request in QuTiP solving some issue from the issues page.


## 3. GPU implementation of the Hierarchical Equations of Motion

The Hierarchical Equations of Motion (HEOM) method is a non-perturbative approach to simulate the evolution of the density matrix of dissipative quantum systems. The underlying equations are a system of coupled ODEs which can be run on a GPU. This will allow the study of larger systems as discussed in [1]. The goal of this project would be to extend QuTiP's HEOM method `qutip.nonmarkov.heom` and implement it on a GPU.

Since the method is related to simulating large, coupled ODEs, it can also be quite general and extended to other solvers.

### Expected outcomes
* A verision of HEOM which runs on a GPU.
* Performance comparison with CPU version
### Skills
* Git, python and familiarity with the Python scientific computing stack
* CUDA and OpenCL knowledge
### Mentors
Shahnawaz Ahmed (shahnawaz.ahmed95@gmail.com)
### Difficulty
Hard
### References
[1] https://pubs.acs.org/doi/abs/10.1021/ct200126d?src=recsys&journalCode=jctcce