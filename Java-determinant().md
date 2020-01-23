## Description
Returns the [determinant](https://en.wikipedia.org/wiki/Determinant) of the given matrix

## Method Signatures
#### `public static double determinant(final double[][] matrix)`
#### Parameters
* `matrix` - `double[][]`: Matrix to find the determinant of

#### Returns
* `double`: The deteriminant of the matrix

#### Throws
* [`InvalidMatrixException`](Java-InvalidMatrixException): Thrown when matrix is [invalid](Java-Validity)
* [`NotSquareException`](Java-NotSquareException): Thrown when the matrix is not square

#### Uses
* [`minor()`](Java-minor())
* [`isSquare()`](Java-isSquare())
* [`validMatrix()`](Java-validMatrix())

## Usage Notes
The determinant of a matrix can only be found if the matrix is square. To prevent `NotSquareException`, make sure [`isSquare()`](Java-isSquare()) returns true.