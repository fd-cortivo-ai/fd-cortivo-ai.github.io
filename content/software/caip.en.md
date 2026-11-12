---
title: CAIP
description: Graphical interface that configures, builds, runs and plots the results of the platform's programs.
weight: 1
tags_tech: [Python, wxPython, GUI]
---

**CAIP**: Cortivo AI Platform.

## What it does

CAIP is a single window, written in Python with wxPython, with one tab per program:

| Tab | Purpose |
|---|---|
| CSSPP | Configures, builds and runs [CSSPP](../csspp/) (SOM / SuperSOM) |
| SOM graphics | Plots of the CSSPP results |
| CMLPP-OMP | Configures, builds and runs [CMLPP-OMP](../cmlpp-omp/) |
| OMP graphics | Plots of the CMLPP-OMP results |
| CMLPP-MPI | Configures, builds and runs [CMLPP-MPI](../cmlpp-mpi/) |
| MPI graphics | Plots of the CMLPP-MPI results |
| Benchmark | Finds the fastest compiler, OpenMP setting and block size on the machine |

## Features

- Reads and writes each program's `parameters.txt`, and saves only when the configuration passes the same validation rules as the Fortran program.
- Builds with the chosen compiler and options (gfortran, ifx or nvfortran) and follows the run.
- **Benchmark** tab (CSSPP and CMLPP-OMP):
  - checks which compilers are installed and builds each one in release mode;
  - calibrates the test size;
  - times OpenMP thread and affinity combinations and, on the CPU, the block size;
  - leaves the tab set to the fastest option.

  All of this runs in a separate folder and never touches the user's data or results.

<p class="note">The source code is not published yet.</p>
