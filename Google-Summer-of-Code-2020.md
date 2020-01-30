We are applying under the NumFocus umbrella. Please read the NumFocus guidelines for students. You will need to register on the Google Summer of Code website - https://summerofcode.withgoogle.com/ and make a final proposal before the deadline. You can add your draft and contact respective mentors so that we can provide feedback before the deadline.

You can look at the 2019 students blogs projects to get an idea of the work:

- `qutip.qip.noise`: [Noise in quantum circuits](https://gsoc2019-boxili.blogspot.com/) 

- `qutip.lattice`: [1D Lattice dynamics](https://latticemodelfunctions.blogspot.com/)

# Learn about QuTiP
The best way to learn about QuTiP is to study the [lectures and tutorials](http://qutip.org/tutorials.html) on our [website](http://qutip.org). If you need help, then look first in the [documentation](http://qutip.org/docs/latest/index.html), then the [Help Group](https://groups.google.com/forum/#!forum/qutip) - post a message if you need to.

# Applications
In order to demonstrate your communication, technical skills, and or, scientific knowledge, please complete one or more of these tasks before applying. Be sure to refer to them clearly in your application. Note that we have three other associated repositories. 
* [Notebooks](https://github.com/qutip/qutip-notebooks)
* [Documentation](https://github.com/qutip/qutip-doc)
* [Website configuration](https://github.com/qutip/qutip.github.io)

All have open issues, those labelled 'help wanted' are a good place to look. Understanding of quantum dynamics, technical (programming) skills, and being helpful to users, are all highly valued by QuTiP. Make sure to read the
[Contributing to QuTiP Development](https://github.com/qutip/qutip-doc/blob/master/qutip_dev_contrib.md) guidelines if you are submitting a Pull Request. 

## Tasks before applying
* Submit a pull request in QuTiP solving some issue from the issues page.
* Make some helpful suggestion of how to resolve some issue or enhance the toolkit. The more specific the better.
* Help some user who is having technical or usage problems on the [Help Group](https://groups.google.com/forum/#!forum/qutip)

# Projects

## 1. Error mitigation in QuTiP

From QuTiP 4.5 release, the `qutip.qip` module now contains the `qutip.qip.noise` toolbox (which was a GSoC project), to provide enhanced features for pulse-level description of quantum circuits and noise models.

Many features for noise model and efficient quantum circuit compilation, can be improved.

Many devices can be added as backends, such as ion traps and specific models, as well as integration with existing general framework for quantum circuits.

One of the interesting possibilities is to include error mitigation techniques [1-3].

See also the [Github Project](https://github.com/qutip/qutip/projects/4) page for a collection of related issues and ongoing Pull Requests. 

### Expected outcomes
* More devices defined in the `qutip.qip` module
* Features to perform error mitigation techniques in QuTiP, such as zero-error extrapolation
* APIs to other quantum circuits libraries and quantum assembly language (qasm)

### Skills
* Background in quantum physics and quantum circuits.
* Git, python and familiarity with the Python scientific computing stack

### Mentor
* Nathan Shammah (nathan.shammah@gmail.com)

### Difficulty
Medium

### References
[1] Kristan Temme, Sergey Bravyi, Jay M. Gambetta, **Error mitigation for short-depth quantum circuits**, Phys. Rev. Lett. 119, 180509 (2017)

[2] Abhinav Kandala, Kristan Temme, Antonio D. Corcoles, Antonio Mezzacapo, Jerry M. Chow, Jay M. Gambetta, 
 **Extending the computational reach of a noisy superconducting quantum processor**, Nature *567*, 491 (2019)

[3] S. Endo, S.C. Benjamin, Y. Li, **Practical quantum error mitigation for near-future applications**, Physical Review X *8*, 031027 (2018)
