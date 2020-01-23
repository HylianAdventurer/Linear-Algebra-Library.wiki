## Description
Returns the [matrix of minors](https://en.wikipedia.org/wiki/Minor_(linear_algebra)) for a given matrix

## Method Signatures
#### `public static double[][] matrixOfMinors(final double[][] matrix)`
#### Parameters
* `matrix` - `double[][]`: Matrix to find the matrix of minors of

#### Returns
* `double[][]`: The matrix of minors for the given matrix

#### Throws
* [`InvalidMatrixException`](Java-InvalidMatrixException): Thrown when matrix is [invalid](Java-Validity)
* [`NotSquareException`](Java-NotSquareException): Thrown when the matrix is not square

#### Uses
* [`determinant()`](Java-determinant())
* [`isSquare()`](Java-isSquare())
* [`minor()`](Java-minor())
* [`validMatrix()`](Java-validMatrix())

## Usage Notes
* The matrix of minors for a matrix can only be found if the matrix is square. To prevent `NotSquareException`, make sure [`isSquare()`](Java-isSquare()) returns true.