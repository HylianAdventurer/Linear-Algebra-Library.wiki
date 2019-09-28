## Description
Returns a string that describes a matrix or vector

## Method Signatures
#### `public static String toString(double[][] m)`
#### Parameters
* `m` - `double[][]`: Matrix to be described

#### Returns
* `String`: String describing given matrix

#### `public static String toString(double[][] v)`
#### Parameters
* `v` - `double[][]`: Vector to be described

#### Returns
* `String`: String describing given vector

## Usage Notes
* The function will work for any `double[]` or `double[][]` even if it would otherwise throw an [`InvalidMatrixException`](Java-InvalidMatrixException). This is done for error checking purposes so the entire array can be seen and spot any abnormalities.