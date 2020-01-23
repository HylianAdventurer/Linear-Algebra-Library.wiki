## Description
Returns a boolean determined by whether or not the given matrix is [square](https://en.wikipedia.org/wiki/Square_matrix).

## Method Signatures
#### `public static boolean isSquare(final double[][] matrix)`
#### Parameters
* `matrix` - `double[][]`: Matrix to check if it is square or not

#### Returns
* `boolean`: Whether or not the matrix is square or not

#### Throws
* [`InvalidMatrixException`](Java-InvalidMatrixException): Thrown when matrix is [invalid](Java-Validity)

#### Uses
* [`validMatrix()`](Java-validMatrix())

## Usage Notes
* using `m.length==m[0].length` will also return the same value as `isSquare()`. However, `isSquare()` also checks to make sure the matrix is valid and throw `InvalidMatrixException` if not.