# Introduction
The Matrix Multiplication project is a parallel implementation of matrix multiplication using Nvidia CUDA parallel programming model.

# Observations
1. The running time of the CUDA program 2 which uses tiling method in loading input matrices elements into blocks and computation of elements of output matrix performs is much slower when compared to that of CUDA program 1 when _k_ is larger than the tile width. CUDA program 2 computes the elements of the output matrix in several phases of which count depends on the value _k_ divided by the tile width.