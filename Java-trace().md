## Description
Returns the [trace](https://en.wikipedia.org/wiki/Trace_(linear_algebra)) of a matrix

## Method Signatures
#### `public static double trace(final double[][] matrix)`
#### Parameters
* `matrix` - `double[][]`: Matrix to find trace of

#### Returns
* `double`: The trace of the matrix

#### Throws
* [`InvalidMatrixException`](Java-InvalidMatrixException): Thrown when matrix is [invalid](Java-Validity)
* [`NotSquareException`](Java-NotSquareException): Thrown when the matrix is not square

#### Uses
* [`isSquare()`](Java-isSquare())
* [`validMatrix()`](Java-validMatrix())

## Usage Notes
A trace can only be found if the matrix is square. To prevent `NotSquareException`, make sure [`isSquare()`](Java-isSquare()) returns true.