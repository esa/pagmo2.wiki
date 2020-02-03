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

# Project ideas

## Quality indicators for multi-objective optimization