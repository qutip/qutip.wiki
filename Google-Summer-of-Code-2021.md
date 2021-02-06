We are applying under the NumFocus umbrella. Please read the NumFocus guidelines for students. You will need to register on the Google Summer of Code website - https://summerofcode.withgoogle.com/ and make a final proposal before the deadline. You can add your draft and contact respective mentors so that we can provide feedback before the deadline.

You can look at the 2019 and 2020 students blogs projects to get an idea of the work:

- 2020: [Abstraction of the data layer in QuTiP](https://binhbar.com/posts/2020/08/qutip-data-layer-summer-of-code-round-up/) 

- 2020: [Quantum Circuits Improvement for QUTIP](https://sarsid.wordpress.com/2020/08/24/a-gsoc-summary/) 

- 2020: [Machine learning with QuTiP](https://github.com/qgrad/qgrad) 

- 2019: `qutip.qip.noise`: [Noise in quantum circuits](https://gsoc2019-boxili.blogspot.com/) 

- 2019: `qutip.lattice`: [1D Lattice dynamics](https://latticemodelfunctions.blogspot.com/)

# Learn about QuTiP
The best way to learn about QuTiP is to study the [lectures and tutorials](http://qutip.org/tutorials.html) on our [website](http://qutip.org). If you need help, then look first in the [documentation](http://qutip.org/docs/latest/index.html), then the [Help Group](https://groups.google.com/forum/#!forum/qutip) - post a message if you need to.

Other resources to learn about QuTiP are 
- the two QuTiP papers, https://dml.riken.jp/?s=qutip
- some recent slides https://github.com/nathanshammah/interactive-notebooks/tree/master/slides

# Applications
In order to demonstrate your communication, technical skills, and or, scientific knowledge, please complete one or more of these tasks before applying. Be sure to refer to them clearly in your application. Note that we have three other associated repositories. 
* [Notebooks](https://github.com/qutip/qutip-notebooks)
* [Documentation](https://github.com/qutip/qutip-doc)
* [Website configuration](https://github.com/qutip/qutip.github.io)

All have open issues, those labelled 'help wanted' are a good place to look. Understanding of quantum dynamics, technical (programming) skills, and being helpful to users, are all highly valued by QuTiP. Make sure to read the
[Contributing to QuTiP Development](https://github.com/qutip/qutip-doc/blob/master/qutip_dev_contrib.md) guidelines if you are submitting a Pull Request. 

## Past proposals and draft
This is some proposal draft for the student applications, https://google.github.io/gsocguides/student/proposal-example-1 
Here you can find an archive of past projects, including QuTiP's https://summerofcode.withgoogle.com/archive/

## Tasks before applying
* Submit a pull request in QuTiP solving some issue from the issues page.
* Make some helpful suggestion of how to resolve some issue or enhance the toolkit. The more specific the better.
* Help some user who is having technical or usage problems on the [Help Group](https://groups.google.com/forum/#!forum/qutip)

# Projects
Here are some project ideas that have been proposed by our core development team. Note that you are welcome to submit a proposal for a project idea of your own devising that you believe fits within our organization. This could be an addition to one of our existing packages or a new complementary package.

## Summary
[1 - Quantum Error Mitigation](https://github.com/qutip/qutip/wiki/Google-Summer-of-Code-2020#1-error-mitigation-in-qutip)

[2 - Quantum Error Mitigation](https://github.com/qutip/qutip/wiki/Google-Summer-of-Code-2020#2-qutip-iteractive)

[3 - Abstraction of the `Qobj` class](https://github.com/qutip/qutip/wiki/Google-Summer-of-Code-2020#2-abstraction-of-the-quantum-object-class-qutipqobjqobj) [Completed as a GSOC 2020 project]

[4 - Modernize Distribution, Testing and Installation](https://github.com/qutip/qutip/wiki/Google-Summer-of-Code-2020#3-modernize-distribution-testing-and-installation)

[5 - Fast and Flexible Quantum Circuits](https://github.com/qutip/qutip/wiki/Google-Summer-of-Code-2020#4-improve-quantum-circuits-efficiency-and-portability) [Completed as a GSOC 2020 project]

[6 - Machine Learning with QuTiP](https://github.com/qutip/qutip/wiki/Google-Summer-of-Code-2020#5-machine-learning-with-qutip) [Completed as a GSOC 2020 project]

## 1. Error mitigation in QuTiP
From the QuTiP 4.5 release, the qutip.qip module now contains the noisy quantum circuit simulator (which was a GSoC project) providing enhanced features for a pulse-level description of quantum circuits and noise models. A new class `Processor` and several subclasses are added to represent different platforms for quantum computing. They can transfer a quantum circuit into the corresponding control sequence and simulate the dynamics with QuTiP solvers. Different noise models can be added to `qutip.qip.noise` to simulate noise in a quantum device.

This module is still young and many features can be improved, including new device models, new noise models and integration with the existing general framework for quantum circuits (`qutip.qip.circuit`). There are also possible applications such as error mitigation techniques [1-3].

The tutorial notebooks can be found at http://qutip.org/tutorials.html#nisq. A recent presentation on the FOSDEM conference may help you get an overview (https://fosdem.org/2020/schedule/event/quantum_qutip/). See also the Github Project page for a collection of related issues and ongoing Pull Requests.

### Expected outcomes
- Make an overview of existing libraries and features in error mitigation, similarly to a literature survey for a research article, but for a code project (starting from Refs. [4,5]). This is done in order to best integrate the features in QuTiP with existing libraries and avoid "reinventing the wheel"
- Add more devices defined in the `qutip.qip.device` module. At the moment, we have two models: spin chain and cavity QED. We would like to include some other commonly used planform such as Superconducting system, Ion trap system[6] or silicon system. Each model will need a new set of control Hamiltonian and a compiler that finds the control pulse of a quantum gate. This part is going to involve some physics and study of commonly used hardware platforms. The related code can be found in `qutip.qip.device` and `qutip.qip.compiler`
- Refactoring the circuit compiler to allow simple pulse scheduling, e.g. Restriction of pulses that can be turned on at the same time.
- Features to perform error mitigation techniques in QuTiP, such as zero-error extrapolation.
- APIs to allow import quantum circuits from other software packages or commonly used language e.g. through quantum assembly language (qasm), but without overlapping with project #4. 
- Tutorials implementing basic quantum error mitigation protocols

### Skills
* Background in quantum physics and quantum circuits.
* Git, python and familiarity with the Python scientific computing stack

### Mentors
* Nathan Shammah (nathan.shammah@gmail.com)
* Alex Pitchford (alex.pitchford@gmail.com)
* Eric Giguère (eric.giguere@usherbrooke.ca)
* Neill Lambert (nwlambert@gmail.com)
* Boxi Li (etamin1201@gmail.com) [QuTiP GSoC 2019 graduate]

### Difficulty
Medium

### References
[1] Kristan Temme, Sergey Bravyi, Jay M. Gambetta, **Error mitigation for short-depth quantum circuits**, Phys. Rev. Lett. 119, 180509 (2017)

[2] Abhinav Kandala, Kristan Temme, Antonio D. Corcoles, Antonio Mezzacapo, Jerry M. Chow, Jay M. Gambetta, 
 **Extending the computational reach of a noisy superconducting quantum processor**, Nature *567*, 491 (2019)

[3] S. Endo, S.C. Benjamin, Y. Li, **Practical quantum error mitigation for near-future applications**, Physical Review X *8*, 031027 (2018)

[4] Boxi Li's blog on the GSoC 2019 project on pulse-level control, https://gsoc2019-boxili.blogspot.com/

[5] Video of a recent talk on the GSoC 2019 project, https://fosdem.org/2020/schedule/event/quantum_qutip/

[6] Häffner H, Roos C F, Blatt R, **Quantum computing with trapped ions**, Physics reports, 2008, 469(4): 155-203.

[7] Krantz P, Kjaergaard M, Yan F, et al. **A quantum engineer's guide to superconducting qubits**, Applied Physics Reviews, 2019, 6(2): 021318.

## 2. QuTiP Interactive
QuTiP is pretty simple to use at an entry level for anyone with basic Python skills.
However, *some* Python skills are necessary. 
A graphical user interface (GUI) for some parts of qutip could help make qutip more accessible.
This could be particularly helpful in education, for teachers and learners.

Ideally, interactive components could be embedded in web pages. 
Including, but not limited to, Jupyter notebooks.

 The scope for this is broad and flexible. Ideas including, but not limited to:
 
 ### Interactive Bloch sphere
 QuTiP has a Bloch sphere virtualisation for qubit states.
 This could be made interactive through sliders, radio buttons, cmd buttons etc.
 An interactive Bloch sphere could have sliders for qubit state angles. 
 Buttons to add states, toggle state evolution path.
 Potential for recording animations.
 Matplotlib has some interactive features (sliders, radio buttons, cmd buttons) that can be used to control parameters. 
 that could potentially be used.

 ### Interactive solvers
 Options to configure dynamics generators (Lindbladian / Hamiltonian args etc) and expectation operators.
 Then run solver and view state evolution.
 
 ### Animated circuits
 QIP circuits could be animated. Status lights showing evolution of states during the processing.
 Animated Bloch spheres for qubits.

### Expected outcomes
* Interactive graphical components for demonstrating quantum dynamics
* Web pages for qutip.org or Jupyter notebooks introducing quantum dynamics using the new components

### Skills
* Git, Python and familiarity with the Python scientific computing stack
* elementary understanding of quantum dynamics

### Mentors
* Nathan Shammah (nathan.shammah@gmail.com)
* Alex Pitchford (alex.pitchford@gmail.com)
* Simon Cross (hodgestar@gmail.com)
* Boxi Li (etamin1201@gmail.com) [QuTiP GSoC 2019 graduate]

## 3. Modernize distribution, testing and installation

QuTiP deployment is currently suffering from increasing issues arising in setup, platform-specific deployment, broken gcc compilation, and lacks novel interactive ways to reach out to the community.

Installation issues: 1.a) Fix MacOS freed object error https://github.com/qutip/qutip/issues/963 1.b) Overhaul of our setup.py and installation instructions. We believe that there could be a lot of redundant stuff in there. Related, but not exclusively https://github.com/qutip/qutip/pull/961, also compile flags https://github.com/qutip/qutip/issues/951 1.c) Automation of pip wheels https://github.com/qutip/qutip/issues/933
QuTiP users are experiencing broken installations on several MacOS and QuTiP versions. We would also like to update the setup procedure. Pypinfo data shows that over 8k users used “pip install qutip” in 2018. QuTiP does not currently support pip wheels, and this could be a key factor in smoothing out the installation process.

Testing issues: 2.a) Migrate tests to pytest or nose2 https://github.com/qutip/qutip/issues/958 2.b) Setup MS Windows CI tests https://github.com/qutip/qutip/issues/959
QuTiP prizes itself of implementing some of open-source best practices in code writing and deployment since its inception. Over time, some of the open-source software used for testing has been surpassed by newer standards and features. Nose for example, is not currently maintained. Switching to an actively maintained alternative, such as pytest, would be beneficial also for debugging during continuous integration. We would like to extend continuous integration to Windows, which is currently not officially supported even for installation. Data from pypinfo shows that over 25% of QuTiP users installing via pip are on Windows machines, a popularity also highlighted by threads on the Google Help group (177 posts, https://groups.google.com/forum/#!topic/qutip/DaxVxT8SWuI%5B1-25%5D, latest on March 28th, 2019).

Distribution enhancements: 3.a) Migrate docs to new Sphinx build https://github.com/qutip/qutip-doc/pull/70 3.b) Move example Jupyter notebooks to live server (updating MyBinder or using Colab, setting up a JupyterHub environment)
This last point would greatly help enhance the engagement of the user community with QuTiP. Right now, building the documentation is clumsy due to the way Sphinx is built in QuTiP. An additional point of great benefit for the community would be to find interactive options for the over 60 Jupyter notebooks hosted at http://qutip.org/tutorials.html, a true treasure for the practitioners and students of quantum mechanics and in particular of open quantum systems.

### Expected outcomes
* More stable `pip` and `conda` release versions
* Better documentation
* Simpler pipeline for QuTiP releases
### Skills
* Git, Python and familiarity with the Python scientific computing stack
### Mentors
* Nathan Shammah (nathan.shammah@gmail.com)
* Eric Giguère (eric.giguere@usherbrooke.ca)
* Alex Pitchford (alex.pitchford@gmail.com)
* Boxi Li (etamin1201@gmail.com) [QuTiP GSoC 2019 graduate]

### Difficulty
Medium


## 4. Improve Quantum Circuits Compilation capabilities 
The aim of this proposal is to enhance QuTiP quantum-circuit compilation features with regard to quantum information processing. While QuTiP core modules deal with dynamics simulation, there is a module for quantum circuits that has recently been enhanced in capabilities and features during two subsequent Google Summer of Code projects, in 2019 and 2020. 

### Expected outcomes
* Additional mock quantum processor compilers
* APIs to import and export processors to other libraries, e.g., Qiskit and Cirq, or formats (OpenQasm) and compile circuits fast.
* Faster quantum circuits, benchmarking against other available solutions (e.g., [yao.jl](yao.jl)).
* Further development the quantum information noise simulation module developed in GSoC 2019 project. Adding options for other noise models that QuTiP simulates.

### Skills
* Git, python and familiarity with the Python scientific computing stack; quantum information processing and quantum computing (quantum circuit formalism)
### Mentors
* Boxi Li
* Nathan Shammah (nathan.shammah@gmail.com)
* Alex Pitchford (alex.pitchford@gmail.com)

### Difficulty
Medium
