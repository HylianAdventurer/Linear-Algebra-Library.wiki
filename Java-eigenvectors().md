## Description
Returns an array of [eigenvectors](https://en.wikipedia.org/wiki/Eigenvalues_and_eigenvectors) for the given matrix

## Method Signatures
#### `public static double[][] eigenvectors(final double[][] matrix)`
#### Parameters
* `matrix` - `double[][]`: Matrix to find eigenvectors of

#### Returns
* `double[][]`: Array of found eigenvectors

#### Throws
* [`InvalidMatrixException`](Java-InvalidMatrixException): Thrown when matrix is [invalid](Java-Validity)
* [`MatrixSizeMismatchException`](Java-MatrixSizeMismatchException): Thrown when sizes of matrices do not match
* [`NotSquareException`](Java-NotSquareException): Thrown when the matrix is not square

#### Uses
* [`clone()`](Java-clone())
* [`isSquare()`](Java-isSquare())
* [`magnitude()`](Java-magnitude())
* [`newIdentityMatrix()`](Java-newIdentityMatrix())
* [`p_findRoots()`](Java-p_findRoots())
* [`p_polynomialDerivative()`](Java-p_polynomialDerivative())
* [`p_polynomialDeterminant()`](Java-p_polynomialDeterminant())
* [`p_polynomialValue()`](Java-p_polynomialValue())
* [`p_removeRoot()`](Java-p_removeRoot())
* [`rowEchelon()`](Java-rowEchelon())
* [`rowReducedEchelon()`](Java-rowReducedEchelon())
* [`subtract()`](Java-subtract())
* [`validMatrix()`](Java-validMatrix())

## Usage Notes
* This function is not guaranteed to find all eigenvectors. This function may not find all eigenvectors for matrices with multiple irrational eigenvalues.