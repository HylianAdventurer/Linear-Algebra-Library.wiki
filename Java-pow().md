## Description
Brings a given matrix to a given power.

## Method Signatures
#### `public static double[][] pow(final double[][] matrix, int exponent)`
#### Parameters
* `matrix` - `double[][]`: Matrix to be brought to a given power
* `exponent` - `int`: The power to bring the matrix to

#### Returns
* `double[][]`: The resulting matrix

#### Throws
* [`InvalidMatrixException`](Java-InvalidMatrixException`): Thrown when matrix is [invalid](Java-Validity)

#### Uses
* [`clone()`](Java-clone())
* [`multiply()`](Java-multiply())
* [`validMatrix()`](Java-validMatrix())

## Usage Notes
* If a number 1 or less in entered for the exponent then the original matrix will be returned.