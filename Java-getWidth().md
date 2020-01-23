## Description
Returns the width (the number of columns) of a given matrix

## Method Signatures
#### `public static int getWidth(final double[][] matrix)`
#### Parameters
* `matrix` - `double[][]`: Matrix to find the width of

#### Returns
* `int`: The width of the matrix

#### Throws
* [`InvalidMatrixException`](Java-InvalidMatrixException): Thrown when matrix is [invalid](Java-Validity)

#### Uses
* [`validMatrix()`](Java-validMatrix())

## Usage Notes
* using `m[0].length` will also return the same value for width and is faster. However, `getHeight()` also checks to make sure the matrix is valid and throw `InvalidMatrixException` if not.