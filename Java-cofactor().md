## Description
Returns the [cofactor](https://en.wikipedia.org/wiki/Minor_(linear_algebra)) of a matrix

## Method Signatures
#### `public static double cofactor(double[][] m, int r, int c)`
#### Parameters
* `m` - `double[][]`: The matrix to find the cofactor of
* `r` - `int`: The row number used to find the cofactor
* `c` - `int`: The column number used to find the cofactor

#### Returns
* `double`: The cofactor of the matrix given row r and column c

#### Throws
* [`InvalidMatrixException`](Java-InvalidMatrixException): Thrown when matrix is invalid
* [`NotSquareException`](Java-NotSquareException): Thrown when the matrix is not square

## Usage Notes
The cofactor of a given matrix can only be found if the matrix is square. To prevent `NotSquareException`, make sure [`isSquare()`](Java-isSquare()) returns true.