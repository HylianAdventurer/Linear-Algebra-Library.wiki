## Description
Returns the [AdjugateMatrix](https://en.wikipedia.org/wiki/Adjugate_matrix) of a matrix

## Method Signatures
#### `public static double[][] adjugateMatrix(final double[][] matrix)`
#### Parameters
* `matrix` - `double[][]`: Matrix to find adjugate matrix of

#### Returns
* `double[][]`: The adjugate matrix of the given matrix

#### Throws
* [`InvalidMatrixException`](Java-InvalidMatrixException): Thrown when matrix is [invalid](Java-Validity)
* [`NotSquareException`](Java-NotSquareException): Thrown when the matrix is not square

#### Uses
* [`cofactor()`](Java-cofactor())
* [`determinant()`](Java-determinant())
* [`isSquare()`](Java-isSquare())
* [`minor()`](Java-minor())
* [`validMatrix()`](Java-validMatrix())

## Usage Notes
The adjugate matrix of a given matrix can only be found if the matrix is square. To prevent `NotSquareException`, make sure [`isSquare()`](Java-isSquare()) returns true.