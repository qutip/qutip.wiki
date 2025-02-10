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

[1 - QuTiP Control GRAPE and CRAB migration](#1---QuTiP-Control-GRAPE-and-CRAB-migration)

[2 - Hamiltonian Library](#2---Hamiltonian-Library)

## 1 - QuTiP Control GRAPE and CRAB migration

qutip-qoc is set to replace qutip-qtrl for everything quantum control in qutip.
It has much better user interface and documentation.
However some algorithm are still only found in qutip-qtrl and are hard to maintain there, mainly the GRAPE and CRAB algorytms.
This project would be to migrate these algorithm, while fixing bugs adding tests and improving user interface. 

*Project size:*

- 350 hours

*Difficulty:*

- Hard

*Deliverables:*

- ML optimization module(s) that can used within qutip packages
- Integration of ML modules with the qutip-qoc package

*Skills:*

- Familiar with Python
- Familiar with Git
- A good understanding of control theory
- Some understanding of quantum dynamics

*Mentors:*

- Alex Pitchford (alex.pitchford@gmail.com)
- Simon Cross (hodgestar@gmail.com)

## 2 - Hamiltonian Library

QuTiP has a good number of quantum operators available for use, but it lack ready to use Hamiltonian.
Looking just as the examples in the tutorials and documentations, we see quite often the same Hamiltonian build from scratch.
This project would be to create a library of quantum systems ready to use by providing a few physical quantities.
Some example of such systems would be:
- Jaynes-Cummings
- Rabi
- Dicke
- common spin-chain models
- etc.

*Project size:*

- 350 hours

*Difficulty:*

- Easy

*Deliverables:*

- a collection of quantum system to use in QuTiP.
- an clean, intuitive user interface for them.
- tutorial and documentation for each of them.

*Skills:*

- Familiar with Python, Jupyter, git and GitHub.
- Good knowledge of quantum mechanics

*Mentors:*

- Simon Cross (hodgestar@gmail.com)
- Eric Giguère (eric.giguere@calculquebec.ca)
