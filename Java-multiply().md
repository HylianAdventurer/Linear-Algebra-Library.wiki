## Description
[Multiplies](https://en.wikipedia.org/wiki/Matrix_multiplication) scalars, vectors and matrices and returns their results

## Method Signatures
#### `public static double[][] multiply(double k, double[][] m)`
#### Parameters
* `k` - `double`: Scalar matrix is multiplied by
* `m` - `double[][]`: Matrix to be multiplied

#### Returns
* `double[][]`: Result of multiplication

#### Throws
* [`InvalidMatrixException`](Java-InvalidMatrixException): Thrown when matrix is invalid

## Method Signatures
#### `public static double[] multiply(double k, double[] v)`
#### Parameters
* `k` - `double`: Scalar matrix is multiplied by
* `v` - `double[][]`: Vectorto be multiplied

#### Returns
* `double[]`: Result of multiplication

## Method Signatures
#### `public static double[][] multiply(double[][] m1, double[][] m2)`
#### Parameters
* `m1`, `m2` - `double[][]`: Matrices to be multiplied

#### Returns
* `double[][]`: Result of multiplication

#### Throws
* [`InvalidMatrixException`](Java-InvalidMatrixException): Thrown when matrix is invalid
* [`MatrixSizeMismatchException`](Java-MatrixSizeMismatchException) Thrown when m1 columns and m2 rows do not match

## Usage Notes