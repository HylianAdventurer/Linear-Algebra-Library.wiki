## Description
Returns the given matrix in [Row Reduced Echelon form](https://en.wikipedia.org/wiki/Row_echelon_form#Reduced_row_echelon_form).

## Method Signatures
#### `public static double[][] rowReducedEchelon(final double[][] matrix)`
#### Parameters
* `matrix` - `double[][]`: Matrix to transform

#### Returns
* `double[][]`: Result matrix in Row Reduced Echelon Form

#### Throws
* [`InvalidMatrixException`](Java-InvalidMatrixException): Thrown when matrix is [invalid](Java-Validity)
* [`MatrixSizeMismatchException`](Java-MatrixSizeMismatchException): Thrown when sizes of matrices do not match

#### Uses
* [`clone()`](Java-clone())
* [`rowEchelon()`](Java-rowEchelon())
* [`scalarMultiply()`](Java-scalarMultiply())
* [`subtract()`](Java-subtract())
* [`validMatrix()`](Java-validMatrix())