## Description
Returns a [linear transformation](https://en.wikipedia.org/wiki/Linear_map) of a vector, based on a given matrix.

## Method Signatures
#### `public static double[][] transform(final double[][] matrix, final double[] vector)`
#### Parameters
* `matrix` - `double[][]`: Matrix used to perform linear transformation
* `vector` - `double[]`: Vector to transform

#### Returns
* `double[]`: Transformed vector

#### Throws
* [`InvalidMatrixException`](Java-InvalidMatrixException): Thrown when matrix is invalid
* [`VectorSizeMismatchException`](Java-VectorSizeMismatchException): Thrown when number of columns in the Transformation Matrix does not match the dimension of the input vector

#### Uses
* [`validMatrix()`](Java-validMatrix())

## Usage Notes
The adjugate matrix of a given matrix can only be found if the matrix is square. To prevent `NotSquareException`, make sure [`isSquare()`](Java-isSquare()) returns true.