# Matrix Multiplication Benchmarks

This Project is measuring the runtime-performance when calculating the matrix multiplication with sparse matrices. Optimizing the Performance of the matrix multiplication is important, since the matrix multiplication is essential for many applications in the fields of statistics and data science. For example the [Cosine Similarity] (https://en.wikipedia.org/wiki/Cosine_similarity), which is used in many Recommender Systems is based on a matrix multiplication. 

#### 1. Benchmark: 
#### Comparing the Runtime of SciPy's seven implementations for sparse matrices
Here the Matrix multiplication is done with two square matrices, which consist of 99% zeros. 
The runtime is measured as a function of the matrix size.

![](https://github.com/isternberg/PythonBenchmarks/blob/master/benchmarks/results/01_SparseMatricesBenchmark/16-04-06-14-47/Sparsematrizenmultiplikation-Performance_%20Anteil%20der%20Nullen_%2099%25%20.png)

The [results](https://github.com/isternberg/PythonBenchmarks/blob/master/benchmarks/results/01_SparseMatricesBenchmark/16-04-06-14-47/summery_table_sparse_matrices_benchmark.txt) are compatible with the [SciPy documentation](http://docs.scipy.org/doc/scipy/reference/sparse.html), which claims that the implementations CSC, CSR and BSR are suitable for a fast matrix multiplication with matrices which are sparse.

#### 2. Benchmark
#### Checking how sparse the matrices must be in order for Scipy's sparse matrices to be efficient
Here the Runtime of Numpy is used as a reference to show how sparse (percent sparsity) the matrices must be in order to get a runtime improvement when using SciPy's sparse matrices.

![](https://github.com/isternberg/PythonBenchmarks/blob/master/benchmarks/results/02_scipy_vs_numpy/16-04-04-19-04/Matrixmultiplikation-Performance_%203000x3000%20Matrix.png)
The Plot shows the runtime of the implementations CSC, CSR and BSR with different percent zeros (40% - 60%). The matrices which were used have the size 3000 x 3000. With this size a minimum of approx. 45% zeros is need in order to improve the performance using SciPy's sparse matrices. With larger matrices an even smaller percentage of zeros might be necessary.
Here are [the complete results](https://github.com/isternberg/PythonBenchmarks/blob/master/benchmarks/results/02_scipy_vs_numpy/16-04-04-19-04/summery_table_scipy_vs_numpy_benchmark.txt).

#### 3. Benchmark
#### Using SciPy's sparse matrices when multiplying a dense matrix with a sparse matrix
In this benchmark a dense matrix (99% non-zero values) is multiplied with a sparse matrix (99% zeros).
The following plot shows the runtime-performance as a function of the matrix size. The performance of Numpy's dot function is compared with the performance of 3 of Scipy's sparse matrices.
![](https://github.com/isternberg/PythonBenchmarks/blob/master/benchmarks/results/03_DenseDotSparseBenchmark/16-04-06-14-42/Matrixmultiplikation_%20Dicht%20besetzt%20dot%20d__nn%20besetzt.png)
Although one of the matrices is very dense, the usage of Scipy's sparse matrices still improves the performance significantly. Here are the complete [benchmark results] (https://github.com/isternberg/PythonBenchmarks/blob/master/benchmarks/results/03_DenseDotSparseBenchmark/16-04-06-14-42/summery_table.txt).
