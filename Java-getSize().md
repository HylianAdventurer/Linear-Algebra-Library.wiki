## Description
Returns the size of a given matrix

## Method Signatures
#### `public static Rectangle getSize(double[][] m)`
#### Parameters
* `m` - `double[][]`: Matrix to find the size of

#### Returns
* `Rectangle`: The size of the matrix (Stored in the `Height` and `Width` elements of the `Rectangle`)

#### Throws
* [`InvalidMatrixException`](Java-InvalidMatrixException): Thrown when matrix is invalid

## Usage Notes
* using `m.length` and `m[0].length` will also return the same value for height and width and is faster. However, `getSize()` also checks to make sure the matrix is valid and throw `InvalidMatrixException` if not.