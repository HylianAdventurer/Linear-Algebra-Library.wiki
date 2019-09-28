## Method Signitures
### `public static double trace(double[][] m)`

## Description
Function that returns the [trace](https://en.wikipedia.org/wiki/Trace_(linear_algebra)) of a matrix.

## Parameters
* `m` - `double[][]`: Matrix to find the trace of

## Returns
* `double`: The trace of the matrix m

## Throws
* [`NotSquareException`](): Thrown when the matrix is not square
* [`InvalidMatrixException`](): Thrown when matrix is invalid

## Usage Notes
* For a trace to be calculated, the provided matrix must be square. If you want to make sure that the `NotSquareException` is not thrown. It is recommended that you use the [`isSquare()`](isSquare) function.