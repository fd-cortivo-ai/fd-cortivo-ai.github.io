---
title: CSSPP
description: Self-organizing maps (SOM and SuperSOM) with clustering, in Fortran, for CPU and GPU.
weight: 2
tags_tech: [Fortran, OpenMP, CUDA, SOM]
---

**CSSPP**: Cortivo Super SOM Parallel Program

## What it does

CSSPP trains Kohonen self-organizing maps (SOM) and SuperSOM, which combines two sets of attributes in the same map with one weight for each set. After training, it clusters both the map neurons and the samples and suggests the best number of clusters.

## Features

- **Training:**
  - batch, with linear or exponential decay of the learning rate and the neighbourhood radius;
  - or pure batch, Kohonen's classic batch algorithm.
- **Map:**
  - hexagonal or square lattice;
  - size chosen by empirical rules (e.g. Vesanto's) or set by the user.
- **Normalization** by z-score or min-max, U-matrix, and hit counts per neuron.
- **K-means** on the map weights and on the data, with k-means++ initialization and Lloyd's algorithm.
- **Hierarchical clustering** on the weights, with the linkage methods of R's `hclust` (ward.D, ward.D2, single, complete, average and others) and several distances (Euclidean, Manhattan, Canberra, cosine and others).
- **Number of clusters** chosen by the silhouette, Calinski-Harabasz and Davies-Bouldin indices, with the same definitions as scikit-learn.
- **Reproducible results:** with the same number of threads, the same configuration gives the same result on every run.

## Performance

- **CPU (gfortran or ifx):**
  - OpenMP;
  - the best-matching-unit (BMU) search is vectorized over blocks of samples, with no distance matrix.
- **GPU (nvfortran):**
  - custom tiled CUDA kernel, in single precision;
  - the samples stay on the device and, each epoch, only the weights are uploaded to the GPU.

## Credits

The hierarchical clustering follows F. Murtagh's `hclust.f` (1986, 1991), with the modifications made for R by Ross Ihaka, Fritz Leisch and Martin Maechler.

<p class="note">The source code is not published yet.</p>
