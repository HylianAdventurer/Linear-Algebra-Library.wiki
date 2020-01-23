## Description
Returns the [matrix of cofactors](https://en.wikipedia.org/wiki/Minor_(linear_algebra)#Inverse_of_a_matrix) for a given matrix

## Method Signatures
#### `public static double[][] matrixOfCofactors(final double[][] matrix)`
#### Parameters
* `matrix` - `double[][]`: Matrix to find the matrix of cofactors of

#### Returns
* `double[][]`: The matrix of cofactors for the given matrix

#### Throws
* [`InvalidMatrixException`](Java-InvalidMatrixException): Thrown when matrix is [invalid](Java-Validity)
* [`NotSquareException`](Java-NotSquareException): Thrown when the matrix is not square

#### Uses
* [`cofactor()`](Java-cofactor())
* [`determinant()`](Java-determinant())
* [`minor()`](Java-minor())
* [`isSquare()`](Java-isSquare())
* [`validMatrix()`](Java-validMatrix())

## Usage Notes
* The matrix of cofactors for a matrix can only be found if the matrix is square. To prevent `NotSquareException`, make sure [`isSquare()`](Java-isSquare()) returns true.