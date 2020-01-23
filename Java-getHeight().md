## Description
Returns the height (number of rows) of a matrix

## Method Signatures
#### `public static int getHeight(final double[][] matrix)`
#### Parameters
* `matrix` - `double[][]`: Matrix to find trace of

#### Returns
* `int`: The height of the matrix

#### Throws
* [`InvalidMatrixException`](Java-InvalidMatrixException): Thrown when matrix is [invalid](Java-Validity)

#### Uses
* [`validMatrix()`](Java-validMatrix())

## Usage Notes
* using `m.length` will also return the same value for height and is faster. However, `getHeight()` also checks to make sure the matrix is valid and throw `InvalidMatrixException` if not.