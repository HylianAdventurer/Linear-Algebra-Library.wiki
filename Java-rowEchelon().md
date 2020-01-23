## Description
Returns the given matrix in [Row Echelon form](https://en.wikipedia.org/wiki/Row_echelon_form).

## Method Signatures
#### `public static double[][] rowEchelon(final double[][] matrix)`
#### Parameters
* `matrix` - `double[][]`: Matrix to transform

#### Returns
* `double[][]`: Result matrix in Row Echelon Form

#### Throws
* [`InvalidMatrixException`](Java-InvalidMatrixException): Thrown when matrix is [invalid](Java-Validity)
* [`MatrixSizeMismatchException`](Java-MatrixSizeMismatchException): Thrown when sizes of matrices do not match

#### Uses
* [`clone()`](Java-clone())
* [`scalarMultiply()`](Java-scalarMultiply())
* [`subtract()`](Java-subtract())
* [`validMatrix()`](Java-validMatrix())