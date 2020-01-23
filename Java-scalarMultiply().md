## Description
[Multiplies](https://en.wikipedia.org/wiki/Scalar_multiplication) a vector or matrix by a scalar 

## Method Signatures
#### `public static double[][] scalarMultiply(double scalar, final double[][] matrix)`
#### Parameters
* `scalar` - `double`: Scalar to multiply by
* `matrix` - `double[][]`: Matrix to multiply by

#### Returns
* `double[][]`: Result matrix after multiplication

#### Throws
* [`InvalidMatrixException`](Java-InvalidMatrixException): Thrown when matrix is [invalid](Java-Validity)

#### Uses
* [`validMatrix()`](Java-validMatrix())

#### `public static double[] scalarMultiply(double scalar, final double[] vector)`
#### Parameters
* `scalar` - `double`: Scalar to multiply by
* `vector` - `double[]`: Vector to multiply by

#### Returns
* `double[]`: Result vector after multiplication