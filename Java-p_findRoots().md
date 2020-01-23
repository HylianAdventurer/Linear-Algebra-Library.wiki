## Description
Returns an array of roots for a given polynomial equation

## Method Signatures
#### `private static double[] p_findRoots(double[] equation)`
#### Parameters
* `equation` - `double[]`: Polynomial equation to find roots of

#### Returns
* `double[]`: Found roots of the polynomial equation

#### Throws
* [`InvalidMatrixException`](Java-InvalidMatrixException): Thrown when matrix is [invalid](Java-Validity)
* [`MatrixSizeMismatchException`](Java-MatrixSizeMismatchException): Thrown when sizes of matrices do not match
* [`NotSquareException`](Java-NotSquareException): Thrown when the matrix is not square

#### Uses
* [`isSquare()`](Java-isSquare())
* [`p_polynomialDerivative()`](Java-p_polynomialDerivative())
* [`p_polynomialValue()`](Java-p_polynomialValue())
* [`p_removeRoot()`](Java-p_removeRoot())
* [`validMatrix()`](Java-validMatrix())

## Usage Notes
* This function is not guaranteed to find all roots. This function may not find all roots for equations with multiple irrational roots.
* This is a private function and not meant for normal use. If the user wishes to use this function they should read the article on [polynomial equations](Java-Polynomial-Equations)