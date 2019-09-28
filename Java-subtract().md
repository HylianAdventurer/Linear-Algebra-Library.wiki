## Description
[Subtracts](https://en.wikipedia.org/wiki/Matrix_addition) two matrices or vectors and returns the result

## Method Signatures
#### `public static double[][] subtract(double[][] m1, double[][] m2)`
#### Parameters
* `m1`, `m2` - `double[][]`: Matrices being subtracted

#### Returns
* `double[][]`: The result matrix

#### Throws
* [`InvalidMatrixException`](Java-InvalidMatrixException): Thrown when matrix is invalid
* [`MatrixSizeMismatchException`](Java-MatrixSizeMismatchException): Thrown if sizes of matrices do not match

#### `public static double[] subtract(double[] v1, double[] v2)`
#### Parameters
* `v1`, `v2` - `double[]`: Vectors being subtracted

#### Returns
* `double[]`: The result vector

#### Throws
* [`VectorSizeMismatchException`](Java-VectorSizeMismatchException): Thrown if sizes of the vectors do not match

## Usage Notes
* The key difference between the two signatures is that one uses `double[][]` as matrices and the other uses `double[]` as vectors