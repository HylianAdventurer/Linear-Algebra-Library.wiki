## Description
Returns the [dot product](https://en.wikipedia.org/wiki/Dot_product) of two matrices or vectors.

## Method Signatures
#### `public static double[][] dotProduct(final double[][] matrix1, final double[][] matrix2)`
#### Parameters
* `matrix1`, `matrix2` - `double[][]`: Matrices to find the dot product of

#### Returns
* `double`: Dot product of two matrices

#### Throws
* [`InvalidMatrixException`](Java-InvalidMatrixException): Thrown when matrix is [invalid](Java-Validity)
* [`MatrixSizeMismatchException`](Java-MatrixSizeMismatchException): Thrown when sizes of matrices do not match

#### Uses
* [`validMatrix()`](Java-validMatrix())

#### `public static double[] dotProduct(final double[] vector1, final double[] vector2)`
#### Parameters
* `vector1`, `vector2` - `double[]`: Vectors to find the dot product of

#### Returns
* `double`: Dot product of the two vectors

#### Throws
* [`VectorSizeMismatchException`](Java-VectorSizeMismatchException): Thrown when sizes of vectors do not match