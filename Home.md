# Matrix Multiplication Benchmarks

This Project is comparing the runtime-performance when calculating the matrix multiplication with sparse matrices.

#### 1. Benchmark: 
#### Comparing the Runtime of SciPy's seven implementations for sparse matrices
Here the Matrix multiplication is done with two square matrices, which consist of 99% zeros. 
The runtime is measured as a function of the matrix size.

![](https://github.com/isternberg/PythonBenchmarks/blob/master/benchmarks/results/01_SparseMatricesBenchmark/16-04-06-14-47/Sparsematrizenmultiplikation-Performance_%20Anteil%20der%20Nullen_%2099%25%20.png)

The [results](https://github.com/isternberg/PythonBenchmarks/blob/master/benchmarks/results/01_SparseMatricesBenchmark/16-04-06-14-47/summery_table_sparse_matrices_benchmark.txt) are compatible with the [SciPy documentation](http://docs.scipy.org/doc/scipy/reference/sparse.html), which claims that the implementaions CSC, CSR and BSR are suitable for a fast matrix multiplication with matrices which are sparse.

#### 2. Benchmark
#### Checking how sparse the matrices must be in order for Scipy's sparse matrices to be efficeint
Here the Runtime of Numpy is used as a reference to show how sparse the matrices must be in order to get a runtime improvement when using SciPy's sparse matrices

![](https://github.com/isternberg/PythonBenchmarks/blob/master/benchmarks/results/02_scipy_vs_numpy/16-04-04-19-04/Matrixmultiplikation-Performance_%203000x3000%20Matrix.png)
The Plot shows the runtime of the implementaions CSC, CSR and BSR with different percent zeros (40% - 60%). The matrices which were used have the size 3000 x 3000. With this size a minimum of approx. 45% zeros is need in order to improve the performance using SciPy's sparse matrices.
Here are [the complete results](https://github.com/isternberg/PythonBenchmarks/blob/master/benchmarks/results/02_scipy_vs_numpy/16-04-04-19-04/summery_table_scipy_vs_numpy_benchmark.txt).

