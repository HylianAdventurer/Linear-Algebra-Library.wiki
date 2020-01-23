## Description
Returns the [inverse](https://en.wikipedia.org/wiki/Invertible_matrix) of the given matrix

## Method Signatures
#### `public static double[][] inverse(final double[][] matrix)`
#### Parameters
* `matrix` - `double[][]`: Matrix to find the inverse of

#### Returns
* `double[][]`: The inverse of the given matrix
* **`null`**: No inverse matrix exists for the given matrix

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
* The inverse of a matrix can only possibly be found if the matrix is square. To prevent `NotSquareException`, make sure [`isSquare()`](Java-isSquare()) returns true.
* Some matrices do not have an inverse matrix. If this occurs the function will return **`null`**. Any programs using `inverse()`should be prepare to handle this case.