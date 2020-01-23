## Description
Returns an unique copy of a matrix

## Method Signatures
#### `public static double[][] clone(final double[][] matrix)`
#### Parameters
* `matrix` - `double[][]`: Matrix to copy

#### Returns
* `double[][]`: Copy of the matrix

#### Throws
* [`InvalidMatrixException`](Java-InvalidMatrixException): Thrown when matrix is [invalid](Java-Validity)

#### Uses

* [`validMatrix()`](Java-validMatrix())

## Usage Notes
Due to the way that Java handles objects, you cannot simply copy a matrix into another matrix. So this:
```
double[][] newMatrix = matrix;
```
does not actually create a new matrix but links the new matrix to the old matrix so any changes that are made on one will occur on the other. This function creates a unique copy that won't change if its parent matrix is changed or change its parent if it is changed. An example of this usage is:
```
double[][] newMatrix = clone(matrix);
```
This function replicates the `Object.clone()` function that many objects have in Java for two dimensional `double` arrays. This [link](https://en.wikipedia.org/wiki/Clone_(Java_method)) to Wikipedia has a more in-depth explanation of the behavior.