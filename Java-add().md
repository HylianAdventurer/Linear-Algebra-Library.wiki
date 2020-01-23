## Description
Adds two [matrices](https://en.wikipedia.org/wiki/Matrix_addition) or [vectors](https://en.wikipedia.org/wiki/Euclidean_vector#Addition_and_subtraction) together.

## Method Signatures
#### `public static double[][] add(final double[][] matrix1, final double[][] matrix2)`
#### Parameters
* `matrix1`, `matrix2` - `double[][]`: Matrices used for addition

#### Returns
* `double[][]`: Resulting matrix from the sum of `matrix1` and `matrix2`

#### Throws
* [`InvalidMatrixException`](Java-InvalidMatrixException): Thrown when matrix is [invalid](Java-Validity)
* [`MatrixSizeMismatchException`](Java-MatrixSizeMismatchException): Thrown when sizes of matrices do not match

#### Uses
* [`validMatrix()`](Java-validMatrix())

#### `public static double[] add(final double[] vector1, final double[] vector2)`
#### Parameters
* `vector1`, `vector2` - `double[]`: Vectors used for addition

#### Returns
* `double[]`: Resulting vector from the sum of `vector1` and `vector2`

#### Throws
* [`VectorSizeMismatchException`](Java-VectorSizeMismatchException): Thrown when sizes of vectors do not match

## Usage Notes
* These two functions only differ in that one deals with `double[][]` (namely matrices) and the other with `double[]` (namely vectors).