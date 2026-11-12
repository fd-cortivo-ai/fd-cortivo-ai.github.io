---
title: CMLPP-MPI
description: The same CMLPP MLP network, with training distributed over a cluster with MPI and OpenMP.
weight: 4
tags_tech: [Fortran, MPI, OpenMP, OpenBLAS, MLP]
---

**CMLPP**: Cortivo Multi Layer Perceptron Program. Cluster version, with MPI.

## What it does

CMLPP-MPI is the multi-machine version of [CMLPP-OMP](../cmlpp-omp/). The network, the L-BFGS-B optimizer and early stopping are the same. The training patterns are split among the MPI processes, and each process computes its share of the error and the gradient.

## Features

- **Hybrid parallelism:** MPI across machines and OpenMP within each one.
- **Configuration and optimizer:** process 0 reads the configuration, broadcasts it to the others and drives the optimizer.
- **Pattern split** into contiguous blocks, as balanced as possible.
- **Per-node cache detection:** in BLAS (DGEMM) mode, each process reads its own machine's cache and picks its block size, so different computers can be mixed in the same cluster.
- **Architectures:** build profiles for Intel Core i7, AMD, Xeon and the full cluster.
- **Records:** run log and iteration history written to file, one per model.

## Credits

The optimizer is L-BFGS-B 3.0 by J. Nocedal and J. L. Morales, in the modernized version by Jacob Williams (2023), under the 3-clause BSD license.

<p class="note">The source code is not published yet.</p>
