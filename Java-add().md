## Description
Adds two [matrices](https://en.wikipedia.org/wiki/Matrix_addition) or [vectors](https://en.wikipedia.org/wiki/Euclidean_vector#Addition_and_subtraction) together.

## Method Signatures
#### `public static double[][] add(double[][] m1, double[][] m2)`
#### Parameters
* `m1`, `m2` - `double[][]`: Matrices used for addition

#### Returns
* `double[][]`: Resulting matrix from the sum of `m1` and `m2`

#### Throws
* [`InvalidMatrixException`](Java-InvalidMatrixException): Thrown when matrix is invalid
* [`MatrixSizeMismatchException`](Java-MatrixSizeMismatchException): Thrown when sizes of matrices do not match

#### `public static double[] add(double[] v1, double[] v2)`
### Parameters
* `v1`, `v2` - `double[]`: Vectors used for addition

#### Returns
* `double[]`: Resulting vector from the sum of `v1` and `v2`

#### Throws
* [`VectorSizeMismatchException`](Java-VectorSizeMismatchException): Thrown when sizes of vectors do not match

## Usage Notes
* These two functions only differ in that one deals with `double[][]` (namely matrices) and the other with `double[]` (namely vectors).