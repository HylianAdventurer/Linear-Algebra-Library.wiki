## Description
Returns the [matrix of minors](https://en.wikipedia.org/wiki/Minor_(linear_algebra)) for a given matrix

## Method Signatures
#### `public static double[][] matrixOfMinors(double[][] m)`
#### Parameters
* `m` - `double[][]`: Matrix to find the matrix of minors of

#### Returns
* `double[][]`: The matrix of minors for the given matrix

#### Throws
* [`InvalidMatrixException`](Java-InvalidMatrixException): Thrown when matrix is invalid
* [`NotSquareException`](Java-NotSquareException): Thrown when the matrix is not square

## Usage Notes
* The matrix of minors for a matrix can only be found if the matrix is square. To prevent `NotSquareException`, make sure [`isSquare()`](Java-isSquare()) returns true.