## Description
[Subtracts](https://en.wikipedia.org/wiki/Matrix_addition) two matrices or vectors and returns the result

## Method Signatures
#### `public static double[][] subtract(final double[][] matrix1, final double[][] matrix2)`
#### Parameters
* `matrix1`, `matrix2` - `double[][]`: Matrices being subtracted

#### Returns
* `double[][]`: The result matrix

#### Throws
* [`InvalidMatrixException`](Java-InvalidMatrixException): Thrown when matrix is [invalid](Java-Validity)
* [`MatrixSizeMismatchException`](Java-MatrixSizeMismatchException): Thrown if sizes of matrices do not match

#### Uses
* [`validMatrix()`](Java-validMatrix())

#### `public static double[] subtract(final double[] vector1, final double[] vector2)`
#### Parameters
* `vector1`, `vector2` - `double[]`: Vectors being subtracted

#### Returns
* `double[]`: The result vector

#### Throws
* [`VectorSizeMismatchException`](Java-VectorSizeMismatchException): Thrown if sizes of the vectors do not match

## Usage Notes
* The key difference between the two signatures is that one uses `double[][]` as matrices and the other uses `double[]` as vectors