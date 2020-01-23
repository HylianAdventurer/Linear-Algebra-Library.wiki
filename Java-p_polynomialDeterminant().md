## Description
Returns a polynomial equation solution to the determinant of a matrix with unknown variables

## Method Signatures
#### `private static double[] p_polynomialDeterminant(double[][] matrix, double[][] lambda)`
#### Parameters
* `matrix` - `double[][]`: Matrix of normal numbers
* `lambda` - `double[][]`: Matrix of unknown variables

#### Returns
* `double[]`: Polynomial equation that is the solution to the determinant of the matrix

#### Throws
* [`InvalidMatrixException`](Java-InvalidMatrixException): Thrown when matrix is [invalid](Java-Validity)
* [`MatrixSizeMismatchException`](Java-MatrixSizeMismatchException): Thrown when sizes of matrices do not match
* [`NotSquareException`](Java-NotSquareException): Thrown when the matrix is not square

#### Uses
* [`isSquare()`](Java-isSquare())
* [`validMatrix()`](Java-validMatrix())

## Usage Notes
* This is a private function and not meant for normal use. If the user wishes to use this function they should read the article on [polynomial equations](Java-Polynomial-Equations)