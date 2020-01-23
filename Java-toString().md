## Description
Returns a string that describes a matrix or vector

## Method Signatures
#### `public static String toString(final double[][] matrix)`
#### Parameters
* `matrix` - `double[][]`: Matrix to be described

#### Returns
* `String`: String describing given matrix

#### `public static String toString(double[][] vector)`
#### Parameters
* `vector` - `double[][]`: Vector to be described

#### Returns
* `String`: String describing given vector

## Usage Notes
* The function will work for any `double[]` or `double[][]` even if it would otherwise throw an [`InvalidMatrixException`](Java-InvalidMatrixException). This is useful for debugging.