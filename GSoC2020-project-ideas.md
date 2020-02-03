# Introduction

Pagmo is a C++ scientific library for massively parallel optimization. It is built around the idea of providing a unified interface to optimization algorithms and problems, and to make their deployment in massively parallel environments easy. Started 2006 as a passion project of researchers at the European Space Agency (ESA), pagmo originated as a tool for optimizing trajectories, but its capabilities are far more general. Some of pagmos key features are

* comprehensive library of solvers, including state-of-the art bio-inspired algorithms
* cross-platform: works on Windows, Linux and MacOS
* island model for coarse-grained and customizable parallelization
* batch-fitness evaluation for fine-grained parallelization
* fast hypervolume computation
* multi- and many-objective optimization
* constraint handling techniques

More about [pagmos capabilities](https://esa.github.io/pagmo2/overview.html).

Pagmo received a [major update](https://github.com/esa/pagmo2/wiki/From-1.x-to-2.x) (from veresion 1.x to 2.x) in the recent years, which included a complete recoding in modern C++11 (with some features from C++14/17). Our new codebase makes it much easier to extend pagmo and covers already all core features of the - no longer supported - [previous version](https://github.com/esa/pagmo). However, some legacy features still require porting and many new ideas have emerged within this process.

Before the update, pagmo was already selected twice for the Google Summer of Code:

* [GSoC2013](https://github.com/esa/pagmo/wiki/GSoC-2013)
* [GSoC2015](https://github.com/esa/pagmo/wiki/GSoC-2015)

We welcome motivated students, who would like to become part of our development team and like to help us making pagmo even better. If you are interested, you can find general information and some of our project ideas below.

# General prerequisites

All students interested in applying should have

* Working knowledge in development with modern C++ (C++11/14/17)
* Working knowledge in development with Python (for the [pygmo](https://esa.github.io/pygmo/)-interface)
* Experience in using git, git workflows and online repositories like github

Not necessary, but nice to have:

* Solid understanding of parallel programming (synchronization, threads, processes, mutex, etc.)
* Experience with continuous integration and testing
* Basic understanding of optimization

Additionally requirements might be needed depending on project idea.

# Candidate selection

In case pagmo is selected as a mentoring organization for GSoC2020, we will select the projects to be carried out in accordance with the number of slots and the best applications received. Thus, we give priority to the projects where we have strong candidates. 

As an applicant, we recommend to try out pagmo by [installing pygmo](https://esa.github.io/pygmo2/) first, as this is the most common way how our software is used for science and production. You could run for example some of our tutorials either in [Python](https://esa.github.io/pygmo2/tutorials/tutorials.html) or [C++](https://esa.github.io/pagmo2/docs/cpp/tutorials/cpp_tut.html) to understand what this software is about. Play with it and try to solve some of our optimization problems!

Next step would be to check out our codebases for [pagmo](https://github.com/esa/pagmo2)/[pygmo](https://github.com/esa/pygmo2) on github, including our [coding guidelines](https://github.com/esa/pagmo2/wiki/Coding-style).

Interaction with the development community before, during and after the actual project duration is one of the key element of success for all projects. We invite you to say hello to us in our GSoC2020 channel on [gitter.im](https://gitter.im/esa/pagmo). If you want to prove your skills to us, you are also welcome to propose and implement small additions to pagmo or tackle some of our open issues ([pagmo](https://github.com/esa/pagmo2/issues)/[pygmo](https://github.com/esa/pygmo2/issues)) together with us.

Lastly, you may want to have a look at the scientific references that we have included for each project, but you do not need to be too concerned about it: our [mentors](https://github.com/esa/pagmo2/wiki/Mentors) are all qualified scientific programmers/researchers that are well versed within the field. They are willing to bring people into the science of optimization/evolutionary computation, doing their best to make pagmo/pygmo programming a rewarding experience also from the scientific point of view.

# Project ideas

## Quality indicators for multi-objective optimization