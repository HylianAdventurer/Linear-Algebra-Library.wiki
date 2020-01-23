## Description
[Multiplies](https://en.wikipedia.org/wiki/Matrix_multiplication) matrices and returns the result

## Method Signatures
#### `public static double[][] multiply(final double[][] matrix1, final double[][] matrix2)`
#### Parameters
* `matrix1`, `matrix2` - `double[][]`: Matrices to be multiplied

#### Returns
* `double[][]`: Result of multiplication

#### Uses
* [`validMatrix()`](Java-validMatrix())

#### Throws
* [`InvalidMatrixException`](Java-InvalidMatrixException): Thrown when matrix is [invalid](Java-Validity)
* [`MatrixSizeMismatchException`](Java-MatrixSizeMismatchException) Thrown when `matrix1` columns and `matrix2` rows do not match

## Usage Notes