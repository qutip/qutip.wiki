QuTiP has participated very successfully in Google Summer of Code for the last four years, and we are once again participating in Google Summer of Code (GSoC) 2025 under the NumFocus umbrella.

# Current project ideas
**See [here](https://github.com/qutip/qutip/wiki/Google-Summer-of-Code-2025#project-ideas)**.

# Past projects

You can look at the from 2020, 2024 student project blogs to get an idea of the kinds of projects we've offered and the experience of working on them:

* 2024
  - [Control Machine Learning Optimization](https://github.com/LegionAtol/Diary-GSoC-2024/blob/main/README.md), by Alessio Parato
  - [Enhanced Quantum Circuit Diagrams](https://gadhvirushiraj.github.io/gsoc24/), by Rushiraj Gadhvi
  - [Enhancing capabilities of QuTiP-JAX](https://small-hardhat-133.notion.site/GSoC-Project-Enhancing-capabilities-of-QuTiP-JAX-3e5840f3bde14336ab5a047c290a11af#f3552af04cc54046a6e733600cc3d233), by Rochisha Agarwal

* 2023:
  - QuTiP Virtual Lab [project](https://summerofcode.withgoogle.com/archive/2023/projects/88K7XU4Q), [blog](https://blog.trentfridey.com/posts/) by Trent Fridey
  - Visualization with QuTiP [project](https://summerofcode.withgoogle.com/programs/2023/projects/TV6us9ou), [blog](https://tamakoshi2001.github.io/) by Yuji Tamakoshi 


* 2022:

  - [QuTiP Tutorials Revamp](https://christian512.github.io/) by Christian Staufenbiel
  - [Continuous Benchmarks for QuTiP](https://xspronken.github.io/) by Xavier Spronken
  - [QuTiP QIP Qiskit Backend](https://medium.com/@claretgrace0801) by Shreyas Pradhan

* 2021:

  - [GPU (CuPy) data backend for QuTiP](https://felipebihaiek.medium.com/) by Felipe Bivort Haiek
  - [TensorFlow data backend for QuTiP](https://agalicia.netlify.app/tag/gsoc/) by Asier Galicia
  - [Quantum gate decomposition](https://purva-thakre.github.io/purva-blog/) by Purva Thakre

* 2020:

  - [Abstraction of the data layer in QuTiP](https://binhbar.com/posts/2020/08/qutip-data-layer-summer-of-code-round-up/) 
  - [Quantum circuits improvement for QuTiP](https://sarsid.wordpress.com/2020/08/24/a-gsoc-summary/) 
  - [Machine learning with QuTiP](https://github.com/qgrad/qgrad)

# Learning about QuTiP

The best way to learn about QuTiP is to study the [lectures and tutorials](http://qutip.org/tutorials.html) on our [website](http://qutip.org). If you need help, then look first in the [documentation](https://qutip.readthedocs.io/en/latest/), then the [Help Group](https://groups.google.com/forum/#!forum/qutip) - post a message if you need to.

Other resources to learn about QuTiP are:

- the QuTiP papers, https://qutip.org/citing.html
- some recent slides https://github.com/nathanshammah/interactive-notebooks/tree/master/slides

# How to apply

QuTiP participates in GSoC via NumFocus, so start by reading the NumFocus guidelines for students.

You will need to register on the Google Summer of Code website - https://summerofcode.withgoogle.com/ and make a final proposal before the deadline. You can add your draft and contact respective mentors so that we can provide feedback before the deadline.

**Application deadline: March 24 - April 8: 18:00 UTC**

In order to demonstrate your communication, technical skills, and or, scientific knowledge, we encourage applicants to complete one or more small tasks before applying. Suitable tasks might include making a small improvement to any part of QuTiP (documentation, tutorials, the code itself, the QuTiP web site), reviewing open pull requests, debugging issues, replying to questions on the mailing list. There is no specific task checklist, but some examples are:

* Submit a pull request in QuTiP solving some issue from the issues page.
* Make some helpful suggestion of how to resolve some issue or enhance the toolkit. The more specific the better.
* Help some user who is having technical or usage problems on the [Help Group](https://groups.google.com/forum/#!forum/qutip)

If you do complete one or more tasks, be sure to refer to them clearly in your application.

Note that there are multiple QuTiP GitHub repositories where contributions might be made:

* [QuTiP core](https://github.com/qutip/qutip)
* [QuTiP QIP](https://github.com/qutip/qutip-qip)
* [QuTiP Tutorials](https://github.com/qutip/qutip-tutorials)
* [QuTiP Benchmarks](https://github.com/qutip/qutip-benchmarks)
* [QuTiP CuPy](https://github.com/qutip/qutip-cupy)
* [QuTiP Jax](https://github.com/qutip/qutip-jax)
* [QuTiP VirtualLab](https://github.com/qutip/qutip-virtual-lab)
* [QuTiP Quantum Optimal Control](https://github.com/qutip/qutip-qoc)
* [QuTiP Qtrl](https://github.com/qutip/qutip-qtrl)
* [Website](https://github.com/qutip/qutip.github.io)

All have open issues. Those labelled 'help wanted' and 'good first issue' are a good place to look.

Understanding of quantum dynamics, technical (programming) skills, and being helpful to users, are all highly valued by QuTiP.

Make sure to read the
[Contributing to QuTiP Development](https://github.com/qutip/qutip/blob/master/doc/development/contributing.rst) guidelines if you are submitting a Pull Request. 

We encourage prospective students to email the admin team at qutip-admin@googlegroups.com and introduce themselves. 

There is a template proposal from NumFOCUS for the student application at https://github.com/numfocus/gsoc/blob/master/templates/proposal.md and an archive of past projects, including QuTiP's, at https://summerofcode.withgoogle.com/archive/. You are welcome to deviate from the proposal template if you wish.

# Project ideas

Here are some project ideas that have been proposed by our core development team. Note that you are welcome to submit a proposal for a project idea of your own devising that you believe fits within our organization. This could be an addition to one of our existing packages or a new complementary package. A list of project ideas can be found in [qutip](https://github.com/qutip/qutip/tree/master/doc/development/ideas): just open a pull request or email the admin team at qutip-admin@googlegroups.com if you'd like to propose a new idea.

## Summary

[1 - QuTiP QOC GRAPE and CRAB](#1---QuTiP-QOC-GRAPE-and-CRAB)

[2 - Hamiltonian Library](#2---Hamiltonian-Library)

[3 - QuantumToolbox in Julia - Superoperator representations](#3---QuantumToolbox-in-Julia---Superoperator-representations)

[4 - QuantumToolbox in Julia - Excitation number restricted space](#4---QuantumToolbox-in-Julia---Excitation-number-restricted-space)

[5 - Large Scale HEOM solver using PetSc](#5---Large-Scale-HEOM-solver-using-PetSc)

## 1 - QuTiP QOC GRAPE and CRAB

The qutip-qoc package supersedes the qutip-qtrl for everything quantum control related in QuTiP.
The GRAPE and CRAB algorithms were implemented in qutip-qtrl almost a decade ago.
The qutip-qoc package has a user interface that is more closely aligned with that of the main qutip package.
It already has two algorithms coded within it, GOAT and a reinforcement learning based method,
and it supports the GRAPE and CRAB through a dependency on qutip-qtrl.
The plan is to implement the GRAPE and CRAB algorithms in qutip-qoc directly,
using qutip-qtrl for guidance and benchmarks,
in order remove the qutip-qoc dependency on qutip-qtrl.
The aim of the project is to improve the maintainability of QOC algorithms in QuTiP by removing this dependency
and improvements in the code, such as utilizing qutip core functions.
The qutip-qoc documentation and tutorial notebooks are also to be updated to include details of these implementations.

Ideally the project would also include swapping of the dependency of qutip-qip from qutip-qtrl to qutip-qoc.
This would give qutip-qip users greater flexibility in quantum circuit control pulse optimization,
with the additional the algorithms available in the qutip-qoc package.

*Project size:*

- 350 hours

*Difficulty:*

- Hard

*Deliverables:*

- Optimization algorithms that can used within the qutip-qoc package
- Integration of qutip-qoc within the qutip-qip package

*Skills:*

- Familiar with Python
- Familiar with Git
- Some understanding of control theory and optimization
- Some understanding of quantum dynamics

*Mentors:*

- Alex Pitchford (alex.pitchford@gmail.com)
- Patrick Hopf (hopf.patrick@gmx.de)
- Boxi Li (etamin1201@gmail.com)

## 2 - Hamiltonian Library

QuTiP has a wide range of quantum operators available for use, 
with many example Hamiltonians and other dynamics generators (e.g. Lindbladians) demonstrated in the documentation and tutorials.
(for brevity we shall refer to all such dynamics generators as 'Hamiltonians'.)
However, there is no shared library for these, such that they can be called upon in examples or by users.
We see quite often the same Hamiltonian built from scratch in the tutorials and documentations
This project would be to create a library of quantum systems ready to use by providing a few physical quantities.
Some example of such systems would be:
- Jaynes-Cummings
- Rabi
- Dicke
- common spin-chain models
- etc.

Ideally these Hamiltonians would be defined in some language agnostic format (e.g. JSON) so that they can be used in other packages
such as [Quantum Toolkit for Julia](https://github.com/qutip/QuantumToolbox.jl).
It is important to understand that the Hamiltonians have time (and other) parameter dependencies,
so these need to be supported.
It would also be good to have method to generate LaTeX representations (and maybe pretty-print text) of the Hamiltonians so that they can be easily rendered in the documentation and tutorials.

*Project size:*

- 350 hours

*Difficulty:*

- Medium

*Deliverables:*

- a collection of quantum system descriptions to use in QuTiP (and other packages).
- a clean, intuitive user interface for them.
- tutorial and documentation for each of them.
- a language agnostic format for sharing them.

*Skills:*

- Familiar with Python, Jupyter, git and GitHub.
- Good knowledge of quantum mechanics

*Mentors:*

- Simon Cross (hodgestar@gmail.com)
- Eric Giguère (eric.giguere@calculquebec.ca)
- Neill Lambert (nwlambert@gmail.com)

## 3 - QuantumToolbox in Julia - Superoperator representations

[QuantumToolbox.jl](https://github.com/qutip/QuantumToolbox.jl) is a package that has basically the similar syntax with `QuTiP` but written in [`Julia`](https://docs.julialang.org/en/v1/) programming language.

In the current version of `QuantumToolbox.jl`, `SuperOperator`-type only supports the standard Liouvillian formalism. But there are other useful formalisms such as Choi, Kraus, Stinespring, and $\chi$, suitable for different research topics in quantum physics.

The plan is to implement other formalisms (representations) which are supported by `QuTiP` into `QuantumToolbox.jl`. Also, the corresponding functions such as `iscptp` and conversions between different representations. By using the multiple dispatch feature in `Julia`, one should be able to further improve the performance.

> [!IMPORTANT]  
> The names, arguments, keyword arguments, and outputs of the new functions must align with QuTiP.

> [!CAUTION]
> The new implementations should not cause any type-instability or breaks to the current API.

*Project size:*

- 350 hours

*Difficulty:*

- Medium

*Deliverables:*

- Implement different superoperator representations.
- Support the conversions between different representations (same functions in `QuTiP`).
- Integrate these new features into some existing functions which requires `SuperOperator`.
- Add a new documentation page to describe this implementation in detail.

*Skills:*

- Familiar with Julia
- Familiar with Git
- Some understanding of quantum dynamics
- Some understanding of Liouvillian, Choi, Kraus, Stinespring, and $\chi$ representations

*Mentors:*

- Alberto Mercurio (alberto.mercurio96@gmail.com)
- Yi-Te Huang (yitehuang.tw@gmail.com)

## 4 - QuantumToolbox in Julia - Excitation number restricted space

[QuantumToolbox.jl](https://github.com/qutip/QuantumToolbox.jl) is a package that has basically the similar syntax with `QuTiP` but written in [`Julia`](https://docs.julialang.org/en/v1/) programming language.

The excitation number restricted (ENR) space constructs a basis for multipartite systems which contains only states that have an overall number of excitations. This is particularly useful for systems where the model conserves excitation number. It is useful if one wants to reduce memory cost. However, one must be careful in choosing a large enough number of excitations to obtain convergence.

The plan is to implement the similar functionality within `QuTiP` (`EnrSpace` and related functions) into `QuantumToolbox.jl`. By using the multiple dispatch feature in `Julia`, one should be able to further improve the performance.

> [!IMPORTANT]  
> The names, arguments, keyword arguments, and outputs of the new functions must align with QuTiP.

> [!CAUTION]
> The new implementations should not cause any type-instability or breaks to the current API.

*Project size:*

- 350 hours

*Difficulty:*

- Medium

*Deliverables:*

- Implement the ENR space.
- Support some basic functions (same as `QuTiP`) to generate common quantum states and operators in ENR space.
- Integrate these new features into some existing functions, especially the functions that could change tensor structures (such as `tensor` and `ptrace`).
- Add a new documentation page to describe this implementation.
- Add a tutorial and give an example to demonstrate this feature.

*Skills:*

- Familiar with Julia
- Familiar with Git
- Some understanding of quantum dynamics
- Some understanding of fock state and excitation number restricted space

*Mentors:*

- Alberto Mercurio (alberto.mercurio96@gmail.com)
- Yi-Te Huang (yitehuang.tw@gmail.com)


## 5 - Large Scale HEOM solver using PETSc

The Hierarchical Equations of Motion (HEOM) method was developed to ‘’exactly’’ solve a quantum system in contact with a bosonic environment.
It does so by evolving multiple coupled open systems and is very compute and memory intensive.
It is therefore a good candidate to run on a cluster using PETSc which is a strong tool for large scale simulations. 


*Project size:*

- 350 hours

*Difficulty:*

- Hard

*Deliverables:*

- A version of the HEOM solver that run the ODE in a distributed manner using PETSc.
- Documentation and tutorials for that solver.

*Skills:*

- Familiar with PETSc and MPI
- Familiar with ODE
- Familiar with Python
- Familiar with Git

*Mentors:*

- Alex Pitchford (alex.pitchford@gmail.com)
- Eric Giguère (eric.giguere@calculquebec.ca)