QuTiP has participated very successfully in Google Summer of Code for the last three years, and we are once again participating in Google Summer of Code (GSoC) 2023 under the NumFocus umbrella.

# Current project ideas
**See [here](https://github.com/qutip/qutip/wiki/Google-Summer-of-Code-2023#project-ideas)**.

# Past projects

You can look at the 2020, 2021 and 2022 student project blogs to get an idea of the kinds of projects we've offered and the experience of working on them:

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

The best way to learn about QuTiP is to study the [lectures and tutorials](http://qutip.org/tutorials.html) on our [website](http://qutip.org). If you need help, then look first in the [documentation](http://qutip.org/docs/latest/index.html), then the [Help Group](https://groups.google.com/forum/#!forum/qutip) - post a message if you need to.

Other resources to learn about QuTiP are:

- the two QuTiP papers, https://dml.riken.jp/?s=qutip
- some recent slides https://github.com/nathanshammah/interactive-notebooks/tree/master/slides

# How to apply

QuTiP participates in GSoC via NumFocus, so start by reading the NumFocus guidelines for students.

You will need to register on the Google Summer of Code website - https://summerofcode.withgoogle.com/ and make a final proposal before the deadline. You can add your draft and contact respective mentors so that we can provide feedback before the deadline.

**Application deadline: March 20 - April 4**

In order to demonstrate your communication, technical skills, and or, scientific knowledge, we encourage applicants to complete one or more small tasks before applying. Suitable tasks might include making a small improvement to any part of QuTiP (documentation, tutorials, the code itself, the QuTiP web site), reviewing open pull requests, debugging issues, replying to questions on the mailing list. There is no specific task checklist, but some examples are:

* Submit a pull request in QuTiP solving some issue from the issues page.
* Make some helpful suggestion of how to resolve some issue or enhance the toolkit. The more specific the better.
* Help some user who is having technical or usage problems on the [Help Group](https://groups.google.com/forum/#!forum/qutip)

If you do complete one or more tasks, be sure to refer to them clearly in your application.

Note that there are multiple QuTiP GitHub repositories where contributions might be made:

* [QuTiP core](https://github.com/qutip/qutip)
* [QuTiP QIP](https://github.com/qutip/qutip-qip)
* [QuTiP Tutorials](https://github.com/qutip/qutip-tutorials)
* [QuTiP Tutorials](https://github.com/qutip/qutip-benchmarks)
* [QuTiP TensorFlow](https://github.com/qutip/qutip-tensorflow)
* [QuTiP CuPy](https://github.com/qutip/qutip-cupy)
* [QuTiP TensorNetwork](https://github.com/qutip/qutip-tensornetwork)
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

[1 - QuTiP Virtual Lab](#qutip-virtual-lab)

[2 - JAX data backend](#JAX-data-backend)

## QuTiP Virtual Lab

Simulating quantum physics in QuTiP provides an excellent educational tool. However, using QuTiP requires writing Python code, which may present an obstacle in some teaching contexts. Programming is, of course, a very valuable skill to master. Attempting to master it while simultaneously coming to grips with quantum mechanics is perhaps less advisable.

We would like to create a graphical virtual laboratory powered by QuTiP which allows users to explore quantum systems without being distracted by the need to write software.

The virtual lab would allow building up experiments from components (e.g. sub-spaces such as qubits, Hamiltonians for those subspaces, interaction Hamiltonians, environment baths), evolving the system over time, applying measurements, and attaching monitoring of quantum states or measurement outcomes (e.g. Hinton plots, Bloch sphere plots).

We'd like the laboratory to have a beautiful user interface and to support tablets and smartphones eventually, thus [Kivy](https://kivy.org/) or [Godot](https://godotengine.org/) look like good libraries to build the interface with.

*Project size:*

- 350 hours

*Difficulty:*

- Hard

*Deliverables:*

- A graphical interface that acts as a virtual laboratory
- Allows the construction of simple quantum systems (e.g. placing four neutral atoms)
- Allows defining the evolution of each system component
- Allows defining the interactions between system components
- Allows coupling the system to an environment bath
- Allows simulating the system dynamics and visualizing their evolution over time
- Allows visualizing the steady state of the defined system
- Can be run on both desktop and tablets

*Skills:*

- Familiar with Python and numpy
- Familiar with Git
- Familiar with or keen to learn Kivy or Godot
- Really excited about building a virtual laboratory!

*Mentors:*

- Alex Pitchford (alex.pitchford@gmail.com)
- Simon Cross (hodgestar@gmail.com)


## JAX data backend

QuTiP's data layer provides the mathematical operations needed to work with quantum states and operators, i.e. `Qobj`s, inside QuTiP. As part of Google Summer of Code 2020, [the data layer](https://binhbar.com/posts/2020/08/qutip-data-layer-summer-of-code-round-up/) was rewritten to allow new backends to be added more easily and for different backends to interoperate with each other. In 2021, several different data-backend was added as qutip family package, including [TensorFlow](https://github.com/qutip/qutip-tensorflow), [CuPy](https://github.com/qutip/qutip-cupy) and [Tensor network](https://github.com/qutip/qutip-tensornetwork).

The package [JAX](https://jax.readthedocs.io/en/latest/index.html) provides XLA compilation and automatic-differentiation composable transformations of Python+NumPy programs: differentiate, vectorize, parallelize, Just-In-Time compile to GPU/TPU, and more. JAX usage is growing a lot with new libraries such as DIFFRAX for Numerical differential equation solving in JAX. Supporting JAX as a data type for QuTiP is very useful for fast simulations, integrating with machine learning and other optimization libraries

*Project size:*

- 350 hours

*Difficulty:*

- Medium

*Deliverables:*

- Implement a sub-package `qutip-jax` to support using `jax.numpy.ndarray` as a data type for `qutip.Qobj`.
- Implement specialisations for some important operations including addition, multiplication, conjugation, transposition etc.
- Support JAX  function transformations such as `jax.jit` and `jax.grad`.
- Use Jupyter notebook to demonstrate some simple examples, e.g.: a `jit` accelerated simulation of a parametrized quantum circuit using `qutip-qip`.

*Skills:*

- Familiar with Python and Git
- Understand the concepts of Python closures and decorators (which are used widely in JAX function transformations).
- Familiar with JAX (beneficial, but not required)

*Mentors:*

- Shahnawaz Ahmed (shahnawaz.ahmed95@gmail.com)
- Boxi Li (etamin1201@gmail.com)
- Simon Cross (hodgestar@gmail.com)