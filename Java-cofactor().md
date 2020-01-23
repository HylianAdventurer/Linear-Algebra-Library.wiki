## Description
Returns the [cofactor](https://en.wikipedia.org/wiki/Minor_(linear_algebra)) of a matrix

## Method Signatures
#### `public static double cofactor(final double[][] matrix, int row, int column)`
#### Parameters
* `matrix` - `double[][]`: The matrix to find the cofactor of
* `row` - `int`: The row number used to find the cofactor
* `column` - `int`: The column number used to find the cofactor

#### Returns
* `double`: The cofactor of the matrix given row and column

#### Throws
* [`InvalidMatrixException`](Java-InvalidMatrixException): Thrown when matrix is [invalid](Java-Validity)
* [`NotSquareException`](Java-NotSquareException): Thrown when the matrix is not square

#### Uses
* [`determinant()`](Java-determinant())
* [`isSquare()`](Java-isSquare())
* [`minor()`](Java-minor())
* [`validMatrix()`](Java-validMatrix())

## Usage Notes
The cofactor of a given matrix can only be found if the matrix is square. To prevent `NotSquareException`, make sure [`isSquare()`](Java-isSquare()) returns true.