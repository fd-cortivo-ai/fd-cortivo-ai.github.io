---
title: CMLPP-OMP
description: MLP neural network trained with L-BFGS-B, in Fortran, for CPU (OpenMP and BLAS) and GPU.
weight: 3
tags_tech: [Fortran, OpenMP, OpenBLAS, cuBLAS, MLP]
---

**CMLPP**: Cortivo Multi Layer Perceptron Program. Single-machine version, with OpenMP and GPU.

## What it does

CMLPP-OMP trains and evaluates multilayer perceptron (MLP) networks with one hidden layer and multiple inputs and outputs. The optimizer is the L-BFGS-B quasi-Newton method, with bounds on the weights.

## Features

- **Activation** of the hidden layer: hyperbolic tangent (TAN), sigmoid (SIG) or LOG. The output is linear.
- **Adaptive slope** of the activation functions, optional, optimized together with the weights within bounds.
- **Patterns** split at random into training, validation and test sets, or read from separate files, with input and output normalization.
- **Early stopping** by cross-validation: training returns to the last point accepted by the optimizer.
- **Records:** iteration history and run log written to file, one per model.

## Performance

- **CPU, OpenMP:** direct computation, pattern by pattern.
- **CPU, BLAS:**
  - forward and backward passes in blocks of patterns with DGEMM (OpenBLAS);
  - block size set automatically from the machine's L2 cache;
  - deterministic sums.
- **GPU (nvfortran):**
  - DGEMM in cuBLAS, in double precision, or mixed precision (FP32 with FP64 sums) for quick exploration;
  - deterministic reductions: the same configuration gives the same bit-for-bit result;
  - GPU gradient checked against the CPU gradient.

## Credits

The optimizer is L-BFGS-B 3.0 by J. Nocedal and J. L. Morales, in the modernized version by Jacob Williams (2023), under the 3-clause BSD license.

<p class="note">The source code is not published yet.</p>
