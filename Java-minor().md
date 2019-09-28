## Description
Returns the [minor](https://en.wikipedia.org/wiki/Minor_(linear_algebra)) for a given matrix

## Method Signatures
#### `public static double[][] matrixOfMinors(double[][] m, int r, int c)`
#### Parameters
* `m` - `double[][]`: Matrix to find the minor of
* `r` - `int`: The number of the row to be used to find the minor
* `c` - `int`: The number of the column to be used to find the minor

#### Returns
* `double[][]`: The minor for the given matrix

#### Throws
* [`InvalidMatrixException`](Java-InvalidMatrixException): Thrown when matrix is invalid
* [`NotSquareException`](Java-NotSquareException): Thrown when the matrix is not square

## Usage Notes
* The matrix of minors for a matrix can only be found if the matrix is square. To prevent `NotSquareException`, make sure [`isSquare()`](Java-isSquare()) returns true.